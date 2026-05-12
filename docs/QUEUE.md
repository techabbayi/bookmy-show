# Async Order Processing - SQS Payment Queue Design

**Purpose**: Design an async payment processing pipeline that keeps the API responsive under full load by decoupling payment calls from user-facing requests.

---

## The Synchronous Anti-Pattern (What Kills Systems)

### Why Sync Payment Calls Fail

```
User clicks "Pay"
  ↓
API receives: POST /bookings/123/confirm-payment
  ↓
API holds DB connection
  ↓
API calls Razorpay: Payment gateway (200-2000ms latency)
    - Network round trip
    - Gateway processing
    - Return result
  ↓
API processes response
  ↓
API updates booking status in DB (still holding connection)
  ↓
API responds to user
  ↓
DB connection released

Total time: 200-2000ms
DB connection held: 200-2000ms
```

### Capacity Collapse at Scale

```
Configuration:
- 6 API servers × 100 concurrent connections each = 600 total connections
- Connection pool size: 500 (PgBouncer limit)
- Concurrent payment requests: 20% of 16K RPS = 3,200

Scenario:
T+0s: 3,200 payment requests arrive
  - Each needs 200-2000ms to complete
  - Each holds 1 DB connection
  
T+0.2s: First 200 requests complete, 3,000 new ones arrive
T+0.4s: 400 requests complete, 3,000 more arrive
  
Connection held: 3,200 requests × 1s avg = 3,200 connection-seconds
Connection pool: 500 connections
Queue backup: (3,200 - 500) = 2,700 requests queued

Queue drain rate: 500 connections / 1s = 500 requests/sec
Time to clear queue: 2,700 / 500 = 5.4 seconds

Latency experienced:
  - First 500 requests: 200ms (immediate)
  - Next 1,000 requests: 200ms + 2s queue wait = 2.2s
  - Next 1,000 requests: 200ms + 4s queue wait = 4.2s
  - Remaining requests: 200ms + 5s queue wait = 5.2s

Result: Everyone waits 2-5 seconds (vs 500ms SLA target)
→ Users rage-click "Retry"
→ Queue grows to 10K+
→ System enters death spiral
→ Site down
```

---

## The Async Solution (What Works)

### High-Level Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER EXPERIENCES                          │
└─────────────────────────────────────────────────────────────────┘

T+0s: User clicks "Pay"
  ↓
T+0ms: API returns 202 Accepted "Booking in progress"
T+100ms: User sees "Booking confirmed, waiting for payment confirmation"
  ↓
[User continues browsing or closes app]
  ↓
T+1-3s: Payment confirmation arrives via SMS/Email
         "Your booking is confirmed"


┌─────────────────────────────────────────────────────────────────┐
│                  BACKEND ARCHITECTURE                            │
└─────────────────────────────────────────────────────────────────┘

API Server (Node.js)
  1. Hold seats: Redis lock + DB update (20ms)
     - seats.status = 'held'
     - seats.held_by = user_id
  
  2. Create booking: Insert to DB (10ms)
     - bookings.status = 'pending'
     - No payment data yet
  
  3. Publish to SQS: Enqueue message (5ms)
     - SQS message contains: bookingId, userId, amount, paymentToken
  
  4. Return 202 Accepted (5ms)
     - Total API time: ~50ms (vs 200-2000ms sync)
     - DB connection held: ~30ms (not 1000ms+)
  
Payment Worker (ECS Fargate)
  [Runs asynchronously, independently scaled]
  
  1. Read message from SQS
  2. Call payment gateway (200-2000ms)
  3. Update booking status based on result
  4. Send SMS/email confirmation
  5. Delete message from SQS
  
User Journey:
  - Receives immediate response (not hanging)
  - Gets confirmation later (SMS/email within 2-5 seconds)
  - Never sees "Processing..." spinner
  - Better UX than sync (immediate response)
```

### Capacity Analysis (Async Model)

```
Same 3,200 concurrent payment requests:

API Server:
  - Each request: 50ms (no payment wait)
  - Connection held: 30-50ms (not 1000ms+)
  - DB connections needed: 3,200 × 50ms / 1000ms = 160 connections
  
Result:
  - 160 connections held (vs 3,200 sync)
  - Pool utilization: 160 / 500 = 32% (comfortable)
  - API response time: 50ms (vs 5000ms sync)
  - SLA met: ✅

Payment Workers:
  - Processes 200-2000ms payment calls
  - Scaled independently (10-50 Fargate tasks)
  - No contention with API servers (separate infrastructure)
  - If worker crashes, message re-delivered to another worker (SQS guarantee)
  
Result:
  - API responsive regardless of payment gateway latency
  - Workers process payments at their own pace
  - Zero cascading failures
```

---

## SQS Queue Message Format

### Message Schema

```json
{
  "bookingId": "550e8400-e29b-41d4-a716-446655440000",
  "userId": "770e8400-e29b-41d4-a716-446655440001",
  "eventId": 567,
  "totalAmount": 2500.00,
  "currency": "INR",
  "paymentToken": "tok_1LY2Fh8IEjbk5ctQ8X0Jx9Yq",
  "seatIds": [1001, 1002, 1003],
  "seatCount": 3,
  "userEmail": "user@example.com",
  "userPhone": "9876543210",
  "userName": "Rahul Kumar",
  "idempotencyKey": "550e8400-e29b-41d4-a716-446655440000",
  "metadata": {
    "source": "mobile",
    "userAgent": "BookMyShow iOS/4.2.1",
    "ipAddress": "203.192.0.1"
  },
  "createdAt": "2025-05-20T12:00:05.123Z",
  "expiresAt": "2025-05-20T12:30:05.123Z"
}
```

### Field Explanations

| Field | Type | Purpose | Required |
|-------|------|---------|----------|
| `bookingId` | UUID | Primary booking record ID | ✅ |
| `userId` | UUID | User who created booking | ✅ |
| `eventId` | Int | Event being booked | ✅ |
| `totalAmount` | Decimal | Amount to charge (INR) | ✅ |
| `currency` | String | Currency code (hardcoded: INR) | ✅ |
| `paymentToken` | String | Razorpay token from client-side checkout | ✅ |
| `seatIds` | Array[Int] | Seats included in booking | ✅ |
| `seatCount` | Int | Quick reference for seat count | ✅ |
| `userEmail` | String | For receipt email | ✅ |
| `userPhone` | String | For SMS confirmation | ✅ |
| `userName` | String | For email greeting | ✅ |
| `idempotencyKey` | UUID | Same as bookingId for Razorpay idempotency | ✅ |
| `metadata` | Object | For debugging/analytics | ⚠️ |
| `createdAt` | Timestamp | When booking was created | ✅ |
| `expiresAt` | Timestamp | When to give up (timeout protection) | ✅ |

### Why This Data in Message?

**Key Design Decision**: Include ALL data needed to process payment without querying database.

```javascript
// BAD approach (requires DB lookup):
{
  "bookingId": "550e8400-...",
  "userEmail": "user@example.com"
}

// Worker logic:
const booking = await db.query('SELECT * FROM bookings WHERE id = $1', [bookingId]);
const seats = await db.query('SELECT * FROM booking_seats WHERE booking_id = $1', [bookingId]);
const user = await db.query('SELECT * FROM users WHERE id = $1', [booking.user_id]);
// 3 DB queries per message = scale bottleneck

// GOOD approach (self-contained message):
{
  "bookingId": "550e8400-...",
  "totalAmount": 2500,
  "userEmail": "user@example.com",
  "seatIds": [1001, 1002, 1003],
  // ... all data included
}

// Worker logic:
const result = await razorpay.createCharge(message.paymentToken, message.totalAmount);
// No DB queries needed until confirming/updating status
// Scales horizontally (workers are stateless)
```

**Benefits**:
- Workers are stateless (can scale 1-1000 instances without DB bottleneck)
- Message is self-describing (debugging easier)
- No extra DB queries during payment (critical path stays fast)
- Works even if DB is slow (worker doesn't wait for DB)

---

## Worker Logic: Success and Failure Paths

### Worker Main Loop

```javascript
async function paymentWorkerLoop() {
  while (true) {
    try {
      // 1. Receive message from SQS (max 10 messages at once)
      const messages = await sqs.receiveMessage({
        QueueUrl: PAYMENT_QUEUE_URL,
        MaxNumberOfMessages: 10,
        VisibilityTimeout: 30,  // See explanation below
        WaitTimeSeconds: 20     // Long polling (more efficient)
      });
      
      if (!messages.Messages) {
        // Queue empty, wait and retry
        await sleep(1000);
        continue;
      }
      
      // 2. Process each message
      for (const message of messages.Messages) {
        try {
          await processPaymentMessage(message);
          
          // 3a. Success: Delete message from queue
          await sqs.deleteMessage({
            QueueUrl: PAYMENT_QUEUE_URL,
            ReceiptHandle: message.ReceiptHandle
          });
        } catch (error) {
          // 3b. Failure: Leave message in queue (SQS will retry)
          console.error('Payment processing failed:', error, 'booking:', message.Body.bookingId);
          // Message visibility timeout will expire → re-delivery to another worker
        }
      }
    } catch (error) {
      console.error('Worker loop error:', error);
      // Wait before retrying
      await sleep(5000);
    }
  }
}
```

### processPaymentMessage: Success Path

```javascript
async function processPaymentMessage(sqsMessage) {
  const message = JSON.parse(sqsMessage.Body);
  
  // STEP 1: Validate message
  if (Date.now() > new Date(message.expiresAt).getTime()) {
    throw new Error('Message expired - booking too old');
  }
  
  // STEP 2: Idempotency check
  // Query DB to see if booking already confirmed
  const existingBooking = await db.query(
    'SELECT status FROM bookings WHERE id = $1',
    [message.bookingId]
  );
  
  if (existingBooking.rows[0]?.status === 'confirmed') {
    // Already processed - idempotent
    console.log('Booking already confirmed, skipping:', message.bookingId);
    return;  // Message will be deleted (no error thrown)
  }
  
  // STEP 3: Call payment gateway
  let paymentResult;
  try {
    paymentResult = await razorpay.charges.create({
      amount: message.totalAmount,
      currency: message.currency,
      source: message.paymentToken,
      idempotency_key: message.idempotencyKey,  // Prevents duplicate charges
      description: `Booking ${message.bookingId}`
    });
  } catch (error) {
    // Payment gateway error - will retry
    throw new Error(`Payment gateway error: ${error.message}`);
  }
  
  if (paymentResult.status !== 'succeeded') {
    throw new Error(`Payment failed: ${paymentResult.status}`);
  }
  
  // STEP 4: Update booking (now we know payment succeeded)
  await db.query(
    `UPDATE bookings 
     SET status = 'confirmed',
         payment_id = $1,
         payment_method = $2,
         updated_at = NOW()
     WHERE id = $3`,
    [paymentResult.id, 'razorpay', message.bookingId]
  );
  
  // STEP 5: Update seats to 'booked' (they were 'held', now permanent)
  await db.query(
    `UPDATE seats 
     SET status = 'booked',
         held_by = NULL,
         held_until = NULL,
         version = version + 1
     WHERE id = ANY($1::bigint[])`,
    [message.seatIds]
  );
  
  // STEP 6: Send confirmation notifications
  await sendEmail({
    to: message.userEmail,
    subject: 'Booking Confirmed',
    template: 'booking_confirmation',
    data: {
      bookingId: message.bookingId,
      eventName: message.eventId,  // In real app, would query or include in message
      seatCount: message.seatCount,
      totalAmount: message.totalAmount,
      userName: message.userName
    }
  });
  
  await sendSMS({
    to: message.userPhone,
    message: `Your booking (${message.bookingId}) is confirmed. Seats: ${message.seatCount}. Total: Rs.${message.totalAmount}`
  });
  
  // STEP 7: Record successful payment (for analytics)
  await analytics.log({
    event: 'payment_confirmed',
    bookingId: message.bookingId,
    amount: message.totalAmount,
    processingTime: Date.now() - new Date(message.createdAt).getTime()
  });
  
  console.log('Payment confirmed:', message.bookingId);
}
```

### processPaymentMessage: Failure Path

```javascript
async function processPaymentMessage(sqsMessage) {
  // ... same as above until payment gateway call ...
  
  // STEP 3: Call payment gateway (FAILURE SCENARIOS)
  
  let paymentResult;
  try {
    paymentResult = await razorpay.charges.create({...});
  } catch (error) {
    // Error scenarios:
    
    // A. Network timeout
    if (error.code === 'ECONNREFUSED' || error.code === 'ETIMEDOUT') {
      throw new Error(`Gateway unreachable: ${error.message}`);
      // → Message stays in queue, worker crashes
      // → SQS visibility timeout expires (30s)
      // → Message re-delivered to another worker
      // → Worker retries (up to max_receive_count times)
    }
    
    // B. Invalid token
    if (error.code === 'INVALID_TOKEN') {
      // PERMANENT failure - customer must restart from payment page
      await updateBookingFailed(message.bookingId, 'INVALID_PAYMENT_METHOD');
      throw error;  // Message goes to DLQ after retries exhausted
    }
    
    // C. Insufficient funds
    if (error.code === 'INSUFFICIENT_FUNDS') {
      // PERMANENT failure - customer must use different card
      await updateBookingFailed(message.bookingId, 'PAYMENT_DECLINED');
      throw error;  // Message goes to DLQ
    }
    
    // D. Rate limit (gateway overloaded)
    if (error.code === 'RATE_LIMIT_EXCEEDED') {
      throw error;
      // → Retry after 30s (exponential backoff)
      // → Gateway usually recovers
    }
  }
  
  // STEP 4: Payment failed response
  if (paymentResult.status === 'failed') {
    
    // Determine if failure is temporary or permanent
    const permanentFailures = ['declined', 'lost_card', 'stolen_card'];
    const isPermanent = permanentFailures.includes(paymentResult.failure_code);
    
    if (isPermanent) {
      // Permanent: Update booking and release seats
      await db.query('BEGIN');
      
      await db.query(
        `UPDATE bookings SET status = 'failed', updated_at = NOW() WHERE id = $1`,
        [message.bookingId]
      );
      
      // Release seats back to 'available'
      await db.query(
        `UPDATE seats SET status = 'available', held_by = NULL, held_until = NULL, version = version + 1 
         WHERE id = ANY($1::bigint[])`,
        [message.seatIds]
      );
      
      await db.query('COMMIT');
      
      // Notify user
      await sendSMS({
        to: message.userPhone,
        message: `Payment failed (${paymentResult.failure_code}). Booking ${message.bookingId} cancelled. Seats released.`
      });
      
      console.log('Payment permanent failure:', message.bookingId, paymentResult.failure_code);
      // Don't throw - message successfully processed (just failed payment)
      // Message will be deleted from queue
      
    } else {
      // Temporary: Retry message
      throw new Error(`Temporary payment failure: ${paymentResult.failure_code}`);
      // → Message stays in queue
      // → Worker crashes/resumes
      // → SQS re-delivers
    }
  }
}

async function updateBookingFailed(bookingId, reason) {
  const booking = await db.query('SELECT * FROM bookings WHERE id = $1', [bookingId]);
  const seats = await db.query('SELECT id FROM booking_seats WHERE booking_id = $1', [bookingId]);
  
  await db.query('BEGIN');
  
  await db.query(
    `UPDATE bookings SET status = 'failed', updated_at = NOW() WHERE id = $1`,
    [bookingId]
  );
  
  await db.query(
    `UPDATE seats SET status = 'available', held_by = NULL, held_until = NULL, version = version + 1
     WHERE id = ANY($1::bigint[])`,
    [seats.rows.map(s => s.id)]
  );
  
  await db.query('COMMIT');
}
```

---

## Edge Cases & Handling

### Edge Case 1: API Crashes After SQS Publish But Before Responding

```
Timeline:
T+0ms: API receives POST /bookings/confirm-payment
T+5ms: API holds seats in Redis
T+10ms: API creates booking record (status='pending')
T+15ms: API publishes to SQS
T+16ms: CRASH! Server goes down
T+17ms: API connection drops, response never sent to user

User Experience:
  - Clicked "Pay"
  - Spinner shows for 30 seconds
  - Connection timeout error
  - User thinks booking failed

Backend State:
  - Booking record: created, status='pending'
  - Seats: held (Redis + DB)
  - SQS message: queued, waiting for processing

Recovery:
  - Message sits in SQS for up to 5 minutes (default retention)
  - Worker eventually processes it
  - Payment goes through
  - Booking confirmed

UX Problem:
  - User thinks booking failed but it actually succeeds
  - User might manually create duplicate booking
  - → Could double-charge if not careful

Solution:
  1. Client-side: Retry with same idempotency_key
  2. Razorpay: Idempotency prevents duplicate charges
  3. App: Show "Processing - check email" message instead of error
  4. Email: Send confirmation when payment completed
```

### Edge Case 2: Payment Gateway Returns Timeout (Neither Success Nor Failure)

```
Scenario:
  Razorpay payment call takes 5 minutes to respond
  (or never responds before timeout)

Worker Decision: What happened?
  - Did payment go through? (Unknown)
  - Should I retry? (If I do, might double-charge)

Solution: Idempotency + Query Gateway

async function handlePaymentTimeout() {
  const timeout = 30000;  // 30 seconds
  let paymentResult;
  
  try {
    paymentResult = await razorpay.charges.create({
      amount: message.totalAmount,
      idempotency_key: message.idempotencyKey,
      ...
    });
  } catch (error) {
    if (error.code === 'TIMEOUT') {
      // Payment may or may not have been created
      // Query Razorpay API to check status
      
      try {
        const status = await razorpay.idempotency.check(message.idempotencyKey);
        
        if (status.found) {
          // Payment was created with this idempotency key
          paymentResult = status.charge;
          // Continue as if payment succeeded
        } else {
          // Payment was NOT created
          // Safe to retry
          throw error;
        }
      } catch (queryError) {
        // Can't determine status - retry and trust idempotency
        throw error;
      }
    }
  }
}
```

### Edge Case 3: Duplicate Message Delivery

```
Scenario:
  - Worker processes payment, bookings.status → 'confirmed'
  - Worker tries to delete message from SQS
  - Network error: DELETE request lost
  - SQS still has message (delete never confirmed)
  - Visibility timeout expires
  - Another worker gets same message

Timeline:
T+0s: Worker A processes message
      - Calls Razorpay: SUCCESS
      - Updates booking: confirmed
      - DELETE message fails (network error)
T+30s: Visibility timeout expires
T+30s: Worker B receives same message
       - Calls Razorpay with same idempotency_key
       - Razorpay: "Already processed, returning same result"
       - Worker B checks booking status: ALREADY confirmed
       - Worker B ignores (returns early)

Result:
  - No double-charge (idempotency key in Razorpay)
  - Booking not re-confirmed (checked status first)
  - Message eventually deleted (or expires in queue)
  - Duplicate handled safely
```

### Edge Case 4: SQS Message Retention Expires

```
Default SQS retention: 4 days

If worker crashes for 4+ days:
  - Message automatically deleted from SQS
  - Booking stuck in 'pending' status
  - User never gets confirmation (or sees failure)
  - Seats held forever (held_until never reached? No, cron job releases them)

Problem: User doesn't know what happened
Solution: Implement SQS monitor

async function monitorStalePendingBookings() {
  // Every 5 minutes, check for bookings stuck in 'pending' for >30 minutes
  const staleBookings = await db.query(`
    SELECT id, user_id, created_at
    FROM bookings
    WHERE status = 'pending'
    AND created_at < NOW() - INTERVAL '30 minutes'
  `);
  
  for (const booking of staleBookings) {
    // Check SQS - is message still there?
    // If message gone and booking pending, payment failed
    
    await db.query(
      `UPDATE bookings SET status = 'failed' WHERE id = $1`,
      [booking.id]
    );
    
    // Notify user
    await sendSMS({
      to: booking.user_phone,
      message: `Booking ${booking.id} timed out. Seats released. Please try again.`
    });
  }
}

// Also: Release expired holds
async function releaseExpiredHolds() {
  await db.query(`
    UPDATE seats
    SET status = 'available', held_by = NULL, held_until = NULL, version = version + 1
    WHERE status = 'held' AND held_until < NOW()
  `);
}
```

---

## SQS Configuration

### Queue Settings

```
Queue URL: https://sqs.ap-south-1.amazonaws.com/123456789/payment-queue

MessageRetentionPeriod: 240 (4 days)
  Why 4 days?
    - Gives workers time to recover from crashes
    - Prevents message loss during extended outages
    - After 4 days, assume payment failed and clean up

VisibilityTimeout: 30 (seconds)
  Why 30 seconds?
    - Typical payment processing: 1-5 seconds
    - Slow gateway: 10-15 seconds
    - GC pause: 1-2 seconds
    - 30s is 2-3x expected time = safe to auto-retry
    
    Too short (<10s)?
      - Worker crashes mid-process
      - Message re-delivered before worker fully crashed
      - Another worker starts duplicate processing
      - Idempotency saves us but adds latency
    
    Too long (>60s)?
      - Message stuck for 60s before retry
      - During peak, payment queue backlog grows (bad for UX)
      - User waits too long for confirmation

MaxReceiveCount: 3 (retry limit)
  Why 3?
    - First attempt: Network hiccup, gateway down
    - Second attempt: Gateway recovering, payment processes
    - Third attempt: If still failing, likely permanent error
    - After 3: Move to DLQ for manual investigation
    
    Too low (1)?
      - One gateway timeout → DLQ (premature)
      - High false-positive rate for failures
    
    Too high (10)?
      - Retry storms during gateway outages
      - Message in queue for hours
      - User waits forever for confirmation

DeadLetterQueue: payment-dlq
  - Receives messages after 3 failed attempts
  - Monitored by CloudWatch alarm
  - Alert: "Payment processing failure - manual investigation needed"
  - Investigate manually in DLQ: why did 3 retries fail?

ReceiveMessageWaitTimeSeconds: 20 (long polling)
  Why 20s?
    - Worker waits up to 20s for messages to arrive
    - If queue empty, waits instead of spinning
    - Reduces CPU usage, saves money on Fargate
    - When message arrives, returns immediately (not 20s later)
```

### DLQ Monitoring

```javascript
async function monitorDeadLetterQueue() {
  // Every 1 minute, check DLQ
  const dlqMessages = await sqs.receiveMessage({
    QueueUrl: DLQ_URL,
    MaxNumberOfMessages: 1
  });
  
  if (dlqMessages.Messages?.length > 0) {
    const message = dlqMessages.Messages[0];
    
    // Alert operators
    await sendAlert({
      channel: 'slack',
      message: `⚠️ Payment processing failure (DLQ)\n
        Booking: ${message.Body.bookingId}
        User: ${message.Body.userId}
        Amount: ${message.Body.totalAmount}
        Attempts: ${message.Attributes.ApproximateReceiveCount}`,
      severity: 'HIGH'
    });
    
    // Log for investigation
    await db.query(
      `INSERT INTO dlq_logs (queue_name, message, error_count, created_at)
       VALUES ($1, $2, $3, NOW())`,
      ['payment-queue', message.Body, message.Attributes.ApproximateReceiveCount]
    );
    
    // Don't auto-delete DLQ messages - keep for manual review
  }
}
```

---

## Performance Numbers

### Latency Breakdown

```
Synchronous Payment Flow (FAILS):
  - Seat hold: 20ms
  - Booking creation: 10ms
  - Payment call: 800ms (average)
  - Update booking: 10ms
  - Update seats: 10ms
  - Response: 5ms
  TOTAL: 855ms (SLA = 500ms) ❌ FAILS

Async Payment Flow (WORKS):
  - Seat hold: 20ms
  - Booking creation: 10ms
  - SQS publish: 5ms
  - Response: 5ms
  TOTAL: 40ms (SLA = 500ms) ✅ PASSES
  
  [Meanwhile in background]
  - Worker payment call: 800ms
  - Worker booking update: 10ms
  - Worker seat update: 10ms
  - Worker notifications: 500ms
  TOTAL: 1320ms (not blocking user)
```

### Throughput Comparison

```
16,667 RPS Peak:
  - Seat selection reads (70%): 11,667 RPS
    Cache hit → 1-2ms: Instant ✅
  
  - Booking/hold (20%): 3,333 RPS
    Async → 40ms: Queue handles ✅
    DB connections: 3,333 × 40ms / 1000ms = 133 connections (out of 500)
  
  - Payment confirmation (10%): 1,667 RPS
    Async worker → No impact on API ✅

Result: System sustainable
```

### Cost Impact

```
Without async queue (sync payment):
  - 6 API servers must handle all 1,667 payment requests simultaneously
  - Each holds connection for 800ms average
  - High contention → More servers needed → $200/month extra

With async queue (recommended):
  - API servers: 6 (same)
  - Payment workers: 10-50 Fargate tasks ($73/month)
  - SQS queue: <$1/month
  
Result: Saves money, scales better
```

---

## Monitoring & Alerts

```javascript
// Alert: Payment processing lag
async function monitorPaymentLag() {
  const oldestMessage = await sqs.getQueueAttributes({
    QueueUrl: PAYMENT_QUEUE_URL,
    AttributeNames: ['ApproximateAgeOfOldestMessage']
  });
  
  if (oldestMessage.Attributes.ApproximateAgeOfOldestMessage > 60) {
    ALERT('Payment queue lag > 60s - workers are slow');
  }
}

// Alert: DLQ failures
async function monitorDLQ() {
  const dlqAttributes = await sqs.getQueueAttributes({
    QueueUrl: DLQ_URL,
    AttributeNames: ['ApproximateNumberOfMessages']
  });
  
  if (dlqAttributes.Attributes.ApproximateNumberOfMessages > 10) {
    ALERT(`${dlqAttributes.Attributes.ApproximateNumberOfMessages} messages in DLQ`);
  }
}

// Alert: Stale pending bookings
async function monitorStalePending() {
  const staleCount = await db.query(`
    SELECT COUNT(*) FROM bookings 
    WHERE status = 'pending' AND created_at < NOW() - INTERVAL '30 minutes'
  `);
  
  if (staleCount.rows[0].count > 100) {
    ALERT('100+ stale pending bookings - queue processor failure?');
  }
}
```

---

## Conclusion

**Async SQS Pattern**:
1. ✅ Decouples payment calls from API response time
2. ✅ Scales independently (workers ≠ API servers)
3. ✅ Handles gateway timeouts gracefully (retry + idempotency)
4. ✅ Prevents connection pool exhaustion
5. ✅ Reduces API latency from 800ms to 40ms
6. ✅ Improves UX (immediate response + email confirmation)
7. ✅ Cost-effective (SQS + Fargate << extra EC2 servers)

**SQS Config**:
- Visibility Timeout: 30s (retry protection)
- Max Receive Count: 3 (before DLQ)
- DLQ Monitoring: Auto-alert on failures
- Message Retention: 4 days (recovery window)

**Result**: System handles 16,667 RPS peak with zero connection pool exhaustion.

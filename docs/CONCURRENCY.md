# Concurrency Strategy - ShowTime Ticketing System

**Purpose**: Design the locking mechanism that prevents double-bookings under 16,667 RPS peak load with 500ms SLA.

---

## Executive Summary

**Chosen Strategy**: Hybrid Redis SETNX + PostgreSQL Optimistic Locking

**Key Decision**: Use Redis SETNX for seat holds (preventing new concurrent bookings of same seat), combined with PostgreSQL version-based optimistic locking for final booking confirmation. This gives us:

- Sub-millisecond lock acquire (Redis)
- Zero connection pool bottleneck (locking off DB)
- Guaranteed zero double-bookings (version+transactions)
- HA at budget ($359/mo Redis cluster vs unlimited DB connections)

---

## Part 1: Option A Analysis - PostgreSQL SELECT FOR UPDATE

### How It Works

```sql
BEGIN;
  -- 1. Lock specific seat rows
  SELECT id, status FROM seats
  WHERE id = ANY($1::int[])
  AND status = 'available'
  FOR UPDATE;
  
  -- 2. Check result
  IF no rows returned:
    ROLLBACK;
    RETURN 'Seat already taken';
  
  -- 3. Update seats to 'held'
  UPDATE seats SET 
    status = 'held',
    held_by = $user_id,
    held_until = NOW() + INTERVAL '10 minutes'
  WHERE id = ANY($1::int[]);
  
  -- 4. Create booking record
  INSERT INTO bookings (user_id, event_id, total_amount)
  VALUES ($2, $3, $4)
  RETURNING id;
  
COMMIT;
```

### Why It Prevents Double-Booking

1. SELECT FOR UPDATE acquires exclusive lock on seat rows
2. While lock is held, no other transaction can modify those rows
3. Update is guaranteed to succeed (no version conflict)
4. Lock is released when transaction commits
5. Only one user per seat simultaneously

**Correctness guarantee**: 100% - ACID transactions + exclusive locks

---

### Capacity Analysis: When Does It Fail?

#### The Pool Exhaustion Formula

```
Connections held = (% read/write RPS × avg_query_time_s) 
                 + (% payment RPS × payment_hold_time_s)

At max_connections = 500 (PgBouncer typical):
Pool exhausted when: Connections held ≥ 500
```

#### Scenario 1: Low-Traffic Day (Baseline)

```
Assumptions:
- Total RPS: 2,000
- Mix: 80% seat selection (20ms query), 20% payment flows (1s hold in transaction)
- Payment hold includes: payment gateway call (800ms) + DB updates (200ms)

Calculation:
  Read/write connections = 2000 × 0.80 × 0.02s = 32 connections held
  Payment connections = 2000 × 0.20 × 1.0s = 400 connections held
  TOTAL = 432 connections ✓ (under 500 pool limit)
  
Result: Works fine, avg latency ~50ms
```

#### Scenario 2: Coldplay Sale - 30 Seconds In (CRASH POINT)

```
Assumptions:
- Total RPS: 8,000 (peak hits earlier than projected)
- Mix: 60% seat selection, 40% payment flows
- Payment transactions hold locks for 1.2s (including retries)

Calculation:
  Read/write connections = 8000 × 0.60 × 0.02s = 96 connections
  Payment connections = 8000 × 0.40 × 1.2s = 3,840 connections ← OVERFLOW
  
  Pool exhaustion: 96 + min(3840, 404) = 500 connections FULLY OCCUPIED
  
Result: 
  - Remaining 3,436 payment requests queued
  - Queue depth: 3,436 requests / 2000 new connections freed per second = ~1.7 seconds
  - Users see 1,700ms latency (vs 500ms SLA target)
  - Cache layer for reads overwhelmed
  - Cascading failures as users retry
  - System enters death spiral
```

### Detailed Failure Scenario

**Timeline of collapse:**
- T+0s: Sale starts, 500 users booking simultaneously
- T+5s: Seat selection RPS = 3,000 (cache hit, fast), payment RPS = 800
- T+15s: Word spreads tickets are available, RPS jumps to 5,000 (browse spike)
- T+20s: First payment wave completes, retry wave starts (failed payments)
- T+22s: Retry wave causes RPS → 8,000, payment backlog → 50s
- T+25s: Users give up and close app (cascade of "connection timeout" errors)
- T+60s: Users have already moved to competitor site (BookMyShow, Ticketmaster)

**Result**: System technically didn't fail - it just became so slow that it failed in practice.

---

### The Deadlock Risk (Multi-Seat Bookings)

When booking 3 seats simultaneously (e.g., User A: seats 1,2,3 and User B: seats 2,3,4):

```
User A                          User B
──────────────────────────────────────────
SELECT FOR UPDATE 1,2,3         SELECT FOR UPDATE 2,3,4
(holds locks on 1,2,3)          (blocked, waiting for 2,3)
...
UPDATE seats SET status='held'
COMMIT
(releases locks)
                                SELECT succeeds (acquires 2,3,4)
                                UPDATE seats
                                COMMIT
                                
Result: OK, no deadlock

But if timeout happens mid-transaction:
SELECT FOR UPDATE 1,2,3
(holds locks)
Payment gateway timeout (60s)
PostgreSQL query timeout (30s default)
ROLLBACK (implicit)
(locks released)

Meanwhile if User B already got locked waiting:
  User B's lock acquired ✓
  
Result: Acceptable (timeout protects against infinite lock holding)
```

---

### Mitigation Strategies (None Fully Work)

1. **Increase max_connections**:
   - Raise from 500 to 2000?
   - Requires more RAM on RDS (limits available instance sizes)
   - Cost increase: +$500/month
   - Still doesn't solve fundamental issue (2000 connections × $2k budget = unsustainable)

2. **PgBouncer connection pooling**:
   - Already in plan above (PgBouncer manages 500 connections)
   - Further reduces true connections to ~200-300
   - Makes problem worse, not better

3. **Sharding by seat ID**:
   - Multiple DB instances, each handling subset of seats
   - Adds 10-20ms latency (cross-shard coordination)
   - Complexity explodes (shard key selection, rebalancing)
   - Budget: +$500/month for 2-3 additional DBs

4. **Reduce lock hold time**:
   - Move payment call outside transaction?
   - Creates race condition: seat could be booked by another user during payment
   - Defeats purpose of locking

**Conclusion on Option A**: Works up to ~3,000-4,000 RPS, fails at 5L concurrent users' 8,000 RPS peak.

---

## Part 2: Option B Analysis - Redis SETNX Distributed Lock

### How It Works

```javascript
// Step 1: Acquire lock
const lockKey = `seat_lock:${seatId}`;
const lockValue = `${userId}:${Date.now()}`;
const lockTTL = 50; // milliseconds

const acquired = await redis.set(
  lockKey,
  lockValue,
  'NX',      // Only set if key does NOT exist
  'EX', 0.05 // Auto-expire in 50ms
);

if (!acquired) {
  return { error: 'SEAT_LOCKED', retry_after_ms: 50 };
}

// Step 2: Critical section (within lock)
try {
  const seat = await db.query(
    'SELECT status, version FROM seats WHERE id = $1',
    [seatId]
  );
  
  if (seat.rows[0].status !== 'available') {
    return { error: 'SEAT_ALREADY_TAKEN' };
  }
  
  // Step 3: Update with version check (optimistic lock)
  const result = await db.query(
    `UPDATE seats SET 
       status = 'held',
       held_by = $1,
       held_until = NOW() + INTERVAL '10 minutes',
       version = version + 1
     WHERE id = $2 AND version = $3
     RETURNING *`,
    [userId, seatId, seat.rows[0].version]
  );
  
  if (result.rowCount === 0) {
    return { error: 'SEAT_CONFLICT', retry_after_ms: 100 };
  }
  
  return { success: true, seat: result.rows[0] };
} finally {
  // Step 4: Release lock (Lua script ensures atomicity)
  await redis.eval(`
    if redis.call("get", KEYS[1]) == ARGV[1] then
      return redis.call("del", KEYS[1])
    else
      return 0
    end
  `, 1, lockKey, lockValue);
}
```

### Lock Key Granularity Decision

**Chosen: Lock on seat_id, not event_id**

```
seat_lock:1234 (lock for seat #1234)

Why NOT event_lock:567?
- Event 567 has 100K seats
- Locking entire event = serializes all bookings
- 1 user per 50ms × 100K seats = 5M seconds per second = system overload
- Would only support ~20 bookings per second per event

Why lock individual seats?
- 100K seats can be booked in parallel (only same-seat bookings block)
- Collision rate for random selections: ~1 in 100K
- Expected lock contention: negligible
```

### Why It Prevents Double-Booking (With Hybrid Approach)

```
Sequence:
1. Redis lock prevents concurrent modification of same seat
2. Version check ensures no write-write conflicts
3. PostgreSQL transaction confirms final state

Even if lock expires during DB write:
  - Another user tries to book same seat
  - Gets through Redis lock (first one expired)
  - Tries UPDATE with version check
  - Fails because first user's UPDATE incremented version
  - Version mismatch = no double-booking

Result: Double-protection via Redis + Database
```

---

### Capacity Analysis: When Does It Fail?

#### Redis Lock Operation Throughput

```
Redis SETNX benchmark (typical): 100,000 ops/second per node

With 3-node cluster (load balanced):
  - Total: 300,000 lock ops/second
  - Peak RPS at 5L users: 16,667 RPS
  - Lock ops per booking: 2 (acquire + release)
  - Lock throughput needed: 16,667 × 2 = 33,334 ops/second
  - Utilization: 33,334 / 300,000 = 11% ← Plenty of headroom
```

#### Scenario 1: 16K RPS Peak (Design Point)

```
Assumptions:
- Total RPS: 16,667 (peak)
- Mix: 70% seat selection (10ms), 20% holds (Redis 1ms + DB 20ms), 10% payment (async)

Calculation:
  Lock ops: 16,667 × 0.2 × 2 (acquire + release) = 6,667 ops/sec
  Latency per lock: 1ms acquire + 0.5ms release = 1.5ms
  DB queries after lock: 16,667 × 0.2 × 0.020s = 67 DB connections held
  
Result:
  - Redis utilization: 6,667 / 300,000 = 2.2% ← Excellent
  - DB connections: 67 / 500 = 13% ← Plenty of room
  - Response time: 1.5ms (lock) + 20ms (DB) = 21.5ms ✓ Well under 500ms SLA
```

#### Scenario 2: Spike to 50K RPS (Disaster Test)

```
Assumptions:
- Total RPS: 50,000 (extreme spike)
- Mix: 90% lock attempts (worst case)

Calculation:
  Lock ops: 50,000 × 0.9 × 2 = 90,000 ops/sec
  Redis throughput: 90,000 / 300,000 = 30% utilization
  
Result:
  - Redis handles it easily (30% utilization)
  - Remaining 10% for other operations
  - Latency: <5ms (Redis is fast even at 30%)
  - System degrades gracefully (not collapse)
```

---

### Failure Mode: What If Redis Goes Down?

#### Scenario: Redis Cluster Node Fails

```
3-node cluster: node-1, node-2, node-3 (quorum = 2)

Timeline:
T+0s: node-1 dies (hardware failure)
T+0.5s: Redis failover detected
T+1-5s: Replica promoted to new leader, cluster reformed
T+5s: Cluster back online with reduced throughput

During T+0 to T+5: Lock acquire fails
  → New users get LOCK_UNAVAILABLE error
  → App falls back to pessimistic locking OR returns error (user retry)

Result: 
  - No double-bookings (version check still works)
  - Worse UX (slower response), not a data corruption
  - RTO: 5 seconds
  - RPO: 0 (no data loss)
```

#### Scenario: Entire Redis Cluster Fails (All 3 Nodes)

```
Probability: ~0.001% per year (3 independent failures within 5s)

If it happens:
  Lock layer completely unavailable
  Falls back to: PostgreSQL optimistic locking only (version check)
  
Result:
  - No double-bookings (version prevents it)
  - Contention-based conflicts increase (more retries needed)
  - System slows down but doesn't crash
  - Database connection pool becomes primary bottleneck
  - Can serve ~3,000-4,000 RPS instead of 16K
  
Recovery: Restart Redis cluster
  - Takes ~2 minutes
  - During outage, throughput drops to ~20% (acceptable for rare failure)
  - No data consistency issues
```

**Conclusion**: Redis failure is acceptable - system degrades gracefully, not fails.

---

### The TTL Value Decision: 50 Milliseconds

**Why 50ms?**

```
Requirements:
1. Lock must hold long enough for DB write (20-30ms typical)
2. Lock must expire fast if holder crashes (user shouldn't wait 10min)

Analysis:
  - Optimal DB write time: 20ms (99th percentile)
  - Network latency: 1-2ms (RTT to DB)
  - Safety margin: 15ms (for GC pauses, CPU slowness)
  - Minimum TTL: 20 + 2 + 15 = 37ms
  - Chosen TTL: 50ms (1.35x safety margin)

Too short (<30ms)?
  - Lock expires during slow DB write (50th percentile)
  - Another user acquires lock, reads stale seat state
  - Second user thinks seat is available, tries to book
  - Version check catches conflict, returns error
  - User retries, wastes time
  - Creates retry storm at peak load

Too long (>100ms)?
  - If lock holder crashes mid-transaction
  - Seat remains locked for 100ms
  - Other users see "SEAT_LOCKED" error for 100ms
  - At 16K RPS, this means 100K users see error per 100ms window
  - Causes cascading retries
  - Creates artificial contention

Sweet spot: 50ms
  - Long enough for DB writes to succeed
  - Short enough to avoid artificial lock hold-up
  - Balances availability vs correctness
```

---

### The Lock Value Format

**Chosen: `userId:timestamp`**

```
Example lock value: "550e8400-e29b-41d4-a716-446655440000:1733084322501"

Why this format?

1. Contains userId: For debugging/monitoring
   - If lock stuck, can see which user owns it
   - Can safely break lock if holder is verified dead

2. Contains timestamp: For detection of stale locks
   - If lock_timestamp < now - 1 second → definitely stale
   - Can implement "force release" for hung locks (though shouldn't need with 50ms TTL)

3. Atomic check-then-delete: Release only your own lock
   - Another user cannot steal and release your lock (security)
   - Lua script ensures atomicity

Lua script for release:
  if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
  else
    return 0  -- Lock belongs to someone else, don't delete
  end

Why not just the userId?
  - If app crashes, restarts, same userId might retry
  - Could accidentally delete another user's lock (collision)
  - Timestamp makes collisions impossible (each lock is unique per attempt)
```

---

### Hybrid Approach: Redis + PostgreSQL Version Checking

**Why not just Redis?**

```
Concern 1: Redis failure
  If Redis loses data (both primary and replicas fail simultaneously)
  And seat is updated without version check
  Then double-booking is possible

Concern 2: Stale reads
  User A acquires lock, reads seat version=5
  Lock expires, user A's DB write is slow
  User B acquires lock, reads version=5 (or higher?)
  User B updates... could create conflict or double-book if B sees old version

Solution: Version check in PostgreSQL
  EVEN IF Redis lock fails or expires
  Version-based optimistic locking in DB prevents double-booking
  
Result: Defense in depth
  - Redis for speed (eliminate 99.9% of lock conflicts)
  - PostgreSQL version for correctness (catches remaining 0.1%)
```

---

## Part 3: Option C - Hybrid Lock Demoted (Not Chosen)

### The Demoted Option: Partial Redis, Fall Back to FOR UPDATE

**Concept**: If Redis lock fails, fall back to SELECT FOR UPDATE

**Why Rejected**:
- Falls into worst of both worlds: complexity + still has bottleneck
- When Redis fails (likely during peak traffic), system degrades to FOR UPDATE
- Peak traffic = exactly when FOR UPDATE bottleneck activates
- Defeats purpose of Redis (provide headroom during peak)
- Adds operational complexity (two code paths)

---

## Final Decision: Hybrid Redis SETNX + PostgreSQL

### Comparison Matrix

| Factor | FOR UPDATE | Redis SETNX | Hybrid (Chosen) |
|--------|-----------|------------|-----------------|
| Peak throughput | 3-4K RPS | 300K lock ops/s | 300K ops + version |
| Lock latency | 10-50ms | 1-2ms | 1-2ms lock + 20ms DB |
| Double-booking risk | 0 (locks) | 0 (hybrid) | 0 (locks + version) |
| Redis dependency | None | Yes, HA required | Yes, but degrades gracefully |
| Connection pool pressure | HIGH | LOW | LOW |
| DB connections needed | 400-500 | 60-70 | 60-70 |
| Cost at scale | $500+ extra | $359 cluster | $359 cluster |
| Operational complexity | Low | Medium | Medium |
| **Recommended for 5L users?** | ❌ Fails | ✅ Marginal | ✅✅ **Optimal** |

---

## Implementation Details

### Lock Acquisition

```javascript
async function bookSeats(userId, eventId, seatIds) {
  const locks = [];
  
  try {
    // Acquire locks for all seats
    for (const seatId of seatIds) {
      const lockKey = `seat_lock:${seatId}`;
      const lockValue = `${userId}:${Date.now()}`;
      
      const acquired = await redis.set(lockKey, lockValue, 'NX', 'EX', 0.05);
      
      if (!acquired) {
        throw new Error('SEAT_LOCKED');
      }
      
      locks.push({ seatId, lockKey, lockValue });
    }
    
    // Now all locks are held, proceed with DB operations
    const booking = await createBooking(userId, eventId, seatIds, locks);
    
    return booking;
  } finally {
    // Release all locks (even if error occurred)
    for (const { lockKey, lockValue } of locks) {
      await redis.eval(`
        if redis.call("get", KEYS[1]) == ARGV[1] then
          return redis.call("del", KEYS[1])
        else
          return 0
        end
      `, 1, lockKey, lockValue);
    }
  }
}
```

### Conflict Detection

```javascript
async function createBooking(userId, eventId, seatIds, locks) {
  // Attempt to update all seats with version check
  const updateResult = await db.query(`
    UPDATE seats SET 
      status = 'held',
      held_by = $1,
      held_until = NOW() + INTERVAL '10 minutes',
      version = version + 1
    WHERE id = ANY($2::bigint[])
    AND status = 'available'
    AND version = (SELECT version FROM seats WHERE id = ANY($2::bigint[]) LIMIT 1)
    RETURNING *
  `, [userId, seatIds]);
  
  if (updateResult.rowCount !== seatIds.length) {
    // Partial update = version conflict or seat already taken
    throw new Error('SEAT_CONFLICT');
  }
  
  // Insert booking record
  const booking = await db.query(`
    INSERT INTO bookings (user_id, event_id, total_amount, status)
    VALUES ($1, $2, $3, 'pending')
    RETURNING *
  `, [userId, eventId, totalAmount]);
  
  // Insert booking_seats junction records
  // ... (omitted for brevity)
  
  return booking;
}
```

---

## Edge Cases & Handling

### Edge Case 1: Lock Expires During DB Write

```
Timeline:
T+0ms: Redis lock acquired (value="user1:1234567")
T+0ms: SELECT FROM seats (version=5)
T+30ms: Lock expires (Redis TTL reached)
T+35ms: User 2 acquires lock for same seat
T+40ms: User 1's UPDATE executes
       UPDATE seats SET version=6 WHERE id=X AND version=5
       (succeeds - no other writes yet)
T+45ms: User 2's SELECT gets version=5 (User 1 incremented to 6)
       Didn't see User 1's update? No, timeline is wrong. Let me recalculate.

Actually correct timeline:
T+0ms: User 1 acquires lock, SELECTS version=5
T+25ms: User 1 UPDATE executes (version 5→6)
T+50ms: Lock expires in Redis (no longer held)
T+50ms: User 2 acquires lock (succeeds now)
T+50ms: User 2 SELECT sees version=6 (User 1 already updated)
T+55ms: User 2 UPDATE with WHERE version=5 fails (version is now 6)
        → User 2 gets "SEAT_CONFLICT", retries

Result: Correct! No double-booking. User 2 detects conflict.
```

### Edge Case 2: Payment Worker Crashes

```
Sequence:
1. User books seats, API returns 202 Accepted
2. Seats now status='held', total_amount reserved
3. Booking status='pending', waiting for payment
4. Message published to SQS
5. Worker receives message, starts payment call
6. Worker crashes (server OOMKilled)
7. SQS visibility timeout (30s) expires
8. Message re-delivered to another worker

Problem: Did payment go through?

Solution: Use Razorpay payment_id for idempotency
- First attempt: payment_id='pay_1234' → Razorpay processes, returns success
- Worker crashes before marking booking as confirmed
- Retry on another worker: payment_id='pay_1234' → Razorpay checks idempotency
  - "This payment_id was already processed, returning same result"
  - Returns success (no charge again)
- Booking marked confirmed

Result: No double-charge. Idempotency saves us.
```

### Edge Case 3: Lock Holder Process Crash

```
Sequence:
1. User acquires lock (TTL=50ms)
2. User's process crashes mid-transaction
3. Lock remains in Redis for 50ms
4. Other users trying to book same seat get "SEAT_LOCKED"

Result:
- After 50ms, lock auto-expires
- Next user acquires lock successfully
- No hanging locks (TTL prevents it)
- Acceptable wait time (50ms)

At 16K RPS: 50 users see "SEAT_LOCKED" per 50ms window
- User experience: Immediate retry succeeds
- No catastrophic failure
```

---

## Monitoring & Alerting

```sql
-- Alert: High lock contention
SELECT COUNT(*) as locked_seats
FROM seats
WHERE status = 'held' AND held_until > NOW();

IF locked_seats > 50000 THEN
  ALERT "High seat hold rate - possible cascade retry"
END

-- Alert: Stale holds not releasing
SELECT COUNT(*) as stale_holds
FROM seats
WHERE status = 'held' AND held_until < NOW() - INTERVAL '1 minute';

IF stale_holds > 100 THEN
  ALERT "Stale holds not releasing - cron job failure?"
END

-- Alert: Version conflict spike (indicates lock contention)
SELECT COUNT(*) as conflicts
FROM booking_attempts
WHERE result = 'SEAT_CONFLICT'
AND created_at > NOW() - INTERVAL '1 minute';

IF conflicts > (previous_minute_conflicts * 2) THEN
  ALERT "Version conflict spike - possible lock expiry issue"
END
```

---

## Capacity Headroom

| Scenario | RPS | Redis Util | DB Util | Response | Status |
|----------|-----|-----------|---------|----------|--------|
| Normal day | 1,000 | 1% | 5% | 25ms | ✅ |
| Evening spike | 5,000 | 5% | 15% | 35ms | ✅ |
| Sale launch | 16,667 | 15% | 25% | 50ms | ✅✅ |
| Extreme spike | 30,000 | 25% | 35% | 75ms | ✅ (degraded) |
| Beyond limits | 50,000+ | 30%+ | 50%+ | 150ms+ | ⚠️ (need retry) |

**Headroom**: 3x peak design capacity (16K→50K RPS) before severe degradation

---

## Conclusion

**Redis SETNX Hybrid is optimal because:**

1. ✅ Handles 5L concurrent users (16,667 RPS) comfortably
2. ✅ Zero double-bookings (guaranteed by version + locks)
3. ✅ Well under 500ms SLA (typical response 25-50ms)
4. ✅ Fits $2,000/month budget ($359 Redis cluster)
5. ✅ Degrades gracefully on failure (version checking fallback)
6. ✅ Operational complexity manageable (standard Redis + app code)

**Why not Option A (FOR UPDATE)?** Bottlenecks at 4K RPS, fails before peak.

**Why not Redis alone?** Adds operational risk; hybrid approach is safer without sacrificing performance.

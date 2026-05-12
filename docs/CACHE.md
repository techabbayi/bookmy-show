# Cache Design - ShowTime Ticketing System

**Purpose**: Design a multi-layer Redis cache strategy that reduces database load by 95% while maintaining acceptable staleness for each data type.

---

## Cache Strategy Overview

**Principle**: Cache aggressively for read-heavy data, never cache concurrent-write data.

```
Concurrency Safety Matrix:

                    | Never Changes | Rarely Changes | Frequently Changes
--------------------|---------------|----------------|-------------------
Individual Seat     |       -       |        -       |   ❌ NEVER CACHE
Availability Count  |       -       |   ✅ Cache 30s  |        -
Seat Map Layout     |   ✅ Cache 24h |        -       |        -
Event Details       |   ✅ Cache 1h  |        -       |        -
User Booking List   |       -       |   ⚠️ Cache 5s   |        -
```

---

## Cache Entry Definitions

### 1. Event Details Cache (Static Until Sale Ends)

**Cache Key**: `event:{eventId}:details`

**Value** (JSON):
```json
{
  "id": 123,
  "name": "Coldplay Mumbai Concert",
  "artist": "Coldplay",
  "venue": {
    "id": 1,
    "name": "DY Patil Stadium",
    "city": "Mumbai"
  },
  "eventDate": "2025-05-20T18:00:00Z",
  "saleStartTime": "2025-05-20T12:00:00Z",
  "saleEndTime": "2025-05-21T00:00:00Z",
  "status": "on_sale",
  "totalSeats": 100000,
  "category": "Music",
  "language": "English",
  "priceRange": { "min": 500, "max": 5000 }
}
```

**TTL**: 3600 seconds (1 hour)

**Why 1 hour?**
- Event details rarely change during active sale
- If name/artist corrected, 1 hour stale data acceptable
- During sale phase (typical 12-48 hours), cache is fresh
- Recomputed only hourly = 99% cache hit rate

**Invalidation Trigger**: 
```
ON UPDATE events
  SET cache_key = "event:{eventId}:details"
  PUBLISH redis_channel "cache_invalidate"
  → DELETE redis key immediately
```

**Update frequency**: <1 per event during entire sale (correction or status change)

**Cache Hit Rate**: 99%+ (most queries are reads, not updates)

**DB Query Saved Per Hit**: SELECT 1 table × ~2ms = 2ms saved

---

### 2. Seat Availability Count (Per Category, Per Event)

**Cache Key**: `availability:{eventId}:{category}`

**Value** (Integer):
```
{
  "available": 2500,
  "held": 1200,
  "booked": 3000,
  "category": "General",
  "lastUpdated": 1733084322
}
```

**TTL**: 30 seconds

**Why 30 seconds?**

```
Analysis of staleness impact:

If cache says "2,500 available" but true count is 2,400:
  - User sees 2,500, enters checkout
  - At payment, real count is 2,400
  - 99 seats actually taken, 2,400 still available
  - User gets one of the 2,400 → Success (no issue)

If cache says "50 available" but true count is 100:
  - Better UX (conservative estimate)
  - User thinks "few seats left", hurries purchase
  - No negative impact

Stale count acceptable for: 30-60 seconds
  - At 16K RPS browse throughput
  - Every user browses 2-3 times = 50K read requests
  - 30s cache = 1 DB query per 30,000 reads = 99.996% cache hit rate
  - DB load reduction: ~500 queries/sec → 0.02 queries/sec (99.996% reduction)

Stale count NOT acceptable for: >60 seconds
  - Users might give up if count looks wrong
  - "Says 10,000 seats left, been waiting 2 min, probably error"

Too short (<10s)?
  - Cache misses increase: 6 updates per second = lots of DB queries
  - At 50K reads/30s = 1,667 reads/sec
  - 30s cache: 1 miss per 30sec window = low miss rate
  - 10s cache: 1 miss per 10sec window = 3x more DB queries
  - Unnecessary strain
```

**Invalidation Trigger**:
```javascript
// When any seat status changes for this event+category:
async function updateSeatStatus(seatId, newStatus) {
  // 1. Update database
  const seat = await db.query(`
    UPDATE seats SET status = $1, version = version + 1
    WHERE id = $2
    RETURNING event_id, category
  `, [newStatus, seatId]);
  
  // 2. Immediately invalidate cache
  const {event_id, category} = seat.rows[0];
  const cacheKey = `availability:${event_id}:${category}`;
  await redis.del(cacheKey);  // Delete immediately
  
  // 3. Next read will:
  //    - Query fresh count from DB
  //    - Repopulate cache with 30s TTL
}
```

**Update frequency**: ~1 per second per event (random seats being booked/released)

**Cache Hit Rate**: 96-98% (constant updates but 30s window absorbs them)

**DB Query Saved Per Hit**: SELECT COUNT(*) WHERE event_id=X AND category=Y AND status='available' × ~5ms = 5ms saved

**Critical Note**: This is NOT a hard requirement to update immediately. TTL-only expiry (no event-driven invalidation) also acceptable at cost of worse accuracy:
- TTL-only: All users see count for full 30s (including stale values)
- Event-driven: Users see fresh count within 50ms of any change

**Recommendation**: Event-driven invalidation worth the extra Redis writes because seat availability is the primary conversion driver.

---

### 3. Seat Map Layout (Static Per Event)

**Cache Key**: `seatmap:{eventId}`

**Value** (Nested JSON):
```json
{
  "sections": [
    {
      "name": "Block A",
      "rows": [
        {
          "id": "A-1",
          "seats": [
            {"id": 1001, "row": "A", "number": "1", "category": "General", "price": 500},
            {"id": 1002, "row": "A", "number": "2", "category": "General", "price": 500},
            ...
          ]
        }
      ]
    }
  ],
  "totalSeats": 100000,
  "createdAt": 1733084322
}
```

**TTL**: 86400 seconds (24 hours)

**Why 24 hours?**
- Seat map is immutable once event is created
- Venue doesn't change layouts mid-sale
- Even if 1 seat is unavailable, user can still browse full map
- 24h TTL = essentially "till event ends"

**Invalidation Trigger**:
```javascript
// Only on event cancellation or completion
ON event cancellation:
  DELETE redis key: "seatmap:{eventId}"
  → Force refresh on next browse
```

**Update frequency**: 0 (never changes)

**Cache Hit Rate**: 99.9%+ (truly static)

**DB Query Saved Per Hit**: 
```sql
SELECT * FROM seats WHERE event_id = $1 ORDER BY section, row, number
-- 100K seats × ~5 seconds to query = huge savings
```

**Critical Design**: This cache is crucial for performance. On first browse of event, if seatmap isn't cached, querying 100K seat rows from DB takes ~5 seconds. If 10,000 users browse simultaneously without cache, DB crashes. **This must be cached and prepopulated.**

---

### 4. User Booking History (Per User, Semi-Static)

**Cache Key**: `user_bookings:{userId}`

**Value**:
```json
{
  "bookings": [
    {
      "bookingId": "550e8400-e29b-41d4-a716-446655440000",
      "eventName": "Coldplay",
      "eventDate": "2025-05-20T18:00:00Z",
      "status": "confirmed",
      "totalAmount": 2000,
      "seats": ["A-1", "A-2"]
    }
  ],
  "lastUpdated": 1733084322
}
```

**TTL**: 300 seconds (5 minutes)

**Why 5 minutes?**
- User rarely refreshes "My Bookings" frequently
- New bookings appear within 5 minutes (acceptable)
- If user buys ticket and immediately refreshes, might show pending state (which updates within 30s anyway)

**Invalidation Trigger**:
```javascript
// When user creates new booking
ON INSERT INTO bookings WHERE user_id = $1:
  DELETE redis key: "user_bookings:{userId}"
  
// When booking status changes
ON UPDATE bookings WHERE user_id = $1:
  DELETE redis key: "user_bookings:{userId}"
```

**Update frequency**: Low (user books 1-2 events per month, checks status ~5 times per event)

**Cache Hit Rate**: 90%+ (most views are without changes)

**DB Query Saved Per Hit**: 
```sql
SELECT * FROM bookings WHERE user_id = $1 ORDER BY created_at DESC LIMIT 50
-- 1-2ms query
```

**Design Note**: This cache is lower priority. If it misses, user sees slightly outdated status (they'll refresh anyway). Not critical for system stability.

---

## Data That MUST NEVER Be Cached

### Individual Seat Status ❌

**Why Not?**

```
Scenario: Two users see same seat as 'available' in cache

Timeline:
T+0: User A sees seat#1234 in cache: status='available'
T+0: User B sees seat#1234 in cache: status='available'
T+5ms: User A's booking succeeds, seat → 'booked'
       Cache NOT updated (mistake: we cached individual seat)
T+5ms: User B's booking attempt sends to backend
T+10ms: User B's code checks seat in cache: status='available' ✓
        User B proceeds with booking (thinks seat is free)
T+15ms: User B's database UPDATE tries to book same seat
        BUT User A already booked it (5ms ago)
        
Result: Double-booking (catastrophic failure)
```

**Correct approach**: Never cache individual seat status

```
Instead:
- Cache availability COUNTS (aggregate numbers)
- Cache seat MAP structure (immutable layout)
- Read individual seat status ALWAYS from:
  - Redis lock (if being held for current user)
  - Database version column (source of truth)
```

---

### Payment Status ❌

**Why Not?**

```
Cached state: booking_status = 'pending'
Real state: payment_status = 'confirmed' (worker finished 1s ago)
User sees: "Payment processing..." (from cache)
User clicks "Retry Payment" (because UI not updated)
→ Double-charge attempt
→ Razorpy idempotency saves us (but bad UX)
```

**Solution**: Always fetch from DB or use event-driven updates (WebSocket)

---

### User Balance / Wallet ❌

```
Cached balance: $1,000
User spends $800 ticket
Real balance: $200
Cache still shows: $1,000

User tries to buy $500 ticket:
App allows it (thinks $1,000 available)
Payment fails (only $200 real balance)
→ UX confusion

Solution: Always real-time DB queries for money-related data
```

---

## Cache Invalidation Strategy

### Strategy: Event-Driven Invalidation (Recommended)

**Trigger Points**:

1. **Seat status changes**:
   ```
   When: Any seats UPDATE status
   Delete: availability:{event_id}:{category}
   Reason: Availability count is now stale
   ```

2. **Event status changes**:
   ```
   When: event UPDATE status (on_sale → sold_out)
   Delete: event:{event_id}:details
   Delete: availability:{event_id}:*  (all categories)
   Reason: Sale status changed
   ```

3. **Event details updated**:
   ```
   When: event UPDATE (name, artist, etc.)
   Delete: event:{event_id}:details
   Reason: Description is stale
   ```

4. **Booking created/updated**:
   ```
   When: booking INSERT or UPDATE
   Delete: user_bookings:{user_id}
   Reason: User's booking list is stale
   ```

### Implementation Pattern

```javascript
// Option A: Synchronous invalidation (within transaction)
async function updateSeatStatus(seatId, newStatus) {
  // Start DB transaction
  await db.query('BEGIN');
  
  try {
    // 1. Update database
    const result = await db.query(
      'UPDATE seats SET status = $1, version = version + 1 WHERE id = $2 RETURNING event_id, category',
      [newStatus, seatId]
    );
    
    // 2. Invalidate cache (within same transaction for atomicity)
    const {event_id, category} = result.rows[0];
    await redis.del(`availability:${event_id}:${category}`);
    
    await db.query('COMMIT');
  } catch (err) {
    await db.query('ROLLBACK');
    throw err;
  }
}

// Option B: Asynchronous invalidation (publish to queue)
async function updateSeatStatus(seatId, newStatus) {
  // 1. Update database
  const result = await db.query(
    'UPDATE seats SET status = $1, version = version + 1 WHERE id = $2 RETURNING event_id, category',
    [newStatus, seatId]
  );
  
  // 2. Publish cache invalidation event to queue
  const {event_id, category} = result.rows[0];
  await sqs.publish({
    type: 'CACHE_INVALIDATE',
    keys: [`availability:${event_id}:${category}`],
    timestamp: Date.now()
  });
}
```

**Choice**: Option A (synchronous) is recommended
- Simpler (no async queue)
- Atomicity guaranteed
- Cache invalidation happens before response sent to user
- Minimal latency impact (~1-2ms extra per write)

---

## Cache Patterns

### Pattern 1: Cache-Aside (Read-Through)

```javascript
async function getEventDetails(eventId) {
  // 1. Try to get from cache
  const cacheKey = `event:${eventId}:details`;
  let event = await redis.get(cacheKey);
  
  if (event) {
    return JSON.parse(event);
  }
  
  // 2. Cache miss - fetch from DB
  event = await db.query(
    'SELECT * FROM events WHERE id = $1',
    [eventId]
  );
  
  // 3. Store in cache with TTL
  await redis.set(
    cacheKey,
    JSON.stringify(event),
    'EX', 3600  // 1 hour TTL
  );
  
  return event;
}
```

**When to use**: For infrequent updates (event details)

---

### Pattern 2: Write-Through

```javascript
async function updateEventStatus(eventId, newStatus) {
  // 1. Update database first (source of truth)
  await db.query(
    'UPDATE events SET status = $1 WHERE id = $2',
    [newStatus, eventId]
  );
  
  // 2. Update cache immediately
  const cacheKey = `event:${eventId}:details`;
  
  // Option A: Invalidate (lazy refresh on next read)
  await redis.del(cacheKey);
  
  // Option B: Update in-place (if you have new value)
  const updated = await db.query('SELECT * FROM events WHERE id = $1', [eventId]);
  await redis.set(cacheKey, JSON.stringify(updated), 'EX', 3600);
}
```

**When to use**: For critical updates (seat availability, booking status)

---

## Performance Impact

### Before Caching

```
Peak Load (16K RPS):
  Seat availability queries: 16K × 0.5 (% of reads) = 8K queries/sec
  Event details queries: 16K × 0.3 = 4.8K queries/sec
  Total DB load: ~13K queries/sec (read + write)
  
Database response time: 20-50ms per query
Total read time: 8K queries × 30ms = 240 seconds latency per second (OVERLOAD)
```

### After Caching

```
Peak Load (16K RPS):
  Cache hit rate for availability: 96%
  Cache hit rate for events: 99%
  
  DB queries/sec: (8K × 0.04) + (4.8K × 0.01) = 320 + 48 = 368 queries/sec
  
Total read time: 368 queries × 30ms = 11 seconds latency per second (SUSTAINABLE)
Improvement: 240 / 11 = 22x reduction in DB load
```

**Result**: Cache reduces DB read load by 95-97%, making system sustainable at 16K RPS.

---

## Cache Storage Capacity

### Estimate

```
Event details:
  - 1000 events × 5KB each = 5MB
  - TTL: 1 hour = constant size

Seat availability:
  - 1000 events × 10 categories = 10K keys
  - ~1KB each = 10MB
  - TTL: 30s = constant size

Seat map:
  - 1000 events × 50MB each (100K seats per event) = 50GB ← HUGE
  - Wait, this doesn't fit in Redis!

Solution: Only cache seatmaps for UPCOMING events
  - Events in sale: ~20 events (cache these)
  - Old events: archived (don't cache)
  - 20 events × 50MB = 1GB (fits in 3-node r6g.large cluster: ~100GB total)
```

**Seat map caching strategy**:
```javascript
async function getSeatMap(eventId) {
  const cacheKey = `seatmap:${eventId}`;
  
  // Try cache
  let seatmap = await redis.get(cacheKey);
  if (seatmap) return JSON.parse(seatmap);
  
  // Cache miss - fetch from DB
  // If event is in ACTIVE sale, cache aggressively (24h TTL)
  // If event is old, don't cache (stream from DB with pagination)
  const event = await db.query('SELECT status, event_date FROM events WHERE id = $1', [eventId]);
  
  if (isActiveEvent(event)) {
    const seats = await db.query('SELECT * FROM seats WHERE event_id = $1 ORDER BY section, row, number', [eventId]);
    const seatmap = buildSeatmapStructure(seats);
    
    // Cache for 24 hours
    await redis.set(cacheKey, JSON.stringify(seatmap), 'EX', 86400);
    return seatmap;
  } else {
    // Don't cache old events - stream directly
    return buildSeatmapStructure(await db.query(...));
  }
}
```

---

## Monitoring Cache Health

```javascript
// Monitor cache hit rates
async function monitorCacheHealth() {
  const stats = await redis.info('stats');
  
  const hitRate = stats.keyspace_hits / (stats.keyspace_hits + stats.keyspace_misses);
  
  if (hitRate < 0.90) {
    ALERT('Cache hit rate below 90%');
  }
  
  if (stats.evictions > 1000 /* per minute */) {
    ALERT('High cache evictions - consider increasing Redis memory');
  }
}

// Monitor cache invalidation
async function monitorInvalidation() {
  const staleKeys = await redis.keys('availability:*');
  
  for (const key of staleKeys) {
    const ttl = await redis.ttl(key);
    if (ttl < 5) {  // Less than 5 seconds left
      // Key about to expire anyway
      // If this happens frequently, TTL is too short
    }
  }
}
```

---

## TTL Summary Table

| Data | TTL | Invalidation | Hit Rate | Priority |
|------|-----|--------------|----------|----------|
| Event Details | 1h | On UPDATE | 99%+ | High (browse path) |
| Seat Map | 24h | On cancel | 99%+ | **Critical** |
| Availability Count | 30s | On seat change | 96% | **Critical** |
| User Bookings | 5m | On booking update | 90% | Medium |

---

## Conclusion

**Cache Strategy**:
1. ✅ Aggressively cache read-only data (event details, seat map)
2. ✅ Strategically cache semi-static data (availability counts with 30s TTL)
3. ✅ Never cache concurrent-write data (individual seat status)
4. ✅ Use event-driven invalidation for accuracy
5. ✅ Monitor hit rates and adjust TTLs based on data

**Expected Impact**: 95%+ reduction in DB read load, allowing 16K RPS on modest hardware.

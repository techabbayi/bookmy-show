# Database Schema Design - ShowTime Ticketing System

**Purpose**: Complete PostgreSQL schema for a zero-double-booking ticketing system at 5L concurrent users scale.

---

## Schema Design Principles

1. **Immutability where possible**: Once a booking is confirmed, it cannot be modified (only refunded)
2. **Version-based optimistic locking**: Seats use version column to detect conflicts without table-level locks
3. **Partial indexes**: Only unresolved bookings are indexed (99% are terminal states - confirmed/refunded)
4. **Foreign key cascades**: Strategic choices for data consistency vs cleanup complexity
5. **Denormalization for performance**: Event cache data stored to avoid joins during high traffic

---

## Core Tables

### 1. Users Table

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) NOT NULL UNIQUE,
  phone VARCHAR(20) NOT NULL UNIQUE,
  name VARCHAR(255) NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  
  CONSTRAINT email_format CHECK (email ~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}$'),
  CONSTRAINT phone_format CHECK (phone ~ '^[0-9]{10}$')
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);
```

**Design Notes:**
- UUID for user.id: Prevents enumeration attacks (attacker cannot iterate /users/1, /users/2)
- Email and phone are natural identifiers and warrant separate indexes for login flows
- CHECK constraints on format to prevent invalid data at DB layer
- `updated_at` tracks last modification for audit trails

---

### 2. Venues Table

```sql
CREATE TABLE venues (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  city VARCHAR(100) NOT NULL,
  capacity INTEGER NOT NULL,
  address TEXT,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  
  CONSTRAINT capacity_positive CHECK (capacity > 0)
);

CREATE INDEX idx_venues_city ON venues(city);
CREATE INDEX idx_venues_name ON venues(name);
```

**Design Notes:**
- BIGSERIAL for venue.id: Venues are few (~100-1000), SERIAL sufficient but BIGSERIAL future-proofs
- capacity is denormalized from seat count for quick queries ("How many seats in venue X?")
- City index supports "browse events in my city" queries during discovery phase

---

### 3. Events Table

```sql
CREATE TABLE events (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  venue_id BIGINT NOT NULL REFERENCES venues(id) ON DELETE RESTRICT,
  artist_name VARCHAR(255),
  event_date TIMESTAMP NOT NULL,
  sale_start_time TIMESTAMP NOT NULL,
  sale_end_time TIMESTAMP,
  status VARCHAR(50) NOT NULL DEFAULT 'upcoming',
  total_seats INTEGER NOT NULL,
  available_seats INTEGER NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  
  CONSTRAINT status_valid CHECK (status IN ('upcoming', 'on_sale', 'sold_out', 'cancelled')),
  CONSTRAINT total_seats_positive CHECK (total_seats > 0),
  CONSTRAINT available_seats_non_negative CHECK (available_seats >= 0),
  CONSTRAINT available_le_total CHECK (available_seats <= total_seats),
  CONSTRAINT event_date_future CHECK (event_date > CURRENT_TIMESTAMP OR status = 'cancelled'),
  CONSTRAINT sale_start_before_end CHECK (sale_start_time < sale_end_time OR sale_end_time IS NULL)
);

CREATE INDEX idx_events_venue_id ON events(venue_id);
CREATE INDEX idx_events_sale_start ON events(sale_start_time);
CREATE INDEX idx_events_status ON events(status);
CREATE INDEX idx_events_date_range ON events(event_date) WHERE status IN ('upcoming', 'on_sale');
```

**Design Notes:**
- Denormalized `available_seats` count: Updated atomically with seat status changes, enables fast "How many seats left?" queries
- `total_seats` immutable after creation (protects against UI race conditions)
- `sale_start_time` and `sale_end_time` in UTC to avoid timezone confusion
- `status` transitions: upcoming → on_sale → sold_out OR cancelled
- Partial index on date range optimizes "show upcoming events" queries during discovery phase
- ON DELETE RESTRICT prevents accidental event deletion (safety measure)

---

### 4. Seats Table (The Critical Table)

```sql
CREATE TABLE seats (
  id BIGSERIAL PRIMARY KEY,
  event_id BIGINT NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  section VARCHAR(50) NOT NULL,
  row VARCHAR(10) NOT NULL,
  seat_number VARCHAR(10) NOT NULL,
  price DECIMAL(10,2) NOT NULL,
  category VARCHAR(50) NOT NULL,
  status VARCHAR(50) NOT NULL DEFAULT 'available',
  held_by UUID REFERENCES users(id) ON DELETE SET NULL,
  held_until TIMESTAMP,
  version INTEGER NOT NULL DEFAULT 0,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  
  CONSTRAINT price_positive CHECK (price > 0),
  CONSTRAINT status_valid CHECK (status IN ('available', 'held', 'booked', 'released')),
  CONSTRAINT category_valid CHECK (category IN ('VIP', 'Premium', 'General')),
  CONSTRAINT unique_seat_per_event UNIQUE(event_id, section, row, seat_number),
  CONSTRAINT held_by_xor CHECK (
    (status = 'held' AND held_by IS NOT NULL AND held_until IS NOT NULL) OR
    (status IN ('available', 'booked', 'released') AND held_by IS NULL AND held_until IS NULL)
  ),
  CONSTRAINT held_until_future CHECK (held_until IS NULL OR held_until > CURRENT_TIMESTAMP)
);

-- The workhorse query - highly selective
CREATE INDEX idx_seats_event_status ON seats(event_id, status);

-- For checking availability by category during browse
CREATE INDEX idx_seats_event_category_status ON seats(event_id, category, status);

-- For releases - find all held seats past their TTL
CREATE INDEX idx_seats_held_until_expired ON seats(held_until) 
  WHERE status = 'held' AND held_until < CURRENT_TIMESTAMP;

-- For user's booking history
CREATE INDEX idx_seats_held_by ON seats(held_by) WHERE status = 'held';
```

**Design Notes:**

- **UUID for held_by vs BIGSERIAL for id**: Seats use BIGSERIAL because they're high-volume (100K+ per event) and accessed by seat number. held_by is UUID to reference users.

- **version column for optimistic locking**: This is the secret to handling 5L concurrent users without table locks.
  ```
  Sequence:
  1. Read: SELECT * FROM seats WHERE id=123; -- Returns version=5
  2. Update: UPDATE seats SET status='booked', version=version+1 
             WHERE id=123 AND version=5; -- Only succeeds if version still 5
  3. Check: if affected_rows == 0, conflict detected (another user booked it)
  ```

- **held_until denormalization**: Storing held seat end-time lets us find expired holds with a simple index query (no application-side logic needed):
  ```sql
  -- Cron job: every 30 seconds, release expired holds
  UPDATE seats SET status='available', held_by=NULL, held_until=NULL, version=version+1
  WHERE status='held' AND held_until < NOW();
  ```

- **held_by and held_until are paired**: CHECK constraint enforces that if status='held', both must be non-null. This prevents incomplete state transitions.

- **ON DELETE CASCADE for event_id**: If an event is cancelled, all its seats are deleted (clean up). This is acceptable because cancelled events don't have active bookings (sales are stopped first).

- **Unique constraint on (event_id, section, row, seat_number)**: Prevents duplicate seat creation. Necessary for seat map integrity.

---

### 5. Bookings Table

```sql
CREATE TABLE bookings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  event_id BIGINT NOT NULL REFERENCES events(id) ON DELETE RESTRICT,
  status VARCHAR(50) NOT NULL DEFAULT 'pending',
  total_amount DECIMAL(10,2) NOT NULL,
  payment_id VARCHAR(255),
  payment_method VARCHAR(50),
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  
  CONSTRAINT status_valid CHECK (status IN ('pending', 'confirmed', 'failed', 'refunded')),
  CONSTRAINT total_amount_positive CHECK (total_amount > 0),
  CONSTRAINT payment_id_required CHECK (
    (status IN ('confirmed', 'refunded') AND payment_id IS NOT NULL) OR
    (status IN ('pending', 'failed') AND payment_id IS NULL)
  )
);

-- Browse user's bookings: most recent first
CREATE INDEX idx_bookings_user ON bookings(user_id, created_at DESC);

-- Find unresolved bookings for payment workers (tiny index - only ~0.5% of total)
CREATE INDEX idx_bookings_pending ON bookings(created_at DESC)
  WHERE status IN ('pending', 'failed');

-- Retroactive refund processing
CREATE INDEX idx_bookings_event_confirmed ON bookings(event_id, created_at DESC)
  WHERE status = 'confirmed';

-- Find stale pending bookings (zombie bookings) for cleanup
CREATE INDEX idx_bookings_stale_pending ON bookings(created_at)
  WHERE status = 'pending' AND created_at < NOW() - INTERVAL '30 minutes';
```

**Design Notes:**

- **UUID for booking.id**: Prevents enumeration attacks. Booking ID is public (sent in confirmation email), attacker cannot iterate bookings with sequential IDs.

- **Partial index on unresolved bookings**: 99% of bookings end up confirmed or refunded (terminal states). The partial index covers only ~0.5% of rows but accelerates the payment worker's "find pending bookings" query that runs every second.

- **payment_id is NULL until confirmed**: Ensures booking records don't reference payment IDs before actual payment. CHECK constraint enforces this invariant.

- **ON DELETE RESTRICT for user_id**: Prevents deleting a user if they have active bookings (data integrity).

- **created_at DESC in indexes**: Most queries are "my recent bookings" - descending order avoids sort operation.

---

### 6. Booking_Seats Junction Table

```sql
CREATE TABLE booking_seats (
  id BIGSERIAL PRIMARY KEY,
  booking_id UUID NOT NULL REFERENCES bookings(id) ON DELETE CASCADE,
  seat_id BIGINT NOT NULL REFERENCES seats(id) ON DELETE RESTRICT,
  price_at_booking DECIMAL(10,2) NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  
  CONSTRAINT price_positive CHECK (price_at_booking > 0),
  CONSTRAINT unique_booking_seat UNIQUE(booking_id, seat_id)
);

-- Find all seats in a booking (fast access)
CREATE INDEX idx_booking_seats_booking_id ON booking_seats(booking_id);

-- Verify seat is not double-booked (sanity check)
CREATE INDEX idx_booking_seats_seat_id ON booking_seats(seat_id);
```

**Design Notes:**

- **Separate junction table**: A booking has multiple seats (user typically books 2-4 seats). Junction table is the canonical "this booking owns this seat" relationship.

- **price_at_booking denormalization**: When a booking is created, we snapshot the seat price. If the venue later adjusts pricing for that event, historical bookings preserve their original price (immutable invoice).

- **UNIQUE constraint on (booking_id, seat_id)**: Prevents the same booking from appearing twice for the same seat (accidental data duplication).

- **ON DELETE RESTRICT for seat_id**: Prevents deleting a seat if it's part of a booking (data integrity - we need audit trail of what was booked).

---

## Materialized View: Event Cache (Optional but Recommended)

```sql
CREATE MATERIALIZED VIEW event_cache AS
SELECT 
  e.id,
  e.name,
  e.artist_name,
  e.event_date,
  e.venue_id,
  v.name AS venue_name,
  v.city,
  e.total_seats,
  e.available_seats,
  e.sale_start_time,
  e.status,
  COUNT(DISTINCT CASE WHEN s.status = 'available' THEN s.id END) AS available_vip,
  COUNT(DISTINCT CASE WHEN s.status = 'available' AND s.category = 'Premium' THEN s.id END) AS available_premium,
  COUNT(DISTINCT CASE WHEN s.status = 'available' AND s.category = 'General' THEN s.id END) AS available_general
FROM events e
LEFT JOIN venues v ON e.venue_id = v.id
LEFT JOIN seats s ON e.id = s.event_id
GROUP BY e.id, v.id;

CREATE INDEX idx_event_cache_sale_start ON event_cache(sale_start_time);
CREATE INDEX idx_event_cache_city ON event_cache(city);
```

**When to Use:**
- Refresh materialized view every 5 minutes (cron job)
- Use for discovery page queries ("upcoming events in Mumbai")
- Do NOT use for real-time availability (always use seats table + cache)

---

## Seat Status State Machine

```
     available  ← (Initial state)
         ↓
      held      ← (User selected, timeout in 10 min)
       ↙ ↘
    available  booked
              ↓
           (stays booked)
              ↓
           refunded (if customer requests refund)
```

**Transitions:**
- `available → held`: User selects seats (Redis lock + DB update)
- `held → available`: Hold expires (cron job or manual release)
- `held → booked`: Payment confirmed (worker updates)
- `booked → refunded`: Customer requests refund (manual or API call)

---

## Concurrency Scenarios - How Schema Prevents Double-Booking

### Scenario 1: Two Users Select Same Seat Simultaneously

```
User A                              User B
─────────────────────────────────────────────
SELECT FROM seats 
WHERE id=123
(gets version=5, status=available)
                                    SELECT FROM seats
                                    WHERE id=123
                                    (gets version=5, status=available)

UPDATE seats SET 
  status='held', version=6
  WHERE id=123 AND version=5
(success, affected_rows=1)

                                    UPDATE seats SET 
                                      status='held', version=6
                                      WHERE id=123 AND version=5
                                    (FAILS, affected_rows=0)
                                    Reason: version is now 6, not 5
                                    → User B gets SEAT_CONFLICT error
```

**Result**: Exactly one user gets the seat. No double-booking. No table lock. Only 10ms added latency.

### Scenario 2: Payment Failure → Release Seats

```
1. Booking created with status='pending', seats='held'
2. SQS message processes payment
3. Payment fails (Razorpay returns 402)
4. Worker updates:
   - booking SET status='failed'
   - seats SET status='available', version=version+1, held_by=NULL, held_until=NULL
5. Next user sees seat as available
```

**No orphaned holds, no stale locks, no manual cleanup needed.**

### Scenario 3: Duplicate SQS Message (Worker Crashes)

```
SQS delivers payment message, worker starts processing
Worker crashes mid-payment call
SQS visibility timeout (30s) expires
SQS re-delivers same message to another worker

Problem: Did the payment go through on first attempt?

Solution: Use payment_id + idempotency_key
- Razorpay accepts payment_id to prevent duplicate charges
- If payment already succeeded, re-delivery is idempotent (no charge)
- If payment failed, re-delivery attempts again
```

---

## Indexing Strategy Summary

| Index Name | Purpose | Selectivity | Query Type |
|------------|---------|-------------|-----------|
| `idx_seats_event_status` | Find available seats | 1-5% | Hot path (16K RPS) |
| `idx_bookings_pending` | Payment workers | 0.5% | High-frequency polling |
| `idx_bookings_user` | User's bookings | 1-2% | Low-frequency, not hot path |
| `idx_users_email` | Login | Unique | Off-path (auth service) |
| `idx_seats_held_until_expired` | Find expired holds | 0.1-0.5% | Cron job (low frequency) |

**Total index overhead**: ~15-20% of table size (acceptable for performance gain)

---

## Design Decisions Explained

### 1. Why UUID for booking.id?

**Chosen**: UUID v4 (random)  
**Alternative Rejected**: SERIAL integer (sequential)

**Rationale**:
- Booking ID is returned to user in confirmation email and app
- Sequential ID allows attacker to iterate: GET /bookings/1, /bookings/2, /bookings/3 → enumerate all bookings
- UUID prevents this: GET /bookings/{random-uuid} reveals nothing about other bookings
- UUID can be generated client-side before DB insert (idempotency support)
- Trade-off: 4x larger index (UUID vs INT) but security is worth it

---

### 2. Why does seats have a version column?

**Chosen**: Optimistic locking with version  
**Alternative Rejected**: SELECT FOR UPDATE (pessimistic lock)

**Rationale**:
- At 16,667 RPS peak, pessimistic lock creates severe bottleneck
- SELECT FOR UPDATE holds DB lock for entire transaction duration
- With 500ms SLA and 5L concurrent users, lock contention becomes dominant latency
- Version column + UPDATE with WHERE version=X: atomic check-then-update, minimal latency
- Conflict is rare (same seat booked simultaneously ~1 in 1000s at random selection), so optimistic wins
- At 5L users with 100K seats per event: collision probability ≈ 1/(100K/5L) ≈ 0.005%

---

### 3. Why held_until instead of just holding seats at application level?

**Chosen**: Explicit held_until timestamp in DB  
**Alternative Rejected**: Application-managed TTL (no DB column)

**Rationale**:
- Cron job queries `WHERE held_until < NOW() AND status='held'` to auto-release expired holds
- If held_until is only in Redis (app cache), seat hold persists even if app crashes
- If held_until is in DB, it's the source of truth - recovery is automatic
- Enables cleanup without coordinating with app (works even if all app instances crash)
- Trade-off: 8 bytes per row, worth it for correctness

---

### 4. Why partial index on bookings.status?

**Chosen**: WHERE status IN ('pending', 'failed') partial index  
**Alternative Rejected**: Full index on bookings(status)

**Rationale**:
- 99% of bookings end up confirmed or refunded (terminal states, never queried frequently)
- Full index would be huge (covers 99% of table)
- Partial index covers only ~0.5% of rows but serves the hot query:
  ```sql
  SELECT * FROM bookings WHERE status='pending' ORDER BY created_at
  ```
  (Payment workers run this every second)
- 200x smaller index, same query speed, reduces index update overhead
- Trade-off: Partial index not usable for "all confirmed bookings" queries (but those are infrequent)

---

## DDL Execution Order

Execute in this exact order to respect foreign keys:

```
1. CREATE TABLE venues
2. CREATE TABLE users
3. CREATE TABLE events (references venues)
4. CREATE TABLE seats (references events, users)
5. CREATE TABLE bookings (references users, events)
6. CREATE TABLE booking_seats (references bookings, seats)
7. CREATE INDEXES on all tables
8. CREATE MATERIALIZED VIEW event_cache
9. CREATE cron jobs for expired seat release
```

---

## Scalability Notes

- **Single event, 1M seats**: Schema supports up to ~10M seats per event before BIGSERIAL exhaustion
- **1000 concurrent events**: No issue, schema is event-scoped
- **5L concurrent users**: Handled by distributed locking (Redis), not DB schema
- **10-year data retention**: 5L users × 10 events/user/year × 10 years = 500M bookings (fits in single RDS instance with partitioning if needed)

---

## Migration Strategy (If Modifying Existing Schema)

For adding columns to seats (version, held_until):

```sql
-- 1. Add columns with defaults
ALTER TABLE seats ADD COLUMN version INTEGER DEFAULT 0 NOT NULL;
ALTER TABLE seats ADD COLUMN held_by UUID REFERENCES users(id) ON DELETE SET NULL;
ALTER TABLE seats ADD COLUMN held_until TIMESTAMP DEFAULT NULL;

-- 2. Create indexes
CREATE INDEX idx_seats_held_until_expired ON seats(held_until) 
  WHERE status = 'held' AND held_until < CURRENT_TIMESTAMP;

-- 3. Update application to use version checks
-- (deploy code first before modifying schema, ensure compatibility)

-- 4. Monitor: CHECK for duplicate bookings
SELECT seat_id, COUNT(*) FROM booking_seats GROUP BY seat_id HAVING COUNT(*) > 1;
```

---

## Health Checks & Monitoring

```sql
-- 1. Double-booking detection (should always return 0)
SELECT seat_id, COUNT(*) as booking_count
FROM booking_seats
WHERE seat_id IN (
  SELECT seat_id FROM booking_seats 
  GROUP BY seat_id HAVING COUNT(*) > 1
);

-- 2. Orphaned holds (held seats past TTL)
SELECT COUNT(*) as stale_holds
FROM seats
WHERE status = 'held' AND held_until < NOW();

-- 3. Stale pending bookings (should be <5% of total)
SELECT COUNT(*) as stale_bookings
FROM bookings
WHERE status = 'pending' AND created_at < NOW() - INTERVAL '30 minutes';

-- 4. Seat count consistency
SELECT event_id, COUNT(*) as actual_seats, 
       (SELECT total_seats FROM events e WHERE e.id = seats.event_id) as expected_seats
FROM seats
GROUP BY event_id
HAVING COUNT(*) != (SELECT total_seats FROM events e WHERE e.id = seats.event_id);
```

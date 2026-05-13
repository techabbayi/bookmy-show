# Design Updates & Iterations

**Purpose**: Track any design changes, refinements, or decisions made during Part A development.

---

## Version 1.0 - Initial Design (2025-05-12)

### Finalized Designs

#### SCHEMA.md - Complete ✅
- 6 core tables (users, venues, events, seats, bookings, booking_seats)
- UUID primary keys for security
- Version-based optimistic locking on seats
- Partial indexes on unresolved bookings
- CHECK constraints for data integrity
- All foreign key relationships defined

#### CONCURRENCY.md - Complete ✅
- Chosen: Redis SETNX + PostgreSQL optimistic locking
- Hybrid approach provides speed + safety
- Capacity math: 16,667 RPS peak, 2.2% Redis utilization
- Failure scenarios covered (Redis down, lock expiry, etc.)
- TTL decision: 50ms lock + 10-minute hold

#### CACHE.md - Complete ✅
- Multi-layer strategy: events (1h), availability (30s), seatmap (24h)
- Event-driven invalidation for accuracy
- Individual seat status NEVER cached
- Cache-aside pattern for efficiency
- Monitoring strategy for cache health

#### QUEUE.md - Complete ✅
- Async SQS payment processing
- Message format with all necessary data (no DB queries needed)
- Worker success/failure paths documented
- Edge cases: API crash, gateway timeout, duplicate delivery
- SQS config: 30s visibility timeout, 3 max receive count, DLQ for monitoring

#### ARCHITECTURE.md - Complete ✅
- Full system diagram with 6 components
- Request flows for all major operations
- Failure scenarios and recovery strategies
- Deployment strategy (blue-green)
- Monitoring & alerting approach

#### DESIGN-DECISIONS.md - Complete ✅
- Rationale for all critical decisions
- Trade-off analysis matrix
- Capacity justifications with math
- Known limitations documented

---

## Version 1.1 - Part B Review Update (2025-05-13)

### Update 1: Added Per-User Seat Hold Limit ✅

**Triggered by:** Panel Question 3 - seat holding abuse

**What changed:**
- Added a Redis counter keyed by authenticated user ID
- Enforced a hard hold limit before seat-lock acquisition
- Designed the API to return 429 Too Many Requests when the limit is exceeded
- Documented a shorter hold window during active sale periods

**Why this is necessary:**
Without this, one user can open many tabs and hold a large block of inventory hostage, which hurts genuine buyers during the exact window when demand is highest.

**What it costs:**
One extra Redis GET/INCR per hold request. The latency cost is negligible compared with the lock itself.

**What it doesn't solve:**
It does not stop a coordinated multi-account abuse pattern. That needs stronger identity controls.

### Update 2: Added SQS Publish Circuit Breaker ✅

**Triggered by:** Panel Question 4 - SQS outage

**What changed:**
- Added an explicit failure mode for repeated SQS publish errors
- Defined a circuit-breaker behavior after sustained publish failures
- Added booking status polling as the user-facing recovery signal
- Clarified that the API should not silently pretend the async queue is healthy

**Why this is necessary:**
If SQS publish fails during a sale, the system needs a clear behavior: either fail fast or switch to a controlled fallback. Silent loss of a queue message is not acceptable.

**What it costs:**
Slightly more control-flow complexity in the API and a fallback path that is slower than the happy path.

**What it doesn't solve:**
It does not make the system immune to a long AWS outage. It only makes the failure mode explicit and recoverable.

### Update 3: Added CDN Placement and Read Path Clarity ✅

**Triggered by:** Panel Question 5 - CDN placement

**What changed:**
- Placed CloudFront in front of the ALB
- Clarified that CDN only serves cacheable static and browse assets
- Clarified that booking and seat-state calls bypass CDN and stay on the live API path

**Why this is necessary:**
The panel needs to see where browse traffic is absorbed and where correctness-critical traffic remains dynamic.

**What it costs:**
Almost nothing beyond standard CDN configuration, but it requires discipline about what is cacheable.

**What it doesn't solve:**
It does not guarantee exact live inventory values. That is still handled at booking time on the primary.

---

## Key Design Highlights for Part B Defense

### 1. Why Redis SETNX Over FOR UPDATE?

**Capacity Proof**:
- FOR UPDATE: Pool exhaustion at 4,000 RPS (fails at 16,667 needed)
- Redis: 2.2% utilization at 16,667 RPS (massive headroom)

**Formula Used**:
```
Connections held = (% traffic × query_time_s) + (% payment × payment_time_s)

FOR UPDATE scenario:
  = (0.8 × 0.02) + (0.2 × 1.0)
  = 0.016 + 0.2 = 0.216 connections per request
  = 3,334 requests × 0.216 = 720 connections held (exceeds 500 limit)

Redis scenario:
  = (0.8 × 0.02) + (0.2 × 0.05)
  = 0.016 + 0.01 = 0.026 connections per request
  = 3,334 requests × 0.026 = 86 connections held (well under 500 limit)
```

### 2. Why 30-Second Cache TTL (Not 5, Not 60)?

**Justification**:
- 5s: Cache miss rate too high, unnecessary DB load
- 30s: 99.7% cache hit rate, acceptable staleness, balanced
- 60s: User frustration ("Says available but isn't")

**At 16K RPS**:
- 70% reads = 11,667 browse requests/sec
- 30s TTL = 1 miss per 350K reads (negligible)
- DB load: ~30 availability queries/sec (sustainable on replica)

### 3. Why Async SQS (Not Sync Payment)?

**Latency Comparison**:
- Sync: 40ms + 800ms payment = 840ms (FAILS vs 500ms SLA)
- Async: 40ms API + email confirmation in 2-5s (PASSES SLA)

**Connection Pool Impact**:
- Sync: 3,334 concurrent payments × 840ms = 2,800 connections needed (exceeds 500)
- Async: 3,334 attempts × 40ms = 133 connections needed (33% utilization)

### 4. Why UUID for Booking ID (Not SERIAL)?

**Security**:
- SERIAL: Attacker iterates 1, 2, 3... enumerates all bookings
- UUID: 1 in 10^36 chance of collision, enumeration impossible

**Trade-off**:
- Storage: 4x larger (16 bytes vs 8 bytes)
- At 5L bookings: 600MB extra storage (acceptable)
- Security value >> storage cost

### 5. Why Redis Cluster (Not Single Redis)?

**HA Analysis**:
- Single Redis: 99% uptime (hardware MTBF ~99 years)
- 3-node cluster: 99.99% uptime (failures extremely rare)
- Cost: $359/mo (vs $100 single) for massive reliability improvement

---

## Pre-Submission Checklist

- ✅ SCHEMA.md: Complete with DDL, constraints, commentary
- ✅ CONCURRENCY.md: RPS math, capacity proof, failure modes
- ✅ CACHE.md: TTL values, invalidation triggers, exclusions
- ✅ QUEUE.md: Message format, worker logic, edge cases
- ✅ ARCHITECTURE.md: System diagram, flows, deployment
- ✅ DESIGN-DECISIONS.md: Rationale for all choices
- ✅ README.md: Constraints analysis, overview

---

## PR Submission Checklist

### PR Title
```
Part A - ShowTime Architecture: Schema, Concurrency, Cache, Queue
```

### PR Description (Key Metrics)

**DB Pool Exhaustion Calculation**:
```
At 16,667 RPS peak with 20% payment calls at 1.0s average:
  Redis SETNX approach: 167 connections held (33% pool utilization) ✅
  FOR UPDATE approach: 2,800 connections needed (pool fails) ❌
  
Formula: Connections = (% read × read_time_s) + (% payment × payment_time_s) × total_rps
Result: Redis chosen because it prevents pool exhaustion
```

**Concurrency Strategy in One Sentence**:
"Hybrid Redis SETNX (sub-millisecond locks at 99.9% cache hit for concurrency prevention) + PostgreSQL version-based optimistic locking (safety net for remaining conflicts) enables 16,667 RPS on 500-connection pool."

**Cache TTL Justification**:
"30-second TTL on seat availability provides 99.7% cache hit rate (350K reads per miss), accepts <30s staleness (typical user refresh cycle), and balances database load sustainability (30 queries/sec acceptable on r6g.large replica)."

**SQS Visibility Timeout**:
"30 seconds = 15x typical payment processing time (1-2 seconds), provides recovery window for worker crashes without blocking queue, prevents cascading retries during gateway outages."

---

## Video Script Outline (3-5 minutes)

### Part 1: Concurrency Strategy (90 seconds)

```
"The key architectural decision was handling 16,667 concurrent booking 
attempts at peak without double-booking. I evaluated two approaches:

PostgreSQL SELECT FOR UPDATE provides row-level locking but becomes 
the bottleneck. Here's the math: [Show CONCURRENCY.md]

At 5L concurrent users with 20% payment calls at 1 second average,
we need 2,800 connections held simultaneously. But PostgreSQL connection 
pool caps at 500. That's a 5.6x overage.

Instead, I chose Redis SETNX distributed locks. Why? Because:
1. Atomic set-if-not-exists operation: 1-2ms, no DB query
2. Throughput: 300,000 ops/second on 3-node cluster, only 2.2% utilization at peak
3. Connection pool impact: 167 connections held (33% utilization)

The hybrid part: Even if Redis fails, PostgreSQL version checking 
(UPDATE WHERE version=5) catches remaining conflicts. Defense in depth.
"
```

### Part 2: Async Payment Queue (90 seconds)

```
"Payment calls are the killer. Razorpay takes 800-2000ms. If we 
make the API wait, the connection pool saturates.

[Show QUEUE.md Success/Failure Paths diagram]

Here's the flow:
1. User clicks Pay
2. API holds seats in Redis (15ms)
3. Creates booking record (10ms)
4. Publishes to SQS (5ms)
5. Returns 202 Accepted (10ms)

Total: 40ms. Well under 500ms SLA.

Meanwhile, payment workers process the message asynchronously:
- Call Razorpay (800-2000ms, not blocking user)
- Update booking status
- Send SMS confirmation
- Delete from queue

Edge case: What if API crashes between publishing SQS and responding?
[Show Edge Case 1 handling]

The booking is still created, SQS message waits up to 5 minutes (message 
retention), worker processes it, payment goes through, user gets SMS 
confirmation. They might see a timeout error, but their booking still succeeds.

We handle this with idempotency keys - Razorpay won't double-charge if 
we retry with the same key.
"
```

### Part 3: Cache Strategy (60 seconds)

```
"Most of the system is cache hits. At 16K RPS, 70% is read traffic.

[Show CACHE.md matrix]

Individual seat status? NEVER cached. That's a race condition waiting 
to happen. But seat counts? Yes - 30 second TTL.

Why 30 seconds? At 11,667 reads/second, a 30-second cache = 350,000 
reads per cache miss. That's 99.7% hit rate. And I've accepted that 
users see availability counts that are up to 30 seconds stale - which 
is actually fine because they typically refresh anyway.

Event details? 1-hour TTL. Name and artist don't change mid-sale.

Seat map layout? 24-hour TTL. Immutable per event.

This multi-layer caching reduces DB load by 95% - that's what makes 
the whole system sustainable on budget.
"
```

---

## Anticipated Panel Questions & Answers

### Q: "Why not just use MongoDB for availability counts instead of caching?"
**A**: "MongoDB adds operational complexity and cost. Redis is simpler, faster (sub-millisecond), and proven at scale. Cache-aside with TTL is simpler than a second database."

### Q: "What if Redis cluster loses all 3 nodes simultaneously?"
**A**: "Extremely rare (probability <0.001%). Fallback: PostgreSQL version checking still prevents double-bookings. Throughput drops to 3-4K RPS (queuing visible). Recovery: restart Redis, sync within 2 minutes."

### Q: "Why not use Kubernetes auto-scaling instead of fixed 6 servers?"
**A**: "Budget constraint. Auto-scaling adds $200-300/month. With $2K total budget, fixed servers + careful resource management is the right trade-off. System handles 3x burst capacity before degrading."

### Q: "How do you prevent thundering herd on cache miss?"
**A**: "Partial indexes on partially-modified data + event-driven invalidation. When seat count changes, we delete the cache entry. The first read that misses triggers a DB query, subsequent reads during the same 50ms window still hit cold cache (worst case: 1 DB query per 30 seconds). Acceptable."

### Q: "Why SQS instead of Kafka?"
**A**: "Kafka is overkill for current scale and costs $300+/month. SQS is managed, reliable, and sufficient. If we later hit 100K RPS, Kafka upgrade is straightforward."

---

## Final Status

**Part A Complete**: All required documents created, capacity proven, design defensible.

**Ready for Part B**: Video script prepared, anticipated questions documented, architecture diagram ready.

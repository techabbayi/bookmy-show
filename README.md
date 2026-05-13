# BookMyShow Architecture - Part A: Design Phase

**Project**: ShowTime Ticketing System  
**Scale**: 5 Lakh concurrent users at 12:00:00 noon  
**Budget**: $2,000/month AWS  
**SLA**: No double-bookings, 500ms API response time  
**Status**: Architecture Design (Part A)

---

## Part 1: Constraints Analysis

### The Three Hard Constraints

#### Constraint 1: 5 Lakh Concurrent Users at T+0

**Understanding the Peak RPS:**
- 5,00,000 concurrent users active at 12:00:00 noon
- Assumption: During the first 60 seconds of sale, average user submits 2 requests (browse, book)
- Peak RPS = (5,00,000 users × 2 requests / 60 seconds) ≈ **16,667 RPS**
- During ticket selection phase (first 3-5 minutes): most users are in "select seats" flow (read-heavy)
- During checkout phase: small subset moving to payment (10-15% of peak)
- API server capacity at 85% utilization (t3.xlarge): ~2,000-2,500 RPS per server
- 6 API servers needed for 16,667 RPS = 6 × 2,500 = 15,000 RPS capacity (with headroom)

**Component Bottleneck Analysis:**
- If DB concurrency is unoptimized → Database connection pool exhausts first (~500ms latency spike)
- If cache is missing → Database query storms (each browse hit = DB query)
- If payment is synchronous → Connection pool held for 800-2000ms per payment call
- **Critical Finding**: Payment sync pattern kills the system fastest - a 500 concurrent payment calls at 1s each = 500 connections held = pool exhaustion

#### Constraint 2: Zero Acceptable Double-Bookings

**Technical Definition:**
- Double-booking occurs when two users both successfully update the same seat to "booked" status in separate bookings
- Results in: `booking_seats.booking_id` having multiple rows for the same seat_id with status='booked'
- Legal/contractual violation with promoter (loss of contract + legal liability)

**Prevention Mechanisms Required:**
1. **Optimistic Locking** (Application layer): Version column on seats table
   - User A reads seat version=5, attempts update
   - User B reads seat version=5, updates first (version→6)
   - User A's update fails because version≠5
   - Prevents double-booking but not under extreme contention

2. **Pessimistic Locking** (Database layer): SELECT FOR UPDATE
   - Lock seat row explicitly before update
   - Only one user can hold lock at a time
   - Serialized access = zero double-bookings but high latency

3. **Distributed Lock** (Cache layer): Redis SETNX
   - Atomic "set if not exists" operation
   - 50ms lock TTL lets users check+update within lock window
   - Fast but requires Redis HA

**Choice Driver**: Under 5L concurrent users, database connection pool becomes primary bottleneck, not lock mechanism - need distributed lock to move locking off DB

#### Constraint 3: $2,000/Month AWS Budget

**What $2,000 Buys (Rough Allocation):**

| Component | Instance | Qty | Cost/mo |
|-----------|----------|-----|---------|
| API Servers | t3.xlarge (4vCPU, 16GB) | 6 | $719 |
| Primary DB | r6g.xlarge (4vCPU, 32GB) | 1 | $262 |
| Read Replicas | r6g.large (2vCPU, 16GB) | 2 | $262 |
| Cache Cluster | r6g.large (2vCPU, 16GB) | 3 | $359 |
| Fargate Workers | 0.25vCPU + 0.5GB | 10 avg | $73 |
| ALB + CloudFront + SQS | - | - | $165 |
| **TOTAL** | - | - | **$1,840/mo** ✅ |

**Budget Constraint Implications:**
- Cannot use auto-scaling beyond 6 API servers (would exceed budget)
- Must rely on efficient caching to reduce DB load (not horizontal scaling)
- Payment workers must be cheap (Fargate on-demand, not reserved)
- Redis cluster (not single node) = minimum cost for HA
- Cannot afford dedicated Kubernetes cluster - must use managed services

**If budget were $500/month:**
- Drop from 6 to 2 API servers
- Drop from 3 Redis nodes to 1 (loses HA)
- Drop read replicas (1 DB node only)
- System would support ~100K concurrent users instead of 500K
- Would fail Part A requirements

---

## Part 2: The Trilemma - Why These Constraints Conflict

### Speed vs. Correctness vs. Cost

**Speed ↔ Correctness Trade-off:**
- Strict locking (FOR UPDATE) guarantees zero double-bookings but adds 5-50ms latency per lock
- 500K concurrent booking attempts × 10ms lock latency = 5,000 seconds cumulative wait per second
- At ~2,000 RPS capacity per server, 6 servers can handle 12K RPS
- At 16K peak RPS, 4K goes into queue, creating 200ms+ wait times
- Users timeout before even getting lock, creating cascading failures

**Cost ↔ Scale Trade-off:**
- Ideal solution: 100 t3.xlarge servers (no DB load) costs ~$12K/month (unaffordable)
- Budget solution: 6 servers + aggressive caching + distributed locking
- Must choose: distributed infrastructure (expensive Redis) OR simple infrastructure (cheap but bottlenecked)
- Redis cluster with HA = $359/mo but prevents DB bottleneck = worth the cost

**Correctness ↔ Cost Trade-off:**
- 3-node Redis for HA + distributed locks = correct, expensive
- 1 PostgreSQL row lock = correct, cheap but database becomes bottleneck
- Hybrid: Redis for speed, PostgreSQL transactions for final confirmation = optimal for budget

---

## Part 3: Architectural Decisions (Summary)

The following architecture is designed to satisfy all three constraints:

**Concurrency Strategy**: Hybrid approach
- Phase 1 (Seat Hold): Redis SETNX distributed lock on seat_id, 10-minute TTL
- Phase 2 (Payment): Async SQS queue (not blocking API)
- Phase 3 (Confirmation): PostgreSQL transaction with version-based optimistic locking

**Cache Strategy**: Multi-layer
- Event details: 1-hour TTL (rarely changes)
- Seat availability counts: 30-second TTL with event-driven invalidation
- Seat map layout: 24-hour TTL (immutable per event)
- Individual seat status: **NEVER cached** (source of truth only)

**Async Queue**: SQS-based payment processing
- API returns 202 (Accepted) after 50ms (seat hold + SQS publish)
- Payment worker processes 200-2000ms payment call asynchronously
- Prevents connection pool exhaustion
- DLQ for failed payments with alerting

**Database**: PostgreSQL with read replicas
- Primary handles writes (bookings, payments)
- 2 read replicas handle browse queries (seat counts, event details)
- Partial indexes on unresolved bookings (pending/failed)
- Optimistic locking via version column on seats

---

## Documentation Structure

- **[SCHEMA.md](docs/SCHEMA.md)**: Complete PostgreSQL DDL with all constraints and indexes
- **[CONCURRENCY.md](docs/CONCURRENCY.md)**: Concurrency strategy with RPS bottleneck analysis
- **[CACHE.md](docs/CACHE.md)**: Cache design with TTL values and invalidation triggers
- **[QUEUE.md](docs/QUEUE.md)**: Async order flow with worker logic and edge cases
- **[ARCHITECTURE.md](docs/ARCHITECTURE.md)**: Full system diagram and component interactions
- **[DESIGN-DECISIONS.md](docs/DESIGN-DECISIONS.md)**: Detailed justification for all choices
- **[PANEL-QA.md](docs/PANEL-QA.md)**: Five panel questions and defensible answers
- **[DESIGN-UPDATES.md](docs/DESIGN-UPDATES.md)**: Post-roast updates and revision log

---

## Part B Defense Notes

The Part B review probes the weakest points of the design: Redis failure, replica lag, abuse prevention, SQS outage handling, and CDN placement. The answers and revisions for those scenarios are documented in [PANEL-QA.md](docs/PANEL-QA.md), [DESIGN-DECISIONS.md](docs/DESIGN-DECISIONS.md), and [DESIGN-UPDATES.md](docs/DESIGN-UPDATES.md).

The updated system diagram, with CloudFront placed in front of the ALB, is in [ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Key Metrics

- **Peak RPS**: 16,667 requests/second (5L users, 2 requests in 60s)
- **Seat Hold TTL**: 10 minutes (payment completion window)
- **Lock TTL**: 50ms (optimistic lock window)
- **Availability Cache TTL**: 30 seconds (accept stale counts)
- **API Response Time**: < 50ms (async, no payment wait)
- **Payment Processing**: 200-2000ms (async worker)
- **Double-Booking Rate**: 0 (guaranteed by hybrid locking)
- **Budget Headroom**: $160/month ($2,000 - $1,840 allocated)
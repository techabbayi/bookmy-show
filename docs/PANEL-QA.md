# Part B Panel Questions and Defenses

**Purpose**: Prepped answers for the five most likely panel challenges. These are the answers you should be able to give in 30-60 seconds each.

---

## 1. What happens if Redis crashes during a seat hold?

**Answer**:
Three layers protect correctness. First, Redis is deployed as a 3-node cluster, so a single node failure does not take the lock layer down. Second, if the full Redis cluster is unavailable, the API does not proceed with an unprotected hold; it returns a 503 and asks the user to retry. Third, the seats table still has a version column, so the final write is guarded by PostgreSQL optimistic locking. That means Redis failure reduces throughput and increases retries, but it does not create double-bookings.

**What this design cannot do**:
It cannot continue to provide low-latency seat holds while Redis is fully unavailable. Correctness is preserved, performance is not.

---

## 2. How do you prevent a user from holding 200 seats?

**Answer**:
We add a per-user hold counter in Redis and enforce a hard limit before any lock acquisition. If a user already has 8 active holds, new hold attempts return 429 Too Many Requests immediately. The counter is tied to the authenticated user and session token, so opening more tabs does not bypass the limit. During peak sale periods, we also shorten hold TTLs from 10 minutes to 3 minutes so abandoned carts release faster.

**What this design cannot do**:
It does not fully stop abuse across multiple accounts. Solving that needs product-level controls like stronger identity verification or payment-method precheck.

---

## 3. Your read replicas lag 500ms. A user sees wrong availability?

**Answer**:
That lag only affects browse-time views, not the actual booking decision. Availability counts and event pages can tolerate short staleness, but booking confirmation always reads the primary through the lock path. The moment a user clicks Book, the seat is re-verified against the primary under the seat lock. If someone already booked it, the user gets an unavailable error. So the replica can show a stale count, but it cannot cause a double-booking.

**What this design cannot do**:
It cannot guarantee that the browse page always shows the exact current number of seats left. We explicitly accept that UX tradeoff.

---

## 4. Justify Redis SETNX over FOR UPDATE in 30 seconds.

**Answer**:
FOR UPDATE is correct, but it moves the hot path into PostgreSQL and hits the connection pool first. At our peak traffic, the math blows past 500 pooled connections once payment and hold requests overlap. Redis SETNX gives us atomic seat-level locks in milliseconds, so the lock operation stays off the database. We still keep PostgreSQL version checks as a safety net, so we get speed from Redis and correctness from the database.

**What this design cannot do**:
It cannot keep working at full speed if Redis is completely unavailable. In that case, we degrade to correctness-first behavior and reject or slow the request.

---

## 5. Where is your CDN in this diagram?

**Answer**:
CloudFront sits in front of the ALB. It serves static assets, event pages, images, and other cacheable content. It does not terminate the booking API flow; dynamic /api/* calls still go to the ALB and then the app servers. The CDN is there to offload browse traffic and reduce origin costs, not to hide booking logic.

**What this design cannot do**:
It cannot safely cache seat status or booking confirmations. Those still must come from the live backend.

---

## Short Closing Statement

If the panel pushes on an edge case, the right response is not "it never happens." The right response is: state the failure mode, explain exactly what component handles it, name the tradeoff, and say what behavior degrades versus what remains correct.
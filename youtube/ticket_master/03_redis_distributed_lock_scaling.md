# Ticket Booking System HLD Viva Notes (Part 3/4)

*Redis Distributed Lock + Reservation + Scaling*

*Based on the uploaded transcript.*

---

| Part | Topics |
|------|--------|
| [Part 1](./01_requirements_api_database.md) | Requirements, APIs, entities |
| [Part 2](./02_high_level_design_booking_flow.md) | HLD, microservices, Stripe, webhooks |
| **Part 3 (this file)** | Reservation expiry, Redis lock, TTL, scaling, failure scenarios |
| [Part 4](./04_elasticsearch_deep_dives.md) | Elasticsearch, inverted index, final revision |

---

# Q1. We reserved the ticket. Now what problem occurs?

Our current design is `AVAILABLE → RESERVED → BOOKED`. Suppose Rahul reserves Seat A10 (`Rahul → Reserve Seat → Status = RESERVED`), then closes his laptop and never comes back. **What happens to Seat A10?** If we do nothing, Seat A10 remains `RESERVED` forever — nobody else can purchase it. This is a serious bug.

---

### Professor

Why is this a bug?

### Answer

Because reservation is supposed to be temporary — usually 10 minutes. After that, the seat must become available again.

---

### Professor's Cross-Question

**How long should TTL be?**

**Answer:** Product decision — 5–15 minutes common. Trade-off: longer TTL blocks inventory; shorter TTL frustrates slow payers. State assumption in interview.

---

# Q2. Solution 1 — Store a Reservation Timestamp

We add one more column: `Ticket(ticketId, status, reservedTime)`. Example: `ticketId = 25, status = RESERVED, reservedTime = 10:00 AM`. When another user requests seats, the database executes a query for "available seats OR reserved more than 10 minutes ago."

### Professor

Will this work?

### Answer

Yes.

### Professor

Then why not use it?

### Answer

Because now two fields — `status` and `reservedTime` — must always remain consistent. Suppose `status = RESERVED` but `reservedTime = NULL` — an impossible state that makes the data confusing. Also, every query becomes more complicated.

**Complexity:** earlier the query was simply `WHERE status='AVAILABLE'`. Now it becomes:

```sql
WHERE
  status='AVAILABLE'
  OR (status='RESERVED' AND reservedTime < currentTime-10min)
```

Every seat query becomes slower.

---

### Professor's Cross-Question

**Could a DB trigger fix consistency?**

**Answer:** Triggers add hidden complexity and still don't give precise expiry without polling or scheduled jobs. Doesn't solve query complexity at scale.

---

# Q3. Solution 2 — Cron Job

Instead of checking during every query, run a scheduler: every 10 minutes, find reserved tickets, check if the reservation has expired, and make them AVAILABLE. Simple.

### Professor

Will this work?

### Answer

Yes — many companies actually use scheduled jobs.

### Professor

Then why isn't it the best?

Imagine a reservation started at 12:00 and cron executes at 12:09 — the seat should become free at 12:10, so this case is fine. Now take the opposite case: a reservation starts at 12:01 and cron runs at 12:20. The seat should expire at 12:11, but cron only frees it at 12:20 — the seat stayed blocked 9 extra minutes.

### Professor

What's this problem called?

### Answer

**Scheduling Delay.** The transcript calls this the **delta** between the actual expiry time and when the cron job runs.

### Professor

Can we run Cron every second?

### Answer

Technically yes, practically no — imagine 100 million reservations; running a database scan every second is expensive.

---

### Professor's Cross-Question

**When is cron still acceptable?**

**Answer:** Low volume, batch cleanup of stale data, non-critical expiry slack (e.g., analytics). Not ideal for high-concurrency seat holds.

**The delta problem, visualized** — a reservation that should expire at 12:11 stays wrongly blocked until the next cron tick at 12:20, while Redis TTL frees it at exactly 12:11:

![Reservation expiry: cron delay vs Redis TTL precision](./images/06-reservation-expiry-timeline.svg)

---

# Q4. Best Solution — Redis Distributed Lock

Instead of the database, keep the temporary reservation inside Redis.

```text
                Booking Service
                       │
                       ▼
                  Redis Lock
                  TTL = 10 min
                       │
                       ▼
                  PostgreSQL
```

Notice: the reservation is NOT stored in PostgreSQL — only the final booking is.

### Professor

Why Redis?

### Answer

Because Redis stores data in memory, and memory is much faster than disk. Typical latency: database 5–20 ms, Redis under 1 ms.

---

### Professor's Cross-Question

**What Redis command pattern implements a lock?**

**Answer:** `SET lock:ticket:{id} userId NX EX 600` — set if not exists with 10-minute expiry. Or Redlock for multi-master edge cases (mention if interviewer goes deep).

---

# Q5. What is TTL?

TTL means **Time To Live**. Example: key `Ticket25`, value `true`, TTL 10 minutes. After 10 minutes, Redis automatically deletes it — no cron job, no cleanup, no manual work.

### Professor

What happens after TTL expires?

### Answer

Redis removes the reservation automatically and the seat becomes available.

### Professor

Who deletes it?

### Answer

Redis itself — the application does nothing.

---

### Professor's Cross-Question

**Can TTL be extended if the user is still paying?**

**Answer:** Optional product feature — `EXPIRE` refresh with max cap. Risk: hoarding seats. Often fixed TTL only.

---

# Q6. How does Reservation work now?

Suppose Rahul reserves Seat A10. The Booking Service executes a Redis write: key `TicketA10`, value `Locked`, TTL 10 min. Done — the database remains unchanged.

### Professor

How do we know whether a seat is available?

Earlier, we only checked the database. Now the flow becomes: query the database for available tickets, check Redis for which of those are locked, remove the locked ones from the list, and return the remaining seats. The database tells us which seats exist; Redis tells us which seats are temporarily locked. Together they determine the truly available seats.

### Professor

Why not write RESERVED into PostgreSQL?

### Answer

Reservation is temporary; the database should store permanent business data. Temporary state belongs in the cache.

---

### Professor's Cross-Question

**Race: two users reserve the same seat?**

**Answer:** Only one `SET NX` succeeds; second gets failure → "seat unavailable." Atomic at Redis.

---

# Q7. Why a Distributed Lock?

### Professor

Why not simply store a `HashMap<Integer, Boolean>` inside the Booking Service?

### Answer

Suppose the Booking Service runs on 5 servers: Booking1 through Booking5. User 1 goes to Booking1; User 2 goes to Booking5. Each server has its own HashMap — Booking5 doesn't know Booking1 already reserved the seat. Double reservation.

Therefore we need one shared lock, so every booking instance talks to the same shared Redis. **This is a fan-in, not a chain** — every instance talks to the same shared Redis, so a `SET NX` race between two users hitting two different instances still resolves correctly:

![Distributed lock fan-in across booking instances](./images/05-distributed-lock-fan-in.svg)

### Professor

Why called **Distributed Lock**?

### Answer

Because multiple distributed servers share one common lock.

---

### Professor's Cross-Question

**In-process lock vs distributed lock?**

**Answer:** `synchronized` or mutex works on **one JVM**. Horizontal scale needs an **external** store (Redis, etcd, ZooKeeper).

---

# Q8. Why not a Database Lock?

### Professor

The database already supports locks — why Redis?

### Answer

Database locks are **heavyweight**: slower, they hold database resources, reduce concurrency, and aren't suitable for thousands of temporary locks. Redis is designed for fast temporary locking.

### Professor

Will the database still lock rows?

### Answer

Yes — the final booking transaction still uses a database transaction. Redis only prevents unnecessary conflicts before that point.

---

### Professor's Cross-Question

**SELECT FOR UPDATE on reserve?**

**Answer:** Works for small scale but holds row locks through entire payment window — bad for throughput. Redis hold is lighter; DB lock only at confirm.

---

# Q9. What happens after Payment?

Flow: `Reserve → Redis Lock → Payment → Stripe Success → Database → Status = BOOKED`. Now ticket ownership becomes permanent and the Redis lock is no longer needed.

---

### Professor's Cross-Question

**Must we DELETE the Redis key on success?**

**Answer:** Yes — explicit delete after BOOKED avoids stale lock if TTL not yet expired. Good hygiene.

---

# Q10. Why not store BOOKED inside Redis?

### Professor

Redis is fast — why not keep everything there?

### Answer

Redis is a cache — memory can disappear on server restart, power failure, or crash, and all data may be lost. Permanent data belongs in the database.

---

### Professor's Cross-Question

**Redis persistence (AOF/RDB)?**

**Answer:** Helps durability but not a substitute for transactional source of truth. Bookings still commit to PostgreSQL.

---

# Q11. What if Redis crashes?

### Professor

Suppose Redis suddenly dies — now what?

### Answer

Reservations disappear. Users currently paying lose their reservation, and another user may reserve the same seat.

### Professor

Will double booking happen?

### Answer

No. The database transaction still protects the final booking — if both Rahul and Aman try to confirm, only one transaction commits and the other fails.

### Professor

Then what is the problem?

### Answer

Not consistency — **user experience**. Someone who thought "I already reserved this seat" may lose it.

### Professor

Is that acceptable?

### Answer

Usually yes — Redis crashes are rare, and the business accepts this rare inconvenience. Mitigation: Redis Sentinel/Cluster for HA.

---

### Professor's Cross-Question

**Split brain with Redis primary failover?**

**Answer:** Brief window where locks may be lost — same UX risk. Design for HA; accept rare edge cases with DB as final arbiter.

---

# Q12. Why Horizontal Scaling?

### Professor

Suppose the Taylor Swift concert opens — not 100 users, but 10 million. One Booking Service cannot handle this.

### Answer

We create multiple instances (Booking1 through Booking5), and a Load Balancer distributes traffic. Because Redis is shared, every instance knows the current reservations.

### Professor

Can Redis also scale?

### Answer

Yes, using Redis Cluster or Redis Sentinel, depending on requirements.

---

### Professor's Cross-Question

**Sticky sessions needed?**

**Answer:** Not for booking if Redis holds lock state. Any booking instance can serve any user — stateless app + shared Redis + shared DB.

---

# Q13. Complete Reservation Flow

`User → Choose Seat → Booking Service → Redis Lock Created → TTL = 10 min → Payment Page → Stripe → Payment Success → Database Transaction → BOOKED → Redis Lock Removed`.

If payment never happens: `TTL expires → Redis deletes lock → Seat automatically available`. No cron job, no cleanup code.

---

# Three Approaches Compared

| Approach | Pros | Cons |
| -------- | ---- | ---- |
| **Timestamp in DB** | Simple schema change | Complex queries; inconsistent status/time |
| **Cron job** | Batch cleanup | Expiry delay (delta); expensive frequent scans |
| **Redis + TTL** | Precise auto-expiry; fast; shared across instances | Extra infra; crash loses holds (UX) |

---

# Extended Viva Cross-Questions (30+)

1. **Problem after reserve?** → Seat stuck RESERVED forever
2. **Solution 1?** → reservedTime column
3. **Problem with timestamp?** → Query complexity + inconsistent fields
4. **Solution 2?** → Cron job
5. **Problem with cron?** → Scheduling delay (delta)
6. **Best solution?** → Redis lock + TTL
7. **What is TTL?** → Auto-delete after N seconds
8. **Why not RESERVED in Postgres?** → Temporary state → cache
9. **Why distributed lock?** → Multiple booking servers
10. **Why not in-memory HashMap?** → Not shared
11. **Why not DB lock for hold?** → Heavy, long-held rows
12. **SET NX EX?** → Atomic lock with expiry
13. **Two users same seat?** → One NX wins
14. **After payment?** → DB BOOKED + delete Redis key
15. **Redis crash double book?** → No — DB txn prevents
16. **Redis crash UX?** → Lost hold, user must retry
17. **Redis HA?** → Sentinel / Cluster
18. **Extend TTL?** → Product choice; abuse risk
19. **Cron every second?** → Too expensive at scale
20. **When cron OK?** → Low volume, slack expiry
21. **Horizontal scale booking?** → Many instances + LB
22. **Sticky sessions?** → Not required with shared Redis
23. **Stateless booking service?** → Yes
24. **Permanent data store?** → PostgreSQL
25. **Temporary data store?** → Redis
26. **Why faster than DB?** → In-memory
27. **Redlock?** → Multi-node lock correctness (advanced)
28. **SELECT FOR UPDATE reserve?** → Possible but poor at scale
29. **Inventory ghosting?** → Stale RESERVED without expiry
30. **10 min TTL why?** → Balance UX vs inventory
31. **Lock key naming?** → `lock:event:{eid}:seat:{sid}`
32. **Idempotent confirm?** → Safe webhook retries
33. **Compare three approaches?** → See table above

---

# Quick Revision Table

*(Consolidates the transcript's "Professor's Rapid Fire Questions" and "Quick Revision Table" sections into one table — same facts, no duplication.)*

| Question | Answer |
| -------- | ------ |
| Problem after reservation? | Seat may stay reserved forever |
| Solution 1? | Reservation timestamp |
| Problem? | Complex queries and inconsistent state |
| Solution 2? | Cron Job |
| Problem? | Expiry delay (delta) |
| Best Solution? | Redis Distributed Lock |
| TTL? | Automatic expiration |
| Why Redis? | In-memory, very fast |
| Why distributed? | Multiple booking servers share one lock |
| Why not HashMap? | Memory isn't shared across servers |
| Why not DB Lock? | Slower, heavy |
| Why database transaction also? | Final consistency guarantee |
| Redis crash? | Reservation lost, DB still prevents double booking |
| Redis crash UX? | Poor experience for a few users, no data loss |
| Final consistency? | Database transaction |
| Temporary data? | Redis |
| Permanent data? | PostgreSQL |
| Why Horizontal Scaling? | Handle millions of concurrent users |

---

**Next:** [Part 4 — Elasticsearch + Deep Dives + Interview Questions](./04_elasticsearch_deep_dives.md) — why SQL LIKE is slow, inverted indexes, scaling search, failure handling, and the complete revision sheet.

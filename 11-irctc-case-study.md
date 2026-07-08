# Case Study — IRCTC Booking System

## Scope After Search and Seat Availability

Previous design covered Search Train API and Seat Availability API. **Book Ticket API** is the hardest: search is read-heavy; booking is write-heavy with money and inventory—mistakes are unacceptable.

Functional: search trains, check availability, book tickets, cancel tickets. Booking input: train ID, journey date, source, destination, passenger details. Output: PNR, seat number, status.

---

## Non-Functional — Immediate Consistency

If system says "ticket booked," it must be booked—never reverse after payment. Rules: booked ticket never disappears; same seat never sold twice; valid bookings must not be falsely rejected (**under-booking** avoided).

Peak **Tatkal** load ~3000 writes/sec (vs ~30 avg)—design for peak.

---

## Data Model

**Train seat mapping:** static trainId, seatNo, class (1A, 2A, Sleeper)—how many seats exist.

**Booking table:** evolved from one row per PNR with JSON passengers to one row per passenger—PNR repeats across rows; **booking ID** is primary key. Columns include PNR, userId, trainId, date, source, destination, seatNo, passenger name/id, status.

---

## Naive Seat Allocation and Race Condition

Steps: read all seats from train table; read booked seats; subtract; assign first free seat. Two concurrent requests both see seat 1A free → **double booking**. Violates consistency.

---

## Transactions — Help but Slow

Wrap read-assign-insert in DB transaction—prevents double booking but holds locks long; other requests wait; latency rises; poor at 3000/sec.

---

## Available Seats Table — Major Optimization

Instead of computing available = all − booked every time, **pre-store free seats**:

| train | date | seat |
|-------|------|------|

Booking: `SELECT seat FROM available_seats LIMIT 1` → delete row → insert booking. Fewer reads, no join, lower latency, higher throughput.

---

## Sliding Window — Control Table Size

365-day booking horizon × 1000 seats × 20,000 trains explodes rows. Store only **~60-day sliding window** of available seats; roll forward daily (add day 61, drop day 1). Bounded storage.

Old bookings **archive** to cold storage/warehouse; hot DB keeps recent/upcoming journeys.

---

## Seat Reuse Along Route — The Hard IRCTC Problem

Train route: A — E — B — C — F — D. Seat 1A booked A→B and separately C→D—non-overlapping segments, **same seat reused**—valid.

Booking A→E overlaps both—reject. Segment B→C is free between occupied ranges—allow.

Storing only source-destination pairs makes overlap detection expensive (need route ordering).

---

## Segment Denormalization

Booking A→D on route A—B—C—D stores segments **A-B, B-C, C-D** as separate rows (destination column crossed out in lecture diagram—segment row alone defines occupancy). Check B→C: lookup segment B-C; if exists, reject; else allow. Fast equality lookups, no interval graph on every booking.

Professor chose table design over **segment tree** (DSA range update/query O(log N)) because HLD prioritizes persistent SQL, transactions, replication, and ops simplicity over in-memory segment trees synchronized across servers.

**Viva:** "Why not only source and destination?" — Seat occupancy is per segment; overlap depends on route position; segment rows enable fast conflict checks and seat reuse.

---

## Locking — Pessimistic vs Optimistic

**Race at Tatkal:** two servers both pick seat 1A.

**Pessimistic locking:** `SELECT … FOR UPDATE` locks row until transaction commits—second transaction waits. **Preferred for IRCTC**—conflicts frequent; double booking unacceptable. Consistency > raw throughput during booking burst.

**Optimistic locking:** version column; update fails if version changed—good when conflicts rare; Tatkal has constant conflicts → many retries → pessimistic wins.

---

## ACID Mandatory

Payment succeeded but seat failed—or seat held but payment failed—both wrong. Transaction bundles: reserve seat, insert booking, update availability, confirm payment—all commit or all rollback.

---

## Sharding — TrainId, Not UserId

Users on different shards booking same train seat need distributed coordination if train data is split by userId. **Shard by trainId:** all seats and bookings for Train 123 on one shard—locks and ACID inside one machine. Same lesson as SQL vs NoSQL IRCTC example in sharding lecture.

---

## Cache Availability, Not Booking

**Booking:** always strong consistency, direct DB, pessimistic lock—never cache writes.

**Search / seat availability display:** slight staleness OK (seat shown available, booked seconds later)—can cache in Redis/local cache for read latency and DB load reduction.

---

## Final IRCTC Architecture

```text
User → Load Balancer → App Servers → SQL DB (train-sharded)
                              ↘ Cache (availability reads only)
```

---

## Lessons for Interviews

Not every API needs same consistency level. Booking = strong consistency + trainId sharding + transactions + pessimistic locks. Search = eventual consistency + cache. Segment table trick shows denormalization for fast correctness checks. Sliding window and archive show operational scale control. Always estimate Tatkal QPS before claiming one DB handles it.

---

## Board Diagram Example (Exam Favorite)

Route A — E — B — C — F — D. Seat 1A: A→B and C→D booked. B→C allowed (middle free). E→F rejected (overlaps both journeys). Explain with occupied segment marks on route line.

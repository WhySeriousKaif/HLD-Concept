# Lecture 9 — Sharding Keys, SQL vs NoSQL, and Stateless Application Servers

## Why Application Servers Are Stateless

In large systems like Facebook, users hit load balancers then application servers. App servers do not permanently store user-specific data; they receive requests, process logic, talk to databases, and return responses. Because any server can handle any request, load balancing is simple (round robin), and servers can be added or removed elastically. Stateful app servers would require sticky routing and complicate scaling.

---

## Concurrency and Why Sharding Key Matters

If a user opens Facebook on phone and laptop simultaneously and both update profile picture, requests may hit different load balancers and app servers—but if all of User A's data lives on **one database shard**, both updates reach the same DB machine. Inside one machine, transactions, locks, and ACID work normally. If user data were split across Server 1, 2, and 3, a profile update might need distributed transactions across shards—hard atomicity and consistency. Correct sharding keeps related operations on one shard so ACID survives horizontal scale **within the shard**.

---

## What Is a Sharding Key?

The sharding key is the column (or field) used to decide which server stores a row. Example: hash(userId) → shard. All data for that user should colocate when userId is the key.

---

## Properties of a Good Sharding Key

**Never NULL.** NULL cannot hash to a deterministic shard.

**Immutable.** If sharding key changes (e.g., using name "Kaif" → "Mohammad Kaif"), hash changes and entire user record must migrate between shards—expensive. UserId never changes—ideal.

**Present in most read/write requests.** Load balancer or router must know shard from the request. If key is missing (e.g., gender not in "create post" payload), an extra lookup is needed to find shard—bad.

**High cardinality.** Few distinct values limit shards and skew load. Gender (~3 values), age (~126 values)—cap max shards and create hot shards. UserId (billions)—excellent.

**Uniform load distribution.** Avoid keys where one value dominates (hot shard problem).

---

## Why Gender and Age Are Bad Keys

Gender sharding: create-post request has userId and text but not gender—must query elsewhere first. Low cardinality caps scale at ~3 shards. Age has similar cardinality and demographic skew (some ages overcrowded).

---

## Why PostId Is Bad for Facebook

PostId is unique and immutable with high cardinality but **not present on create** (post does not exist yet). Profile query "all posts by user" would scatter across all shards. UserId wins for user-centric access patterns.

---

## Facebook — UserId Sharding

User, Friends, and Posts tables all route by userId. Profile: one shard, one indexed query—no cache needed. Cross-wall posts duplicated across creator and recipient shards—space for time.

---

## WhatsApp / Messenger — UserId Sharding for Messages

Tables: User, Friend, Message (messageId, senderId, receiverId, text).

Message A→B stored in A's shard and B's shard (both parties' views). User C's shard does not store A→B if C uninvolved. User A's shard has A→B and B→A; B's shard has A→B, B→A, and B→C; C's shard has B→C only.

Principle: **everything related to a user's view should ideally live on that user's shard** for fast loads, transactions, and concurrency on one machine.

Group messages (≤100 members): one write fans out to up to 100 shards—acceptable because primary workload is 1:1 chat.

---

## IRCTC — TrainId Sharding (Counter-Example)

Sharding by userId for seat booking fails: User A and User B on different shards both book Seat 21 on Train 123—distributed coordination required to prevent double booking.

Shard by **trainId**: all seats and bookings for a train on one shard. Locks and ACID inside one machine prevent double allocation. **Correct sharding key preserves ACID within shard** even in a distributed system.

Interview answer for "how to choose sharding key": identify dominant read/write patterns; colocate related data; immutable, high-cardinality key present in requests; avoid hot shards; prefer keys that keep transactions on one machine. UserId for social/messaging profiles; TrainId for seat inventory; prefix/hash for typeahead cache keys.

---

## Banking — UserId Sharding (Quiz Pattern)

**Good key — `user_id`:** Dominant queries are user-centric: balance, accounts, transaction history. `user_id = 101` → one shard holds balance + accounts + transactions. Matches access pattern.

**Bad key — city:** "Show my balance" does not route by city. Users relocate. Unrelated to query pattern.

**Bad key — account balance:** Balance changes every transaction. Sharding key must be **stable** — a changing key forces constant cross-shard migration.

**Bad key — `transaction_id`:** Generated **during** processing. On "Transfer Money" you know sender/receiver IDs at routing time, not `transaction_id`. Key must be known **before** routing.

**Cross-shard transfers:** User A on Shard 1, User B on Shard 5 → A→B transfer touches **two shards** = **distributed transaction** (2PC, saga, or careful ordering). Harder than single-shard ACID. Accept this trade-off when `user_id` sharding matches 95% of reads.

**Foreign keys across shards (quiz pattern):**
- Student on Shard 1, Course on Shard 5 → Shard 1 **cannot cheaply enforce** that course exists on Shard 5.
- ✅ Root problem: **one shard lacks global referential integrity visibility**.
- ❌ Sharding does not remove constraints or make IDs non-unique.
- ❌ Each shard can still have local indexes.
- 2PC can coordinate cross-shard writes but does not replace the fundamental FK enforcement problem — app-level validation or colocate related entities when possible.

---

## SQL Strengths and Why NoSQL Appears

SQL offers structured schema, normalization (1NF–BCNF—avoid duplicate facts), ACID, strong consistency, and indexes (often B+ trees). Developers rely on DB for atomicity without hand-rolling consistency in app code.

At scale, **joins across huge normalized tables become expensive**. **Distributed ACID** across shards needs two-phase commit and tolerates network failure poorly—high latency. **Heavy write workloads** (WhatsApp, Messenger, Twitter-scale feeds) stress traditional SQL write paths.

Important nuance: **SQL is not bad**. Different databases optimize different workloads. Facebook/Google/Amazon still use SQL heavily where ACID and relational models fit. NoSQL supplements where specific scaling problems appear.

**Sharding does not erase ACID**—ACID holds inside a shard when all rows touched by one transaction live there. Sharding key choice determines whether your use case keeps that property.

---

## When SQL Struggles at Messaging Scale (Preview)

~400K writes/sec, ~800K reads/sec, ~20 TB/day, ~200 PB over decades—horizontal scaling, flexible replication, and tunable consistency push toward column-family stores like Cassandra for message persistence, while SQL remains useful for accounts and billing where appropriate. Full messaging design is in the dedicated case study file.

---

## Interview Pattern

For any case study, after schema design ask: "What is the hottest query path?" Choose sharding key so that path hits **one shard**. Then ask: "Does any transaction need rows on multiple shards?" If yes, either change sharding key (IRCTC), duplicate data (Facebook wall posts), or accept distributed transaction cost (usually avoid).

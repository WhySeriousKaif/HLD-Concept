# HLD Interview Playbook — Step-by-Step With Case Study Walkthroughs

This file is your rehearsal script. In every interview, move through the same stages aloud. Use the examples below as templates—you are not memorizing boxes, you are memorizing **reasoning order**.

---

## Stage 0 — Opening (30 seconds)

Repeat the problem in your words. State you will clarify requirements, estimate scale, design data and APIs, then architecture, caching, and trade-offs.

Example (Typeahead): "I'll design a system that shows the top ten search suggestions after three characters, ranked by overall popularity, with very low latency at large scale."

Example (Messaging): "I'll design one-to-one and group messaging with conversation list, paginated history, ordered delivery, and near-instant feel at billions of users."

Example (IRCTC): "I'll design train search, availability, and booking with no double booking and strong consistency at Tatkal peak load."

---

## Stage 1 — Clarifying Questions (2–3 minutes)

Ask until MVP is crisp. Explicitly exclude scope creep.

**Typeahead ask:** How many suggestions? When do they appear? Rank by total frequency or trending? Personalization? Geo?

**Typeahead MVP answer:** Top 10, after 3 chars, overall frequency only; no personalization, geo, or trending in v1.

**Messaging ask:** Group size? Media? Read receipts? Pagination?

**Messaging MVP:** 1:1 + groups up to 100, text focus, paginated history, delivery consistency.

**IRCTC ask:** Only booking or cancel too? Waitlist? Multi-passenger PNR?

---

## Stage 2 — Functional Requirements → APIs (3 minutes)

Translate features to REST (or WebSocket where real-time).

| System | Key APIs |
|--------|----------|
| Typeahead | GET /suggest?q=prefix; POST /search {query} |
| Messaging | GET /conversations; GET /messages; POST /sendMessage; WebSocket for push |
| IRCTC | GET /trains; GET /availability; POST /book; POST /cancel |
| Facebook feed | GET /profile; GET /feed; POST /post (simplified) |

Always mention **pagination** (pageSize, offset) when lists can be huge.

---

## Stage 3 — Non-Functional Requirements — Rank Them (2 minutes)

State priorities explicitly—interviewers listen for this.

| System | Priority 1 | Priority 2 | Priority 3 |
|--------|--------------|------------|------------|
| Typeahead | Low latency | Availability | Eventual consistency on counts |
| Messaging | Delivery consistency + low latency UX | Availability | Ordering |
| IRCTC booking | Immediate consistency | Availability at peak | Latency secondary to correctness |
| Instagram likes | Low latency | Availability | Weak consistency OK |
| Event tracking | Throughput | Durability | Eventual processing |

Tie to CAP: "Partition tolerance assumed; we choose availability over consistency for typeahead during partition because stale suggestions are acceptable."

---

## Stage 4 — Scale Estimation (3–5 minutes)

Show arithmetic on whiteboard. Round aggressively.

**Typeahead template:** Users → DAU (Pareto 20%) → searches/day → searches/sec → multiply by ~7–10 typeahead calls → unique queries/day → bytes/entry → TB/year → conclude sharding required.

**Messaging template:** DAU → messages/user/day → messages/day → writes/sec → 2× reads/sec → 500 B/message → TB/day → PB/20 years.

**IRCTC template:** Peak Tatkal **3000 writes/sec**; passengers per booking; bytes/booking; window of bookable days for available_seats table size.

If numbers justify distributed design, say so: "Single node cannot handle 2M RPS reads even if storage fits."

**Storage estimation rules (quiz pattern):**
- Always include: content + IDs + timestamps + metadata + index overhead.
- Text-only social post (no media): **500 B–1 KB per row** (not 280 bytes content-only; not MB).
- Image: **1–5 MB**. Video: **100 MB+**.
- Sanity-check units before multiplying by posts/day × years.

---

## Stage 5 — Data Model + Sharding Key (5 minutes)

Draw tables. Justify sharding key with five properties.

| System | Sharding key | Why |
|--------|--------------|-----|
| Facebook profile/posts | userId | One-shard profile query; duplicate cross-wall posts |
| WhatsApp messages | userId | Per-user inbox on one shard; duplicate A→B in A and B shards |
| IRCTC seats/bookings | trainId | Seat locks on one shard; ACID |
| Typeahead cache | hash(prefix) consistent hashing | Uniform load; high cardinality |
| Online judge test files | problemId local disk | Huge files; local not global cache |

Say what you **reject**: "PostId sharding fails profile load; userId sharding fails IRCTC double-booking."

---

## Stage 6 — High-Level Architecture (5 minutes)

Draw tiers:

```text
Client → CDN (static) → LB → App (stateless) → Cache? → DB / Queue
```

Separate read path vs write path if different consistency needs.

**Typeahead:** Search service publishes to queue; typeahead service owns prefix store; Redis cluster with consistent hashing; batch counter updates.

**Messaging:** WebSocket to app servers; Cassandra userId shards; write receiver first, ACK, async sender shard; client local cache.

**IRCTC:** SQL train-sharded; available_seats table; segment rows; pessimistic lock; cache only availability reads.

**Facebook feed:** SQL sharded by userId; fan-out on feed read → recent-post cache (~30 days) + queue async update; replicate cache reads (leads to CAP discussion).

---

## Stage 7 — Caching Decision (Only If Earned) (3–5 minutes)

Use five-step framework:

1. **Need?** Calculate latency saved. Profile page: **no** (single indexed shard query). Newsfeed: **yes** (fan-out). Online judge: **yes** (GB downloads). IRCTC booking: **no** on write path; **yes** on availability read.

2. **Local vs global?** Judge: local disk. Typeahead: Redis cluster. Messaging: local recent threads. Global cache alone fails for huge blobs.

3. **Eviction?** Usually LRU.

4. **Invalidation?** TTL for menus; write-through for banking; immutable files for judge test cases; write-back for likes; eventual queue for feed cache.

5. **Distributed cache routing?** Consistent hashing on cache key.

**Red flag phrase to avoid:** "High traffic so we add Redis."

**Green phrase:** "At 2M RPS, 50ms DB latency costs …; 90% hit rate on 200B prefix keys of avg size … cuts DB load by …"

---

## Stage 8 — Deep Dive Interviewer Picks (5–10 minutes)

Prepare one-liner depth for:

**Consistent hashing** — mod hash remaps all keys; ring minimizes move; virtual nodes prevent cascade.

**Master-slave vs quorum** — durability vs latency; R+W>X for strong reads.

**LSM vs B+ tree** — write amplification vs read path with Bloom/sparse index.

**Pessimistic vs optimistic lock** — Tatkal vs low-contention.

**Segment tree vs segment table** — IRCTC HLD choice.

**Kafka** — buffer, fan-out consumers, replay.

**Microservices** — split by scaling and data model; API gateway; gRPC internally.

---

## Stage 9 — Failure Modes and Trade-offs (2 minutes)

Always close with honesty:

Typeahead batch buffer crash → lose recent counts unless WAL/Kafka before batch.

Messaging async sender shard → sender server cache makes UX OK; repair on sync failure.

IRCTC cache stale availability → user may see seat gone at booking; acceptable if booking transaction is authoritative.

Feed cache replica lag → friend sees post seconds late; OK for social.

---

## One-Page Cheat Sheet — Decision Tree

**Do users need exact truth on every read?** Yes → strong consistency, avoid stale cache on that path, consider pessimistic locking and single-shard transactions (IRCTC, payment). No → TTL, async queue, write-back.

**Is bottleneck CPU on one query or network fan-out?** Single query fast → skip cache. Fan-out or huge payload → cache or denormalize.

**Read:write ratio?** Read-heavy → replicas, CDN, cache. Write-heavy → LSM NoSQL, batching, queues. Both heavy → messaging/Twitter-class pain; shard carefully.

**Sticky user state on server?** If yes → consistent hashing or sticky sessions. Stateless app → round robin.

---

## Mock Interview — 60-Second Answers

**Q: Design typeahead.** Clarify top 10 after 3 chars by total frequency. Estimate 2M RPS. Prefix→top10 in Redis sharded by consistent hash; async count updates via queue with batching; eventual consistency; EMA for trending extension.

**Q: Design WhatsApp.** APIs + WebSocket. 400K writes/sec, userId sharding with duplication. Client messageId chain for order. Write receiver shard, ACK, async sender. Cassandra. Local cache. Not 2PC every message.

**Q: Design IRCTC booking.** 3000 peak writes/sec. TrainId shard. available_seats + segment rows. Pessimistic lock. ACID transaction. Cache availability only.

**Q: Why Facebook feed needs cache but profile doesn't?** Profile one shard one query. Feed fan-out to many shards; cache recent posts to single read surface; queue updates.

**Q: When microservices?** Different scale and storage per domain; start monolith if small; API gateway + sync RPC + async Kafka between services.

---

## Course Session Alignment

| Session | Read before interview on topic |
|---------|-------------------------------|
| 1 | [01-introduction-scaling-dns.md](./01-introduction-scaling-dns.md) |
| 2 | [02-load-balancing-consistent-hashing.md](./02-load-balancing-consistent-hashing.md) |
| 3–5 | [03](./03-caching-fundamentals.md), [04](./04-caching-case-studies.md) |
| 6–7 | [04](./04-caching-case-studies.md), [05](./05-replication-cap-theorem.md) |
| 8–9 | [05](./05-replication-cap-theorem.md), [06](./06-sharding-sql-nosql.md) |
| 10–11 | [07-nosql-lsm-tree.md](./07-nosql-lsm-tree.md) |
| 12–13 | [08-search-typeahead-case-study.md](./08-search-typeahead-case-study.md) |
| 14–15 | [09-messaging-application-case-study.md](./09-messaging-application-case-study.md) |
| 13–16 | [10-microservices-communication.md](./10-microservices-communication.md), [11-irctc-case-study.md](./11-irctc-case-study.md) |
| 17–18 | [12-event-tracking-kafka-netflix.md](./12-event-tracking-kafka-netflix.md) |

---

Practice speaking each stage without looking at notes until the order feels natural. The interview is won when the interviewer sees you **derive** Redis, Cassandra, or Kafka from requirements—not when you name them in the first sentence.

# Ticket Booking System HLD Viva Notes (Part 4/4)

*Elasticsearch + Deep Dives + Interview Questions*

*Based on the uploaded transcript.*

---

| Part | Topics |
|------|--------|
| [Part 1](./01_requirements_api_database.md) | Requirements, APIs, entities |
| [Part 2](./02_high_level_design_booking_flow.md) | HLD, microservices, booking flow |
| [Part 3](./03_redis_distributed_lock_scaling.md) | Redis lock, TTL, scaling |
| **Part 4 (this file)** | Elasticsearch, search optimization, failures, full revision |

---

# Q1. Our system works. Why do we still need optimization?

Let's review our architecture: `Client → API Gateway → Search Service → PostgreSQL`, with the search query:

```sql
SELECT *
FROM events
WHERE name LIKE '%Taylor%';
```

It works. But imagine 100 million events — now every search scans almost the entire table. This becomes extremely slow.

---

### Professor's Cross-Question

**How do you know search is the bottleneck?**

**Answer:** Read-heavy ratio + LIKE full scan + latency SLO. Profile or estimate QPS on search vs booking; optimize the hot path first.

---

# Q2. Why is SQL LIKE slow?

### Professor

Why is `LIKE '%Taylor%'` slow?

### Answer

Because the database usually cannot efficiently use a normal B-Tree index when the search starts with `%`. Instead of jumping directly to matching rows, it performs a **Full Table Scan** — checking Event1, Event2, Event3, all the way to Event100000000.

### Professor

Suppose only 10 events contain "Taylor" — how many rows are checked?

### Answer

Still almost 100 million. That is why it is slow.

---

### Professor's Cross-Question

**When is LIKE fast?**

**Answer:** Prefix search `LIKE 'Taylor%'` can use a B-Tree index. Leading wildcard `%Taylor%` kills index use.

---

### Professor's Cross-Question

**Full-text search in PostgreSQL?**

**Answer:** Postgres has `tsvector`/GIN indexes — better than raw LIKE for text, but at very large scale dedicated search engines (Elasticsearch) are common for ranking, fuzzy match, and sharded search clusters.

---

# Q3. Then why did we initially use SQL?

### Professor

If it is slow, why design it first?

### Answer

Because High-Level Design follows Correctness → Optimization. Never begin with Elasticsearch — always first build a working solution, then optimize bottlenecks. This is exactly how production systems evolve.

---

# Q4. What is Elasticsearch?

### Professor

Is Elasticsearch a database?

### Answer

No — it is primarily a **Search Engine**, purpose-built for fast text search, filtering, ranking, autocomplete, and fuzzy search. It is **not** usually the source of truth; the source of truth remains PostgreSQL.

Architecture: `PostgreSQL → Sync Event Data → Elasticsearch ← Search Service`.

**The sync mechanism in detail** (referenced later in the outbox-pattern cross-question):

![PostgreSQL to Elasticsearch indexing pipeline](./images/07-es-indexing-pipeline.svg)

---

### Professor

Why keep PostgreSQL?

### Answer

Because PostgreSQL stores transactions, bookings, users, and seats, while Elasticsearch stores optimized search indexes.

---

### Professor's Cross-Question

**How to sync Postgres → Elasticsearch?**

**Answer:** CDC (Debezium), outbox pattern, or async worker on event create/update. Eventual consistency acceptable for search index lag of seconds.

---

# Q5. How does Elasticsearch search so fast?

Suppose documents are "Taylor Swift Concert," "Coldplay Live," "IPL Final," and "Taylor Mumbai Show." Instead of storing rows, Elasticsearch creates an **Inverted Index**: instead of `Document → Words`, it stores `Word → Documents`. Example: `Taylor → Doc1, Doc4`; `Concert → Doc1`; `IPL → Doc3`. Now searching "Taylor" takes almost constant time — the database no longer scans millions of rows.

### Professor

Why is it called "Inverted"?

### Answer

Because a normal database stores `Document → Words`, while Elasticsearch stores `Word → Documents` — the relationship is inverted.

---

### Professor's Cross-Question

**Draw the inverted index in an interview?**

**Answer:** Term → posting list of doc IDs. Intersect posting lists for multi-term queries.

![Inverted index and posting-list intersection](./images/08-inverted-index.svg)

---

# Q6. What is Tokenization?

### Professor

Suppose the event title is "Taylor Swift Concert Mumbai." Elasticsearch breaks it into tokens: Taylor, Swift, Concert, Mumbai. Now searching "Swift" still finds the document.

### Professor

Can SQL LIKE do this efficiently?

### Answer

Not at this scale.

---

### Professor's Cross-Question

**Stemming vs tokenization?**

**Answer:** Tokenization splits text; stemming maps run/running → run. Both improve recall in search.

---

# Q7. What is Fuzzy Search?

### Professor

The user types "Tylor" instead of "Taylor" — should the search fail?

### Answer

No. Elasticsearch supports approximate matching, so the user still gets Taylor events. This greatly improves user experience.

---

### Professor's Cross-Question

**Typo tolerance vs performance?**

**Answer:** Fuzzy queries cost more CPU; tune edit distance and use autocomplete indices for prefix suggestions.

---

# Q8. Why not store booking data in Elasticsearch?

### Professor

Elasticsearch is fast — why not keep everything there?

### Answer

Because Elasticsearch is eventually consistent, while booking requires strong consistency. Example: suppose Seat A10 is booked — Elasticsearch may receive the update after a small delay, and during that delay another search may still show the seat as available. That is acceptable for search but **not** for booking. Booking always checks PostgreSQL.

---

### Professor's Cross-Question

**Should search show live seat count?**

**Answer:** Approximate OK for discovery; **authoritative** availability only from Event/Booking path (Postgres + Redis), not search index alone.

---

# Q9. How is Elasticsearch updated?

### Professor

Suppose a new event is created — how does Elasticsearch know?

### Answer

Typical flow: `Create Event → Store in PostgreSQL → Background Sync → Update Elasticsearch`. The search index is refreshed, and now users can find the event.

### Professor

Why not update Elasticsearch first?

### Answer

Because PostgreSQL is the source of truth. If the Elasticsearch update fails, we can retry; if the PostgreSQL write fails, the event never existed.

---

### Professor's Cross-Question

**Outbox pattern?**

**Answer:** Write event row + outbox row in same DB txn; worker publishes to indexer — reliable at-least-once sync.

---

# Q10. SQL vs NoSQL

### Professor

Should we use SQL or NoSQL?

Many students answer "Always SQL" — wrong. Others answer "NoSQL scales" — also incomplete. The correct answer is: **choose based on requirements.** The Booking Service needs ACID, transactions, and consistency, so SQL fits well. Search needs fast text search, ranking, and autocomplete, so Elasticsearch fits well. The interviewer is evaluating whether you understand requirements, not whether you can recite database names.

---

### Professor's Cross-Question

**Polyglot persistence?**

**Answer:** Different stores for different jobs in one system — Postgres (truth), Redis (locks/cache), Elasticsearch (search). Mature architecture pattern.

---

# Q11. Can Search Service directly use PostgreSQL?

Yes — small companies often do this (`Search Service → PostgreSQL`). When traffic grows, introduce Elasticsearch. Again, optimize only when necessary.

---

# Q12. Failure Scenario

### Professor

Suppose Elasticsearch crashes — can users still book tickets?

### Answer

Yes. The Booking Service does not depend on Elasticsearch; only searching is affected. Bookings continue because they use PostgreSQL.

### Professor

Suppose PostgreSQL crashes — now?

### Answer

Search may still work temporarily because Elasticsearch has indexed data, but booking fails because PostgreSQL is the source of truth.

---

### Professor's Cross-Question

**Degraded mode messaging?**

**Answer:** Return 503 on booking; search may show stale events with banner "results may be outdated" if index lagging.

**All three failure scenarios (ES, PostgreSQL, Redis) side by side:**

![Failure-mode matrix](./images/11-failure-mode-matrix.svg)

---

# Q13. Scaling Search

### Professor

Taylor Swift tickets released — 20 million users searching. Can one Search Service handle it?

### Answer

No. We create multiple instances, with a load balancer fanning out to Search1, Search2, and Search3, all reading from Elasticsearch. Each service handles part of the traffic.

### Professor

Can Elasticsearch also scale?

### Answer

Yes — using **shards** and **replicas**. Shards divide the data; replicas improve availability and read throughput.

---

### Professor's Cross-Question

**Shard key for events?**

**Answer:** Often by `eventId` or date region; avoid hot shards on single mega-event — cache hot queries in Redis.

**Shards + replicas across nodes, and how a query fans out:**

![Elasticsearch cluster topology](./images/10-es-cluster-topology.svg)

---

# Q14. Why use Caching if Elasticsearch is already fast?

### Professor

Redis AND Elasticsearch — isn't Elasticsearch enough?

### Answer

They solve different problems. Redis stores frequently accessed objects (e.g., IPL Final, Coldplay, Taylor Swift) — instead of asking Elasticsearch every time, Redis immediately returns results. Typical flow: `Client → Redis Cache → (Miss) → Elasticsearch → Store in Redis → Return Response`. Cache reduces repeated work.

---

### Professor's Cross-Question

**Cache invalidation on new event?**

**Answer:** TTL + invalidate popular query keys on index update; or short TTL (30–60s) for search results.

**The cache-aside pattern as a sequence diagram (hit vs miss path):**

![Search request flow with cache-aside pattern](./images/09-search-cache-aside-sequence.svg)

---

# Q15. End-to-End Request Flow

**Search:** `User → API Gateway → Search Service → Redis Cache → (Cache Miss) → Elasticsearch → (Cache Result) → User`.

**Event Details:** `User → Gateway → Event Service → PostgreSQL → User`.

**Booking:** `User → Booking Service → Redis Lock → Payment → Stripe → Webhook → Database Transaction → BOOKED`.

---

# Complete Architecture

```text
                         Users
                           │
                           ▼
                     API Gateway
        ┌─────────────┼──────────────┐
        ▼             ▼              ▼
 Event Service   Search Service   Booking Service
        │             │              │
        │             ▼              ▼
        │      Elasticsearch     Redis Lock (TTL)
        │             │              │
        └─────────────┴──────────────┘
                      ▼
                 PostgreSQL
                      │
                      ▼
                    Stripe
                      │
                 Payment Webhook
```

**Rendered version of the same architecture** — the canonical diagram for this whole series:

![Full system architecture](./images/02-full-system-architecture.svg)

---

# Advanced Interview Questions

1. **Design virtual waiting room for 10M users on drop.** → Queue at gateway, token to browse/book, rate limit, pre-warm cache.
2. **Prevent bots sniping tickets.** → CAPTCHA, device fingerprint, rate limits, fraud ML (out of scope unless asked).
3. **Dynamic pricing.** → Price service + cache; booking still uses locked price at reserve time.
4. **Multi-region deployment.** → Read replicas per region; booking writes to primary or use consensus for inventory (hard problem — mention trade-offs).
5. **Exactly-once booking on webhook retry.** → Idempotency key on payment intent + unique constraint on booking.
6. **Search ranking.** → Elasticsearch scoring (BM25), boost upcoming dates, geo distance.
7. **Cold start Elasticsearch.** → Bulk reindex from Postgres snapshot.
8. **Compare Solr vs Elasticsearch.** → Both inverted index engines; ES common in cloud-native stacks.
9. **Kafka in this design?** → Optional for index updates, email, analytics — not required for MVP.
10. **CDN role?** → Static assets, event images; not for dynamic seat maps.

---

# Final Viva Revision (One-Line Answers)

*(Consolidates the transcript's "Professor's Favorite Cross Questions" and "Final Viva Revision" sections into one table — same facts, no duplication.)*

| Question | One-line Answer |
| -------- | --------------- |
| First step in HLD? | Requirement gathering |
| Why APIs before HLD? | Define system interactions first |
| Why microservices? | Independent scaling and deployment |
| Why API Gateway? | Single entry point — routing, auth, rate limiting |
| Why Event Service? | Single responsibility for event data |
| Why Search Service? | Search workload differs from booking |
| Why Booking Service? | Requires transactions and reservation logic |
| Read-heavy or write-heavy? | Read-heavy |
| Booking priority? | Strong consistency |
| Search priority? | High availability |
| Why reserve seat? | Prevent concurrent bookings |
| Why PostgreSQL? | ACID transactions and relationships |
| Why Redis? | Fast in-memory temporary locks and caching |
| Why TTL? | Auto-expiry of reservations without cleanup jobs |
| Why not Cron? | Delayed expiration |
| Why not HashMap? | Doesn't work across multiple servers |
| Why Distributed Lock? | Shared reservation state across booking instances |
| Why DB transaction? | Final consistency guarantee |
| Why not store reservations permanently? | Reservations are temporary; permanent state belongs in the database |
| Why not store everything in Redis? | Redis is not the source of truth — memory can be lost |
| Why Stripe? | Secure payment processing and PCI compliance |
| Why Webhook? | Payment is asynchronous |
| Why Elasticsearch? | Optimized full-text search |
| Why not SQL LIKE? | Full table scan at large scale |
| Why not store booking in Elasticsearch? | Eventually consistent; booking needs strong consistency |
| Source of truth? | PostgreSQL |
| Temporary reservation? | Redis |
| Search index? | Elasticsearch |
| Inverted index? | Word → document IDs |
| Fuzzy search? | Typo-tolerant matching |
| ES crash impact? | Search down; booking OK |
| Postgres crash impact? | Booking down; stale search possible |
| Why Redis + ES? | Cache hot queries vs index all text |
| Polyglot persistence? | Right store per requirement |
| Leading % in LIKE? | Breaks B-Tree index use |
| Sync ES first? | No — Postgres is truth |
| Shard/replica? | Scale and HA for ES cluster |

---

## Interview Tip

One thing interviewers consistently look for is **trade-offs**, not just technologies. Instead of saying "Use Redis," say: "I use Redis because reservations are temporary — it provides low-latency in-memory access with TTL for automatic expiry. Final ownership is still stored in PostgreSQL because bookings require durable ACID transactions." That style of answer demonstrates architectural thinking rather than tool memorization.

**Where every caching/fast-storage layer fits** — Redis-as-lock (Part 3), Redis-as-cache (this part), and CDN each solve a different problem and are easy to conflate:

![Caching layers overview](./images/12-caching-layers-overview.svg)

---

## Complete Series Index

| Part | File | Focus |
| ---- | ---- | ----- |
| 1 | [01_requirements_api_database.md](./01_requirements_api_database.md) | Requirements, CAP, entities, APIs |
| 2 | [02_high_level_design_booking_flow.md](./02_high_level_design_booking_flow.md) | Microservices, gateway, Stripe, webhooks |
| 3 | [03_redis_distributed_lock_scaling.md](./03_redis_distributed_lock_scaling.md) | Redis lock, TTL, three approaches, scaling |
| 4 | [04_elasticsearch_deep_dives.md](./04_elasticsearch_deep_dives.md) | Search optimization, failures, revision |

These four parts together cover the complete Ticket Booking System HLD discussed in the transcript, organized into a structured viva format suitable for interviews and exams.

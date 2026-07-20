# SST High Level Design 101 — Final Revision Notes

This folder contains complete revision notes for the HLD course. Every file is written in descriptive, simple language so you can read it like a textbook chapter rather than a bullet-point cheat sheet. The goal is to help you walk through a system design interview from the first question to the final architecture, using the same thinking order your professor taught in class.

---

## How to Use These Notes Before an Interview

In an HLD interview, you are rarely asked to "implement Redis" or "draw a Trie." You are given a vague problem such as "Design a messaging app" or "Design IRCTC" and the interviewer watches how you think. The correct order is always the same, and you should internalize it until it becomes automatic.

First, clarify the problem. Ask what features are in scope and what is out of scope. Define functional requirements in terms of APIs or user actions. Define non-functional requirements such as latency, availability, consistency, and scalability. Only after that should you estimate scale: daily active users, reads per second, writes per second, storage per day, and long-term storage. Then design the data model and choose a sharding key. Then decide whether caching is needed at all — and if yes, what type of cache, what eviction policy, and what invalidation strategy. Finally, add load balancing, replication, queues, and optimizations.

Caching is almost never the first answer. It is one of the last steps, justified by calculations. Many candidates fail interviews because they say "use Trie and Redis" before understanding the problem. These notes train you to avoid that mistake.

---

## Course Map — What Each File Covers

| File | Sessions | Topics |
|------|----------|--------|
| [01-introduction-scaling-dns.md](./01-introduction-scaling-dns.md) | Session 1 | Why HLD exists, DSA vs HLD vs LLD, distributed challenges, durability/availability/consistency, vertical vs horizontal scaling, Delicious case study, DNS, ICANN, load balancer introduction |
| [02-load-balancing-consistent-hashing.md](./02-load-balancing-consistent-hashing.md) | Session 2 | Load balancers, routing strategies, mod hashing problems, consistent hashing, hash ring, virtual nodes, cascading failure, health checks |
| [03-caching-fundamentals.md](./03-caching-fundamentals.md) | Sessions 3–4 | Caching hierarchy, client/server/CDN caches, eviction policies, consistency levels, invalidation (TTL, write-through, write-around, write-back), five-step caching framework |
| [04-caching-case-studies.md](./04-caching-case-studies.md) | Session 5 | Online Judge, Facebook Newsfeed (profile vs feed, fan-out, recent-post cache, message queues) |
| [05-replication-cap-theorem.md](./05-replication-cap-theorem.md) | Sessions 6–7 | Replication vs sharding, CAP theorem, master-slave, quorum, tunable consistency, leader election |
| [06-sharding-sql-nosql.md](./06-sharding-sql-nosql.md) | Session 9 | Stateless app servers, sharding key properties, Facebook/WhatsApp/IRCTC sharding examples, SQL pros/cons at scale |
| [07-nosql-lsm-tree.md](./07-nosql-lsm-tree.md) | Sessions 10–11 | WAL, B+ trees, buffer pool, MemTable, SSTables, compaction, sparse index, Bloom filters, Redis |
| [08-search-typeahead-case-study.md](./08-search-typeahead-case-study.md) | Sessions 12–13 | Requirement gathering, scale estimation, Trie vs HashMap, Redis cluster, batch writes, EMA/trending |
| [09-messaging-application-case-study.md](./09-messaging-application-case-study.md) | Sessions 12, 14–15 | WhatsApp design, APIs, ordering, idempotency, user-ID sharding, Cassandra, WebSockets, async replication |
| [10-microservices-communication.md](./10-microservices-communication.md) | Session 6 (partial) | Monolith vs microservices, inverted index, Elasticsearch, API Gateway, sync vs async, gRPC, Protocol Buffers |
| [11-irctc-case-study.md](./11-irctc-case-study.md) | Sessions 13, 16 | Booking consistency, available seats table, segment overlap, locking, train-ID sharding, caching availability |
| [12-event-tracking-kafka-netflix.md](./12-event-tracking-kafka-netflix.md) | Session 17+ | Event tracking, Kafka, pub-sub, analytics pipelines, recommendation systems, Netflix introduction |
| [13-interview-playbook.md](./13-interview-playbook.md) | All | Step-by-step interview template with examples for every major case study |
| [14-interview-scenario-playbook.md](./14-interview-scenario-playbook.md) | All | **Start here for diagram interviews** — generic flow, APIs (GET/POST), request path, local vs global cache, consistency vs latency, full notification system example |
| [15-generic-hld-architecture-template.md](./15-generic-hld-architecture-template.md) | All | **Master diagram** — all boxes (CDN, DNS, LB, cache, queue, workers, DB, external APIs), CRUD API templates, request/response JSON, read vs write flows |
| [HLD-QUIZ-COMPLETE-GUIDE.md](./HLD-QUIZ-COMPLETE-GUIDE.md) | All | **Quiz answers + concepts** — every HLD101 quiz question with correct options, explanations, and interview cheat sheets |

### YouTube / Viva Handbooks (`youtube/`)

Long-form viva scripts — speak 10–15 minutes without notes. Same build-block-by-block style as course case studies.

| File | Case Study |
|------|------------|
| [youtube/online_judge/01_introduction_HLD.md](./youtube/online_judge/01_introduction_HLD.md) | System design crash course — client to production architecture |
| [youtube/online_judge/02_online_judge_HLD.md](./youtube/online_judge/02_online_judge_HLD.md) | Online Judge — **complete handbook** (PART 0: Hello Interview flow + PART 1–5: viva depth) |
| [youtube/online_judge/03_online_judge_hellointerview_HLD.md](./youtube/online_judge/03_online_judge_hellointerview_HLD.md) | *(redirect)* — content merged into `02`; quick index only |
| [youtube/ticket_master/readme.md](./youtube/ticket_master/readme.md) | **TicketMaster / ticket booking** — 4-part viva series (requirements → Redis → Elasticsearch) |

---

## The Universal HLD Interview Template

When any design question appears, follow this sequence in order. Do not skip steps even if you feel you already know the answer.

**Step 1 — Clarify and scope the problem.** Restate what you are building in one sentence. Ask about MVP features. Explicitly list what you are not building (personalization, trending, geolocation, UI details, etc.).

**Step 2 — Functional requirements.** Describe what the system must do. Translate features into APIs: GET for reads, POST for writes. Mention pagination wherever large lists appear.

**Step 3 — Non-functional requirements.** Rank priorities. For typeahead, latency beats consistency. For IRCTC booking, immediate consistency beats latency. For Instagram likes, inconsistency is acceptable. For messaging, you need both low latency and the illusion of strong consistency.

**Step 4 — Scale estimation (back-of-the-envelope).** Estimate DAU, requests per second, read/write ratio, bytes per record, storage per day, and total storage over years. These numbers justify sharding, caching, and database choice.

**Step 5 — Data model and sharding key.** Design tables or documents. Choose a sharding key using the five properties: never NULL, immutable, present in most requests, high cardinality, uniform load distribution.

**Step 6 — High-level architecture.** Draw client → load balancer → app servers → database/cache/queue. Separate stateless app layer from stateful data layer.

**Step 7 — Decide on caching (only if calculations prove it).** Use the five-step caching framework: need, type (local vs global), eviction (usually LRU), invalidation strategy, and load balancing for distributed cache.

**Step 8 — Handle bottlenecks.** Fan-out reads, write explosions, hot shards, double booking, message ordering, trending ranking — address each with a named technique from these notes.

**Step 9 — Trade-offs and failure modes.** Always mention what breaks when a server dies, when the network partitions, or when the cache is stale. Interviewers reward honest trade-off discussion.

---

## Quick Reference — When to Use What

**Vertical scaling** works for small systems and delays problems rather than solving them. **Horizontal scaling** is the path to unlimited growth but introduces distribution, routing, and consistency challenges.

**Consistent hashing** is needed when the same user or key must always reach the same server, and when adding/removing servers should move minimal data. Use it at the database layer and for distributed caches. Application servers can use round robin when they are stateless.

**Caching** reduces latency by keeping frequently accessed data closer to the consumer. Not every query needs a cache. Profile pages on Facebook do not need caching because a single indexed query on one shard is already fast. Newsfeeds need caching because fan-out across hundreds of shards creates unacceptable network latency.

**Immediate consistency** is required for banking, ticket booking, and seat reservation. **Eventual consistency** is acceptable for leaderboards, menus, social feeds, and typeahead counts. **Weak consistency** is acceptable for likes, views, and analytics counters.

**Master-slave replication** gives low-latency writes to one master and fast reads from slaves, but risks data loss if the master fails before slaves sync. **Quorum replication** (R + W > X) gives tunable consistency at the cost of latency.

**SQL** remains the source of truth in many large systems when ACID within a shard matters. **NoSQL (Cassandra, etc.)** fits massive write throughput, horizontal scaling, and tunable consistency. **Redis** fits prefix-to-suggestions mapping and caching layers.

**Message queues** decouple services and absorb traffic spikes. Use them when the producer should not wait for the consumer, such as updating a typeahead cache or propagating posts to a recent-post cache.

---

## Assignment Connection — Search Typeahead Project

If you are building the Search Typeahead assignment, every component maps to course concepts: consistent hashing across three cache nodes, TTL and LRU eviction, batch writes to reduce DB load, EMA or weighted scoring for trending, and metrics for cache hit rate. In viva, explain *why* each piece exists using calculations, not intuition. See [08-search-typeahead-case-study.md](./08-search-typeahead-case-study.md) and [13-interview-playbook.md](./13-interview-playbook.md) for full reasoning.

---

**If you are solving HLD101 quizzes**, start with [HLD-QUIZ-COMPLETE-GUIDE.md](./HLD-QUIZ-COMPLETE-GUIDE.md) — all answers with plain-language “why.”

**If your interview is a scenario + architecture diagram on screen**, open [15-generic-hld-architecture-template.md](./15-generic-hld-architecture-template.md) for the full box diagram and API templates, then follow [14-interview-scenario-playbook.md](./14-interview-scenario-playbook.md) for the spoken script (clarify → APIs → NFR → scale → draw → cache → trade-offs).

For case-study-specific depth, use [13-interview-playbook.md](./13-interview-playbook.md). For foundations, start with [01-introduction-scaling-dns.md](./01-introduction-scaling-dns.md).

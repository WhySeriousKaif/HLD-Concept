# HLD101 — Complete Quiz Guide + Interview Concepts

Everything you need to answer the HLD101 quizzes and explain the ideas in interviews — in plain language.

**How to use this file:** Find your quiz section → read the answer → read **Why** so you can defend it if the interviewer asks follow-ups.

For step-by-step interview flow, see [14-interview-scenario-playbook.md](./14-interview-scenario-playbook.md).  
For architecture diagrams, see [15-generic-hld-architecture-template.md](./15-generic-hld-architecture-template.md).

---

## Part 0 — The Universal Interview Order (Memorize This)

```text
1. Clarify scope (what is IN / OUT of MVP)
2. Functional requirements → APIs (GET reads, POST writes)
3. Non-functional requirements → RANK them (latency vs consistency vs availability)
4. Scale estimation (DAU → QPS → storage/day)
5. Data model + sharding key
6. Draw architecture (client → DNS → LB → app → cache? → DB → queue?)
7. Caching decision (ONLY if math proves you need it)
8. Failure modes + trade-offs
```

**Golden rule:** Never say “use Redis” in step 1. Caching comes after you prove the bottleneck.

---

## Part 1 — Core Concepts (Easy Language)

### Load Balancing

| Layer | Stateful? | Routing | Why |
|-------|-----------|---------|-----|
| App servers | No (stateless) | **Round robin** | Any server can handle any request |
| Database / cache | Yes | **Consistent hashing** | Same user/key must hit same shard |

**Mod hashing (`userId % N`)** breaks when N changes — almost all keys remap.  
**Consistent hashing** only moves keys near the added/removed server.  
**Virtual nodes** spread load when one server dies (avoid cascade failure).

### Local vs Global Cache

| Type | Where | Best for | Bad for |
|------|-------|----------|---------|
| **Local cache** | Inside each app server (RAM or disk) | Huge files (GB test cases), per-machine hot data | Data that any server must see identically |
| **Global cache** | Shared Redis/Memcached cluster | Sessions, prefix→suggestions, rate limits | Moving GB blobs over network still slow |

### Consistency Levels

| Level | Meaning | Examples |
|-------|---------|----------|
| **Immediate / strong** | Read always sees latest write | Banking, IRCTC booking, wallet |
| **Eventual** | Stale for seconds OK | Menus, feeds, leaderboards, typeahead counts |
| **Weak / inconsistent OK** | Approximate counts fine | Likes, views, analytics |

### Invalidation Strategies

| Strategy | Idea | Use when |
|----------|------|----------|
| **TTL** | Entry expires after time | Catalogs, menus, leaderboards |
| **Write-through** | Update DB + cache together | Money, booking |
| **Write-around** | Background job refreshes cache | Heavy analytics (IPL win probability) |
| **Write-back** | Write cache first, sync later | Likes, views (fast, may lose some on crash) |
| **Immutable versioning** | New file = new name; old files ignored | Online judge test cases |

### CAP & PACELC

- **CAP:** During a network partition, you choose **Consistency OR Availability** (Partition tolerance is mandatory).
- **PACELC:** If **no** partition → trade **Latency vs Consistency**.
- **Banking / wallet:** PC/EC — prefer consistency even if slower.
- **Social likes / typeahead:** PA/EL — prefer availability and speed.

### Replication vs Sharding

| | Sharding | Replication |
|---|----------|-------------|
| **Problem solved** | Data too big for one machine | Too many reads / need durability |
| **Effect** | Splits different data across servers | Copies **same** data to multiple servers |
| **Quorum** | R + W > X → strong reads/writes possible | |

### Good Sharding Key (5 rules)

1. Never NULL  
2. Immutable  
3. Present in most requests  
4. High cardinality  
5. Uniform load  

**Examples:** `userId` (Facebook, WhatsApp), `trainId` (IRCTC), `hash(prefix)` (typeahead cache)

---

# QUIZ ANSWERS BY SECTION

---

## Section A — Online Judge (Code Judge) Case Study

### Q1 — How is latency reduced for large test-case files? (Select ONE)

**Answer:** **Large test case files are cached in the application servers.**

Also true in spirit: *Using local caches helps avoid network transfers for subsequent submissions* — but the direct design choice is **local disk cache on each app server**.

**Why not the others:**
- CDN helps static assets near users — but GB test files still must reach the **judge process** on the app server; CDN does not replace local cache here.
- CDNs **can** store binary files — that option is factually wrong.
- Global cache fails because GB still travels over the network.

---

### Q2 — What is cached locally on each app server? (Select ONE)

**Answer:** **The input file for each problem's test cases.**

**Why:** Test cases live in S3 (object storage). Each submission may download hundreds of MB–GB. Cache those files on **local disk** after first fetch. Problem metadata (time limits, tags) is tiny — not the main cache target.

---

### Q3 — Invalidation strategy for test cases (Select ALL)

**Answer:**
- ✅ **Version each test-case file** (e.g. `testcase_v2.txt` with timestamp/version in name)
- ✅ **Store current filename in SQL DB; fetch filename on each request**

**Why not the others:**
- ❌ Midnight refresh — unnecessary fleet-wide invalidation storm
- ❌ 5-minute TTL — not the primary strategy in this case study
- ❌ Two-phase commit to sync all servers — impractical for many local caches

**Key idea:** Make files **immutable**. When tests change, create a **new file** and update DB pointer. Old cached files are never read again; LRU evicts them eventually. No distributed invalidation needed.

---

### Q4 — TTL-based invalidation in code judge (Select ALL)

**Answer:**
- ✅ **TTL gives eventual consistency, but contests need correct test cases immediately** — why TTL alone is weak here
- ✅ **No single TTL gives both perfect freshness and avoids massive re-downloads** — TTL is always a trade-off
- ✅ **Test cases change ~once/year → longer TTL (week/month) can work** when combined with **immutable versioning** (stale files harmless)

**Why not:**
- ❌ TTL requires write-through on every submission — false; submissions don't change test files
- ❌ 5-minute TTL is the chosen solution — the case study uses **versioning**, not short TTL

---

### Q5 — Load balancer for code-judge app servers (Select ALL)

**Answer:**
- ✅ **Round-robin routing**
- ✅ **All app servers can handle submissions for any problem from any user**

**Why not:**
- ❌ Hash by user ID — app servers are **stateless**; no need for sticky routing
- ❌ Route by problem ID — not used; any server can run any problem after local cache warms
- ❌ Per-user server mapping — that's for **stateful** sticky sessions, not this design

**Note:** Test case files are cached **locally per server**. First submission on a server may miss cache; later ones on **that same server** hit local disk. Round robin is fine because cache warm-up happens naturally.

---

## Section B — Contest Leaderboard Case Study

### Q6 — Why is computing ranklist on-the-fly bad? (Select ALL)

**Answer:**
- ✅ **Ranklist for 100K users ≈ 800 MB–1 GB** — too big to compute/download every request
- ✅ **Requires joining many tables (~5 seconds)**
- ✅ **Overloads DB and CPU**
- ✅ **User data on 50–60 shards → fan-out to all shards**

**Why not:**
- ❌ CDN for ranklist — leaderboard is **dynamic** (changes during contest), not static CDN content

---

### Q7 — Leaderboard: cache type + routing (Select ALL)

**Answer:**
- ✅ **Distributed global cache with consistent hashing**
- ✅ **Round-robin routing across app servers**

**Why:**
- Precomputed ranklist (~800 MB) lives in a **shared cache cluster** (too big for one node at scale, needs read scaling).
- App servers are **stateless** → round robin.
- Not CDN (dynamic). Not per-user mapping table (unnecessary).

---

## Section C — Facebook Case Study

### Q8 — How are posts sharded? (Select ALL)

**Answer:**
- ✅ **Posts sharded by user ID** — all of a user's profile data on one shard
- ✅ **Same post stored in both creator's shard AND destination profile user's shard** (when they differ)

**Why not:**
- ❌ Shard by post ID — profile query fans out to every shard
- ❌ Random partition / replicate everywhere — wrong patterns

---

### Q9 — Why NOT precompute entire newsfeed for all users? (Select ALL)

**Answer:**
- ✅ **Every new post invalidates potentially thousands of friends' cached feeds**
- ✅ **Each user's feed pulls from many shards — precomputation is expensive**
- ✅ **Ranking algorithm changes frequently**

**Why not:**
- ❌ "Cannot precompute because immediate consistency required" — feeds tolerate **eventual** consistency

---

### Q10 — Facebook newsfeed solution (Select ALL)

**Answer:**
- ✅ **Precomputing complete newsfeed for all users is NOT practical**
- ✅ **Separate Recent Posts DB (~30 days)** used at runtime to build feed
- ✅ **TTL of 5–6 minutes** for newsfeed cache (users refresh every ~5–6 min)

**Why not:**
- ❌ Entire newsfeed precomputed in global cache — storage explodes (same post in millions of feeds)
- ❌ Two-phase commit to Recent Posts DB — uses **async message queue** instead (eventual consistency)

**Write path:** Post → primary DB → queue → consumer updates recent-post cache.

---

## Section D — Consistent Hashing & Caching Basics

### Q — Consistent hashing implementation (Select ALL)

**Answer:**
- ✅ **Each server hashed multiple times (virtual nodes / k hashes)**
- ✅ **Routing = binary search on sorted ring of hashes**

**Why not:**
- ❌ Route counterclockwise — course uses **clockwise** (first server at or after key on ring)
- ❌ All LBs share one hashmap — LBs must be **stateless** and compute same hash independently
- ❌ Every server occupies every slot — nonsense

---

### Q — Global streaming platform (Select ONE)

**Answer:** **Use CDN to cache large static media close to users.**

Videos/images are static blobs; CDN edge nodes cut latency worldwide.

---

### Q — Replicated cache (all keys on every node), distribute reads (Select ONE)

**Answer:** **Round-robin**

Every node has identical data → any node can serve any read → round robin spreads load.

---

### Q — Quorum X=5, R=3, W=3 (Select ALL)

**Answer:**
- ✅ Read from ≥3 replicas; write to ≥3 replicas
- ✅ **R + W = 6 > 5 → overlapping quorum → strong/immediate consistency possible**
- ✅ Tolerates up to **2** replica failures (still have 3 alive)
- ✅ If **3** replicas fail, quorum cannot be met → reads AND writes denied

**Why not:**
- ❌ "Eventual only; need all 5 for immediate" — quorum **is** how you get immediate consistency without all 5

---

## Section E — Scenario Questions

### Food delivery — 1M orders/day, 10M menu views, nightly menu updates (Select ALL)

**Answer:**
- ✅ **Eventual consistency for menu data**
- ✅ **Cache menus + photos on CDN**

**Why not:** Write-through / quorum on every menu change — overkill for nightly updates. TTL 1 second — wasteful.

---

### E-commerce — 100M items, rare description changes, frequent inventory (Select ALL)

**Answer:**
- ✅ **Shard inventory by product ID (consistent hashing)**
- ✅ **Replicate product descriptions to multiple caches** (read-mostly)
- ✅ **Long TTL (24h) for descriptions**

**Why not:**
- ❌ Local cache for real-time inventory — causes **stale stock** overselling
- ❌ Split one product's inventory across servers — breaks atomic inventory updates

---

### Log analytics — 10 GB/min writes, few reads (Select ALL)

**Answer:**
- ✅ **Eventual consistency + async replication**
- ✅ **Write to master + at least one slave** (durability)
- ✅ **TTL to expire logs after retention (e.g. 45 days)**

**Why not:** Write-everywhere blocking — kills write throughput. Query live ingestion nodes — wrong tier for analytics.

---

### Ride-sharing — 100K drivers, 5M riders, 50K matches/min (Select ALL)

**Answer:**
- ✅ **Partition matching by geographic region**
- ✅ **Local caches for driver locations + periodic sync between servers**

**Why not:** Single centralized matcher — bottleneck. Replicate all locations everywhere — too expensive.

---

### Google profile picture — old picture after update (Select ALL)

**Answer:**
- ✅ **Read hit a replica not yet synced**
- ✅ **Master failed before sync to replicas** (possible)
- ✅ **This is a stale read**
- ✅ **Happens under eventual consistency**

---

### Digital wallet — transfers pending during partition (Select ALL)

**Answer:**
- ✅ **Normal operation: consistency over latency**
- ✅ **Design is PC/EC (not PA/EL)**
- ✅ **Slower but safer**

**Why not:** Availability over consistency during partition — would allow **double spend**. Each replica independently finalizing payments — dangerous.

---

### Video view counts — losing few events OK (Select ALL)

**Answer:**
- ✅ **Write-back: cache first, sync to DB later**
- ✅ **If cache crashes before sync, some views may be lost**

**Why not:** Write-back = strong consistency — false. Write-through for every view — too slow.

---

### Why cache should NOT fetch from DB itself (Select ALL)

**Answer:**
- ✅ **Business logic splits between app and cache**
- ✅ **Duplicated / inconsistent logic**
- ✅ **Cache would need joins, filters, sorting, validation**

Caches are **dumb key-value stores**. App server runs business logic, queries DB on miss, writes result to cache.

---

### Posts per day — 600M MAU, 300M DAU, ~4 posts/day per creator (Select ONE)

**Answer:** **10–12 million**

Rough math: ~1% create content (Pareto) → ~3M creators × 4 posts ≈ **12M posts/day**. Course uses similar logic for 100M/day at 2B DAU scale.

---

### Storage estimate — 100M posts/day, 280 char max (Select ALL)

**Answer:**
- ✅ **Add space for post_id, author_id, timestamps, metadata**
- ✅ **Row size ~500 bytes to 1 KB is reasonable**

**Why not:** Exactly 280 bytes only. 5–10 MB or 100 MB per text post — absurd for text-only.

---

### Two datacenters, network partition (Select ALL)

**Answer:**
- ✅ **Linearizable reads may become unavailable** (if you choose C)
- ✅ **DC2 may serve stale reads if availability prioritized**

**Why not:** CAP is never irrelevant. DC2 writes without coordination cannot guarantee linearizability.

---

### PACELC — PC/EC design (Select ALL)

**Answer:**
- ✅ **During partition: choose consistency (PC)**
- ✅ **Else (normal): choose consistency over latency (EC)**

---

### Master-slave — master fails, continue writes (Select ALL)

**Answer:**
- ✅ **Elect a slave as new master**
- ✅ **Old master rejoins as slave when back**
- ✅ **Writes normally go to master**
- ✅ **Leader election via ZooKeeper (or similar)**

---

### Read-heavy news app (Select ALL)

**Answer:**
- ✅ **Add DB replicas**
- ✅ **Read from replicas**
- ✅ **Replication across multiple servers**

**Why not:** Sharding alone doesn't fix read throughput if one primary serves all reads. All replicas on same machine — no benefit.

---

### Transaction across two shards (Select ALL)

**Answer:**
- ✅ **ACID across shards is harder**
- ✅ **2PC adds latency and complexity**
- ✅ **Network failures make distributed transactions hard**

**Why not:** Sharding makes transactions simpler — opposite. SQL easy ACID distributed — false.

---

### Europe slow images, India fast (Select ALL)

**Answer:**
- ✅ **CDN not configured globally**
- ✅ **CDN edge nodes missing in Europe**

---

## Section F — Search Typeahead Assignment

### Consistent hashing for prefix keys (Select ALL)

**Answer:**
- ✅ **Consistent hashing decides which cache node owns a prefix key**
- ✅ **Virtual nodes reduce load imbalance**
- ✅ **Sharding key is the prefix / search term — single-node lookup, no read fan-out**

**Why not:** Guarantees equal requests — false. Unlike trie, all prefixes on different shards must fan out — that's trie sharding problem, not Redis prefix-key design.

---

### Batch writes (Select ALL)

**Answer:**
- ✅ **Updating SQL count is simpler than updating every prefix in cache**
- ✅ **Update cache only after count crosses threshold (e.g. factor of 1000)**
- ✅ **Large count jump may require repositioning in top-10 for all prefixes of that term**

**Why not:** Must update every prefix immediately — that's the naive approach batching avoids. SQL auto-updates cache — false.

---

### Trending searches (Select ALL)

**Answer:**
- ✅ `score = allTimeCount + recentWindowCount × weight`
- ✅ **Exponentially decayed counts (EMA)**
- ✅ **Time buckets: 5 min, 1 hour, 24 hours**

**Why not:** `allTimeCount` only — not trending. Permanent ×100 forever — distorts ranking permanently.

---

### Banking sharding (Select ALL)

**Answer:**
- ✅ **`user_id` is a good sharding key**
- ✅ **Transfer between two users may touch two shards**
- ✅ **`transaction_id` is bad sharding key** (generated after request, not in most lookups)

---

### SQL update internals (Select ALL)

**Answer:**
- ✅ **Find the row/page**
- ✅ **Check schema constraints**
- ✅ **Modify page in memory (buffer pool)**

**Why not:** Always overwrite disk immediately — WAL and buffer pool defer disk writes.

---

### E-commerce outgrows single DB (Select ALL)

**Answer:**
- ✅ **Sharding partitions data horizontally**
- ✅ **Sharding increases read/write throughput**
- ✅ **Routing logic needed to find correct shard**

**Why not:** Replication alone fixes storage capacity — it copies same data, doesn't split it. Sharding prevents data loss — replication does.

---

## Section G — Section-1 Quick Questions

| Question | Answer |
|----------|--------|
| Virtual nodes purpose | **Improve load distribution** |
| LSM good for writes because | **Convert random writes into sequential writes** |
| Compaction purpose | **Remove overwritten/deleted values and merge sorted files** |
| Payment → email receipt async | **Publish event to message queue** |
| CDN stale menu images fix | **Versioned image URLs; update DB reference** |
| Double wallet deduction on retry | **Idempotency** |
| Microservices high-volume structured data | **gRPC + Protocol Buffers** |
| X=5, W=3, R=3 useful because | **Quorum-based consistency** |
| Stale cache race (read old → write cache with old) | **Race condition** |
| Redis keys gone before TTL at memory limit | **Evicted by eviction policy (e.g. LRU)** |
| Mod hash % N, add node, hit rate collapses | **Most keys remapped due to modulo hashing** |
| FK constraints with different shard keys | **One shard cannot enforce global referential integrity** |
| Payment notify email without blocking | **Message queue (Kafka/RabbitMQ)** |

---

## Section H — Section-2 Scenarios

### Uber-like system DB choices (Select ALL)

**Answer:**
- ✅ **Time-series / append store for historical GPS traces**
- ✅ **In-memory spatial index for latest driver locations**
- ✅ **SQL for bookings** (strong transactions)

---

### GPS every 6 seconds — live vs historical (Select ALL)

**Answer:**
- ✅ **Write every GPS update to historical store** (full history)
- ✅ **Update live spatial index only when it affects matching** (e.g. crossing spatial cell)

**Why not:** Random 10% sample for live matching — breaks correctness.

---

### Video streaming — 720p screen, 1 Gbps network (Select ALL)

**Answer:**
- ✅ **Serve at most 720p by default**
- ✅ **Consider CPU/GPU decode ability**
- ✅ **Store multiple variants (240p–720p)**

---

### Aggressive prefetch all future chunks (Select ALL)

**Answer:**
- ✅ **Helps buffering but wastes bandwidth if user quits**
- ✅ **Bad for users who seek frequently**
- ✅ **Just-in-time download reduces waste**

---

### Duplicate message "Are you watching closely?" (Select ALL)

**Answer:**
- ✅ **Client retried after missing ACK; first request already succeeded**
- ✅ **Unique constraint on (sender_id, client_message_id)**
- ✅ **Idempotent send using client-generated message_id**

---

### WhatsApp + Slack 100K member channels (Select ALL)

**Answer:**
- ✅ **1:1 messages sharded by user_id → efficient inbox reads**
- ✅ **Copying every group message to every member shard = write fan-out disaster**
- ✅ **Large groups: messages by conversation_id → efficient group history**
- ✅ **Hybrid: user-centric for inbox + conversation-centric for large groups**

---

### Messaging — user_id sharding, send A→B (Select ALL)

**Answer:**
- ✅ **2PC to both shards works but high latency**
- ✅ **Write sender first + async receiver breaks delivery guarantee**
- ✅ **Write receiver first, then ACK — receiver shard is source of truth for delivery**
- ✅ **Sender shard can be updated async (may be temporarily stale)**
- ✅ **Async sender update needs durable queue + retries**

**WhatsApp pattern:** Write receiver shard → return success → async update sender shard.

---

### Social commerce — replication factor 3 (Select ALL)

**Answer:**
- ✅ **Likes: W=1, R=1 → fast, stale OK**
- ✅ **Wallet: W=2, R=2 safer than W=1, R=1 (quorum overlap)**
- ✅ **W=3 → lower write availability**
- ✅ **R=3 → higher read latency**

---

### Multi-region concert booking — 10K seats (Select ALL)

**Answer:**
- ✅ **Single leader/authoritative region per concert** (avoid double-selling)
- ✅ **Approximate "seats filling fast" from local replica OK; seat confirmation needs strong path**

**Why not:** Multi-leader independent booking during partition — double sell. Local replica alone always safe for confirm — false.

---

### Consistent hashing ring exercise (positions 0–99)

Servers: S1→{10,55}, S2→{25,70}, S3→{40,65}, S4→{85,95}

| Statement | Correct? |
|-----------|----------|
| S3 down → key 06:00 (hash=60) → S2 | ✅ Yes (next clockwise after 60 without S3@65 is S2@70) |
| Key 04:50 (hash=45) → S1 | ✅ Yes (next clockwise: 55) |
| Key 11:50 (hash=15) → S1 because [10,55] | ❌ No → goes to **S2@25** (first node ≥15) |
| S2 down → key 02:50 (hash=25) → S1 | ❌ Typically goes to **S3@40** (next after removed 25) |
| Add S5 at 100,125 → keys move from S4 to S5 | ⚠️ Depends on mod 100; new nodes steal range from neighbors |

**Hash formula:** `H("HH:MM") = (HH × 10 + floor(MM/10)) % 100`

---

### Chat search at high write volume (Select ALL)

**Answer:**
- ✅ **Per-user inverted index (term → message IDs)**
- ✅ **Time-sorted keys for recent messages**
- ✅ **Denormalized structures (messages_by_user, messages_by_term)**

---

### E-commerce flexible product attributes (Select ALL)

**Answer:**
- ✅ **Document DB / JSON-like documents**
- ✅ **Wide-column NoSQL partitioned by product_type**
- ✅ **Indexes on brand, price, category**

---

### IoT temperature readings (Select ALL)

**Answer:**
- ✅ **LSM-tree storage for sequential writes**
- ✅ **Wide-column / time-series store partitioned by device_id + time bucket**

**Why not:** Single partition for all devices — hot shard.

---

### Redis spike at 12:00 PM — hit rate drops (Select ALL)

**Answer:**
- ✅ **Many hot keys expired at same time (cache stampede)**
- ✅ **Thundering herd recomputes same data simultaneously**
- ✅ **LRU evicted many hot keys at once under memory pressure**

---

### Profile picture stale — cache-aside (Select ALL)

**Answer:**
- ✅ **Cache not invalidated after DB update**
- ✅ **TTL too long**
- ✅ **Multiple cache keys; only one invalidated**
- ✅ **CDN or browser still serving old image**

---

### 92% hit rate but p95 latency 1.5s (Select ALL)

**Answer:**
- ✅ **Cached objects huge → expensive serialize/deserialize**
- ✅ **Many sequential cache calls instead of batching**
- ✅ **8% misses on expensive hot paths dominate tail latency**
- ✅ **Hit rate alone hides tail latency problems**

---

## Section I — Cassandra (Section-3)

### Why Cassandra was built (Select ALL)

**Answer:**
- ✅ **Commodity hardware**
- ✅ **Very high write throughput**
- ✅ **No single point of failure**
- ✅ **Geographic replication**

**Why not:** Full relational semantics — that's SQL.

---

### Cassandra load balancing (Select ALL)

**Answer:**
- ✅ **Move lightly loaded nodes on ring to balance**
- ✅ **Incremental scalability when adding nodes**

**Why not:** Avoids multiple tokens — Cassandra **uses** virtual nodes. Perfectly uniform without help — false.

---

### Cassandra write throughput (Select ALL)

**Answer:**
- ✅ **Sequential commit log (WAL)**
- ✅ **Buffer in MemTable, flush to immutable SSTables**
- ✅ **Compaction merges files**
- ✅ **Immutable on-disk files → lockless reads/writes**

---

### Cassandra + Facebook Inbox Search (Select ALL)

**Answer:**
- ✅ **Column-family: user's searchable index under user key**
- ✅ **Time-sorted columns for inbox order**
- ✅ **High write throughput for continuous message indexing**

---

### Cassandra read optimization (Select ALL)

**Answer:**
- ✅ **Check MemTable (memory) first**
- ✅ **Bloom filters skip impossible SSTables**
- ✅ **Compaction reduces files to search later**

---

### Code judge LB (repeat) + Facebook newsfeed + Leaderboard + Log analytics

Same answers as Sections A, B, C, E above.

---

# Part 2 — Case Study Quick Memory Cards

## Online Judge
```text
Problem: GB test files from S3 every submission
Cache:   LOCAL DISK on each app server (NOT global Redis, NOT CDN)
LB:      Round robin, stateless apps
Invalid: Immutable files + new filename + SQL pointer (NOT TTL storm)
Return:  Avoid network transfer on cache hit
```

## Contest Leaderboard
```text
Problem: Ranklist = 800MB, 5s SQL joins, 50+ shard fan-out
Cache:   Precomputed ranklist in DISTRIBUTED global cache + consistent hashing
LB:      Round robin on app servers
Invalid: TTL / periodic refresh (eventual consistency OK for leaderboard)
```

## Facebook Profile
```text
Query:   posts where creatorId=X OR recipientId=X
Shard:   userId
Cache:   NO — single shard indexed query is fast enough
Extra:   Duplicate cross-wall posts on both shards
```

## Facebook Newsfeed
```text
Problem: 1000 friends → fan-out to hundreds of shards
Cache:   Recent Posts (~30 days), NOT full precomputed feed
Write:   DB → queue → async cache update (eventual)
TTL:     5–6 minutes on feed cache
Replica: Cache tier replicated → leads to CAP discussion
```

## Typeahead
```text
Scale:   ~2M typeahead RPS, 300+ TB over years
Store:   prefix → top 10 in Redis cluster
Shard:   consistent hashing on full prefix
Writes:  BATCH (every N sec or count threshold 1000)
Trie:    Natural idea but write explosion + hot prefixes if sharded by letter
Trend:   EMA / time buckets / recent weight
```

## IRCTC
```text
Shard:   trainId (NOT userId — prevents double booking)
Lock:    Pessimistic on available_seats
Cache:   Availability reads maybe; NEVER cache booking write path
CAP:     Consistency > availability
```

## Messaging (WhatsApp)
```text
Shard:   userId
Store:   Message on BOTH sender and receiver shards
Send:    Write receiver shard FIRST → ACK → async sender shard
Idempotency: client_message_id on retries
Real-time: WebSocket
```

---

# Part 3 — Decision Matrix (Interview Cheat Sheet)

| If you see… | Think… |
|-------------|--------|
| GB files per request | Local disk cache on app server |
| Static images/videos worldwide | CDN |
| Same key must hit same server | Consistent hashing |
| Stateless app tier | Round robin |
| Money / seats / booking | Strong consistency, pessimistic lock, no stale cache on writes |
| Likes / views / analytics | Write-back cache OK |
| Fan-out to 100+ shards on read | Cache denormalized data (recent posts, ranklist) |
| Menu updated nightly | CDN + eventual consistency + long TTL |
| POST may retry | Idempotency key |
| Mod hash cache cluster resize | Hit rate collapse — use consistent hashing |
| R+W > X | Quorum strong reads/writes |
| Partition + wallet | Sacrifice availability, not consistency |
| Cache miss stampede at same time | TTL expiry alignment — add jitter / write-around |

---

# Part 4 — Common Wrong Answers (Don't Say These)

| Wrong | Right |
|-------|-------|
| "High traffic → add Redis" | "At X QPS and Y ms query, cache saves Z ms; need H% hit rate" |
| "Use CDN for test case files" | Local disk cache on judge server |
| "Shard posts by postId for Facebook profile" | Shard by userId |
| "Precompute every user's full newsfeed" | Recent posts cache + runtime merge |
| "Route judge server by problemId" | Round robin; local cache warms per server |
| "TTL fixes test case consistency" | Immutable versioning + DB filename |
| "Cache should query DB itself" | App server queries DB, cache stores result |
| "Replication increases storage capacity" | Sharding splits data; replication copies it |

---

# Part 5 — Files in This Repo

| File | Use for |
|------|---------|
| [01-introduction-scaling-dns.md](./01-introduction-scaling-dns.md) | DNS, scaling basics |
| [02-load-balancing-consistent-hashing.md](./02-load-balancing-consistent-hashing.md) | LB, hash ring, virtual nodes |
| [03-caching-fundamentals.md](./03-caching-fundamentals.md) | Eviction, invalidation, 5-step framework |
| [04-caching-case-studies.md](./04-caching-case-studies.md) | Online judge + Facebook |
| [05-replication-cap-theorem.md](./05-replication-cap-theorem.md) | CAP, quorum, master-slave |
| [06-sharding-sql-nosql.md](./06-sharding-sql-nosql.md) | Sharding keys |
| [07-nosql-lsm-tree.md](./07-nosql-lsm-tree.md) | LSM, Bloom, compaction |
| [08-search-typeahead-case-study.md](./08-search-typeahead-case-study.md) | Typeahead assignment |
| [14-interview-scenario-playbook.md](./14-interview-scenario-playbook.md) | Live interview script |
| [15-generic-hld-architecture-template.md](./15-generic-hld-architecture-template.md) | Master diagram + APIs |

---

**Last tip for quizzes:** When stuck, ask: *Is this stateful or stateless? Is stale data harmful? Is the blob huge? Does one query fan out to many shards?* — four questions answer most HLD101 questions.

Amazon S3 Bucket -> 
SQl -> store the details of movies 
movie itself is stored in Am S3


we can load  balancer -> multiple serves ->CDN 

Adaptive Bitrate Streaming 
not all need to have 8k due to diff conf of dev,
bandwidth differ
forcer for 1080 p
client automatically picks the best one 
transcode or downsample 
Netflix changin the resolution 
The player continuously measures the available bandwidth and selects the highest resolution that can be streamed without buffering.
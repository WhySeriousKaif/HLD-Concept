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

**Correct answers:**
- ✅ **Add space for post_id, author_id, profile_id, timestamps, and small metadata**
- ✅ **A row-size estimate of 500 bytes to 1 KB is reasonable**

---

#### ❌ Option 1: Use exactly 280 bytes/post because only content matters

**Why wrong:** A DB row includes post_id, author_id, timestamps, visibility, like/reply counts, metadata — not just text.

**🎯 Remember:** Never estimate text size only. Always include **metadata**.

---

#### ✅ Option 2: Add space for post_id, author_id, profile_id, timestamps, and small metadata

**Why correct:** Real row = content + IDs + timestamps + flags + metadata → realistic estimate.

**🎯 Remember:** Storage estimation must account for **metadata and indexes**.

---

#### ❌ Option 3: Row size 5–10 MB is reasonable

**Why wrong:** Question says **no images/videos**. Text posts are tiny. 5 MB is photo-scale — unrealistic.

**🎯 Remember:** Text posts → **hundreds of bytes to ~1 KB**, not MB.

---

#### ✅ Option 4: Row size 500 bytes to 1 KB is reasonable

**Why correct:** ~280 bytes content + ~150–500 bytes metadata ≈ 500 B–1 KB. Standard HLD interview assumption.

**🎯 Remember:** Simple text record → **500 B–1 KB per row**.

---

#### ❌ Option 5: Row size 100 MB per post is reasonable

**Why wrong:** 100 MB is video-scale. Sanity check: text → bytes/KB, image → MB, video → 100 MB+.

**🎯 Remember:** Always sanity-check unit scale.

---

#### 📌 Storage Estimation Rules

Include: content + IDs + timestamps + metadata + index overhead. Typical: text **500 B–1 KB**, image **1–5 MB**, video **100 MB+**.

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

**Correct answers:**
- ✅ **Consistent hashing decides which cache node owns a prefix key**
- ✅ **Virtual nodes can reduce load imbalance between cache nodes**

---

#### ✅ Option 1: "Consistent hashing decides which cache node owns a prefix key."

**Why correct:** In a distributed cache, every **prefix** (`w`, `wh`, `why`) is hashed with consistent hashing → lands on one cache node (e.g. `hash("why")` → Cache Node 3). Consistent hashing decides **which node stores that prefix**.

**🎯 Remember:** Consistent hashing maps a key (cache key / prefix / user ID) to a node while **minimizing data movement** when nodes are added or removed.

---

#### ✅ Option 4: "Virtual nodes can reduce load imbalance between cache nodes."

**Why correct:** Without virtual nodes, one physical server may own a **huge arc** of the ring and get disproportionate traffic. Virtual nodes (A1, A2, A3 on the ring for Server A) spread ranges more evenly across all servers.

**🎯 Remember:** Virtual nodes improve **approximate** load balancing in consistent hashing — not perfect, but much better than one point per server.

---

#### ❌ Option 2: "Consistent hashing guarantees that each cache node gets exactly the same number of requests."

**Why wrong:** Consistent hashing distributes keys **approximately evenly**, not exactly. **Hot keys** break balance — e.g. `"iphone"` gets 10M requests while `"banana"` gets 10, even on different nodes; one node still gets crushed.

**🎯 Remember:** Consistent hashing ≠ perfect load balancing. It gives **approximate balance**, not exact balance.

---

#### ❌ Option 3: "Unlike a trie, consistent hashing stores related prefixes such as why, why i, and why is on different shards, so every suggestion request must fan out to all shards."

**Why wrong:** The fatal word is **must** fan out to **all shards**. In a properly designed typeahead system, you hash the **prefix** the user typed (e.g. `"why"`) → one node. Suggestions for `"why"` live under that prefix key; the read goes to **one shard**, not every shard. Fan-out to all shards is a **bad sharding design**, not the intended Redis + consistent hashing design.

**🎯 Remember:** Good sharding **avoids fan-out**. Fan-out = one user request becomes many shard queries — expensive.

---

#### ❌ Option 5: "The sharding key is the full search_term, not the prefix, hence the read request does not fan out."

**Why wrong:** Typeahead users type **prefixes**, not complete terms. User types `"ap"` → return `apple`, `application`, `apply`. Cache is organized by **prefix** (`"ap"`), not by final search term (`"apple"`). Sharding on full search term splits related suggestions across shards and makes prefix lookup hard.

**🎯 Remember:** Typeahead indexes and shards by **prefix**, because users search using prefixes as they type.

---

#### 📌 30-Second Revision

| Topic | One line |
|-------|----------|
| Consistent hashing | Maps keys to nodes; minimal remapping on scale-out |
| Load balance | Approximate only — hot keys still hurt |
| Virtual nodes | Spread ring ranges; reduce imbalance |
| Typeahead | Prefix is the shard/cache key |
| Fan-out | Querying many shards for one read — avoid on read path |

---

### Batch writes (Select ALL)

**Correct answers:**
- ✅ **Updating the SQL count for a search term is simpler than updating the key-value based typeahead cache**
- ✅ **Updating the cache only after the count crosses a factor of 1000 is a good solution**
- ✅ **If a search term's count increases significantly, we may need to reconsider its position in the Top 10 list for all prefixes**

**Core idea:** SQL stores latest search counts (source of truth). Typeahead cache stores **Top-K per prefix**. Updating every prefix on every search is too expensive → **batch / threshold-based cache updates**.

---

#### ✅ Option 1: "Updating the SQL count for a search term is simpler than updating the key-value based typeahead cache."

**Why correct:** Search `"why is the sky blue"` → SQL: one `UPDATE` on one row. Cache: must check if term should enter Top 10 for **every prefix** on the path (`w`, `wh`, `why`, `why i`, `why is`, …). Each prefix has its own Top 10 list → cache updates are far more expensive.

**🎯 Remember:** SQL updates **one record**. Typeahead cache may touch **many prefix lists**.

---

#### ❌ Option 2: "If 'why is the sky blue' is searched once, we must immediately update the cache for every prefix."

**Why wrong:** At 100M+ searches/day, immediate per-prefix cache rewrite on every search = huge write overhead. Instead: **update SQL immediately** (or via queue), **refresh cache periodically** or when count crosses a **significant threshold**.

**🎯 Remember:** Don't update cache on every event. Use **batch** or **threshold-based** updates.

---

#### ✅ Option 3: "Updating the cache only after the count crosses a factor of 1000 is a good solution."

**Why correct:** `iphone` count 1000 → 1001: Top 10 ranking likely unchanged. Refreshing cache is wasteful. Wait until count jumps meaningfully (1000 → 2000 → 5000) when ranking may actually change. This is **threshold-based update**.

**🎯 Remember:** Refresh cache when ranking is **likely** to change, not after every search.

---

#### ❌ Option 4: "Since SQL has the latest count, the typeahead cache will automatically return updated Top 10 results."

**Why wrong:** SQL and cache are **separate systems**. SQL may show `iphone = 2000` while cache still has `iphone = 1200`. Nothing auto-syncs. A **batch job / background worker** must explicitly refresh cache.

**🎯 Remember:** Cache does **not** auto-update when DB changes. **DB = latest truth. Cache = fast copy (may be stale).**

---

#### ✅ Option 5: "If a search term's count increases significantly, we may need to reconsider its position in the Top 10 list for all prefixes."

**Why correct:** `apple` at 100 → suddenly 1M after Apple WWDC → must refresh Top 10 for prefixes `a`, `ap`, `app`, `appl`, `apple` where ranking may shift.

**🎯 Remember:** Big popularity jump → recalculate Top-K for **all affected prefixes**.

---

#### 📌 30-Second Revision

| Rule | Detail |
|------|--------|
| Why batch? | One search affects many prefix keys |
| SQL role | Source of truth for counts |
| Cache role | Fast Top-K per prefix (eventually consistent) |
| Auto-sync? | ❌ No — background refresh required |

---

### Trending searches (Select ALL)

**Correct answers:**
- ✅ **`score = allTimeCount + recentWindowCount × weight`**
- ✅ **Use exponentially decayed counts so recent searches matter more but fade over time**
- ✅ **Maintain counts in time buckets such as last 5 minutes, 1 hour, and 24 hours**

**Core idea:** Trending ≠ all-time popularity. Recent searches must weigh more than old ones.

---

#### ❌ Option 1: `score = allTimeCount only`

**Why wrong:** ChatGPT with 10M searches last year always beats ICC Final with 2M searches today. All-time count measures **popularity**, not **trending**.

**🎯 Remember:** All-time count alone never detects what is hot **right now**.

---

#### ✅ Option 2: `score = allTimeCount + recentWindowCount × weight`

**Why correct:** Combines long-term popularity + recent spike. Sudden today-popularity boosts ranking via weighted recent window.

**🎯 Remember:** Weighted score balances **history** and **recent trends**.

---

#### ✅ Option 3: Exponentially decayed counts (EMA / decay)

**Why correct:** Recent events count more; old events fade (yesterday 100 → week later 70 → month later 20). Used in Google Trends, YouTube, Reddit Hot. No permanent boost.

**🎯 Remember:** Exponential decay reduces importance of old events **automatically**.

---

#### ❌ Option 4: Permanently multiply score by 100 once it trends for one minute

**Why wrong:** Trending is **temporary**. World Cup trends today, dead next week. Permanent ×100 keeps it on top forever — wrong.

**🎯 Remember:** Trending scores should rise **temporarily**, not permanently.

---

#### ✅ Option 5: Time buckets (5 min, 1 hour, 24 hours, all-time)

**Why correct:** Multiple windows answer different questions: trending now vs today vs always popular. Common production design.

**🎯 Remember:** Time buckets are standard for trending systems.

---

#### 📌 30-Second Revision

Trending systems use: **recent windows**, **weighted scores**, **exponential decay**, **time buckets**. Never `allTimeCount` alone.

---

### Banking sharding (Select ALL)

**Correct answers:**
- ✅ **`user_id` is a good sharding key for many user-centric banking queries**
- ✅ **A transaction between two users may need to touch two shards**
- ✅ **`transaction_id` is usually a bad sharding key because it is generated after the request**

**Core idea:** Sharding key must match **query pattern**, be **stable**, and be **known before routing**.

---

#### ✅ Option 1: `user_id` is a good sharding key

**Why correct:** Dominant queries: my balance, my accounts, my transaction history — all keyed by `user_id`. `user_id = 101` → Shard 3 → balance, accounts, transactions colocated on one shard.

**🎯 Remember:** Good sharding key matches your **most common query pattern**.

---

#### ❌ Option 2: Sharding by city helps with edge computing

**Why wrong:** Banking queries are user-based, not city-based. "Show Kaif's balance" — city irrelevant. Users relocate.

**🎯 Remember:** Never shard on a field **unrelated to access pattern**.

---

#### ❌ Option 3: Sharding by account balance

**Why wrong:** Sharding key must be **stable**. Balance changes every transaction (₹1000 → ₹950 → ₹5000). Record would migrate shards constantly — very expensive.

**🎯 Remember:** Sharding keys must be **stable**, not frequently changing.

---

#### ✅ Option 4: Transaction between two users may touch two shards

**Why correct:** User A on Shard 1, User B on Shard 5 → transfer A→B updates **both shards**. This is a **distributed transaction** — harder than single-shard ACID.

**🎯 Remember:** Cross-shard transactions are **more complex** than single-shard.

---

#### ✅ Option 5: `transaction_id` is bad sharding key

**Why correct:** On "Transfer Money" request you know sender/receiver IDs but `transaction_id` is generated **during** processing — not available for initial routing.

**🎯 Remember:** Sharding key must be known **before** routing the request.

---

#### 📌 Good Sharding Key Checklist

Stable · Known before routing · Matches query pattern · Evenly distributed (high cardinality)

---

### SQL update internals (Select ALL)

**Correct answers:**
- ✅ **The database finds the row/page**
- ✅ **The database checks schema constraints**
- ✅ **The database may modify a page in memory**

---

#### ✅ Option 1: Database finds the row/page

**Why correct:** Before update, DB locates record via primary key, index, or (worst case) table scan.

**🎯 Remember:** Locate row first, then update.

---

#### ❌ Option 2: Database always directly overwrites exact bytes on disk immediately

**Why wrong:** Modern DBs use **buffer pool** (in-memory page) + **WAL** (write-ahead log). Disk flush happens **later** — not synchronous byte overwrite.

**🎯 Remember:** DB uses **WAL + buffer pool**, not immediate disk writes.

---

#### ✅ Option 3: Database checks schema constraints

**Why correct:** Validates PK, FK, NOT NULL, CHECK, UNIQUE before commit. `Age = -10` rejected by CHECK.

**🎯 Remember:** Constraints validated **before** commit.

---

#### ✅ Option 4: Database may modify a page in memory

**Why correct:** Page loaded into RAM (buffer pool), modified there, flushed to disk later.

**🎯 Remember:** Updates happen **in memory first**, disk later.

---

#### 📌 SQL UPDATE Flow

```text
Find Row → Check Constraints → Modify Buffer Pool Page → Write WAL → Flush to Disk Later
```

---

### E-commerce outgrows single DB (Select ALL)

**Correct answers:**
- ✅ **Sharding is suitable because it partitions data horizontally across servers**
- ✅ **Sharding can increase both read and write throughput**
- ✅ **Sharding requires routing logic to know which server contains which data**

---

#### ✅ Option 1: Sharding partitions data horizontally

**Why correct:** One DB with 100M records → split into Shard 1, 2, 3 each holding a subset. **Horizontal partitioning**.

**🎯 Remember:** Sharding = horizontal partitioning across servers.

---

#### ❌ Option 2: Replication alone solves storage capacity

**Why wrong:** Replication **copies** same data (100 GB → replica also 100 GB). Storage does not shrink; it grows. Replication helps **read scaling / availability**, not splitting storage.

**🎯 Remember:** **Replication copies. Sharding splits.**

---

#### ✅ Option 3: Sharding increases read and write throughput

**Why correct:** Multiple DBs handle reads and writes in parallel vs one bottleneck machine.

**🎯 Remember:** Sharding scales **both** read and write throughput (when workload is partitionable).

---

#### ✅ Option 4: Sharding requires routing logic

**Why correct:** App must know `User 101` → `hash(userId)` → Shard 4. Without routing, requests go to wrong server.

**🎯 Remember:** Every sharded system needs a **routing mechanism**.

---

#### ❌ Option 5: Sharding prevents data loss

**Why wrong:** Sharding only distributes data. If a shard crashes without replicas/backups, data is lost. **Replication, WAL, backups** handle durability — not sharding alone.

**🎯 Remember:** **Sharding = scale. Replication = availability. Backups = recovery.**

---

#### 📌 Sharding vs Replication

| | Sharding | Replication |
|---|---|---|
| Data | Splits across shards | Copies same data |
| Solves | Storage limits, write/read scale | Read scale, availability |
| Routing | Required | Not needed for same dataset |
| Data loss | Shard failure can lose data | Replicas reduce loss risk |

---

## Section G — Section-1 Quick Questions

### LSM Trees — Why good for writes? (Select ONE)

**Correct answer:** ✅ **They convert many random writes into sequential writes**

---

#### ❌ Option 1: Avoid all disk writes by writing in MemTable

**Why wrong:** MemTable is temporary. When full, it flushes to disk as **SSTable**. Disk writes still happen — just **sequential**, not eliminated.

**🎯 Remember:** MemTable reduces **random** disk writes, not disk writes entirely.

---

#### ✅ Option 2: Convert random writes into sequential writes

**Why correct:** Write path: `WAL → MemTable → SSTable (sequential append)`. Sequential disk I/O is much faster than random I/O.

**🎯 Remember:** **LSM Tree = Sequential Writes = High Write Throughput**

---

#### ❌ Option 3: Sampling to avoid 80% of writes

**Why wrong:** LSM never skips writes. Every write is stored.

**🎯 Remember:** LSM **optimizes** writes; it doesn't ignore them.

---

#### ❌ Option 4: Do not use indexes

**Why wrong:** LSM uses **sparse index** and **Bloom filter** — different from B+ tree indexes, but indexes exist.

**🎯 Remember:** LSM uses indexes — just not B+ trees on every write.

---

#### ❌ Option 5: Use B+ Trees

**Why wrong:** Different engines. InnoDB/MySQL → B+ Tree. Cassandra/RocksDB → LSM Tree.

**🎯 Remember:** **B+ Tree ≠ LSM Tree**

---

#### 📌 Viva Revision

> LSM Trees optimize **write-heavy workloads** by converting random writes into sequential writes.

---

### Compaction — Purpose (Select ONE)

**Correct answer:** ✅ **Remove overwritten/deleted values and merge sorted files**

---

#### ❌ Option 1: Replicate data across regions

**Why wrong:** Replication copies data. Compaction cleans/merges data. Different concepts.

---

#### ✅ Option 2: Remove overwritten/deleted values and merge sorted files

**Why correct:** `A=10 → A=20 → Delete A` — after compaction only latest valid state remains. Multiple SSTables merged; old versions and tombstones removed.

**🎯 Remember:** **Compaction = Merge SSTables + Remove old versions + Remove tombstones**

---

#### ❌ Option 3: Convert NoSQL into SQL

**Why wrong:** Unrelated.

#### ❌ Option 4: Disable range queries

**Why wrong:** Compaction **improves** read efficiency; doesn't disable queries.

#### ❌ Option 5: Partition data into shards

**Why wrong:** That's **sharding**, not compaction.

---

#### 📌 Viva Revision

> Compaction keeps LSM efficient by merging files and removing obsolete data.

---

### CDN showing old images after menu update (Select ONE)

**Correct answer:** ✅ **Use versioned image URLs**

---

#### ❌ Option 1: Remove CDN

**Why wrong:** CDN fixed slow loading. Problem is **cache invalidation**, not CDN itself.

---

#### ✅ Option 2: Versioned image URLs

**Why correct:** `image.jpg` → `image_v2.jpg`. CDN treats it as a new file; users get latest immediately. Update DB reference to new URL.

**🎯 Remember:** **CDN stale content → Versioned URLs / cache busting**

---

#### ❌ Option 3: Reduce replication lag

**Why wrong:** Issue is **CDN edge cache**, not DB replica lag.

#### ❌ Option 4: Use gRPC

**Why wrong:** Protocol unrelated to cached static images.

#### ❌ Option 5: Disable image updates

**Why wrong:** Not a real solution.

---

### Internal microservice communication — high volume structured data (Select ONE)

**Correct answer:** ✅ **gRPC + Protocol Buffers**

---

#### ❌ Option 1: JSON over REST only

**Why wrong:** JSON larger, slower serialization, no strict schema at scale.

---

#### ✅ Option 3: gRPC + Protocol Buffers

**Why correct:** Binary serialization, fast, strong schema, auto-generated client/server stubs. Ideal for **internal** service-to-service calls.

**🎯 Remember:** **Internal microservices → gRPC + Protobuf. External/public APIs → REST/JSON.**

---

#### ❌ Option 2: CDN with signed URLs

**Why wrong:** CDN delivers static content to users — not service-to-service RPC.

#### ❌ Option 4: Kafka for every request

**Why wrong:** Kafka is **async** event streaming. Request-response needs sync RPC.

#### ❌ Option 5: SQL stored procedures

**Why wrong:** Microservices communicate via **APIs**, not shared DB procedures.

---

#### 📌 Viva Revision

| Internal services | External clients |
|---|---|
| gRPC + Protobuf | REST + JSON |

---

### Quorum X=5, W=3, R=3 — Why useful? (Select ONE)

**Correct answer:** ✅ **Quorum-based consistency** (R + W > N)

---

#### ❌ Option 1: Every read served by leader

**Why wrong:** Reads can come from any replica meeting read quorum — not leader-only.

---

#### ✅ Option 2: Quorum-based consistency

**Why correct:** `R + W = 3 + 3 = 6 > 5 = N`. Read quorum always overlaps write quorum → at least one replica in read set has latest write.

**🎯 Remember:** **Quorum rule: R + W > N** → strong/immediate consistency possible without waiting for all N replicas.

---

#### ❌ Option 3: Guarantees high availability

**Why wrong:** Availability depends on failure count and design — quorum enables consistency, not availability alone.

#### ❌ Option 4: Synchronous replication to all 5 nodes

**Why wrong:** Only **3** ACKs needed (W=3), not all 5.

#### ❌ Option 5: Keeps only 3 copies

**Why wrong:** Still **5 replicas** (N=5). W and R are quorum thresholds, not replica count.

---

#### 📌 Viva Revision

> **N=5, W=3, R=3** → overlap quorum → read sees recent write. Tolerates up to **2** replica failures (3 still alive).

---

### Cache race condition — stale data sequence (Select ONE)

**Sequence:** A reads old DB → B updates DB → B deletes cache → A writes old data into cache → stale served.

**Correct answer:** ✅ **Race condition**

---

#### ❌ Option 1: TTL too long

**Why wrong:** Ordering of concurrent requests causes staleness — not TTL duration.

#### ❌ Option 2: Consistent hashing issue

**Why wrong:** Hashing routes keys; doesn't cause this interleaving.

#### ❌ Option 3: Replication lag

**Why wrong:** Stale value came from Request A's old DB read — not replica lag.

---

#### ✅ Option 4: Race condition

**Why correct:** Two concurrent requests interleave in wrong order. Correct operations, bad timing.

**🎯 Remember:** **Race condition = correct ops in wrong order**

---

#### ❌ Option 5: Lack of idempotency

**Why wrong:** Idempotency handles **retries** of same request — not concurrent A vs B requests.

---

#### 📌 Cache-Aside Race Pattern

```text
Read old DB → DB updated by B → Cache deleted → Old data written back to cache
```

Fixes: distributed lock, version/timestamp check before cache write, or write-through.

---

### Foreign keys with different sharding keys (Select ONE)

**Correct answer:** ✅ **One shard cannot easily enforce global referential integrity**

---

#### ❌ Option 1: Sharding removes constraints

**Why wrong:** Constraints still exist — harder to enforce globally.

#### ❌ Option 2: IDs become non-unique

**Why wrong:** IDs remain unique within system.

#### ❌ Option 3: Sharded tables cannot have indexes

**Why wrong:** Each shard can have local indexes.

---

#### ✅ Option 4: One shard cannot enforce global referential integrity

**Why correct:** Student on Shard 1, Course on Shard 5 — Shard 1 cannot cheaply verify course exists on Shard 5 during enrollment insert.

**🎯 Remember:** **FK + sharding = hard** — referenced row may live on another shard.

---

#### ❌ Option 5: Requires distributed transaction (2PC)

**Why wrong (subtle):** 2PC can coordinate writes, but the **fundamental quiz answer** is lack of **global knowledge on one shard** to enforce referential integrity efficiently. Option 4 states the root problem.

---

#### 📌 Viva Revision

> Foreign keys across shards need application-level checks, denormalization, or colocation — not naive per-shard FK enforcement.

---

### Quick Reference Table

| Question | Answer |
|----------|--------|
| Virtual nodes purpose | **Improve load distribution** |
| LSM good for writes because | **Convert random writes into sequential writes** |
| Compaction purpose | **Remove overwritten/deleted values and merge sorted files** |
| Payment → email receipt async | **Publish event to message queue** |
| CDN stale menu images fix | **Versioned image URLs; update DB reference** |
| Double wallet deduction on retry | **Idempotency** |
| Microservices high-volume structured data | **gRPC + Protocol Buffers** |
| X=5, W=3, R=3 useful because | **Quorum-based consistency (R + W > N)** |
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
Shard:   consistent hashing on PREFIX (typed so far — NOT full search term)
Read:    hash(prefix) → ONE node — no fan-out to all shards
Balance: virtual nodes reduce imbalance; hot prefixes still possible
SQL:     source of truth for counts (1 row UPDATE per search)
Cache:   Top-K per prefix — does NOT auto-sync with SQL
Writes:  BATCH + threshold (e.g. count ×1000); refresh affected prefixes on big jumps
Trend:   weighted score / EMA decay / time buckets — NOT allTimeCount only
Trie:    Natural idea but write explosion + hot prefixes if sharded by letter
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
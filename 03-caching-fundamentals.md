# Lectures 3–4 — Caching Fundamentals, Eviction, Invalidation, and Consistency

## Why Caching Exists

The primary goal of system design is reducing latency. Every network hop adds delay. A request that crosses services, databases, and continents accumulates milliseconds or seconds. The tea-making analogy from class applies: you do not visit a farm for milk every time you make tea; you keep small quantities in jars near the kitchen, refilling from larger stores when empty. Computing uses the same hierarchy: registers, L1/L2/L3 cache, RAM, disk, network—closer storage is faster but smaller; farther storage is larger but slower. Caching keeps frequently accessed data near where it is needed.

Mod-based sharding (userId % numberOfServers) was fast and stateless but remapped almost all keys when server count changed, causing downtime and heavy redistribution. Consistent hashing reduced that pain. Even consistent hashing has edge cases: a new server may take load mostly from one neighbor; a failed server dumps all traffic on the next node, risking cascading failure—addressed with virtual nodes. After routing and partitioning are understood, the course turns to latency reduction through caching at every layer.

---

## The Caching Hierarchy

**Client-side caching** starts on the user's device. DNS cache stores resolved IPs so repeat visits skip DNS round trips. Cookies carry small authentication tokens, session IDs, and preferences on each request (limited to a few KB). Session storage holds tab-specific state such as half-filled forms until the tab closes. Local storage persists across sessions (~10 MB typical) for themes and settings. IndexedDB is a browser NoSQL store for offline apps and large client datasets, potentially gigabytes depending on policy.

**CDN (Content Delivery Network)** caches static assets—images, CSS, JS, fonts, videos—on edge servers near users. Instead of fetching from a distant origin, the user hits a nearby CDN node, cutting latency and origin load. A large fraction of global traffic is served through CDNs (Cloudflare, CloudFront, Akamai). When you open Amazon, the HTML may come from origin but hundreds of referenced assets often come from CDN.

**CDN stale content fix (quiz pattern):** Menu/images updated nightly but CDN still serves old files → problem is **cache invalidation**, not CDN itself. **Solution: versioned URLs** (`image.jpg` → `image_v2.jpg`) + update DB reference. CDN treats new URL as new object. ❌ Removing CDN, fixing replication lag, or gRPC does not solve edge cache staleness.

**Server-side caching** includes reverse proxy cache in front of app servers (Nginx, HAProxy): if a response is cached, the proxy returns it without hitting app logic. The most common layer is **application-to-database cache** (Redis, Aerospike): expensive SQL with joins and aggregations is computed once, then stored as key-value results (e.g., userId + contestId → performance summary). **Database internal caching** uses buffer pools: before hitting disk, the DB checks memory for query results or pages, reducing disk I/O.

Separating app servers from DB servers means app servers are stateless; app LBs use round robin while DB LBs use consistent hashing. Both tiers scale independently.

---

## Two Fundamental Cache Challenges

**Challenge 1 — Limited storage.** Cache lives in expensive RAM. When full, something must be evicted.

**Challenge 2 — Stale data.** Cache and database can disagree after updates.

Eviction and invalidation are completely different problems and must not be confused.

---

## Eviction Policies

When the cache is full and new data arrives, an eviction policy chooses what to remove.

**LRU (Least Recently Used)** evicts the item not accessed for the longest time. Real workloads show temporal locality—recently used data is likely needed again—so LRU fits browser cache, playlists, order history, and most production systems. It is the default choice in practice; switching policies rarely beats optimizing elsewhere.

**LFU (Least Frequently Used)** evicts the lowest access count. Useful in niche cases but less common than LRU.

**FIFO** removes oldest inserted items regardless of usage—simple but ignores access patterns.

Other policies (LIFO, MRU, MFU) exist but are rarely used in production. For interviews, default to LRU unless the workload clearly favors frequency over recency.

---

## Consistency Levels Before Choosing Invalidation

Not every application needs the cache to match the database instantly.

**Immediate consistency** requires cache and DB to always agree. Required for banking, payments, ticket booking, seat reservation—stale reads cause real business harm.

**Eventual consistency** allows temporary staleness; the cache eventually catches up. Acceptable for leaderboards, menus, product catalogs, social feeds.

**Inconsistent data allowed** fits metrics where approximate values suffice: Instagram likes, YouTube views, live viewer counts—trends matter more than exact counts.

---

## Invalidation Strategies

**TTL (Time To Live)** attaches an expiry to each entry. After TTL, the next read treats the entry as invalid, fetches from DB, and refreshes cache. TTL gives eventual consistency simply. Expired entries are often removed lazily on access (like checking medicine expiry only when you need it), avoiding full-cache scans.

**Write-through cache** updates DB first, then cache, then returns success to the user. Cache and DB stay synchronized but latency rises and distributed atomicity across separate machines is hard—retries and failure handling add complexity. Caches cannot query the DB themselves; they only store final computed results and do not understand SQL, joins, or business logic.

**Write-around cache** suits expensive computations (e.g., IPL win probability from many tables). A scheduled job periodically recomputes and writes cache directly; app servers only read. Prevents many app servers from recomputing the same heavy query when TTL expires simultaneously.

**Write-back cache** writes to cache first and syncs to DB in the background. Extremely fast for massive write spikes (likes, views) but risks loss if cache crashes before sync—acceptable when exact counts are not critical.

| Strategy | Consistency | Idea | Typical use |
|----------|-------------|------|-------------|
| TTL | Eventual | Refresh after expiry | Menus, leaderboards |
| Write-through | Immediate | Update DB and cache together | Banking, booking |
| Write-around | Eventual | Background recomputation | Heavy analytics |
| Write-back | Weak | Cache first, sync later | Likes, views |

---

## The Five-Step Framework for Caching Decisions

In interviews and real design, never introduce cache without justification.

**Step 1 — Establish need.** Calculate latency, storage, traffic, and access patterns. Prove caching helps.

**Step 2 — Choose cache type.** Local cache inside each app server versus global shared cache (Redis cluster). Depends on access patterns, consistency, and scale.

**Step 3 — Eviction policy.** Usually LRU.

**Step 4 — Invalidation strategy.** Match immediate, eventual, or weak consistency requirements to TTL, write-through, write-around, or write-back.

**Step 5 — Load balancing for distributed cache.** Only after the above, decide how requests distribute across cache nodes—often consistent hashing on key.

---

## Generic Read and Write Flow With Cache

On read, the app checks cache first. Hit → return immediately, no DB. Miss → query DB, return to user, asynchronously populate cache for future reads.

On write, the DB remains source of truth. The app updates DB; cached copies may become stale, which is why invalidation strategy matters. Write path choice (immediate vs batched vs async) follows non-functional requirements.

### Cache-Aside Race Condition (Quiz Pattern)

Concurrent requests can interleave badly:

```text
A: Read old value from DB
B: Update DB with new value
B: Delete/invalidate cache
A: Write old value into cache  ← stale data cached again
```

This is a **race condition** — correct operations in wrong order. Not TTL, not consistent hashing, not replication lag, not idempotency (idempotency = retries, not concurrency).

**Mitigations:** version/timestamp check before cache write, distributed lock on cache key, or write-through so cache updates atomically with DB.

---

## Interview Mistake to Avoid

Saying "there are many users so we need Redis" fails interviews. Say instead: "At X requests per second and Y ms per DB query, we need Z cache size; a hit rate of H% saves approximately …" Data-driven reasoning is what interviewers expect. Caching increases complexity, cost, and consistency challenges—it must earn its place in the design.

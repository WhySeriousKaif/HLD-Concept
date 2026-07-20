# System Design Crash Course — Build From Zero to Production Architecture

Notes from Mayank Joshi's YouTube system design crash course. Unlike a topic checklist, this video builds architecture layer by layer: start with one client and one server, then break the system at each growth stage and add the component that fixes the new bottleneck. By the end you should have a mental model of why each box exists, how components connect, and how to explain the same progression in interviews.

---

## How This Course Teaches (The Build–Break–Fix Loop)

Most system design material lists topics in isolation—Redis here, Kafka there, sharding somewhere else. This crash course does the opposite. You begin with the simplest possible architecture and simulate real growth: a few users, then thousands, then millions. At each step something fails—latency, capacity, single point of failure, synchronous blocking—and you add exactly one architectural idea to fix it.

The goal is not memorizing names. The goal is understanding that **every component in a large system exists because a specific problem appeared at scale**. In interviews, you should be able to say: "We had one server; traffic grew; vertical scaling hit a ceiling; we went horizontal; clients could not pick a server; we added a load balancer," and so on. That narrative is what interviewers reward.

---

## Stage 0 — Client, Server, DNS, and HTTPS

The most basic architecture in the world: a **client** and a **server**. The client does not know the server's machine address directly. It knows a **URL**, for example `example.com`.

When the client wants to reach the server, it asks a **DNS resolver**: "I have this URL; which machine should I talk to?" The resolver returns an **IP address**, such as `192.15.16.28` (any valid IP). Once the client has the IP, it opens a **TCP connection** and sends an **HTTP request**. The server processes the request and sends back a **response**.

In the real world, plain **HTTP is not used** for production applications because it is not secure. Production systems use **HTTPS**—HTTP over TLS. The request–response pattern is the same, but the connection is encrypted. This is worth stating explicitly in interviews: do not design public APIs on raw HTTP.

At this stage, with two or three users per day, everything works. The architecture is simple and sufficient.

---

## Stage 1 — Popularity Grows: Vertical Scaling

Your application becomes popular. **10,000 users** visit per day. The single server struggles. The first instinct is **vertical scaling**: make the existing machine bigger—add more **RAM**, more **CPU**, more **storage**. You can accommodate 10K users this way.

Then growth compounds. Those users tell more people. Now **1 million users** visit. Can you keep adding RAM forever? **No.** Every machine has a physical and practical upper bound. You cannot infinitely expand one box.

Vertical scaling has a second fatal flaw: **single point of failure**. If that one server dies, the **entire service is down**. There is no backup path.

So vertical scaling is a valid early step, but only **to an extent**. It delays the problem; it does not solve scale or availability permanently.

---

## Stage 2 — Horizontal Scaling and the "Which Server?" Problem

The next step is **horizontal scaling**: instead of one giant server, add **multiple normal servers**—App Server 1, App Server 2, App Server 3. If Server 2 dies, Server 1 and Server 3 still serve traffic. The system survives partial failure.

But a new problem appears immediately. The client still knows **one IP address** (or one entry point). **How does it decide which server to talk to?** You cannot expect the browser or mobile app to pick among backend machines. You need a dedicated front door.

---

## Stage 3 — Load Balancer

A **load balancer** sits **in front of** the application servers. The client **no longer talks directly** to App Server 1, 2, or 3. Every request goes to the load balancer first. The load balancer decides which backend server handles each request.

### Routing algorithms

**Round robin** distributes requests evenly in rotation: R1 → Server 1, R2 → Server 2, R3 → Server 3, R4 → Server 1, and so on. Round robin assumes each request takes roughly the **same amount of time**. That assumption often fails in the real world.

**Least connections** sends the next request to whichever server currently has the **fewest active connections**. If Server 2 finished its long request and is idle, the new request goes there—even if round robin would have sent it elsewhere. This works better when request durations are **non-uniform**.

**IP hashing** maps a client IP (or similar key) to a fixed server. Client 1 and Client 2 might always hit Server 1; Client 3 always hits Server 2. Use this when you need **sticky sessions**: the server must retain **context from previous requests** on the same client. Stateless app servers should prefer round robin; stateful session data on the server pushes you toward sticky routing or, better, externalize session state to Redis.

### Layer 4 vs Layer 7 load balancers

**Layer 4 (transport layer)** balancers route using **IP and TCP port** only. They do not inspect HTTP headers or URL paths. They treat every packet similarly, so they are **fast and lightweight**. They cannot tell an image request from an API call.

**Layer 7 (application layer)** balancers understand HTTP. They can route by **URL path, headers, cookies**. Example: `/api/*` → application servers; `/static/*` → CDN or file server. Modern production load balancers—**AWS ALB, Nginx**, and similar—are overwhelmingly **Layer 7** because intelligent routing matters more than raw packet speed.

### Health checks

Load balancers continuously **ping backends**: "Are you alive?" If App Server 3 stops responding, the load balancer **removes it from rotation** and sends traffic only to healthy servers. Users often never notice one backend died. Example: health check fails for Server 3 → only Server 1 and Server 2 receive new requests.

### Load balancer as single point of failure?

Yes—a single load balancer can also fail. In practice, cloud providers run **multiple load balancers** in **active–active** or **active–passive** pairs. You configure one endpoint; the provider handles redundancy. You rarely implement this yourself on day one.

At this point the system is **horizontally scalable** and **more fault tolerant** on the app tier.

---

## Stage 4 — Global Latency: CDN (Content Delivery Network)

Horizontal scaling fixed server capacity, but **geography** creates a new problem. If your origin server is in **US East** and users are in **Singapore, Mumbai, or London**, every request may travel halfway around the world. Users in California might be fine; users in Asia suffer **high latency**.

A **CDN** is a globally distributed network of **edge servers** (also called **edge nodes**, **points of presence**, or **POPs**). Static content is served from the **nearest edge** to the user instead of always hitting the origin.

### How CDN caching works

1. User in Singapore requests a **static file** (image, JS, CSS, etc.).
2. If the **Asia edge node** does not have it → **cache miss** → edge fetches from **origin server**, stores locally, returns to user.
3. Next user in Mumbai or Singapore requests the same file → **cache hit** → served immediately from the Asia POP with **very low latency**.

Europe users hit the **Europe POP** the same way.

### What belongs on a CDN

**CDN content (static):** images, videos, audio, JavaScript, CSS, fonts, HTML for static sites.

**Not on CDN (dynamic):** API JSON responses, user-specific data, anything **generated per request**. CDNs optimize **static asset delivery**, not personalized API payloads.

### Cache invalidation on CDN

If old files sit in the edge forever, users see stale content and the cache cannot make room for new assets. Two common fixes:

**TTL (time to live):** each cached object expires after N minutes or days, then refreshes.

**Versioned filenames (production standard):** instead of overwriting `main.js`, ship `main.a1b2c3.js`, then `main.a2b2c4.js`. The URL changes; the CDN naturally fetches the new object. No ambiguous "same URL, different bytes" problem.

Static content is now **lightning fast worldwide**. But **API responses** still hit the database on every dynamic request—and that becomes the next bottleneck.

---

## Stage 5 — Database Bottleneck: Redis Cache

A database query might take **5–50 milliseconds**. If the same user profile, product page, or leaderboard is requested **thousands of times per second** and the underlying data changes rarely, hammering the database is wasteful.

**Redis** is an **in-memory** data store—industry standard for caching. Memory access is on the order of **nanoseconds**; database access is **milliseconds**. Redis stores data in RAM using rich structures: **strings, hashes, sorted sets, lists**. In interviews, mention both speed and structure—not just "we add Redis because scale."

### Caching strategies (read/write behavior)

**Write-through:** every write goes to **database and cache at the same time** (in the same request path). The user waits for both. Cache and DB stay in sync, but writes are slower and you pay DB cost even for data that may never be read again.

**Write-back (write-behind) — simplified:**

1. User sends a write (e.g., update profile).
2. App writes **only to cache (Redis)** and immediately tells the user: "Done."
3. **Later**, without blocking the user, the system **copies that data from cache to the database**.

**What "flush" means here:** flush = **save/sync data from cache to database**. It does **not** mean the cache becomes empty. After flushing, the data usually **stays in cache** so reads stay fast. Think of it as: cache holds a copy in RAM; flush means "also write this to disk/DB so we don't lose it."

**What "asynchronously in the background" means:** the database write does **not** happen in the same step as the user's request. The app does not wait for the DB. A **separate background process** handles persistence later. That process might be:

- a **timer** (e.g., every 5 seconds, sync dirty entries),
- a **batch** (collect 100 writes, then write to DB together),
- or a **worker** that picks up "pending sync" jobs from a queue.

So it is **not simultaneous** like write-through. User write → cache (instant response) → … some time later … → database gets updated.

**Does all cache data flush at once on a fixed schedule?** Not necessarily. Usually only **entries that were written** (marked "dirty") get synced. It is not "dump entire cache to DB and empty Redis." Each changed key is persisted when its turn comes.

**The risk:** if Redis **crashes or restarts** before the background step saves to the database, those recent writes are **lost** because they existed only in memory. That is the trade-off—**fast writes vs durability**.

**Quick comparison:**

| | Write-through | Write-back |
|---|---|---|
| User waits for DB? | Yes | No |
| Cache after write | Has data | Has data |
| Cache becomes empty after flush? | No | No |
| When DB is updated | Immediately | Later (background) |
| Risk | Slower writes | Data loss if cache dies before sync |

Choosing between them is a **trade-off**: consistency and durability versus write latency.

### Eviction policies (cache is full)

When Redis runs out of memory, something must be removed:

**LRU (least recently used):** evict the item not accessed for the longest time. **Default choice** in most systems.

**LFU (least frequently used):** evict the item with the lowest total access count.

**TTL:** each key expires after a set duration—useful for **time-sensitive** data like stock prices.

### Cache stampede

Suppose one key is **extremely hot**—a viral reel, a trending product. The key **expires**. Suddenly **one million requests** miss cache simultaneously and **all hit the database** at once. The database overloads again.

**Solution: mutex lock.** On cache miss, only **one** request fetches from the database and repopulates Redis. Other concurrent requests wait briefly, then read from cache. Without mutex, every miss becomes a database hit.

### Cold start (empty new cache)

You deploy a **new empty Redis cluster**. The first wave of users finds nothing in cache; everyone hits the database.

**Solution: pre-warm cache.** Before or during rollout, populate Redis with **popular keys** so even early traffic gets cache hits.

Reading is now fast. But data **volume** keeps growing.

---

## Stage 6 — Read-Heavy Traffic: Database Replication

At scale, most products have **far more reads than writes**—for example 10 million reads per second versus 1,000 writes. One database serving both becomes a bottleneck.

**Replication model:**

- **Primary DB** handles **all writes**.
- **Read replicas** serve **read queries**.
- Primary **replicates** fresh data to replicas asynchronously.

If the **primary dies**, perform **leader election**—one replica is **promoted to primary**; others remain replicas. Example: Primary fails → Replica 2 becomes new primary.

### Replication lag and read-your-writes

Replicas are slightly **behind** the primary—typically milliseconds (**replication lag**). A user who **just wrote** data might read from a replica and see **stale** values. That is confusing ("I updated my profile; why is it old?").

**Fix:** for a short window after a user's write, route **that user's reads to the primary**. Once replicas catch up, resume reading from replicas. In short: **route reads to primary immediately after write for that client**, then fall back to replicas.

Replication scales **reads**. It does **not** split data when one machine cannot **store** everything.

---

## Stage 7 — Data Too Big for One Machine: Sharding

Suppose you have **100 million records** and one primary database can only hold **1 million** effectively. Replicas copy the same full dataset—they do not reduce **storage per shard**. You need **database sharding**: split data across **multiple independent databases**, each holding a **subset**.

**Production pattern: sharding + replication together.** You rarely shard alone. Each shard has its own **primary** and its own **read replicas**.

Example:

- **Shard 1** — users A–M, with Primary + Replicas
- **Shard 2** — users N–Z, with Primary + Replicas

If Shard 1's primary dies, leader election happens **within that shard only**.

### How to decide which row goes to which shard

**Range-based sharding:** Shard 1 stores A–M, Shard 2 stores N–Z. Simple, but can create **hot ranges** if activity clusters (e.g., all new users in one letter).

**Hash-based sharding:** `hash(user_id) % num_shards` → shard index. User 51 and user 57 map to different shards via modulus.

**Problem with naive hash when nodes change:** if you use `user_id % N` and **N changes** (server added or removed), **most keys remap**—massive data movement and cache invalidation. That is why **consistent hashing** exists (covered below).

**NoSQL note:** systems like **Cassandra** or **DynamoDB** shard and replicate internally. In interviews you still explain the logic even if you do not implement it manually.

---

## Stage 8 — Consistent Hashing (Sharding and Cache Rings)

**Consistent hashing** places both **servers** and **keys** on a **virtual ring** (conceptually 0 to 360° or a large hash space). Each key is assigned to the **first server encountered moving clockwise** on the ring.

**Virtual nodes:** each physical server appears **multiple times** on the ring (Server A, Server A′, Server A″…). This prevents uneven load when one physical machine would otherwise own a huge arc of the ring.

**When a server is added:** only keys between the new server and its **predecessor** on the ring need to move—roughly **1/n** of keys, not 75% as with naive `mod N` when N changes.

**When a server is removed:** only that server's key range migrates to the next clockwise node.

Use consistent hashing for **distributed caches** and **stateful data tiers**, not usually for stateless app servers (round robin is fine there).

---

## Stage 9 — Synchronous Work Hurts UX: Message Queue

Consider photo upload. The server must **resize, compress, generate thumbnail, update database, send email**—all **synchronously** in one HTTP request. Example timings: resize 800 ms + compress 600 ms + thumbnail 400 ms + DB 50 ms ≈ **1.85–4 seconds**. The user stares at a loading screen with no feedback. That is **terrible design**.

**Solution: decouple with a message queue** — the foundation of **event-driven architecture**.

**Flow with queue:**

1. User uploads photo → App server stores file, **enqueues a job**, returns in ~**30 ms**: "Upload accepted."
2. User feels the site is instant.
3. **Workers** (image worker, DB worker, email worker) **pull jobs independently and in parallel** from the queue.
4. Queue is **durable**—work survives even if a worker is temporarily down.

**Benefits:**

- **Async processing** — user not blocked on slow paths.
- **Traffic spikes** — requests enqueue; workers drain at their pace; users still get fast ACKs.
- **Fault tolerance** — if image worker crashes mid-job, message returns to queue and **retries**; user already saw success.
- **Easy to extend** — add an **analytics worker** that also consumes the same queue without changing the upload API.

### Kafka vs RabbitMQ

**Kafka:** distributed **persistent event log**. Messages retained for days, weeks, or months. Consumers track **offset** and can **replay** events. Ideal for **event streaming, real-time analytics, audit logs**. Very common at scale (LinkedIn origin, used widely in industry).

**RabbitMQ:** traditional **message broker** for task queues and routing patterns. Both are valid; Kafka is emphasized more for high-throughput event pipelines.

---

## Stage 10 — Never Store Blobs in the Database: Object Storage (S3)

Storing **images, PDFs, video, audio** as large BLOBs inside PostgreSQL or MySQL is wrong. Databases optimize **structured, queryable** data. Large binary objects make databases **slow, expensive, and hard to scale**.

**Object storage** (AWS **S3**, Google Cloud Storage, Azure Blob) is built for this. Pattern:

1. Client uploads to app server (or directly via presigned URL).
2. App uploads file to **S3 bucket**.
3. Database stores only the **URL/metadata**, not the file bytes.
4. Job queue carries the **S3 URL** for workers.
5. Workers fetch from S3, process, update DB.
6. When **serving** files to users, route through **CDN** for low latency.

### Pre-signed URLs

For private buckets, do not expose S3 directly. The server generates a **pre-signed URL**—a temporary link with **expiry** and **cryptographic signature**. The client uploads or downloads **directly to/from S3** without streaming bytes through your app servers. This saves **server bandwidth**. Dropbox, Google Drive, and similar products use this pattern.

---

## Key Design Patterns (Interview Essentials)

### Real-time communication: polling vs WebSockets vs SSE

**Standard HTTP:** client asks, server answers, connection closes. Fine for most CRUD; poor for live chat, collaborative editors, live notifications.

**Short polling:** client repeatedly asks "any update?" Mostly "no"—wastes resources.

**Long polling:** client asks once; server holds connection until data exists—better than short polling, still has connection churn.

**WebSockets:** after handshake, **one persistent bidirectional** connection. Server can push to client; client can push to server. Low overhead. Use for **chat, games, collaborative editing**.

**Server-Sent Events (SSE):** persistent connection but **unidirectional**—only server pushes to client. Good for **notifications, feeds, stock tickers**.

### Idempotency

Without idempotency, a payment scenario fails badly: user pays $100, server charges card, **network dies before response**, client **retries**, server charges **again** → $200 charged. Same risk for order placement, email send, duplicate DB writes.

**Idempotency key:** client generates a **UUID** and sends it in the header (Stripe, PayPal, Braintree do this). Server checks Redis (or DB): if key seen, return **cached result** without re-executing. User retries safely; charged **exactly once**.

GET requests are naturally idempotent. POST/PUT can be made idempotent with this key.

### CAP theorem

In a distributed system during a **network partition**, you cannot have all three at once:

- **C (Consistency):** every read returns the latest write—no stale data.
- **A (Availability):** every request gets a response—even if stale.
- **P (Partition tolerance):** system continues despite network splits between nodes.

**You cannot ignore P** in real distributed systems—nodes and networks fail.

**CA is not realistic** at scale—you must choose **CP** or **AP** during partitions:

- **CP:** prefer **correct data or no response**—banking, payments, inventory that must not double-sell.
- **AP:** prefer **availability with possible staleness**—YouTube view counts, analytics; you might see 100K views while another user sees 200K until replicas converge to 1M.

Interview line: "Partition tolerance is mandatory; we choose consistency or availability based on whether stale reads cause business harm."

---

## Final Production Architecture — Mental Model

The video builds this end-to-end picture. Every arrow answers a problem from an earlier stage:

```text
Client
  → DNS (URL → IP)
  → HTTPS request
  → Load Balancer (L7, health checks, multi-LB redundancy via cloud)
  → App Servers (stateless, horizontal scale)
       → Redis cache (read fast path; write-through / write-back chosen by use case)
       → Primary Shard (writes)
       → Read Replicas (reads; replication lag handled for read-your-writes)
       → Sharded DBs (each shard replicated)
       → Message Queue (async workers: image, email, DB, analytics)
       → S3 / Blob Storage (binary files; DB stores URLs only)
  → CDN (static assets + blob delivery at edge)
```

**Why each piece exists:**

| Problem | Component added |
|---------|-----------------|
| One server cannot handle load | Horizontal scaling |
| Client cannot pick a server | Load balancer |
| Static content slow globally | CDN |
| Database overloaded on repeated reads | Redis cache |
| One DB cannot store all data | Sharding |
| Shard / primary is single point of failure | Replication per shard |
| `mod N` reshuffles everything when N changes | Consistent hashing |
| User waits seconds on upload pipeline | Message queue + workers |
| Binary files bloat the database | S3 + pre-signed URLs |
| Double charge on retry | Idempotency keys |
| Stale vs available during partition | CAP trade-off (CP vs AP) |

---

## How to Use These Notes in Interviews

Do not open with "we will use Redis and Kafka." Walk the **story**:

1. Clarify requirements and scale.
2. Start with client → DNS → HTTPS → app server → database.
3. Add components only when a **calculated bottleneck** or **failure mode** appears.
4. Name **trade-offs** (write-through vs write-back, CP vs AP, sticky sessions vs stateless apps).
5. End with failure cases: server dies, cache expires, queue backs up, primary fails over to replica.

This crash course aligns with the SST HLD course mental model: **caching comes after you prove the need**, **sharding key matters**, **queues decouple accept from delivery**, and **every box earns its place**.

For deeper case studies (Online Judge, Facebook feed, IRCTC, typeahead, messaging), see the numbered files in the parent `HLD/` folder and `HLD-QUIZ-COMPLETE-GUIDE.md`.

---

## Topics Covered in This Video (Checklist)

- Client–server, DNS, HTTPS
- Vertical vs horizontal scaling
- Load balancer: round robin, least connections, IP hashing
- Layer 4 vs Layer 7 load balancers, health checks
- CDN: edge nodes, cache hit/miss, TTL, versioned assets
- Redis: write-through, write-back, LRU/LFU/TTL, stampede, mutex, pre-warm
- DB replication, replication lag, read-your-writes
- Sharding: range vs hash, sharding + replication
- Consistent hashing and virtual nodes
- Message queues, event-driven architecture, Kafka vs RabbitMQ
- S3 / blob storage, pre-signed URLs
- WebSockets, SSE, polling
- Idempotency keys
- CAP theorem (CP vs AP)
- Full scalable architecture mental model

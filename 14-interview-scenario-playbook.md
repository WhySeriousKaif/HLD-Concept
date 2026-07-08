# HLD Interview Scenario Playbook — Generic Approach for Any Problem

This file is written for the kind of interview where you receive a vague scenario, discuss requirements aloud, draw boxes for clients, load balancers, app servers, caches, databases, and queues, and explain why each component exists. You can use this script for a notification system, messaging app, typeahead, IRCTC, or any new problem—the steps stay the same; only the answers inside each step change.

Read this before the interview until the order feels natural. You should be able to open with clarifying questions, end with trade-offs, and never jump straight to "we will use Redis and Kafka" without justification.

---

## Part 1 — How the Interview Usually Flows

Most HLD interviews follow a predictable rhythm even when the scenario changes.

The interviewer gives a short prompt such as "Design a notification system" or "Design a food delivery app." Your job is not to guess the final diagram immediately. Your job is to show structured thinking: clarify scope, define what the system must do (functional requirements), define how well it must behave (non-functional requirements), estimate scale, design APIs and data, draw architecture, decide on caching and consistency, and discuss failures.

A strong candidate speaks while drawing. Every box should have a reason. Every arrow should represent a real request or data flow. When you add a load balancer, say why. When you skip cache, say why not. When you choose eventual consistency, say what breaks if you choose strong consistency instead.

The universal order is:

```text
1. Restate the problem and ask clarifying questions
2. Define MVP scope (what you are NOT building)
3. Functional requirements → translate to APIs (GET/POST, request/response)
4. Non-functional requirements → rank latency, consistency, availability
5. Back-of-the-envelope scale estimation (reads/sec, writes/sec, storage)
6. Data model and sharding key
7. High-level architecture diagram (client → DNS → LB → app → cache → DB → queue)
8. Deep dive on the hottest path (e.g., "send notification" or "book seat")
9. Caching decision (need or no need; local vs global; eviction; invalidation)
10. Failure modes, trade-offs, and future extensions
```

Caching, Kafka, and microservices appear near steps 7–9, not at step 1.

---

## Part 2 — Step-by-Step Generic Script (What to Say)

### Step 1 — Restate and Clarify (1–2 minutes)

Start with: "Before I design anything, I want to clarify the scope and assumptions."

Generic clarifying questions that work for almost any system:

Who are the users—consumers, businesses, internal admins, or all three? What is the primary action—read-heavy browsing, write-heavy creation, or real-time delivery? Do we need mobile, web, or both? What regions—single country or global? Is this an MVP for an interview or production at billion-user scale? What is the expected scale order of magnitude—thousands, millions, or billions of users? Are there regulatory or compliance needs—payments, healthcare, banking?

For a **notification system**, you might ask: What channels—push, SMS, email, in-app only? Who sends notifications—our app only or third-party developers via API? Do we need user preferences and opt-out? Do we need delivery guarantees and read receipts? Must notifications be real-time or is a few seconds delay acceptable? Are we designing for one product (e.g., e-commerce order updates) or a generic platform like Firebase Cloud Messaging?

State your assumed MVP aloud so the interviewer can correct you.

Example MVP for notification system: "I'll assume in-app and push notifications for our own app, no third-party API in v1, user can disable categories, delivery within a few seconds is fine, and we need at-least-once delivery with idempotency to avoid duplicate notifications."

---

### Step 2 — Functional Requirements (2–3 minutes)

Functional requirements describe **what the system does**. In interviews, always translate them into **APIs** because APIs make the design concrete.

Use this pattern for each feature:

What action does the user or service perform? Is it reading existing data (usually **GET**) or creating/updating state (usually **POST**, **PUT**, or **DELETE**)? What identifies the resource—userId, orderId, notificationId? Does the list need **pagination**?

Say explicitly: "I'll define the main APIs first, then draw how traffic flows through the architecture."

#### Generic API Template (speak this structure)

For every API, mention:

**HTTP method** — GET for reads, POST for creates/actions, PUT/PATCH for updates, DELETE for removals.

**Endpoint path** — REST-style, noun-based: `/notifications`, `/users/{userId}/preferences`.

**Request parameters** — query params for GET (filters, pagination); JSON body for POST/PUT.

**Response shape** — what the caller gets back (ids, status, list with cursor/offset).

**Who calls it** — mobile app, backend service, admin panel.

#### Example — Notification System APIs

**API 1 — Register device for push (POST)**

When the user installs the app or logs in, the client sends device token to the backend.

```http
POST /api/v1/devices/register
Content-Type: application/json

{
  "userId": "u_123",
  "deviceToken": "fcm_token_abc",
  "platform": "android",
  "appVersion": "2.1.0"
}
```

Response:

```json
{
  "deviceId": "d_456",
  "status": "registered"
}
```

Say: POST because we are creating a new device registration. userId and deviceToken are required in the body.

---

**API 2 — Update notification preferences (PUT or PATCH)**

```http
PUT /api/v1/users/u_123/notification-preferences
Content-Type: application/json

{
  "orderUpdates": true,
  "marketing": false,
  "pushEnabled": true
}
```

Response: `{ "status": "updated" }`

Say: PUT because we replace preference settings. Called from settings screen.

---

**API 3 — Send notification (POST) — internal/service API**

Other services (order service, payment service) trigger notifications.

```http
POST /api/v1/notifications/send
Content-Type: application/json

{
  "userId": "u_123",
  "channel": "push",
  "templateId": "order_shipped",
  "payload": {
    "orderId": "ord_789",
    "title": "Your order has shipped",
    "body": "Track your package"
  },
  "idempotencyKey": "order_789_shipped_v1"
}
```

Response:

```json
{
  "notificationId": "n_001",
  "status": "accepted"
}
```

Say: POST because we create a notification job. **idempotencyKey** prevents duplicate sends if order service retries. This is an internal API (authenticated service-to-service), not called directly by mobile app.

---

**API 4 — List in-app notifications (GET)**

```http
GET /api/v1/users/u_123/notifications?pageSize=20&cursor=eyJpZCI6Im5fMTAwIn0=
```

Response:

```json
{
  "items": [
    {
      "notificationId": "n_100",
      "title": "Order shipped",
      "body": "...",
      "read": false,
      "createdAt": "2026-06-25T10:00:00Z"
    }
  ],
  "nextCursor": "..."
}
```

Say: GET because we only read. Pagination via cursor (better for feeds than offset at scale). pageSize limits load on client and server.

---

**API 5 — Mark notification as read (POST or PATCH)**

```http
POST /api/v1/notifications/n_100/read
```

Or:

```http
PATCH /api/v1/notifications/n_100
{ "read": true }
```

Say: Small state change; POST `/read` is common for actions; PATCH is also acceptable—confirm with interviewer.

---

**Optional API 6 — Get delivery status (GET) — if scope includes tracking**

```http
GET /api/v1/notifications/n_001/status
```

Response: `{ "status": "delivered", "deliveredAt": "..." }`

Only add if interviewer wants delivery analytics.

---

After listing APIs, summarize functional requirements in plain English:

Users register devices, set preferences, receive push and in-app notifications, list and read in-app history. Backend services send notifications with idempotency. System respects opt-out preferences.

---

### Step 3 — Non-Functional Requirements (2 minutes)

Non-functional requirements describe **how well** the system behaves. Always **rank** them—interviewers care about priorities.

Generic dimensions:

**Latency** — how fast must the user see the result? Real-time typing suggestions need milliseconds; email notifications may tolerate seconds.

**Availability** — must the system work during partial failures?

**Consistency** — must every read see the latest write immediately?

**Durability** — must data survive crashes?

**Scalability** — expected traffic growth?

**Security** — auth, PII, rate limiting?

For each system, say which you optimize first, second, third.

#### Notification System — Example NFR Ranking

Priority 1: **Availability** — if notification service is down, users still use the app; but we want high delivery success.

Priority 2: **Low latency for push path** — order shipped should notify within a few seconds, not minutes.

Priority 3: **Eventual consistency** — in-app feed may lag push slightly; duplicate prevention via idempotency matters more than millisecond sync across all devices.

Priority 4: **Durability** — notification history and delivery logs must not be lost casually.

Say explicitly: "We do not need banking-level strong consistency on read count, but we do need at-least-once delivery with deduplication."

#### Generic CAP Statement (use when relevant)

"Partition tolerance is mandatory in a distributed system. During a network partition, we choose **availability** over **strong consistency** for notification delivery status, because showing a notification a few seconds late is acceptable; losing the ability to send entirely is not."

For **IRCTC booking**, you would invert this: "We choose **consistency** over availability for the booking transaction—double booking is worse than temporary unavailability."

---

### Step 4 — Scale Estimation (3 minutes)

Do simple math aloud. Interviewers want reasoning, not exact numbers.

Generic formulas:

Daily Active Users (DAU) → actions per user per day → total actions per day → divide by ~86400 for per-second (or use ~100K seconds for rough BOE).

Separate **read QPS** and **write QPS**.

Estimate **bytes per record** × records per day = storage per day.

Example — Notification system (assumed):

100 million DAU. Each user receives 10 notifications per day on average → 1 billion notifications/day. Send API writes ~1B/day ≈ ~12,000 writes/sec average; peak 3–5× → ~40,000 writes/sec peak.

In-app list/read: each notification opened or listed → assume 2× read traffic → ~25,000–80,000 reads/sec peak.

Storage: ~500 bytes per notification record → ~500 GB/day → need sharding and retention policy (e.g., 90 days hot, archive older).

Conclusion to say: "A single app server and single database cannot handle peak write and read load; we need horizontal scaling, async processing for push delivery, and likely a queue between accept and send."

---

### Step 5 — Data Model and Sharding Key (3 minutes)

Name your main tables or collections and primary keys.

Notification system example:

**User** — userId, profile fields.

**Device** — deviceId, userId, deviceToken, platform, lastActive.

**NotificationPreferences** — userId, channel flags.

**Notification** — notificationId, userId, channel, title, body, payload JSON, read, createdAt, idempotencyKey (unique index).

**DeliveryLog** — notificationId, status, providerResponse, timestamps (for push attempts).

Sharding key discussion (always say this):

" I need a key that is never null, immutable, appears in most requests, has high cardinality, and spreads load evenly."

For notifications:

**userId** sharding — all of a user's notifications and preferences on one shard; listing in-app notifications is one-shard query. Sending still writes to that user's shard.

Reject **notificationId** as primary shard key for user inbox queries—scatter gather for "get my notifications."

Reject **date** sharding—hot shard on today's date.

Say duplication if needed: "For analytics we might also stream events to a warehouse separately—that is not the same as user inbox storage."

---

### Step 6 — Draw the Architecture (5–8 minutes)

Draw top to bottom or left to right while narrating the request path. This is the section the interviewer watches most closely.

#### Generic Box Diagram (memorize this skeleton)

```text
                    [ Mobile / Web Client ]
                              |
                    (1) DNS resolves api.myapp.com
                              |
                    (2) TLS → Load Balancer
                              |
              +---------------+---------------+
              |               |               |
        [ App Server 1 ] [ App Server 2 ] [ App Server N ]
         stateless          stateless          stateless
              |               |               |
              +-------+-------+-------+-------+
                      |               |
              [ Local Cache? ]   [ Message Queue ]
                      |               |
              [ Global Cache? ]  [ Worker / Sender Service ]
                      |               |
              [ Database Cluster ]   [ Push Provider FCM/APNs ]
                      |
              [ Object Storage? ]  [ Email/SMS Provider? ]
```

#### What to Say for Each Layer

**Client** — Mobile app or web. For real-time in-app badges, mention WebSocket or SSE optionally; push uses OS-level FCM/APNs.

**DNS** — User hits `api.myapp.com`. DNS returns load balancer IP (or CDN edge for static assets). You do not call ICANN; distributed DNS caches reduce latency. Single logical entry point.

**Load Balancer** — Distributes HTTP requests across stateless app servers. Health checks remove dead servers. SSL termination often here. For WebSocket, sticky sessions or shared pub-sub may be needed—mention if in scope.

**Application servers** — Stateless: no sticky user data in memory except optional local cache. Business logic: validate request, auth, preferences, write to DB, enqueue async work. Scale horizontally with round robin.

**Message queue** — For notification **send**, do not block HTTP until FCM/APNs responds. Accept notification, persist, enqueue, return 202/200 accepted quickly. Workers consume queue and call push providers. Say: "Queue decouples spike traffic from delivery latency and absorbs backpressure."

**Database** — Source of truth for notifications, preferences, devices. Sharded by userId. Replicas for read scaling if needed.

**Push providers** — External FCM/APNs—not your servers—but your workers call them.

**CDN** — Only if serving static assets (images in notification payload URLs)—not for API JSON itself.

#### Notification System — Two Main Flows to Draw

**Flow A — Send notification (write-heavy, async)**

```text
Order Service
     |  POST /notifications/send (internal)
     v
Load Balancer → App Server
     |  check idempotencyKey in DB/cache
     |  check user preferences
     |  insert Notification row (user shard)
     |  publish to Kafka/RabbitMQ topic
     v
Return { notificationId, accepted }   ← fast response to Order Service

Kafka
     v
Notification Worker(s)
     |  call FCM/APNs with deviceToken
     |  update DeliveryLog
     v
User device receives push
```

Say: "Order service waits only for accept, not for phone to buzz—that keeps latency low and isolates third-party push delays."

**Flow B — List in-app notifications (read-heavy)**

```text
Mobile App
     |  GET /users/{id}/notifications?pageSize=20
     v
DNS → LB → App Server
     |  optional: check cache
     |  query user shard DB (indexed by userId, createdAt)
     v
Return JSON list
```

Say whether cache is needed after estimating read QPS and query cost—see Part 3 below.

---

### Step 7 — Caching Decision Framework (3–5 minutes)

Never say "we cache because scale is large." Use this spoken checklist.

#### 7.1 — Do we need cache at all?

Ask: What is the slow part? If one indexed query on one shard returns in a few milliseconds, **skip cache** (Facebook profile page lesson). If fan-out, heavy joins, huge payloads, or repeated identical reads exist, **consider cache**.

For notification **in-app list**: at tens of thousands of reads/sec, caching recent notifications for active users may help. For **send path**, cache is not for durability—queue is.

For **device token lookup** on every send: small hot set per user—cache helps.

Say: "I'll cache read paths that are frequent and relatively stable; I won't cache the authoritative write path for booking or payment-like guarantees."

#### 7.2 — Local cache vs global cache

**Local cache** — inside each app server's memory (or local disk for large files). Fastest—no network hop. Data not shared across servers unless duplicated. Good when same server likely sees repeated reads (session data, hot notifications for users routed consistently) or when payload is huge (online judge test files on disk—global cache still moves gigabytes over network).

**Global cache** — shared Redis/Memcached cluster.all app servers see same data. Good when any server must see same cached result (shared session, rate limit counters, popular prefix suggestions in typeahead). Requires consistent hashing or similar for scale-out.

| Situation | Prefer |
|-----------|--------|
| Huge files per machine | Local disk cache |
| Same read from any app server | Global Redis |
| User-specific inbox, any app server via LB | Global cache keyed by userId OR DB with good index (cache optional) |
| Strong consistency on every read | Avoid cache or TTL very short + invalidation |
| Counter likes/views | Global cache with write-back |
| Test case files, judge system | Local cache |

Notification example to say: "Device tokens and recent unread counts could live in global Redis keyed by userId. Full notification list might be DB-first with Redis cache of first page for active users—if interviewer pushes scale, I add cache; if MVP scale, indexed DB is enough."

#### 7.3 — Eviction

Default answer: **LRU** for most workloads.

#### 7.4 — Invalidation / consistency level

Match strategy to NFR:

| Need | Strategy |
|------|----------|
| Banking, booking, seat hold | Write-through or no cache; strong consistency |
| Menus, catalogs, leaderboards | TTL |
| Expensive computed analytics | Write-around (background job refreshes cache) |
| Likes, views, metrics | Write-back (accept small loss) |
| Immutable versioned blobs | New key/version—no invalidation storm |

Notification: preferences change infrequently—invalidate cache on PUT preferences. New notification—invalidate user's "recent list" cache or use short TTL (30–60s) for eventual consistency between push and in-app list.

---

### Step 8 — Consistency vs Latency — Decision Guide

This is the most common trade-off interviewers probe.

**Choose strong consistency / immediate consistency when:**

Money is involved—payments, wallet, refunds. Inventory that must not oversell—train seats, concert tickets, flash sale stock. Messaging delivery acknowledgment where user must not see "delivered" without message existing. Any operation where stale read causes legal or business harm.

Techniques to say: single-shard transaction, pessimistic locking (IRCTC), write-through cache, quorum reads/writes (R+W>X), two-phase commit only when unavoidable (and admit latency cost).

**Choose eventual consistency when:**

Social feeds, leaderboards, product catalogs, search typeahead counts, notification read badges, recommendation scores, analytics event counts. Stale data for seconds (or minutes) does not harm user trust critically.

Techniques to say: async queue, TTL cache, write-back counters, batch updates, primary DB then async cache update (Facebook recent posts pattern).

**Choose "illusion of consistency" when:**

User expects both speed and reliability—WhatsApp pattern: write receiver shard, ACK immediately, async update sender shard; client local cache shows sent message instantly.

**Notification system placement:**

Accept API must durably record notification before ACK (or use outbox pattern)—that is strong consistency for "accepted." Push delivery to device is eventual via queue. In-app list may lag push by seconds—acceptable.

Say: "I separate the consistency requirement of the accept path from the delivery path—the user cares that the system took responsibility, not that FCM responded in 50ms."

---

### Step 9 — Other Components — When to Mention What

Use this as a menu—introduce only when the scenario needs it.

**Load balancer** — Multiple app servers; almost always yes at scale.

**Consistent hashing** — Stateful data tier: database sharding, Redis cluster, cache nodes; same user/key to same shard. App tier stateless → round robin.

**CDN** — Static assets: images, video, JS, CSS. Not dynamic API JSON.

**Message queue / Kafka** — Async work, spike absorption, multiple consumers (send notification, analytics, email worker). Event tracking always queue-first.

**Microservices** — Split when domains scale differently (search vs payment). Say "monolith first for MVP" unless scenario is clearly Amazon/Google scale.

**WebSocket** — Chat, live scores, real-time in-app notification badge. Push still uses FCM/APNs.

**Replication** — Read scaling and durability; mention CAP trade-off.

**Master-slave DB** — Read replicas for notification history listing.

**Idempotency key** — Any POST that retries: payments, send notification, send message.

**Pagination** — Any list that can grow unbounded.

**Rate limiting** — Public APIs, send endpoints—at API gateway or app layer.

---

### Step 10 — Failure Modes and Trade-offs (2 minutes)

Always end here. Interviewers remember candidates who know what breaks.

Generic lines:

"If app servers die, load balancer routes to healthy nodes—stateless, no problem."

"If queue backs up, notifications delay but we don't lose accepts if DB/outbox is durable."

"If cache is stale, user may see old unread count briefly—we accept for NFR or invalidate on write."

"If push provider fails, workers retry with exponential backoff; dead-letter queue for manual inspection."

"If we chose strong consistency on booking, latency rises and availability during partition drops—acceptable for IRCTC, not for like counts."

---

## Part 3 — Full Notification System Walkthrough (Interview Narration)

Use this as a practice run—speak it while drawing boxes.

"I'll design a notification platform for our mobile app with push and in-app notifications."

Clarify: push + in-app, internal send API, preferences, idempotency, no third-party developers in v1.

Functional: register device POST, update preferences PUT, send POST internal, list GET with cursor, mark read POST.

NFR: availability and fast accept first; push delivery within seconds; eventual consistency between channels; durable storage.

Scale: 100M DAU, 10 notifications/user/day → ~12K writes/sec average, higher peak → queue required.

Data: Notification, Device, Preferences, DeliveryLog; shard by userId.

Draw client → DNS → LB → app servers → DB shard by userId. Send path also app → queue → workers → FCM. Order service calls send API.

Cache: optional Redis for device tokens and first page of notifications; global Redis because any app server handles any user. TTL + invalidate on new notification.

Consistency: durable insert before accept; async delivery eventual.

Failures: queue retry, idempotency prevents duplicate sends, DLQ for poison messages.

Future: SMS/email channels as separate workers consuming same queue; analytics consumer for Kafka pub-sub.

---

## Part 4 — Generic GET vs POST Cheat Sheet (Quick Reference)

| Action | Method | Body | Example |
|--------|--------|------|---------|
| Fetch list | GET | No body; query params | `/items?pageSize=20` |
| Fetch one | GET | No body | `/items/123` |
| Create | POST | JSON body | `/items` `{ "name": "..." }` |
| Trigger action | POST | JSON body | `/items/123/cancel` |
| Full replace | PUT | JSON body | `/users/1/settings` |
| Partial update | PATCH | JSON body | `{ "read": true }` |
| Delete | DELETE | Usually no body | `/items/123` |

Say in interview: "GET requests should be safe and idempotent for reads; POST creates or triggers side effects; I use idempotency keys on POST when clients retry."

---

## Part 5 — Request Journey — What to Say When Drawing Arrows

When the interviewer asks "what happens when user opens the app and sees notifications," narrate layer by layer:

The mobile app sends HTTPS GET to `api.myapp.com`. DNS resolves the domain to the load balancer IP from cached DNS locally or ISP DNS. TCP/TLS connection terminates at the load balancer. Load balancer picks a healthy app server (round robin). App server authenticates JWT/session, extracts userId, optionally checks Redis for cached first page; on miss, queries the database shard for that userId using index on (userId, createdAt DESC). Response JSON returns to client. Client renders list. Separately, when the app registered, it POSTed device token—that went through the same DNS → LB → app → DB path.

When order service sends notification: internal POST hits app, app validates idempotency, writes DB, publishes to queue, returns. Worker pulls from queue, loads device tokens, calls FCM. Phone receives push outside your HTTP path.

This shows you understand DNS is not one box in your diagram for every request detail—but you mention it when explaining internet path.

---

## Part 6 — One-Page Decision Matrix (Print This mentally)

| Question | If yes → |
|----------|----------|
| Can stale read hurt money/seats? | Strong consistency, pessimistic lock, no stale cache |
| Is read path fan-out to many shards? | Cache denormalized data or redesign data model |
| Is payload huge (GB files)? | Local cache on app server disk |
| Must any server serve same cached key? | Global Redis + consistent hashing |
| Write spike >> DB capacity? | Queue + batch + write-back |
| Retry on POST? | Idempotency key |
| List can be millions of rows? | Pagination cursor |
| Real-time to client? | WebSocket or push; not polling at scale |
| Fire-and-forget analytics? | Kafka, eventual |
| Single machine can't handle RPS? | Horizontal scale + LB |

---

## Part 7 — Phrases That Sound Strong in Interviews

"I want to clarify MVP scope before choosing technologies."

"I'll estimate read and write QPS before deciding on cache."

"App servers are stateless so we can scale horizontally with round robin."

"Database layer holds state; we shard by userId for locality of user queries."

"I won't cache the booking write path; I may cache the availability read path."

"Queue separates accept latency from delivery latency."

"Eventual consistency is acceptable here because…"

"Strong consistency is required here because…"

"Local cache for large per-machine artifacts; global cache for shared small hot keys."

"If we add a cache node, consistent hashing limits remapping."

"Let me walk through failure cases: if this box dies, what happens?"

---

## Part 8 — Map This Playbook to Your Course Case Studies

| Scenario | Functional focus | NFR priority | Cache | Consistency |
|----------|------------------|--------------|-------|-------------|
| Typeahead | GET suggest, POST search | Latency > availability > eventual | Global Redis prefix map | Eventual counts |
| Messaging | GET conv/messages, POST send, WS | Delivery + low latency | Local recent threads | Strong delivery, async shards |
| Facebook feed | GET feed | Latency on read fan-out | Recent posts cache | Eventual |
| IRCTC | GET search/availability, POST book | Consistency first | Cache availability only | Immediate on book |
| Notification | POST send, GET list, register device | Availability, fast accept | Global optional Redis | Strong accept, eventual delivery |
| Event tracking | POST event | Throughput | Usually none on ingest | Eventual |

Detailed topic notes remain in files 01–13; use **this file (14)** as your live interview script and **13-interview-playbook.md** for case-specific depth.

---

## Part 9 — 5-Minute Pre-Interview Checklist

Can you draw client → DNS → LB → app → DB without thinking?

Can you name three clarifying questions for any prompt?

Can you convert one feature into GET/POST with sample JSON?

Can you estimate DAU → QPS in one minute?

Can you explain local vs global cache in one sentence each?

Can you give one example where consistency beats latency and one where latency beats consistency?

Can you explain why a queue sits between API and worker?

If yes to all, you are ready to take a scenario cold—including notification system—and run the generic structure confidently.

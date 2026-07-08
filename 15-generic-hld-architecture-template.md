# Generic HLD Architecture Template — All Boxes, APIs, Request/Response

Use this file as your **blank canvas** in any HLD interview. Draw the master diagram first, then plug in APIs and flows for the specific problem (notifications, chat, IRCTC, typeahead, etc.).

**Rule:** Every box gets a reason. Every arrow is a real HTTP request, queue message, or DB query. Say "optional" out loud when you skip a box.

---

## Part 1 — Master Architecture (All Boxes)

Copy this skeleton on the whiteboard. Mark boxes as **required** vs **optional** for your scenario.

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CLIENT LAYER                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                       │
│  │ Mobile App   │  │ Web Browser  │  │ Internal     │                       │
│  │ (iOS/Android)│  │ (React/etc)  │  │ Service      │  ← Order Svc, Admin   │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘                       │
└─────────┼─────────────────┼─────────────────┼───────────────────────────────┘
          │ HTTPS           │ HTTPS           │ HTTPS (mTLS)
          ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  [OPTIONAL] CDN  — static assets: images, JS, CSS, video (NOT API JSON)     │
└─────────────────────────────────────────────────────────────────────────────┘
          │
          │  (1) User types api.myapp.com
          ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  DNS  — resolves domain → Load Balancer IP (distributed caches worldwide)   │
└─────────────────────────────────────────────────────────────────────────────┘
          │
          │  (2) TLS handshake
          ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  [OPTIONAL] WAF / DDoS protection                                           │
└─────────────────────────────────────────────────────────────────────────────┘
          ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  [OPTIONAL] API Gateway  — routing, rate limit, auth, API versioning          │
│             (microservices: /users → User Svc, /orders → Order Svc)         │
└─────────────────────────────────────────────────────────────────────────────┘
          ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  LOAD BALANCER  — health checks, SSL termination, round robin / least conn   │
│                   [OPTIONAL sticky sessions for WebSocket]                  │
└─────────────────────────────────────────────────────────────────────────────┘
          │
          ├──────────────────┬──────────────────┬──────────────────┐
          ▼                  ▼                  ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ App Server 1    │ │ App Server 2    │ │ App Server N    │  ← STATELESS
│ ┌─────────────┐ │ │ ┌─────────────┐ │ │ ┌─────────────┐ │
│ │ Local Cache │ │ │ │ Local Cache │ │ │ │ Local Cache │ │  [OPTIONAL]
│ │ (in-memory  │ │ │ │ (in-memory  │ │ │ │ (in-memory  │ │  huge files,
│ │  or disk)   │ │ │ │  or disk)   │ │ │ │  or disk)   │ │  hot per-box data
│ └─────────────┘ │ │ └─────────────┘ │ │ └─────────────┘ │
└────────┬────────┘ └────────┬────────┘ └────────┬────────┘
         │                   │                   │
         └───────────────────┼───────────────────┘
                             │
         ┌───────────────────┼───────────────────┬───────────────────┐
         ▼                   ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ GLOBAL CACHE    │ │ MESSAGE QUEUE   │ │ [OPTIONAL]      │ │ [OPTIONAL]      │
│ Redis /         │ │ Kafka /         │ │ Auth Service    │ │ WebSocket       │
│ Memcached       │ │ RabbitMQ / SQS  │ │ (JWT/OAuth)     │ │ Connection Mgr  │
│ (consistent     │ │                 │ │                 │ │ (chat, live)    │
│  hashing)       │ │                 │ │                 │ │                 │
└────────┬────────┘ └────────┬────────┘ └─────────────────┘ └─────────────────┘
         │                   │
         │                   ▼
         │           ┌─────────────────┐
         │           │ WORKER SERVICE│  ← async: send push, email,
         │           │ (consumers)   │    process events, fan-out
         │           └────────┬────────┘
         │                    │
         ▼                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         DATA LAYER (STATEFUL)                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │ DB Master    │  │ DB Read      │  │ Sharded DB   │  │ Object Store │   │
│  │ (writes)     │→ │ Replicas     │  │ Cluster      │  │ S3 / GCS     │   │
│  │              │  │ (reads)      │  │ (userId key) │  │ media, blobs │   │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                       │
│  │ Search Index │  │ Analytics /  │  │ [OPTIONAL]   │                       │
│  │ Elasticsearch│  │ Data Lake    │  │ NoSQL        │                       │
│  │              │  │ (Kafka →)    │  │ Cassandra    │                       │
│  └──────────────┘  └──────────────┘  └──────────────┘                       │
└─────────────────────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EXTERNAL THIRD-PARTY SERVICES                            │
│  FCM/APNs (push)  │  SendGrid (email)  │  Twilio (SMS)  │  Payment Gateway  │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Mermaid version (for digital whiteboards)

```mermaid
flowchart TB
    subgraph clients["Client Layer"]
        Mobile["Mobile App"]
        Web["Web Browser"]
        Internal["Internal Service"]
    end

    CDN["CDN (optional)"]
    DNS["DNS"]
    WAF["WAF (optional)"]
    GW["API Gateway (optional)"]
    LB["Load Balancer"]

    subgraph apps["App Layer — Stateless"]
        AS1["App Server 1"]
        AS2["App Server 2"]
        ASN["App Server N"]
        LC["Local Cache (optional)"]
    end

    Redis["Global Cache — Redis"]
    Queue["Message Queue — Kafka"]
    Auth["Auth Service (optional)"]
    WS["WebSocket Server (optional)"]
    Worker["Worker Service"]

    subgraph data["Data Layer — Stateful"]
        Master["DB Master"]
        Replica["Read Replicas"]
        Shard["Sharded DB"]
        S3["Object Storage"]
        ES["Search Index (optional)"]
        DW["Analytics / Data Lake"]
    end

    External["External: FCM, Email, SMS, Payments"]

    Mobile & Web & Internal --> CDN
    CDN --> DNS
    DNS --> WAF
    WAF --> GW
    GW --> LB
    LB --> AS1 & AS2 & ASN
    AS1 & AS2 & ASN --> LC
    AS1 & AS2 & ASN --> Redis
    AS1 & AS2 & ASN --> Queue
    AS1 & AS2 & ASN --> Auth
    AS1 & AS2 & ASN --> WS
    Queue --> Worker
    AS1 & AS2 & ASN --> Master
    AS1 & AS2 & ASN --> Shard
    Master --> Replica
    AS1 & AS2 & ASN --> S3
    AS1 & AS2 & ASN --> ES
    Queue --> DW
    Worker --> External
    Worker --> Master
```

---

## Part 2 — Box Cheat Sheet (What to Say for Each)

| Box | Required? | Say this in interview |
|-----|-----------|----------------------|
| **Client** | Yes | Mobile/web sends HTTPS; internal services use service-to-service auth |
| **CDN** | Often | Static assets only; reduces origin load and latency |
| **DNS** | Mention | Returns LB IP; distributed, not single ICANN call |
| **WAF** | Optional | DDoS, bot protection at scale |
| **API Gateway** | Microservices | Route `/v1/users` vs `/v1/orders`; rate limit; JWT validation |
| **Load Balancer** | Yes at scale | Round robin to stateless apps; health checks |
| **App Server** | Yes | Stateless business logic; scale horizontally |
| **Local Cache** | Sometimes | Huge files (judge), per-machine hot data; not shared |
| **Global Cache** | Sometimes | Shared Redis; prefix suggestions, sessions, rate limits |
| **Message Queue** | Async paths | Decouple accept from delivery; absorb spikes |
| **Worker** | With queue | Push, email, fan-out, analytics consumers |
| **Auth Service** | Optional box | JWT validate; or inline in app for MVP |
| **WebSocket** | Real-time | Chat, live scores; sticky LB or shared pub-sub |
| **DB Master** | Yes | Source of truth for writes |
| **Read Replicas** | Read-heavy | Scale reads; eventual lag acceptable |
| **Sharded DB** | Scale | Shard key: userId, trainId, etc. |
| **Object Storage** | Media | Images, videos, large blobs |
| **Search Index** | Search | Elasticsearch for full-text; inverted index |
| **Analytics** | Event tracking | Kafka → warehouse; eventual |
| **External APIs** | Push/email | FCM, SendGrid — outside your infra |

---

## Part 3 — Generic API Template (Fill for Any System)

For **each feature**, define all five fields aloud:

```text
1. HTTP Method     → GET (read) | POST (create/action) | PUT (replace) | PATCH (partial) | DELETE
2. Endpoint Path   → REST noun: /api/v1/{resource}/{id}
3. Query Params      → GET only: filters, pagination, sorting
4. Request Body      → POST/PUT/PATCH: JSON object
5. Response Body     → JSON: data + metadata (cursor, status, errors)
6. Who calls it      → mobile app | web | internal service | admin
7. Idempotency?      → POST with retries → idempotencyKey header or body
```

### Standard HTTP headers (mention when drawing)

```http
Authorization: Bearer <JWT>
Content-Type: application/json
X-Idempotency-Key: order_789_shipped_v1    ← for retry-safe POST
Accept: application/json
```

---

## Part 4 — CRUD API Patterns (Copy-Paste Templates)

Replace `{resource}`, `{id}`, fields with your domain.

### READ — List (GET, paginated)

```http
GET /api/v1/{resource}?pageSize=20&cursor=eyJpZCI6IjEwMCJ9&sort=createdAt&order=desc
Authorization: Bearer <token>
```

**Query params array (typical):**

| Param | Type | Example | Purpose |
|-------|------|---------|---------|
| `pageSize` | int | `20` | Limit items per page |
| `cursor` | string | `eyJ...` | Cursor pagination (preferred at scale) |
| `offset` | int | `0` | Offset pagination (OK for small lists) |
| `sort` | string | `createdAt` | Sort field |
| `order` | string | `desc` | Sort direction |
| `filter` | string | `status=active` | Optional filter |

**Response:**

```json
{
  "items": [
    {
      "id": "res_100",
      "title": "Example",
      "status": "active",
      "createdAt": "2026-06-26T10:00:00Z"
    }
  ],
  "nextCursor": "eyJpZCI6IjEwMCJ9",
  "hasMore": true,
  "totalCount": null
}
```

Say: **GET, no body, query params for pagination. Cursor beats offset at scale.**

---

### READ — Single item (GET)

```http
GET /api/v1/{resource}/{id}
Authorization: Bearer <token>
```

**Response:**

```json
{
  "id": "res_100",
  "title": "Example",
  "body": "Full content here",
  "metadata": {},
  "createdAt": "2026-06-26T10:00:00Z",
  "updatedAt": "2026-06-26T11:00:00Z"
}
```

---

### CREATE (POST)

```http
POST /api/v1/{resource}
Authorization: Bearer <token>
Content-Type: application/json
X-Idempotency-Key: unique_key_for_retry

{
  "userId": "u_123",
  "title": "New item",
  "payload": {
    "field1": "value1",
    "field2": "value2"
  }
}
```

**Response (201 Created or 200 Accepted):**

```json
{
  "id": "res_101",
  "status": "created",
  "createdAt": "2026-06-26T10:00:00Z"
}
```

Say: **POST creates new state. Use idempotencyKey if client may retry.**

---

### UPDATE — full replace (PUT)

```http
PUT /api/v1/{resource}/{id}
Content-Type: application/json

{
  "title": "Updated title",
  "status": "active",
  "settings": {
    "optionA": true,
    "optionB": false
  }
}
```

**Response:**

```json
{
  "id": "res_100",
  "status": "updated"
}
```

---

### UPDATE — partial (PATCH)

```http
PATCH /api/v1/{resource}/{id}
Content-Type: application/json

{
  "read": true
}
```

---

### ACTION — trigger side effect (POST)

```http
POST /api/v1/{resource}/{id}/cancel
Content-Type: application/json
X-Idempotency-Key: cancel_res_100_v1

{
  "reason": "user_requested"
}
```

Say: **POST for actions (cancel, book, send, mark-read) — not GET (GET must not change state).**

---

### DELETE

```http
DELETE /api/v1/{resource}/{id}
Authorization: Bearer <token>
```

**Response:**

```json
{
  "id": "res_100",
  "status": "deleted"
}
```

---

### INTERNAL / SERVICE-TO-SERVICE API

```http
POST /api/v1/internal/{action}
Authorization: Bearer <service_token>
Content-Type: application/json
X-Idempotency-Key: order_789_event_v1

{
  "userId": "u_123",
  "eventType": "order_shipped",
  "payload": {
    "orderId": "ord_789",
    "title": "Your order shipped",
    "body": "Track your package"
  }
}
```

Say: **Not called by mobile directly — authenticated internal services only.**

---

### ERROR response (always mention)

```json
{
  "error": {
    "code": "SEAT_NOT_AVAILABLE",
    "message": "No seats left on this train",
    "details": {}
  }
}
```

---

## Part 5 — Two Flows to Always Draw

### Flow A — READ path (user opens app, fetches data)

```text
[Mobile App]
     |
     |  GET /api/v1/users/u_123/notifications?pageSize=20
     |  Headers: Authorization: Bearer <JWT>
     |  Body: none
     v
[DNS]  → resolves api.myapp.com → LB IP
     v
[Load Balancer]  → picks healthy App Server 2 (round robin)
     v
[App Server 2]  stateless
     |  (1) Validate JWT → extract userId
     |  (2) [OPTIONAL] Check Global Cache key: inbox:u_123:page1
     |      → HIT: return cached JSON
     |      → MISS: continue
     |  (3) Query DB shard for userId (index: userId + createdAt)
     v
[DB Shard / Read Replica]
     |  returns rows
     v
[App Server 2]
     |  (4) [OPTIONAL] Write to cache with TTL 60s
     |  (5) Build JSON response
     v
[Mobile App]  renders list

Latency target: say your NFR (e.g. p99 < 200ms for read)
```

---

### Flow B — WRITE path with async delivery (send, book, notify)

```text
[Order Service]  or [Mobile App]
     |
     |  POST /api/v1/notifications/send
     |  Body: { userId, channel, payload, idempotencyKey }
     v
[DNS] → [LB] → [App Server 1]
     |
     |  (1) Check idempotencyKey — duplicate? return existing id
     |  (2) Validate preferences / business rules
     |  (3) INSERT into DB (user shard) — durable write FIRST
     |  (4) Publish message to Queue
     |      { notificationId, userId, deviceTokens, payload }
     v
Return 200 { notificationId, status: "accepted" }   ← FAST (ms)

     ... async, seconds later ...

[Message Queue — Kafka topic: notifications]
     v
[Worker Service]
     |  (5) Consume message
     |  (6) Load device tokens [optional: from Redis]
     |  (7) Call FCM/APNs
     |  (8) UPDATE DeliveryLog status
     v
[User Phone]  push notification appears

Say: "Client/service waits for ACCEPT, not for phone to buzz."
```

---

### Flow C — WRITE path with STRONG consistency (IRCTC book)

```text
[Mobile App]
     |  POST /api/v1/bookings
     |  Body: { trainId, fromStation, toStation, seatClass, passengers[] }
     v
[LB] → [App Server]
     |
     |  (1) Route to shard by trainId (same train → same DB shard)
     |  (2) BEGIN transaction
     |  (3) SELECT available_seats FOR UPDATE  ← pessimistic lock
     |  (4) If seats OK → INSERT booking, UPDATE seats
     |  (5) COMMIT
     v
Return 200 { bookingId, status: "confirmed" }  OR 409 { error: "no seats" }

NO queue on critical path — consistency beats latency
[OPTIONAL] Cache train availability separately with TTL (read path only)
```

---

## Part 6 — Request Journey Table (Numbered Steps)

Use this when interviewer says "walk me through the request."

| Step | Layer | What happens |
|------|-------|--------------|
| 1 | Client | Build HTTP request (method, path, headers, body) |
| 2 | DNS | Resolve domain → IP (cached at ISP/device) |
| 3 | TLS | Encrypt connection; terminate at LB or gateway |
| 4 | LB | Pick healthy app server |
| 5 | App | Auth, validate, business logic |
| 6 | Cache | Optional read-through / write-through |
| 7 | DB | Query or transaction on correct shard |
| 8 | Queue | Optional publish for async work |
| 9 | App | Build JSON response |
| 10 | Client | Parse response, update UI |

---

## Part 7 — Data Model Template

```text
Table / Collection: {EntityName}
─────────────────────────────────
Primary Key:     {entityId}        (UUID, never NULL)
Shard Key:       {userId | trainId} (immutable, high cardinality)
Indexes:         (shardKey, createdAt DESC)
                 (shardKey, status)

Fields:
  - id            string   NOT NULL
  - userId        string   NOT NULL  ← shard key example
  - title         string
  - body          text
  - payload       JSON
  - status        enum     (pending | active | deleted)
  - idempotencyKey string  UNIQUE index
  - createdAt     timestamp
  - updatedAt     timestamp
```

**Sharding key checklist (say all five):**

1. Never NULL  
2. Immutable  
3. Present in most requests  
4. High cardinality  
5. Uniform load distribution  

---

## Part 8 — Quick Fill-In Worksheet (Any Interview)

Copy and complete in 2 minutes before drawing:

```text
PROBLEM:     Design _________________________________

MVP IN:      _______________________________________
MVP OUT:     _______________________________________

TOP 3 APIs:
  1. GET   _________________  query: _______________
  2. POST  _________________  body:  _______________
  3. POST  _________________  body:  _______________

NFR RANK:    1. ________  2. ________  3. ________

SCALE:
  DAU:       ________
  Writes/s:  ________
  Reads/s:   ________
  Storage/d: ________

SHARD KEY:   ________

BOXES TO DRAW:
  [x] Client  [x] DNS  [x] LB  [x] App  [x] DB
  [ ] CDN  [ ] Gateway  [ ] Redis  [ ] Queue  [ ] Worker
  [ ] WebSocket  [ ] Search  [ ] S3

CONSISTENCY:
  Write path: strong / eventual → _______________
  Read path:  strong / eventual → _______________
```

---

## Part 9 — GET vs POST Quick Reference

| User action | Method | Body? | Query params? | Idempotent? |
|-------------|--------|-------|---------------|-------------|
| List items | GET | No | pageSize, cursor | Yes |
| Get one item | GET | No | — | Yes |
| Create item | POST | JSON | — | No (use idempotency key) |
| Full update | PUT | JSON | — | Yes |
| Partial update | PATCH | JSON | — | No |
| Delete | DELETE | Rare | — | Yes |
| Book / send / pay | POST | JSON | — | No (idempotency key) |
| Search / suggest | GET | No | q, limit | Yes |

---

## Part 10 — Link to Full Interview Script

For step-by-step narration (clarify → APIs → NFR → scale → draw → cache → trade-offs), use [14-interview-scenario-playbook.md](./14-interview-scenario-playbook.md).

For case-study depth (IRCTC, typeahead, messaging), use [13-interview-playbook.md](./13-interview-playbook.md).

**This file (15)** is your **diagram + API template** — print mentally before any interview.

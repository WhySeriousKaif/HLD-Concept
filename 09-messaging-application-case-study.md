# Case Study — Messaging Application (WhatsApp / Messenger)

## Problem Statement

Design a messaging system at WhatsApp scale: one-to-one chat, group chat (capped ~100 members), conversation list, chat history with pagination, message ordering, delivery guarantees, low latency, and scalability for billions of users.

Two main UI views: **conversation list** (each contact/group with latest message, sorted by recency) and **chat window** (messages with scroll-up pagination—50 at a time, not full history).

---

## Functional Requirements as APIs

**GET /conversations** — parameters: userId, pageSize, offset. Needs userId to know whose conversations to load; pagination because users may have 1000+ threads.

**GET /messages** — senderId, receiverId (or conversationId), pageSize, offset. Conversations may contain millions of messages; pagination mandatory.

**POST /sendMessage** — senderId, receiverId, message. No messageId in request; server or client generates ID during processing.

Group messaging: one-to-many with max ~100 members—affects write fan-out but 1:1 remains dominant workload.

---

## Non-Functional Requirements

**Immediate consistency (strong):** If sender sees "Delivered," receiver must eventually get the message. Sender sees delivered but receiver never receives—unacceptable. Acknowledged means message must exist in the system's contract with the user. Unlike social likes, message loss is catastrophic (closer to banking seriousness for delivery guarantees).

**Low latency:** Near real-time (1–2 seconds), not email-like delays.

**High availability:** Survive server and regional failures.

**Message ordering:** Messages must display in send order after refresh—never reorder "Hi / Have you started? / I haven't yet" into wrong sequence.

**Idempotency:** Retries after network timeout must not create duplicate "Hi Hi Hi." Desirable and usually implemented; lecture notes it is **mandatory for payments**, **highly desirable for messaging** (annoying but not financially catastrophic).

**Central tension:** distributed systems normally force consistency vs latency trade-off; messaging needs **both**—solved via client cache, async replication, and careful write ordering (illusion of immediate consistency).

---

## Scale Estimation

~2B DAU; ~80% actively message → ~1.6–2B messaging users. ~20 messages/user/day → ~32–40B messages/day.

~400,000 **writes/sec** (send API). Each message read by sender and receiver → ~**800,000 reads/sec**. System is **read-heavy and write-heavy**— harder than read-only social feeds.

~500 bytes/message (IDs, text, timestamp, media URL—media in S3, not DB). ~20 TB/day. ~20 years → **~200 PB**—requires sharding, hot/warm/cold tiering (recent in Cassandra, archive to tape/warehouse for old history).

---

## Sharding — UserId with Duplication

**Option 1 — UserId sharding:** Message A→B stored in A's shard and B's shard. Duplicate rows; 2× storage for 1:1. Loads "my conversations" and "my chat with X" from **one shard** each—no read fan-out. Group message A→100-member group: up to 100 writes—acceptable given group cap and 1:1 dominance.

**Option 2 — ConversationId sharding:** efficient for group in one place but user's conversation list scattered across shards—bad fan-out for primary UI.

**Final choice: UserId sharding** with redundant copies per participant shard.

---

## Message Ordering — Linked List on Client IDs

Assign each message messageId and previousMessageId forming a chain M1 → M2 → M3. Receiver displays message only when previous message is present—buffers out-of-order arrivals until chain complete. Handles network reordering without global synchronous ordering service on every packet.

---

## Idempotency

Unique messageId (client-generated). Server: if messageId exists, ignore duplicate POST. Prefer **UUID v7** or **Snowflake** over UUID v4—time-ordered IDs help ordering and debugging; client generation avoids central ID bottleneck.

---

## Consistency + Latency — Async Replication Pattern

Naive: write sender shard and receiver shard, wait for both (distributed transaction / 2PC)—slow, fragile at 400K writes/sec.

**Better:** (1) Write receiver shard (receiver "owns" incoming message). (2) ACK delivered to sender immediately. (3) Asynchronously update sender shard. Sender phone already shows message in **local cache** from optimistic UI—user sees instant delivery even if sender shard lags. **Illusion of immediate consistency** with low latency.

Interview answer for "how WhatsApp feels consistent and fast": fast ACK path, client-side cache, async replication to sender's shard.

---

## Why Not SQL at Core Message Store

400K writes/sec, 800K reads/sec, 200 PB, horizontal scale, flexible schema for message types—traditional SQL sharding struggles; **Cassandra** (column-family, Facebook heritage, tunable consistency, replication, write-optimized LSM internally) is the textbook choice for message persistence.

SQL may still hold accounts, billing, or metadata where ACID fits.

---

## NoSQL Categories (Course Summary)

**Key-value (Redis, Memcached):** O(1) lookup; no rich queries—cache, sessions, counters—not primary message store.

**Document (MongoDB):** flexible JSON documents; good for profiles/catalogs; not the lecture's pick for core WhatsApp message firehose at this scale.

**Column-family (Cassandra, HBase):** massive scale, high writes/reads, distributed by design—**fits messaging**.

---

## Caching — Local Over Global

Global Redis cache for all messages creates bottleneck and consistency complexity. **Local cache on each app server** for hot recent threads—lower latency, fewer hops, scales with app tier. Global cache for shared rarely-changing data only if justified.

---

## WebSockets — Real-Time Delivery

HTTP request/response per message is too slow for chat. **WebSocket** keeps persistent Client ↔ Server connection for push. Critical interview correction: **not** Client ↔ Client direct—all messages through backend for storage, ordering, security, moderation, delivery receipts.

---

## Final Architecture

```text
Client
  | WebSocket
Load Balancer
  |
App Servers (local cache, business logic)
  |
Cassandra Cluster (userId-sharded, duplicated messages)
```

Optional: message queue for analytics, push notifications service (separate microservice)—covered in microservices notes.

---

## Exam / Viva Questions

**Why Cassandra?** Write throughput, horizontal scale, tunable consistency, HA, replication.

**Why UserId sharding?** User-centric reads without fan-out; trade space for time.

**Ordering?** messageId + previousMessageId chain.

**Why client-generated IDs?** Ordering, idempotency, no single ID master.

**Why WebSockets?** Persistent connection, low-latency push.

**Why not 2PC for every message?** Latency and availability at 400K writes/sec; async + client cache achieves UX goals.

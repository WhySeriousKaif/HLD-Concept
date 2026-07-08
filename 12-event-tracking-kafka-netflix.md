# Event Tracking, Kafka, Analytics, and Netflix Introduction

## A Different Class of System

IRCTC, messaging, and booking systems treat **every write as critical**. Lost booking or lost message is a serious failure. **Event tracking systems** treat most writes as **observations** that can be processed slightly late without user-visible catastrophe.

An **event** is something a user did: opened app, watched reel 25 seconds, liked, shared, viewed product, added to cart. Instagram in ten minutes of scrolling generates dozens of events—not only "load reel" responses.

---

## Why Track Everything

Data drives recommendations, ads, analytics, and product decisions. If you watch coding videos 40 seconds each and skip dance in 2 seconds, the platform learns programming interest and adjusts feed and ads. **Data = money** at scale.

---

## Architecture Pattern

Not User → Database directly for every micro-action.

```text
User → Tracking Service → Message Queue → Consumers
```

Direct DB writes at billions of events/day overwhelm relational stores and create tight coupling.

---

## Immediate Consistency Not Required

"Kaif watched Reel #100" processed five seconds later in analytics—fine. Contrast IRCTC where five-second delay on seat confirmation is disaster. Event tracking = **eventually consistent** by design.

---

## Message Queue Role

Queue absorbs **traffic spikes**. Without queue, analytics must keep up in real time or crash. With queue, producers append events; consumers process at sustainable rate—like restaurant order counter buffering orders for kitchen.

**Kafka** is the flagship **event streaming** platform (LinkedIn origin, used at Netflix, Uber, Instagram, Amazon scale)—not a simple queue but high-throughput, durable, scalable log.

Model: **Producer → Kafka → Consumer(s)**.

---

## Publish-Subscribe

One event, many consumers:

User watched cricket reel → Analytics counts views; Recommendation boosts cricket; Ads serve cricket sponsors.

Publisher does not know subscribers. **Loose coupling:** if recommendation service dies, analytics and ads continue—**fault isolation**.

---

## Analytics Pipeline

Events aggregated into **data warehouse** (BigQuery, Snowflake, Redshift)—optimized for large scans and reports, not OLTP transactions. Metrics: DAU, MAU, watch time, engagement funnels.

---

## Recommendation Pipeline

```text
Events → Kafka → Feature processing → ML model → ranked feed
```

Goal: increase watch time, retention, revenue—not just store logs.

---

## Advertisement System

Search "laptop" repeatedly → inference user wants laptop → show HP/Dell/MacBook ads instead of random categories. Events are **raw material** for ads, search ranking, and dashboards.

---

## Feedback and Data Gathering Services (Course Context)

Large platforms run separate services: data gathering ingestion, feedback collection, analytics aggregation—each a consumer of event streams, aligning with microservices lesson (Message Service vs Analytics Service in Python exercise).

---

## Netflix Introduction — Next Case Study

Netflix looks like "watch video" but internally solves:

**Recommendation** — what to watch next (events + ML).

**Streaming** — adaptive bitrate delivery.

**Storage** — master copies in object storage.

**CDN** — edge copies near users globally.

**Analytics** — pause, resume, completion rate, watch time as events.

**Live broadcast** — millions simultaneous viewers (thumbnail generation, multiple resolutions, sync challenges)—listed in course syllabus for Case Study 4.

Event tracking architecture underpins Netflix personalization and ops the same way as Instagram—Kafka as buffer and fan-out bus.

---

## IRCTC vs Messaging vs Event Tracking — Comparison Table (Conceptual)

| System | Consistency | Primary bottleneck | Queue role |
|--------|-------------|-------------------|------------|
| IRCTC booking | Immediate | Seat conflicts, 3K writes/sec peak | Optional async for notifications only |
| Messaging | Strong delivery + low latency | 400K writes/sec, ordering | Async sender-shard update |
| Event tracking | Eventual | Ingest volume | **Central**—Kafka before warehouse |
| Typeahead | Eventual counts | 2M reads/sec | Search → queue → batch update |
| Facebook feed | Eventual cache | Fan-out reads | Post → queue → recent cache |

---

## Interview Question — Why Kafka Instead of Direct DB Writes?

Kafka buffers producers from slow consumers, enables **multiple independent consumers** on same event stream, scales horizontally, persists events for replay, and decouples teams. Direct writes would couple Instagram app to analytics uptime and melt OLTP databases under firehose load.

---

## Netflix / Video Platform Preview (Syllabus Session 17)

Full Netflix case study covers thumbnail pipelines, storing multiple resolutions, CDN placement, encoding farms, and live event broadcast to millions—building on CDN and caching hierarchy from earlier lectures. Read [03-caching-fundamentals.md](./03-caching-fundamentals.md) CDN section alongside this file when preparing video streaming designs.

Uber cab booking (Session 18) extends geospatial matching, surge pricing, and driver location streams—same HLD toolkit: estimate scale, choose sharding (city/region), real-time location updates, consistency for ride assignment.

---

## Core Lesson

Choose consistency model and architecture **per feature**, not per company. Same company runs strong consistency on payments, eventual on analytics, and weak on view counts. Event tracking is the canonical **write-heavy, eventual, queue-first** pattern in the course.

# Ticket Booking System (TicketMaster) — HLD Viva Series

**4-part professor-style viva notes** — requirement gathering through Elasticsearch deep dives. Speak 10–15 minutes per part without notes, or read end-to-end for exam revision.

*Based on the uploaded transcript, organized for learning (not video order).*

---

## How to Use

1. **Part 1** — Always start here in interviews: clarify FR/NFR, CAP for booking vs search, entities, APIs.
2. **Part 2** — Draw the first working architecture; explain two-phase booking, Stripe, webhooks.
3. **Part 3** — Expect the hardest cross-questions: Redis lock, TTL, timestamp vs cron vs Redis.
4. **Part 4** — Search optimization, inverted index, failure modes, full revision sheet.

Each part includes professor Q&A, ASCII diagrams, trade-offs, and viva cross-questions.

---

## Parts

| Part | File | Topics |
| ---- | ---- | ------ |
| **1/4** | [01_requirements_api_database.md](./01_requirements_api_database.md) | How to start HLD, functional vs non-functional requirements, CAP in TicketMaster, consistency for booking vs availability for search, read-heavy analysis, traffic spikes (Taylor Swift, IPL), core entities (Event, Ticket, Venue, Performer), API design (GET Event, Search, Reserve, Confirm), REST, JWT, why not UserId in body, 30 viva questions |
| **2/4** | [02_high_level_design_booking_flow.md](./02_high_level_design_booking_flow.md) | Architecture from scratch, API Gateway, Event / Search / Booking services, PostgreSQL, Stripe, two-phase booking, payment webhook, complete request flow, professor cross-questions |
| **3/4** | [03_redis_distributed_lock_scaling.md](./03_redis_distributed_lock_scaling.md) | Why reservation expires, timestamp vs cron vs Redis lock, distributed lock, TTL, horizontal scaling, Redis failure scenarios, production trade-offs, 30+ viva questions |
| **4/4** | [04_elasticsearch_deep_dives.md](./04_elasticsearch_deep_dives.md) | Why SQL LIKE is slow, Elasticsearch, inverted index, search optimization, SQL vs NoSQL, scaling, failure handling, advanced interview questions, complete HLD revision sheet |

---

## Interview Flow (Memorize)

```text
Requirements → Core Entities → API Design → High Level Design → Deep Dive → Trade-offs
```

---

## One-Page Architecture (Final State)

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

![Full system architecture](./images/02-full-system-architecture.svg)

---

## Quick Answers

| Topic | Answer |
| ----- | ------ |
| Booking consistency | Strong — never double-sell a seat |
| Search consistency | Eventual OK — brief lag acceptable |
| Read vs write | Read-heavy (~100:1) |
| Temporary hold | Redis + TTL |
| Permanent booking | PostgreSQL ACID |
| Search at scale | Elasticsearch (not SQL LIKE) |
| Payment | Stripe + webhook (async) |
| Source of truth | PostgreSQL |

---

**Start with:** [Part 1 — Requirements + API + Database Thinking](./01_requirements_api_database.md)

# Ticket Booking System HLD Viva Notes (Part 2/4)

*High-Level Design + Booking Flow*

*Based on the uploaded transcript.*

---

| Part | Topics |
|------|--------|
| [Part 1](./01_requirements_api_database.md) | Requirements, APIs, entities, CAP, read-heavy analysis |
| **Part 2 (this file)** | Architecture, API Gateway, microservices, booking flow, Stripe, webhooks |
| [Part 3](./03_redis_distributed_lock_scaling.md) | Redis lock, TTL, reservation expiry, scaling |
| [Part 4](./04_elasticsearch_deep_dives.md) | Elasticsearch, inverted index, final revision |

---

# Q1. Now that we have APIs, what is the next step?

After requirements and APIs, we build the **High-Level Design (HLD).** The goal is **not** to optimize everything immediately — first build a working system, then optimize it. Many students start with Redis, Kafka, or Elasticsearch — **wrong.** The professor wants to see if you can first build a system that works.

## Initial Architecture

```text
                Client
                   │
                   ▼
             API Gateway
      ┌────────┼─────────┐
      ▼        ▼         ▼
 Event      Search    Booking
 Service     Service    Service
      │        │         │
      └────────┼─────────┘
               ▼
          PostgreSQL
```

This satisfies all functional requirements. Later we'll optimize.

---

### Professor's Cross-Question

**Why one database initially?**

**Answer:** Simplicity. Prove correctness first. Split read replicas, Redis, Elasticsearch only when NFRs or scale force it — Parts 3 and 4.

---

# Q2. Why Microservices?

### Professor

Why didn't you create one Spring Boot application?

### Answer

Because each functionality has different responsibilities. Instead of one `TicketService` doing everything, divide responsibilities: **Event Service** is responsible for viewing and CRUD-ing events; **Search Service** is responsible for searching events; **Booking Service** is responsible for reserving and confirming tickets.

---

### Professor

Why is this better?

### Answer

Each service can scale independently, deploy independently, fail independently, and be maintained by separate teams. Suppose Search receives 2 million requests while Booking receives only 50 thousand — now only Search Service needs scaling, not the entire application.

---

### Professor's Cross-Question

**When would you NOT use microservices?**

**Answer:** Very small MVP, tiny team, low traffic — a modular monolith is fine. Microservices add operational cost (deploy, monitor, network). Interview: "I'd start monolith or few services; split when scale or team boundaries demand it."

---

### Professor's Cross-Question

**How do services communicate?**

**Answer:** Sync HTTP/REST through gateway for user-facing paths; async (Kafka) optional for event indexing or notifications — not required for initial HLD.

---

# Q3. Why API Gateway?

Architecture: `Client → API Gateway → Microservices`.

### Professor

Why not call `Client → Booking Service` directly?

### Answer

Imagine 20 microservices — the client would have to know every IP, every port, every URL. Impossible. The API Gateway acts as a **receptionist**. Real-life example — a hospital: the patient enters, reception asks "Cardiology? Orthopedics? ENT?" — the patient doesn't know which room to go to, reception sends him. The API Gateway works exactly like that.

**Responsibilities:**

1. **Routing** — `/search → Search Service`, `/events → Event Service`, `/booking → Booking Service`.
2. **Authentication** — JWT validation. User identity is checked once; no need for every service to repeat authentication.
3. **Rate Limiting** — suppose an attacker sends 50,000 requests/sec; the gateway blocks them, and services remain safe.

---

### Professor

Can we remove the API Gateway?

### Answer

Yes, for very small systems. But once microservices grow, the Gateway becomes almost necessary.

---

### Professor's Cross-Question

**Gateway vs Load Balancer?**

**Answer:** Load balancer distributes traffic to identical app instances. API Gateway adds **routing by path**, auth, rate limits, SSL termination. Often both: LB → Gateway → services, or combined (AWS ALB + path rules).

---

# Q4. Event Service

### Professor

What does Event Service do?

### Answer

It provides event information. Flow: `Client → GET /events/{id} → API Gateway → Event Service → Database → Return Event`. The data that comes back is Event, Venue, Performer, and Available Tickets — everything required to render the event page.

---

### Professor

Why available tickets?

### Answer

Because the frontend has to show the seat map.

**Database Schema** — Event: `eventId`, `venueId`, `performerId`, `name`, `description`. Venue: `venueId`, `location`, `seatMap`. Performer: `performerId`, `name`. Ticket: `ticketId`, `seat`, `price`, `status`, `eventId`.

Relationship: `Venue → Event → Ticket ← Performer`.

---

### Professor

Why does Ticket have `eventId`?

### Answer

One event has many tickets — a simple one-to-many relationship.

---

### Professor's Cross-Question

**How does Event Service compute available tickets initially?**

**Answer:** Query tickets where `status = AVAILABLE` for that eventId. After Part 3, also exclude seats locked in Redis.

---

# Q5. Search Service

Flow: `Client → Search API → Search Service → PostgreSQL`. Initially, Search executes a plain SQL query:

```sql
SELECT *
FROM Event
WHERE name LIKE '%Taylor%';
```

### Professor

Will this work?

### Answer

Yes.

### Professor

Should we deploy this?

### Answer

No — because `LIKE` causes a full table scan. Suppose there are 20 million events; the database checks every row. Very slow.

---

### Professor

Then why use it initially?

### Answer

Because High-Level Design first builds a working system; optimization comes later. This is an important interview point — never optimize before correctness.

---

### Professor's Cross-Question

**Could Event and Search share one service?**

**Answer:** Yes at small scale. Split when search load and indexing strategy diverge from CRUD event reads — Part 4 adds Elasticsearch to Search only.

---

# Q6. Booking Service

This is the most important service. Flow: `Client → Reserve Seat → Booking Service`, and later `Payment → Booking Service → Confirm Booking`.

### Professor

Can booking happen directly?

### Answer

No. Booking happens in **two phases**.

**Phase 1 — Reserve Seat:** the user clicks Seat A10 → Reserve. The seat becomes temporarily unavailable.

**Phase 2 — Payment:** via Card, UPI, or NetBanking. Once payment succeeds, the ticket becomes permanently booked.

---

### Professor

Why reserve first?

### Answer

Imagine there's no reservation step and two users, Rahul and Aman, both try to pay for Seat A10 simultaneously — chaos. Reservation prevents this.

**Booking Flow:** `Choose Seat → Reserve Seat → Go to Payment → Payment Success → Booked`.

---

### Professor

Why not simply `Choose Seat → Pay → Book`?

### Answer

Because payment takes time. During payment, another user may purchase the same seat. Reservation blocks others from doing so.

---

# Q7. Reservation State

The Ticket contains a `status` field. Initially `AVAILABLE`; after reserve, `RESERVED`; after payment, `BOOKED`. Simple state machine: `AVAILABLE → RESERVED → BOOKED`.

**Note:** Part 3 revises where `RESERVED` actually lives — it's held in Redis, not written into PostgreSQL. The DB itself only ever transitions `AVAILABLE → BOOKED`. The full picture:

![Ticket status state machine](./images/04-ticket-state-machine.svg)

---

### Professor

Can BOOKED become AVAILABLE?

### Answer

Normally no — unless Refund, Cancellation, or Admin Override, which are outside scope.

---

### Professor's Cross-Question

**Invalid transitions?**

**Answer:** AVAILABLE → BOOKED without reserve is risky under concurrency; prefer AVAILABLE → RESERVED → BOOKED. Part 3 moves RESERVED to Redis; DB may stay AVAILABLE until BOOKED.

---

# Q8. Payment Processing

### Professor

Does Booking Service process payment?

### Answer

No — never store card details yourself. Use Stripe, Razorpay, PayPal, etc. Flow: `Booking Service → Stripe → Bank → Stripe → Booking Service`.

---

### Professor

Why?

### Answer

Because payment systems require PCI Compliance, Fraud Detection, Card Security, and Encryption — very difficult to build yourself. Third-party providers already solve these problems.

---

### Professor's Cross-Question

**What is PCI DSS?**

**Answer:** Payment Card Industry Data Security Standard — rules for handling card data. Using Stripe Checkout / tokenization keeps sensitive data off your servers.

---

# Q9. Why does Stripe use a Webhook?

### Professor

Stripe already received the payment — why doesn't it simply return success?

### Answer

Payment is **asynchronous**. Flow: `Booking Service → Stripe → Bank → Card Network → Bank → Stripe`. This may take 2–10 seconds, sometimes longer. The Booking Service cannot keep waiting.

Instead, the Booking Service registers a webhook URL, e.g. `POST /webhook/payment`. Stripe later calls it with "Payment Successful" or "Payment Failed."

---

### Professor

What is a Webhook?

### Answer

A **server-to-server callback**. Instead of continuously asking "Payment done? Payment done? Payment done?", Stripe informs us automatically.

---

### Professor's Cross-Question

**How do you secure webhooks?**

**Answer:** Verify Stripe signature header, use idempotency keys, process duplicate webhook deliveries safely.

---

### Professor's Cross-Question

**Why not long-poll Stripe from the client?**

**Answer:** Client can close; booking state is server-owned. Webhook updates server; client polls your API or uses WebSocket for UI refresh.

---

# Q10. Booking Success Flow

`User → Reserve Seat → Booking Service → Seat Reserved → Payment Page → Stripe → Payment Success → Webhook → Booking Service → Database → Status = BOOKED → Email Confirmation`.

**Same flow as a sequence diagram** — shows exactly which calls are synchronous (reserve, checkout redirect) versus asynchronous (payment processing, webhook callback):

![Booking + Stripe webhook sequence](./images/03-booking-stripe-webhook-sequence.svg)

---

### Professor

Where is userId stored?

### Answer

After successful payment, the Ticket row becomes `ticketId`, `seat`, `price`, `status=BOOKED`, `userId`. Now ownership is established.

---

### Professor's Cross-Question

**What if webhook arrives before client returns from Stripe?**

**Answer:** Server is source of truth. UI refreshes booking status from GET booking API; webhook already marked BOOKED.

---

# Q11. Why ACID Matters Here

### Professor

Suppose two users click Confirm at exactly the same time — what happens?

### Answer

A database transaction ensures only one succeeds. Example: Rahul and Aman both try to confirm Seat A5 — the transaction locks the row, the first transaction commits, the second fails. No double booking.

---

### Professor

Can Redis alone guarantee this?

### Answer

No. Redis helps with reservation; final ownership is guaranteed by the database transaction.

---

### Professor's Cross-Question

**Sample confirm transaction logic?**

**Answer:** `BEGIN; SELECT ... FOR UPDATE WHERE ticketId=? AND status=AVAILABLE; UPDATE status=BOOKED, userId=?; COMMIT;` — second txn blocks or fails.

---

# Complete Request Flows (Summary)

**View Event:** `User → Gateway → Event Service → PostgreSQL → Response`.

**Search (initial):** `User → Gateway → Search Service → PostgreSQL (LIKE) → Response`.

**Reserve + Pay + Confirm:** `User → Gateway → Booking Service → (Redis in Part 3) → Stripe → Webhook → DB txn → BOOKED`.

---

# Professor's Cross-Questions (Part 2)

1. **Next step after APIs?** → High-level design
2. **Why microservices?** → Independent scale/deploy/fail
3. **Why API Gateway?** → Routing, auth, rate limit
4. **Event Service role?** → Event details + seat availability for UI
5. **Search initially?** → SQL LIKE on PostgreSQL
6. **Problem with LIKE?** → Full table scan
7. **Why two-phase booking?** → Payment is slow; prevent double pay
8. **Ticket states?** → AVAILABLE → RESERVED → BOOKED
9. **Who processes payment?** → Stripe (not your DB)
10. **Why webhook?** → Async payment completion
11. **Where userId stored?** → On ticket at BOOKED
12. **Redis enough for final book?** → No — DB ACID
13. **Monolith OK?** → Yes at small scale
14. **Gateway vs LB?** → Gateway routes + auth; LB distributes
15. **PCI?** → Use payment provider; don't store raw cards

---

# Quick Viva Revision

| Question | Answer |
| -------- | ------ |
| Why microservices? | Independent scaling & deployment |
| Why API Gateway? | Routing, Authentication, Rate Limiting |
| Event Service? | Returns event details |
| Search Service? | Searches events |
| Booking Service? | Reservation & confirmation |
| Initial search uses? | SQL LIKE |
| Problem with LIKE? | Full table scan |
| Optimization later? | Elasticsearch |
| Why reserve seat? | Prevent simultaneous booking |
| Booking phases? | Reserve → Payment → Confirm |
| Ticket states? | AVAILABLE → RESERVED → BOOKED |
| Payment handled by? | Stripe/Razorpay |
| Why webhook? | Asynchronous callback |
| Why ACID? | Prevent double booking |
| Who owns ticket finally? | User after successful DB transaction |

---

**Next:** [Part 3 — Redis Distributed Lock + Reservation + Scaling](./03_redis_distributed_lock_scaling.md) — the most interview-heavy section: TTL, distributed lock, cron vs Redis, failure scenarios, and production trade-offs.

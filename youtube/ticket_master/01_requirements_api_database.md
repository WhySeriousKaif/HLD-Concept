# Ticket Booking System HLD Viva Notes (Part 1/4)

*Requirement Gathering + API Design + Database Thinking*

*Based on the uploaded transcript.*

---

## Series Overview

This is a **4-part viva series** taught like an HLD professor would: questions first, then explanations from beginner to advanced, including cross-questions and trade-offs. Explanations are based on the transcript but organized for learning rather than following the video's order.

| Part | Topics |
|------|--------|
| **Part 1 (this file)** | How to start any HLD interview, functional vs non-functional requirements, CAP theorem in TicketMaster, consistency for booking vs availability for search, read-heavy vs write-heavy analysis, traffic spikes, core entities, API design |
| [Part 2](./02_high_level_design_booking_flow.md) | High-level design, microservices, API Gateway, booking flow, Stripe, webhooks |
| [Part 3](./03_redis_distributed_lock_scaling.md) | Redis distributed lock, reservation expiry, TTL, horizontal scaling |
| [Part 4](./04_elasticsearch_deep_dives.md) | Elasticsearch, inverted index, SQL vs NoSQL, final revision |

---

# Q1. How do you start any HLD interview?

Most students immediately start drawing boxes — **wrong approach.** A good HLD interview always follows this order: **Requirements → Core Entities → API Design → High-Level Design → Deep Dive → Trade-offs.** If you skip requirements, you may design the wrong system.

---

### Professor's Cross-Question

**Why can't we start with the diagram?**

**Answer:** Because without requirements, you don't know what to draw. You might add Kafka for a system that needs strong synchronous consistency, or skip caching for a read-heavy search workload. Requirements define scope; entities and APIs define structure; only then does the architecture make sense.

---

### Professor's Cross-Question

**What is the first sentence you should say in an interview?**

**Answer:** Restate the problem in one line — e.g., "I'll design a ticket booking system like TicketMaster where users can search events, view details, and book tickets." Then ask clarifying questions before drawing anything.

---

# Q2. What are Functional Requirements?

These describe **what the system should do.** For TicketMaster: (1) Search Events, (2) View Event Details, (3) Book Ticket. These are enough.

---

### Professor's Cross-Question

**Why didn't you include Login, Admin Panel, Reviews, Payment History?**

**Answer:** Because they are not core functionalities. System design interviews always focus on the **minimum features needed** to build the system. Everything else is considered **out of scope** unless the interviewer asks.

---

### Professor's Cross-Question

**Should we mention payment in functional requirements?**

**Answer:** Booking implicitly includes payment, but you typically describe it as "Book Ticket" (reserve + confirm). Payment integration (Stripe) is often discussed in the high-level design or deep dive, not as a separate FR unless the interviewer focuses on payments.

---

### Professor's Cross-Question

**Can functional requirements change during the interview?**

**Answer:** Yes. If the interviewer says "also add waitlist," you add it. Start with MVP; expand only when asked. Never over-engineer upfront.

---

# Q3. What are Non-Functional Requirements?

These describe **how well the system should work**, not what it does. Examples: Scalability, Availability, Consistency, Reliability, Low Latency, Fault Tolerance.

---

### Professor's Cross-Question

**Can I simply write "Scalability, Availability, Reliability"?**

**Answer:** No — that is too generic. Instead explain **why** each matters. Example: instead of writing "Scalability," write "System should handle traffic spikes during popular events." Now it becomes meaningful.

---

### Professor's Cross-Question

**Give three non-functional requirements specific to TicketMaster.**

**Answer:**

1. **Scalability** — Handle 10M concurrent users during Taylor Swift ticket drops without crashing.
2. **Consistency** — Never sell the same seat to two users (strong consistency for booking).
3. **Low latency for search** — Search results within ~200ms even under load (availability over perfect consistency for search).

---

### Professor's Cross-Question

**What is the difference between reliability and availability?**

**Answer:** **Availability** means the system is up and responding (uptime). **Reliability** means it behaves correctly over time (no data corruption, no lost bookings). A system can be available but unreliable (returns wrong seat counts).

---

# Q4. Which is more important — Availability or Consistency?

This is CAP theorem thinking. Suppose two users try booking Seat A1 (`Rahul → Seat A1 ← Aman`) — if the system prioritizes Availability, both users might book the seat. Impossible. So booking requires **Strong Consistency**: only one booking succeeds.

---

### Professor

**Does that mean the whole system prefers consistency?**

### Answer

No. Different services have different priorities. **Booking Service** → Consistency. **Search Service** → Availability. Example: suppose a concert is added — search showing it after 2–3 seconds is acceptable, but selling one seat to two people is never acceptable.

---

### Professor's Cross-Question

**What does CAP stand for?**

**Answer:** **C**onsistency, **A**vailability, **P**artition tolerance. In a network partition, you must choose between consistency and availability. Ticket booking chooses consistency for the booking path; search can tolerate eventual consistency.

---

### Professor's Cross-Question

**Is TicketMaster CP or AP?**

**Answer:** The **whole system is neither purely CP nor AP**. Booking microservice behaves **CP** (consistency over availability during conflicts). Search microservice behaves more **AP** (availability; stale results briefly OK). Mature answer: different subsystems, different CAP trade-offs.

---

# Q5. Can Availability and Consistency coexist?

Yes. Different microservices can prioritize different properties — e.g., Search Service → High Availability, Booking Service → Strong Consistency. This is a much stronger answer than simply saying "System follows CP."

---

### Professor's Cross-Question

**Why is this a better interview answer than picking CP or AP for the entire system?**

**Answer:** Real production systems are polyglot in consistency models. Interviewers want to see you map requirements to components, not recite one label for everything.

---

# Q6. Is TicketMaster Read Heavy or Write Heavy?

### Professor

Is this application read-heavy?

### Answer

Yes — much more reading happens than booking. Example: of 100 users, 90 search, 70 open the event, 5 reserve, and only 2 purchase. Most requests are Search and View Event; only a few become bookings. So reads vastly outnumber writes — approximately **100:1** or even higher.

---

### Professor

**Why is this important?**

Because architecture changes. Read-heavy systems benefit from Cache, Read Replicas, Elasticsearch, and a CDN. Write-heavy systems focus on Kafka, Batch Writing, and a WAL.

---

### Professor's Cross-Question

**How do you estimate read/write ratio in an interview?**

**Answer:** Use funnel math. If 100 users search, 70 view event, 5 reserve, 2 buy → reads dominate. State assumptions aloud: "I'll assume 50:1 to 100:1 read-to-write; I'll validate with the interviewer."

---

### Professor's Cross-Question

**Does read-heavy mean we ignore write optimization?**

**Answer:** No. Writes are fewer but **critical** — booking writes must be correct (ACID). Optimize reads for scale; optimize writes for correctness.

---

# Q7. What kind of traffic does TicketMaster receive?

### Professor

Is traffic constant?

### Answer

No — traffic is bursty. A normal day sees 10,000 users; a Taylor Swift ticket release brings 10 million users. IPL Final, World Cup, and Coldplay Concert all show the same behavior. The system must survive sudden traffic spikes.

---

### Professor

How do we design for this?

### Answer

Horizontal Scaling, Load Balancer, Caching, Queue, Rate Limiting, Auto Scaling.

---

### Professor's Cross-Question

**Why is rate limiting important at the gateway during a drop?**

**Answer:** Protects backend from abuse and bots; ensures fair access; prevents one client from starving others. Often combined with virtual waiting room / queue for mega-events.

---

### Professor's Cross-Question

**What is a thundering herd problem in this context?**

**Answer:** Millions of users hit search/booking at once when tickets go live. Without caching, queues, and scale-out, databases and app servers get overwhelmed simultaneously. Mitigate with pre-warming cache, CDN for static assets, and autoscaling policies.

---

# Q8. What are Core Entities?

Core entities are the important objects stored inside the database. For TicketMaster: **Event, Venue, Performer, Ticket.**

**Event** contains: `eventId`, `title`, `description`, `date`, `venueId`, `performerId`.

**Venue** contains: `venueId`, `name`, `address`, `seatMap`.

**Performer** contains: `performerId`, `name`.

**Ticket** contains: `ticketId`, `seatNo`, `price`, `status`, `eventId`, `userId`.

---

### Professor

Why separate Event and Venue? Why not put everything together?

### Answer

Because one venue hosts many events, and one event happens at one venue. This avoids duplicate data.

---

### Professor

Why separate Performer?

### Answer

Because Taylor Swift performs in many events. Instead of repeating "Taylor Swift" thousands of times, we store a `performerId`.

---

## Entity Relationship

`Venue → hosts → Event → contains → Tickets ← performed by ← Performer`.

**Same relationships with fields, keys, and cardinality** (canonical entity reference — Part 2 uses shorthand field names like `seat`/`location`/`name` for the same columns):

![TicketMaster entity-relationship diagram](./images/01-er-diagram.svg)

---

### Professor's Cross-Question

**Why is seatMap on Venue and not Event?**

**Answer:** The physical layout (rows, sections) belongs to the venue. An event at that venue uses the same map; only ticket availability changes per event. Avoids duplicating layout for every concert at the same stadium.

---

### Professor's Cross-Question

**When is userId set on Ticket?**

**Answer:** After successful payment/confirmation — not at reserve time (user identity comes from auth token; permanent ownership is written when status becomes BOOKED). Covered in Part 2.

---

### Professor's Cross-Question

**Should we model User as a core entity?**

**Answer:** For MVP booking flow, often **out of scope** — assume auth exists. If asked, User has userId, email, etc.; Ticket references userId after booking.

---

# Q9. Why SQL Database?

### Professor

Why PostgreSQL?

### Answer

Because booking requires ACID Transactions, Relationships, and Strong Consistency — SQL databases naturally support these.

---

### Professor

Can MongoDB also work?

### Answer

Yes — modern NoSQL databases support many transactional features. The important thing is not SQL vs NoSQL, but **what properties does the database provide?** This is the more mature answer.

---

### Professor's Cross-Question

**What does ACID mean in the booking context?**

**Answer:** **Atomicity** — reserve+pay+confirm either all succeed or roll back. **Consistency** — no two BOOKED rows for same seat. **Isolation** — concurrent confirms don't double-book. **Durability** — once BOOKED, survives crash.

---

### Professor's Cross-Question

**Why not Elasticsearch as primary DB?**

**Answer:** Search engines optimize reads and full-text search; they are eventually consistent. Booking needs transactional guarantees — PostgreSQL (or similar) as source of truth. Part 4 expands on this.

---

# Q10. APIs

The APIs come directly from the functional requirements.

**Search Event**

```http
GET /search
```

Query parameters: `keyword`, `location`, `category`, `date`. Returns: `List<Event>`.

**Professor:** Why GET? **Answer:** Because GET retrieves data — it doesn't modify anything.

---

### Professor's Cross-Question

**Should search be POST with a JSON body?**

**Answer:** GET is standard for idempotent reads with query params. POST search is acceptable for very complex filters, but GET + query params is simpler and cache-friendly for most interviews.

---

**View Event**

```http
GET /events/{eventId}
```

Returns: Event Details, Venue, Performer, Available Tickets.

**Professor:** Why return available tickets? **Answer:** Because the frontend has to display the seat map.

---

### Professor's Cross-Question

**Is returning all tickets scalable for a 80,000-seat stadium?**

**Answer:** For HLD, yes at MVP. Deep dive: paginate by section, or return seat map layout + availability bitmap; cache aggressively. Mention trade-off if asked.

---

**Reserve Ticket**

```http
POST /booking/reserve
```

Input: `ticketId`. Output: "Reservation Successful."

**Professor:** Why POST? **Answer:** Because reservation changes server state.

---

**Confirm Booking**

```http
POST /booking/confirm
```

Input: `ticketId`, Payment Details. Output: "Booking Confirmed."

---

### Professor's Cross-Question

**Why REST and not GraphQL?**

**Answer:** REST maps cleanly to three FRs (search, get event, book). GraphQL is fine but REST is easier to explain in 45 minutes. Pick REST unless interviewer prefers GraphQL.

---

# Q11. Why Two APIs?

### Professor

Why not handle "Book Ticket" in one API?

### Answer

Booking is a **two-phase process**: Choose Seat → Reserve Seat → Go to Payment → Payment Success → Booking Confirmed. If payment fails, the seat becomes available again — one API cannot handle this cleanly.

---

### Professor's Cross-Question

**What is this pattern called?**

**Answer:** Two-phase booking (reserve then confirm). Similar in spirit to 2PC conceptually, though payment is async via webhook — Part 2.

---

### Professor's Cross-Question

**What if user abandons after reserve?**

**Answer:** Reservation expires (e.g., 10 minutes) — Part 3 covers Redis TTL vs cron vs timestamp.

---

# Q12. Why not send UserId in Request Body?

Wrong:

```json
{
  "userId": 7,
  "ticketId": 55
}
```

Anyone can modify `userId` using Postman — a huge security risk.

Correct: user identity comes from a JWT or session token inside HTTP headers. The backend extracts the authenticated user automatically.

---

### Professor

Why?

### Answer

Because headers contain authentication information that is verified by the server, while request bodies can be modified by a client.

---

### Professor's Cross-Question

**Why JWT specifically?**

**Answer:** Stateless auth — API Gateway validates signature, extracts `sub`/userId, forwards to services. No server-side session store required at gateway (sessions still valid alternative). JWT is common in microservices.

---

### Professor's Cross-Question

**Where is JWT validated — Gateway or each service?**

**Answer:** Typically **API Gateway** once; services trust internal network or receive forwarded identity headers. Reduces duplicate auth logic.

---

### Professor's Cross-Question

**Can ticketId alone be guessed and reserved by another user?**

**Answer:** Reserve must check auth + availability. ticketId in body is OK if user is authenticated; securing **identity** matters more than hiding ticketId. Rate limit and auth prevent abuse.

---

# Extended Viva Cross-Questions (Part 1)

1. **First step in HLD?** → Requirements
2. **Functional vs non-functional?** → What vs how well
3. **MVP FRs for TicketMaster?** → Search, view event, book
4. **Why not admin panel in scope?** → Not core unless asked
5. **Booking: consistency or availability?** → Strong consistency
6. **Search: consistency or availability?** → High availability / eventual OK
7. **Whole system CP or AP?** → Different services, different choices
8. **Read-heavy or write-heavy?** → Read-heavy (~100:1)
9. **Why read-heavy matters?** → Cache, replicas, Elasticsearch
10. **Traffic pattern?** → Bursty (concert drops)
11. **Core entities?** → Event, Venue, Performer, Ticket
12. **Why normalize Venue?** → One venue, many events
13. **Why normalize Performer?** → Avoid duplicate names
14. **Why SQL/PostgreSQL?** → ACID, relationships, consistency
15. **MongoDB possible?** → Yes if transactions/consistency guaranteed
16. **Search API verb?** → GET
17. **Reserve/confirm verb?** → POST (state change)
18. **Why two booking APIs?** → Two-phase: reserve then pay/confirm
19. **Why not userId in body?** → Client can tamper
20. **Why JWT?** → Verified auth in header
21. **Payment in FR list?** → Implicit in book flow
22. **NFR example for spikes?** → Scale to millions on drop day
23. **Thundering herd?** → Spike at go-live; cache + scale + queue
24. **userId on ticket when?** → After confirm/book
25. **REST vs GraphQL?** → REST fine for interview clarity
26. **GET search cacheable?** → Yes (CDN/gateway cache with TTL)
27. **CAP during partition for booking?** → Prefer consistency (reject or queue)
28. **Reliability vs availability?** → Correctness over uptime alone
29. **Seat map on venue?** → Physical layout reused
30. **Source of truth for seats?** → PostgreSQL (not search index)

---

# Quick Viva Revision

| Question | Answer |
| -------- | ------ |
| First step in HLD? | Requirements |
| Functional Requirements? | Features of system |
| Non-functional? | Quality attributes |
| Booking priority? | Strong Consistency |
| Search priority? | High Availability |
| Read vs Write? | Read-heavy |
| Traffic? | Bursty |
| Main Entities? | Event, Venue, Performer, Ticket |
| Why SQL? | ACID + Consistency |
| Search API? | GET |
| Reserve API? | POST |
| Confirm API? | POST |
| Why two APIs? | Two-phase booking |
| Why JWT? | Secure authentication |
| Why not UserId in body? | Can be tampered with |

---

**Next:** [Part 2 — High-Level Design + Booking Flow](./02_high_level_design_booking_flow.md) — API Gateway, microservices, PostgreSQL, Stripe integration, webhooks, and the complete request flow.

# Microservices, API Design, and Inter-Service Communication

## Why the Lecture Moves from IRCTC to Amazon

IRCTC teaches booking consistency; the broader lesson is **how to split a large system into services**. Amazon-like e-commerce demonstrates that login, search, cart, payment, delivery, returns, and support are different problems with different databases and scaling needs—forcing the monolith vs microservices discussion.

---

## E-Commerce Feature Surface

Users authenticate, search, filter, view products, manage cart and wishlist, pay, track orders, review, see recommendations, receive delivery updates, contact support, and return items. One app to the user; many subsystems internally.

---

## Why One Giant Program Breaks Down

Monolith: all features in one codebase, one deployment, often one database. Fine for startups—easy develop, debug, deploy; cartService.getItems() is a local call.

At Amazon scale: search may see millions of requests per minute while customer support sees hundreds—monolith scales **everything together**, wasting resources. Search needs inverted indexes and low-latency lookup; payment needs ACID and strong consistency—one DB cannot optimize both.

---

## Inverted Index and Search Service

Product: "Black Half Sleeve Polo T-Shirt, Cotton." Users search "black", "cotton", "polo", "t-shirt", or combinations. Scanning 100M products with SQL each time fails.

**Inverted index** stores word → list of product IDs (Black → [100,124,…], T-shirt → [100,171,…]). Query "Black T-shirt" intersects lists—fast.

**Elasticsearch / Solr** (Lucene inside) implement this; search teams run a **separate Search Service** with Elasticsearch—not shared with payment DB. Only search needs this engine—microservice boundary natural.

---

## Monolith Architecture

Auth, search, cart, payment in one app, one deploy, usually one DB. Advantages: simplicity, local calls, easy debugging. Disadvantages at scale: coupled scaling, coupled failures, one technology stack forced on all domains.

---

## Microservices Architecture

Separate services: Auth, Search, Cart, Payment, etc.—each with own DB, cache, deployment, team. Scale search to 100 servers and support to 2 independently. Search adds Elasticsearch without touching payment. Payment deploys without redeploying search.

Costs: network failures, latency, distributed debugging, consistency across services. **Startups should start monolith**; adopt microservices when team size, traffic, and feature complexity justify operational cost—important industry lesson from lecture.

---

## API Gateway

Users cannot know Search vs Payment IP addresses. **API Gateway** (often Nginx) is single public entry: client → gateway → routes to Auth, Search, Payment. Gateway handles routing, sometimes auth, rate limiting, SSL termination.

---

## Sync vs Async Communication

**Synchronous (REST, RPC):** caller waits—like phone call. Simple mental model; cascading latency and failure if dependency slow.

**Asynchronous (message queues — Kafka, RabbitMQ):** caller publishes event and continues—like WhatsApp message. Decouples peak loads; lecture defers deep queue study but introduces for analytics and event pipelines.

Search needing product data from Inventory: sync HTTP/RPC call vs async event replication—trade latency vs coupling.

---

## REST Serialization Cost and gRPC

Objects cannot cross network as Java/Python objects—they serialize to JSON (REST), deserialize on other side—CPU and bandwidth cost at millions of calls.

**RPC** exposes remote calls like local functions (userService.getUser()).

**gRPC (Google):** Protocol Buffers binary serialization instead of JSON—smaller, faster CPU—**Google Remote Procedure Call**. Diagram flow: User Object → JSON (REST) vs compact protobuf (gRPC)—optimization for inter-service performance at scale.

**Quiz pattern — when to use what:**
| Traffic | Choice | Why |
|---------|--------|-----|
| Internal microservices (high volume, structured) | **gRPC + Protobuf** | Binary, fast, strict schema, codegen stubs |
| External/public APIs | **REST + JSON** | Universal, human-readable, browser-friendly |
| Async events / decoupling | **Kafka / message queue** | Not for sync request-response |
| Static assets to users | **CDN** | Not service-to-service communication |

---

## Connection to Messaging Case Study (Session 6 Overlap)

Building microservices in Python for Message Service and Analytics Service; HTTP and RPC between them; image upload in messages—same decomposition ideas: separate persistence, separate scaling, gateway for clients, async for analytics events.

---

## Interview Usage

When asked "monolith or microservices?" — answer with scale and team context: MVP/monolith first; split by **different scaling characteristics**, **different data models** (Elasticsearch vs relational payment), and **fault isolation**. Draw API gateway. Mention sync for user-facing critical path, async for analytics and notifications. Mention gRPC/protobuf when interviewer asks how big companies optimize internal traffic.

Not every HLD answer needs microservices—IRCTC booking can be modular services (search, availability, booking) without full Netflix-scale decomposition on day one.

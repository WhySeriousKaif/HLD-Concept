# Lecture 2 — Load Balancing and Consistent Hashing

## From One Server to Many — The Delicious Problem Revisited

The Delicious bookmarking example showed that vertical scaling only delays storage exhaustion. Horizontal scaling spreads data across machines but breaks the simple model where DNS points to one IP. If multiple server IPs are registered in DNS, a user might write on Server 1 and read from Server 2 where no data exists. Requests cannot be sent randomly; the same user's requests must consistently reach the same server (or the system must know where data lives).

The standard pattern becomes: Client → DNS → Load Balancer → Application Servers. DNS stores only the load balancer's IP. The load balancer receives each request, picks the correct backend, forwards the request, and returns the response. Google's ping results often show load balancer IPs, not individual app server IPs.

Two core responsibilities of the load balancer are uniform load distribution (no server overloaded while others idle) and consistent routing (the same user always reaches the same server when state is stored per server).

---

## Failed Approaches Before Consistent Hashing

**Random distribution with a HashMap** assigns new users to random servers and stores userId → server in a map. That works with one load balancer but fails with multiple load balancers: LB1 and LB2 would have different maps unless every update is synchronized across all LBs, causing heavy network traffic, consistency problems, and latency. Load balancers should be stateless—they must compute the same routing decision independently.

**A single load balancer** creates a single point of failure: if it crashes, the entire system is unavailable. The fix is multiple load balancers behind DNS, all running the same stateless routing algorithm.

**Geographical partitioning** routes India to Server A, USA to Server B, etc. Load is uneven because countries have different user counts. Worse, a user who created an account in the UK and travels to the USA gets routed to a different server and cannot find their data. This approach fails for mobile, global users.

**Range-based partitioning** maps user ID ranges to servers (1–1000 → A, 1001–2000 → B). Routing is simple but early users are often the most active, so old shards become hot while new shards stay idle. Any predictable pattern destroys uniform load.

**Mod-based hashing** uses server = userId % k. It needs no extra storage, works on stateless LBs, distributes roughly uniformly, and always maps the same user to the same server—until k changes. Adding a fifth server changes userId % 5 instead of % 4, so User 10 moves from Server 2 to Server 0 while data remains on Server 2, causing 404s and forcing massive redistribution and downtime. The routing algorithm must not depend directly on server count in a way that remaps almost everyone when count changes.

---

## Consistent Hashing — Core Idea

Consistent hashing maps both servers and users into a large hash range (conceptually 0 to 10^18). Each server ID is hashed to a value on a ring; user IDs are hashed the same way. A user is assigned to the first server encountered when moving clockwise on the ring from the user's hash. Lookup can use binary search in O(log n) time.

The hash ring visualization places each server on a circle; users hash onto the same circle and attach to the next server clockwise. Routing is deterministic without embedding the total server count in a modulo formula.

When servers are added or removed, only keys near that server on the ring move—not the entire keyspace. That minimizes data migration compared to mod hashing.

---

## Virtual Nodes and Cascading Failure

If one physical server fails, all its traffic jumps to the next server on the ring. That neighbor may overload and fail too, causing a cascading failure across the cluster.

Virtual nodes solve this by placing each physical server at multiple positions on the ring (Server A, Server A', Server A'', etc.) using the same hash function with different salts. When a server fails, its load spreads across many neighbors (20% here, 30% there) instead of 100% on one machine. Adding a server also pulls load from many peers rather than one, improving balance.

**Important limitation:** virtual nodes improve balance but do **not** guarantee equal traffic per node. Consistent hashing distributes **keys** approximately evenly; **hot keys** (e.g. a viral prefix like `"iphone"` with 10M requests vs `"banana"` with 10) can still overload one node. That is a separate hot-key problem (replication, local cache, key splitting) — not solved by the ring alone.

Production systems often use dozens of virtual nodes per physical server (commonly cited ranges like 32–64) for better load balancing, easier scaling, minimal migration, and fault tolerance. Cassandra and similar distributed databases rely heavily on consistent hashing.

**Typeahead connection:** in a Redis cluster, consistent hashing maps each **prefix** (`"why"`) to one cache node. Reads do **not** fan out to all shards when the sharding key is the prefix. Goal: one hash lookup → one node.

---

## Health Checks and Separating App from Database

Load balancers must know which servers are alive. **Health check (pull)**: the LB periodically asks servers if they are up; consecutive failures remove a server from the ring. **Heartbeat (push)**: servers push status to LBs. Health checks are often preferred because servers only respond when asked and need not know about every LB—preserving single responsibility.

In realistic architectures, application servers and database servers are separated:

Client → Load Balancer → Application Servers → Database Load Balancer → Database Servers

Application servers become stateless; they do not store user data permanently. Any app server can handle any request, so the app-layer load balancer can use round robin or similar lightweight algorithms. The database layer still holds state and needs consistent hashing for partitioning and routing. App and DB layers scale independently: more traffic adds app servers; more storage adds DB shards.

---

## Interview Takeaways

When asked how to route users to shards, explain why random maps, geography, and ID ranges fail, why mod hashing breaks on scale-out, and why consistent hashing with virtual nodes is the standard answer for stateful data. Mention health checks, stateless LBs, and the split between stateless application tier (round robin) and stateful data tier (consistent hashing). This lecture is foundational for everything that follows: caching clusters, Redis sharding, and database design all reuse the same ideas.

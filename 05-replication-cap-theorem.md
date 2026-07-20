# Lectures 7–8 — Replication, CAP Theorem, Master-Slave, and Quorum

## Starting Point — Facebook Recent-Post Cache

The newsfeed design stored the last ~30 days of posts in a cache (~1.5 TB) so feed generation avoids fan-out across hundreds of DB shards. That fixed read latency but created a new bottleneck: every user hits the same cache tier. Data size fits one machine; request rate does not. If the cache node dies, data can be rebuilt from SQL shards (durability of cache is less critical than availability of reads), but a single node cannot serve global read load. **Replication**—copies of the same data on multiple servers—spreads read traffic and improves durability.

Replication and sharding solve different problems. **Sharding** splits data when one machine cannot hold it all. **Replication** copies the same data; it does not increase total capacity but improves read throughput, durability, and geographic proximity. Real systems shard first, then replicate each shard. Google-scale fleets include many replicas whose main job is copies for availability and locality.

**Quiz distinction (e-commerce outgrows one DB):**
| | Sharding | Replication |
|---|---|---|
| Data layout | Splits subset per shard | Full copy on each replica |
| Storage capacity | Solves "too much data for one machine" | Does **not** reduce storage (copies grow total) |
| Throughput | Scales reads **and** writes across shards | Mainly scales **reads** |
| Routing | Required (`hash(key) → shard`) | Not needed for routing to data |
| Data loss on crash | Shard alone can lose data | Replicas/backups reduce risk |

**Sharding does not prevent data loss** — replication, WAL, and backups do.

## Synchronization and Network Partitions

When multiple servers hold the same data, updates on one must reach others. Networks fail—cables, routers, congestion, data center isolation—creating **network partitions** where replicas diverge: some see new values, others old.

---

## CAP Theorem

**C**onsistency: every read sees the latest write. **A**vailability: every request gets a response (not error). **P**artition tolerance: system continues despite network splits.

CAP states that during a partition you cannot have both C and A—you must choose. Partition tolerance is mandatory in distributed systems because networks always fail eventually. The practical trade is consistency versus availability during partitions.

If you prioritize **availability**, requests succeed during partitions but different users may see different values (replicas out of sync). If you prioritize **consistency**, some operations block until replicas agree—lower availability during failure.

Application examples: social likes and view counts tolerate temporary inconsistency; bank balances and seat booking do not. The right CAP stance depends on the product.

Even without partitions, **consistency vs latency** trades off: strong consistency often waits for multiple replicas (two-phase commit) → higher latency. Writing one replica and syncing others asynchronously → lower latency, eventual consistency.

---

## Master-Slave (Leader-Follower / Primary-Secondary)

One **master** accepts all writes. **Slaves** periodically sync from the master and serve reads. Writes hit one machine; reads hit one slave at a time—low write and read latency, high availability for reads, no wait for all replicas on write.

**Weakness:** slaves sync periodically, not instantly. If the master crashes before slaves copy recent writes, latest data is **lost**. Good for approximate analytics or non-critical counters; bad for critical financial or booking data.

**Improved master-slave:** write synchronously to master and one designated slave; wait for both ACKs before confirming. Smaller loss window (both must fail together) but higher write latency and lower write availability. Reads still fast from any slave. Overall eventual consistency among all replicas.

**Master failure:** slaves cannot accept writes until **leader election** (e.g., ZooKeeper) promotes a new master; old master rejoins as slave when it returns.

---

## When Eventual Consistency Is Acceptable

Search results, recommendation feeds, browsing inventory, product catalogs, social content—users tolerate slight staleness. E-commerce may show search results for items moments after stock changes; strict consistency matters at checkout, not during browse. Social like counts differing briefly between screens is acceptable.

---

## Immediate Consistency — Write to All Replicas

Banking: balance must match at every ATM and app. Every write waits until **all** replicas acknowledge. Reads from any replica see latest data. Cost: very high write latency; if one replica is unreachable during partition, writes fail—low write availability.

---

## Quorum Replication

With X replicas, configure write quorum W and read quorum R. **Immediate consistency** (read your writes / linearizable reads in the overlap sense) can hold when **R + W > X**: every read set overlaps every write set, so at least one replica in the read has the latest version. Conflicting versions use timestamps (UTC metadata on records).

**Quiz example — N=5, W=3, R=3:**
- `R + W = 6 > 5` → read quorum overlaps write quorum → **quorum-based strong consistency** possible.
- Write needs only **3** ACKs (not all 5). Read needs **3** replicas.
- Tolerates up to **2** replica failures (3 still alive for quorum).
- If **3+** replicas fail, quorum cannot be met → reads/writes may be denied.
- ❌ Not "every read from leader only." ❌ Not "only 3 replicas exist" — N=5 total.

Tuning: higher W improves durability and write consistency but slows writes; higher R improves read freshness but slows reads. Read-heavy systems may use smaller W and larger R; write-heavy the opposite. Read and write performance are coupled—you cannot maximize both independently.

Modern databases (MongoDB, Cassandra) expose replication factor, consistency levels, and quorum-like knobs as first-class configuration, built for multi-server workloads unlike single-node-centric legacy RDBMS designs.

---

## Interview Summary

Explain replication vs sharding before diving into CAP. For feeds and analytics, argue availability and eventual consistency with async queues. For IRCTC and payments, argue consistency, pessimistic locking, and train-ID sharding with ACID inside one shard. For cache tiers, explain read replicas of recent-post cache and the consistency cost of updating all replicas. Replication is never "just copy data"—it is a bundle of trade-offs among consistency, availability, durability, latency, and operational complexity.

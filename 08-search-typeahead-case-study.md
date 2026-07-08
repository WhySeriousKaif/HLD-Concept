# Case Study — Search Typeahead (Google-Style Suggestions)

## Interview Philosophy — Never Jump to Trie

The first case study teaches HLD interview discipline. Candidates who immediately say Trie, Redis, CDN, or local cache without requirements and scale estimates fail the "thinking" portion. Interviewers want clarification, MVP scope, estimation, then architecture. Caching is near the end of the pipeline.

---

## Part 1 — Problem Understanding and Requirements

**Problem statement:** Design search typeahead—suggestions while typing (Google, YouTube, Amazon, Instagram search).

**Clarified MVP:**

Show top **10** suggestions after user types at least **3** characters. Rank by **overall search frequency** (total historical count)—not trending, not personalization, not geolocation, not UI polish. "Overall frequency" means iPhone 15 can rank above iPhone 16 if it was searched more over all time.

Explicitly **out of scope:** personalization, geolocation, trending (in MVP), UI animations.

**Functional requirements:** (1) 10 suggestions, (2) sorted by overall frequency, (3) minimum 3 characters.

**Non-functional requirements — priority order:**

1. **Very low latency** — competes with typing speed; delay feels broken.
2. **High availability** — suggestions should work during partial failures.
3. **Eventual consistency** — exact counts can be slightly wrong; users never see counts.

Data stored is query → count. Off-by-thousands on count rarely changes top-10 order.

**CAP during partition:** availability over consistency—different users may see slightly different suggestions briefly; acceptable.

**Correct interview order:** understand problem → clarify → functional reqs → non-functional reqs → estimate scale → data model → architecture → caching → optimize.

---

## Scale Estimation

~8B population → ~5B internet users → assume all use Google → ~5B potential users. Pareto: ~20% DAU → ~1B daily active. ~20 searches/user/day → ~20B searches/day.

Seconds per day: 86,400 → ~231,000 searches/sec (~200K rounded).

Typeahead: average query length ~10 chars; suggestions after char 3 → ~7 typeahead calls per search; round to **10** for BOE → **~2 million typeahead requests/sec**.

Storage: ~20B searches/day; ~10% unique → ~2B unique queries/day. ~20 bytes per entry (query + count) → ~40 GB/day. ~20 years → **300+ TB**—cannot sit on one server. Distributed storage mandatory.

**Data ownership:** Typeahead service maintains its own dataset (not blocking on Search service). Search service publishes search events via **message queue** (Kafka/RabbitMQ conceptually); Typeahead consumes and updates counts—loose coupling.

---

## Part 2 — Architecture Decisions

### Cannot Store Everything on One Server

Even if one box holds 320 TB, **2M req/sec** exceeds one machine. Must shard for **read load**, not only storage.

### Trie — Intuitive but Problematic at Scale

Trie excels at prefix existence—not inherently at "top 10 by frequency." At 320 TB, Trie must be distributed.

**Shard by first character:** only 26 buckets—~12 TB each—low cardinality, hot letters (e.g., queries starting with common patterns).

**Shard by first three characters:** 26³ = 17,576 buckets—better cardinality but still hot prefixes ("ipl", "the", "how").

**Query processing cost:** user types "what"—must traverse subtree, collect all matching queries, sort by frequency, return top 10. Thousands of descendants → expensive; violates latency SLA.

**DSA analogy — augmented tree:** store precomputed top-10 at each node (like subtree sum in augmented BST) → O(1) read but **write explosion**: each search updates every prefix on path (~10 nodes) → ~200K searches/sec × ~10 updates ≈ **2M writes/sec** plus 2M reads/sec—read-heavy AND write-heavy nightmare.

### Step Back — Key-Value Thinking

Requirement is really prefix → top 10 list. That is key-value, not tree traversal. **HashMap / Redis:** key = prefix string, value = sorted top suggestions. Lookup O(1) after hash.

Production: **Redis cluster** with **consistent hashing** on full prefix (not first char only)—uniform distribution, no hot-letter shard by construction, scales horizontally.

**Fan-out writes:** prefix "what", "what i", "what is" may land on different Redis nodes—up to ~10 updates per search; manageable compared to 2M/sec write pressure from augmented Trie if not batched.

### Optimize Writes — Batching (Not Reads)

2M reads/sec cannot be reduced—core product. **Latency > consistency** for counts → do not update Redis synchronously on every search.

**Write batching:** accumulate counts in memory; flush every N seconds or M updates. Reduces Redis/DB writes dramatically. Trade-off: buffer loss on crash before flush—mitigated in production with Kafka/WAL before batching (mention in interview).

### Trending / Time Decay

Pure total frequency keeps "iPhone 7" above "iPhone 17" forever. Need **time-aware ranking**: decay old counts or use **EMA (Exponential Moving Average)**—recent searches weighted higher. Assignment often uses score = totalCount + recentCount × 10.

---

## Final Architecture (Conceptual)

```text
User → Typeahead API → Load Balancer → Redis Cluster (prefix → top 10)
Search Service → Message Queue → Batch Processor → Redis/DB updates
```

Characteristics: low latency reads from memory, high availability via Redis cluster + consistent hashing, eventual consistency on counts, batched writes to survive write load, EMA/decay for freshness.

---

## Interview Checklist — Typeahead

Explain why Trie is natural then why it fails at scale. Explain sharding cardinality (26 vs 17,576 vs hash of full prefix). Explain augmented Trie read/write trade-off. Explain Redis + consistent hashing. Explain batching and CAP choice. Explain EMA for trending extension. Never say "many users therefore cache"—say "2M RPS at X ms DB latency requires …"

---

## Assignment Mapping (If Building Project)

Three logical cache nodes, consistent hash ring, TTL + LRU, batch flush every 30s or 100 updates, trending score, metrics dashboard (hit rate, DB reads/writes saved). Viva: justify each piece with calculations from this case study.

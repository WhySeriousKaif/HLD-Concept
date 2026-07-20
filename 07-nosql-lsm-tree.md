# Lectures 10–11 — NoSQL Internals: LSM Tree, Sparse Index, and Bloom Filters

## Why NoSQL Emerged

Relational databases excel at schema, normalization, ACID, and indexes. At internet scale, expensive joins across terabytes, difficult cross-shard ACID, and millions of writes per second push teams toward stores optimized for partition tolerance and write throughput. NoSQL is workload-specific, not universally "better than SQL."

---

## How SQL Stores Data (Context for LSM)

Fixed schema preallocates space: CHAR(50) reserves 50 bytes even for "Ali". VARCHAR saves space proportional to length but updates to longer strings may require row relocation—costly writes.

**Write Ahead Log (WAL):** append update records to a log first (fast sequential append), apply to data files in batches later—better write throughput and durability.

**B+ Tree indexes:** O(log n) search but every data change updates index structures—increased write cost. B+ trees suit disk because nodes align with blocks, minimizing seeks; they support range queries. Hash maps on disk scatter blocks and hurt range queries—why B+ trees dominate RDBMS indexes.

**Buffer pool:** in-memory cache of pages/rows. Reads check buffer pool first (may see latest WAL-applied values). Eviction flushes dirty pages to disk before removal. Buffer pool is the DB's internal cache layer.

### SQL UPDATE Flow (Quiz Pattern)

When you run `UPDATE`, the database does **not** immediately overwrite bytes on disk:

```text
1. Find row/page     (PK, index, or scan)
2. Check constraints (PK, FK, NOT NULL, CHECK, UNIQUE)
3. Modify page       (in buffer pool — RAM)
4. Write WAL         (durability log, sequential append)
5. Flush to disk     (later, asynchronously)
```

**Quiz traps:**
- ❌ "Always writes directly to disk immediately" — wrong; WAL + buffer pool defer disk I/O.
- ✅ Find row, check constraints, modify in-memory page — all correct steps.

---

## Designing a Fast Key-Value Store — Building Blocks

Requirements: write, read, delete; durability; fast reads and writes; ~100–150 GB total (cannot keep everything in RAM).

**Naive file:** append key:value lines—fast writes, O(n) reads—unacceptable.

**WAL + in-memory HashMap (MemTable):** append to WAL for durability; update HashMap for O(1) reads. RAM limited → LRU evicts cold keys from MemTable.

When WAL/MemTable fills, sort entries by key and flush to disk as **SSTable (Sorted String Table)**—immutable, sorted, on cheap disk. Binary search on SSTable: O(log n) per file.

Multiple SSTables accumulate (SSTable_0, SSTable_1, …). **Compaction** merges similarly sized SSTables (merge-sort analogy—merge equal-sized chunks, not huge+tiny). Duplicates resolve to latest value (e.g., apple:3 then apple:10 → apple:10).

Together: WAL → MemTable → SSTables → compaction = **LSM Tree (Log Structured Merge Tree)**.

**Why LSM is good for writes (quiz pattern):**
- ✅ Converts **random writes → sequential writes** (WAL append + sorted SSTable flush).
- ❌ Does **not** avoid disk writes entirely — MemTable flushes to SSTable on disk.
- ❌ Does **not** skip/sample writes — every write is stored.
- ❌ Does **not** use B+ Trees — that's InnoDB-style; LSM uses SSTables + sparse index + Bloom filter.
- **Compaction purpose:** merge SSTables, remove overwritten values and tombstones — **not** replication, sharding, or SQL conversion.

---

## Write Flow in LSM

Write → append WAL → update MemTable → success returned to client. Background: flush MemTable to SSTable, compact SSTables. User waits only for WAL + MemTable—expensive disk organization deferred. Writes extremely fast.

---

## Read Flow — Problems and Optimizations

Read → check MemTable (O(1)); if miss, search SSTables. Temporal locality means ~90% of reads may hit recent data in MemTable.

Searching many SSTables: even O(log n) binary search on disk implies **disk seeks**—each seek costly. One million keys ≈ 20 seeks in worst case per SSTable checked.

### Sparse Index

Store in RAM only the first key of each disk block of an SSTable. Binary search index in memory → identify one block → one disk seek → binary search inside block in RAM. Index is "sparse" because most keys are not indexed—only block boundaries.

### Bloom Filter

Per SSTable, a bit array probed with multiple hash functions on the key. If any bit is 0 → key **definitely not** in that SSTable—skip disk read. If all bits 1 → key **may** exist (false positives possible; **no false negatives**). Reduces unnecessary SSTable lookups when many files exist.

Complete read path: MemTable → Bloom filter per SSTable → sparse index → load block → binary search → result.

---

## LSM Trade-offs

Writes optimized; reads more work than pure in-memory but acceptable with MemTable + Bloom + sparse index + compaction. Used by Cassandra, ScyllaDB, RocksDB, LevelDB.

Compaction and duplicate resolution during merge; immutable SSTables simplify concurrency on disk files.

---

## Bloom Filters Beyond Databases

Username availability checks (Instagram signup): Bloom "maybe taken" before hitting DB. CDNs checking content presence. Ad systems tracking seen ads. Anywhere you need fast "definitely absent" with acceptable false positives.

---

## Redis (Brief)

Introduced at end of LSM lectures: primarily in-memory key-value store, extremely fast reads/writes, often cache/session/counter layer. Can persist but main role is speed near application tier—not the same as Cassandra's LSM persistence model.

---

## Interview Answer — "Why is Cassandra good at writes?"

Writes append to WAL, update MemTable, return quickly; background flush and compaction build immutable SSTables; sparse indexes and Bloom filters optimize reads; LSM defers expensive random disk rewrites that B+ tree updates pay on every write. Pair with tunable consistency and horizontal sharding for messaging-scale workloads.

---

## Interview Questions Quick Reference

**Sparse index:** subset of keys (per block start) in RAM to locate one disk block—fewer seeks.

**Bloom filter false negatives?** No. **False positives?** Yes—then verify on disk.

**Read flow:** MemTable → Bloom → sparse index → block load → binary search.

**Databases using LSM:** Cassandra, ScyllaDB, RocksDB, LevelDB.

# Lecture 5 — Caching Case Studies: Online Judge and Facebook Newsfeed

## Case Study 1 — Online Judge (Scaler / InterviewBit)

This case study teaches how to think about caching in interviews, not how to memorize cache types. Nobody asks you to "implement a cache"; they give a slow system and you must decide if caching helps, what kind, and how to keep data correct.

### Establishing the Need

In an online coding platform, submissions are judged against test cases stored as files in object storage (S3), not in SQL—SQL is poor for large blobs. Each submission downloads test case files. A problem may have hundreds of test cases with large arrays; total download size per submission can reach gigabytes. At thousands of concurrent submissions during contests, repeated S3 downloads add seconds of latency each. Back-of-the-envelope math objectively proves caching is required.

### Why Global Cache Fails Here

A global cache shared by all app servers still requires moving gigabytes over the network from cache node to app server—similar cost to S3. Latency barely improves because the bottleneck is transferring huge files, not the origin label.

### Local Cache on Disk — The Right Choice

Store downloaded test case files on each application server's local disk after first fetch. Future submissions on that server reuse the local copy without contacting S3. A cache is any faster storage layer than the source—it does not have to be RAM. Disk LRU evicts rarely used problems when space fills; popular problems stay cached.

### Consistency — Immutable Files

Contest environments need immediate consistency for test cases—wrong tests unfairly affect hiring. Write-through to every server's local cache is impractical when the same file exists on many machines.

The elegant fix: make cached files immutable. When test cases change, create a new file with a new name (e.g., testcase_v2.txt), update DB metadata to point to the new name, and never request the old name again. Stale files on disk are harmless because no code path reads them; LRU eventually removes them. This avoids traditional invalidation across a fleet of local caches.

### Lesson

Justify caching with size, frequency, and latency math. Choose local vs global based on what actually moves over the network. Immutability plus metadata versioning can solve consistency without distributed invalidation storms.

---

## Case Study 2 — Facebook Newsfeed (Part 1)

Apply the same rule: never start with cache. Start with schema, data size, query complexity, request frequency, and latency.

### Problem Scope

Design profile page and newsfeed. Profile shows user details, profile picture, posts by the user, posts by friends on the user's wall, and posts the user wrote on friends' walls—all chronological. Facebook allows posting on another user's profile, so creator and recipient both matter.

Newsfeed shows posts from connections ranked by engagement score (thousands of signals: recency, relationship, interests, etc.). For this case study, assume every post already has a score; your job is efficient serving, not building the ranking model.

Scale assumptions: ~3B monthly active users, ~2B daily active users, ~1000 friends per user average.

### Schema

**User table:** userId, name, email, passwordHash, profilePicURL, etc.

**Friendship table:** userId1, userId2, createdAt, metadata—one row per friendship.

**Post table:** postId, creatorId, recipientId, text, createdAt. Creator is who wrote; recipient is whose profile/wall shows the post (same user for self-posts).

### Profile Page — No Cache Needed

Profile query: posts where creatorId = user OR recipientId = user. Single table, indexed columns, no joins, no aggregation. SQL handles this efficiently even at scale. **Conclusion: profile pages do not need caching** after proper indexing and sharding.

### Data Size Estimation

Use Pareto: ~1% of 2B DAU create content → ~20M creators. ~5 posts/day each → ~100M posts/day.

**Row size (quiz pattern — text-only post, 280 char max):**
- ❌ Exactly 280 bytes — ignores metadata (post_id, author_id, timestamps, visibility, counts).
- ✅ **500 bytes to 1 KB per row** — ~280 bytes content + ~150–500 bytes metadata. Standard interview estimate.
- ❌ 5–10 MB or 100 MB — absurd without images/video. Sanity check: text → bytes/KB, image → MB, video → 100 MB+.

~500 bytes per post → ~50 GB/day. Over ~20 years → ~400 TB order of magnitude—cannot live on one DB machine. Sharding is mandatory.

### Sharding Key — UserId, Not PostId

Sharding by postId scatters one user's posts across all shards; one profile load fans out to every shard. Sharding by userId with consistent hashing keeps all data for one user on one shard. Profile request: LB hashes userId → one shard → one indexed query. Fast.

### Data Duplication for Cross-Shard Posts

If User A posts on User B's wall and A and B live on different shards, duplicate the post in both shards. Storage may double (~400 TB → ~800 TB) but storage is cheaper than distributed joins on every profile read.

Profile remains fast after sharding; still no cache required.

### Newsfeed — Where the Pain Starts

For user Khushbu, fetch friend list from Khushbu's shard—fine. Then fetch posts from all friends; each friend may be on a different shard. With ~1000 friends, the app may contact hundreds or thousands of shards—a massive **fan-out** pattern: app server → many DB requests → merge → rank → respond. Latency explodes. **Here caching need is finally established**—not because SQL is slow, but because fan-out network calls are.

---

## Case Study 2 — Facebook Newsfeed (Part 2)

### What Not to Cache

Caching entire precomputed newsfeed per user sounds ideal but storage explodes: the same post appears in millions of feeds; cache size exceeds raw data. Every new post invalidates countless cached feeds. Ranking algorithm changes force full recompute. Reject caching full feeds.

### What to Cache — Recent Posts

Users mostly consume recent content. Cache posts from a sliding window (e.g., last 30 days). ~50 GB/day × 30 ≈ ~1.5 TB—manageable on a cache tier versus billions of full feeds. Cache schema mirrors DB but only recent posts; older posts drop periodically.

### Write Path and Eventual Consistency

New post writes to primary DB (source of truth). Two-phase commit to cache and DB would be strongly consistent but slow. Social feed tolerates seconds of delay before a friend sees a post. After DB write succeeds, publish event to a **message queue**; a consumer updates recent-post cache asynchronously. User gets fast ACK; cache updates in background. In interviews, say "message queue" unless you can defend Kafka vs RabbitMQ in detail.

### Replication Problem — Cache Becomes Hot Spot

Every newsfeed read hits the recent-post cache. One cache server cannot serve billions of DAU. Replicate cache to multiple nodes with identical data and distribute reads—but then every update must reach all replicas, introducing consistency delays and partition behavior. This leads to CAP theorem, replication models, and quorum—covered in the next notes file.

### Core Lesson

Profile: no cache—simple localized query. Newsfeed: cache recent posts to avoid fan-out—not to speed up SQL. Caching must emerge from schema, queries, scale, and bottlenecks, not from habit.

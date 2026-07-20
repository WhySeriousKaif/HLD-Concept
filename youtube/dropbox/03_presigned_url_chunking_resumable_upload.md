# Dropbox / Google Drive HLD Viva Notes (Part 3/4)

*Pre-Signed URLs, Chunking & Resumable Uploads*

*Based on the uploaded transcript.*

---

| Part | Topics |
|------|--------|
| [Part 1](./01_requirements_api_database.md) | Requirements, CAP theorem, core entities, API design |
| [Part 2](./02_high_level_design_sync_architecture.md) | High-level architecture, upload/download flow, sync service |
| **Part 3 (this file)** | Pre-signed URLs, chunking, resumable uploads, fingerprinting, trust-but-verify |
| [Part 4](./04_polling_delta_sync_kafka_revision.md) | Polling, delta sync, Kafka, reconciliation, final revision |

---

## Q1. Why does our current upload design fail?

Current flow: `Client → File Service → Blob Storage (S3)`. Looks correct, but suppose a user uploads Movie.mp4 (50 GB) — now problems appear.

**Professor:** What are the problems?

**Answer:** Two major problems.

**Problem 1 — the file is uploaded twice.** In `Client → File Service → Blob Storage`, the same file travels through the network twice — a waste of bandwidth, CPU, and memory.

**Problem 2 — HTTP request size limit.** **Professor:** Can we send 50 GB inside one POST request? **Answer:** No. Most servers, browsers, and API gateways limit request size — e.g., AWS API Gateway allows roughly a 10 MB request limit. 50 GB will never reach the server.

**Professor:** So the current design only works for?

**Answer:** Small files — not production.

---

## Q2. Best Solution — Pre-Signed URL

Instead of uploading the file to the File Service, we upload directly to Blob Storage.

Architecture: `Client → File Service → Request Upload Permission → Blob Storage → Pre-Signed URL → Client uploads directly → Blob Storage`.

**Professor:** What is a Pre-Signed URL?

**Answer:** A temporary secure upload link that only allows one upload, for a specific file, within a limited time.

**Professor:** Why temporary?

**Answer:** If the URL never expired, anyone could upload forever — a huge security issue.

---

## Q3. New Upload Flow

1. Client sends metadata only (`POST /files` with metadata — no file bytes).
2. File Service stores the metadata.
3. File Service requests a Pre-Signed URL from S3.
4. S3 returns the URL.
5. Client uploads directly to S3.

Flow: `Client → Metadata → File Service → Pre-Signed URL → Client → Upload File → S3`. Notice the application server never handles the 50 GB payload.

**Professor:** What's the main advantage?

**Answer:** Lower server load, less bandwidth, and better scalability.

---

## Q4. Large File Problem

**Professor:** Suppose internet speed is 100 Mbps and we're uploading 50 GB — how long does that take?

**Answer:** Approximately 1 hour.

Now imagine the internet disconnects after 45 minutes — should the upload restart? No. We need resumable uploads.

---

## Q5. Chunking

Instead of uploading 50 GB at once, upload small pieces called chunks — e.g., 5 MB each.

**Professor:** Why 5 MB?

**Answer:** Just an example size — actual systems adjust dynamically.

Flow: `50 GB File → Split → 10,000 Chunks → Upload separately`.

**Professor:** Can chunks upload one after another? Can they upload simultaneously?

**Answer:** Both are possible — parallel upload uses bandwidth better.

---

## Q6. Resumable Upload

Suppose chunk 700 fails — we only need to upload chunk 700, not chunks 1–699.

**Professor:** What must the server know?

**Answer:** Which chunks are already uploaded.

Metadata needs: Chunk ID, Status, Location. Example: Chunk 1 → Uploaded, Chunk 2 → Uploaded, Chunk 3 → Failed. Resume starts from Chunk 3.

---

## Q7. Chunk Metadata

**Professor:** What information should each chunk contain?

**Answer:** Chunk ID, Status, and Blob Storage URL. Status can be `NOT_STARTED`, `UPLOADING`, `SUCCESS`, or `FAILED`.

**Professor:** Why store chunk status?

**Answer:** Needed for resume upload, progress tracking, and recovery.

---

## Q8. Fingerprinting

**Professor:** How do we know Chunk A is the same chunk after a reconnect?

**Answer:** Fingerprinting — a fingerprint is a hash of the chunk's bytes (e.g., `Chunk → SHA-256 → Fingerprint`). Every chunk gets a unique identifier.

**Professor:** Why not use the chunk number?

**Answer:** The chunk number can change; a hash depends only on content, which is much safer.

**Professor:** Can two different chunks have the same fingerprint?

**Answer:** Practically no — cryptographic hashes have an extremely low collision probability.

---

## Q9. Resume Algorithm

Flow: `Client reconnects → Request Metadata → Server returns uploaded chunks → Compare fingerprints → Upload missing chunks only`.

**Professor:** Why compare fingerprints?

**Answer:** To avoid duplicate uploads — only missing chunks are transferred.

---

## Q10. Trust But Verify

**Professor:** The client says a chunk was uploaded — should the server believe it?

**Answer:** No — the client cannot be trusted. Wrong flow: `Client → "I uploaded" → Server trusts` (dangerous). Correct flow: `Client → Chunk Uploaded → Server asks S3 → Really uploaded? → Yes → Update Metadata`. This pattern is called Trust But Verify.

**Professor:** Why?

**Answer:** Clients can be buggy or malicious — the server verifies independently.

---

## Q11. S3 Notifications

An alternative approach: instead of asking S3, S3 informs the server. Flow: `Chunk Uploaded → S3 Event → File Service → Update Metadata`.

**Professor:** Which is better?

**Answer:** Depends — Trust-but-Verify is simpler; notifications are more automatic but increase complexity.

---

## Q12. Compression

**Professor:** Can uploads be faster?

**Answer:** Yes — compress the data (`Text File → Compression → Smaller File → Upload`).

**Professor:** Should we compress everything?

**Answer:** No — images and videos are already compressed, so compressing them again wastes CPU. Files that benefit: TXT, CSV, JSON, XML, DOC. Files that usually don't: JPEG, PNG, MP4, MOV.

---

## Q13. CDN

**Professor:** Should Dropbox use a CDN?

**Answer:** Maybe — it depends. Most users download their own files, and the closest storage region already serves them well, so a CDN adds cost without much benefit. It becomes useful for popular, shared files with global downloads.

---

## Q14. Multipart Upload

**Professor:** Do companies implement chunking manually?

**Answer:** Usually not — S3 already provides a Multipart Upload API that manages chunk upload, resume, and merging chunks, which is much easier.

---

## Revision Table

*(Consolidates the transcript's "Professor Rapid Fire" and "Quick Revision Table" sections into one table — same facts, no duplication.)*

| Question | Answer |
|---|---|
| Problem in first design? | File uploaded twice (client → server → S3) |
| Second problem? | HTTP request body size limit |
| Best solution? | Pre-Signed URL |
| Upload path? | Client → S3 directly |
| Why direct upload? | Saves bandwidth, avoids server bottleneck |
| Chunking? | Split file into small pieces |
| Why chunk? | Enables resume and parallel upload |
| Parallel upload? | Yes |
| Chunk metadata? | Chunk ID, Status, Blob Storage URL |
| Fingerprint? | Hash of chunk bytes (e.g., SHA-256) |
| Resume logic? | Compare fingerprints, upload only missing chunks |
| Trust client? | Never |
| Correct pattern? | Trust but Verify |
| Alternative verification? | S3 Notifications |
| Compress everything? | No — only text-like formats benefit |
| CDN mandatory? | No — mainly for popular shared files |
| Multipart Upload? | Built-in S3 API |

---

## Part 4 (Final)

We'll cover the synchronization internals: adaptive polling, why not WebSockets, why not long polling, delta sync, database polling vs. Kafka/event bus, sync cursor, reconciliation, the SQL vs. NoSQL discussion, the complete architecture revision, interviewer cross-questions, and the final cheat sheet for Dropbox HLD. This is the part that differentiates a good HLD answer from an excellent one.

**Next:** [Part 4 — Polling, Delta Sync, Kafka & Final Revision](./04_polling_delta_sync_kafka_revision.md)

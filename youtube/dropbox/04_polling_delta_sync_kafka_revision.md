# Dropbox / Google Drive HLD Viva Notes (Part 4/4)

*Polling, Delta Sync, Kafka & Final Revision*

*Based on the uploaded transcript.*

---

| Part | Topics |
|------|--------|
| [Part 1](./01_requirements_api_database.md) | Requirements, CAP theorem, core entities, API design |
| [Part 2](./02_high_level_design_sync_architecture.md) | High-level architecture, upload/download flow, sync service |
| [Part 3](./03_presigned_url_chunking_resumable_upload.md) | Pre-signed URLs, chunking, resumable uploads, fingerprinting |
| **Part 4 (this file)** | Polling, delta sync, Kafka, reconciliation, complete architecture, final revision |

---

## Q1. How do we keep files synchronized?

We already have this architecture: `Laptop, Phone, Desktop → Sync Service → Metadata Database`. The question is: how do devices know that something changed?

---

## Option 1 — Polling

Every few seconds, the client asks `GET /changes`; the server replies with changed files, or "no updates" if nothing changed.

**Professor:** Why polling?

**Answer:** It's simple, reliable, easy to scale, and enough for Dropbox.

---

## Q2. Adaptive Polling

**Professor:** Should the client poll every second?

**Answer:** No — instead, adjust the polling frequency: many recent updates → poll more often; no recent activity → poll less often. This is called Adaptive Polling.

**Professor:** Why?

**Answer:** It reduces unnecessary requests while still keeping sync fast.

---

## Q3. Why not WebSockets?

**Professor:** WebSockets give instant updates — should Dropbox use them?

Most candidates immediately say yes — that is usually not the best answer. WebSockets create a permanent open connection between client and server.

**Professor:** Why is this bad?

**Answer:** Millions of clients mean millions of open connections, consuming memory, CPU, and network resources.

**Professor:** Do Dropbox users need updates within milliseconds?

**Answer:** No — a few seconds is acceptable, so polling is simpler.

---

## Q4. Why not Long Polling?

**Professor:** Then use long polling?

**Answer:** Still unnecessary. Long polling works best when a response is expected within a short period, but Dropbox updates may happen minutes or hours later — keeping connections open that whole time is wasteful.

---

## Q5. Delta Sync

**Professor:** Suppose a 100 GB file has only 2 MB changed — do we download the full 100 GB?

**Answer:** No — instead, download only the changed chunks. This is called Delta Sync. Flow: `Large File → Chunk 500 changed → Download only Chunk 500 → Reconstruct file locally`.

**Professor:** Why Delta Sync?

**Answer:** Huge bandwidth savings and much faster synchronization.

---

## Q6. Database Polling

Current flow: `Client → Sync Service → Metadata Database → Changed Files`. Very simple — query `updatedAt > lastSyncTime` and return only new changes.

**Professor:** Advantages?

**Answer:** Simple, easy to understand, easy to maintain.

**Professor:** Disadvantage?

**Answer:** Heavy polling load at very large scale.

---

## Q7. Event Bus (Kafka)

An alternative architecture: `File Updated → Kafka → Event Stream → Sync Service`. Instead of asking the database, the client reads events.

**Professor:** What is Kafka?

**Answer:** A distributed event streaming platform that stores events in order — e.g., File A Updated → File B Deleted → File C Uploaded → File D Renamed. Every change becomes an event.

---

## Q8. Sync Cursor

**Professor:** How does the client know which event was last processed?

**Answer:** It stores a Sync Cursor — e.g., last event processed = Event #15382, so the next sync starts from #15383.

**Professor:** Why a cursor?

**Answer:** To avoid reading the entire event history every time. Flow: `Client → Cursor = 15382 → Kafka → Events after 15382 → Update Local Folder`.

---

## Q9. Database Polling vs. Kafka

| Database Polling | Kafka |
|---|---|
| Simple | Complex |
| Easy to build | Requires event infrastructure |
| Enough for most systems | Better for event-driven architecture |
| No event history | Complete event history |

**Professor:** Which one would you choose?

**Answer:** Unless the interviewer requires version history, audit logs, or replay, I'd choose database polling — keep the system simple.

---

## Q10. Why not Kafka immediately?

**Professor:** Kafka is scalable — why not always use it?

**Answer:** Because every technology adds complexity. Engineering principle: keep it simple, and only optimize when necessary.

---

## Q11. Reconciliation

**Professor:** Suppose the laptop missed updates and the phone has a newer version — now what?

**Answer:** We need reconciliation. Flow: `Client → Download Metadata → Compare → Repair Differences`, run daily or weekly.

**Professor:** Why?

**Answer:** Networks fail and software bugs happen — reconciliation eventually makes everything consistent.

---

## Q12. Fingerprinting During Sync

Recall that a fingerprint is a hash of a file or chunk. During reconciliation, compare the laptop's hash against the server's hash — if they're the same, no download is needed; if different, download the new chunk.

**Professor:** Why fingerprints?

**Answer:** Fast comparison — we don't need to compare entire files.

---

## Q13. SQL vs. NoSQL

**Professor:** Should the metadata database be SQL or NoSQL?

**Answer:** Either — modern databases support similar capabilities. Choose based on team expertise and requirements.

**Professor:** What's the wrong interview answer?

**Answer:** "Always MongoDB" or "always PostgreSQL." The correct answer depends on the workload.

---

## Q14. Complete Dropbox Architecture

```text
                        Users
                          │
                          ▼
                    API Gateway
                          │
              ┌───────────┴───────────┐
              ▼                       ▼
        File Service             Sync Service
              │                       │
              ▼                       ▼
       Metadata Database         GET /changes
              │
              ▼
          Blob Storage
               (S3)
```

Client side: Local Folder → Client App → File Watcher → Local Database.

---

## Q15. Complete Upload Flow

`Client → Metadata → File Service → Pre-Signed URL → Client → Chunk File → Upload Chunks → Blob Storage → Verify Upload → Metadata Updated`.

---

## Q16. Complete Download Flow

`Client → Metadata → Blob Storage → Download Chunks → Reconstruct File → Local Folder`.

---

## Q17. Complete Sync Flow

`Client → Poll Sync Service → Changed Metadata → Download Changed Chunks → Update Local DB → Update Folder`.

---

## Revision Table

*(Consolidates the transcript's "Professor's Favorite Cross Questions" and "Final Interview Cheat Sheet" sections into one table — same facts, no duplication.)*

| Question | Answer |
|---|---|
| CAP priority? | Availability |
| Why? | Small delays acceptable |
| Blob Storage / where are files stored? | Stores actual files |
| Metadata / where is it stored? | Database — stores file information |
| Why File Service? | Coordinates uploads and downloads |
| Why Sync Service? | Tracks changes |
| Sync mechanism? | Polling |
| Why Polling? | Simple, reliable, easy to scale |
| Why not WebSockets? | Too many persistent connections |
| Why not Long Polling? | Unnecessary overhead for infrequent updates |
| Adaptive Polling? | Adjust polling frequency to activity level |
| Delta Sync / download optimization? | Download only changed chunks |
| Local change detection? | File Watcher |
| Remote change detection? | GET /changes (poll Sync Service) |
| Event Streaming (alternative)? | Kafka |
| Sync Cursor / event position? | Tracks last processed event |
| Why Cursor? | Avoid replaying all events |
| Why Database Polling over Kafka (default choice)? | Simple, sufficient for most systems |
| Why Reconciliation / recovery? | Recover from inconsistencies |
| Fingerprinting? | Hash comparison to detect changes |
| Why Fingerprints? | Fast comparison without transferring full files |
| SQL or NoSQL? | Depends on requirements |
| Functional Requirements? | Upload, Download, Sync |
| Large File handling? | Chunking |
| Resume Upload? | Fingerprints + Chunk Metadata |
| Upload Optimization? | Pre-Signed URL |
| Direct Upload path? | Client → S3 |
| Compression? | Only when beneficial (text-like formats) |
| CDN? | Mainly for globally shared files |
| Architecture Principle? | Start simple, optimize later |

---

## Most Important HLD Lessons from This Design

These are the ideas interviewers care about most — not just for Dropbox, but for many storage and synchronization systems:

1. **Separate metadata from file storage.** Metadata belongs in a database; large binary files belong in blob storage.
2. **Never send huge files through your application server.** Use pre-signed URLs so clients upload directly to object storage.
3. **Split large files into chunks.** Chunking enables parallel uploads, resumable uploads, and efficient synchronization.
4. **Use fingerprints (hashes)** to identify chunks and detect changes reliably.
5. **Optimize network usage.** Delta Sync transfers only changed chunks instead of entire files.
6. **Prefer the simplest solution that satisfies the requirements.** Polling is often sufficient; introduce Kafka or other event-streaming systems only when the requirements justify the added complexity.
7. **Periodic reconciliation** is an important safety mechanism because distributed systems can temporarily become inconsistent.

---

## Dropbox HLD Complete

With these four parts, you now have a complete interview-ready guide covering: requirement gathering; functional & non-functional requirements; API design; high-level architecture; upload & download flows; synchronization design; blob storage & metadata; pre-signed URLs; chunking & multipart uploads; fingerprinting; delta sync; adaptive polling; Kafka & event bus trade-offs; reconciliation; professor-style viva questions; and the final interview revision sheet.

These notes closely follow the concepts discussed in the uploaded transcript while reorganizing them into a structured, paragraph-based format for faster reading.

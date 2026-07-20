# Dropbox / Google Drive HLD Viva Notes (Part 2/4)

*High-Level Architecture, Upload/Download Flow & Synchronization*

*Based on the uploaded transcript.*

---

| Part | Topics |
|------|--------|
| [Part 1](./01_requirements_api_database.md) | Requirements, CAP theorem, core entities, API design |
| **Part 2 (this file)** | High-level architecture, API Gateway, upload/download flow, sync service, client architecture |
| [Part 3](./03_presigned_url_chunking_resumable_upload.md) | Pre-signed URLs, chunking, resumable uploads, fingerprinting |
| [Part 4](./04_polling_delta_sync_kafka_revision.md) | Polling, delta sync, Kafka, reconciliation, final revision |

---

## Q1. We have APIs. What is the next step?

**Professor:** Now that APIs are ready, what do we do?

**Answer:** Design the high-level architecture. Start with the simplest working system and optimize later — never begin with Redis, Kafka, CDN, or caching. First build something that satisfies all functional requirements.

### Initial Architecture

```text
Client → API Gateway → File Service ──┬──→ Metadata Database
                                       └──→ Blob Storage (S3)
```

Simple — enough to upload and download files. We'll improve it later.

---

## Q2. Why API Gateway?

Architecture: `Client → API Gateway → File Service`.

**Professor:** Why not call `Client → File Service` directly?

**Answer:** The API Gateway provides routing, authentication, rate limiting, SSL termination, and request validation — one entry point for every client. Hospital analogy: Patient → Reception → Correct Department; the API Gateway is the reception.

**Professor:** Can small startups skip the API Gateway?

**Answer:** Yes — small monoliths often don't need one. As the system grows, the Gateway becomes useful.

---

## Q3. File Service

**Professor:** What is the responsibility of the File Service?

**Answer:** Everything related to files — uploading metadata, downloading metadata, retrieving the storage location, and coordinating uploads and downloads. Notice it does **not** permanently store files.

---

## Q4. Why Blob Storage?

**Professor:** A user uploads Resume.pdf — where does it go?

Wrong answer: the application server. Correct answer: Blob Storage — e.g., Amazon S3, Google Cloud Storage, or Azure Blob Storage.

Why? Because Blob Storage is designed for huge files, cheap storage, high durability, and high scalability.

**Professor:** Can PostgreSQL store files? Should it?

**Answer:** Yes it can, but no it shouldn't — databases become slow and expensive for large binary data.

---

## Q5. Upload Flow

Suppose a user uploads Resume.pdf. Flow: `Client → POST /files → API Gateway → File Service → Upload File → Blob Storage → Store Metadata → Metadata Database → 200 OK`.

**Professor:** Why upload to Blob Storage first?

**Answer:** Because metadata needs the storage location (URL/key) generated after upload — only then can metadata reference the file.

Metadata example: `fileId`, `fileName`, `mimeType`, `size`, `ownerId`, `blobStorageURL`.

**Professor:** What exactly is `blobStorageURL`?

**Answer:** A reference (or key) telling us where the actual file exists inside Blob Storage.

---

## Q6. Download Flow

Flow: `Client → GET /files/{id} → API Gateway → File Service → Metadata Database → blobStorageURL → Blob Storage → File → Client`.

**Professor:** Why query the Metadata Database first?

**Answer:** Because we don't know where the file is stored — metadata tells us its location.

**Professor:** Should the File Service download the file first?

**Answer:** Not ideally. Eventually, the client should download directly from Blob Storage — we'll optimize that later. The current architecture is only the first version.

---

## Q7. Why Separate Metadata?

**Professor:** Metadata is only a few hundred bytes while the file is 50 GB — why separate them?

**Answer:** Because different data needs different storage. Metadata needs searching, filtering, and indexing; files need cheap, scalable storage.

---

## Q8. Automatic Synchronization

This is Dropbox's most important feature. Suppose a laptop, phone, and desktop are all connected — when one file changes, all devices should receive the update.

**Professor:** How do we achieve this?

**Answer:** We need a Sync Service. Architecture: `Client → Sync Service → Metadata Database`.

---

## Q9. Why Sync Service?

**Professor:** Can't the File Service handle syncing?

**Answer:** It can, but syncing has different responsibilities. The Sync Service only determines "what changed?" while the File Service handles actual file operations — Single Responsibility Principle.

---

## Q10. Client Architecture

Unlike most systems, the client also contains logic — it isn't just a browser. The client has a Local Folder and a Client App (e.g., the Dropbox Desktop App).

**Professor:** Why install the Dropbox Desktop App?

**Answer:** Because a browser cannot continuously monitor your computer's folders — a desktop application can.

Client architecture: Local Folder, Client App, and Local Database.

---

## Q11. Why Local Database?

**Professor:** Can't the client simply look at the Local Folder?

**Answer:** No — it needs metadata: file IDs, last sync time, version, status, path. This information isn't stored inside operating system folders. The Local Database tracks synchronization state.

**Professor:** Why not query the server every time?

**Answer:** Too expensive. The local database lets us compare local state with remote state.

---

## Q12. Remote → Local Synchronization

Suppose the phone uploads Resume.pdf — the laptop must receive it. Flow: `Client App → GET /changes → Sync Service → Metadata Database → Changed Files → Client downloads → Local Folder updated`.

**Professor:** Why only changed files?

**Answer:** Bandwidth — downloading 1,000 files when only 1 changed is wasteful.

---

## Q13. Local → Remote Synchronization

Suppose the user drags Image.png into the Dropbox folder — how does Dropbox know? The desktop OS provides File Watchers: `FileSystemWatcher` on Windows, `FSEvents` on Mac. These APIs notify the application whenever the folder changes.

Flow: `User saves file → OS File Watcher → Client App → Upload → Server`. No polling is needed for local changes.

**Professor:** Why not continuously scan the folder?

**Answer:** Scanning is expensive. The operating system already knows when files change — use its built-in APIs.

---

## Q14. End-to-End Sync Flow

**Local change:** `User edits file → File Watcher → Client App → Upload → Blob Storage → Metadata Database`.

**Remote change:** `Phone uploads file → Metadata Database updated → Laptop polls Sync Service → Changed metadata returned → Download file → Local Folder updated`.

---

## Q15. Why Poll Instead of Constant Download?

**Professor:** Should the client download every second?

**Answer:** No — instead, periodically ask "anything changed?" If yes, download only the changes. Polling is simple and efficient; we'll improve it later.

---

## Revision Table

*(Consolidates the transcript's "Professor's Rapid Fire" and "Quick Revision Table" sections into one table — same facts, no duplication.)*

| Question | Answer |
|---|---|
| First architecture? | Client → API Gateway → File Service |
| API Gateway role? | Routing, authentication, rate limiting |
| File Service role? | Upload/download coordination, not permanent storage |
| Stores files? | Blob Storage |
| Stores metadata? | Metadata Database |
| Why separate them? | Different workloads (huge files vs. small, queryable records) |
| Sync Service role? | Detects changed files |
| Client contains? | Local Folder, Client App, Local Database |
| Local Database stores? | Sync metadata, not files |
| Remote change detection? | Poll Sync Service |
| Local change detection? | OS File Watcher |
| Windows watcher API? | FileSystemWatcher |
| macOS watcher API? | FSEvents |
| Why File Watchers? | Efficient event notifications instead of expensive scanning |
| Why Local Database? | Track sync state without querying the server every time |
| Why poll instead of constant download? | Only fetch updates, simple and efficient |
| Why Blob Storage? | Optimized for large files |
| Why Metadata DB? | Fast querying, filtering, indexing |

---

## Part 3 (Most Important)

Next we'll cover the deepest and most frequently asked interview section: why the current upload design **fails** for large files, request body size limits, **pre-signed URLs**, direct upload to S3, chunking, multipart upload, fingerprinting (hashing), resumable uploads, chunk metadata, trust-but-verify, S3 notifications, compression, CDN, and trade-offs and interviewer cross-questions. This is the section where senior-level system design interviews usually spend the most time.

**Next:** [Part 3 — Pre-Signed URLs, Chunking & Resumable Uploads](./03_presigned_url_chunking_resumable_upload.md)

# Dropbox / Google Drive HLD Viva Notes (Part 1/4)

*Requirements, CAP Theorem, Core Entities & API Design*

*Based on the uploaded transcript.*

---

## Q1. How do you start a Dropbox HLD interview?

**Professor:** You are asked to design Dropbox. What is your first step?

**Answer:** Never start by drawing architecture. Always follow this order: **Requirements → Core Entities → API Design → High-Level Design → Deep Dives.** Most candidates immediately draw S3, Redis, or Kafka — that is wrong. First understand what needs to be built, then decide how to build it.

---

## Q2. What are the Functional Requirements?

Functional requirements describe what the system should do. For Dropbox: (1) upload files, (2) download files, and (3) automatically sync files across devices. That's enough.

**Professor:** Why not include sharing files, permissions, version history, trash, or folder collaboration?

**Answer:** Those are additional features. System design interviews first focus on core functionality; extra features are added only if the interviewer asks.

---

## Q3. What is Out of Scope?

**Professor:** Do we have to build S3?

**Answer:** No. Dropbox stores files in Blob Storage. Designing Blob Storage itself (like Amazon S3) is a separate system design question — we assume Blob Storage already exists.

---

## Q4. What are the Non-Functional Requirements?

These describe how the system should behave. Instead of writing generic words like "Scalable," "Reliable," or "Available," always explain them in context.

**Requirement 1 — Low latency:** Not just "low latency" — uploads and downloads should be as fast as possible.

**Requirement 2 — Support large files:** Dropbox supports files up to 50 GB, so our system should too.

**Requirement 3 — Resumable uploads:** Suppose a user uploads 50 GB and the internet disconnects after 45 GB — should the user restart? No. The system should continue from 45 GB.

**Requirement 4 — High data integrity:** Suppose a laptop, phone, and server all have the same folder — eventually every device must contain exactly the same files.

**Professor:** Why "eventually"? Why not immediately?

**Answer:** Because perfect synchronization across the world is expensive and unnecessary. A few seconds of delay is acceptable.

---

## Q5. CAP Theorem

**Professor:** Should Dropbox prioritize consistency or availability?

**Answer:** Availability. Example: Germany uploads a file and America downloads it immediately — if America still receives the old version for 2 seconds, that's acceptable.

**Professor:** Is this a bug?

**Answer:** No — this is eventual consistency.

**Professor:** Why not strong consistency?

**Answer:** Because users care more about being able to access files than waiting for every replica to synchronize globally.

**Professor:** So is Dropbox CP or AP?

**Answer:** Closer to AP. Availability is preferred; temporary inconsistency is acceptable.

---

## Q6. Why not Strong Consistency?

**Professor:** Would users even notice?

**Answer:** Usually not. Example: Rahul edits Resume.pdf in India; John opens Resume.pdf in America 2 seconds later. If John sees a slightly older version for a moment, that is acceptable. Compare this with ticket booking, where selling the same seat twice is unacceptable — booking needs consistency, while Dropbox needs availability.

---

## Q7. Core Entities

**Professor:** What are the main entities?

There are very few.

**File** — the actual bytes (e.g., `Resume.pdf`, `Image.jpg`, `Movie.mp4`), stored in Blob Storage.

**File Metadata** — much smaller; contains information about the file: `fileId`, `fileName`, `mimeType`, `size`, `ownerId`, `blobStorageURL`. Notice that metadata is **not** the actual file.

**Professor:** Why separate File and Metadata?

**Answer:** Because a file can be 50 GB while metadata is only a few hundred bytes — storing both together is inefficient.

**User** — **Professor:** Do we need a User entity? **Answer:** Yes, every file belongs to one owner.

**Entity Relationship:** User owns File Metadata, and File Metadata points to Blob Storage (`User → owns → File Metadata → points to → Blob Storage`). Notice that the database stores metadata only; Blob Storage stores the actual file.

**Professor:** Why not save files inside PostgreSQL?

**Answer:** Databases are optimized for structured data, not 50 GB binary files. Blob Storage is cheaper, more scalable, and optimized for files.

---

## Q8. API Design

Every API comes from the functional requirements.

**Upload File**

```http
POST /files
```

Body: File + Metadata. Returns: `200 OK`.

**Professor:** Why POST? **Answer:** It creates a new resource — server state changes.

**Download File**

```http
GET /files/{fileId}
```

Returns: File + Metadata.

**Professor:** Why GET? **Answer:** It only retrieves data — no modification.

**Get Changes** — needed for synchronization.

```http
GET /changes
```

Input: Timestamp. Example: "Give me all changes after 10:30 AM." Returns: changed file IDs or metadata, depending on implementation.

**Professor:** Why timestamp? **Answer:** The client already knows everything before that timestamp — only new changes must be downloaded.

---

## Q9. Why not download everything?

**Professor:** Suppose a folder has 5,000 files and one file changed — should the client download all 5,000 files?

**Answer:** No, only the changed files. This saves bandwidth, CPU, and time.

---

## Q10. Why not send UserId in the Request Body?

Wrong:

```json
{
  "userId": 5,
  "file": "Resume.pdf"
}
```

Anyone can modify `userId` — a huge security issue.

Correct: authentication comes from a JWT or session token inside the request headers; the backend extracts the authenticated user.

---

## Q11. Which Database?

**Professor:** SQL or NoSQL?

**Answer:** Either. Metadata is relatively simple, and modern SQL and NoSQL databases can both work. What matters is storing the metadata correctly — not database popularity.

---

## Q12. Why Blob Storage?

**Professor:** Why not store files inside the application server?

**Answer:** Application servers are for processing requests, not storing TBs or PBs of files. Blob Storage provides cheap storage, high durability, scalability, and easy retrieval.

---

## Revision Table

*(Consolidates the transcript's "Professor Rapid Fire" and "Quick Revision Table" sections into one table — same facts, no duplication.)*

| Question | Answer |
|---|---|
| First step? | Requirement gathering |
| Functional Requirements? | Upload, Download, Sync |
| Out of scope? | Designing S3 (Blob Storage) |
| Availability or Consistency? | Availability |
| Why? | Small sync delay / eventual consistency acceptable |
| Main entities? | File, Metadata, User |
| Where are files stored? | Blob Storage |
| Where is metadata stored? | Database |
| Why separate them? | Files are huge (up to 50GB), metadata is tiny |
| Upload API? | POST /files |
| Download API? | GET /files/{fileId} |
| Sync API? | GET /changes |
| Why timestamp? | Download only new changes |
| Authentication? | JWT / Session Token |
| Why JWT? | Secure, server-verified authentication |
| Why not UserId in body? | Client can modify it |
| Large files? | Up to 50GB |
| Resume upload? | Yes |

---

**Next:** [Part 2 — High-Level Design, Upload/Download Flow & Synchronization](./02_high_level_design_sync_architecture.md) — API Gateway, File Service, Blob Storage, Metadata Database, the client-side architecture (local folder, client app, local database, file watchers), and the complete sync flow.

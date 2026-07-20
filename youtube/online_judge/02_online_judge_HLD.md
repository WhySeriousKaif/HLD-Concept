# Online Judge (LeetCode / InterviewBit / HackerRank) — Complete Handbook

> **Goal:** One file for everything — **system design interviews** (Hello Interview flow) **and** college viva (10–15 min continuous speech).  
> **How to use:** Start with **PART 0** for interviews. Use **PART 1–5** for viva depth and cross-questions.

This chapter combines:

* ✅ Hello Interview system design flow (entities → APIs → FR-by-FR → deep dives → final design)
* ✅ The entire transcript you uploaded
* ✅ My previous HLD notes
* ✅ Additional interview explanations
* ✅ Simplified English
* ✅ Cross-question preparation

---

# PART 0 — System Design Interview Flow (Hello Interview Style)

> Use this part for **FAANG / product-style system design interviews**. For college viva, start at **PART 1** — or use PART 0 as your opening structure, then dive into PART 2–5 when asked follow-ups.

**Source:** [Hello Interview — LeetCode](https://www.hellointerview.com/learn/system-design/problem-breakdowns/leetcode)

### Interview Flow (Memorize This Order)

```text
1. Clarify functional + non-functional requirements
2. Planning the Approach
3. Defining Core Entities (high-level only)
4. API / System Interface
5. High-Level Design — satisfy each functional requirement sequentially
6. Deep Dives — driven by non-functional requirements
7. Final Design — optimized architecture
```

**Golden rule:** Build **sequentially through functional requirements first**. Do not jump to Kafka, Redis, or microservices until a requirement forces it. Use **non-functional requirements** to justify deep dives afterward.

---

## P0.1 — Requirements (Clarify First)

### Functional Requirements (Interview MVP)

| # | Requirement | Maps to |
|---|-------------|---------|
| FR-1 | Users should be able to **view a list** of coding problems | `GET /problems` |
| FR-2 | Users should be able to **view a given problem and code a solution in multiple languages** | `GET /problems/:id?language=` + Monaco IDE |
| FR-3 | Users should be able to **submit their solution and get instant feedback** | `POST /problems/:id/submit` → `Submission` |
| FR-4 | Users should be able to view a **live leaderboard** for competitions | `GET /leaderboard/:competitionId` → `Leaderboard` |

**Out of scope (say in clarify step):** Authentication/user profiles (assume JWT), payment processing, analytics, social features.

> **Viva note:** PART 1 §4 lists extended FRs (user management, run vs submit, discussion, etc.) — mention as future scope if interviewer asks.

### Non-Functional Requirements (Drive Deep Dives)

| NFR | Target | Deep dive it triggers |
|-----|--------|----------------------|
| **Availability > Consistency** | Stay online during contest spikes; leaderboard can be slightly stale | Redis cache, async queue, polling |
| **Security** | User code must not compromise the system | Docker sandbox (see PART 2) |
| **Low latency** | Return results **< 5 seconds** | Timeout, queue, workers |
| **Scalability** | **100,000 users** in a 90-min competition | Message queue + horizontal workers |
| **Leaderboard freshness** | Near-real-time (~5s polling) | Redis Sorted Set (see PART 3) |

**Out of scope NFRs:** Fault tolerance / multi-region DR, CI/CD, backups — mention if asked.

**Clarifying questions to ask:**

- Practice mode only, or **competitions** too? (adds `competitionId`, leaderboard)
- How many **languages**? (affects Docker image count)
- Is **auth** already handled? (assume yes — JWT)
- Expected **scale**: daily users vs concurrent contest users?

---

## P0.2 — Planning the Approach

Before drawing boxes, state your strategy:

> "I'll build the design sequentially, one functional requirement at a time. Once FRs are satisfied, I'll use NFRs to guide deep dives — security, scaling, and leaderboard optimization."

**Why this works:** Keeps you focused; interviewers see structured thinking, not technology bingo.

---

## P0.3 — Core Entities (High-Level Only)

| Entity | What it stores | Why |
|--------|----------------|-----|
| **Problem** | Statement, test cases, code stubs, metadata | Browse and solve |
| **Submission** | Code, test results, runtime, errors, timestamps | Every submit; leaderboard queries |
| **Leaderboard** | Ranked users for a competition | Live contest rankings |
| **User** *(optional)* | Often implied via JWT — call out only if asked | |

**30-second script:**

> "Three core entities: Problem, Submission, Leaderboard. I'll flesh out fields when we design storage."

> **Viva depth:** Full entity schemas in PART 1 §8 and PART 3 §7.

---

## P0.4 — API / System Interface

> Annotate return types as `→ EntityName`. **Never pass `userId` or timestamps in the request body** — use JWT and server clock.

### API Reference Table

| # | Method | URL | Request | Response Type |
|---|--------|-----|---------|---------------|
| 1 | GET | `/problems?page=1&limit=100` | — | `Partial<Problem>[]` |
| 2 | GET | `/problems/:id?language=python` | — | `Problem` |
| 3 | POST | `/problems/:id/submit` | `{ code, language }` | `Submission` |
| 4 | GET | `/leaderboard/:competitionId?page=1&limit=100` | — | `Leaderboard` |
| 5 | GET | `/check/:id` | — | `Submission` (status poll) |

**Security tip (red flag if wrong):**

| Bad | Good |
|-----|------|
| `{ "userId": "123", "code": "..." }` | `userId` from **JWT** |
| Client sends `submittedAt` | Server generates timestamp |

### API Details

**1. List problems** — `GET /problems?page=1&limit=100 → Partial<Problem>[]`

List returns **partial** fields only: `id`, `title`, `level`, `tags`. Excludes full `question`, `codeStubs`, hidden `testCases`.

**2. View problem** — `GET /problems/:id?language=python → Problem`

Full problem + language-specific code stub. Client uses **Monaco Editor** (VS Code's browser editor).

**3. Submit** — `POST /problems/:id/submit → Submission`

```json
// Request
{ "code": "...", "language": "java" }

// Response
{
  "id": "sub_abc123",
  "status": "Accepted",
  "passed": true,
  "testCaseResults": [...],
  "runtimeMs": 7,
  "submittedAt": "2026-07-11T12:00:00Z"
}
```

Status: `Accepted` | `Wrong Answer` | `Compilation Error` | `Runtime Error` | `TLE` | `MLE`  
`passed = true` only when ALL test cases pass — used in leaderboard SQL.

**4. Leaderboard** — `GET /leaderboard/:competitionId → Leaderboard`

90-min contest, 10 problems, 100K users. Rank by distinct problems solved; tie-break by earliest solve time (`MIN(submissionTime)`). Only `passed = true` counts.

**5. Poll status** — `GET /check/:id → Submission` (async long-running tasks pattern)

> **Viva APIs:** PART 1 §9 also covers `POST /run`, `GET /submission/{id}` — extended production API set.

---

## P0.5 — High-Level Design (One FR at a Time)

> Orient design **around each API endpoint**. Start **monolith / client-server** — microservices are overkill at interview scale.

### FR-1: View list of problems

```text
Client  --GET /problems?page&limit-->  API Server  <--query--  Primary DB (DynamoDB)
```

**Problem schema (DynamoDB — test cases as nested subdocuments):**

```text
Problem: id, Description, Code Stubs, Test Cases, Metadata
```

`codeStubs` per language can be admin-entered or **LLM-generated**.

### FR-2: View problem and code solution

```text
Client (Simple Monaco IDE)  --GET /problems/:id?language=-->  API Server  -->  DB
```

No new components — same API Server + DB.

### FR-3: Submit solution and get feedback

**Code execution options (ranked):**

| Approach | Verdict | Why |
|----------|---------|-----|
| Run on API Server | **Bad** | Crash server, steal secrets, infinite loop |
| Run in VM | **Good** | Isolated but heavy, slow spin-up |
| Run in Docker | **Great** | Lightweight, fast, full runtime control |
| Run in Lambda | **Great** (not chosen) | Cold start latency; less compiler control |

**Pattern: Managing Long Running Tasks**

| Step | What happens |
|------|--------------|
| 1 | API accepts submission immediately (returns job/submission ID) |
| 2 | Background workers run code in containers |
| 3 | Results written to DB; client polls `GET /check/:id` |

**Submission flow (3 steps):**

1. API receives code + problemId + language → routes to language container
2. Worker invokes Docker `exec`, reads **stdout**; container **cannot make outbound network calls**
3. API stores Submission → returns to client

```text
Client  --POST /problems/:id/submit-->  API Server  -->  DB (Submissions)
                                              | run code
                                              v
                                    Docker Containers
                                    (Java / Python / JS Runtime Services)
```

> **Viva depth:** Full Kafka + worker flow in PART 2. Queue = Kafka or AWS SQS.

### FR-4: Live leaderboard

**Naive SQL (mention first, then optimize):**

```sql
SELECT userId, COUNT(DISTINCT problemId) AS numSolvedProblems,
       MIN(submissionTime) AS lastSolveTime
FROM submissions
WHERE competitionId = :competitionId AND passed = true
GROUP BY userId
ORDER BY numSolvedProblems DESC, lastSolveTime ASC;
```

**DynamoDB:** GSI with `competitionId` as partition key → group/sort in app memory.

Client polls every **~5 seconds**. **Progressive polling (Staff+):** 10s early contest, 2s final 30 minutes.

> Astute readers: naive approach loads DB significantly at 100K users × 5s polling.

---

## P0.6 — Potential Deep Dives

| # | Question | Viva depth in |
|---|----------|---------------|
| 1 | Isolation and security when running user code? | PART 2 §Step 4 |
| 2 | Optimize leaderboard fetching? | PART 3 §Step 4–5 |
| 3 | Scale to 100,000 contest users? | PART 3 §Step 6 |
| 4 | Run test cases across any language? | Below + PART 2 §Step 7 |

**Seniority tip:** Mid-level — interviewer leads deep dives. Senior/Staff+ — proactively flag weaknesses and propose fixes.

### Deep Dive 1 — Security (5 measures)

| # | Measure | Detail |
|---|---------|--------|
| 1 | Read-only filesystem | Mount code read-only; output to `/tmp`, deleted after |
| 2 | CPU/memory bounds | Kill container on exceed |
| 3 | ~5s timeout | Kill infinite loops |
| 4 | No network | VPC Security Groups + NACLs |
| 5 | Seccomp | Restrict dangerous syscalls |

**One-liner:** *"Docker containers with network limits, CPU/memory bounds, and execution timeout."*

### Deep Dive 2 — Redis Sorted Set Leaderboard

```text
Key: leaderboard:{competitionId}  |  Member: userId  |  Score: ranking metric
ZADD on passed submission  |  ZREVRANGE for top-K  |  ZREVRANK for user rank
```

Reads hit Redis; DB remains source of truth.

### Deep Dive 3 — Scale with Queue

```text
POST /submit → API Server → enqueue (SQS/Kafka) → Workers (auto-scaled) → Docker → DB + Redis
```

Benefits: no HTTP timeout, worker scaling on queue depth, retries on failure, burst buffering.

### Deep Dive 4 — Test Harness (Serialize Once, Harness Per Language)

Store one JSON test case set per problem. Each language has a harness: deserialize → call user function → compare output.

**Tree example (BFS serialization):** `[3, 9, 20, null, null, 15, 7]` → TreeNode. `TreeNode` file must exist in same directory as user code in container.

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val; self.left = left; self.right = right

class Solution:
    def maxDepth(self, root: TreeNode) -> int:
        if not root: return 0
        return 1 + max(self.maxDepth(root.left), self.maxDepth(root.right))
```

**One test case, one harness per language:**

![Multi-language test harness flow](./images/09-multi-language-test-harness.svg)

---

## P0.7 — Final Design (Interview Whiteboard)

```text
                    Client (Simple Monaco IDE)
            GET /problems  |  GET /problems/:id?language=
            POST /problems/:id/submit  |  GET /check/:id  |  GET /leaderboard/:compId
                                |
                    API Server (horizontally scaled)
                          /         \
                         v           v
              Primary DB (DynamoDB)   Redis (Leaderboard Sorted Set)
              Problem + Submissions         ↑ ZADD on passed solve
                        |
                   Message Queue (SQS / Kafka)
                        |
                   Workers (auto-scaled) → AWS Fargate / Docker
                   Java | Python | Javascript | X Runtime Services
                        |
                   Docker exec → stdout → Write Submission Data → DB + Redis

Security: read-only FS, CPU/RAM bounds, 5s timeout, VPC, seccomp
On the Box: test harnesses, TreeNode/ListNode pre-loaded, runtime deps
Client polls leaderboard ~5s (progressive: 2s/10s)
```

### Component Decision Table

| Component | Choice | Why |
|-----------|--------|-----|
| Architecture | Monolith first | Microservices overkill at this scale |
| Database | DynamoDB (or SQL) | Nest test cases; no complex joins |
| Execution | Docker / Fargate | Isolation + resource limits |
| Queue | SQS / Kafka | Long-running tasks + burst handling |
| Leaderboard | Redis Sorted Set | O(log N) rank; avoids DB hammering |
| Auth | JWT | Never pass userId in body |
| IDE | Monaco | In-browser coding |

### What Interviewers Expect

| Level | Demonstrate |
|-------|-------------|
| **Mid** | Client → API → DB; knows Docker needed; don't run code on API server |
| **Senior** | FR-sequential design; security measures; queue + Redis proactively |
| **Staff+** | Lambda vs Docker trade-offs; progressive polling; test harness; articulate complex design then simplify |

**Staff+ tip:** Mention microservices/event sourcing/WebSockets, then explain why monolith + queue + Redis wins at this scale.

### 30-Second Interview Revision

```text
Clarify FR(4) + NFR → Entities → APIs (with response types)
→ FR-1 list → FR-2 Monaco → FR-3 Docker+queue → FR-4 leaderboard+Redis
→ Deep dives: security, Redis, scaling, test harness → Final design
Never in body: userId, timestamp
```

---

# PART 1 — Problem Statement, Requirements, Scale Estimation & API Design

---

# 1. Introduction

If the professor asks,

> **"Design LeetCode."**

Start like this.

---

> **"Sir, today I will design an Online Coding Platform similar to LeetCode, HackerRank, or InterviewBit. The purpose of this system is to allow users to solve coding problems online, submit their code in different programming languages, execute it securely against hidden test cases, and immediately receive the result. The system should also support coding contests where thousands of users participate simultaneously, and a live leaderboard should display rankings in near real time."**

Notice something.

Immediately you explained

* what the system is
* who uses it
* biggest challenge

Professor becomes interested immediately.

---

# 2. What is an Online Judge?

Many students directly jump into architecture.

Don't do that.

Explain first.

Say

> **"An Online Judge is an automated system that evaluates programming solutions. A user writes code inside the browser, submits it, and the system automatically compiles, executes, and checks the output against hidden test cases. Finally, it returns whether the solution is correct or not."**

Simple.

---

# 3. Real Examples

Professor may ask

Which companies use this?

Say

```text
LeetCode

HackerRank

InterviewBit

CodeChef

Codeforces

AtCoder

Scaler Academy
```

All follow

almost

the same architecture.

---

# 4. Functional Requirements

Now say

> **"First, I will discuss the functional requirements."**

---

## User Management

Users should

* Register
* Login
* Update Profile

---

## Browse Problems

Users should see

```text
Easy

Medium

Hard
```

Problems.

They should also

filter by

```text
Arrays

Trees

Graphs

Dynamic Programming

Binary Search
```

---

## Open Problem

When user clicks

Two Sum

system shows

```text
Problem Statement

Constraints

Examples

Input

Output

Hints

Code Editor
```

---

## Code Editor

Users should

write code

inside browser.

Support

```text
C++

Java

Python

JavaScript

Go
```

---

## Run Code

There are two buttons.

First

Run.

This runs

only

sample test cases.

Purpose

User checks

whether logic works.

---

## Submit Code

Second

Submit.

This executes

all hidden test cases.

Purpose

Final evaluation.

---

## Show Result

Possible outputs

```text
Accepted

Wrong Answer

Compilation Error

Runtime Error

Time Limit Exceeded

Memory Limit Exceeded
```

---

## Contest Support

System should support

coding contests.

Example

Contest starts

9 PM.

Ends

10:30 PM.

Everyone

starts together.

---

## Live Leaderboard

During contest

users should see

current rankings.

---

## Submission History

Users should

see

all previous submissions.

---

## Discussion

(Optional)

Users

can

discuss problems.

---

# Viva Statement

Say

> **"The system should allow users to browse problems, solve them using an online code editor, execute sample test cases, submit final solutions, participate in coding contests, view live rankings, and maintain submission history."**

---

# 5. Non Functional Requirements

Now say

> **"Now I will discuss the non-functional requirements."**

---

## Availability

Platform

should work

24×7.

Students

from different countries

use it.

---

## Scalability

Millions

of submissions

daily.

Especially

during contests.

---

## Low Latency

Running code

should take

few seconds.

Nobody likes waiting.

---

## Reliability

Submission

should never disappear.

---

## Security

This is

MOST IMPORTANT.

Why?

Because

users

upload

their own code.

Maybe

someone writes

```cpp
while(true){}
```

Infinite loop.

Maybe

```cpp
delete all files
```

Dangerous.

Maybe

```cpp
Create 100000 threads
```

Crash server.

Therefore

security

is

highest priority.

---

Say

> **"Since the system executes user-generated code, security and isolation become the most critical non-functional requirements."**

This sentence

impresses

professors.

---

## Near Real-Time Leaderboard

Leaderboard

should update

within

2–5 seconds.

No need

for

instant updates.

---

## Availability vs Consistency

Professor asks

CAP Theorem.

Answer.

We choose

Availability.

Why?

Suppose

leaderboard

updates

after

2 seconds.

Fine.

Users

don't mind.

But

website

must never

go down.

Therefore

Availability

is more important.

---

Say

> **"For Online Judge systems, availability is preferred over strong consistency because slight delays in leaderboard updates are acceptable, but users should always be able to submit solutions."**

---

# 6. Scale Estimation

Never say

"I don't know."

Assume.

---

Suppose

```text
20 Million Users
```

Daily Active

```text
5 Million
```

Daily Submissions

```text
50 Million
```

Daily Problem Views

```text
200 Million
```

Competitions

```text
100,000 Users
```

at same time.

These are

reasonable numbers.

**Where does the "< 5 second" NFR actually go?**

![Capacity and latency budget](./images/01-capacity-latency-budget.svg)

Queue wait, container cold start, compilation, and hidden-test execution each eat part of the budget — during a contest spike, queue wait is the term that grows.

---

# 7. Read Heavy vs Write Heavy

Professor asks.

Read Heavy

or

Write Heavy?

Answer.

Normal days

Mostly

Read Heavy.

Users

read problems.

Example

```text
Problem Views

80%

Submissions

20%
```

During contests

Write Heavy.

Thousands

submit

at once.

Therefore

system

must handle

both.

---

# 8. Core Entities

Now explain

database objects.

---

## User

Stores

```text
User ID

Name

Email

Rating
```

---

## Problem

Stores

```text
Problem ID

Title

Difficulty

Description

Constraints

Test Cases
```

---

## Submission

Stores

```text
Submission ID

User ID

Problem ID

Language

Status

Execution Time

Memory

Submission Time
```

---

## Contest

Stores

```text
Contest ID

Start Time

End Time

Problems
```

---

## Leaderboard

Stores

```text
User Rank

Score

Solved Problems
```

---

# 9. API Design

Professor asks

APIs.

---

> **Two API styles in this handbook:**
> - **Interview APIs (PART 0)** — Hello Interview: response types, `GET /check/:id`, JWT security
> - **Production APIs (below)** — Extended viva set: separate Run/Submit paths

## Interview API Reference (System Design — see PART 0)

| Method | Endpoint | Response Type | Notes |
|--------|----------|---------------|-------|
| GET | `/problems?page=&limit=` | `Partial<Problem>[]` | List — id, title, level, tags only |
| GET | `/problems/:id?language=` | `Problem` | Full problem + code stub |
| POST | `/problems/:id/submit` | `Submission` | Body: `{ code, language }` — no userId |
| GET | `/check/:id` | `Submission` | Poll async submission status |
| GET | `/leaderboard/:competitionId` | `Leaderboard` | Paginated rankings |

**Never in request body:** `userId`, `submittedAt` — use JWT + server clock.

---

## Production / Viva API Set (Extended)

## Get Problems

```http
GET /problems?page=1&limit=100
```

Returns

problem list (paginated).

Supports

```text
Difficulty

Category

Page Number
```

---

## Get Problem

```http
GET /problem/{id}
```

Interview equivalent:

```http
GET /problems/:id?language=python
```

Returns

complete problem + language-specific code stub.

---

## Submit Code

```http
POST /submission
```

Interview equivalent:

```http
POST /problems/:id/submit  →  Submission
```

Request

```json
{
 "problemId": 101,
 "language":"Java",
 "code":"..."
}
```

Interview request (problem ID in path):

```json
{
 "language": "java",
 "code": "..."
}
```

---

## Run Code

```http
POST /run
```

Runs

only

sample test cases.

---

## Get Submission

```http
GET /submission/{id}
```

Interview async poll:

```http
GET /check/:id  →  Submission
```

Returns

status.

---

## Get Leaderboard

```http
GET /leaderboard/{contestId}
```

Interview equivalent:

```http
GET /leaderboard/:competitionId?page=1&limit=100  →  Leaderboard
```

Returns

current rankings.

---

# 10. Why Separate Run and Submit?

Professor asks.

Why two APIs?

Answer.

Run

↓

Sample Test Cases.

Fast.

Submit

↓

Hidden Test Cases.

Final Evaluation.

---

# 11. High Level Architecture

Draw this.

```text
                  User

                    │

                    ▼

             Load Balancer

                    │

                    ▼

              API Gateway

                    │

────────────────────────────────────────

Problem Service

Submission Service

Contest Service

Leaderboard Service

Execution Service

────────────────────────────────────────

          │

          ▼

       Kafka Queue

          │

          ▼

    Execution Workers

          │

          ▼

 Docker Sandbox

          │

          ▼

 SQL Database

 Redis Cache

 S3 Storage
```

This

is enough

for almost

every college viva.

---

# 12. End Part 1

End this section by saying:

> **"Till now, I have explained the problem statement, functional requirements, non-functional requirements, scale estimation, APIs, and the high-level architecture. Next, I will explain the most important part of the system, which is how user code is executed securely inside Docker containers and why queues like Kafka are required before code execution."**

---

# ⭐ Revision (1 Minute)

Remember this flow:

```text
User

↓

Open Problem

↓

Write Code

↓

Run

↓

Submit

↓

Execution Service

↓

Docker Sandbox

↓

Judge

↓

Store Result

↓

Leaderboard
```

Technologies:

| Component                   | Technology |
| --------------------------- | ---------- |
| User, Problems, Submissions | SQL        |
| Cache                       | Redis      |
| Queue                       | Kafka      |
| Code Execution              | Docker     |
| Files                       | S3         |

---

This covers **everything from the first half of the transcript** (requirements, entities, APIs, architecture, CAP discussion, and scale estimation) while explaining it in a viva-friendly way. It also incorporates the simplifications and interview guidance we developed together.

In **Part 2**, we'll go much deeper into the heart of the system:

* How code is executed inside Docker
* Why Docker instead of running code on the server
* AWS Lambda vs Docker Containers vs Virtual Machines
* Sandbox isolation
* CPU and memory limits
* Time Limit Exceeded (TLE)
* Memory Limit Exceeded (MLE)
* Compilation pipeline
* Complete request flow from clicking **Submit** until **Accepted**.

---

# PART 2 – Code Execution, Docker Sandbox, Security & Complete Request Flow

---

## Continue your viva like this

> **"Sir, till now I have explained the architecture and APIs. Now I will explain the most important part of the Online Judge, which is how user code is executed securely."**

---

# Step 1 — User Clicks Submit

Suppose

Kaif solves

```text
Two Sum
```

using Java.

He clicks

```text
Submit
```

The browser sends

```text
Problem ID

Language

Source Code
```

to

Submission Service.

---

## Question

Professor asks

Should Submission Service

execute the code?

Answer

No.

Because

execution

takes time.

Compilation

takes time.

Running

100 hidden test cases

takes time.

If Submission Service

does everything,

every request

will wait.

System

becomes slow.

---

## Solution

Submission Service

only stores

submission.

Example

```text
Submission ID

↓

SUB123456

↓

Status = Pending
```

Then

Submission Service

publishes

an event

to Kafka.

---

Say

> **"The Submission Service should return immediately after accepting the code. Actual execution is handled asynchronously by background workers."**

---

# Step 2 — Kafka Queue

Now explain.

Suppose

10,000 students

submit

during

a coding contest.

Should

all code

execute

immediately?

Impossible.

Need

Queue.

Imagine

a railway ticket counter.

People stand

in queue.

Similarly

every submission

stands

inside Kafka.

Example

```text
Submission 1

↓

Submission 2

↓

Submission 3

↓

Submission 4
```

Execution Workers

pick

one

submission

at a time.

---

Say

> **"Kafka acts as a buffer between submission and execution. It stores all incoming submissions and allows execution workers to process them independently."**

---

# Step 3 — Execution Worker

Now

Execution Worker

takes

Submission 1.

Question.

Can worker

run code

directly

on Linux server?

No.

Very dangerous.

---

Suppose

student writes

```cpp
while(true){}
```

Infinite loop.

CPU

becomes

100%.

---

Another student writes

```cpp
fork();
fork();
fork();
fork();
```

Millions

of processes

created.

Server

crashes.

---

Another writes

```cpp
delete("/etc/passwd");
```

System files

deleted.

Very dangerous.

---

Question

How to stop this?

---

# Step 4 — Docker Sandbox

Now explain

very slowly.

Imagine

a hotel.

Every guest

gets

his own room.

Guest

cannot

enter

other rooms.

Cannot

enter

manager office.

Cannot

change

hotel building.

Docker

works

exactly

like that.

Every submission

gets

its own

isolated environment.

Example

```text
Submission

↓

Docker Container

↓

Compile

↓

Execute

↓

Destroy
```

Once execution

finishes,

container

is deleted.

---

Say

> **"Every code submission is executed inside a Docker container. The container isolates the user program from the host operating system, preventing malicious code from affecting the server."**

---

# Step 5 — Why Docker?

Professor asks

Why Docker?

Why not Virtual Machine?

Answer

Virtual Machine

starts

very slowly.

Needs

its own

Operating System.

Consumes

more RAM.

Docker

shares

host OS.

Starts

within

milliseconds.

Much lighter.

---

Comparison

| Docker                   | Virtual Machine      |
| ------------------------ | -------------------- |
| Lightweight              | Heavy                |
| Fast Startup             | Slow Startup         |
| Less RAM                 | More RAM             |
| Shared OS                | Separate OS          |
| Perfect for Online Judge | Mostly Cloud Servers |

---

Say

> **"Docker containers are lightweight, start quickly, consume less memory, and are therefore ideal for executing millions of short-lived code submissions."**

**All 5 security measures in one picture:**

![Docker sandbox isolation](./images/02-docker-sandbox-isolation.svg)

---

# Step 6 — Compilation

Container

receives code.

Now

compile.

Example

Java

```text
javac Solution.java
```

C++

```text
g++ main.cpp
```

Python

No compilation.

Interpreter

runs directly.

---

Compilation fails?

Return

```text
Compilation Error
```

No need

to execute

test cases.

---

# Step 7 — Hidden Test Cases

Compilation

successful.

Now

run

hidden test cases.

Question

Why hidden?

Suppose

problem

contains

2 sample tests.

Student

hardcodes

answers.

Example

```cpp
if(input==5)
print(10);
```

Looks correct.

Fails

real tests.

Therefore

system

uses

100+

hidden test cases.

---

Say

> **"Hidden test cases ensure that users cannot hardcode solutions and that the algorithm works for all possible inputs."**

---

# Step 8 — Time Limit Exceeded

Professor asks

What is

Time Limit Exceeded?

Answer

Suppose

problem

allows

```text
2 Seconds
```

Student writes

```cpp
while(true){}
```

Program

never ends.

Container

waits

2 seconds.

Automatically

kills process.

Returns

```text
Time Limit Exceeded
```

---

# Step 9 — Memory Limit Exceeded

Suppose

problem

allows

```text
256 MB RAM
```

Student writes

```cpp
int arr[1000000000];
```

Needs

4 GB.

Container

kills program.

Returns

```text
Memory Limit Exceeded
```

---

# Step 10 — Runtime Error

Compilation

successful.

Program starts.

Then

```cpp
int x=5/0;
```

or

```cpp
NullPointerException
```

Program crashes.

Return

```text
Runtime Error
```

---

# Step 11 — Wrong Answer

Program

runs successfully.

No errors.

But

Output

doesn't match.

Expected

```text
10
```

Actual

```text
12
```

Return

```text
Wrong Answer
```

---

# Step 12 — Accepted

Compilation

Successful

↓

All Hidden Tests Passed

↓

Time within Limit

↓

Memory within Limit

Return

```text
Accepted
```

---

# Step 13 — Store Result

Execution Worker

sends result

to Result Service.

SQL stores

```text
Submission ID

Status

Execution Time

Memory Used

Language

Timestamp
```

Submission Status

changes

```text
Pending

↓

Running

↓

Accepted
```

That's only the happy path — the full state machine has several terminal branches:

![Submission status state machine](./images/05-submission-state-machine.svg)

---

# Step 14 — Redis

Professor asks

Why Redis?

Answer.

Problem Statements

rarely change.

Popular Problems

can be cached.

Leaderboard

also cached.

Sessions

stored.

Example

```text
Popular Problems

↓

Redis

↓

1 ms
```

instead of

SQL.

---

# Step 15 — Complete Request Flow

Now explain

entire story.

Say

> **"When the user clicks Submit, the request first reaches the API Gateway, which forwards it to the Submission Service. The Submission Service creates a submission record with status Pending and immediately publishes an event to Kafka. An Execution Worker consumes this event and creates a Docker container. Inside the container, the code is compiled and executed against hidden test cases while enforcing CPU, memory, and execution time limits. The result is then sent to the Result Service, stored in SQL, and returned to the user."**

---

# Architecture

Draw this.

```text
User

↓

API Gateway

↓

Submission Service

↓

Kafka

↓

Execution Worker

↓

Docker Container

↓

Compile

↓

Run Hidden Tests

↓

Result Service

↓

SQL

↓

Return Result
```

**Same flow, as a sequence diagram (shows what's synchronous vs asynchronous):**

![End-to-end submission sequence](./images/04-end-to-end-submission-sequence.svg)

---

# Cross Question

Professor asks

Why Kafka?

Answer

> **"Compilation and execution are slow operations. Kafka allows the Submission Service to respond immediately while execution happens asynchronously in the background."**

---

# Cross Question

Why Docker?

Answer

> **"Docker isolates user code, preventing malicious programs from accessing the operating system or affecting other users. It also allows us to enforce CPU, memory, and execution limits."**

---

# Cross Question

Why not execute directly?

Answer

> **"Executing code directly is unsafe because users may submit malicious programs, infinite loops, or memory-intensive applications that could crash the server."**

---

# Cross Question

Suppose

Execution Worker

crashes.

What happens?

Answer

> **"The submission is still stored in Kafka. Another worker can consume the same message and continue execution. Therefore, no submission is lost."**

---

# Cross Question

Can one Docker container execute multiple users' code?

Answer

No.

Every submission

gets

its own

container.

After execution

container

is destroyed.

This guarantees

security

and

isolation.

---

# End this part

Say

> **"So the most critical part of an Online Judge is secure code execution. Instead of executing user code directly on the server, every submission is placed into Kafka, processed by execution workers, and executed inside isolated Docker containers with strict CPU, memory, and time limits. This architecture ensures security, scalability, and reliability while supporting millions of submissions every day."**

---

## ⭐ One-Minute Revision

Remember this sequence:

```text
Write Code
      ↓
Submit
      ↓
Submission Service
      ↓
Kafka Queue
      ↓
Execution Worker
      ↓
Docker Container
      ↓
Compile
      ↓
Hidden Test Cases
      ↓
Accepted / WA / TLE / MLE / RE
      ↓
Store in SQL
      ↓
Return Result
```

This covers the **heart of the Online Judge system** and is the part professors most commonly focus on because it tests your understanding of **security, asynchronous processing, and scalable execution**.

In **Part 3**, we'll cover:

* Live leaderboard architecture
* Redis Sorted Sets
* Contest mode
* Polling vs WebSockets
* Scaling execution workers
* SQL schema
* Complete database design
* How LeetCode handles 100,000+ simultaneous contest submissions
* Final viva script (15–20 minutes end-to-end)

---

# PART 3 – Leaderboard, Contest Mode, Redis, Scaling & Database Design

---

## Continue your viva like this

> **"Sir, till now I have explained how code is executed securely. Now I will explain how coding contests, live leaderboards, and large-scale submissions are handled."**

---

# Step 1 — Coding Contest

Suppose

LeetCode starts

Weekly Contest.

Time

```text
9:00 PM
```

Contest Ends

```text
10:30 PM
```

Now imagine

100,000 users

start coding

at exactly

9 PM.

Question.

Can

one server

handle everything?

No.

Need

multiple servers.

Load Balancer

distributes

users

among

many API servers.

---

Say

> **"During contests, traffic increases significantly because thousands of users submit solutions simultaneously. Therefore, multiple application servers behind a Load Balancer are required."**

---

# Step 2 — Submission Spike

Normally

Suppose

```text
100 submissions/sec
```

During contest

```text
20,000 submissions/sec
```

Question.

Should

Submission Service

stop accepting requests?

No.

Submission Service

only stores

submission

and pushes

to Kafka.

Kafka acts

like a buffer.

Even if

Execution Workers

are busy,

Kafka stores

remaining submissions.

Later

workers

process them.

---

# Step 3 — Contest Leaderboard

Professor asks

How does leaderboard work?

Imagine

Contest

contains

4 problems.

```text
A

B

C

D
```

Kaif solves

A

↓

100 Points

Then

B

↓

200 Points

Total

```text
300
```

Leaderboard

updates.

---

Question.

Should SQL

sort

100,000 users

after

every submission?

Very expensive.

---

## Solution

Redis Sorted Set

Redis has

special data structure

called

Sorted Set.

Example

```text
Kaif

↓

350

Rahul

↓

420

Ali

↓

300

John

↓

500
```

Redis

automatically

keeps

highest score

on top.

No sorting

required.

---

Say

> **"Redis Sorted Sets are used for leaderboards because they automatically maintain elements in sorted order based on score, allowing ranking queries in milliseconds."**

---

# Step 4 — Why Redis?

Professor asks

Why Redis?

Not SQL?

Suppose

100,000 users.

Every second

scores change.

SQL

must

sort

again

and again.

Very expensive.

Redis

already

maintains

sorted order.

Very fast.

**How a solve turns into a rank update:**

![Leaderboard update flow via Redis Sorted Set](./images/07-leaderboard-redis-sequence.svg)

---

# Step 5 — Live Leaderboard

Question.

User

should see

latest ranking.

How?

Two options.

---

## Option 1

Polling

Browser asks

every

5 seconds.

```text
Browser

↓

Leaderboard?

↓

Server

↓

Updated Rank
```

Simple.

Works.

But

wastes requests.

---

## Option 2

WebSocket

Better.

Server

keeps

connection open.

Whenever

rank changes

Server pushes

new rank.

No polling.

---

Say

> **"For small contests, polling every few seconds is acceptable. For large-scale contests with frequent updates, WebSockets provide lower latency and reduce unnecessary requests."**

---

# Step 6 — Scaling Execution Workers

Suppose

Contest begins.

Normally

```text
10 Workers
```

Enough.

Contest starts.

Need

```text
100 Workers
```

Cloud

creates

more workers.

Kafka

automatically

distributes

submissions.

After contest

workers

reduce.

This is called

Horizontal Scaling.

---

Say

> **"Execution Workers can be scaled horizontally. Since Kafka stores all pending submissions, new workers can start consuming messages immediately without affecting the application."**

**Partitioned topic + consumer group + autoscaler, in one picture:**

![Kafka queue and autoscaling worker pool](./images/06-kafka-autoscaling-workers.svg)

---

# Step 7 — SQL Database Design

Professor asks

Which tables?

---

## User Table

```text
UserID

Name

Email

Rating

Country
```

---

## Problem Table

```text
ProblemID

Title

Difficulty

Description

Constraints
```

---

## Submission Table

```text
SubmissionID

UserID

ProblemID

Language

Status

Execution Time

Memory Used

Submitted At
```

---

## Contest Table

```text
ContestID

Start Time

End Time
```

---

## Contest Problems

```text
ContestID

ProblemID
```

---

## Leaderboard

Usually

stored

inside Redis.

Can

periodically

backup

to SQL.

**All entities and relationships in one diagram** (consolidates the field lists from P0.3, Part 1 §8, and this section):

![Online Judge entity-relationship diagram](./images/08-er-diagram.svg)

---

# Step 8 — Why SQL?

Professor asks

Why SQL?

Answer.

Because

Users

Problems

Submissions

have

relationships.

Need

joins.

Need

transactions.

Need

constraints.

---

# Step 9 — S3 Storage

Question.

Should

Problem Images

be stored

inside SQL?

No.

Store

inside

S3.

SQL stores

only

URL.

Example

```text
Image URL

↓

S3
```

---

# Step 10 — Analytics

Now

suppose

10 million

submissions

every day.

Company

wants

statistics.

Example

Most Solved Problem

Average Acceptance

Top Languages

Should

SQL

calculate

every time?

No.

Kafka

already

has

every submission.

Analytics Service

consumes

Kafka.

Stores

reports.

---

Say

> **"Kafka allows multiple services such as analytics, recommendations, and notifications to consume submission events independently without affecting the submission pipeline."**

---

# Step 11 — Notifications

Suppose

Contest

finishes.

Need

Email.

Certificate.

Badges.

Contest Service

doesn't send emails.

Instead

Kafka

publishes

```text
Contest Finished
```

Notification Service

sends

Email.

---

# Step 12 — Complete Architecture

Draw this.

```text
                    User

                      │

                      ▼

               Load Balancer

                      │

                      ▼

                API Gateway

                      │

 ┌──────────────┬──────────────┬─────────────┐

 ▼              ▼              ▼

Problem     Submission     Contest

Service      Service        Service

                  │

                  ▼

               Kafka Queue

                  │

      ┌───────────┴───────────┐

      ▼                       ▼

Execution Worker       Analytics Worker

      │

      ▼

Docker Sandbox

      │

      ▼

Result Service

      │

      ▼

SQL Database

Redis Leaderboard

S3
```

Enough

for interview.

---

# Step 13 — Complete Flow

Say

> **"When the contest starts, users submit their solutions through the Submission Service. Every submission is stored in Kafka. Execution Workers consume these submissions and execute them securely inside Docker containers. Results are stored in SQL, while Redis updates the leaderboard instantly using Sorted Sets. Kafka simultaneously sends submission events to Analytics and Notification services. This architecture allows the platform to process thousands of submissions every second while keeping the system responsive."**

---

# Cross Question

Professor asks

Suppose

Execution Worker

dies

while executing code.

Answer.

Submission

still exists

inside Kafka.

Another worker

can execute it.

No submission

is lost.

---

# Cross Question

Professor asks

Suppose

Redis crashes.

Leaderboard?

Answer.

Redis

is only

cache.

Periodic backup

exists

inside SQL.

Redis

rebuilds

leaderboard

from SQL

or

submission history.

---

# Cross Question

Professor asks

Can one Docker

execute

100 submissions?

Answer.

No.

One submission

↓

One Docker Container.

After execution

Container destroyed.

This provides

security

and

isolation.

---

# Cross Question

Professor asks

Why Kafka?

Why not

RabbitMQ?

Answer.

> **"Kafka is optimized for extremely high throughput and event streaming. Online Judge systems generate millions of submission events, making Kafka a better choice. RabbitMQ is more suitable for traditional task queues where throughput requirements are lower."**

---

# Cross Question

Professor asks

Why Redis Sorted Set?

Answer.

> **"Leaderboards require frequent score updates and ranking queries. Redis Sorted Sets maintain data in sorted order automatically, allowing top-k and rank operations in milliseconds."**

---

# End this part

Say

> **"So the Online Judge architecture separates submission, execution, storage, and leaderboard into independent services. Kafka handles asynchronous communication, Docker provides secure code execution, SQL stores permanent data, Redis maintains real-time leaderboards, and S3 stores static assets. This design ensures security, scalability, fault tolerance, and supports coding contests with hundreds of thousands of concurrent users."**

---

# ⭐ Professor's Favourite Question

**Professor:** *"Why do we use Docker instead of AWS Lambda?"*

**Best Answer:**

> **"AWS Lambda is suitable for short-lived stateless functions, but an Online Judge requires complete control over the execution environment, including compiler versions, custom runtime libraries, strict CPU and memory limits, network isolation, and support for multiple programming languages. Docker provides this flexibility and isolation, making it a better choice for code execution."**

This answer is at the level expected in **good college vivas** and many **SDE-1 backend interviews** because it explains the **trade-off**, not just the technology.

---

# PART 4 – Hidden Test Cases, Output Comparison, Plagiarism Detection & Fault Tolerance

---

## Continue your viva like this

> **"Sir, till now I have explained how the code reaches the execution service and runs inside Docker containers. Now I will explain how the system actually decides whether the submitted solution is correct and how it prevents cheating."**

---

# Step 1 — Test Cases

Every coding problem has

test cases.

There are two types.

First,

Sample Test Cases.

These are shown

to the user.

Example

```text
Input

2 7 11 15

Target = 9

Output

0 1
```

Students can use these

to verify

their logic.

---

Second,

Hidden Test Cases.

These are **not visible**.

Example

```text
Large Input

Negative Numbers

Duplicate Values

Edge Cases

Empty Arrays

Maximum Constraints
```

The user never sees them.

---

Professor asks

Why hidden?

Answer

Suppose

I show

all test cases.

Student writes

```cpp
if(input==1)
return 5;

if(input==2)
return 10;
```

without solving

the actual problem.

This is called

Hardcoding.

Hidden test cases

prevent this.

---

Say

> **"Sample test cases help users debug their solution, while hidden test cases verify whether the algorithm works for all possible inputs. Hidden test cases prevent hardcoded solutions."**

---

# Step 2 — Where are Test Cases Stored?

Professor asks

Should

1000 test cases

be stored

inside SQL?

Answer

No.

Imagine

10,000 problems.

Each problem

contains

100 hidden test cases.

Some test cases

are huge.

Storing them

inside SQL

makes database

very large.

Instead

Store

test case files

inside

Object Storage.

Example

Amazon S3.

SQL stores only

```text
Problem ID

↓

S3 URL
```

Execution Worker

downloads

the test case

only when required.

---

Say

> **"Large hidden test cases are stored in Object Storage such as Amazon S3. The database stores only metadata and file locations."**

---

# Step 3 — Code Execution

Now

Execution Worker

reads

one test case.

Example

Input

```text
5

1 2 3 4 5
```

Program runs.

Output

```text
15
```

Worker stores

student output.

---

Question

How does

system know

whether answer

is correct?

---

# Step 4 — Output Comparator

Simple problems

are easy.

Expected Output

```text
15
```

Student Output

```text
15
```

Accepted.

---

Now

Suppose

Student Output

```text
15
```

Expected

```text
15
```

Accepted.

Easy.

---

But

Suppose

Student Output

```text
15

```

(extra newline)

Should

system reject?

No.

Comparator

ignores

extra spaces

new lines

tabs.

It compares

actual values.

---

Say

> **"The Output Comparator normalizes whitespace before comparing results so that formatting differences do not incorrectly mark a correct solution as wrong."**

---

# Step 5 — Custom Checker

Professor asks

Can every problem

use

normal comparison?

Answer

No.

Example

N Queens.

Many answers

are correct.

Example

Sudoku.

Many solutions

possible.

Graph Coloring.

Different

correct outputs.

Need

Custom Checker.

Instead of

checking

exact output,

system

runs

another program.

Example

```text
Student Output

↓

Custom Checker

↓

Valid?

↓

Accepted
```

---

Say

> **"For problems with multiple valid outputs, the platform uses a custom checker program instead of direct string comparison."**

---

# Step 6 — Plagiarism Detection

Now

suppose

Contest.

Rahul

copies

Kaif's code.

How detect?

Question.

Should

system compare

text?

No.

Rahul changes

variable names.

Example

```cpp
int a;
```

becomes

```cpp
int number;
```

Looks different.

Logic

same.

---

Instead

convert code

into

AST.

Abstract Syntax Tree.

Example

Both programs

become

same tree.

Now

system

calculates

Similarity Score.

Example

```text
Kaif

↓

98%

Rahul
```

Marked

for review.

---

Professor asks

Tool?

Answer

MOSS.

Measure Of Software Similarity.

Used by

many universities.

---

Say

> **"Instead of comparing source code text directly, plagiarism detection tools analyze the program structure using techniques such as Abstract Syntax Trees or MOSS, making them resistant to simple variable renaming."**

![Plagiarism detection pipeline](./images/10-plagiarism-detection-pipeline.svg)

---

# Step 7 — Anti-Cheating

Contest mode.

Students

shouldn't cheat.

System

may detect

Browser Switching.

Copy Paste.

Multiple Accounts.

Same IP.

Same Device.

Very similar

submission timing.

Very similar

execution pattern.

Flag

for review.

---

# Step 8 — Execution Logs

Every submission

creates logs.

Example

```text
Compilation Time

Execution Time

Memory Used

Container ID

Worker ID

Exit Code
```

Useful

for debugging.

---

# Step 9 — Fault Tolerance

Professor asks

Suppose

Execution Worker

crashes

while running code.

Answer.

Submission

still exists

inside Kafka.

No acknowledgement

was sent.

Kafka

gives

same submission

to another worker.

No submission

lost.

---

# Step 10 — Suppose Docker Crashes

Answer.

Container

dies.

Worker

reports failure.

Submission

returns

to queue.

Another worker

creates

new container.

Execution

starts again.

---

# Step 11 — Suppose SQL Crashes

Can

execution continue?

Temporary.

Yes.

Kafka

stores events.

Workers

continue

processing.

Once

SQL

recovers,

pending results

are written.

Large systems

also use

SQL Replicas

for availability.

---

# Step 12 — Suppose Kafka Crashes

Professor asks.

Very good question.

Answer.

Kafka

stores

multiple copies

of every message.

This is called

Replication.

If

Broker 1

fails,

Broker 2

becomes leader.

System

continues.

---

Say

> **"Kafka replicates messages across multiple brokers. Therefore, failure of a single broker does not result in data loss."**

**All four failure scenarios from Steps 9–12, side by side:**

![Fault-tolerance / failure-mode matrix](./images/11-fault-tolerance-matrix.svg)

---

# Step 13 — Complete Evaluation Flow

Now explain

whole story.

Say

> **"When the user submits code, the Submission Service stores the submission and publishes an event to Kafka. An Execution Worker consumes the event, creates a Docker container, downloads the hidden test cases from object storage, compiles the program, executes all test cases, and compares the output using either a normal comparator or a custom checker. The final result is stored in SQL and returned to the user. During contests, plagiarism detection and anti-cheating mechanisms run in the background to identify suspicious submissions."**

---

# Cross Question

Professor asks

Why S3?

Answer

> **"Hidden test cases are large files and rarely change. Storing them in SQL would unnecessarily increase database size. Object Storage is cheaper, scalable, and designed for large files."**

---

# Cross Question

Professor asks

Why Custom Checker?

Answer

> **"Some problems have multiple valid outputs. Therefore exact string comparison is not sufficient, and a custom checker validates the correctness of the output."**

---

# Cross Question

Professor asks

How do universities detect copied assignments?

Answer

> **"They commonly use tools like MOSS, which compare the logical structure of programs instead of only comparing text."**

---

# Cross Question

Professor asks

Suppose

100 workers

become busy.

What happens?

Answer

> **"Kafka temporarily stores incoming submissions. As soon as workers become free or new workers are added, they continue processing the queued submissions."**

---

# End this part

Say

> **"So the evaluation process consists of secure execution, hidden test case validation, output comparison, plagiarism detection, and fault-tolerant processing. Object Storage stores test cases, Kafka manages asynchronous execution, Docker provides isolation, SQL stores submission results, and Redis accelerates frequently accessed data. Together, these components enable the platform to evaluate millions of submissions securely and efficiently."**

---

## ⭐ Interview Tip (Very Important)

If you notice, the **Online Judge** combines concepts from almost every system we've already studied:

* **Netflix** → Object Storage (S3) for hidden test cases and assets.
* **WhatsApp** → Kafka for asynchronous event processing.
* **Uber** → Horizontal scaling of workers under heavy load.
* **Amazon** → SQL for transactional data and Redis for caching.
* **YouTube Recommendation** → Analytics pipeline and event collection from user actions.

That's the biggest lesson in HLD: **new systems are rarely built from completely new ideas—they are built by combining proven building blocks in different ways.** That's exactly what interviewers want to see in your reasoning.

---

# FINAL PART – Microservices, Autoscaling, Monitoring, Security, CI/CD & Final Viva

---

## Continue your viva like this

> **"Sir, till now I have explained how the system executes code securely and evaluates submissions. Finally, I will explain how the system is deployed, monitored, secured, and scaled in production."**

---

# Step 1 — Why Microservices?

Professor asks

Why not

one big application?

Imagine

everything

inside

one application.

```text
Login

↓

Problems

↓

Submission

↓

Execution

↓

Contest

↓

Leaderboard
```

Now

suppose

Execution Service

becomes slow.

Whole application

becomes slow.

Suppose

Leaderboard crashes.

Entire website

goes down.

Very bad.

---

Instead

split

into

independent services.

```text
API Gateway

↓

Problem Service

↓

Submission Service

↓

Execution Service

↓

Contest Service

↓

Leaderboard Service

↓

Notification Service
```

Each service

can scale

independently.

---

Say

> **"Microservices improve scalability, fault isolation, and independent deployment. If one service experiences high traffic or fails, the remaining services continue functioning."**

---

# Step 2 — Autoscaling

Professor asks

Contest starts.

Normally

10 workers.

Contest begins.

100,000 users submit.

What happens?

Cloud

automatically

creates

more workers.

Example

```text
10 Workers

↓

50 Workers

↓

100 Workers

↓

500 Workers
```

After contest

traffic reduces.

Cloud

removes

extra workers.

This saves money.

---

Say

> **"Execution workers scale horizontally depending on submission load. During contests, additional workers are created automatically, and after traffic decreases they are removed to reduce infrastructure cost."**

---

# Step 3 — Load Balancer

Question

Why Load Balancer?

Suppose

100,000 users.

One server

cannot handle

all requests.

Load Balancer

distributes traffic.

```text
          Load Balancer

      /        |        \

Server 1   Server 2   Server 3
```

If

Server 2

crashes

Load Balancer

stops sending

requests

to it.

---

Say

> **"The Load Balancer distributes incoming traffic across multiple servers and performs health checks so that failed servers do not receive new requests."**

---

# Step 4 — Monitoring

Professor asks

How do engineers know

system is failing?

Need monitoring.

Monitor

```text
CPU Usage

Memory Usage

Submission Queue

Kafka Lag

Docker Failures

Error Rate

Response Time
```

If

CPU

becomes

95%

Alert.

If

Kafka Queue

contains

1 Million submissions

Alert.

If

Database

becomes slow

Alert.

Engineers

investigate.

---

Say

> **"Production systems continuously monitor CPU usage, memory usage, request latency, queue length, and error rates so that failures can be detected before users are affected."**

---

# Step 5 — Logging

Every request

creates logs.

Example

```text
Submission ID

User ID

Execution Time

Worker ID

Container ID

Status

Timestamp
```

Suppose

student complains

"My submission disappeared."

Logs

help engineers

trace

entire request.

---

# Step 6 — Rate Limiting

Professor asks

Suppose

one user

submits

1000 programs

every second.

Server

crashes.

Need

Rate Limiter.

Example

```text
Maximum

30 submissions/minute
```

Extra requests

rejected.

---

Say

> **"Rate limiting prevents abuse by restricting the number of requests a user can make within a given time period."**

---

# Step 7 — Authentication

Before

submitting code

user

must login.

API Gateway

checks

JWT Token.

If valid

allow request.

Else

reject.

---

# Step 8 — Authorization

Authentication

means

Who are you?

Authorization

means

What are you allowed to do?

Example

Contest

not started.

User

cannot

submit code.

Admin

can create

new problems.

Normal user

cannot.

---

# Step 9 — Database Indexing

Professor asks

How can SQL

search

50 million submissions

quickly?

Use Index.

Index

on

```text
SubmissionID

UserID

ProblemID

ContestID
```

Searching

becomes

milliseconds.

Without index

database

scans

entire table.

---

# Step 10 — CI/CD

Professor asks

How do engineers

deploy

new version

without stopping

website?

Answer.

Use

Rolling Deployment.

Example

10 servers.

Update

one server.

Test.

Update

next server.

Users

never notice.

Website

never stops.

---

# Step 11 — Fault Tolerance

Professor asks

Suppose

Execution Worker crashes.

Answer.

Kafka

still stores

submission.

Another worker

executes it.

---

Suppose

Redis crashes.

Answer.

Redis

only caches.

Leaderboard

can be rebuilt

from SQL

or submission history.

---

Suppose

SQL crashes.

Answer.

Primary

fails.

Replica

takes over.

Application

continues.

---

Suppose

Docker crashes.

Answer.

Worker

creates

new container.

Execution

starts again.

---

# Step 12 — Cost Optimization

Professor asks

Docker container

for every submission.

Isn't that expensive?

Answer.

Docker Images

are pre-built.

Only

small container

starts.

Execution

finishes

within seconds.

Container

destroyed.

This minimizes cost.

---

# Step 13 — Security

Professor asks

Can Docker

access internet?

Normally

No.

Container

cannot

access

```text
Internet

Host Files

Database

Operating System
```

Everything

is isolated.

This prevents

malicious programs.

---

# Step 14 — Final Architecture

Draw this.

```text
                     User

                       │

                       ▼

                Load Balancer

                       │

                       ▼

                 API Gateway

                       │

 ┌─────────────┬──────────────┬─────────────┐

 ▼             ▼              ▼

Problem     Submission      Contest

Service      Service         Service

                       │

                       ▼

                    Kafka

                       │

          ┌────────────┴────────────┐

          ▼                         ▼

Execution Workers          Analytics Workers

          │

          ▼

Docker Sandbox

          │

          ▼

Compilation

          │

          ▼

Hidden Test Cases (S3)

          │

          ▼

Output Comparator

          │

          ▼

Result Service

          │

          ▼

SQL Database

Redis Leaderboard

Notification Service
```

**Rendered version of the same architecture — the canonical diagram for this whole handbook:**

![Full system architecture](./images/03-full-system-architecture.svg)

This architecture

is enough

for almost

every interview.

---

# Final Complete Flow

Now

explain

whole story.

Say

> **"When a user submits code, the request first reaches the API Gateway. After authentication, the Submission Service creates a submission record and publishes an event to Kafka. Execution Workers consume the event and create an isolated Docker container. The source code is compiled and executed against hidden test cases stored in Object Storage. The Output Comparator verifies correctness, while CPU, memory, and execution time limits ensure secure execution. The final result is stored in SQL, Redis updates the leaderboard, Kafka notifies analytics and notification services, and the response is returned to the user."**

---

# Decision Table

| Component      | Choice           | Why?                      | Why Not?                          |
| -------------- | ---------------- | ------------------------- | --------------------------------- |
| Database       | SQL              | ACID, Relations           | MongoDB lacks joins               |
| Cache          | Redis            | Fast cache, Leaderboard   | SQL slower                        |
| Queue          | Kafka            | Millions of submissions   | Direct calls block execution      |
| Code Execution | Docker           | Secure isolation          | VM is heavier                     |
| Storage        | S3               | Hidden test cases, images | SQL not for large files           |
| Communication  | REST             | Client communication      | gRPC mainly for internal services |
| Leaderboard    | Redis Sorted Set | Fast ranking              | SQL sorting expensive             |

---

# Most Important Cross Questions

### Why Docker?

> Docker isolates user code and allows CPU, memory, and execution limits. It is lightweight and starts quickly compared to virtual machines.

---

### Why Kafka?

> Code execution takes time. Kafka decouples submission from execution, allowing the Submission Service to respond immediately while workers process submissions asynchronously.

---

### Why Redis?

> Redis caches frequently accessed data and maintains live leaderboards using Sorted Sets, providing millisecond performance.

---

### Why SQL?

> User accounts, problems, submissions, and contest data are relational and require ACID transactions.

---

### Why S3?

> Hidden test cases and problem assets are large files. Object Storage is cheaper and more scalable than storing them inside a database.

---

### Why Hidden Test Cases?

> They prevent users from hardcoding answers and verify correctness on edge cases.

---

### Why Output Comparator?

> It ignores insignificant formatting differences and supports custom checkers for problems with multiple valid answers.

---

### Why Microservices?

> Independent scaling, fault isolation, and separate deployment.

---

### Why Rate Limiting?

> Prevents abuse and protects the platform from excessive submissions.

---

### Why Autoscaling?

> Coding contests create sudden traffic spikes. Autoscaling adds execution workers dynamically and removes them when demand decreases.

---

# One-Minute Revision

```text
User
    ↓
API Gateway
    ↓
Submission Service
    ↓
Kafka
    ↓
Execution Worker
    ↓
Docker Container
    ↓
Compile
    ↓
Hidden Test Cases (S3)
    ↓
Output Comparator
    ↓
SQL
    ↓
Redis Leaderboard
    ↓
Notification
```

---

# Final Viva Conclusion

End exactly like this:

> **"To conclude, an Online Judge is designed using a microservice architecture. The Submission Service accepts user code and publishes events to Kafka. Execution Workers securely execute code inside Docker containers against hidden test cases stored in Object Storage. SQL stores users, problems, and submissions, Redis maintains fast leaderboards and caching, and Kafka enables asynchronous communication between services. The platform is highly scalable, fault tolerant, secure, and capable of supporting millions of submissions and large coding contests."**

---

# ⭐ Online Judge HLD Status: **100% Complete (Viva + System Design Interview)**

This handbook now covers:

* **PART 0 — Hello Interview system design flow** (entities, APIs with response types, FR-by-FR design, deep dives, final design)
* Problem Statement
* Functional & Non-Functional Requirements
* Scale Estimation
* API Design (interview + production)
* High-Level Architecture
* Request Flow
* Kafka & Asynchronous Processing
* Docker & Sandbox Execution
* Hidden Test Cases
* Output Comparison & Custom Checkers
* TLE, MLE, Runtime Errors
* Contest Mode & Leaderboards
* Redis Sorted Sets
* SQL Schema & Indexing
* Object Storage (S3)
* Autoscaling
* Monitoring & Logging
* Authentication & Authorization
* Rate Limiting
* CI/CD
* Fault Tolerance
* Decision Matrix
* Professor Cross Questions
* Complete Viva Script
* One-Minute Revision

> **Single source of truth:** Use **02** for both viva and system design interviews.

This is now **complete** and at the same level of detail as the Netflix, WhatsApp, Uber, and YouTube Recommendation handbooks we've built.

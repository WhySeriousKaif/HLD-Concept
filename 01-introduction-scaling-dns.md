# Lecture 1 — Introduction to High Level Design, Scaling, DNS, and Load Balancing

## Why High Level Design Exists

Before HLD, the course covered DSA, frontend, backend, database design, and Low Level Design. DSA optimizes time and space complexity inside a single program. It answers which algorithm and data structure make code faster and use less memory. DSA does not answer whether code is maintainable, extensible, or easy for many developers to extend. Those questions belong to LLD, where the focus shifts from functions to classes, responsibilities, communication patterns, inheritance versus composition, interfaces, and design patterns. The goal of LLD is maintainable, extensible, structured code.

HLD zooms out further. You stop worrying about how classes are implemented and start asking how entire servers and systems should be organized so the application stays available, scales with traffic, keeps data consistent and durable, and gives users low latency. HLD is the study of designing systems that are scalable, available, durable, consistent, and fast at the architecture level.

---

## Latency and Why Architecture Matters

Latency is the time between sending a request and receiving a response. When you open Google Maps, internal APIs fetch data; the delay you feel is latency. Optimizing code helps, but requests also travel through networks, load balancers, caches, and databases. Architecture affects latency as much as algorithms do, which is why HLD treats both as first-class concerns.

---

## DSA Versus HLD — The Petabyte Sorting Example

Consider sorting words in a file alphabetically. For a small file you read into RAM, sort with a library function, and write back. That is a DSA problem. At one petabyte scale the file cannot fit in one machine's RAM or on one disk. Data must spread across thousands of servers. The question is no longer which sorting algorithm to use but how to sort data distributed across many machines while handling corruption, heterogeneous hardware, server failure, and network failure. That is HLD.

In large-scale design, the first questions are how to access, store, distribute, retrieve, and protect data—not which algorithm runs once data is in memory.

---

## Challenges in Distributed Systems

When data lives on many machines, data-related failures appear: corrupted disks, damaged blocks, machines dying mid-processing. Server-related issues appear because not every machine has the same RAM, CPU, or cores; an algorithm tuned for one box may perform poorly on another. Network-related issues appear because even healthy servers can fail to communicate due to latency, packet loss, or temporary disconnections. Distributed systems depend on the network, so network failure is a constant design constraint.

The Zomato case study illustrates that failures are often infrastructure, hardware, networking, or environmental—not application bugs. Engineers saw certain servers go down for four to five minutes every morning between 8:30 and 10:30 AM without correlation to traffic, promotions, city-wise orders, or code defects. HLD teaches you to look beyond code at the whole system.

---

## Durability, Availability, and Consistency

Durability means data should never be lost permanently. Even if a disk, server, or entire data center fails, backups and replicas must allow recovery. Availability means the system stays reachable no matter how many users connect or how many servers fail. Consistency means users see correct, synchronized data across the system. Large-scale design constantly balances these three with latency and cost.

---

## What HLD Focuses On

Instead of code, HLD focuses on clients, application servers, database servers, caches, networks, and load balancers, and on how they interact to build scalable systems. HLD is conceptually harder than LLD because every problem and use case differs; patterns must be adapted rather than applied mechanically. There is rarely one correct answer. Intuition comes from case studies, real architectures, and repeated estimation practice.

Topics in the course include load balancing, caching, SQL versus NoSQL, microservices, queueing systems (Kafka, RabbitMQ, ActiveMQ), and full case studies such as social feeds, chat, and ticket booking. HLD output is architecture diagrams, component interactions, scalability strategies, and trade-offs—not class diagrams and production code. Most HLD systems cannot be built at full scale in a classroom because millions of users and thousands of servers require infrastructure only large companies operate; the course focuses on architectural reasoning.

---

## The Delicious Bookmarking Story and Vertical Scaling

Around 2003, Joshua built del.icio.us: login, save bookmark, retrieve bookmark. It went viral. Initially everything ran on one machine with roughly 40 GB disk and 512 MB RAM—the app, database, OS, and personal files together.

Assume one million bookmark saves per day. Each URL is about 1 KB on average. That is about 1 GB per day. On 40 GB storage, the machine fills in roughly 35–38 days after accounting for the OS. HLD teaches estimation instead of guessing "a few weeks."

Joshua could vertically scale—buy a bigger machine with 500 GB and more RAM. That only postpones failure from ~40 days to ~500 days; storage still eventually fills. Vertical scaling means increasing one machine's capacity (RAM, CPU, disk). It is simple and can improve performance on one box, but it is expensive, hits physical limits, creates a single point of failure, and cannot scale forever.

---

## Horizontal Scaling and New Questions

Horizontal scaling adds more machines, each with modest capacity. Storage grows by adding servers; cost is lower and growth is practically unlimited. But new questions appear immediately: how to distribute data (by user, region, URL, or chunk), how to find a user's data, what happens when a new server joins, what happens when a server dies, and how servers communicate safely. The core problem becomes distributing requests and data efficiently—which leads to load balancing.

---

## DNS, ICANN, and Why the Internet Does Not Call ICANN Directly

Users type domain names like google.com; computers use IP addresses. DNS (Domain Name System) maps domain names to IP addresses. When you type a domain, the browser asks DNS for the IP, then connects to that server.

ICANN maintains the global registry of domain names and addresses. Users typically register through providers like GoDaddy, which update the central registry. If every user contacted ICANN for every lookup, ICANN would become a single point of failure for the entire internet. Instead, distributed DNS servers worldwide hold copies of mappings. ISPs and large tech companies run DNS infrastructure so lookups happen nearby, reducing latency and load on ICANN. If one DNS server fails, others continue—DNS is distributed, not a single bottleneck.

When Joshua had one server, del.icio.us pointed to one IP. With horizontal scaling he has Server 1, 2, 3, 4—which IP should DNS return? Random IPs break sticky access: a user who saved data on Server 1 might hit Server 2 on the next request and see nothing. Questions multiply: data distribution strategy, remembering where data lives, failure recovery, adding servers without massive reshuffling, and fair load distribution. The answer is a load balancer sitting between users and application servers, deciding which server handles each request while exposing one entry point to the world.

---

## Load Balancer — Introduction

A load balancer receives traffic first and routes it to backend servers. It helps distribute requests evenly, prevent overload on one machine, redirect traffic away from failed servers, scale by adding backends, and use all servers efficiently. DNS typically points to the load balancer's IP, not to individual app servers.

Lecture 1 ends with the shift from code-level thinking to system-level thinking: scalability, availability, consistency, durability, latency, vertical versus horizontal scaling, distributed failure modes, DNS and ICANN's role, and load balancers as the gateway to scalable multi-server designs. The next lectures detail how load balancers route traffic—including consistent hashing—and how caching reduces latency across the stack.

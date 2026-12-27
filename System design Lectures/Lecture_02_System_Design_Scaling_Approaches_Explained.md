# Lecture 2: Scaling Approaches (Building Up an Architecture)
### Detailed Revision Notes (System Design Masterclass, Umer Farooq)

> **How this lecture works:** We start with the simple web-services design from Lecture 1 and fix its problems **one approach at a time**. Every approach solves something, and every approach introduces a new trade-off.
>
> Each topic has: **Theory → Diagram → Key takeaways → Interview corner**

---

## Table of Contents
0. [Recap: Things to Keep in Mind](#0-recap-things-to-keep-in-mind)
1. [Approach 2: API Gateway (+ Forward vs Reverse Proxy)](#1-approach-2-api-gateway)
2. [Approach 3: Load Balancers](#2-approach-3-load-balancers)
3. [Approach 4: Database Scalability](#3-approach-4-database-scalability)
4. [Approach 5: Microservices (SAGA, Orchestration vs Choreography)](#4-approach-5-microservices)
5. [Approach 6: Asynchronous Services & Queues](#5-approach-6-asynchronous-services--queues)
6. [Approach 7: Caching](#6-approach-7-caching)
7. [Approach 8: Compression](#7-approach-8-compression)
8. [Approach 9: CDN](#8-approach-9-cdn-content-delivery-network)
9. [Approach 10: Regional / Global Routing](#9-approach-10-regional--global-routing)
10. [Wrap-up: Full E-commerce Architecture](#10-wrap-up-putting-it-all-together)
11. [Latency Numbers Every Engineer Should Know](#11-latency-numbers-every-engineer-should-know)
12. [Final Revision Cheat Sheet](#12-final-revision-cheat-sheet)

---

## 0. Recap: Things to Keep in Mind

Every approach in this lecture is judged against these goals from Lecture 1:

| Goal | Question to ask |
|---|---|
| **Availability** | Does the system stay up if one part dies? |
| **Performance** | Response time, latency (P50/P99), throughput: does it stay fast under load? |
| **Fault tolerance** | Can a fault happen without becoming a failure? |
| **RPO / RTO** | How much data can we lose, and how fast can we recover? |

Where we left off (Approach 1):

```
┌─────────┐   ┌─────────┐   ┌──────────────────────────────┐   ┌──────┐
│ Browser │──►│ Web App │──►│ Users | Catalog | Payment ... │──►│  DB  │
└─────────┘   └─────────┘   └──────────────────────────────┘   └──────┘
                                                              SPOF 💥
Problems: no single entry point, one server per service, shared DB = SPOF,
          latency, no caching, complexity
```

---

## 1. Approach 2: API Gateway

### Theory

With many services, clients (web, mobile app, partners) would need to know the address of every service, and every service would need its own authentication, rate limiting and TLS. That's duplicated work and a security mess.

An **API Gateway** is a **single point of access** that sits in front of all services and handles the **cross-cutting concerns** (things every service needs) in one place.

```
                       ┌────────────────────────────────────────┐
 Web app ─────┐        │              API GATEWAY               │
 Mobile app ──┼──────► │ 1. TLS termination (HTTPS → HTTP)      │
 Partner API ─┘        │ 2. Authentication / Authorization      │
                       │ 3. Rate limiting / throttling          │
                       │ 4. Request routing                     │
                       │ 5. Logging, metrics, trace IDs         │
                       │ 6. Request/response transformation     │
                       └──┬──────────┬──────────┬──────────┬────┘
                          ▼          ▼          ▼          ▼
                      /users    /catalog    /orders    /payment
                     Service    Service     Service    Service
```

### What each responsibility means

| Responsibility | Meaning |
|---|---|
| **Single point of access** | Clients know one URL (`api.shop.com`); internal structure is hidden |
| **Authentication** | Verify who the caller is (JWT, OAuth token, API key) once, at the edge |
| **Rate limiting** | Limit requests per user/IP (e.g. 100 req/min) to stop abuse, bots and DDoS |
| **Request routing** | `/orders/*` → Order Service, `/users/*` → User Service |
| **TLS termination** | Decrypt HTTPS at the gateway so internal services don't each manage certificates |
| **Observability** | Central logs, metrics and correlation IDs for distributed tracing |

### Cons of an API Gateway
- **It can become a SPOF**: run multiple gateway instances behind a load balancer.
- **Extra hop = extra latency** (usually a few ms).
- **Bottleneck risk**: keep it light. Never put heavy business logic in the gateway.

Examples: AWS API Gateway, Kong, NGINX, Apigee, Envoy.

### Forward Proxy vs Reverse Proxy

A **proxy** is a middleman between client and server. The question is: **whose side is it on?**

```
FORWARD PROXY (works for the CLIENT)

 ┌────────┐                                         ┌──────────┐
 │Client A│──┐                                      │ google   │
 └────────┘  │    ┌───────────────┐    Internet     ├──────────┤
 ┌────────┐  ├───►│ Forward Proxy │ ───────────────►│ facebook │
 │Client B│──┘    └───────────────┘                 ├──────────┤
 └────────┘     servers see the PROXY's IP,         │ youtube  │
                not the client's                    └──────────┘

REVERSE PROXY (works for the SERVER)

                                    ┌───────────────┐    ┌──────────┐
 ┌────────┐       Internet          │               │───►│ Server 1 │
 │ Client │ ───────────────────────►│ Reverse Proxy │───►│ Server 2 │
 └────────┘                         │               │───►│ Server 3 │
            client sees only the    └───────────────┘    └──────────┘
            PROXY, not the servers
```

| | Forward proxy | Reverse proxy |
|---|---|---|
| Sits in front of | Clients | Servers |
| Hides | Client identity | Server identity / structure |
| Used for | Corporate internet filtering, anonymity (VPN-like), caching for a company network, bypassing geo-blocks | Load balancing, TLS termination, caching, security, compression |
| Who configures it | Client side / organization | Server owner |
| Examples | Squid, corporate proxy | NGINX, HAProxy, Cloudflare, API Gateway |

> **API Gateway, Load Balancer and CDN are all types of reverse proxy.**

### Key takeaways
- API Gateway = single entry point for auth, rate limiting, routing, TLS, logging.
- Keep it thin; scale it horizontally so it isn't a SPOF.
- Forward proxy protects/represents clients; reverse proxy protects/represents servers.

### Interview corner

**Q: Why use an API Gateway in a microservices architecture?**
A: To give clients one entry point and handle cross-cutting concerns (authentication, rate limiting, TLS termination, routing, logging) centrally instead of duplicating them in every service. It also decouples clients from internal service structure, so services can be split or moved without changing clients.

**Q: Difference between a forward proxy and a reverse proxy?**
A: A forward proxy acts on behalf of clients: servers see the proxy instead of the client (e.g. corporate proxy). A reverse proxy acts on behalf of servers: clients see the proxy instead of the backend servers (e.g. NGINX load balancer).

**Q: Can the API Gateway become a bottleneck?**
A: Yes, if it does heavy processing or runs as a single instance. Keep it stateless and lightweight, run multiple instances behind a load balancer, and push heavy work to backend services.

**Q: API Gateway vs Load Balancer?**
A: A load balancer distributes traffic across instances of the same service. An API Gateway routes requests to different services and adds API features like authentication and rate limiting. In practice they are often used together.

---

## 2. Approach 3: Load Balancers

### Theory: Vertical vs Horizontal Scaling

When one server can't handle the load, there are two options:

```
VERTICAL SCALING (scale UP)            HORIZONTAL SCALING (scale OUT)
Make the machine bigger                 Add more machines

   ┌────┐         ┌──────────┐          ┌────┐      ┌────┐┌────┐┌────┐┌────┐
   │4 CPU│  ──►   │ 64 CPU   │          │ S1 │ ──►  │ S1 ││ S2 ││ S3 ││ S4 │
   │8 GB │        │ 512 GB   │          └────┘      └────┘└────┘└────┘└────┘
   └────┘         └──────────┘
```

| | Vertical | Horizontal |
|---|---|---|
| How | Bigger CPU/RAM/disk | More servers |
| Simplicity | Very simple, no code change | Needs load balancer, stateless design |
| Limit | Hardware ceiling | Practically unlimited |
| Fault tolerance | Still one machine = SPOF | One dies, others continue |
| Downtime to scale | Often needs restart | Add servers live |
| Cost curve | Big machines get very expensive | Many cheap commodity machines |

**Horizontal scaling needs a load balancer** to spread traffic across servers.

### Stateful vs Stateless servers

```
STATEFUL ❌ (hard to scale)                STATELESS ✅ (easy to scale)

 User ──► LB ──► Server 1                  User ──► LB ──► any server
                 (session/cart                               │
                  stored in memory)                          ▼
                                                    ┌────────────────┐
 Next request goes to Server 2                      │ Shared store   │
 → "Your cart is empty?!" 😠                         │ (Redis / DB)   │
                                                    │ sessions, carts│
                                                    └────────────────┘
```

- **Stateful**: the server remembers client data (session) in its own memory. The next request must go to the same server. If it dies, the session is lost.
- **Stateless**: the server keeps nothing between requests; state lives in a shared store (Redis, DB) or in the request (JWT token). **Any server can handle any request**, so adding/removing servers is easy.

**Sticky sessions** (session affinity): the LB always sends a user to the same server. It's a workaround for stateful apps, but it causes uneven load and losing sessions when a server dies. Prefer stateless.

### Load balancer architecture

```
                       ┌──────────────────┐
     Users ──────────► │  Load Balancer   │ ◄── itself redundant
                       │ (Active/Passive) │     (2 LBs + floating IP)
                       └───┬─────┬─────┬──┘
           health check ✅ │     │ ✅  │ ❌ (failed health check
                           ▼     ▼     ▼     → no traffic sent)
                        ┌────┐┌────┐┌────┐
                        │ S1 ││ S2 ││ S3 │
                        └────┘└────┘└────┘
```

### Types of load balancing (by routing rule)

| Type | How it decides | Example use |
|---|---|---|
| **Region-based (Geo)** | Based on user's location | Pakistani users → Dubai region, EU users → Frankfurt |
| **IP-based / Hash-based** | `hash(client IP) % N` → same client always hits same server | Sticky sessions, caching locality |
| **Path-based** | URL path | `/images/*` → image servers, `/api/*` → API servers |
| **Header / host-based** | Domain or header | `admin.shop.com` vs `shop.com` |

**Layer 4 vs Layer 7 load balancers:**
- **L4 (transport)**: routes by IP and port only. Very fast, doesn't read the request content. (AWS NLB)
- **L7 (application)**: reads HTTP (URL, headers, cookies), so it can do path-based routing. Slightly slower, much smarter. (AWS ALB, NGINX)

### Health checks

The LB regularly pings each server (e.g. `GET /health` every 10 seconds). If a server fails a few checks in a row, the LB stops sending it traffic. When it recovers, it's added back. **This is what makes horizontal scaling fault-tolerant.**

### Load balancing algorithms

| Algorithm | How it works | Good for | Weakness |
|---|---|---|---|
| **Round Robin** | S1 → S2 → S3 → S1... in turn | Identical servers, similar requests | Ignores current load; one slow request piles up |
| **Weighted Round Robin** | Bigger servers get more turns | Mixed server sizes | Still ignores live load |
| **Least Connections** | Send to server with fewest active connections | Long-lived or uneven requests (WebSockets, uploads) | Needs to track connections |
| **Least Response Time** | Send to server responding fastest (and fewest connections) | Latency-sensitive apps | More monitoring overhead |
| **IP Hash** | `hash(IP) % N` | Session affinity | Uneven if many users share an IP; adding servers reshuffles |
| **Random** | Pick randomly | Simple, large clusters | Can be uneven in short term |

```
Round Robin:        req1→S1  req2→S2  req3→S3  req4→S1 ...

Least Connections:  S1: ████ 4 active
                    S2: █ 1 active      ◄── next request goes here
                    S3: ███ 3 active
```

### Key takeaways
- Vertical = bigger machine (simple, limited, SPOF). Horizontal = more machines (needs LB, scales far).
- Make servers **stateless**; keep state in Redis/DB.
- LB types: geo, IP/hash, path. L4 = fast/dumb, L7 = smart.
- Health checks remove dead servers automatically.
- Algorithms: round robin, least connections, least response time, IP hash.

### Interview corner

**Q: Vertical vs horizontal scaling: which would you choose?**
A: Start vertical for simplicity when load is small (especially for databases). Move to horizontal when you need fault tolerance or exceed hardware limits. For stateless web/app servers, horizontal is the default because it also removes the SPOF.

**Q: Why should application servers be stateless?**
A: So any server can handle any request. That allows the load balancer to distribute freely, lets us add or remove servers anytime (autoscaling), and means a server crash doesn't lose user sessions. State goes into a shared store like Redis or a database.

**Q: Which load balancing algorithm for a chat app with WebSockets?**
A: Least connections, because WebSocket connections are long-lived and round robin would ignore how many open connections each server is already holding.

**Q: What is the difference between L4 and L7 load balancing?**
A: L4 routes using IP and port without inspecting content, so it's very fast. L7 understands HTTP and can route by URL path, host or headers, terminate TLS and do smarter routing, at slightly higher cost.

**Q: Isn't the load balancer itself a SPOF?**
A: It can be, so it's deployed redundantly: an active-passive pair sharing a floating/virtual IP, or managed cloud load balancers that are distributed across availability zones. DNS can also spread traffic across multiple LBs.

---

## 3. Approach 4: Database Scalability

### Theory

Now app servers scale horizontally, but **all of them hit one database**. It becomes the bottleneck and the SPOF.

```
 ┌────┐┌────┐┌────┐┌────┐┌────┐
 │ S1 ││ S2 ││ S3 ││ S4 ││ S5 │   ← easy to add
 └─┬──┘└─┬──┘└─┬──┘└─┬──┘└─┬──┘
   └─────┴─────┼─────┴─────┘
               ▼
          ┌─────────┐
          │   DB    │   ← overloaded, SPOF 💥
          └─────────┘
```

**Option 1: Vertical scaling** of the DB (more CPU, RAM, faster SSD). Simple and often the right first step, but it has a ceiling and is still a SPOF.

### Read replicas (for read-heavy systems)

Most systems are **read-heavy**: e-commerce users browse 100 products for every 1 they buy. So we copy the database:

```
                 WRITES                         READS
   App servers ──────────► ┌──────────┐
                           │ PRIMARY  │
                           │ (Leader) │
                           └────┬─────┘
                 replication    │  (copies every change)
            ┌───────────────────┼────────────────────┐
            ▼                   ▼                    ▼
      ┌──────────┐        ┌──────────┐         ┌──────────┐
      │ Replica 1│        │ Replica 2│         │ Replica 3│ ◄─── App servers
      │(Follower)│        │(Follower)│         │(Follower)│      read from these
      └──────────┘        └──────────┘         └──────────┘
```

### Worked example from class: 100K read QPS

```
Read traffic   = 100,000 QPS
One DB handles ≈ 10,000–25,000 read QPS (depends on query, hardware)

If one replica handles ~25,000 QPS:
Replicas needed = 100,000 / 25,000 = 4 replicas (+1 extra for safety/failover)
```

Writes still go to **one primary**, so read replicas scale **reads only**. Write scaling needs sharding (partitioning data across multiple primaries) or multi-leader setups.

### Leader–Follower (Primary–Replica) replication

- **Leader** accepts all writes.
- **Followers** receive a copy of every change (from the leader's log) and serve reads.
- If the leader dies, a follower is **promoted** to leader (failover).

### Synchronous vs Asynchronous replication

```
SYNCHRONOUS                                   ASYNCHRONOUS

Client ─write─► Leader                        Client ─write─► Leader
                  │──copy──► Follower           ◄──"OK"──────── │ (immediately)
                  │◄──ack────                                   │──copy──► Follower
Client ◄──"OK"────│  (only after follower acks)                 (later, ms–seconds)
```

| | Synchronous | Asynchronous |
|---|---|---|
| Write latency | Higher (waits for follower) | Low |
| Data loss if leader dies | **None** (RPO = 0) | Possible: recent writes not yet copied |
| Availability | If follower is down/slow, writes block | Writes continue even if followers lag |
| Consistency | Followers always up to date | **Eventual consistency** (replication lag) |
| Used for | Banking, payments | Social media, catalogs, most web apps |

**Semi-synchronous** (common in practice): one follower is synchronous (guaranteed copy), others are asynchronous.

### Eventual consistency & replication lag

With async replication, a follower may be slightly behind the leader.

```
t=0   User updates profile name to "Ali"   → written to LEADER
t=1   User refreshes page                  → read from FOLLOWER (not updated yet)
      Shows old name "Ahmed" 😕
t=2   Follower catches up                  → shows "Ali" ✅  (eventually consistent)
```

**Fix: Read-your-own-writes consistency.** After a user writes something, read *their own* data from the leader for a short time (e.g. 10 seconds), or track the version they wrote.

Example from class: **MS Teams profile picture**: change your picture and others may still see the old one for a while. That's eventual consistency in action, and it's acceptable for that feature.

### Failover: automatic vs human-in-the-loop

When the leader dies, a follower must become the new leader.

| | Automatic failover | Human-in-the-loop (manual) |
|---|---|---|
| Speed (RTO) | Seconds | Minutes to hours |
| Risk | May promote wrongly (false alarm from network blip) → split brain | Slower but a human verifies |
| Used when | High availability needed | Critical data where wrong failover is worse than downtime |

Problems with automatic failover:
- How long should we wait before declaring the leader dead? Too short → unnecessary failovers. Too long → longer downtime.
- With async replication, the new leader may be missing the old leader's last writes → **data loss**.

### The Split-Brain problem

```
   Network partition ✂️
 ┌──────────────┐   ✂️   ┌──────────────┐
 │  LEADER A    │   ✂️   │  Follower B   │ "I can't reach A... A must be dead!
 │ (still alive,│   ✂️   │   promotes    │  I'm the leader now!"
 │ taking writes)│  ✂️   │   itself →    │
 └──────────────┘   ✂️   │  LEADER B     │
   writes: order#1   ✂️  └──────────────┘
                          writes: order#1 (different!)

   TWO leaders accepting different writes → conflicting, corrupted data 💥
```

**Split brain** = two nodes both believe they are the leader. Both accept writes, the data diverges, and merging it later is painful or impossible.

**Solutions:**
- **Quorum / majority voting**: a node can only be leader if a majority of nodes agree (e.g. 2 of 3). In a partition, only one side can have the majority. (This is why clusters use odd numbers: 3, 5, 7.)
- **Consensus algorithms**: Raft, Paxos (used by etcd, ZooKeeper).
- **Fencing / STONITH** ("Shoot The Other Node In The Head"): forcibly shut down the old leader or block its writes using fencing tokens.
- **Witness node** in a third location to break ties.

### Multi-leader / multi-region (e.g. EU + Dubai)

If users are in both Europe and the Middle East, a single leader in one region means high write latency for the other.

```
        EU users                                  Dubai users
           │                                           │
           ▼                                           ▼
   ┌──────────────┐    bidirectional async    ┌──────────────┐
   │  LEADER (EU) │ ◄───── replication ─────► │LEADER (Dubai)│
   │ accepts writes│                          │accepts writes│
   └──────────────┘                           └──────────────┘
      low latency locally ✅                    low latency locally ✅
                    ⚠ but both can write the SAME record → CONFLICT
```

**Pros:** low write latency per region, survives a full region outage, can help with data residency.
**Cons:** **write conflicts** and inconsistency.

Example conflict: a user in EU and an admin in Dubai edit the same product price at the same time: EU sets 100, Dubai sets 120. Which wins?

### Conflict resolution strategies

| Strategy | How | Downside |
|---|---|---|
| **Last Write Wins (LWW)** | Keep the write with the latest timestamp | Silently loses data; clocks can drift |
| **Region/leader priority** | One region always wins | Unfair, loses writes |
| **Merge** | Combine values (e.g. union of cart items) | Only works for some data types |
| **CRDTs** | Data structures designed to merge automatically (counters, sets) | Limited data types, complex |
| **Application/user resolution** | Store both versions, ask app/user to choose | Complex UX |
| **Avoid conflicts** | Route each user's writes always to their "home" region | Best option when possible |

**Real example: AWS DynamoDB Global Tables**: multi-region, multi-active tables; each region accepts writes and replicates to others asynchronously, typically using **last-writer-wins** conflict resolution.

### Database scaling summary

```
Simple ──────────────────────────────────────────────────────► Complex
Vertical   →   Read replicas   →   Sharding     →   Multi-leader / multi-region
(bigger DB)    (scale reads)       (scale writes)   (global low latency, conflicts)
```

### Key takeaways
- Read replicas scale reads; writes still go to one leader.
- Sync replication = no data loss, slower writes. Async = fast, eventual consistency, possible data loss.
- Failover can be automatic (fast, risky) or manual (safe, slow).
- Split brain = two leaders; prevented by quorum, consensus (Raft/Paxos), fencing.
- Multi-leader = low latency globally but write conflicts (LWW, merge, CRDTs, avoid conflicts).

### Interview corner

**Q: Your database is overloaded with reads. What do you do?**
A: First add caching (Redis) for hot data and optimize queries/indexes. Then add read replicas and route reads to them, keeping writes on the primary. Accept eventual consistency for reads, or use read-your-own-writes for user-specific data.

**Q: Sync vs async replication: which for a banking app?**
A: Synchronous (or semi-synchronous), because RPO must be near zero: a confirmed transaction can never be lost. We accept higher write latency for durability.

**Q: What is split brain and how do you prevent it?**
A: When a network partition causes two nodes to both believe they are the leader, both accept writes and data diverges. Prevent it with quorum-based leader election (majority required), consensus algorithms like Raft, fencing tokens, and odd-sized clusters.

**Q: What is replication lag and how does it affect users?**
A: The delay between a write on the leader and that write appearing on followers. Users may read stale data, e.g. not seeing their own just-posted comment. Fix with read-your-own-writes (read from leader after writing), monotonic reads (stick a user to one replica), or synchronous replication where needed.

**Q: How do multi-region databases handle write conflicts?**
A: Options include last-write-wins by timestamp (simple but can lose data), merging with CRDTs, application-level resolution, or avoiding conflicts by assigning each record/user a home region. DynamoDB Global Tables uses last-writer-wins.

**Q: Why do clusters usually have an odd number of nodes?**
A: For majority voting. With 3 nodes you need 2 for quorum and can tolerate 1 failure; with 4 nodes you need 3 and can still only tolerate 1 failure. Odd numbers give the same fault tolerance with fewer machines and avoid ties.

---

## 4. Approach 5: Microservices

### Theory

**Microservices** = split the application into small, independent services, each owning one business capability **and its own database**.

```
                         ┌─────────────┐
           Clients ────► │ API Gateway │
                         └──────┬──────┘
         ┌──────────────┬───────┴──────┬──────────────┐
         ▼              ▼              ▼              ▼
   ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐
   │  Order    │  │  Payment  │  │ Inventory │  │   Notify  │
   │  Service  │  │  Service  │  │  Service  │  │  Service  │
   └─────┬─────┘  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘
         ▼              ▼              ▼              ▼
     [Order DB]    [Payment DB]   [Inventory DB]   [Notify DB]
     
   Each service: own code, own DB, own team, own deployment
```

### Monolith vs Microservices

| | Monolith | Microservices |
|---|---|---|
| Deployment | One big deploy | Deploy each service independently |
| Scaling | Scale whole app | Scale only what's busy (e.g. Catalog on sale day) |
| Failure | One bug can crash everything | Failure can be isolated (if designed well) |
| Tech stack | One stack | Each service can choose its own |
| Teams | Everyone in one codebase | Small teams own services |
| Transactions | Easy (one DB, ACID) | **Hard**: data spread across DBs |
| Debugging | Easy, one process | Hard: needs distributed tracing |
| Network | In-process calls (fast) | Network calls (latency, failures) |

### The big problem: transactions across services

Placing an order touches several services:

```
1. Order Service:     create order
2. Payment Service:   charge customer
3. Inventory Service: reserve stock
4. Shipping Service:  schedule delivery
```

In a monolith, this is one ACID transaction: all or nothing. With microservices, each step uses **a different database**. What if payment succeeds but inventory has no stock? We can't just "rollback" across 4 databases.

(Two-Phase Commit (2PC) exists, but it locks resources across services, is slow, and blocks if the coordinator fails, so it's generally avoided in microservices.)

### The SAGA pattern

A **SAGA** is a sequence of **local transactions**. Each service does its own step and publishes an event/result. If a step fails, the saga runs **compensating transactions** to **undo** the previous steps.

```
HAPPY PATH
 [Create Order] ──► [Charge Payment] ──► [Reserve Stock] ──► [Ship] ──► ✅ Done

FAILURE at "Reserve Stock" (out of stock)
 [Create Order] ──► [Charge Payment] ──► [Reserve Stock ❌]
        ▲                  ▲                    │
        │                  │                    │ trigger compensation
        │          [REFUND payment] ◄───────────┘
  [CANCEL order] ◄─────────┘
```

**Compensating transaction** = a business action that semantically undoes a previous step:

| Step | Compensating transaction |
|---|---|
| Create order | Cancel order |
| Charge payment | Refund payment |
| Reserve stock | Release stock |
| Send email "Order confirmed" | Send email "Order cancelled" (you can't un-send an email!) |

Important: Sagas give **eventual consistency**, not ACID isolation. For a short time, the system may show an order as "pending" while steps run. Every step and compensation should be **idempotent** (safe to retry).

### Orchestration vs Choreography (two ways to run a saga)

**Orchestration**: a central **orchestrator** tells each service what to do (like a conductor of an orchestra).

```
                     ┌────────────────────────┐
                     │   ORDER ORCHESTRATOR    │
                     │ (knows the whole flow)  │
                     └──┬────────┬────────┬────┘
            1. charge   │ 2. reserve      │ 3. ship
                        ▼        ▼        ▼
                  [Payment] [Inventory] [Shipping]
              each replies success/fail to the orchestrator,
              which decides next step or compensation
```

**Choreography**: no central controller. Each service **listens for events** and reacts (like dancers who know their moves).

```
 [Order Svc] ──"OrderCreated"──► Event Bus ──► [Payment Svc]
                                                    │
               ◄──────────"PaymentDone"─────────────┘
 Event Bus ──► [Inventory Svc] ──"StockReserved"──► Event Bus ──► [Shipping Svc]

 On failure: [Inventory] ──"StockFailed"──► [Payment] refunds, [Order] cancels
```

| | Orchestration | Choreography |
|---|---|---|
| Control | Central orchestrator | Decentralized, event-driven |
| Visibility | Easy to see whole flow in one place | Flow is spread across services, harder to trace |
| Coupling | Services coupled to orchestrator | Services loosely coupled |
| SPOF risk | Orchestrator (must be made HA) | No central SPOF |
| Best for | Complex flows with many steps | Simple flows with few services |
| Tools | AWS Step Functions, Temporal, Camunda | Kafka, SNS/SQS, EventBridge |

### Key takeaways
- Microservices = small independent services, each with its own DB.
- Benefit: independent scaling, deployment, teams. Cost: distributed transactions, network failures, complexity.
- SAGA = chain of local transactions + compensating transactions on failure.
- Orchestration = central conductor (clear, but central). Choreography = events (loose, but harder to trace).

### Interview corner

**Q: How do you handle a transaction that spans multiple microservices?**
A: Use the SAGA pattern: break it into local transactions in each service, and on failure execute compensating transactions (refund, release stock, cancel order) in reverse. It gives eventual consistency. Steps must be idempotent and the saga state should be persisted so it can resume after crashes.

**Q: Why not use two-phase commit (2PC)?**
A: 2PC locks resources across all participants until the coordinator commits, which hurts latency and availability. If the coordinator fails mid-way, participants can stay blocked. Many modern databases and message brokers also don't support it across services.

**Q: Orchestration or choreography: which would you choose for an e-commerce checkout?**
A: Orchestration, because checkout has many steps, strict ordering and complex compensation logic. A central orchestrator (e.g. Temporal or Step Functions) makes the flow visible and easy to debug. For simple reactions like "send an email when an order ships," choreography with events is fine.

**Q: When should you NOT use microservices?**
A: For small teams, early-stage products or MVPs. The operational overhead (deployment pipelines, monitoring, distributed debugging, network failures) outweighs the benefits. Start with a well-structured modular monolith and split later.

---

## 5. Approach 6: Asynchronous Services & Queues

### Theory: Sync vs Async

**Synchronous**: the caller sends a request and **waits** for the result before doing anything else.
**Asynchronous**: the caller hands off the work (usually into a queue) and **moves on immediately**; the work is processed later.

```
SYNCHRONOUS (caller waits for everything)

User ─► Order Svc ─► Payment (300ms) ─► Email (500ms) ─► Invoice PDF (1200ms)
◄──────────────────── total ≈ 2000 ms ─────────────────────────────────── 😩
If Email service is down → the whole order fails ❌

ASYNCHRONOUS (caller does only critical work, rest goes to a queue)

User ─► Order Svc ─► Payment (300ms) ─► put "OrderPlaced" in QUEUE ─► reply ✅
◄──────────── total ≈ 350 ms ────────────►
                                        │
                     ┌──────────────────┴───────────────┐
                     ▼                                  ▼
               Email worker                     Invoice worker
             (processes later)                 (processes later)
If Email service is down → messages wait in the queue, sent when it recovers ✅
```

| | Synchronous | Asynchronous |
|---|---|---|
| Response time | Sum of all steps | Only the critical steps |
| Coupling | Tight: if a downstream is down, caller fails | Loose: queue absorbs outages |
| Complexity | Simple | Needs queues, retries, monitoring, eventual consistency |
| Good for | Things the user must wait for (login, payment authorization, search) | Emails, notifications, reports, video processing, analytics |

### Queues as buffers (absorbing spikes)

Traffic is spiky (flash sales, Eid sales, viral posts). Without a queue, spikes hit the service directly and overload it. A queue **buffers** the spike so workers process at a steady rate.

```
Incoming traffic                       Processing rate
   ▲                                        ▲
   │      █                                 │
   │     ███        spike                   │
   │    █████                               │ ████████████████████  steady
   │ ▂▂███████▂▂▂▂                          │
   └──────────────► time                    └──────────────────► time

  Producers ──► [ ▇▇▇▇▇▇▇▇▇▇ QUEUE ▇▇▇▇▇▇ ] ──► Workers (fixed capacity)
                 queue grows during spike,
                 drains after it ends
```

This is called **load leveling**. Monitor **queue depth / lag**: if it keeps growing, add more workers (autoscale on queue length).

**Dead Letter Queue (DLQ):** if a message fails processing many times (e.g. 5 retries), move it to a separate DLQ so it doesn't block the queue. Engineers inspect DLQ messages later.

### Apache Kafka

Kafka is a **distributed event streaming platform**: think of it as a durable, append-only **log** that many producers write to and many consumers read from.

```
                         KAFKA CLUSTER
                 ┌───────────────────────────────────┐
                 │ Topic: "orders"                   │
 Producers ────► │  Partition 0: [0][1][2][3][4][5]► │ ───► Consumer Group A
 (Order Svc)     │  Partition 1: [0][1][2][3]►       │      (Payment service)
                 │  Partition 2: [0][1][2][3][4]►    │      C1 ← P0, C2 ← P1, C3 ← P2
                 └───────────────────────────────────┘
                                                      ───► Consumer Group B
                                                           (Analytics service)
                                                           reads the SAME data
                                                           independently
```

| Concept | Meaning |
|---|---|
| **Topic** | A named stream of events (like a table/category): `orders`, `payments`, `clicks` |
| **Partition** | A topic is split into partitions for parallelism. Order is guaranteed **only within a partition** |
| **Offset** | Position of a message in a partition; consumers track how far they've read |
| **Partition key** | e.g. `orderId` or `userId`; same key → same partition → ordered events for that key |
| **Broker** | A Kafka server; a cluster has many brokers, partitions are replicated across them |
| **Consumer group** | Consumers sharing work; **each partition is read by exactly one consumer in a group** |
| **Retention** | Messages are **kept** after reading, for a configured time (e.g. 7 days, or 365 days as discussed in class) |

**Why retention matters:** Unlike a traditional queue (message deleted after consumption), Kafka keeps messages. So:
- A new service (e.g. Audit, Analytics) can read **all past events** from the beginning.
- If a bug corrupts data, you can **replay** events after fixing it.
- Multiple consumer groups read the same stream independently (fan-out).

**Example from class: money transfers** → producer writes transfer events to Kafka → Payment, Audit and Notification services each consume them independently.

**Parallelism rule:** Max useful consumers in a group = number of partitions. 6 partitions → at most 6 active consumers in one group.

### AWS SQS (Simple Queue Service)

A fully managed message queue: no servers to manage.

| | SQS Standard | SQS FIFO |
|---|---|---|
| Throughput | Nearly unlimited | Limited: around **300 msg/s per API action, ~3,000 msg/s with batching** (higher in high-throughput mode) |
| Ordering | Best-effort (may arrive out of order) | Strict first-in-first-out |
| Delivery | At least once (duplicates possible) | Exactly-once processing (deduplication window) |

The ~3,000 messages/sec figure discussed in class is the classic FIFO-with-batching limit. Check current AWS docs, as limits change over time.

### Kafka vs SQS (traditional queue)

| | Kafka | SQS / RabbitMQ (queue) |
|---|---|---|
| Model | Log / stream; messages retained | Queue; message deleted after processing |
| Replay | ✅ Yes | ❌ No |
| Multiple independent consumers | ✅ Consumer groups | Needs one queue per consumer (or SNS fan-out) |
| Ordering | Per partition | FIFO queues only |
| Ops effort | Higher (managed: AWS MSK, Confluent) | Very low (fully managed) |
| Best for | Event streaming, analytics, event sourcing, high throughput | Simple task/job queues, decoupling |

### Delivery semantics (VERY important)

Networks fail, consumers crash. What guarantee do we get about how many times a message is processed?

```
AT MOST ONCE  (fire and forget)
 Producer ──msg──► Broker ──► Consumer
 If lost anywhere → never retried.   0 or 1 times.
 ✅ No duplicates   ❌ Messages can be LOST   ⚡ Lowest latency
 Use: metrics, logs, live location pings (losing one is fine)

AT LEAST ONCE  (retry until acknowledged)
 Producer ──msg──► Broker ──► Consumer processes ──✖ ack lost
                              Broker retries ──► Consumer processes AGAIN
 1 or more times.
 ✅ No message loss   ❌ DUPLICATES possible
 Use: most systems (emails, order events) + make consumers idempotent

EXACTLY ONCE  (effectively once)
 Retries + deduplication / transactions / idempotency
 ✅ No loss   ✅ No duplicates   🐢 Highest latency & complexity
 Use: financial transactions, payments, money transfers
```

| | At most once | At least once | Exactly once |
|---|---|---|---|
| Loss | Possible | No | No |
| Duplicates | No | **Possible** | No |
| Latency | Lowest | Medium | **Highest** |
| Complexity | Lowest | Medium | Highest |
| Example | Analytics pings, logs | Emails, notifications | Payments, banking |

**Idempotency** = processing the same message twice has the same effect as processing it once.

```
❌ Not idempotent:   balance = balance - 100        (run twice → -200!)
✅ Idempotent:       if txn_id "TX-789" not in processed_txns:
                         balance = balance - 100
                         processed_txns.add("TX-789")
```

In practice, "exactly once" is usually achieved as **at-least-once delivery + idempotent consumers** (dedupe using a unique message/transaction ID). Kafka also offers exactly-once semantics via idempotent producers and transactions, within Kafka.

### Pub-Sub (Publish–Subscribe)

**Queue (point-to-point):** each message is processed by **one** consumer.
**Pub-Sub:** each message is delivered to **all subscribers** of a topic.

```
POINT-TO-POINT QUEUE                     PUB-SUB
                                                         ┌──► Email Svc
Producer ─► [Queue] ─► ONE worker        Publisher ─► [Topic] ─┼──► SMS Svc
                                         ("OrderShipped")      └──► Analytics Svc
                                                          every subscriber gets a copy
```

- **MQTT**: a very **lightweight** pub-sub protocol designed for **IoT** devices (sensors, smart meters, cars) on weak/low-bandwidth networks. Devices publish to topics like `home/livingroom/temp` via an MQTT broker. (AWS IoT Core supports MQTT.)
- **AWS EventBridge**: a serverless **event bus**: services publish events, and **rules** route matching events to targets (Lambda, SQS, Step Functions...). Great for choreography between services and reacting to AWS/SaaS events.
- Others: AWS SNS, Google Pub/Sub, Kafka (pub-sub via consumer groups).

### WebSockets vs SSE (real-time communication)

Normal HTTP is **request → response**: the server can't push data on its own. For real-time features we need a different approach:

```
POLLING (bad)            client asks every 2s: "anything new?" "no" "no" "no" "yes!"
                         wasteful, delayed

LONG POLLING             client asks; server holds request open until data arrives

SSE (Server-Sent Events)  Client ◄══════════ Server   one-way (server → client) over HTTP
                         live scores, stock tickers, notifications, AI token streaming

WEBSOCKETS               Client ◄═════════► Server   two-way, persistent connection
                         chat, multiplayer games, collaborative editing, trading
```

| | SSE | WebSockets |
|---|---|---|
| Direction | **Uni-directional** (server → client) | **Bi-directional** |
| Protocol | Plain HTTP | Upgrades HTTP to WebSocket protocol (`ws://`, `wss://`) |
| Complexity | Lightweight, simple | More complex |
| Auto-reconnect | Built in | Must implement yourself |
| Data | Text | Text + binary |
| Use cases | Notifications, live feeds, ChatGPT-style streaming | Chat, games, live collaboration |

**Scaling WebSockets:** connections are **stateful and long-lived** (a user is attached to one server). Use **least-connections** load balancing, and a pub-sub layer (e.g. Redis Pub/Sub) so a message for user B reaches whichever server B is connected to.

```
 User A ══ WS Server 1 ──┐                ┌── WS Server 2 ══ User B
                         └──► Redis Pub/Sub ◄──┘
          A sends msg → Server 1 publishes → Server 2 receives → pushes to B
```

### Key takeaways
- Async = do critical work now, push the rest to a queue. Faster responses, looser coupling.
- Queues buffer spikes (load leveling); use DLQs for failed messages.
- Kafka = retained, replayable log with topics, partitions, consumer groups.
- SQS = simple managed queue (FIFO has throughput limits).
- At most once (may lose), at least once (may duplicate), exactly once (idempotency, slowest).
- Pub-sub = one message to many subscribers; MQTT for IoT; EventBridge for event routing.
- SSE = one-way and light; WebSockets = two-way and persistent.

### Interview corner

**Q: When would you use a message queue?**
A: When work doesn't need to complete before replying to the user (emails, notifications, image/video processing, analytics), to absorb traffic spikes, and to decouple services so one being down doesn't break the other.

**Q: Kafka vs SQS?**
A: Kafka is a distributed log: messages are retained and can be replayed, multiple consumer groups read the same data, and ordering is per partition. It's great for event streaming and high throughput. SQS is a fully managed queue where messages are deleted after processing; it's simpler and better for basic job queues.

**Q: How do you guarantee a payment isn't processed twice?**
A: Use at-least-once delivery with an idempotent consumer: every payment has a unique idempotency key/transaction ID, and the consumer checks (ideally in the same DB transaction) whether that ID was already processed before applying it. Payment APIs like Stripe support idempotency keys for exactly this reason.

**Q: How does Kafka maintain message ordering?**
A: Only within a partition. Messages with the same partition key (e.g. same orderId) go to the same partition, so events for one order stay in order. There's no global ordering across partitions.

**Q: Why can't you have more consumers than partitions in a consumer group?**
A: Each partition is assigned to only one consumer within a group. Extra consumers sit idle. To increase parallelism, increase the number of partitions.

**Q: WebSockets or SSE for a live cricket score app?**
A: SSE: data only flows from server to client, SSE is lighter, works over normal HTTP and reconnects automatically. For a chat app where users also send messages, WebSockets.

**Q: What's a dead letter queue?**
A: A separate queue where messages go after failing processing a set number of times, so a "poison" message doesn't block or endlessly retry; engineers inspect and replay them later.

---

## 6. Approach 7: Caching

### Theory

A **cache** is a fast, temporary storage layer (usually **in memory**) that keeps copies of frequently used data so we don't hit the slower database every time.

```
Without cache:   App ──► DB (disk)            ~5–50 ms per read
With cache:      App ──► Redis (RAM) ✅ hit    ~0.5–1 ms
                         └─ miss ──► DB, then store in Redis
```

Why it works: access patterns are skewed. A small set of data (popular products, home page, celebrity profiles) gets most of the traffic (roughly the 80/20 rule).

**Cache hit ratio** = hits / (hits + misses). A higher ratio means less DB load.

### Where caching happens

```
 Browser cache → CDN (edge) → API Gateway cache → App in-memory cache → Redis/Memcached → DB buffer cache
 (closest to user)                                                                        (closest to data)
```

### Caching strategies

**1. Cache-Aside (Lazy loading)** (most common)
```
READ:  App ──► Cache? ──hit──► return
                  │ miss
                  ▼
                 DB ──► App writes value into cache ──► return
WRITE: App ──► DB, then DELETE (invalidate) the cache key
```
- ✅ Only caches what's actually requested; cache failure doesn't break reads (falls back to DB).
- ❌ First request is always a miss; stale data possible between write and invalidation.

**2. Read-Through**
The cache itself loads from DB on a miss (the app only talks to the cache). Similar to cache-aside, but the logic lives in the cache layer/library.

**3. Write-Through**
```
App ──► Cache ──► DB   (write to both, synchronously)
```
- ✅ Cache always consistent with DB.
- ❌ Every write is slower (two writes); cache may fill with data nobody reads.

**4. Write-Behind (Write-Back)**
```
App ──► Cache ──(later, in batches)──► DB
```
- ✅ Very fast writes; good for write-heavy data (counters, likes, views).
- ❌ **Data loss risk** if the cache crashes before flushing to DB.

**5. Write-Around**
```
App ──► DB directly (cache skipped); cache only filled on reads
```
- ✅ Doesn't pollute cache with write-once data (e.g. logs).
- ❌ Recently written data is a cache miss.

| Strategy | Read speed | Write speed | Consistency | Risk |
|---|---|---|---|---|
| Cache-aside | Fast after first miss | Normal | Can be stale briefly | Low |
| Read-through | Same | Normal | Can be stale | Low |
| Write-through | Fast | Slower | Strong | Wasted cache space |
| Write-behind | Fast | **Fastest** | Eventual | **Data loss** |
| Write-around | Miss on new data | Normal | Good | Low |

### Challenge 1: Keeping the cache updated (invalidation)

> *"There are only two hard things in Computer Science: cache invalidation and naming things."* (Phil Karlton)

When data changes in the DB, the cache holds the **old** value. Options:
- **TTL (Time To Live):** each key expires automatically (e.g. 5 minutes). Simple; data may be stale for up to the TTL.
- **Invalidate on write:** delete the cache key whenever the DB is updated.
- **Update on write:** write the new value into the cache (write-through).
- **Event-based invalidation:** DB changes publish events (Change Data Capture), and consumers update/invalidate cache.

Choose TTL based on how stale the data can be: product price → seconds to minutes; product description → hours; country list → days.

### Challenge 2: Eviction policies (cache is full; what do we remove?)

RAM is limited. When the cache is full, something must be removed.

| Policy | Removes | Best for |
|---|---|---|
| **LRU** (Least Recently Used) | Item not accessed for the longest time | General purpose: **most common default** |
| **MRU** (Most Recently Used) | The item just used | When recently used items are least likely to be needed again (e.g. scanning through a list once, a user who just watched a video) |
| **LFU** (Least Frequently Used) | Item with fewest accesses | Stable popularity patterns |
| **FIFO** | Oldest inserted item | Simple, rarely optimal |
| **TTL-based** | Expired items | Time-sensitive data |

```
LRU example (cache size = 3)
Access: A, B, C  →  cache [A, B, C]
Access: A        →  cache [B, C, A]   (A becomes most recent)
Access: D        →  cache full! evict least recent = B → [C, A, D]
```

### Other cache problems

| Problem | What happens | Fix |
|---|---|---|
| **Cache stampede / Thundering herd** | A hot key expires (or cache dies) and thousands of requests hit the DB at once | Locking (only one request rebuilds), staggered/jittered TTLs, refresh before expiry, replicated cache |
| **Cache penetration** | Requests for keys that don't exist (e.g. attackers) always miss and hit DB | Cache "null" results briefly, Bloom filters |
| **Hot key** | One key gets extreme traffic (celebrity) | Replicate the key, local in-memory cache on app servers |
| **Cold start** | New/restarted cache is empty, DB overwhelmed | Cache warming (pre-load popular data) |

### Tools
- **Redis**: in-memory key-value store with rich data structures (lists, sets, sorted sets), persistence options, pub-sub, replication.
- **Memcached**: simple, very fast, multi-threaded key-value cache.

### Key takeaways
- Cache = fast in-memory copy of hot data; reduces DB load and latency.
- Cache-aside is the default; write-through for consistency; write-behind for write speed (with loss risk).
- Hardest problem: invalidation (TTL, invalidate on write, events).
- Eviction: LRU (default), MRU, LFU, FIFO.
- Watch out for thundering herd, penetration, hot keys.

### Interview corner

**Q: Explain cache-aside.**
A: On read, the app checks the cache; on a hit it returns the value, on a miss it reads from the DB and stores the result in the cache with a TTL. On write, the app updates the DB and invalidates the cache key so the next read reloads fresh data.

**Q: How do you keep the cache consistent with the database?**
A: Combine TTLs (bounded staleness) with invalidation on writes. For stricter needs, use write-through or event-driven invalidation via change data capture. Accept that caches are generally eventually consistent and don't cache data that must be strictly current (like account balances at payment time).

**Q: LRU vs LFU?**
A: LRU evicts what hasn't been used for the longest time, good when recent access predicts future access. LFU evicts what's used least often, good when popularity is stable. LRU is the common default.

**Q: What is a thundering herd and how do you prevent it?**
A: When a popular cache key expires or the cache goes down, many requests miss simultaneously and overload the DB. Prevent with request coalescing/locking (one request rebuilds the cache), randomized TTLs, early background refresh, and a highly available, replicated cache cluster.

**Q: What should you NOT cache?**
A: Highly personalized, rarely re-read data; data that changes constantly; and data that must always be exactly current (e.g. inventory at checkout, account balance during payment).

---

## 7. Approach 8: Compression

### Theory

**Compression** reduces the size of data before sending or storing it. Text formats (JSON, HTML, CSS, JS) contain lots of repetition, so they compress very well (often 70–90% smaller).

```
Without compression:  Server ──── 100 KB JSON ────► Client   (more bandwidth, slower on 3G)
With compression:     Server ─ compress ─ 15 KB ─► Client ─ decompress
                      (CPU cost)                   (CPU cost)
```

Example from class: if bandwidth is **4 MB/s** and each packet is 1 MB, throughput is **4 packets/sec**. Compress packets to 0.5 MB and the same link carries **8 packets/sec**: throughput doubles without buying more bandwidth.

### The trade-off: Compute vs Bandwidth/Storage

```
         Compression
   ┌───────────────────────┐
   │  ↑ CPU (compute) cost │  compress + decompress
   │  ↓ Bandwidth used     │  faster transfer, lower egress bill
   │  ↓ Storage used       │  smaller files on disk
   └───────────────────────┘
```

| Situation | Compress? |
|---|---|
| Large text responses (JSON, HTML) over the internet | ✅ Yes, big win |
| Mobile users on slow networks | ✅ Yes |
| High egress costs (cloud) | ✅ Yes, saves money (remember Lecture 1: 10 KB vs 100 KB) |
| Already compressed data (JPEG, MP4, ZIP) | ❌ No: almost no gain, wasted CPU |
| Very small payloads (< ~1 KB) | ❌ Usually not worth it |
| CPU-bound servers, fast internal network | ⚠ Maybe not |

### Common algorithms

| Algorithm | Notes |
|---|---|
| **Gzip** | Universal on the web, good balance |
| **Brotli** | Better compression than gzip for web text; supported by modern browsers |
| **Zstd (Zstandard)** | Fast with good ratio; popular for storage, logs, Kafka |
| **Snappy / LZ4** | Very fast, lower ratio; used in databases and Kafka |

Also: use efficient **formats** like Protocol Buffers instead of JSON for internal services, modern image formats (WebP/AVIF), and minify JS/CSS.

HTTP negotiation:
```
Client: Accept-Encoding: gzip, br
Server: Content-Encoding: br
```

### Key takeaways
- Compression trades CPU for less bandwidth and storage.
- Huge win for text; useless for already-compressed media.
- Gzip/Brotli for web; Zstd/LZ4/Snappy for storage and streaming.

### Interview corner

**Q: What is the trade-off of compression?**
A: It uses CPU to compress and decompress, in exchange for smaller payloads: lower bandwidth usage, faster transfers on slow networks, lower egress cost and less storage. It's worth it for large text; not for already-compressed media or tiny payloads.

**Q: Your API responses are 500 KB JSON and mobile users complain. What do you do?**
A: Enable gzip/Brotli compression, return only needed fields, paginate large lists, and consider a binary format like Protobuf. Also cache responses at a CDN where possible.

---

## 8. Approach 9: CDN (Content Delivery Network)

### Theory

A **CDN** is a network of servers spread around the world (**edge locations / Points of Presence (PoPs)**) that cache content **close to users**.

Remember network latency from Lecture 1: physics limits speed, so the only fix for distance is to **move content closer**.

```
WITHOUT CDN                                  WITH CDN
                                                          ┌──────────────┐
User in Karachi ─── 250 ms ───► Origin       User in ──20ms──►│ Edge: Karachi│ cache hit ✅
                               (Virginia)    Karachi      └──────┬───────┘
                                                                 │ miss only
                                                                 ▼
                                                          Origin (Virginia)
```

### How it works

```
1. User requests  shop.com/images/shoe.jpg
2. DNS routes the user to the nearest edge location
3. Edge has it?  ✅ HIT  → return immediately (fast)
                 ❌ MISS → fetch from origin, cache it (with TTL), return
4. Next user nearby gets a cache HIT
```

### What goes on a CDN

| Static content (ideal) | Dynamic content (harder) |
|---|---|
| Images, videos | Personalized pages |
| HTML, CSS, JavaScript | Shopping cart |
| Fonts, PDFs, downloads | Account balance |
| Software updates | Search results (sometimes cacheable briefly) |

### Push CDN vs Pull CDN

| | Pull CDN | Push CDN |
|---|---|---|
| How | Edge fetches from origin on first request | You upload content to CDN in advance |
| Good for | Websites with lots of content, most use cases | Large files that rarely change, predictable releases (e.g. a new movie) |
| Downside | First request is slow (cache miss) | You manage uploads and storage |

### Benefits
- **Lower latency** (content served nearby).
- **Less load on origin** servers.
- **Lower egress cost** from your origin.
- **Higher availability** (edge can serve cached content even if origin is briefly down).
- **DDoS protection** (CDNs absorb massive attack traffic).

### Cache invalidation on CDN
- TTL via `Cache-Control: max-age=86400` headers.
- **Purge/invalidate** specific files when they change.
- **Versioned file names** (best practice): `app.v2.js` or `app.3f9a1c.js`. A new version gets a new URL, so there's no stale problem.

### Netflix Open Connect (example from class)

Netflix built its own CDN called **Open Connect**. It places **Open Connect Appliances (OCAs)** (servers full of video files) **inside ISPs' networks** and at internet exchange points around the world.

```
        Netflix control plane (AWS)              Video bytes
        - login, browsing, recommendations       come from the ISP's own
        - decides which OCA serves you           Open Connect server
                   │                                    │
                   ▼                                    ▼
 User ──────► "play Stranger Things" ───────► OCA inside your ISP (very close)
```

- Popular content is **pre-loaded (pushed)** to these servers during off-peak hours.
- When you press play, video streams from a server inside your ISP, so it's fast, cheap for both Netflix and the ISP, and avoids congesting the wider internet.

### Popular CDNs
Cloudflare, AWS CloudFront, Akamai, Fastly, Google Cloud CDN.

### Key takeaways
- CDN = cache content at edge locations near users.
- Best for static content; reduces latency, origin load, egress cost; adds DDoS protection.
- Pull (on demand) vs Push (pre-uploaded).
- Use versioned file names to avoid stale content.
- Netflix Open Connect puts servers inside ISPs and pre-loads popular content.

### Interview corner

**Q: How does a CDN reduce latency?**
A: It caches content at edge servers geographically close to users, so requests travel a short distance instead of going to a far-away origin server. DNS or anycast routes users to the nearest edge.

**Q: How would you update a file cached on a CDN?**
A: Best: use versioned or content-hashed filenames, so a new version has a new URL. Alternatively set an appropriate TTL or explicitly purge the file via the CDN's invalidation API.

**Q: How does Netflix deliver video so efficiently?**
A: Through its own CDN, Open Connect: caching appliances are placed inside ISPs and at internet exchanges, popular titles are pre-positioned during off-peak hours, and playback streams from the nearest appliance while control logic runs in AWS.

---

## 9. Approach 10: Regional / Global Routing

### Theory

A CDN handles static content, but **dynamic requests** (APIs, checkout, search) still go to the application servers. If all servers are in the USA, a user in Dubai or Pakistan pays high latency on every API call.

**Solution:** deploy the application in **multiple regions** and route each user to the **nearest healthy region**.

```
                         ┌────────────────────┐
                         │  Global DNS / GSLB │  (e.g. Route 53 latency/geo routing,
                         │  "where is user?"  │   Cloudflare, anycast)
                         └─────────┬──────────┘
              ┌────────────────────┼─────────────────────┐
              ▼                    ▼                     ▼
     ┌─────────────────┐  ┌─────────────────┐   ┌─────────────────┐
     │  USA REGION     │  │  EU REGION      │   │  DUBAI REGION   │
     │  LB → servers   │  │  LB → servers   │   │  LB → servers   │
     │  DB (replica /  │  │  DB             │   │  DB             │
     │  leader)        │  │                 │   │                 │
     └─────────────────┘  └─────────────────┘   └─────────────────┘
        US users              EU users          Middle East / PK users
```

### Routing methods

| Method | How it routes |
|---|---|
| **Geo-location routing** | Based on the user's country/continent (also used for compliance: EU data stays in EU) |
| **Latency-based routing** | To the region with the lowest measured latency |
| **Failover routing** | Primary region; if health checks fail, send to backup region |
| **Weighted routing** | e.g. 90% region A, 10% region B (migrations, canary) |
| **Anycast** | Same IP announced from many locations; the network delivers to the nearest one |

### Benefits
- **Lower latency** for global users.
- **Disaster recovery**: if one region dies, traffic moves to another (helps RTO).
- **Compliance**: data residency (GDPR, PDPL) by keeping users' data in their region.

### Challenges
- **Data replication across regions** (Approach 4): async replication lag, multi-leader conflicts.
- **Cost**: running multiple full regions plus cross-region data transfer charges.
- **Complexity**: deployments, monitoring, consistency across regions.

**Common pattern to reduce conflicts:** give each user a **home region**. Their writes always go to that region; other regions can serve reads from replicas.

### Key takeaways
- Multi-region + smart DNS routing brings dynamic content close to users.
- Routing: geo, latency, failover, weighted, anycast.
- Gains latency, DR and compliance; costs money, consistency and complexity.

### Interview corner

**Q: How would you reduce latency for users in the Middle East when servers are in the US?**
A: Serve static assets from a CDN, then deploy application servers in a nearby region (e.g. Dubai/Bahrain) with latency- or geo-based DNS routing. Replicate data to that region (read replicas, or multi-leader with a home-region strategy for writes) and cache aggressively.

**Q: What happens if an entire region goes down?**
A: Health checks fail, DNS/global load balancer routes traffic to the next healthy region. Data loss depends on the replication mode (RPO) and the time to shift traffic and promote databases determines RTO. This must be tested with regular failover drills.

---

## 10. Wrap-up: Putting It All Together

### Full e-commerce architecture (all approaches combined)

```
                              ┌──────────────┐
         Users ─────────────► │ DNS / GSLB   │ (Approach 10: route to nearest region)
                              └──────┬───────┘
              static files ┌─────────┴─────────┐ API requests
                           ▼                   ▼
                  ┌────────────────┐   ┌────────────────────┐
                  │  CDN (edge)    │   │  Load Balancer     │ (Approach 3)
                  │  images, JS    │   └─────────┬──────────┘
                  │  (Approach 9)  │             ▼
                  └────────────────┘   ┌────────────────────┐
                                       │  API Gateway       │ (Approach 2)
                                       │  auth, rate limit, │ + compression
                                       │  TLS, routing      │ (Approach 8)
                                       └─────────┬──────────┘
            ┌─────────────────┬──────────────────┼──────────────────┬───────────────┐
            ▼                 ▼                  ▼                  ▼               ▼
     ┌────────────┐   ┌────────────┐    ┌────────────┐     ┌────────────┐   ┌────────────┐
     │   User     │   │  Catalog   │    │   Order    │     │  Payment   │   │ Inventory  │
     │  Service   │   │  Service   │    │  Service   │     │  Service   │   │  Service   │
     └─────┬──────┘   └─────┬──────┘    └─────┬──────┘     └─────┬──────┘   └─────┬──────┘
           │                │       (Approach 5: microservices, SAGA orchestrator)
           │          ┌─────┴─────┐          │                  │                │
           │          │  Redis    │          │                  │                │
           │          │  cache    │          │                  │                │
           │          │(Approach 7)          │                  │                │
           ▼          └─────┬─────┘          ▼                  ▼                ▼
       [User DB]       [Catalog DB]      [Order DB]        [Payment DB]    [Inventory DB]
                       primary + read    (Approach 4: replicas, failover,
                       replicas           sync for payments)
                                             │
                                             ▼ events
                                ┌─────────────────────────────┐
                                │  Kafka / SQS (Approach 6)   │
                                └──┬──────────┬────────────┬──┘
                                   ▼          ▼            ▼
                               Email      Analytics     Search
                               worker     pipeline      indexer
```

### "System design = trade-offs"

There is no perfect architecture. Every approach gains something and pays for it:

| Approach | You gain | You pay |
|---|---|---|
| API Gateway | Central auth, rate limiting, routing | Extra hop, possible bottleneck |
| Load balancer + horizontal scaling | Scale + no app SPOF | Must be stateless; LB must be redundant |
| Read replicas | Read scale | Replication lag, eventual consistency |
| Sync replication | Zero data loss | Slower writes |
| Multi-leader / multi-region | Global low latency, DR | Write conflicts, cost, complexity |
| Microservices | Independent scaling & teams | Distributed transactions, debugging, ops |
| Queues / async | Fast responses, spike absorption | Eventual consistency, duplicates, monitoring |
| Exactly-once | Correctness | Latency, complexity |
| Cache | Speed, less DB load | Stale data, invalidation, thundering herd |
| Compression | Bandwidth & cost savings | CPU |
| CDN | Latency, origin offload | Invalidation, cost, mostly static only |
| Multi-region | Latency, DR, compliance | Cost, consistency |

> In an interview, never say "X is best." Say **"It depends on ___. Given our requirements (scale, consistency, latency, cost), I'd choose X, and the trade-off is Y."**

### Domain knowledge matters

The right design depends on the business domain:

| Domain | What matters most | Design consequence |
|---|---|---|
| **Payments / Fintech** | Correctness, zero data loss, auditability | Strong consistency, sync replication, idempotency, exactly-once, ACID |
| **Social media (Facebook)** | Scale, read speed | Eventual consistency, heavy caching, fan-out strategies, CDN |
| **Food delivery (Foodpanda)** | Real-time location, logistics, matching riders to orders | Geospatial data, WebSockets/MQTT for live tracking, queues for order events |
| **E-commerce** | Availability during sales, inventory accuracy | Caching catalog, strong consistency for inventory and payments, queues for spikes |
| **Video streaming** | Bandwidth, global delivery | CDN (like Open Connect), compression, adaptive bitrate |

Understanding the domain tells you **which trade-offs are acceptable**. A stale "like count" is fine; a stale bank balance is not.

---

## 11. Latency Numbers Every Engineer Should Know

Approximate values (originally popularized by Jeff Dean; exact numbers vary with hardware). Learn the **orders of magnitude**, not exact values.

| Operation | Approx time | Relative feel |
|---|---|---|
| L1 cache reference | 0.5 ns | ⚡ |
| Branch mispredict | 5 ns | |
| L2 cache reference | 7 ns | |
| Mutex lock/unlock | 25 ns | |
| **Main memory (RAM) reference** | **100 ns** | |
| Compress 1 KB (fast algorithm) | ~3 µs | |
| Send 1 KB over 1 Gbps network | 10 µs | |
| **Random read from SSD** | **~16–150 µs** | |
| Read 1 MB sequentially from memory | ~250 µs | |
| **Round trip within same datacenter** | **~0.5 ms** | |
| Read 1 MB sequentially from SSD | ~1 ms | |
| **Disk (HDD) seek** | **~10 ms** | 🐢 |
| Read 1 MB sequentially from HDD | ~20 ms | |
| **Round trip California ↔ Netherlands** | **~150 ms** | 🐢🐢 |

### What these numbers teach

```
RAM  ≈ 100 ns
SSD  ≈ 100 µs   (~1,000x slower than RAM)
Datacenter round trip ≈ 0.5 ms
HDD seek ≈ 10 ms
Cross-continent ≈ 150 ms  (~1,500,000x slower than RAM!)
```

1. **Memory is much faster than disk** → that's why caching (Redis) works.
2. **Sequential reads are much faster than random reads** → important for databases (Lecture 3: "Random I/O is the mother of all evils").
3. **Cross-region network calls are very expensive** → CDNs and multi-region deployments exist for this.
4. **Compressing data is cheap compared to sending it** over a slow/long network → compression is often worth it.
5. **Avoid chatty services**: 10 sequential network calls add up fast.

### Interview corner

**Q: Why is Redis faster than a database?**
A: Redis keeps data in RAM (~100 ns access) while databases ultimately rely on disk/SSD (~100 µs+), plus Redis has simple key-value lookups with no query planning or disk I/O on reads.

**Q: Why put servers in multiple regions instead of just making one region faster?**
A: Because cross-continent round trips (~150 ms) are limited by the speed of light; no amount of server optimization fixes distance. Only moving compute and data closer to users reduces it.

---

## 12. Final Revision Cheat Sheet

| Topic | One-line memory |
|---|---|
| API Gateway | Single entry: auth, rate limit, routing, TLS, logs; keep it thin |
| Forward proxy | Represents the **client** (hides client) |
| Reverse proxy | Represents the **server** (hides servers); LB, gateway, CDN are reverse proxies |
| Vertical scaling | Bigger machine; simple, limited, SPOF |
| Horizontal scaling | More machines; needs LB + stateless servers |
| Stateless | No session in server memory; state in Redis/DB |
| LB types | Geo/region, IP/hash, path-based; L4 (fast) vs L7 (smart) |
| Health checks | LB stops sending traffic to failing servers |
| LB algorithms | Round robin, weighted, least connections, least response time, IP hash |
| Read replicas | Scale reads; writes still to one leader |
| Sync replication | No data loss, slower writes (banking) |
| Async replication | Fast, eventual consistency, possible loss |
| Replication lag fix | Read-your-own-writes |
| Split brain | Two leaders; fix with quorum, Raft/Paxos, fencing, odd cluster sizes |
| Multi-leader | Low latency globally, write conflicts (LWW, merge, CRDT, home region) |
| DynamoDB Global Tables | Multi-region active-active, last-writer-wins |
| Microservices | Own service + own DB; independent deploy & scale |
| SAGA | Local transactions + compensating transactions |
| Orchestration | Central conductor (Step Functions, Temporal) |
| Choreography | Services react to events (Kafka, EventBridge) |
| Async | Do critical work now, queue the rest |
| Queue as buffer | Absorbs spikes (load leveling); DLQ for failures |
| Kafka | Topics, partitions, offsets, consumer groups, retention, replay |
| Kafka ordering | Only within a partition |
| SQS | Managed queue; FIFO ~3,000 msg/s with batching |
| At most once | May lose, no duplicates |
| At least once | No loss, may duplicate |
| Exactly once | Idempotency; slowest; payments |
| Pub-sub | One message → all subscribers; MQTT (IoT), EventBridge |
| SSE | One-way server → client, light |
| WebSockets | Two-way, persistent |
| Cache-aside | Check cache → miss → DB → fill cache |
| Write-through / behind | Consistent but slower / fast but risky |
| Eviction | LRU (default), MRU, LFU, FIFO |
| Thundering herd | Cache dies/expires → DB flood |
| Compression | CPU ↔ bandwidth/storage; not for JPEG/MP4 |
| CDN | Edge cache near users; static content; Netflix Open Connect |
| Multi-region routing | Geo/latency/failover DNS; home region for writes |
| Latency numbers | RAM 100 ns, SSD ~100 µs, DC trip 0.5 ms, cross-continent 150 ms |
| Golden rule | **System design = trade-offs. "It depends on..."** |

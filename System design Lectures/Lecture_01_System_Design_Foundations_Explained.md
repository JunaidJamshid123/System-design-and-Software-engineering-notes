# Lecture 1: Introduction to System Design & Foundations
### Detailed Revision Notes (System Design Masterclass, Umer Farooq)

> **How to use these notes:** Each topic has four parts:
> 1. **Theory**: what it is and why it matters
> 2. **Diagram**: a visual to lock it into memory
> 3. **Key takeaways**: the lines to remember
> 4. **Interview corner**: questions you may be asked, with model answers

---

## Table of Contents
1. [Mindset: Design for Failure](#1-mindset-design-for-failure)
2. [Business Requirements](#2-business-requirements-e-commerce-example)
3. [Performance: Latency, Throughput, Bandwidth](#3-performance-latency-throughput-bandwidth)
4. [Measuring Latency: Averages vs Percentiles](#4-measuring-latency-averages-vs-percentiles)
5. [The Celebrity / Hotspot Problem](#5-the-celebrity--hotspot-problem)
6. [Reliability & Fault Tolerance (RPO / RTO)](#6-reliability--fault-tolerance)
7. [Scalability & Capacity Planning](#7-scalability--capacity-planning-back-of-envelope-math)
8. [Availability: The Nines](#8-availability-the-nines)
9. [Deployment Strategies](#9-deployment-strategies)
10. [Security, Privacy & Compliance](#10-security-privacy--compliance)
11. [Maintainability](#11-maintainability)
12. [Approach 1: Web Services Architecture](#12-approach-1-web-services-architecture)
13. [Misc: Vibe Coding, MVP, Docker, Managed Services, Tracing](#13-misc-topics)
14. [Final Revision Cheat Sheet](#14-final-revision-cheat-sheet)

---

## 1. Mindset: Design for Failure

### Theory

**What is system design?** It is the process of deciding the *components* of a system (servers, databases, caches, queues, load balancers), *how they talk to each other*, and *what trade-offs* you accept, so that the system meets its business goals under real-world conditions.

**Murphy's Law:** *"Anything that can go wrong, will go wrong."*

In a textbook, a request travels a perfect path:

```
Browser ──► Web App ──► Database ──► Web App ──► Browser   (happy path)
```

In production, every arrow in that path is a network call over cables, switches and routers that you do not control. Every box is a machine that can crash, run out of memory, fill its disk, or get overloaded. The bigger the system, the more boxes and arrows, and the more certain it becomes that *something* is failing *right now*.

So the job of a system designer is **not** to build a system that never fails. It is to build a system that **keeps working while parts of it are failing**.

### Diagram: Where things break in a real request

```
                    ┌────────── network drop / timeout
                    │
 ┌─────────┐    ┌───▼────┐    ┌──────────┐    ┌──────────┐
 │ Browser │───►│  Load  │───►│  Web App │───►│ Database │
 └─────────┘    │Balancer│    └────┬─────┘    └────┬─────┘
                └────────┘         │               │
                                   │               └── disk full, slow query,
                    thread pool ───┘                   lock contention, SPOF
                    exhausted, queue
                    backing up, crash      ┌──────────────┐
                                     ─────►│ 3rd-party API│── down / slow
                                           └──────────────┘
```

### Cost of a bug: Dev vs Prod

| Where the bug is found | Cost to fix | Why |
|---|---|---|
| Design / whiteboard | Very cheap | Just erase and redraw |
| Development | Cheap | Developer fixes it in minutes |
| Testing / QA | Medium | Re-test, re-deploy |
| **Production** | **Very expensive** | Lost revenue, angry users, data corruption, reputation damage, emergency on-call |

This is why system design is done **before** coding: fixing a wrong database choice or a wrong primary key in production can mean weeks of migration.

### Premature optimization vs root cause

When a system becomes slow, many engineers jump to "optimize the code" (faster loops, better algorithms). In a **distributed system**, the code is rarely the problem. The usual causes are:

- **Network hops**: each service-to-service call adds milliseconds.
- **Queues**: requests waiting for a free thread or connection.
- **Locks**: many requests waiting for the same database row.
- **Database bottlenecks**: one DB serving everyone.

> A function that runs in 0.2 ms is not your problem when the request spends 300 ms waiting on the network and in queues. **Measure first, then optimize.**

### Key takeaways
- Assume failure: design for it, don't hope it away.
- Fix problems at design time; production fixes are the most expensive.
- In distributed systems, slowness comes from **hops, queues and locks**, not usually from code.

### Interview corner

**Q: What is Murphy's Law and how does it affect system design?**
A: It says anything that can go wrong will go wrong. In system design it means we assume networks drop packets, servers crash and databases go down, so we add redundancy (multiple servers), timeouts, retries, health checks, backups and failover from the beginning instead of treating failure as an exception.

**Q: Your API's latency has doubled. What's the first thing you do?**
A: Measure before changing anything. Use distributed tracing and metrics to see *where* the time goes: network, queue wait, database query, or a downstream service. Only then fix the actual bottleneck. Rewriting code blindly is premature optimization.

---

## 2. Business Requirements (E-commerce Example)

### Theory

Every design starts with **"why does this system exist?"** Technical choices only make sense in the light of business goals. For an e-commerce store, the business cares about:

| Business concern | What it means technically |
|---|---|
| **Revenue** | Pages must be fast and always up; every second of slowness or downtime loses sales |
| **Scaling** | Handle sale days (11.11, Black Friday, Eid sales) with 10–50x normal traffic |
| **Security** | Protect payments and personal data; a breach destroys trust |
| **Responsiveness** | Fast page loads and search; users leave slow sites |

Marketing also matters: traffic often arrives from **ads and social media** (a campaign link on Instagram → website). When a campaign goes viral, traffic spikes suddenly, so the system has to survive spikes it didn't plan for.

### Bounce rate vs page load time

**Bounce rate** = the percentage of visitors who leave after seeing only one page.

Widely-cited Google research on mobile pages:

| Page load time goes from... | Probability of bounce increases by |
|---|---|
| 1 s → 3 s | **32%** |
| 1 s → 5 s | 90% |
| 1 s → 6 s | 106% |
| 1 s → 10 s | 123% |

```
Bounce
  ▲
  │                                   ●  10s (+123%)
  │                          ●  6s (+106%)
  │                    ●  5s (+90%)
  │
  │       ●  3s (+32%)
  │●  1s
  └────────────────────────────────────────► Load time
```

**Lesson:** Speed is not a "nice to have." It's directly connected to revenue. That's why performance is the first non-functional requirement in almost every design.

### Functional vs Non-Functional Requirements

| Functional (WHAT the system does) | Non-functional (HOW WELL it does it) |
|---|---|
| User can search products | Search returns in < 200 ms (P99) |
| User can add to cart | 99.99% availability |
| User can pay | Payments must be secure, PCI-DSS compliant |
| User gets order email | Must handle 10x traffic on sale day |

### Key takeaways
- Always start with **business requirements**, then translate them into technical ones.
- Slowness = lost users = lost revenue (1→3 s: +32% bounce).
- Separate **functional** (features) from **non-functional** (performance, availability, security, scale).

### Interview corner

**Q: What is the first thing you do in a system design interview?**
A: Clarify requirements. Ask about functional requirements (what features), non-functional requirements (latency, availability, consistency), scale (users, QPS, data size) and constraints. Never start drawing boxes before you know what you're building and for how many users.

**Q: Why is latency a business problem and not just a technical one?**
A: Because users abandon slow experiences. Research shows bounce probability rises 32% when load time goes from 1 to 3 seconds. In e-commerce, bounced users don't buy, so latency directly reduces revenue.

---

## 3. Performance: Latency, Throughput, Bandwidth

### Theory

| Term | Definition | Unit | Analogy (water pipe) |
|---|---|---|---|
| **Latency** | Time for one request to go and come back | ms | How long one drop of water takes to travel through the pipe |
| **Response time** | Total time the user waits = latency + processing | ms | Time from turning the tap to water in your glass |
| **Throughput** | How many requests the system actually completes per second | req/s (QPS) | How much water actually flows out per second |
| **Bandwidth** | The *maximum* data the link can carry per second | Mbps / Gbps | How wide the pipe is |

```
            Bandwidth = width of the pipe (maximum capacity)
      ┌────────────────────────────────────────────────────┐
 ───► │  ●   ●   ●   ●   ●   ●   ●   ●   ●   ●   ●   ●    │ ───►
      └────────────────────────────────────────────────────┘
       ◄──────────────── Latency ─────────────────────────►
       (time for ONE drop to travel end to end)

       Throughput = how many drops actually come out per second
```

**Important:** Bandwidth is the maximum; throughput is the reality. A 1 Gbps link (bandwidth) may only deliver 400 Mbps (throughput) because of congestion, packet loss or slow servers.

**Throughput and latency are related but not the same.** A highway can have high throughput (many cars per hour) while each car still takes 2 hours to reach its destination (high latency).

### The three components of latency

```
Total latency = Network latency + Queue latency + Service (processing) time

┌──────────┐  network   ┌──────────────────────────────────────┐  network  ┌──────────┐
│  Client  │ ─────────► │  Server                              │ ────────► │  Client  │
└──────────┘            │  ┌────────────┐   ┌───────────────┐  │           └──────────┘
                        │  │  QUEUE     │──►│ PROCESSING    │  │
                        │  │ (waiting)  │   │ (app logic +  │  │
                        │  │            │   │  DB queries)  │  │
                        │  └────────────┘   └───────────────┘  │
                        └──────────────────────────────────────┘
   ◄── network ──►        ◄── queue ──►     ◄── service ──►        ◄── network ──►
```

1. **Network latency**: physical travel time. Depends on distance (Karachi → Virginia is far), routing and number of hops. Light in fiber covers roughly 200 km per ms, so you cannot beat physics. You can only move servers closer (CDN, regional deployment).
2. **Queue latency**: time spent waiting before anyone works on your request (thread pool full, connection pool full, message queue backlog). This is the part that **explodes** under load.
3. **Service time**: time actually doing the work: business logic, DB queries, calling other services.

### Key takeaways
- Latency = time per request; throughput = requests per second; bandwidth = maximum capacity.
- Latency = network + queue + service. Under heavy load, **queue time** usually dominates.
- Reduce network latency by moving closer to the user (CDN, regions), reduce queue latency by adding capacity, reduce service time by optimizing queries and caching.

### Interview corner

**Q: What is the difference between latency and throughput?**
A: Latency is how long a single request takes (ms). Throughput is how many requests the system completes per unit time (req/s). You can have high throughput with high latency (batch systems) or low latency with low throughput (a single fast server). Good systems aim for low latency at high throughput.

**Q: Difference between bandwidth and throughput?**
A: Bandwidth is the theoretical maximum capacity of a link; throughput is what is actually achieved. Throughput is always ≤ bandwidth.

**Q: A user in Pakistan says your app is slow, but users in the US say it's fine. Why?**
A: Most likely network latency: the servers are in the US, so the Pakistani user's request travels a much longer distance with more hops. Fixes: a CDN for static content, edge caching, or deploying a regional server closer to that user base.

---

## 4. Measuring Latency: Averages vs Percentiles

### Theory

**The Average Fallacy.** Take 5 requests:

```
Request:   R1    R2    R3    R4    R5
Time(ms):  10    10    10    10    2000

Average = (10+10+10+10+2000) / 5 = 2040 / 5 = 408 ms
```

The average says "408 ms," but **no user actually experienced 408 ms**. Four users got 10 ms (excellent) and one user got 2 seconds (terrible). The average hides both the good and the bad.

**Percentiles** fix this. Sort all response times from fastest to slowest. The **Pxx** value is the time under which xx% of requests finished.

```
Sorted latencies of 100 requests:
 fastest ─────────────────────────────────────────────────────► slowest
 |-------------------------- 50% ----------|------- 45% ------|-4%-|1%|
                                           ▲                  ▲     ▲
                                          P50                P95   P99
                                     "typical user"      "tail latency"
```

| Percentile | Meaning | Who it represents |
|---|---|---|
| **P50 (median)** | 50% of requests are faster than this | The typical user |
| **P95** | 95% are faster; 5% are slower | The unlucky minority |
| **P99** | 99% are faster; 1% are slower | The tail: often your heaviest users |
| **P99.9** | 99.9% are faster | Power users and large enterprise accounts |

### Why the tail (P99 / P99.9) matters so much

1. **Heavy users hit the tail most.** A customer with 1,000 orders and a huge cart triggers the biggest queries, so they are the most likely to get slow responses. But they are also your **most valuable** customers. (Amazon famously optimizes for P99.9 for this reason.)
2. **Fan-out amplifies the tail.** If one page calls 100 backend services, and each has a 1% chance of being slow, then the chance that the page is slow is `1 − 0.99^100 ≈ 63%`. Tail latency of *components* becomes the *typical* latency of the page.
3. **Users at scale.** 1% of 10 million daily requests = 100,000 bad experiences every day.

### How to write a latency requirement

- ❌ "Average response time is 100 ms."
- ✅ "P50 < 50 ms, P99 < 200 ms, measured at the API gateway, for users in the same region."

Always mention: **which percentile, what value, measured where, for which region.**

### Key takeaways
- Never report only the average; it hides outliers.
- P50 = typical user, P95/P99 = tail, P99.9 = top customers.
- High-value customers usually live in the tail, so optimize for the tail.

### Interview corner

**Q: Why are percentiles better than averages for latency?**
A: Averages are skewed by outliers and don't represent any real user. Percentiles describe the actual distribution: P50 tells me the typical experience and P99 tells me how bad it gets for the worst 1%, which is usually where problems and valuable heavy users are.

**Q: Your P50 is 20 ms but P99 is 3 seconds. What could cause this?**
A: Something affects only a small fraction of requests: garbage collection pauses, cache misses going to the database, lock contention on hot rows, a slow downstream dependency, cold starts, large accounts with huge data, or requests stuck in a queue during spikes. I'd use tracing to compare slow requests with fast ones.

**Q: Calculate P50 for: 10, 10, 10, 10, 2000 ms.**
A: Sorted, the middle value (3rd of 5) is 10 ms. So P50 = 10 ms, while the average is 408 ms.

---

## 5. The Celebrity / Hotspot Problem

### Theory

In a social network, when you post something, it must appear in your followers' feeds. There are two ways to do this:

**Fan-out on Write (Push model):** When a user posts, immediately write the post into every follower's feed (precomputed timeline).
- ✅ Reading the feed is super fast (it's already built).
- ❌ Writing is expensive: one post = N writes, where N = number of followers.

**Fan-out on Read (Pull model):** When a user posts, store it once. When a follower opens their feed, the system pulls recent posts from everyone they follow and merges them.
- ✅ Writing is cheap (1 write).
- ❌ Reading is expensive: every feed load does many lookups and merges.

### The problem

A normal user with 300 followers → fan-out on write = 300 writes. Easy.
**Ronaldo** with 100+ million followers → one post = **100,000,000 writes** at the same moment. The database gets overwhelmed, queues explode, and the whole platform slows down for everyone. That's the **celebrity / hotspot problem**: one key or user creates a massive concentrated load.

```
FAN-OUT ON WRITE (bad for celebrities)

  Ronaldo posts ──► ┌───────────────────────────────┐
                    │ write to feed of follower 1   │
                    │ write to feed of follower 2   │
                    │ ...                           │  100,000,000 writes
                    │ write to feed of follower 100M│  ──► DB overload 💥
                    └───────────────────────────────┘

FAN-OUT ON READ (good for celebrities)

  Ronaldo posts ──► [ store 1 post ]   (1 write ✅)

  Follower opens app ──► pull latest posts from Ronaldo (+ cache) ──► merge into feed
```

### The solution: Hybrid fan-out

```
                    ┌──────────────────────┐
   New post ──────► │ Is author a celebrity?│
                    └─────────┬────────────┘
                 No ┌─────────┴─────────┐ Yes
                    ▼                   ▼
          Fan-out on WRITE        Fan-out on READ
        (push into followers'    (store once; followers
         precomputed feeds)       pull it when they open
                                  their feed, served from cache)
                    │                   │
                    └────────┬──────────┘
                             ▼
                 Follower's feed = precomputed feed
                        + merged celebrity posts
```

**How do we know who is a celebrity?** Not just follower count; also engagement. Streaming analytics pipelines (e.g. **Kafka** for the event stream + **Flink** for real-time processing) watch activity and flag accounts that are "hot" right now, even someone who suddenly goes viral.

Twitter/X and Instagram have publicly described using this kind of hybrid approach.

### Related hotspot examples
- A viral product on a flash sale (everyone hits the same product row).
- A trending hashtag.
- One very large customer in a multi-tenant SaaS.

General fixes: caching the hot item, replicating hot data, splitting hot keys, rate limiting, and treating hot entities differently (as in the hybrid model).

### Key takeaways
- Push (fan-out on write) = fast reads, expensive writes.
- Pull (fan-out on read) = cheap writes, expensive reads.
- Hybrid: push for normal users, pull for celebrities; detect celebrities with streaming analytics.

### Interview corner

**Q: How would you design a news feed for a social network with celebrities?**
A: Use hybrid fan-out. For normal users, fan-out on write into precomputed feeds stored in a cache like Redis, so reads are fast. For celebrities above a threshold (followers or detected virality), skip the write fan-out; store the post once and merge it into followers' feeds at read time, with the celebrity's recent posts heavily cached. This avoids millions of writes per celebrity post while keeping feed reads fast.

**Q: What is a hotspot?**
A: When a disproportionate share of traffic hits a single key, row, partition or server, so that one resource is overloaded while others sit idle. Examples: a celebrity account, a viral product, a popular shard key.

---

## 6. Reliability & Fault Tolerance

### Theory

**Reliability** = the system keeps working *correctly* even when things go wrong.
**Fault** ≠ **Failure**:
- A **fault** is one component going wrong (a disk dies).
- A **failure** is when the whole system stops serving users.

**Fault tolerance** is preventing faults from turning into failures.

```
   Fault (one disk dies) ──► [ Fault-tolerant design ] ──► System keeps working ✅
                                     │
                         without it  ▼
                               System FAILURE ❌
```

### Types of faults

| Fault type | Examples | Typical protection |
|---|---|---|
| **Hardware** | Disk dies, RAM fails, power supply fails, bad sectors | RAID, redundant servers, replication |
| **Network** | Packet loss, cable cut, switch failure, partition | Retries with timeouts, multiple paths, multi-AZ |
| **Database** | DB crash, corruption, overloaded | Replicas, automatic failover, backups |
| **Disk / RAID** | Disk failure (RAID survives some), RAID controller failure | RAID + off-machine backups |
| **Whole datacenter** | Fire, flood, power outage of a region | Multi-region deployment, cross-region backups |
| **Software** | Bugs, memory leaks, cascading failures | Testing, canary deploys, circuit breakers |
| **Human error** | Wrong config pushed, table deleted | Automation, reviews, backups, staging environments |

> **Fun fact from class:** Human error is one of the biggest causes of outages in practice. Many major cloud outages were triggered by a wrong command or config.

**RAID** (Redundant Array of Independent Disks) spreads or mirrors data across disks:
- RAID 0 = striping (speed, **no** redundancy)
- RAID 1 = mirroring (copy on two disks)
- RAID 5/6 = striping + parity (survives 1/2 disk failures)

RAID protects against *disk* failure, not against a whole machine or datacenter failing. That's why we still need backups and replicas elsewhere.

### SLA, SLO, SLI

| Term | Meaning | Example |
|---|---|---|
| **SLI** (Indicator) | What you measure | Measured uptime = 99.95% this month |
| **SLO** (Objective) | Internal target | We aim for 99.9% uptime |
| **SLA** (Agreement) | Contract with customers, with penalties | If below 99.9%, customer gets 10% credit |

### RPO vs RTO (very important)

```
                         DISASTER 🔥
                             │
   ──────●───────────────────●─────────────────────────●────────► time
     last good                                     service fully
     backup                                          restored
         ◄──────── RPO ──────►◄────────── RTO ─────────►
          data you LOSE          time you are DOWN
```

- **RPO (Recovery Point Objective):** *How much data can we afford to lose*, measured in time. "RPO = 1 hour" means we may lose up to the last 1 hour of data, so we need backups/replication at least every hour.
- **RTO (Recovery Time Objective):** *How long can we be down* before service is restored. "RTO = 15 min" means we must be back up within 15 minutes.

**Memory trick:** RP**O** → **P**oint in the past (data loss). RT**O** → **T**ime to come back (downtime).

### RPO by domain

| Domain | RPO | Why | How it's achieved |
|---|---|---|---|
| Banking / Fintech | **≈ 0 seconds** | Can't lose a single transaction | Synchronous replication across regions, consensus (Raft/Paxos) |
| E-commerce payments | ≈ 0 for transactions | Money involved | ACID transactions, idempotency |
| E-commerce catalog | Minutes | Can be re-entered | Periodic backups |
| Social media feeds | Minutes to hours | Losing a like isn't a disaster | Async replication, eventual consistency |

**Trade-off:** Lower RPO/RTO = more expensive. Zero RPO needs synchronous replication, which adds latency to every write and costs extra infrastructure.

### Key takeaways
- Fault = component breaks; failure = system breaks. Fault tolerance stops one from becoming the other.
- RPO = data loss tolerance; RTO = downtime tolerance.
- Lower RPO/RTO means higher cost and complexity; choose based on the domain.

### Interview corner

**Q: Explain RPO and RTO with an example.**
A: RPO is the maximum acceptable data loss measured in time; RTO is the maximum acceptable downtime. For a bank, RPO is near zero because no transaction can be lost, so we replicate synchronously across regions. RTO might be minutes, achieved with automatic failover. For a blog, RPO could be 24 hours (daily backups) and RTO a few hours.

**Q: What's the difference between reliability and availability?**
A: Availability is whether the system responds (uptime %). Reliability is whether it works *correctly*. A system can be "available" but unreliable, e.g. it responds but returns wrong data.

**Q: How do you protect against an entire datacenter going down?**
A: Deploy across multiple availability zones or regions, replicate data cross-region, use DNS or global load balancing to route traffic away from the failed region, and regularly test failover (disaster recovery drills).

---

## 7. Scalability & Capacity Planning (Back-of-Envelope Math)

### Theory

**Scalability** = the system's ability to handle growing load (more users, more data, more requests) by adding resources, without performance falling apart.

Two perspectives from class:
- **Business perspective:** more users → more revenue, but only if the system can handle them.
- **Infrastructure perspective:** what resources (servers, storage, bandwidth, money) we need at each level of load.

**Back-of-envelope calculation** = quick, rough math to estimate scale. Interviewers want to see you reason with numbers, not get exact answers.

### Storage units (memorize)

| Unit | Power of 10 | Approx bytes |
|---|---|---|
| Kilo (KB) | 10³ | Thousand |
| Mega (MB) | 10⁶ | Million |
| Giga (GB) | 10⁹ | Billion |
| Tera (TB) | 10¹² | Trillion |
| Peta (PB) | 10¹⁵ | Quadrillion |
| Exa (EB) | 10¹⁸ | |
| Zetta (ZB) | 10²¹ | |
| Yotta (YB) | 10²⁴ | |

Useful constant: **1 day = 86,400 seconds ≈ 10⁵ seconds** (great for quick QPS math).

### Example 1: Egress (outbound data) cost

Cloud providers usually **don't charge for data coming IN (ingress)** but **do charge for data going OUT (egress)**.

```
Homepage: 10 million requests/day, response size 10 KB

Daily egress   = 10,000,000 × 10 KB
               = 10⁷ × 10⁴ B = 10¹¹ B = 100 GB/day

Monthly egress = 100 GB × 30 = 3,000 GB = 3 TB/month

Cost           = 3,000 GB × $0.085/GB ≈ $255/month
```

Now suppose a developer returns uncompressed JSON and the response becomes **100 KB**:

```
Egress = 30 TB/month → 30,000 × $0.085 ≈ $2,550/month   (10x cost!)
```

**Lesson:** Payload size is money. Fixes:
- **Compression** (gzip / Brotli): text compresses heavily.
- **CDN**: serve static files from the edge.
- **Return only needed fields** (pagination, field selection).

### Example 2: Storage estimation

```
Products:  100 million products × 1 MB metadata (with images refs etc.)
          = 10⁸ × 10⁶ B = 10¹⁴ B = 100 TB

Orders:    100 million orders/year × 10 KB per order
          = 10⁸ × 10⁴ B = 10¹² B = 1 TB/year
          → 5 years = 5 TB  (plus growth)
```

Don't forget to multiply by **replication** (e.g. 3 copies) and **backups** when estimating real storage cost.

### Example 3: Requests per second (QPS)

```
10 million requests/day ÷ 86,400 s ≈ 115 QPS (average)
Peak (×2 to ×3)                    ≈ 230–350 QPS
```

### The estimation recipe

```
1. Users        →  DAU (daily active users)
2. Actions      →  requests per user per day
3. QPS          =  DAU × actions / 86,400   (× peak factor)
4. Storage      =  items/day × size × days × years (× replication)
5. Bandwidth    =  QPS × payload size
6. Cost         =  storage + compute + egress
```

### Key takeaways
- Know the units and that 1 day ≈ 10⁵ seconds.
- Egress is charged, ingress usually free: payload size directly costs money.
- Compression and CDN reduce both latency and bill.
- Round numbers aggressively; the method matters more than precision.

### Interview corner

**Q: Estimate storage for 100M orders/year at 10 KB each over 5 years.**
A: 10⁸ × 10⁴ = 10¹² bytes = 1 TB/year, so 5 TB over 5 years. With 3x replication, about 15 TB, plus backup space.

**Q: Why might your cloud bill suddenly increase 10x without traffic increasing?**
A: Payload size grew (uncompressed responses, sending unnecessary fields, unoptimized images) and egress is billed per GB. Or data started moving across regions, which also has transfer costs.

**Q: What is the difference between ingress and egress?**
A: Ingress is data entering the cloud (usually free). Egress is data leaving it to the internet or another region (charged per GB).

---

## 8. Availability: The Nines

### Theory

**Availability** = percentage of time the system is up and serving requests.

```
Availability = Uptime / (Uptime + Downtime) × 100
```

### The nines table (memorize the shape)

| Availability | Downtime / year | Downtime / month | Downtime / day |
|---|---|---|---|
| 99% (two nines) | 3.65 days | 7.31 hours | 14.4 min |
| 99.9% (three nines) | 8.76 hours | 43.8 min | 1.44 min |
| 99.99% (four nines) | 52.6 min | 4.38 min | 8.6 s |
| 99.999% (five nines) | 5.26 min | 26 s | 0.86 s |

Each extra nine = **10x less downtime** and usually **much more cost** (more redundancy, more regions, more automation, more on-call).

### "Is 98.82% availability bad? It depends on the context!"

This meme from class makes an important point: an availability number means nothing without the **time window**.

```
98.82% over 24 hours → down ≈ 17 minutes TODAY        → bad for an online store
98.82% over 90 days  → down ≈ 25.5 hours in 3 months   → still bad for most services,
                                                          but could be one planned migration
```

Ask: **measured over what period? Planned or unplanned? Did it happen during peak hours?** 17 minutes down at 3 AM is very different from 17 minutes down during a sale.

### Availability of combined systems

**Components in series** (request needs ALL of them):
```
 [LB 99.99%] ──► [App 99.9%] ──► [DB 99.9%]

 Total = 0.9999 × 0.999 × 0.999 ≈ 99.79%   (worse than any single part!)
```

**Components in parallel** (any ONE is enough):
```
        ┌──► [Server A 99%] ──┐
   ─────┤                     ├────►
        └──► [Server B 99%] ──┘

 Total = 1 − (0.01 × 0.01) = 99.99%   (redundancy improves availability!)
```

**Lesson:** Chains reduce availability; redundancy increases it. That's why every critical component needs at least two copies.

### Cloud availability & Shared Responsibility

- Cloud providers publish SLAs per service (e.g. a single EC2 instance has a lower SLA than EC2 deployed across multiple Availability Zones; region-level SLA targets are around 99.99%).
- **Shared Responsibility Model (AWS):**

```
┌──────────────────────────────────────────────────────┐
│  CUSTOMER is responsible for security IN the cloud:  │
│  your data, app code, OS patches (on EC2), IAM users,│
│  firewall rules / security groups, encryption config │
├──────────────────────────────────────────────────────┤
│  AWS is responsible for security OF the cloud:       │
│  physical datacenters, hardware, network,            │
│  hypervisor, managed service infrastructure          │
└──────────────────────────────────────────────────────┘
```

If you run everything on one EC2 instance in one AZ and it dies, that's **your** availability problem, not AWS's.

### Key takeaways
- Each extra nine = 10x less downtime and much more cost.
- Always ask "over what time window?"
- Series reduces availability; parallel (redundancy) increases it.
- Cloud availability is shared: the provider runs the infrastructure, you design for redundancy.

### Interview corner

**Q: How much downtime per year does 99.99% allow?**
A: About 52.6 minutes per year, or about 4.4 minutes per month.

**Q: Three services in a chain each have 99.9% availability. What's the total?**
A: 0.999³ ≈ 99.7%, about 26 hours of downtime per year, worse than each individual service.

**Q: How would you move a system from 99.9% to 99.99%?**
A: Remove single points of failure: multiple instances behind a load balancer across availability zones, database replicas with automatic failover, health checks, safe deployment strategies (canary/blue-green), and good monitoring with fast alerting to reduce recovery time.

---

## 9. Deployment Strategies

### Theory

Deployments are one of the most common causes of outages, because new code means new bugs. Deployment strategies control **how** new versions reach users to reduce risk.

### 1. Rolling Update

Replace servers **in batches**, one group at a time.

```
Start:     [v1] [v1] [v1] [v1]
Step 1:    [v2] [v1] [v1] [v1]
Step 2:    [v2] [v2] [v1] [v1]
Step 3:    [v2] [v2] [v2] [v1]
Done:      [v2] [v2] [v2] [v2]
```

- ✅ No extra infrastructure, no full downtime.
- ❌ For a while **v1 and v2 run together** (version skew), so APIs must be backward compatible.
- ❌ Rollback is slow (roll back batch by batch).

### 2. Blue-Green Deployment

Keep **two identical environments**. Blue is live, Green gets the new version. Switch the load balancer.

```
              ┌──────────────────┐
              │  Load Balancer   │
              └────────┬─────────┘
          (old)        │        (switch instantly)
         ┌─────────────┴───────────────┐
         ▼                             ▼
 ┌──────────────┐              ┌──────────────┐
 │ BLUE  (v1)   │              │ GREEN (v2)   │
 │ live traffic │              │ tested, idle │
 └──────────────┘              └──────────────┘
```

- ✅ **Instant rollback**: just switch back to Blue.
- ✅ Test Green fully before it gets traffic.
- ❌ **Double infrastructure cost** during deployment.
- ❌ Database changes are tricky (both versions must work with the DB).

### 3. Canary Deployment

Send a **small percentage** of real traffic to the new version, watch metrics, then gradually increase.

```
                 ┌──────────────┐
  Users ───────► │ Load Balancer│
                 └──────┬───────┘
              95%       │       5%
          ┌─────────────┴──────────┐
          ▼                        ▼
   ┌─────────────┐          ┌─────────────┐
   │   v1 (old)  │          │  v2 (canary)│ ◄── monitor errors,
   └─────────────┘          └─────────────┘     latency, crashes

   5% → 25% → 50% → 100%   (stop & roll back if metrics get worse)
```

- ✅ Only a small group is affected if there's a bug ("canary in a coal mine").
- ✅ Tested with real production traffic.
- ❌ Needs good monitoring/telemetry and traffic-splitting infrastructure.

### Comparison

| Strategy | Downtime | Rollback speed | Extra cost | Risk exposure |
|---|---|---|---|---|
| Rolling | None | Slow | Low | Gradual, all users eventually |
| Blue-Green | None | **Instant** | **High** (2x) | All users at switch moment |
| Canary | None | Fast | Medium | **Small % only** |

### Key takeaways
- Rolling = batch by batch, cheap, version skew.
- Blue-Green = two environments, instant rollback, double cost.
- Canary = small % first, safest, needs monitoring.

### Interview corner

**Q: Which deployment strategy would you choose for a payment service?**
A: Canary, possibly combined with blue-green. Release to a small percentage of traffic, closely monitor error rates, payment success rate and latency, and roll back immediately on any regression. Payments are too risky to expose all users at once.

**Q: What is version skew in rolling deployments?**
A: During a rolling update, old and new versions run at the same time, so a client might hit v1 on one request and v2 on the next. APIs and database schemas must stay backward compatible to avoid errors.

---

## 10. Security, Privacy & Compliance

### Theory

A data breach is one of the worst things that can happen to a company: lost customer trust, lawsuits, regulatory fines, and permanent reputation damage. Security must be part of the design, not an add-on.

### Core cybersecurity basics

| Threat / control | What it is | Protection |
|---|---|---|
| **Firewall** | Filters network traffic by rules | Allow only needed ports; private subnets for DBs |
| **SSL/TLS** | Encrypts data in transit (HTTPS) | TLS everywhere, including between internal services |
| **SQL Injection** | Attacker injects SQL through input, e.g. `' OR 1=1 --` | Parameterized queries / prepared statements, ORM, input validation |
| **Encryption at rest** | Data encrypted on disk | DB/disk encryption, KMS-managed keys |
| **Encryption in transit** | Data encrypted while moving | TLS |
| **Authentication / Authorization** | Who are you / what can you do | OAuth, JWT, IAM roles, least privilege |

```
Defense in depth (multiple layers):

  Internet ─► [WAF / Firewall] ─► [API Gateway: auth, rate limit, TLS]
                                        │
                                        ▼
                         [App servers in private subnet]
                                        │
                                        ▼
                     [DB in private subnet, encrypted at rest,
                      no public access, audited]
```

### Compliance frameworks

| Framework | Region / scope | Key points |
|---|---|---|
| **GDPR** | EU (applies to anyone handling EU residents' data) | User consent, right to access, right to erasure ("right to be forgotten"), data portability, breach notification. Fines up to **€20M or 4% of global annual turnover**, whichever is higher |
| **PDPL** | Personal Data Protection Law (e.g. Saudi Arabia, UAE) | Similar to GDPR: consent, rights, data localization requirements |
| **PCI-DSS** | Anyone processing card payments | Network isolation, encryption, no storing CVV, access control, audit logs, regular testing |
| **ISO 27001** | International | Standard for an Information Security Management System (ISMS): policies, risk management |
| **SOC 2** | Mostly US SaaS | Audit of security, availability, confidentiality, processing integrity, privacy controls |
| **EU AI Act** | EU | Regulates AI systems by risk level (unacceptable, high, limited, minimal); transparency and obligations for high-risk AI |

### SOC 2 Type 1 vs Type 2

```
Type 1 = SNAPSHOT 📸
  "On this date, are the controls DESIGNED correctly?"

Type 2 = VIDEO over months 🎥 (typically 3–12 months)
  "Over this period, did the controls actually WORK in practice?"
```

Type 2 is stronger and what enterprise customers usually ask for.

### How compliance affects system design

- **Data sovereignty / residency**: EU users' data stays in EU regions, which drives multi-region architecture.
- **Right to erasure**: you must be able to find and delete one user's data everywhere, including backups, logs, analytics and caches.
- **Audit logs**: immutable logs of who accessed what.
- **PCI scope reduction**: use a payment provider (Stripe, etc.) so card data never touches your servers.

### Key takeaways
- Security is designed in layers: firewall, TLS, auth, encryption, least privilege.
- GDPR: consent, access, erasure, sovereignty; fines up to 4% of global turnover.
- PCI-DSS for payments; ISO 27001 and SOC 2 for proving security practices.
- SOC 2 Type 1 = snapshot of design; Type 2 = effectiveness over time.

### Interview corner

**Q: How does GDPR affect your system design?**
A: EU data must be stored in compliant regions (data residency), we need consent tracking, and we must support access and deletion requests. Deletion means designing so a user's data can be located across databases, caches, logs, analytics and backups. We also need breach detection and notification processes.

**Q: How do you prevent SQL injection?**
A: Use parameterized queries or prepared statements (never concatenate user input into SQL), use an ORM, validate input, and give the DB user minimal privileges.

**Q: Difference between encryption at rest and in transit?**
A: At rest protects stored data (disks, DB files, backups) if storage is stolen or accessed. In transit protects data moving across the network (TLS) from being read or modified.

**Q: How do you reduce PCI-DSS scope?**
A: Don't handle card data yourself. Use a tokenizing payment provider so raw card numbers never reach your servers; you only store tokens.

---

## 11. Maintainability

### Theory

Most of the cost of software is **not** in building it but in **maintaining** it for years: fixing bugs, keeping it running, adapting to new requirements. A maintainable system is cheap and safe to change.

Three pillars (from *Designing Data-Intensive Applications* by Martin Kleppmann):

```
                     MAINTAINABILITY
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
     OPERABILITY       SIMPLICITY       EVOLVABILITY
   "easy to run"    "easy to understand" "easy to change"
```

### 1. Operability: easy to run day to day
- Good **monitoring and alerting** (dashboards, metrics, logs).
- **Automation**: auto-scaling, automated deployments, self-healing (restart crashed containers).
- Reduce **toil** (manual, repetitive operational work).
- Clear documentation and runbooks.

### 2. Simplicity: easy to understand
- Remove **accidental complexity** (complexity from bad design, not from the problem itself).
- Avoid the **"Big Ball of Mud"**: a codebase with no clear structure, where everything depends on everything.

```
Big Ball of Mud 🟤                     Clean modules ✅
 ┌───────────────────────┐            ┌──────┐   ┌──────┐   ┌──────┐
 │ users ⇄ orders ⇄ pay  │            │Users │──►│Orders│──►│ Pay  │
 │   ⇅  ╳   ⇅   ╳  ⇅    │            └──────┘   └──────┘   └──────┘
 │ catalog ⇄ email ⇄ ... │            clear boundaries & interfaces
 └───────────────────────┘
  change one thing → breaks five
```

- Use good abstractions and clear module boundaries.

### 3. Evolvability: easy to change
- Requirements always change. The system must accept new features without being rewritten.
- **TDD (Test-Driven Development)**: write tests first, so later changes are safe.
- **Automated guardrails**: CI pipelines, linters, automated tests that block bad changes.
- **Modular design**: change one module without touching others.

### Key takeaways
- Maintenance costs more than development.
- Operability (run it), Simplicity (understand it), Evolvability (change it).
- Avoid the Big Ball of Mud; use automation, tests and modular design.

### Interview corner

**Q: What makes a system maintainable?**
A: Three things: operability (good monitoring, automation, easy to run), simplicity (clear structure, no accidental complexity) and evolvability (modular design and automated tests so new features can be added safely).

**Q: What is accidental complexity?**
A: Complexity that comes from the implementation rather than the problem, e.g. tangled dependencies, unnecessary layers, inconsistent patterns. Essential complexity is inherent to the problem; accidental complexity should be removed.

---

## 12. Approach 1: Web Services Architecture

### Theory

This is where the course starts building architectures step by step. Each approach solves problems of the previous one and introduces new ones.

### Step 0: The Monolith

```
┌─────────┐      ┌───────────────────────────────┐      ┌──────┐
│ Browser │ ───► │          WEB APP               │ ───► │  DB  │
└─────────┘      │  (UI + business logic + data   │      └──────┘
                 │   access, all in one codebase) │
                 └───────────────────────────────┘
```

Inside the web app, code is typically organized with patterns like **MVC** (Model–View–Controller) or **MVVM** (Model–View–ViewModel):

| Layer | MVC role |
|---|---|
| **Model** | Data and business rules |
| **View** | What the user sees (UI) |
| **Controller** | Handles requests, calls model, returns view |

### Step 1: Separate the business logic into services

```
                         ┌────────────────────────────┐
┌─────────┐  ┌─────────┐ │      BUSINESS LOGIC        │   ┌──────┐
│ Browser │─►│ Web App │─►│  ┌──────┐  ┌──────────┐   │──►│  DB  │
└─────────┘  │ (MVC/   │ │  │Users │  │ Catalog  │   │   └──────┘
             │  MVVM)  │ │  └──────┘  └──────────┘   │   (shared)
             └─────────┘ │  ┌──────┐  ┌──────────┐   │
                         │  │Payment│ │Inventory │   │
                         │  └──────┘  └──────────┘   │
                         │  ┌──────────────┐         │
                         │  │ Notification │ ...     │
                         │  └──────────────┘         │
                         └────────────────────────────┘
```

Each business capability (Users, Catalog, Ordering, Inventory, Payment, Notification) becomes a separate web service with its own API.

### Pros
- **Distributed system**: services can run on different machines and even in different locations.
- Teams can work on separate services independently.
- Services can be scaled separately (scale Catalog for browsing, Payment for checkout).

### Cons
| Problem | Why |
|---|---|
| **DB is a Single Point of Failure (SPOF)** | All services still share one database; if it dies, everything dies |
| **Latency** | Service-to-service calls go over the network; more hops = slower |
| **Caching needed** | Repeated calls for the same data must be cached to stay fast |
| **Complexity** | More moving parts: deployment, monitoring, debugging across services |

**What is a SPOF?** Any single component whose failure brings down the whole system. Finding and removing SPOFs is one of the main tasks in system design.

The next lectures fix these problems one by one: API Gateway, Load Balancers, DB replication, microservices, queues, caching, CDN...

### Key takeaways
- Monolith → separate services is the first step toward a distributed system.
- Gains: independent scaling, distribution, team independence.
- Costs: network latency, shared DB as SPOF, more complexity.

### Interview corner

**Q: Monolith vs services: when would you choose a monolith?**
A: For a new product, small team or MVP: it's simpler to build, deploy and debug. Split into services when you have clear scaling needs, multiple teams stepping on each other, or parts that need independent deployment.

**Q: What is a single point of failure, and how do you remove it?**
A: A component whose failure takes down the whole system. Remove it with redundancy: multiple instances behind a load balancer, database replicas with failover, multi-AZ or multi-region deployment.

**Q: What does MVC stand for?**
A: Model (data and logic), View (UI), Controller (handles input and coordinates model and view).

---

## 13. Misc Topics

### Vibe Coding
Using AI tools to generate code quickly from natural-language prompts. Very fast for prototypes, but:
- AI-generated code can introduce security holes, inefficiency and hidden complexity.
- You still need to **understand system design** to judge whether the output is correct and scalable. AI writes code; engineers make the design decisions and trade-offs.

### MVP (Minimum Viable Product)
Build the smallest version that delivers value, launch, get **feedback**, iterate.

```
  Idea ──► MVP ──► Launch ──► Feedback ──► Improve ──► Scale
                       ▲                        │
                       └────────────────────────┘
```

Don't over-engineer for 100 million users on day one. Design for the current scale with a clear path to the next one.

### Docker (Containers)
Packages an application with all its dependencies into a **container** that runs the same everywhere.

```
"Works on my machine" problem ❌    →    Docker container ✅
                                         ┌─────────────────────┐
                                         │ App + libraries +    │
                                         │ runtime + config     │
                                         └─────────────────────┘
                                          runs same on laptop,
                                          test, and production
```

- Lighter than virtual machines (containers share the host OS kernel).
- Foundation for Kubernetes, autoscaling and microservices.

### Managed Cloud Services
Instead of running everything yourself on raw servers, use services where the cloud provider handles operations (e.g. managed databases like Amazon RDS, managed queues like SQS).

| Self-managed | Managed |
|---|---|
| You patch, back up, scale, monitor | Provider does most of it |
| More control | Less operational work (better operability) |
| Cheaper per hour sometimes | Higher price, but saves engineering time |

### API Gateway & Distributed Tracing

**API Gateway** = single entry point in front of all services:

```
               ┌──────────────────────────────────────┐
 Clients ────► │            API GATEWAY               │
               │ • Authentication   • TLS termination │
               │ • Rate limiting    • Routing         │
               │ • Adds Correlation/Trace ID          │
               └───────┬──────────────┬─────────────┬─┘
                       ▼              ▼             ▼
                 User Service   Catalog Service  Payment Service
```

**Distributed tracing:** When one user request passes through 5 services, how do you find which one was slow? The gateway attaches a **correlation (trace) ID** to the request headers, and every service logs it and passes it on. Tools like **AWS X-Ray** and **Jaeger** collect these and show a timeline:

```
Trace ID: abc-123   (total 480 ms)
├── API Gateway        ███ 20 ms
├── User Service       █████ 40 ms
├── Catalog Service    ████████ 70 ms
└── Payment Service    ██████████████████████████████ 350 ms  ◄── bottleneck!
```

### Interview corner

**Q: What is an API Gateway and why use one?**
A: A single entry point for clients that handles cross-cutting concerns (authentication, rate limiting, TLS termination, routing, logging) so individual services don't each implement them. It also hides internal service structure from clients.

**Q: How do you debug a slow request in a microservices system?**
A: Distributed tracing: propagate a trace/correlation ID through all services and use a tool like Jaeger or AWS X-Ray to see the time spent in each service and find the bottleneck.

**Q: Container vs virtual machine?**
A: A VM virtualizes hardware and runs a full guest OS; a container shares the host OS kernel and packages only the app and its dependencies, so it's lighter, starts faster and uses fewer resources.

---

## 14. Final Revision Cheat Sheet

| Topic | One-line memory |
|---|---|
| Murphy's Law | Anything that can fail will; design for failure |
| Dev vs Prod bug | Cheap in dev, expensive in prod |
| Bounce rate | 1→3 s load = +32% bounce |
| Latency | Network + Queue + Service time |
| Throughput vs bandwidth | Actual vs maximum |
| Average fallacy | 10,10,10,10,2000 → avg 408 ms, P50 10 ms |
| P99.9 | Your most valuable heavy users |
| Fan-out on write | Fast read, expensive write (bad for celebrities) |
| Fan-out on read | Cheap write, expensive read |
| Hybrid fan-out | Push for normal, pull for celebrities (Kafka/Flink to detect) |
| Fault vs failure | Component breaks vs system breaks |
| RPO | How much **data** you can lose |
| RTO | How long you can be **down** |
| Banking RPO | ≈ 0 (synchronous replication) |
| Egress | Outbound data is billed; ingress usually free |
| Egress math | 10M × 10 KB = 100 GB/day ≈ 3 TB/month ≈ $255 |
| 1 day | 86,400 s ≈ 10⁵ s |
| 99.9% | 8.76 h/year down |
| 99.99% | 52.6 min/year down |
| 99.999% | 5.26 min/year down |
| Series vs parallel | Chains reduce availability; redundancy increases it |
| Rolling | Batches, version skew |
| Blue-Green | Two envs, instant rollback, 2x cost |
| Canary | 5–10% first, monitor, then expand |
| GDPR | Consent, access, erasure, sovereignty; €20M or 4% fine |
| PCI-DSS | Card payment security rules |
| SOC 2 Type 1 / 2 | Snapshot of design / effectiveness over months |
| Maintainability | Operability, Simplicity, Evolvability |
| Big Ball of Mud | Unstructured, tangled codebase |
| Approach 1 cons | Shared DB = SPOF, latency, caching, complexity |
| API Gateway | Single entry: auth, rate limit, TLS, routing, trace IDs |
| Tracing tools | AWS X-Ray, Jaeger |

---

### Golden rule of the course

> **System design has no perfect answer. Every decision is a trade-off.**
> Always say: *"It depends on..."* and then explain **what it depends on** (scale, cost, consistency needs, latency target, team size, domain).

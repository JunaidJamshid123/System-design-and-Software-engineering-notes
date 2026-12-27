# Back-of-the-Envelope Estimation

### A complete guide to Chapter 2 of *System Design Interview*: theory, formulas, diagrams and a full e-commerce worked example

> **What this covers:** everything you need to estimate a system's size quickly and confidently in an interview: the three building blocks (powers of two, latency numbers, availability numbers), a repeatable estimation method with formulas, the book's Twitter example explained step by step, and a **complete end-to-end estimation for an e-commerce app ("ShopSphere")** covering traffic, storage, bandwidth, cache, servers, databases, availability and latency.
>
> **How to read it:** Parts 1–4 are theory. Part 5 is the book's example. **Part 6 is the main worked use case.** Parts 7–11 are code, tips, practice problems, interview questions and a cheat sheet.

---

## Table of contents

| Part | Topic |
| --- | --- |
| 0 | What back-of-the-envelope estimation is and why it matters |
| 1 | Building block 1: powers of two and data sizes |
| 2 | Building block 2: latency numbers every programmer should know |
| 3 | Building block 3: availability numbers |
| 4 | The estimation method and core formulas |
| 5 | Book example: Twitter QPS and storage |
| 6 | **Full use case: estimating an e-commerce platform** |
| 7 | An estimation calculator in Java |
| 8 | Tips and common mistakes |
| 9 | Practice problems with solutions |
| 10 | Interview questions and answers |
| 11 | Cheat sheet |

---

# 0. What Is Back-of-the-Envelope Estimation?

**Back-of-the-envelope estimation** means quickly calculating approximate numbers (requests per second, storage, bandwidth, number of servers) using simple assumptions and well-known performance figures, without a computer and without needing precision.

Jeff Dean (Google) describes these as estimates built from **thought experiments** plus **common performance numbers**, used to get a feel for **which designs will meet your requirements**.

```mermaid
flowchart LR
    A["Assumptions<br/>users, actions, sizes"] --> C["Simple math<br/>multiply, divide, round"]
    B["Known numbers<br/>powers of 2, latencies,<br/>availability"] --> C
    C --> D["Estimates<br/>QPS, storage, bandwidth,<br/>cache, servers"]
    D --> E["Design decisions<br/>one DB or sharding?<br/>cache size? CDN?"]
```

## 0.1 Why interviewers ask for it

| They want to see that you can... | Example |
| --- | --- |
| Translate requirements into numbers | "25M daily users placing 1M orders a day means ~12 orders/s" |
| Spot what's big and what's small | Images dominate storage; order data is tiny |
| Let numbers drive design choices | "3.6 TB of orders in 5 years fits one database: no sharding needed" |
| Make and state reasonable assumptions | "I'll assume a 3x daily peak and 10x on Black Friday" |
| Stay calm with math under pressure | Round 86,400 to 10⁵ |

## 0.2 Where it fits in a system design interview

```mermaid
flowchart LR
    S1["1 Understand the problem<br/>and scope"] --> S2["2 Back-of-the-envelope<br/>estimation"]
    S2 --> S3["3 High-level design"]
    S3 --> S4["4 Deep dive"]
    S4 --> S5["5 Wrap up"]
    S2 -.->|"numbers justify"| S3
    S2 -.->|"numbers justify"| S4
```

Estimation usually happens right after clarifying requirements, and the results are reused throughout the design ("we need a cache because peak reads are 78K/s").

## 0.3 What gets estimated most often

```mermaid
mindmap
  root((Common estimates))
    Traffic
      DAU / MAU
      QPS
      Peak QPS
      Read/write ratio
    Storage
      Per record size
      Per day
      Over N years
      Replication factor
    Bandwidth
      Ingress
      Egress
      CDN traffic
    Memory
      Cache size
      Sessions
    Capacity
      Number of servers
      DB primaries and replicas
      Partitions and shards
    Reliability
      Availability
      Latency budget
```

### Key takeaways

- Estimates are quick, approximate and assumption-driven.
- They show the interviewer you can connect requirements to design decisions.
- The **process** matters more than the exact result.

---

# 1. Building Block 1: Powers of Two and Data Sizes

## 1.1 Bits, bytes and the unit ladder

A **byte** is 8 bits. One ASCII character takes 1 byte.

| Power | Exact value | Approximate value | Full name | Short name |
| --- | --- | --- | --- | --- |
| 2¹⁰ | 1,024 | 1 thousand (10³) | 1 Kilobyte | 1 KB |
| 2²⁰ | 1,048,576 | 1 million (10⁶) | 1 Megabyte | 1 MB |
| 2³⁰ | 1,073,741,824 | 1 billion (10⁹) | 1 Gigabyte | 1 GB |
| 2⁴⁰ | ~1.1 × 10¹² | 1 trillion (10¹²) | 1 Terabyte | 1 TB |
| 2⁵⁰ | ~1.13 × 10¹⁵ | 1 quadrillion (10¹⁵) | 1 Petabyte | 1 PB |

```mermaid
flowchart LR
    B["1 Byte"] -->|"× ~1,000"| KB["1 KB<br/>a short text message"]
    KB -->|"× ~1,000"| MB["1 MB<br/>a photo"]
    MB -->|"× ~1,000"| GB["1 GB<br/>a movie"]
    GB -->|"× ~1,000"| TB["1 TB<br/>a large disk"]
    TB -->|"× ~1,000"| PB["1 PB<br/>a data center rack scale"]
```

> **Interview shortcut:** treat 2¹⁰ ≈ 10³. Being off by 2.4% per step doesn't matter in an estimate. (Strictly, 1 KiB = 1,024 bytes and 1 KB = 1,000 bytes, but interviewers accept either.)

### Multiplying units: the "zeros" trick

Thinking in powers of ten turns multiplication into adding zeros:

| Calculation | Think | Result |
| --- | --- | --- |
| 1 million users × 1 KB | 10⁶ × 10³ = 10⁹ bytes | 1 GB |
| 100 million × 2 KB | 10⁸ × 2×10³ = 2×10¹¹ | 200 GB |
| 1 billion × 500 bytes | 10⁹ × 5×10² = 5×10¹¹ | 500 GB |
| 30 million × 1 MB | 3×10⁷ × 10⁶ = 3×10¹³ | 30 TB |

```mermaid
flowchart LR
    T["Thousand 10³"] --> K["KB"]
    M["Million 10⁶"] --> MBB["MB"]
    Bn["Billion 10⁹"] --> G["GB"]
    Tr["Trillion 10¹²"] --> TBB["TB"]
    Q["Quadrillion 10¹⁵"] --> P["PB"]
```

## 1.2 Typical data sizes to memorize

| Data | Typical size |
| --- | --- |
| ASCII character | 1 byte |
| Unicode character (UTF-8) | 1–4 bytes |
| Boolean | 1 byte (in most storage) |
| Integer (int32) | 4 bytes |
| Long / timestamp (int64) | 8 bytes |
| UUID | 16 bytes binary, 36 bytes as text |
| IPv4 / IPv6 address | 4 / 16 bytes |
| Short text (tweet, title) | 100–300 bytes |
| Typical database row (user, order) | 0.5–2 KB |
| JSON API response | 1–50 KB |
| Web page HTML | 50–100 KB |
| Thumbnail image | 10–30 KB |
| Compressed photo | 200 KB – 2 MB |
| 1 minute of HD video | 50–100 MB |
| Log line / analytics event | 200 bytes – 1 KB |

## 1.3 Time constants

| Period | Seconds | Interview approximation |
| --- | --- | --- |
| 1 minute | 60 | 60 |
| 1 hour | 3,600 | 3.6 × 10³ |
| 1 day | 86,400 | **≈ 10⁵** |
| 1 month (30 days) | 2,592,000 | ≈ 2.5 × 10⁶ |
| 1 year | 31,536,000 | ≈ 3 × 10⁷ |

### Handy conversions from "per day" to "per second"

| Per day | Per second (exact) | Using 10⁵ |
| --- | --- | --- |
| 1 million | 11.6 | 10 |
| 10 million | 116 | 100 |
| 100 million | 1,157 | 1,000 |
| 1 billion | 11,574 | 10,000 |

```mermaid
flowchart LR
    DAY["X per day"] -->|"÷ 86,400 (≈ 10⁵)"| SEC["X per second"]
    SEC -->|"× 2 to 3 (daily peak)"| PEAK["Peak per second"]
    PEAK -->|"× 3 to 10 (events, sales)"| SPIKE["Extreme peak"]
```

> **Careful:** dividing by 10⁵ instead of 86,400 **underestimates** by ~14%. That's fine, but round **up** when sizing servers.

### Key takeaways

- 2¹⁰ ≈ 1 thousand, 2²⁰ ≈ 1 million, 2³⁰ ≈ 1 billion, 2⁴⁰ ≈ 1 trillion, 2⁵⁰ ≈ 1 quadrillion.
- Memorize common data sizes and that a day is ≈ 10⁵ seconds.
- 1 million per day ≈ 12 per second.

---

# 2. Building Block 2: Latency Numbers Every Programmer Should Know

## 2.1 The classic table (Jeff Dean, 2010)

These numbers show **how fast or slow** operations are relative to each other. Hardware has improved since 2010 (especially storage), but the **orders of magnitude** still guide design.

| Operation | Time (2010) | In µs / ms |
| --- | --- | --- |
| L1 cache reference | 0.5 ns | |
| Branch mispredict | 5 ns | |
| L2 cache reference | 7 ns | |
| Mutex lock/unlock | 100 ns | |
| Main memory reference | 100 ns | |
| Compress 1 KB with a fast compressor (Zippy/Snappy) | 10,000 ns | 10 µs |
| Send 2 KB over a 1 Gbps network | 20,000 ns | 20 µs |
| Read 1 MB sequentially from memory | 250,000 ns | 250 µs |
| Round trip within the same data center | 500,000 ns | 500 µs |
| Disk seek (spinning disk) | 10,000,000 ns | 10 ms |
| Read 1 MB sequentially from the network | 10,000,000 ns | 10 ms |
| Read 1 MB sequentially from disk | 30,000,000 ns | 30 ms |
| Send packet California → Netherlands → California | 150,000,000 ns | 150 ms |

**Units:** 1 ns = 10⁻⁹ s; 1 µs = 10⁻⁶ s = 1,000 ns; 1 ms = 10⁻³ s = 1,000 µs = 1,000,000 ns.

```mermaid
flowchart LR
    NS["nanosecond (ns)<br/>10⁻⁹ s"] -->|"× 1,000"| US["microsecond (µs)<br/>10⁻⁶ s"]
    US -->|"× 1,000"| MS["millisecond (ms)<br/>10⁻³ s"]
    MS -->|"× 1,000"| S["second (s)"]
```

### Modern ballpark values (approximate, hardware-dependent)

| Operation | 2010 | Today (roughly) | Why it changed |
| --- | --- | --- | --- |
| Main memory reference | 100 ns | ~100 ns | Memory latency barely improved |
| Read 1 MB sequentially from memory | 250 µs | a few µs | Much higher memory bandwidth |
| SSD random read | (not in table) | ~16–100 µs | SSDs replaced many disk workloads |
| Read 1 MB sequentially from SSD | — | ~50 µs – 1 ms | |
| Disk seek (HDD) | 10 ms | ~2–10 ms | Physics of spinning disks |
| Round trip within a data center | 500 µs | ~100–500 µs | Faster networks |
| Cross-continent round trip | 150 ms | ~150 ms | **Speed of light** doesn't improve |

## 2.2 Making the numbers human

Scale everything up so that **1 nanosecond = 1 second**:

| Operation | Real time | Human scale |
| --- | --- | --- |
| L1 cache reference | 0.5 ns | half a second |
| Main memory reference | 100 ns | ~1.7 minutes |
| Compress 1 KB | 10 µs | ~2.8 hours |
| SSD random read | ~16 µs | ~4.4 hours |
| Round trip in the same data center | 500 µs | ~5.8 days |
| Disk seek | 10 ms | ~4 months |
| Read 1 MB from disk | 30 ms | ~1 year |
| California → Netherlands → California | 150 ms | ~4.8 years |

```mermaid
flowchart LR
    L1["L1 cache<br/>half a second"] --> MEM["RAM<br/>~2 minutes"]
    MEM --> SSD["SSD read<br/>~4 hours"]
    SSD --> DC["Network round trip in DC<br/>~6 days"]
    DC --> HDD["Disk seek<br/>~4 months"]
    HDD --> WAN["Cross-continent packet<br/>~5 years"]
```

## 2.3 Visual comparison (log scale)

```mermaid
xychart-beta
    title "Latency in nanoseconds, log10 scale (2010 numbers)"
    x-axis ["L1", "L2", "RAM", "Compress 1KB", "Send 2KB", "Read 1MB RAM", "DC round trip", "Disk seek", "Read 1MB disk", "CA-NL-CA"]
    y-axis "log10(ns)" -1 --> 9
    bar [-0.3, 0.85, 2, 4, 4.3, 5.4, 5.7, 7, 7.5, 8.2]
```

> Each step up on this chart is **10× slower**. Memory is ~100,000× faster than a disk seek.

## 2.4 The five conclusions from the chapter

```mermaid
flowchart TB
    LAT["Latency numbers"] --> C1["Memory is fast,<br/>disk is slow"]
    LAT --> C2["Avoid disk seeks<br/>if possible"]
    LAT --> C3["Simple compression<br/>algorithms are fast"]
    LAT --> C4["Compress data before<br/>sending over the internet"]
    LAT --> C5["Data centers are in different<br/>regions: sending data between<br/>them takes time"]
```

| Conclusion | Design consequence | Example |
| --- | --- | --- |
| Memory is fast, disk is slow | Cache hot data in memory | Redis for product pages |
| Avoid disk seeks | Sequential I/O, indexes, SSDs, append-only logs | Kafka writes sequentially |
| Compression is cheap | CPU is cheaper than bandwidth | gzip/brotli API responses |
| Compress before sending | Less network time | Compressed images, Snappy in Kafka |
| Cross-region is slow | Keep chatty calls inside one region; replicate data near users | CDN, multi-region read replicas |

## 2.5 Using latency numbers in estimates

**Example: how long does a product page take if the server makes 5 sequential database queries?**

```mermaid
sequenceDiagram
    participant U as User (Europe)
    participant W as Web server (Europe region)
    participant DB as Database (same region)
    U->>W: request (~20 ms network to region)
    loop 5 sequential queries
        W->>DB: query (~0.5 ms round trip + ~1 ms execution)
    end
    W-->>U: response (~20 ms back)
    Note over U,DB: total ≈ 20 + 5 × 1.5 + 20 ≈ 48 ms
```

**Same page if the database were in another continent:** 5 × 150 ms = 750 ms just for the queries. Latency numbers immediately show why the app and its database must live in the **same region**.

### Key takeaways

- Know the orders of magnitude: memory ns, SSD tens of µs, data center round trip ~0.5 ms, disk seek ms, cross-continent ~150 ms.
- The speed of light limits cross-region calls; hardware upgrades don't fix that.
- Use these numbers to justify caching, compression, co-location and CDNs.

---

# 3. Building Block 3: Availability Numbers

## 3.1 Definitions

| Term | Meaning |
| --- | --- |
| **High availability** | A system is continuously operational for a long period |
| **Availability %** | Fraction of time the service works; 100% = zero downtime |
| **SLA** (service level agreement) | Formal promise from provider to customer about uptime, often with penalties |
| **SLO** (service level objective) | Internal target, usually stricter than the SLA |
| **SLI** (service level indicator) | The measured value (e.g. % successful requests) |
| **Error budget** | Allowed unavailability = 100% − SLO |

Major cloud providers (Amazon, Google, Microsoft) set their compute SLAs at **99.9% or higher**. Uptime is measured in **"nines"**: more nines means less downtime.

## 3.2 The nines table

| Availability | Downtime per day | per week | per month | per year |
| --- | --- | --- | --- | --- |
| 99% (two nines) | 14.40 min | 1.68 h | 7.31 h | 3.65 days |
| 99.9% (three nines) | 1.44 min | 10.08 min | 43.83 min | 8.77 h |
| 99.99% (four nines) | 8.64 s | 1.01 min | 4.38 min | 52.60 min |
| 99.999% (five nines) | 864 ms | 6.05 s | 26.30 s | 5.26 min |
| 99.9999% (six nines) | 86.4 ms | 604.8 ms | 2.63 s | 31.56 s |

```mermaid
xychart-beta
    title "Allowed downtime per year (minutes)"
    x-axis ["99%", "99.9%", "99.99%", "99.999%", "99.9999%"]
    y-axis "minutes per year" 0 --> 5300
    bar [5260, 526, 52.6, 5.26, 0.53]
```

### How to compute it

```
downtime per year = (1 − availability) × 365.25 days × 24 h × 60 min
99.9%  →  0.001 × 525,960 min  ≈ 526 min ≈ 8.77 hours
```

## 3.3 Composite availability

### Components in series (all must work)

```mermaid
flowchart LR
    U["User"] --> GW["Gateway<br/>99.95%"] --> O["Order service<br/>99.95%"] --> I["Inventory<br/>99.95%"] --> P["Payment<br/>99.95%"]
```

```
A_total = A1 × A2 × A3 × A4 = 0.9995⁴ ≈ 0.9980  →  99.80%
downtime ≈ 0.002 × 8,760 h ≈ 17.5 hours per year
```

**Each serial dependency lowers availability.** Four "very good" components produce a "not so good" result.

### Components in parallel (any one is enough)

```mermaid
flowchart LR
    LB["Load balancer"] --> S1["Server A<br/>99.9%"]
    LB --> S2["Server B<br/>99.9%"]
```

```
A_total = 1 − (1 − A1) × (1 − A2) = 1 − 0.001 × 0.001 = 99.9999%
```

**Redundancy raises availability**, as long as failures are independent (different zones, not the same bug).

| Pattern | Formula | Effect |
| --- | --- | --- |
| Series | A₁ × A₂ × … × Aₙ | Decreases |
| Parallel (redundant) | 1 − (1 − A₁)(1 − A₂)…(1 − Aₙ) | Increases |

### Error budget example

An SLO of 99.9% for checkout allows **43.8 minutes of downtime per month**. A risky deployment that causes 30 minutes of errors uses 68% of the month's budget.

### Key takeaways

- Each extra nine is 10× less downtime: 99.9% ≈ 8.8 h/year, 99.99% ≈ 53 min/year.
- Serial dependencies multiply availability down; redundancy raises it.
- SLAs are promises, SLOs are targets, SLIs are measurements.

---

# 4. The Estimation Method and Core Formulas

## 4.1 The 7-step method

```mermaid
flowchart TD
    S1["1 Clarify scope<br/>which features? which users?"] --> S2["2 Write assumptions<br/>users, actions/day, sizes, retention"]
    S2 --> S3["3 Traffic<br/>DAU → requests/day → QPS → peak QPS"]
    S3 --> S4["4 Storage<br/>record size × records/day × days × replication"]
    S4 --> S5["5 Bandwidth<br/>QPS × payload size"]
    S5 --> S6["6 Memory / cache<br/>hot data size"]
    S6 --> S7["7 Capacity<br/>servers, DB nodes, partitions"]
    S7 --> S8["Sanity check + design implications"]
```

## 4.2 Core formulas

| Quantity | Formula |
| --- | --- |
| DAU | MAU × % active daily |
| Requests per day | DAU × requests per user per day |
| Average QPS | requests per day ÷ 86,400 |
| Peak QPS | average QPS × peak factor (2–3× daily, 10×+ for events) |
| Read vs write QPS | total QPS split by read:write ratio |
| Storage per day | new records per day × record size |
| Total storage | storage per day × retention days × replication factor (× index/overhead factor) |
| Ingress bandwidth | write QPS × request size |
| Egress bandwidth | read QPS × response size |
| Cache memory | hot fraction × total data (or number of hot keys × value size) |
| Servers | peak QPS ÷ (QPS per server × target utilization) |
| Concurrency (Little's law) | in-flight requests = arrival rate × average latency |

### Little's law

```mermaid
flowchart LR
    L["L = λ × W"] --> EX["Example:<br/>78,000 req/s × 0.05 s<br/>= 3,900 requests in flight"]
```

`L` = average number of requests in the system, `λ` = arrival rate (QPS), `W` = average time in the system. Use it to size thread pools, connection pools and concurrent connections.

## 4.3 Peak factors

```mermaid
xychart-beta
    title "Typical e-commerce traffic over a day (thousand API requests/s)"
    x-axis ["00h", "03h", "06h", "09h", "12h", "15h", "18h", "21h"]
    y-axis "thousand req/s" 0 --> 90
    line [10, 5, 8, 22, 35, 30, 45, 78]
```

| Traffic pattern | Typical multiplier over the daily average |
| --- | --- |
| Normal daily peak (evening) | 2–3× |
| Weekly peak (weekend/Monday) | 3–4× |
| Seasonal event (Black Friday, holidays) | ~10× |
| Flash sale / viral spike | 20–50× for minutes |

## 4.4 Estimation template (copy into your interview notes)

```
ASSUMPTIONS
  MAU = ___   DAU % = ___   → DAU = ___
  actions/user/day: reads ___  writes ___
  record sizes: ___   media sizes: ___
  retention ___ years   replication ×___   peak ×___

TRAFFIC
  reads/day = ___   → read QPS = ___   → peak ___
  writes/day = ___  → write QPS = ___  → peak ___

STORAGE
  per day = ___   per year = ___   total (× years × replication) = ___

BANDWIDTH
  ingress = ___   egress = ___   CDN = ___

MEMORY
  cache = ___

CAPACITY
  app servers = ___   DB = ___   cache nodes = ___

DECISIONS
  ___
```

### Key takeaways

- Follow a fixed order: scope, assumptions, traffic, storage, bandwidth, memory, capacity.
- Memorize the formulas; most are multiplication and one division by 86,400.
- Always apply a peak factor and Little's law for concurrency.

---

# 5. Book Example: Twitter QPS and Storage

> The numbers are illustrative assumptions for practice, not real Twitter figures.

## 5.1 Assumptions

| Assumption | Value |
| --- | --- |
| Monthly active users | 300 million |
| Daily active share | 50% |
| Tweets per user per day | 2 |
| Tweets with media | 10% |
| Retention | 5 years |

## 5.2 QPS

```mermaid
flowchart LR
    MAU["300M MAU"] -->|"× 50%"| DAU["150M DAU"]
    DAU -->|"× 2 tweets"| TPD["300M tweets/day"]
    TPD -->|"÷ 86,400 s"| QPS["≈ 3,500 tweets/s"]
    QPS -->|"× 2 peak"| PEAK["≈ 7,000 tweets/s"]
```

```
DAU         = 300M × 50%            = 150M
Tweets/day  = 150M × 2              = 300M
Tweet QPS   = 300M ÷ 86,400 s       ≈ 3,472 ≈ 3,500
Peak QPS    = 2 × 3,500             ≈ 7,000
```

## 5.3 Media storage

| Field | Size |
| --- | --- |
| tweet_id | 64 bytes |
| text | 140 bytes |
| media | 1 MB |

```mermaid
flowchart LR
    T["300M tweets/day"] -->|"× 10% with media"| M["30M media tweets/day"]
    M -->|"× 1 MB"| D["30 TB/day"]
    D -->|"× 365 × 5"| Y["≈ 55 PB in 5 years"]
```

```
Media per day  = 150M × 2 × 10% × 1 MB = 30 TB
5-year media   = 30 TB × 365 × 5        = 54,750 TB ≈ 55 PB
```

### Extending the example (good to mention in interviews)

```
Text + id per tweet ≈ 64 + 140 = 204 bytes ≈ 200 bytes
Text per day        = 300M × 200 bytes = 60 GB/day
5 years             = 60 GB × 1,825 ≈ 110 TB      (tiny compared with 55 PB of media)
```

**Insight:** media is ~500× larger than text. The design must focus on **object storage + CDN** for media; the tweet text database is comparatively small.

### Key takeaways

- QPS comes from DAU × actions ÷ 86,400, then × peak factor.
- Storage comes from count × size × retention.
- Compare components to find what dominates (media here).

---

# 6. Full Use Case: Estimating an E-Commerce Platform ("ShopSphere")

We'll estimate a large online shop end to end, the way you would in an interview, and let the numbers drive design decisions.

```mermaid
flowchart LR
    S["6.1 Scope"] --> A["6.2 Assumptions"]
    A --> T["6.3 Read traffic"]
    T --> W["6.4 Write traffic"]
    W --> ST["6.5 Storage"]
    ST --> BW["6.6 Bandwidth"]
    BW --> C["6.7 Cache"]
    C --> SV["6.8 Servers and databases"]
    SV --> AV["6.9 Availability and latency"]
    AV --> SUM["6.10 Summary"]
    SUM --> DEC["6.11 Design decisions"]
```

## 6.1 Scope

**Interviewer:** "Estimate the capacity needed for a large e-commerce site like Amazon or Flipkart, at the scale of 100 million monthly users."

Clarifying questions and answers:

| Question | Answer (assumed) |
| --- | --- |
| Which features? | Browse categories, product pages, search, cart, checkout/orders, reviews, product images |
| Web and mobile? | Both, same backend APIs |
| Global? | One main region plus CDN worldwide |
| Retention? | Orders 5 years (legal), analytics events 1 year hot |
| Special events? | Black Friday: ~10× normal average traffic |
| Out of scope | Seller tools, recommendations ML training, warehouse systems |

```mermaid
flowchart TB
    subgraph inscope["In scope"]
        B["Browse / category pages"]
        P["Product detail pages"]
        SR["Search"]
        CT["Cart"]
        OR["Checkout / orders"]
        RV["Reviews"]
        IM["Product images"]
    end
    subgraph out["Out of scope"]
        SEL["Seller portal"]
        ML["ML training"]
        WH["Warehouse systems"]
    end
```

## 6.2 Assumptions

| # | Assumption | Value | Reasoning |
| --- | --- | --- | --- |
| A1 | Monthly active users (MAU) | 100 million | Given |
| A2 | Daily active ratio | 25% | Shopping isn't daily for everyone |
| A3 | Registered users | 200 million | Many inactive accounts |
| A4 | Category/home page views per DAU per day | 10 | |
| A5 | Product page views per DAU per day | 15 | |
| A6 | Searches per DAU per day | 5 | |
| A7 | Cart updates per DAU per day | 2 | |
| A8 | Conversion: DAU who order per day | 4% | 1 order each |
| A9 | Items per order | 3 | |
| A10 | Backend API calls per page view | 3 | Page data, cart badge, recommendations |
| A11 | Products in catalog (SKUs) | 10 million | |
| A12 | New products per day | 50,000 | |
| A13 | Images per product | 5, each stored in 3 sizes | Thumbnail 20 KB, medium 200 KB, large 1 MB |
| A14 | Peak factors | 3× daily, 10× Black Friday | |
| A15 | Replication factor for databases | 3 | Primary + 2 replicas |

> **Interview tip:** say these out loud and write them down. If the interviewer disagrees with one, you only change one line.

## 6.3 Read Traffic

### Step 1: Daily active users

```
DAU = MAU × 25% = 100M × 0.25 = 25 million
```

### Step 2: User actions per day

| Action | Per DAU | Per day | Average per second (÷ 86,400) |
| --- | --- | --- | --- |
| Home/category views | 10 | 250M | ≈ 2,894 |
| Product page views | 15 | 375M | ≈ 4,340 |
| Searches | 5 | 125M | ≈ 1,447 |
| **Total page views** | **30** | **750M** | **≈ 8,681** |

```mermaid
pie title Page views per day (750M)
    "Product pages 375M" : 375
    "Home and category 250M" : 250
    "Search 125M" : 125
```

### Step 3: Backend API requests

Each page view triggers ~3 API calls:

```
API requests/day = 750M × 3 = 2.25 billion
Average API QPS  = 2.25B ÷ 86,400 ≈ 26,042 ≈ 26K
(Quick approximation: 2.25B ÷ 10⁵ = 22,500: slightly low, round up)
```

### Step 4: Peaks

```
Daily peak QPS      = 26K × 3  ≈ 78K
Black Friday QPS    = 26K × 10 ≈ 260K
```

```mermaid
flowchart LR
    DAU["25M DAU"] -->|"× 30 page views"| PV["750M page views/day"]
    PV -->|"× 3 API calls"| API["2.25B API calls/day"]
    API -->|"÷ 86,400"| AVG["≈ 26K QPS average"]
    AVG -->|"× 3"| PK["≈ 78K QPS daily peak"]
    AVG -->|"× 10"| BF["≈ 260K QPS Black Friday"]
```

```mermaid
xychart-beta
    title "API QPS by traffic level (thousands)"
    x-axis ["Average", "Daily peak", "Black Friday"]
    y-axis "thousand requests/s" 0 --> 280
    bar [26, 78, 260]
```

### Search QPS separately (it needs its own cluster)

```
Search QPS average = 125M ÷ 86,400 ≈ 1,450
Daily peak         ≈ 4,300
Black Friday       ≈ 14,500
```

## 6.4 Write Traffic

### Orders

```
Orders/day          = 25M DAU × 4%           = 1 million orders/day
Orders/s (average)  = 1M ÷ 86,400            ≈ 11.6 orders/s
Orders/s (BF peak)  = 11.6 × 10              ≈ 116 orders/s
```

Each order causes about **10 database writes** (order row, 3 order items, payment record, 3 inventory updates, status history, outbox event):

```
Order-related DB writes average  = 11.6 × 10 ≈ 116 writes/s
Daily peak (× 3)                 ≈ 350 writes/s
Black Friday (× 10)              ≈ 1,160 writes/s
```

### Cart updates

```
Cart updates/day = 25M × 2      = 50M/day
Average          = 50M ÷ 86,400 ≈ 580 writes/s
Daily peak       ≈ 1,740 writes/s
Black Friday     ≈ 5,800 writes/s
```

### Read/write ratio

```mermaid
pie title Requests per second at daily peak
    "API reads ~70K" : 70
    "Cart writes ~1.7K" : 1.7
    "Order writes ~0.35K" : 0.35
```

```
Reads (≈ 90% of 78K API calls) ≈ 70K/s  vs  writes ≈ 2K/s  →  read:write ≈ 35:1
```

**This is a read-heavy system** → caching and read replicas pay off; writes are modest.

```mermaid
flowchart LR
    subgraph writes["Writes are small"]
        O["Orders: 11.6/s avg<br/>116/s Black Friday"]
        C["Cart: 580/s avg<br/>5,800/s Black Friday"]
    end
    subgraph reads["Reads are large"]
        R["API reads: ~23K/s avg<br/>~70K/s peak<br/>~234K/s Black Friday"]
    end
```

## 6.5 Storage

### 6.5.1 Product catalog (metadata)

| Field | Size |
| --- | --- |
| ID, SKU, prices, stock, timestamps | ~100 bytes |
| Title | ~200 bytes |
| Description | ~1 KB |
| Attributes (size, color, brand...) | ~700 bytes |
| **Total per product** | **≈ 2 KB** |

```
Catalog = 10M products × 2 KB = 20 GB
```

### 6.5.2 Product images

```
Per image (3 sizes)     = 20 KB + 200 KB + 1 MB = 1.22 MB
Per product (5 images)  = 5 × 1.22 MB           = 6.1 MB
Current catalog         = 10M × 6.1 MB          = 61 TB
New per day             = 50K × 6.1 MB          ≈ 305 GB/day
5 years of new images   = 305 GB × 1,825        ≈ 557 TB
Total after 5 years     ≈ 61 + 557              ≈ 618 TB  (object storage, e.g. S3)
```

### 6.5.3 Users

```
Users = 200M registered × 1 KB (profile, addresses, preferences) = 200 GB
```

### 6.5.4 Orders

| Part | Size |
| --- | --- |
| Order header (ids, totals, status, address snapshot) | ~1 KB |
| 3 order items × ~200 bytes | ~600 bytes |
| Payment and status history | ~400 bytes |
| **Total per order** | **≈ 2 KB** |

```
Per day           = 1M orders × 2 KB     = 2 GB/day
Per year          = 2 GB × 365           = 730 GB
5 years           = 730 GB × 5           = 3.65 TB
× 3 replicas                             ≈ 11 TB
× 1.5 for indexes                        ≈ 16 TB of disk across the cluster
```

### 6.5.5 Reviews

```
New reviews: 100K/day × 1 KB = 100 MB/day → 36.5 GB/year → ~183 GB in 5 years
```

### 6.5.6 Analytics / clickstream events

```
Events per DAU per day ≈ 40 (views, clicks, add-to-cart...)
Events/day            = 25M × 40          = 1 billion
Size                  = 1B × 500 bytes    = 500 GB/day
Per year                                  ≈ 182.5 TB  (data lake / cold storage)
```

### 6.5.7 Storage summary

| Data | Size today | 5-year total | Store |
| --- | --- | --- | --- |
| Product images | 61 TB | **≈ 618 TB** | Object storage + CDN |
| Clickstream events | — | **≈ 900 TB** (182.5 TB/yr × 5) | Data lake (compressed, tiered) |
| Orders | — | 3.65 TB (≈ 16 TB with replicas + indexes) | Relational DB |
| Users | 200 GB | ~300 GB | Relational DB |
| Reviews | — | ~183 GB | Relational DB / document store |
| Catalog metadata | 20 GB | ~30 GB with growth | Relational DB + search index |

```mermaid
pie title 5-year storage by data type (TB)
    "Clickstream events ~913" : 913
    "Product images ~618" : 618
    "Orders with replicas and indexes ~16" : 16
    "Users, reviews, catalog ~1" : 1
```

**Insight:** business data (orders, users, catalog) is tiny (tens of TB at most). **Images and analytics events dominate**, and both belong in cheap object storage, not in the transactional database.

## 6.6 Bandwidth

### API responses (egress)

```
Average JSON per page view (3 calls)   ≈ 20 KB
Egress/day   = 750M page views × 20 KB = 15 TB/day
Average      = 15 TB ÷ 86,400 s        ≈ 174 MB/s ≈ 1.4 Gbps
Daily peak (× 3)                       ≈ 4.2 Gbps
Black Friday (× 10)                    ≈ 14 Gbps
```

### Requests (ingress)

```
2.25B API calls × ~1 KB request ≈ 2.25 TB/day ≈ 26 MB/s average
Image uploads: 50K products × 5 images × 1 MB originals ≈ 250 GB/day
```

### Images via CDN

| Page | Images loaded | Bytes |
| --- | --- | --- |
| Product page | 1 medium (200 KB) + 4 thumbnails (4 × 20 KB) | 280 KB |
| Category page | 20 thumbnails (20 × 20 KB) | 400 KB |

```
Per DAU per day = 15 × 280 KB + 10 × 400 KB = 4.2 MB + 4 MB = 8.2 MB
CDN egress/day  = 25M × 8.2 MB              = 205 TB/day
Average         = 205 TB ÷ 86,400           ≈ 2.4 GB/s ≈ 19 Gbps
Daily peak                                  ≈ 57 Gbps
Origin traffic at 95% CDN hit ratio         ≈ 10 TB/day
```

```mermaid
flowchart LR
    U["25M users"] -->|"≈ 19 Gbps avg<br/>57 Gbps peak"| CDN["CDN edges"]
    CDN -->|"5% misses<br/>≈ 10 TB/day"| ORIG["Object storage (origin)"]
    U -->|"≈ 1.4 Gbps avg<br/>4.2 Gbps peak"| API["API servers"]
```

**Insight:** images are **~14× more traffic** than API responses (19 vs 1.4 Gbps). Without a CDN, the origin would need tens of Gbps; with it, origin traffic is small.

## 6.7 Cache Memory

### Naive approach (80/20 rule on request volume)

```
Daily read volume = 750M page views × 20 KB = 15 TB
Cache 20%                                   = 3 TB    ← overestimate!
```

This counts **every request**, including millions of requests for the **same** popular products. Caches store **unique keys**, so size by unique hot objects instead.

### Better approach: unique hot data

| Cache content | Calculation | Size |
| --- | --- | --- |
| Product details (cache all) | 10M × 2 KB | 20 GB |
| Search results (top 1M queries) | 1M × 20 KB | 20 GB |
| Sessions (worst case: all DAU) | 25M × 2 KB | 50 GB |
| Active carts | 10M × 2 KB | 20 GB |
| **Total data** | | **110 GB** |
| + 30% headroom (fragmentation, growth) | 110 × 1.3 | 143 GB |
| × 2 (each primary has a replica) | 143 × 2 | **≈ 290 GB RAM** |

```mermaid
pie title Cache data (110 GB)
    "Sessions 50 GB" : 50
    "Product details 20 GB" : 20
    "Search results 20 GB" : 20
    "Carts 20 GB" : 20
```

```mermaid
flowchart LR
    subgraph redis["Redis cluster"]
        P1["Primary 1<br/>64 GB"] --- R1["Replica 1"]
        P2["Primary 2<br/>64 GB"] --- R2["Replica 2"]
        P3["Primary 3<br/>64 GB"] --- R3["Replica 3"]
    end
    note["3 primaries × 64 GB = 192 GB usable<br/>≥ 143 GB needed"]
```

**Result:** a Redis cluster with ~3 primaries of 64 GB plus replicas (6 nodes) holds everything hot, including the **entire** product catalog.

## 6.8 Servers and Databases

### 6.8.1 Application (API) servers

Assumption: one 8-vCPU instance running the Spring Boot API serves **~2,000 requests/s** (mostly cache-backed reads). Target **70% utilization** to keep headroom.

```
Servers = peak QPS ÷ (per-server QPS × 0.7)

Daily peak:    78,000  ÷ (2,000 × 0.7) ≈ 56 servers
Black Friday:  260,000 ÷ (2,000 × 0.7) ≈ 187 servers
Average:       26,000  ÷ 1,400         ≈ 19 servers
Night (≈ 13K): 13,000  ÷ 1,400         ≈ 10 servers (+ spares)
```

```mermaid
xychart-beta
    title "API servers needed (autoscaling range)"
    x-axis ["Night", "Average", "Daily peak", "Black Friday"]
    y-axis "servers" 0 --> 200
    bar [10, 19, 56, 187]
```

→ **Autoscaling between ~20 and ~190 instances**, pre-scaled before Black Friday.

### 6.8.2 Concurrency with Little's law

```
In-flight requests = peak QPS × average latency = 78,000 × 0.05 s = 3,900
Per server         = 3,900 ÷ 56                                    ≈ 70 concurrent requests
```

Each server needs ~70 concurrent handlers: easily handled by a thread pool of a few hundred threads or virtual threads. Database connection pools are sized separately (most requests hit the cache).

### 6.8.3 Relational database (orders, users, catalog)

**Writes** (from 6.4): ~350/s at daily peak, ~1,160/s on Black Friday (+ cart writes go to Redis).

**Reads** reaching the DB (assume 90% of API calls are reads and the cache hit ratio is 90%):

```
DB reads at daily peak   = 78K × 0.9 × 10% ≈ 7,000/s
DB reads on Black Friday = 260K × 0.9 × 10% ≈ 23,400/s
  (pre-warm caches to reach 95–98% hit ratio on Black Friday → 5–12K/s)
```

| Need | Estimate | Capacity guess | Result |
| --- | --- | --- | --- |
| Writes | ≤ ~1.2K/s | One modern PostgreSQL primary handles several thousand simple writes/s | **1 primary** |
| Reads | 7K/s peak, ~12K/s BF with good caching | ~5K simple indexed reads/s per replica (conservative) | **2–3 replicas** (scale to ~4 on BF) |
| Data | ~4 TB primary data in 5 years | Fits on one server with table partitioning by month | **No sharding needed yet** |

```mermaid
flowchart TB
    APP["API servers"] -->|"writes ≤ 1.2K/s"| PRI[("PostgreSQL primary")]
    APP -->|"reads 7–12K/s"| REP1[("Replica 1")]
    APP --> REP2[("Replica 2")]
    APP --> REP3[("Replica 3")]
    PRI --> REP1
    PRI --> REP2
    PRI --> REP3
```

### 6.8.4 Search cluster

```
Search QPS: 4.3K daily peak, 14.5K Black Friday
Index size: 10M products × 5 KB (indexed fields + doc) = 50 GB primary
            × (1 primary + 2 replica copies)            = 150 GB
Assume ~1,500 queries/s per search node → 3 nodes normal peak, ~10 nodes on Black Friday
```

### 6.8.5 Event streaming (Kafka)

```
Events:  1B/day ≈ 11.6K events/s average, ≈ 35K/s peak
Volume:  500 GB/day ≈ 5.8 MB/s average, ≈ 17 MB/s peak
Retention 7 days on Kafka: 500 GB × 7 × 3 replicas ≈ 10.5 TB disk
```

A small Kafka cluster (3–6 brokers) handles this; partitions (e.g. 24–48 per topic) are chosen for **consumer parallelism**, not throughput.

### 6.8.6 Object storage and CDN

| Item | Estimate |
| --- | --- |
| Images stored | 61 TB today → ~618 TB in 5 years |
| CDN egress | ~205 TB/day (≈ 19 Gbps average, 57 Gbps peak) |
| Origin reads | ~10 TB/day at 95% hit ratio |

## 6.9 Availability and Latency Budget

### Checkout availability

```mermaid
flowchart LR
    U["User"] --> LB["Load balancer<br/>99.99%"] --> API["Checkout API<br/>99.95%"] --> DB["Orders DB<br/>99.95%"] --> PAY["Payment provider<br/>99.95%"]
```

```
Serial: 0.9999 × 0.9995 × 0.9995 × 0.9995 ≈ 0.9984 → 99.84%
Downtime ≈ 0.0016 × 8,760 h ≈ 14 hours/year
```

To reach a **99.95% SLO**, add redundancy or asynchronous paths:
- Run API instances across 3 availability zones (parallel → API tier ≈ 99.999%+).
- Database with automatic failover to a replica.
- Two payment providers with fallback: 1 − (0.0005 × 0.0005) ≈ 99.99998%.

```mermaid
flowchart LR
    U["User"] --> LB["LB (redundant)"]
    LB --> A1["API zone A"]
    LB --> A2["API zone B"]
    LB --> A3["API zone C"]
    A1 --> DB[("DB primary + failover")]
    A2 --> DB
    A3 --> DB
    DB --> P1["Payment provider 1"]
    DB -.->|"fallback"| P2["Payment provider 2"]
```

### Checkout latency budget (target p99 < 800 ms)

```mermaid
gantt
    title Checkout request latency budget (ms)
    dateFormat X
    axisFormat %L
    section Network
    Client to edge and LB        :a1, 0, 40
    section Services
    Auth and validation          :a2, 40, 50
    Inventory reservation DB     :a3, 50, 70
    Order write transaction      :a4, 70, 95
    Payment provider call        :a5, 95, 395
    Publish event, respond       :a6, 395, 410
    section Network
    Response to client           :a7, 410, 450
```

| Step | Budget |
| --- | --- |
| Client → edge → load balancer | ~40 ms |
| Auth and validation | ~10 ms |
| Inventory reservation (DB in same region) | ~20 ms |
| Order write transaction | ~25 ms |
| External payment provider | ~300 ms (dominant) |
| Publish event + respond | ~15 ms |
| Response back to client | ~40 ms |
| **Total (typical)** | **≈ 450 ms**, leaving headroom for p99 |

**Insight from latency numbers:** the payment provider (cross-company, often cross-region) dominates. Everything else must stay in one region; a single cross-continent DB call (~150 ms each) would blow the budget.

## 6.10 Summary of Estimates

| Metric | Average | Daily peak | Black Friday |
| --- | --- | --- | --- |
| DAU | 25M | — | — |
| Page views/s | 8.7K | 26K | 87K |
| API QPS | 26K | 78K | 260K |
| Search QPS | 1.45K | 4.3K | 14.5K |
| Orders/s | 11.6 | 35 | 116 |
| DB writes/s | 116 | 350 | 1,160 |
| Cart writes/s (Redis) | 580 | 1,740 | 5,800 |
| DB reads/s (after cache) | 2.3K | 7K | 5–12K (warm cache) |
| API egress | 1.4 Gbps | 4.2 Gbps | 14 Gbps |
| CDN egress | 19 Gbps | 57 Gbps | ~190 Gbps |
| API servers | ~19 | ~56 | ~187 |

| Storage | Value |
| --- | --- |
| Orders (5 years) | 3.65 TB (~16 TB with replicas and indexes) |
| Product images (5 years) | ~618 TB |
| Clickstream (per year) | ~183 TB |
| Cache RAM | ~290 GB (incl. replicas) |
| Search index | ~150 GB (incl. replicas) |

### Architecture annotated with the numbers

```mermaid
flowchart TB
    U["25M DAU<br/>web + mobile"] -->|"images ≈ 19 Gbps avg"| CDN["CDN"]
    CDN -->|"≈ 10 TB/day misses"| S3[("Object storage<br/>61 TB → 618 TB")]
    U -->|"API 26K avg / 78K peak / 260K BF QPS"| LB["Load balancer"]
    LB --> API["API servers<br/>autoscale 20 – 190"]
    API --> REDIS["Redis cluster<br/>~290 GB RAM"]
    API -->|"≤ 1.2K writes/s"| PG[("PostgreSQL primary<br/>orders ≈ 3.65 TB / 5 yrs")]
    API -->|"7–12K reads/s"| PGR[("2–4 read replicas")]
    PG --> PGR
    API -->|"4.3K–14.5K QPS"| ES["Search cluster<br/>3 – 10 nodes, 150 GB"]
    API -->|"1B events/day ≈ 17 MB/s peak"| K[("Kafka<br/>3–6 brokers")]
    K --> LAKE[("Data lake<br/>~183 TB/year")]
```

## 6.11 What the Numbers Tell Us (Design Decisions)

| Observation | Decision |
| --- | --- |
| Read:write ≈ 35:1 | Invest in caching and read replicas, not write scaling |
| Entire catalog = 20 GB | Cache **all** products in Redis |
| Orders = 3.65 TB in 5 years, ≤ 1.2K writes/s | **One** PostgreSQL primary with partitioning; **no sharding** needed now |
| Images = 618 TB, 19–57 Gbps | Object storage + CDN are mandatory |
| Clickstream = 183 TB/year | Kafka → compressed data lake, not the OLTP database |
| Black Friday = 10× | Autoscaling, pre-warming caches, load tests at 260K QPS |
| Payment dominates latency | Keep internal calls in one region; consider async confirmation |
| 99.84% with serial dependencies | Multi-zone redundancy, DB failover, backup payment provider |

### When would we need sharding?

```mermaid
flowchart TD
    Q1{"Write QPS > what one primary handles<br/>(~5–10K/s)?"} -->|yes| SH["Shard"]
    Q1 -->|no| Q2{"Data > a few TB per server<br/>and growing fast?"}
    Q2 -->|yes| SH
    Q2 -->|no| NS["Stay on one primary + replicas"]
```

At 10× today's order volume (10M orders/day, ~12K writes/s on Black Friday, ~36 TB of orders), sharding orders by `customer_id` would become necessary. **That's the kind of statement interviewers love: numbers plus a threshold.**

## 6.12 Saying It in the Interview (≈ 5 minutes)

> "Let me estimate. 100M monthly users, I'll assume 25% are daily, so 25M DAU. Each does about 30 page views, so 750M page views a day; with ~3 API calls each that's 2.25 billion calls, divided by roughly 10⁵ seconds gives about 26K QPS on average. With a 3× evening peak that's ~78K QPS, and Black Friday at 10× is ~260K QPS.
>
> Writes are small: 4% conversion gives 1M orders a day, about 12 orders per second, ~120 on Black Friday. With about 10 DB writes per order, that's at most ~1,200 writes a second: one PostgreSQL primary handles that.
>
> Storage: an order is ~2 KB, so 2 GB a day, under 4 TB in 5 years: no sharding needed. Images dominate: 10M products × 5 images × 3 sizes is about 61 TB, growing to ~600 TB, so object storage plus a CDN. CDN traffic is about 19 Gbps on average.
>
> The whole catalog is only 20 GB, so I'd cache all of it in Redis; with sessions, carts and search results, about 110 GB of hot data, ~290 GB with headroom and replicas.
>
> At ~2,000 requests per server and 70% utilization, that's ~56 servers at the daily peak and ~190 on Black Friday, so we autoscale."

### Key takeaways

- Break traffic into actions per user, then convert to QPS and peaks.
- Size storage per data type; find what dominates (images, events).
- Size caches by unique hot data, not request volume.
- Turn every number into a design decision.

---

# 7. An Estimation Calculator in Java

```java
import java.util.Locale;

public final class EcommerceEstimator {

    static final double SECONDS_PER_DAY = 86_400;

    record Assumptions(double mau, double dailyActiveRatio, int pageViewsPerUser, int apiCallsPerPageView,
                       double orderConversion, int dbWritesPerOrder, double orderSizeBytes,
                       int retentionYears, int replicationFactor, double peakFactor, double blackFridayFactor,
                       double qpsPerServer, double targetUtilization) { }

    public static void main(String[] args) {
        var a = new Assumptions(100e6, 0.25, 30, 3, 0.04, 10, 2_000, 5, 3, 3, 10, 2_000, 0.7);

        double dau = a.mau() * a.dailyActiveRatio();
        double apiPerDay = dau * a.pageViewsPerUser() * a.apiCallsPerPageView();
        double avgQps = apiPerDay / SECONDS_PER_DAY;
        double peakQps = avgQps * a.peakFactor();
        double bfQps = avgQps * a.blackFridayFactor();

        double ordersPerDay = dau * a.orderConversion();
        double orderWritesBf = ordersPerDay * a.dbWritesPerOrder() / SECONDS_PER_DAY * a.blackFridayFactor();

        double orderBytes5y = ordersPerDay * a.orderSizeBytes() * 365 * a.retentionYears();
        double servers = Math.ceil(peakQps / (a.qpsPerServer() * a.targetUtilization()));
        double serversBf = Math.ceil(bfQps / (a.qpsPerServer() * a.targetUtilization()));

        System.out.printf(Locale.US, "DAU:                 %s%n", human(dau));
        System.out.printf(Locale.US, "API QPS avg/peak/BF: %s / %s / %s%n", human(avgQps), human(peakQps), human(bfQps));
        System.out.printf(Locale.US, "Orders per day:      %s%n", human(ordersPerDay));
        System.out.printf(Locale.US, "Order writes/s (BF): %s%n", human(orderWritesBf));
        System.out.printf(Locale.US, "Orders 5y:           %s (x%d replicas = %s)%n",
                bytes(orderBytes5y), a.replicationFactor(), bytes(orderBytes5y * a.replicationFactor()));
        System.out.printf(Locale.US, "API servers:         %.0f peak, %.0f Black Friday%n", servers, serversBf);
    }

    static String human(double v) {
        if (v >= 1e9) return String.format(Locale.US, "%.2fB", v / 1e9);
        if (v >= 1e6) return String.format(Locale.US, "%.2fM", v / 1e6);
        if (v >= 1e3) return String.format(Locale.US, "%.1fK", v / 1e3);
        return String.format(Locale.US, "%.1f", v);
    }

    static String bytes(double b) {
        String[] units = { "B", "KB", "MB", "GB", "TB", "PB" };
        int i = 0;
        while (b >= 1000 && i < units.length - 1) { b /= 1000; i++; }
        return String.format(Locale.US, "%.2f %s", b, units[i]);
    }
}
```

Output:

```
DAU:                 25.00M
API QPS avg/peak/BF: 26.0K / 78.1K / 260.4K
Orders per day:      1.00M
Order writes/s (BF): 1.2K
Orders 5y:           3.65 TB (x3 replicas = 10.95 TB)
API servers:         56 peak, 187 Black Friday
```

Change one assumption (e.g. conversion to 6%) and every number updates: useful for practicing "what if" questions.

---

# 8. Tips and Common Mistakes

## 8.1 The chapter's four tips, expanded

```mermaid
flowchart TB
    T["Estimation tips"] --> T1["Round and approximate<br/>99,987 ÷ 9.1 → 100,000 ÷ 10"]
    T --> T2["Write down assumptions<br/>refer back to them later"]
    T --> T3["Label units<br/>5 MB, not 5"]
    T --> T4["Practice common estimates<br/>QPS, peak QPS, storage,<br/>cache, number of servers"]
```

| Tip | Why | Example |
| --- | --- | --- |
| Round aggressively | Precision isn't expected; speed and clarity are | 86,400 → 10⁵; 3,472 → 3,500 |
| Write assumptions | Interviewer can adjust one; you reuse them | "Conversion 4%" |
| Label every unit | Avoid KB/MB/GB mix-ups | "2 GB/day", never "2/day" |
| Practice | Familiarity makes it fast | Practice problems in Part 9 |
| Process over result | Interviewers grade reasoning | Say each step out loud |

## 8.2 More practical tips

| Tip | Detail |
| --- | --- |
| Use powers of ten | 25M × 2 KB = 25×10⁶ × 2×10³ = 50×10⁹ = 50 GB |
| Separate reads and writes | They drive different components |
| Apply peak factors | Average QPS never sizes servers |
| Find the dominant term | Images vs text, events vs orders |
| Sanity-check results | "260K QPS for 25M DAU: ~10 requests/s per online user at peak? plausible?" |
| Turn numbers into decisions | "Fits in RAM → cache everything" |
| Keep it under ~5–10 minutes | Estimation supports the design; it isn't the design |

## 8.3 Common mistakes

| Mistake | Fix |
| --- | --- |
| Forgetting units | Write units on every line |
| Mixing bits and bytes in bandwidth | 1 Gbps = 125 MB/s (bits ÷ 8) |
| Using MAU instead of DAU for daily traffic | Convert MAU → DAU first |
| Sizing servers on average QPS | Use peak QPS and target utilization |
| Forgetting replication and indexes | × replication factor, × ~1.5 overhead |
| Sizing cache by request volume | Size by unique hot objects |
| Too much precision | Round; 3,472 → 3,500 |
| Silent assumptions | Say them aloud and write them down |
| Not checking which component dominates | Compare magnitudes |
| Spending 20 minutes on math | Keep it brisk and purposeful |

### Bits vs bytes reminder

```mermaid
flowchart LR
    G["1 Gbps (gigabit/s)"] -->|"÷ 8"| B["125 MB/s (megabytes/s)"]
    B2["174 MB/s"] -->|"× 8"| G2["≈ 1.4 Gbps"]
```

---

# 9. Practice Problems with Solutions

## 9.1 URL shortener

**Assumptions:** 100M new URLs/day, read:write = 10:1, keep 10 years, each record ~500 bytes.

```
Write QPS   = 100M ÷ 86,400       ≈ 1,160/s
Read QPS    = 10 × 1,160          ≈ 11,600/s   (peak ×2 ≈ 23K)
Records     = 100M × 365 × 10     = 365 billion
Storage     = 365B × 500 bytes    ≈ 182.5 TB
Cache (20% of daily reads, unique-ish): 0.2 × 1B reads × 500 B ≈ 100 GB
```

**Decision:** writes are modest, storage is large over time → key-value store, sharded by short key; heavy caching for reads.

## 9.2 Chat application

**Assumptions:** 50M DAU, 40 messages sent per user per day, 100 bytes per message, keep forever (estimate 5 years).

```
Messages/day  = 50M × 40           = 2 billion
Write QPS     = 2B ÷ 86,400        ≈ 23K/s   (peak ×3 ≈ 70K/s)
Storage/day   = 2B × 100 bytes     = 200 GB/day
5 years       = 200 GB × 1,825     ≈ 365 TB  (× 3 replicas ≈ 1.1 PB)
Concurrent connections (20% of DAU online at peak) = 10M WebSocket connections
At ~100K connections per server → ~100 chat servers
```

**Decision:** very write-heavy → wide-column store (Cassandra/HBase), partition by conversation; connection servers sized by concurrent connections.

## 9.3 Video streaming

**Assumptions:** 5M DAU, each watches 30 minutes/day at 3 Mbps; 500 hours of video uploaded per day, stored in 4 resolutions averaging 1 GB/hour each.

```
Viewing bandwidth (average) = 5M × 1,800 s × 3 Mbps ÷ 86,400 s ≈ 312 Gbps (all via CDN)
Daily viewing data          = 5M × 1,800 s × 0.375 MB/s         ≈ 3.4 PB/day of egress
Upload storage per day      = 500 h × 4 resolutions × 1 GB      = 2 TB/day → ~730 TB/year
```

**Decision:** CDN cost dominates everything; storage is secondary.

## 9.4 Ride-hailing location updates

**Assumptions:** 1M active drivers at peak, each sends a GPS update every 4 seconds, 100 bytes per update.

```
Write QPS     = 1M ÷ 4         = 250K updates/s
Ingress       = 250K × 100 B   = 25 MB/s ≈ 200 Mbps
Keep latest location only in memory: 1M × 100 B = 100 MB (tiny)
History (1 day) = 250K × 86,400 × 100 B ≈ 2.2 TB/day
```

**Decision:** current locations fit in memory (geospatial index in Redis); history goes to a time-series/object store.

## 9.5 Quick-fire exercises

| Question | Answer |
| --- | --- |
| 50M requests/day = ? QPS | ≈ 580 |
| 1 KB × 1 billion = ? | 1 TB |
| 99.99% availability = ? downtime/year | ≈ 52.6 min |
| 10 Gbps = ? MB/s | 1,250 MB/s |
| 200 bytes × 3 billion per day × 365 = ? | ≈ 219 TB/year |
| 3 services in series at 99.9% each = ? | ≈ 99.7% |

---

# 10. Interview Questions and Answers

**Q1. What is back-of-the-envelope estimation and why is it used in system design interviews?**
A: Quick approximate calculations based on assumptions and well-known numbers, used to judge which designs can meet requirements. Interviewers use it to test whether you can connect requirements to capacity, spot dominant costs and justify design choices.

**Q2. How do you convert daily requests to QPS?**
A: Divide by 86,400 seconds (≈ 10⁵ for mental math), then multiply by a peak factor (2–3× for daily peaks, more for events). Example: 100M requests/day ≈ 1,160 QPS average, ~3,500 at a 3× peak.

**Q3. Why does knowing powers of two matter?**
A: Data volumes are expressed in KB, MB, GB, TB and PB, each ~1,000× the previous one. Knowing that 2¹⁰ ≈ 10³ lets you multiply counts by sizes quickly and avoid order-of-magnitude errors.

**Q4. Name some latency numbers you should know and what they imply.**
A: Memory reference ~100 ns, SSD random read ~tens of µs, data center round trip ~0.5 ms, disk seek ~10 ms, cross-continent round trip ~150 ms. Implications: cache in memory, avoid disk seeks, compress before sending, keep chatty services in one region, use CDNs for distant users.

**Q5. How much downtime does 99.99% allow per year?**
A: About 52.6 minutes per year (≈ 4.4 minutes per month).

**Q6. Four services in series each have 99.9% availability. What's the overall availability?**
A: 0.999⁴ ≈ 99.6%, about 35 hours of downtime per year. Serial dependencies reduce availability; redundancy and asynchronous designs improve it.

**Q7. What's the difference between SLA, SLO and SLI?**
A: SLA is the contractual promise to customers, SLO is the internal target (usually stricter), SLI is the measured indicator (e.g. success rate or latency percentile).

**Q8. How do you estimate storage for a feature?**
A: Records per day × record size × retention period × replication factor, plus overhead for indexes (~1.5×). Estimate media separately; it usually dominates.

**Q9. How do you estimate cache size?**
A: Identify hot data and size it by unique keys × value size, then add headroom and replicas. The 80/20 rule (cache 20% of daily data) is a quick starting point but can overestimate if computed from request volume.

**Q10. How do you estimate the number of servers?**
A: Peak QPS ÷ (QPS one server handles × target utilization such as 70%), rounded up, plus spares for failures. Use Little's law to check concurrency per server.

**Q11. What is Little's law and how is it useful?**
A: L = λ × W: concurrent requests = arrival rate × average latency. It sizes thread pools and connection pools: 78K QPS × 50 ms ≈ 3,900 concurrent requests.

**Q12. Estimate bandwidth for an API with 20K QPS and 10 KB responses.**
A: 20K × 10 KB = 200 MB/s ≈ 1.6 Gbps egress.

**Q13. How do you handle uncertainty in assumptions?**
A: State them explicitly, choose round, plausible values, show sensitivity ("if conversion doubles, writes double but still fit one primary") and invite the interviewer to adjust.

**Q14. What peak factor would you use for an e-commerce site?**
A: 2–3× the daily average for normal peaks, ~10× for Black Friday-type events and higher for flash sales. Design autoscaling and load tests around the extreme case.

**Q15. In the e-commerce example, why didn't we shard the database?**
A: Order data is ~3.65 TB over 5 years and writes peak at ~1,200/s, which one modern primary with partitioning and replicas handles. Sharding adds complexity; we'd introduce it at roughly 10× the volume.

**Q16. Why is the CDN essential in the e-commerce example?**
A: Image traffic is ~19 Gbps on average and ~57 Gbps at peak, about 14× the API traffic. Serving that from origin servers would be expensive and slow for distant users; a CDN with a 95% hit ratio cuts origin traffic to ~10 TB/day.

**Q17. A candidate says "we need 3 TB of cache" using the 80/20 rule on daily request volume. What's wrong?**
A: Requests repeat the same keys; caches store unique objects. Sizing by unique hot objects (catalog 20 GB, sessions 50 GB, etc.) gives ~110 GB, far less.

**Q18. Which is bigger: 1 Gbps or 100 MB/s?**
A: 1 Gbps = 125 MB/s, so 1 Gbps is bigger.

**Q19. How long should estimation take in the interview?**
A: Usually 5–10 minutes. Enough to justify the design; move on once the key numbers and implications are clear.

**Q20. Estimate the storage needed to keep 1 billion analytics events per day for a year at 500 bytes each.**
A: 1B × 500 B = 500 GB/day × 365 ≈ 182.5 TB/year, before compression and replication; store in a compressed, tiered data lake.

---

# 11. Cheat Sheet

## Numbers to memorize

| Category | Value |
| --- | --- |
| Seconds per day | 86,400 ≈ 10⁵ |
| 1M per day | ≈ 12 per second |
| KB / MB / GB / TB / PB | 10³ / 10⁶ / 10⁹ / 10¹² / 10¹⁵ bytes |
| Memory reference | ~100 ns |
| SSD random read | ~16–100 µs |
| Same data center round trip | ~0.5 ms |
| Disk seek | ~10 ms |
| Cross-continent round trip | ~150 ms |
| 99.9% / 99.99% / 99.999% | 8.77 h / 52.6 min / 5.26 min downtime per year |
| 1 Gbps | 125 MB/s |

## Formulas

```
DAU           = MAU × daily ratio
QPS           = requests/day ÷ 86,400
Peak QPS      = QPS × peak factor
Storage       = count/day × size × days × replication × overhead
Bandwidth     = QPS × payload size
Cache         = unique hot keys × value size × headroom × replicas
Servers       = peak QPS ÷ (per-server QPS × utilization)
Concurrency   = QPS × latency          (Little's law)
Series avail  = A1 × A2 × ...
Parallel avail= 1 − (1−A1)(1−A2)...
```

## The estimation flow

```mermaid
flowchart LR
    A["Assumptions"] --> B["Traffic<br/>QPS + peaks"]
    B --> C["Storage"]
    C --> D["Bandwidth"]
    D --> E["Cache"]
    E --> F["Servers / DB"]
    F --> G["Decisions"]
```

## E-commerce example at a glance

| Metric | Value |
| --- | --- |
| DAU | 25M |
| API QPS | 26K avg / 78K peak / 260K Black Friday |
| Orders | 1M/day ≈ 12/s (116/s Black Friday) |
| DB writes | ≤ ~1,200/s → one primary |
| Orders storage | 3.65 TB / 5 years → no sharding yet |
| Images | 61 TB → 618 TB → object storage + CDN |
| CDN | ~19 Gbps average |
| Cache | ~110 GB hot data (~290 GB RAM with headroom + replicas) |
| API servers | ~56 at peak, ~187 on Black Friday |

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 2
- Jeff Dean, "Designs, Lessons and Advice from Building Large Distributed Systems" (source of the latency numbers) and the High Scalability article "Google Pro Tip: Use Back-of-the-Envelope Calculations to Choose the Best Design"
- Colin Scott, "Latency Numbers Every Programmer Should Know" (interactive, year-adjusted visualization)
- Donne Martin, *The System Design Primer* (GitHub): powers of two and latency tables
- Cloud provider SLA pages (AWS, Google Cloud, Azure)

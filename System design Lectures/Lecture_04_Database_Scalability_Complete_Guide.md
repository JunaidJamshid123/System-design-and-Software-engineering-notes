# 🗄️ Database Scalability & Optimization: The Complete Guide

> **Lecture 04 · System Design Masterclass (Cohort 6)**
> Notes expanded from the whiteboard, with theory, diagrams, examples, and trade-offs.

**How to use these notes:** read sections 1–2 first (the problems and the main idea of scaling out), then go in order. Most sections end with **🧠 Key takeaways** (and **⚠️ Common pitfalls** where relevant). Section 15 has a one-page cheat sheet, interview questions with answers, and a glossary.

**Diagram legend:** `─▶` data/request flow · `✓` works / stays · `✗` fails / moves · `D` driver · `@` rider · `R` replica · `(W)` accepts writes · `(r)` read-only

**Learning path:**

```mermaid
flowchart LR
    A["1. Problems"] --> B["2-6. Sharding<br/>& Partitioning"]
    B --> C["7. Vertical<br/>Scaling"]
    C --> D["8-9. Replication<br/>& Consistency"]
    D --> E["10. Caching"]
    E --> F["11-12. Indexing"]
    F --> G["13. Big Picture"]
    G --> H["14. Uber<br/>Case Study"]
```

---

## 📑 Table of Contents

1. [Why Databases Need to Scale](#1-why-databases-need-to-scale)
2. [Approach #1: Sharding (Scale-Out)](#2-approach-1-sharding-scale-out)
3. [Consistent Hashing](#3-consistent-hashing)
4. [Problems That Sharding Creates](#4-problems-that-sharding-creates)
5. [Sharding Strategies](#5-sharding-strategies)
6. [Sharding vs Partitioning](#6-sharding-vs-partitioning)
7. [Approach #2: Vertical Scaling (Scale-Up)](#7-approach-2-vertical-scaling-scale-up)
8. [Approach #3: Replication](#8-approach-3-replication)
9. [Replication Modes & Consistency](#9-replication-modes--consistency)
10. [Approach #4: Caching (Bonus: Filling the Gap)](#10-approach-4-caching-bonus-filling-the-gap)
11. [Approach #5: Indexing & Query Optimization](#11-approach-5-indexing--query-optimization)
12. [Types of Indexes](#12-types-of-indexes)
13. [Summary: The Big Picture](#13-summary-the-big-picture)
14. [Case Study: Uber App](#14-case-study-uber-app)
15. [Quick Revision Cheat Sheet](#15-quick-revision-cheat-sheet)

---

## 1. Why Databases Need to Scale

### 📖 Theory

A database that works perfectly with 10,000 rows can collapse at 1 billion rows. As data and traffic grow, three things break down: **search speed**, **storage capacity**, and **write throughput**. Every technique in this lecture fixes one or more of these.

### 📈 Time to Complete vs Size of Input Data

```
 Time
  ▲
  │                                      ╱  O(N²)  ← nested scans / bad joins
  │                                   ╱
  │                                ╱
  │                            ╱               ╱ O(N)  ← full table scan
  │                        ╱               ╱
  │                    ╱              ╱
  │               ╱              ╱
  │          ╱              ╱
  │      ╱             ╱
  │  ╱           ╱                ___________ O(log N)  ← B-tree index
  │╱       ╱  ___________________╱
  │   ╱ ___╱
  │_╱________________________________________ O(1)  ← hash lookup
  └──────────────────────────────────────────────────────▶ Size of data (N)
```

| Complexity | Rows = 1,000 | Rows = 1 Billion |
|---|---|---|
| O(1) | 1 step | 1 step |
| O(log N) | ~10 steps | **~30 steps** |
| O(N) | 1,000 steps | **1,000,000,000 steps** |

---

### 🔴 Problem #1: Table Scan (Search Speed)

Without an index, finding a user by `first_name` forces the database to read **every row**.

```
SELECT * FROM users WHERE first_name = 'Rahul';

 Without index (Full Table Scan, O(N))
 ┌──────┬────────────┬───────────┐
 │  id  │ first_name │ last_name │
 ├──────┼────────────┼───────────┤
 │  1   │ Amit       │ Shah      │ ← check ✗
 │  2   │ Priya      │ Rao       │ ← check ✗
 │  3   │ Rahul      │ Verma     │ ← check ✓ (but must keep going!)
 │ ...  │ ...        │ ...       │ ← check ... ✗
 │ 1B   │ Zoya       │ Khan      │ ← check ✗
 └──────┴────────────┴───────────┘
   1 Billion rows read (!)

 With index on first_name (O(log N))
              [ M ]
            ╱       ╲
        [ F ]       [ S ]
       ╱    ╲      ╱    ╲
    [A–E] [G–L] [N–R]  [T–Z]
                  │
                  └──▶ "Rahul" → row 3   (~30 hops for 1B rows) (fast)
```

**Fix →** Indexing (Section 11).

---

### 🔴 Problem #2: Capacity (Storage)

```
 Single Machine Disk: SSD/HDD ≈ 2 TB – 4 TB (practical limit)

 Year 1   ████                          0.5 TB
 Year 3   ██████████                    1.5 TB
 Year 5   ████████████████████          3.0 TB   ⚠️ nearly full
 Year 10  ████████████████████████████████████  10 TB  ✗ DOESN'T FIT

        "The database is simply too big for one machine."
```

**Fix →** Sharding (split data across machines).

---

### 🔴 Problem #3: Throughput (Writes)

A single node has finite CPU, RAM, disk I/O and network. Push too many writes per second (QPS) and it degrades.

```
        50,000 writes/sec
   ──────────────────────────▶ ┌────────────────────┐
   ──────────────────────────▶ │   Single DB Node   │
   ──────────────────────────▶ │  CPU   ██████ 100% │──▶ X Crash
   ──────────────────────────▶ │  RAM   ██████  98% │──▶ (slow) Latency ↑
   ──────────────────────────▶ │  Disk  ██████ I/O  │──▶ (small) Memory pressure
                               └────────────────────┘──▶  I/O bottleneck
```

**Fix →** Sharding (spread writes) + Replication (spread reads).

### 🔢 Numbers Worth Remembering

These rough latencies explain *why* every technique in this lecture exists: memory is fast, disk is slow, and the network is slower still.

| Operation | Approx. time | Relative feel |
|---|---|---|
| Read from RAM (e.g. Redis, buffer pool) | ~100 ns | instant |
| Read 1 page from NVMe SSD | ~20–100 µs | 1,000× RAM |
| Read 1 page from spinning HDD | ~5–10 ms | 100,000× RAM |
| Round trip inside one data center | ~0.5 ms | |
| Round trip Mumbai ↔ US East | ~200–250 ms | |

```
 Index lookup on 1B rows  ≈  3–4 page reads  ≈  well under 1 ms (pages cached)
 Full scan of 1B rows     ≈  millions of page reads  ≈  minutes
```

### 🧭 Problem → Solution Map

```mermaid
flowchart LR
    P1["🔴 Slow Search<br/>(Table Scan)"] --> S1["🟢 Indexing"]
    P2["🔴 Too Much Data<br/>(Capacity)"] --> S2["🟢 Sharding / Partitioning"]
    P3["🔴 Too Many Writes<br/>(Throughput)"] --> S2
    P4["🔴 Too Many Reads"] --> S3["🟢 Replication / Caching"]
    P5["🔴 Need More Power, Quickly"] --> S4["🟢 Vertical Scaling"]
```

---

> 🧠 **Key takeaways**
> - The three problems: **slow search** (table scans), **capacity** (data outgrows one disk), **throughput** (one node can't absorb the writes).
> - Each later technique attacks one or more of these. Always identify *which* problem you have before choosing a fix.

## 2. Approach #1: Sharding (Scale-Out)

### 📖 Theory

**Sharding** = splitting one big dataset into smaller pieces (**shards**), each living on a **different machine**. Each shard holds a subset of rows but has the **same schema**. This is **horizontal scaling**: add machines instead of making one bigger.

### 🏗️ Basic Architecture

```
                         ┌──────────────────┐
                         │   Application    │
                         └────────┬─────────┘
                                  │
                         ┌────────▼─────────┐
                         │  Shard Router /  │  ← decides which shard
                         │  Shard Key Logic │     using the shard key
                         └──┬──────┬──────┬─┘
                ┌───────────┘      │      └───────────┐
         ┌──────▼──────┐   ┌───────▼─────┐   ┌────────▼────┐
         │  Shard 1    │   │  Shard 2    │   │  Shard 3    │
         │ users 1–1M  │   │ users 1M–2M │   │ users 2M–3M │
         │ ~3,000 QPS  │   │ ~3,000 QPS  │   │ ~3,000 QPS  │
         └─────────────┘   └─────────────┘   └─────────────┘

         Total = 9,000 QPS, but no single machine handles more than 3,000 ✓
```

**Math from the board:**
```
Total users    = 3 Million
Users / shard  = 1 Million   →  Number of shards = 3
Total QPS      = 9,000       →  QPS per shard    = 9,000 / 3 = 3,000
```

### 🔑 The Shard Key

The **shard key** is the column used to decide where a row lives. It is the single most important design decision in sharding.

| Good shard key | Bad shard key |
|---|---|
| High cardinality (many unique values) | Low cardinality (e.g., `gender`, `country`) |
| Evenly distributed | Skewed (e.g., celebrity user IDs) |
| Used in most queries | Rarely in `WHERE` clauses |
| Doesn't change over time | Mutable (row would have to move) |

### 📦 How Do We Shard? Three Methods

#### (a) Range-Based Sharding

```
 user_id range         Shard
 ─────────────────────────────
 1         – 1,000,000  ──▶ Shard A
 1,000,001 – 2,000,000  ──▶ Shard B
 2,000,001 – 3,000,000  ──▶ Shard C
```
✅ Range queries are easy (`WHERE id BETWEEN 10 AND 500` → one shard)
❌ **Hot spots**: new users always land on the latest shard

#### (b) Attribute / Key-Based Sharding

```
 Attribute (e.g., region)     Shard
 ────────────────────────────────────
 India                  ──▶ Shard IN
 USA                    ──▶ Shard US
 Europe                 ──▶ Shard EU
```
✅ Natural grouping, good for compliance
❌ Uneven: India may have 10× more users than Europe

#### (c) Hash / ID-Based Sharding

```
 shard = hash(user_id) % N

 user_id=101 → hash → 7342 % 3 = 1 → Shard 1
 user_id=102 → hash → 9813 % 3 = 0 → Shard 0
 user_id=103 → hash → 4511 % 3 = 2 → Shard 2
 user_id=104 → hash → 2204 % 3 = 2 → Shard 2   (sequential IDs scatter evenly)
```
✅ Very even distribution
❌ Range queries must hit **all** shards; resharding is painful

---

### 🔥 Problem: Hot Shards / Hot Spots

A **hot shard** gets far more traffic than the others, so you are back to a single-machine bottleneck.

```
  Range sharding by signup date: all NEW users go to the newest shard

  Shard 1 (2018 users)  ▏▏                    5%  load   (idle)
  Shard 2 (2020 users)  ▏▏▏▏                 10%  load   (idle)
  Shard 3 (2026 users)  ████████████████████ 85%  load   <== HOT SHARD

  Celebrity problem: one user_id with 100M followers

  Shard 1  ██                 normal
  Shard 2  ████████████████   HOT (holds the celebrity's row)
  Shard 3  ██                 normal
```

**Fixes:** hash-based keys, adding a random suffix to hot keys (key salting), dedicated shards for celebrities, caching hot rows.

### 🛡️ Shards → Fault Tolerance

```
   Before sharding:            After sharding:
   ┌──────────┐                ┌────┐ ┌────┐ ┌────┐
   │  ONE DB  │ <-- X dies     │ S1 │ │ S2 │ │ S3 │
   └──────────┘                └────┘ └────┘ └────┘
                                       ▲
                                     X dies
   100% users down             Only 33% of users affected
```
Combine with replication (each shard has replicas) for real high availability.

---

### ⚖️ Data Distribution to Shards: Modulo Hashing

**Goal:** an equal spread of data. Simplest technique: `shard = id % N`.

```
 N = 3 shards

 id │ id % 3 │ Shard
 ───┼────────┼───────
  0 │   0    │  S0
  1 │   1    │  S1
  2 │   2    │  S2
  3 │   0    │  S0
  4 │   1    │  S1
  5 │   2    │  S2      →  Each shard gets ≈ 1/3 of data ✓
```

### 💥 The Resharding Problem (N = 3 → N = 4)

When you add a 4th shard, the formula changes from `id % 3` to `id % 4`, and **most keys move**.

```
 id │ id%3 (old) │ id%4 (new) │ Moved?
 ───┼────────────┼────────────┼────────
  0 │     0      │     0      │   ✓ stays
  1 │     1      │     1      │   ✓ stays
  2 │     2      │     2      │   ✓ stays
  3 │     0      │     3      │   ✗ MOVES
  4 │     1      │     0      │   ✗ MOVES
  5 │     2      │     1      │   ✗ MOVES
  6 │     0      │     2      │   ✗ MOVES
  7 │     1      │     3      │   ✗ MOVES
  8 │     2      │     0      │   ✗ MOVES
  9 │     0      │     1      │   ✗ MOVES
 10 │     1      │     2      │   ✗ MOVES
 11 │     2      │     3      │   ✗ MOVES

 Result: 9 of 12 keys moved → 75% of ALL data must be migrated (!)
```

For 1 billion rows, that means moving ~750 million rows across the network. This motivates **Consistent Hashing**.

---

> 🧠 **Key takeaways**
> - Sharding = different rows on different machines; it scales **storage and writes**.
> - The **shard key** decides everything: even spread, single-shard queries, no hot spots.
> - Modulo hashing makes adding shards very expensive (~75% of data moves for 3→4).
>
> ⚠️ **Common pitfalls**
> - Range-sharding on a timestamp or auto-increment ID: all new writes hit one shard.
> - Low-cardinality shard keys (country, status) that can never spread evenly.

---

## 3. Consistent Hashing

### 📖 Theory

Consistent hashing places **both servers and keys on the same circular hash space** (a ring, e.g. 0 to 2³²−1). A key belongs to the **first server found by moving clockwise** from the key's position. When a server is added or removed, only the keys in **one neighboring segment** move, which is about **1/N** of the data instead of almost all of it.

### 🔵 The Hash Ring

```
                          0 / 2³²
                           │
                   K1 ●    ▼    
                ╱─────────[A]─────────╲
              ╱                         ╲
           ●K6                           ● K2
          │                                │
          │         HASH RING              │
         [D]       (clockwise →)          [B]
          │                                │
           ● K5                          ● K3
              ╲                         ╱
                ╲─────────[C]─────────╱
                           ● K4

  Rule: walk CLOCKWISE from the key to the first server

   K1 → A     K2 → B     K3 → C
   K4 → C     K5 → D     K6 → D     (assuming these positions)
```

### ➕ Adding a Node

```
   BEFORE: servers A, B, C              AFTER: add server X between A and B

          [A]                                  [A]
        ╱     ╲                              ╱     ╲
      ●k1      ●k2                         ●k1      ●k2
     ╱           ╲                         ╱    [X]◀──── k2 now goes to X
   [C]           [B]                    [C]          ╲
     ╲           ╱                         ╲          [B]
      ●k4    ●k3                            ●k4    ●k3
                                                 ╱
   k2 → B                                  k2 → X  (only this key moved)
                                           k1, k3, k4 → unchanged ✓
```

| Event | Modulo hashing | Consistent hashing |
|---|---|---|
| Add 1 server (3→4) | ~75% of keys move | ~25% (1/N) move |
| Remove 1 server | ~most keys move | Only that server's keys move to next neighbor |

### 🧩 Virtual Nodes (vNodes)

**Problem:** with only a few servers, positions on the ring can be unlucky, so one server ends up owning a huge arc.

```
  Without vNodes (unbalanced)          With vNodes (balanced)

          [A]                              A1  B1
        ╱     ╲                          C3      C1
      ╱         ╲                       B3        A2
   [C]           │  ← A owns          A3            B2
     ╲           │    60% of ring!      C2       ...
       ╲       [B]                        B4  A4

   A: 60%  B: 25%  C: 15%             A: ~33%  B: ~33%  C: ~33% ✓
```

Each physical server is hashed **many times** (`A#1`, `A#2`, `A#3`, …) so it owns many small slices spread around the ring.

**Benefits of vNodes:**
- Even load distribution
- When a server dies, its load spreads across **many** servers, not just one neighbor
- Stronger machines can get **more** vNodes (weighted distribution)

### 🔄 Rebalancing Flow

```mermaid
sequenceDiagram
    participant Admin
    participant Ring as Hash Ring
    participant B as Server B (old owner)
    participant X as Server X (new)
    Admin->>Ring: Add Server X at position p
    Ring->>Ring: Find keys between predecessor(p) and p
    Ring->>B: Identify those keys
    B->>X: Stream/copy affected keys
    X-->>Ring: Ready
    Ring->>Ring: Update routing: segment now → X
    B->>B: Delete migrated keys
```

### 💻 Implementation (Python)

A complete, working consistent hash ring with virtual nodes in about 30 lines:

```python
import bisect, hashlib

def h(key: str) -> int:
    """Stable 32-bit hash (Python's built-in hash() is randomized per process)."""
    return int(hashlib.md5(key.encode()).hexdigest()[:8], 16)

class ConsistentHashRing:
    def __init__(self, nodes=(), vnodes=100):
        self.vnodes = vnodes
        self.ring = []          # sorted list of vnode hashes
        self.owner = {}         # vnode hash -> physical node
        for n in nodes:
            self.add_node(n)

    def add_node(self, node):
        for i in range(self.vnodes):
            pos = h(f"{node}#{i}")
            bisect.insort(self.ring, pos)
            self.owner[pos] = node

    def remove_node(self, node):
        for i in range(self.vnodes):
            pos = h(f"{node}#{i}")
            self.ring.remove(pos)
            del self.owner[pos]

    def get_node(self, key):
        pos = h(key)
        idx = bisect.bisect_right(self.ring, pos) % len(self.ring)  # clockwise, wrap
        return self.owner[self.ring[idx]]
```

**Experiment:** 100,000 keys, compare modulo hashing with the ring, and measure balance with and without vNodes.

```python
from collections import Counter
keys = [f"user:{i}" for i in range(100_000)]

ring = ConsistentHashRing(["A", "B", "C"], vnodes=100)
before = {k: ring.get_node(k) for k in keys}
ring.add_node("D")
moved = sum(before[k] != ring.get_node(k) for k in keys)
print(f"{moved/len(keys):.1%} of keys moved")
```

**Actual output** (from running the code above):

```
Modulo 3->4      :  74.7% of keys moved     ← matches the 75% from the table
Consistent 3->4  :  24.3% of keys moved     ← ≈ 1/4, only what D takes over
vnodes=1         : A 3%   B 57%   C 40%     ← terrible balance
vnodes=100       : A 32%  B 34%  C 34%      ← near-perfect balance
```

**Used by:** Amazon DynamoDB, Apache Cassandra, Riak, Memcached clients, Discord, Akamai CDN.

> 🧠 **Key takeaways**
> - Consistent hashing turns "add a node" from a full reshuffle (~75%) into a small move (~1/N).
> - Virtual nodes fix uneven arcs and spread a dead node's load over many survivors.
>
> ⚠️ **Common pitfalls**
> - Using Python's built-in `hash()` or any non-deterministic hash: every process would map keys differently.
> - Too few vNodes: the ring stays lumpy (see the 3% / 57% / 40% result).

---

## 4. Problems That Sharding Creates

Sharding solves capacity and throughput but introduces **distributed-system complexity**.

### 🔍 Problem A: Range Queries → Scatter-Gather

With hash sharding, nearby IDs are spread across all shards, so a range query must ask **every** shard.

```
 SELECT * FROM orders WHERE created_at BETWEEN '2026-01-01' AND '2026-01-31'
 ORDER BY amount DESC LIMIT 10;
```

```mermaid
flowchart TB
    C["Client Query"] --> AG["Aggregator / Query Router"]
    AG -- "scatter" --> S1["Shard 1<br/>top 10 local"]
    AG -- "scatter" --> S2["Shard 2<br/>top 10 local"]
    AG -- "scatter" --> S3["Shard 3<br/>top 10 local"]
    S1 -- "gather" --> M["Merge + Sort + Limit 10"]
    S2 -- "gather" --> M
    S3 -- "gather" --> M
    M --> R["Final Result"]
```

⚠️ Query latency = latency of the **slowest** shard (tail latency).

### 🔗 Problem B: Cross-Shard Joins & Aggregations

```
  users table → sharded by user_id
  orders table → sharded by order_id

  SELECT u.name, SUM(o.amount)
  FROM users u JOIN orders o ON u.id = o.user_id
  GROUP BY u.name;

  ┌────────────┐     ┌────────────┐
  │ Shard 1    │     │ Shard 2    │
  │ user 42 ───┼──?──┼─▶ orders   │   ← rows to join live on
  │            │     │   of 42    │     DIFFERENT machines
  └────────────┘     └────────────┘
```

**Solutions:**
1. **Co-locate related data:** shard `orders` by `user_id` too, so a user and their orders sit on the same shard.
2. **Aggregator layer:** fetch from each shard, join in the application.
3. **Denormalize:** store `user_name` inside the `orders` row.
4. **Offload analytics:** stream data to a warehouse (BigQuery, Snowflake, Redshift).

### 💸 Problem C: Cross-Shard Writes → Distributed Transactions (2PC)

Transfer ₹500 from User A (Shard 1) to User B (Shard 2). Both must succeed or both must fail.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant S1 as Shard 1 (User A)
    participant S2 as Shard 2 (User B)
    Note over C,S2: PHASE 1: PREPARE
    C->>S1: Prepare: debit ₹500
    C->>S2: Prepare: credit ₹500
    S1-->>C: YES (locked & ready)
    S2-->>C: YES (locked & ready)
    Note over C,S2: PHASE 2: COMMIT
    C->>S1: COMMIT
    C->>S2: COMMIT
    S1-->>C: Done ✅
    S2-->>C: Done ✅
```

If **any** shard votes NO in Phase 1, the coordinator sends **ROLLBACK** to all.

| 2PC Pros | 2PC Cons |
|---|---|
| Strong atomicity across shards | Slow (2 network round trips + locks) |
| Simple mental model | Coordinator is a single point of failure |
| | Participants block while waiting |

**Alternative:** the **Saga pattern** (a chain of local transactions with compensating "undo" actions).

> 🧠 **Key takeaways**
> - Design so that **most queries hit one shard** (co-locate data that's queried together).
> - Cross-shard work costs latency (scatter-gather), complexity (aggregators) and correctness effort (2PC / Saga).
>
> ⚠️ **Common pitfalls**
> - Sharding `users` by `user_id` and `orders` by `order_id`, then needing joins between them constantly.
> - Using 2PC on hot paths: it holds locks across the network.

---

## 5. Sharding Strategies

### 🌍 Regional / Geo Sharding

Data is placed in the region where its users live.

```
                     ┌──────────────────┐
                     │  Global Router   │
                     │ (by user region) │
                     └───┬──────┬───────┘
          ┌──────────────┘      │      └───────────────┐
  ┌───────▼───────┐    ┌────────▼───────┐    ┌──────────▼─────┐
  │ IN India DC   │    │ EU Europe DC   │    │ US DC          │
  │ Mumbai        │    │ Frankfurt      │    │ Virginia       │
  │ Indian users  │    │ EU users       │    │ US users       │
  └───────────────┘    └────────────────┘    └────────────────┘
```

| Reason | Explanation |
|---|---|
| **Compliance** | Laws like GDPR (EU) and India's DPDP Act may require data to stay in-country |
| **Data residency** | Government/enterprise contracts demand local storage |
| **Security** | Breach in one region doesn't expose all users |
| **Latency** | Mumbai user → Mumbai DC ≈ 10 ms vs → US DC ≈ 250 ms |
| **Data centers** | Independent failure domains |

### 🏢 Tenant-Based Sharding (Multi-Tenant SaaS)

Each customer company (tenant) is mapped to a shard via a **directory / lookup table**.

```
   ┌───────────────────────────┐
   │  Directory (Lookup) Table │
   ├────────────┬──────────────┤
   │ Tenant     │ Shard        │
   ├────────────┼──────────────┤
   │ Company A  │ Shard 1      │
   │ Company B  │ Shard 2      │
   │ Company C  │ Shard 2      │   ← small tenants share
   │ Company D  │ Shard 3      │
   │ BigCorp    │ Shard 4 (own)│   ← big tenant gets dedicated shard
   └────────────┴──────────────┘
```

```mermaid
flowchart LR
    R["Request<br/>tenant_id = B"] --> D[("Directory<br/>Lookup")]
    D -- "B → Shard 2" --> S2[("Shard 2")]
    D -.-> S1[("Shard 1")]
    D -.-> S3[("Shard 3")]
```

✅ Full isolation per tenant, easy to move one tenant, flexible placement
❌ Directory is an extra hop and must be cached and highly available

### 🗂️ Types of Splitting: Horizontal vs Vertical

```
 ORIGINAL TABLE: users
 ┌────┬───────┬──────────┬────────┬──────────────┐
 │ id │ name  │ email    │ avatar │ bio (large)  │
 ├────┼───────┼──────────┼────────┼──────────────┤
 │ 1  │ Amit  │ a@x.com  │ img1   │ ...          │
 │ 2  │ Priya │ p@x.com  │ img2   │ ...          │
 │ 3  │ Rahul │ r@x.com  │ img3   │ ...          │
 │ 4  │ Zoya  │ z@x.com  │ img4   │ ...          │
 └────┴───────┴──────────┴────────┴──────────────┘

 HORIZONTAL (split ROWS)               VERTICAL (split COLUMNS)
 ┌────┬───────┬─────┐                  ┌────┬───────┬─────────┐ ┌────┬────────┬─────┐
 │ 1  │ Amit  │ ... │ Shard 1          │ id │ name  │ email   │ │ id │ avatar │ bio │
 │ 2  │ Priya │ ... │                  ├────┼───────┼─────────┤ ├────┼────────┼─────┤
 └────┴───────┴─────┘                  │ 1  │ Amit  │ a@x.com │ │ 1  │ img1   │ ... │
 ┌────┬───────┬─────┐                  │ 2  │ Priya │ p@x.com │ │ 2  │ img2   │ ... │
 │ 3  │ Rahul │ ... │ Shard 2          │ ...│       │         │ │ ...│        │     │
 │ 4  │ Zoya  │ ... │                  └────┴───────┴─────────┘ └────┴────────┴─────┘
 └────┴───────┴─────┘                    Hot, small columns       Cold, large columns
 Same columns, different rows           Same rows, different columns
```

### 📊 Analytics on Sharded Data

Running heavy analytical queries on live shards hurts production traffic. Standard practice:

```mermaid
flowchart LR
    S1[("Shard 1")] --> CDC["CDC / ETL<br/>(Debezium, Kafka)"]
    S2[("Shard 2")] --> CDC
    S3[("Shard 3")] --> CDC
    CDC --> DW[("Data Warehouse<br/>Snowflake / BigQuery")]
    DW --> BI["Dashboards & Reports"]
```

> 🧠 **Key takeaways**
> - Choose the strategy from the **access pattern**: region for latency/compliance, tenant for SaaS isolation, hash for even spread.
> - A directory table adds flexibility (move any tenant anywhere) at the cost of one extra lookup, so cache it.

---

## 6. Sharding vs Partitioning

### 📖 Theory

Both split a big table into smaller pieces. The difference is **where** the pieces live.

```
        SHARDING                                PARTITIONING
  (across DIFFERENT servers)              (within the SAME server)

 ┌─────────┐ ┌─────────┐ ┌─────────┐      ┌───────────────────────────────┐
 │Server 1 │ │Server 2 │ │Server 3 │      │          ONE Server           │
 │┌───────┐│ │┌───────┐│ │┌───────┐│      │ ┌─────────┐┌────────┐┌───────┐│
 ││Shard 1││ ││Shard 2││ ││Shard 3││      │ │ P_2024  ││ P_2025 ││P_2026 ││
 │└───────┘│ │└───────┘│ │└───────┘│      │ └─────────┘└────────┘└───────┘│
 └─────────┘ └─────────┘ └─────────┘      └───────────────────────────────┘
  Own CPU, RAM, disk each                   Shared CPU, RAM, disk
```

| Aspect | Sharding | Partitioning |
|---|---|---|
| Location | Multiple machines | Single machine |
| Solves | Capacity, write throughput | Query speed, data management |
| Complexity | High (routing, distributed txns) | Low (DB handles it natively) |
| Cross-piece joins | Hard | Easy (same DB) |
| Example | MongoDB shards, Vitess, Citus | PostgreSQL `PARTITION BY`, MySQL partitions |

> 💡 They are often **combined**: each shard is itself partitioned by date.

### 📅 Time-Based Partitioning

```sql
CREATE TABLE orders (
    id          BIGINT,
    user_id     BIGINT,
    amount      NUMERIC,
    created_at  DATE NOT NULL
) PARTITION BY RANGE (created_at);

CREATE TABLE orders_2024 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
CREATE TABLE orders_2025 PARTITION OF orders
    FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
CREATE TABLE orders_2026 PARTITION OF orders
    FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');
```

```
                        orders (logical table)
                               │
     ┌──────────┬──────────────┼──────────────┬──────────────┐
 ┌───▼───┐  ┌───▼───┐      ┌───▼───┐      ┌───▼───┐      ┌───▼───┐
 │ 2016  │  │ 2017  │ ...  │ 2024  │      │ 2025  │      │ 2026  │
 │ cold  │  │ cold  │      │ warm  │      │ warm  │      │ HOT   │
 └───────┘  └───────┘      └───────┘      └───────┘      └───────┘
  archive    archive                                      most reads/writes
```

Granularity can be **year → month → day**, depending on data volume (e.g. logs often partitioned daily).

### ✂️ Partition Pruning

```
 SELECT * FROM orders WHERE created_at >= '2026-03-01';

  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
  │ 2022 │ │ 2023 │ │ 2024 │ │ 2025 │ │ 2026 │
  │  ✗   │ │  ✗   │ │  ✗   │ │  ✗   │ │  ✓   │
  │skip  │ │skip  │ │skip  │ │skip  │ │SCAN  │
  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘

  The planner reads ONLY the 2026 partition → 80% less data scanned
```

### 🗑️ Archival Benefit

```
 Deleting old data WITHOUT partitions:
   DELETE FROM orders WHERE created_at < '2020-01-01';
   → scans + deletes 500M rows, bloats table, locks, takes hours (slow)

 Deleting old data WITH partitions:
   DROP TABLE orders_2019;        → instant, metadata-only (fast)
   (or DETACH and move to cheap S3 / cold storage)
```

### 🆔 Auto-Generated IDs Across Shards

`AUTO_INCREMENT` breaks when there are many shards: every shard would generate `id = 1, 2, 3…` → **collisions**.

| Approach | How | Pros | Cons |
|---|---|---|---|
| **UUID v4** | 128-bit random | No coordination | Large, not sortable, bad for B-tree inserts |
| **UUID v7 / ULID** | Timestamp + random | Sortable, no coordination | 128 bits |
| **Ticket server** | Central DB hands out IDs | Simple | Bottleneck / SPOF |
| **Odd/even offsets** | Shard 1: 1,3,5… Shard 2: 2,4,6… | Simple | Hard to add shards |
| **Snowflake ID** | Time + machine + sequence | 64-bit, sortable, fast | Needs clock sync |

**Twitter Snowflake ID layout (64 bits):**

```
 ┌───┬─────────────────────────────────────────┬────────────┬──────────────┐
 │ 0 │        41 bits: timestamp (ms)          │ 10 bits:   │ 12 bits:     │
 │   │        (~69 years of IDs)               │ machine ID │ sequence no. │
 └───┴─────────────────────────────────────────┴────────────┴──────────────┘
  1 bit                                          1024 nodes    4096 IDs/ms/node
  sign
```

### 📨 Kafka as a Write Buffer

When writes spike beyond what the DB can absorb, a queue smooths the load.

```mermaid
flowchart LR
    U["Users<br/>100k writes/sec burst"] --> API["API Servers"]
    API --> K[["Kafka Topic<br/>(durable buffer)"]]
    K --> W1["Consumer 1"]
    K --> W2["Consumer 2"]
    K --> W3["Consumer 3"]
    W1 --> DB[("Database<br/>steady 20k/sec")]
    W2 --> DB
    W3 --> DB
```

```
 Incoming:  ▁▁█▇█▁▁▁▂█▇▁▁   (spiky)
 To DB:     ▄▄▄▄▄▄▄▄▄▄▄▄▄   (smooth, controlled)
```

✅ Absorbs spikes, enables batching, decouples API from DB
❌ Writes become **asynchronous** (user may not see their write instantly)

> 🧠 **Key takeaways**
> - Partition first (cheap, same server); shard when one server is no longer enough.
> - Time-based partitions make archival instant (`DROP` a partition) and let the planner skip irrelevant data.
> - Never rely on `AUTO_INCREMENT` across shards; use Snowflake-style or UUIDv7 IDs.

---

## 7. Approach #2: Vertical Scaling (Scale-Up)

### 📖 Theory

Instead of adding machines, **make the one machine bigger**: more CPU, RAM, faster disks.

```
   BEFORE                    AFTER (Scale-Up)
  ┌──────────┐            ┌────────────────────┐
  │ 2 vCPU   │            │  64 vCPU           │
  │ 4 GB RAM │   ═════▶   │  512 GB RAM        │
  │ 100 GB   │            │  10 TB NVMe SSD    │
  │ HDD      │            │  25 Gbps network   │
  └──────────┘            └────────────────────┘
     $50/mo                    $8,000/mo
```

### 📉 Cost vs Performance Curve

```
 Cost
  ▲                                          ╱ ← exponential cost
  │                                        ╱     at the high end
  │                                     ╱
  │                                 ╱
  │                            ╱
  │                      ╱ ·
  │               ╱ ·              ┃ ← HARDWARE CEILING
  │        ╱ ·                     ┃   (biggest machine
  │  ╱ ·                           ┃    that exists)
  └────────────────────────────────┸──────────────▶ Performance
```

### ⚖️ Vertical vs Horizontal Scaling

| | Vertical (Scale-Up) | Horizontal (Scale-Out) |
|---|---|---|
| Method | Bigger machine | More machines |
| Code changes | None ✅ | Significant (sharding logic) |
| Limit | Hardware ceiling ❌ | Nearly unlimited ✅ |
| Downtime | Usually needs restart ❌ | Add nodes live ✅ |
| Failure | Single point of failure ❌ | Fault-tolerant ✅ |
| Cost curve | Exponential at the top | Roughly linear |
| Consistency | Simple (one node) ✅ | Complex (distributed) |
| **Use when** | Early stage, quick fix | Massive scale |

> 💡 **Rule of thumb:** scale **up** first (it's cheap in engineering time), scale **out** when you hit the ceiling.

> 🧠 **Key takeaways**
> - Scale up first: zero code changes. Plan for scale-out before you hit the ceiling.
> - A single big machine is still a **single point of failure**, so pair it with replicas.

---

## 8. Approach #3: Replication

### 📖 Theory

**Replication** = keeping **copies of the same data** on multiple machines.

**Why?**
1. **Read scalability:** spread reads across many copies
2. **High availability:** if one node dies, another takes over
3. **Latency:** keep a copy close to users
4. **Durability:** data survives disk failure

> ⚠️ Sharding = different data on each node. Replication = **same** data on each node. Production systems do **both**.

```
              SHARDING + REPLICATION TOGETHER
  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
  │     Shard 1     │ │     Shard 2     │ │     Shard 3     │
  │ ┌─────────────┐ │ │ ┌─────────────┐ │ │ ┌─────────────┐ │
  │ │ Leader  (W) │ │ │ │ Leader  (W) │ │ │ │ Leader  (W) │ │
  │ └──────┬──────┘ │ │ └──────┬──────┘ │ │ └──────┬──────┘ │
  │   ┌────┴────┐   │ │   ┌────┴────┐   │ │   ┌────┴────┐   │
  │ ┌─▼──┐   ┌──▼─┐ │ │ ┌─▼──┐   ┌──▼─┐ │ │ ┌─▼──┐   ┌──▼─┐ │
  │ │R(r)│   │R(r)│ │ │ │R(r)│   │R(r)│ │ │ │R(r)│   │R(r)│ │
  │ └────┘   └────┘ │ │ └────┘   └────┘ │ │ └────┘   └────┘ │
  └─────────────────┘ └─────────────────┘ └─────────────────┘
```

### Three Replication Models

```mermaid
flowchart TB
    subgraph M1["① Leader–Follower"]
        L1["Leader<br/>(writes)"] --> F1["Follower"]
        L1 --> F2["Follower"]
    end
    subgraph M2["② Multi-Leader"]
        LA["Leader A"] <--> LB["Leader B"]
        LB <--> LC["Leader C"]
        LC <--> LA
    end
    subgraph M3["③ Leaderless"]
        N1["Node 1"]
        N2["Node 2"]
        N3["Node 3"]
        CL["Client"] --> N1
        CL --> N2
        CL --> N3
    end
```

---

### ① Primary–Secondary (Leader–Follower)

```
                  WRITES (all)
                       │
                       ▼
                ┌─────────────┐
                │   PRIMARY   │
                │  (Leader)   │
                └──────┬──────┘
                       │  replication log (WAL / binlog)
         ┌─────────────┼─────────────┐
         ▼             ▼             ▼
  ┌────────────┐┌────────────┐┌────────────┐
  │ Replica 1  ││ Replica 2  ││ Replica 3  │
  │ (read-only)││ (read-only)││ (read-only)│
  └─────▲──────┘└─────▲──────┘└─────▲──────┘
        │             │             │
        └─────────────┼─────────────┘
                      │
                 READS (spread)
```

- **All writes** go to the leader.
- The leader ships its change log to followers.
- **Reads** can go to any replica → read throughput scales linearly.

**Read replica math:** 1 leader handles 5,000 reads/sec. With 4 replicas → ~25,000 reads/sec.

✅ Perfect for **read-heavy** workloads (social feeds, e-commerce catalogs: often 90%+ reads)
❌ Does **not** scale writes (still one leader)

### 🕰️ Eventual Consistency & Replication Lag

```
 Time ─────────────────────────────────────────────────▶

 Leader:   [ balance = 100 ]──write──▶[ balance = 500 ]
                                              │
                                    replication lag (e.g. 200 ms)
                                              │
 Replica:  [ balance = 100 ]──────────────────┴──▶[ balance = 500 ]
                     ▲
                     │
         User reads HERE → sees 100 (STALE!) (!)
```

Replicas **eventually** catch up, but in between, reads may return **stale data**.

### 🚑 Failover (Leader Promotion)

```mermaid
sequenceDiagram
    participant HC as Health Checker
    participant L as Leader
    participant R1 as Replica 1
    participant R2 as Replica 2
    participant App
    HC->>L: heartbeat?
    L--xHC: ❌ no response (crashed)
    HC->>HC: wait timeout (e.g. 30s)
    HC->>R1: Promote to Leader (most up-to-date)
    R1-->>HC: I am new Leader
    HC->>R2: Follow R1 now
    HC->>App: Update write endpoint → R1
    App->>R1: writes resume ✅
```

**Failover risks:**
- **Data loss:** unreplicated writes on the old leader are lost (with async replication)
- **Split-brain:** old leader comes back and **both** think they're leader → conflicting writes. Solved with fencing / consensus (Raft, ZooKeeper, etcd)
- **Timeout tuning:** too short = unnecessary failovers; too long = long downtime

---

### ② Multi-Leader (Multi-Master) Replication

Multiple nodes accept writes and sync with each other.

```
     IN Mumbai DC                           US Virginia DC
   ┌──────────────┐    async replication   ┌──────────────┐
   │   Leader A   │◀──────────────────────▶│   Leader B   │
   └──────┬───────┘                        └──────┬───────┘
          │                                       │
   Indian users write                      US users write
   locally (fast (fast))                        locally (fast (fast))
```

#### 💥 Write Conflicts

```
 Time   Leader A (Mumbai)              Leader B (Virginia)
 ─────────────────────────────────────────────────────────────
 t1     title = "Hello"                title = "Hello"
 t2     User X: title = "Hi"           User Y: title = "Hey"
 t3     ──────── replicate ──────▶ ◀────── replicate ────────
 t4     CONFLICT: "Hi" vs "Hey" ?      CONFLICT: "Hey" vs "Hi" ?
```

**Conflict resolution strategies:**

| Strategy | How it works | Downside |
|---|---|---|
| **Last-Write-Wins (LWW)** | Highest timestamp wins | Silently loses data; clock skew |
| **Version vectors** | Track causality per node | Complex |
| **Merge / CRDTs** | Data types that auto-merge (counters, sets, text) | Limited data types |
| **App-level / ask user** | Show both versions (like Git conflicts) | Needs UI |

#### 📴 Offline-First Apps & Collaboration

Each **device** acts like its own leader:

```
  Phone (offline)                Cloud Server            Laptop (offline)
  ┌──────────────┐                               ┌──────────────┐
  │ local DB     │                               │ local DB     │
  │ edit note    │                               │ edit note    │
  └──────┬───────┘                               └──────┬───────┘
         │  comes online                                │ comes online
         └──────────────▶ ┌───────────────┐ ◀───────────┘
                          │  Sync Engine  │
                          │ merge changes │ ← CRDT / OT
                          └───────────────┘
```

**Examples:** Google Docs (Operational Transform), Figma, Notion, Apple Notes, CouchDB/PouchDB, Linear.

---

### ③ Leaderless Replication (Dynamo-style)

No leader at all. The client (or a coordinator) sends writes and reads to **several nodes in parallel**.

**Used by:** Amazon Dynamo, Apache Cassandra, Riak, ScyllaDB.

#### 🧮 Quorum Rule: W + R > N

- **N** = number of replicas for a piece of data
- **W** = nodes that must confirm a write
- **R** = nodes that must respond to a read

If **W + R > N**, the read set and write set **must overlap** by at least one node, so at least one node in every read has the latest value.

```
  N = 3, W = 2, R = 2  →  2 + 2 = 4 > 3 ✓

  WRITE (x = 5):                     READ x:
  ┌────────┐ ┌────────┐ ┌────────┐   ┌────────┐ ┌────────┐ ┌────────┐
  │ Node 1 │ │ Node 2 │ │ Node 3 │   │ Node 1 │ │ Node 2 │ │ Node 3 │
  │ x=5  ✓ │ │ x=5  ✓ │ │ x=1  ✗ │   │        │ │ x=5 v2 │ │ x=1 v1 │
  │        │ │        │ │ (down) │   │  (not  │ │ reply  │ │ reply  │
  │        │ │        │ │        │   │ asked) │ │   ✓    │ │   ✓    │
  └────────┘ └────────┘ └────────┘   └────────┘ └────────┘ └────────┘
   └── W=2 acks → write OK ──┘                   └── R=2 replies ─┘
                                       Node 2 has newer version → return x=5
                                       Node 2 ∩ write-set → overlap guaranteed ✓
```

```
   Write set = {Node 1, Node 2}     Read set = {Node 2, Node 3}

         ┌───────────────┐
         │ Node 1  ┌─────┼─────────┐
         │         │Node2│  Node 3 │
         └─────────┼─────┘         │
                   └───────────────┘
                      ▲
                      └── overlap: Node 2 always holds the latest write
```

#### 🎛️ Tunable Consistency

| Config (N=3) | W | R | Behaviour |
|---|---|---|---|
| Strong-ish | 2 | 2 | Balanced, overlap guaranteed |
| Fast writes | 1 | 3 | Writes fast, reads slow but consistent |
| Fast reads | 3 | 1 | Reads fast, writes need all nodes |
| Max availability | 1 | 1 | Fastest, **may return stale data** (1+1 < 3) |

Cassandra exposes this as `ONE`, `QUORUM`, `ALL`, `LOCAL_QUORUM`, etc.

#### 🩹 Repairing Stale Nodes

- **Read repair:** during a read, the coordinator notices Node 3 returned an old version and writes the new value back to it.
- **Hinted handoff:** if a node is down during a write, another node holds a "hint" and delivers it when the node returns.
- **Anti-entropy (Merkle trees):** background process compares data between replicas and fixes differences.

### 📋 Replication Models Compared

| | Leader–Follower | Multi-Leader | Leaderless |
|---|---|---|---|
| Write nodes | 1 | Many | Any |
| Write scaling | ❌ | ✅ | ✅ |
| Conflicts | None | Yes | Yes (versions) |
| Consistency | Easiest | Hard | Tunable |
| Examples | MySQL, PostgreSQL, MongoDB | Multi-DC MySQL, CouchDB | Cassandra, DynamoDB, Riak |

> 🧠 **Key takeaways**
> - Replication scales **reads** and gives **availability**; it does not scale writes (except multi-leader/leaderless, which bring conflicts).
> - Every replica setup has lag, so design for **stale reads**.
>
> ⚠️ **Common pitfalls**
> - Reading from a replica immediately after writing to the leader (see read-your-own-writes).
> - Last-write-wins silently discarding a user's edit.
> - Failover without fencing → split-brain with two leaders.

---

## 9. Replication Modes & Consistency

### 🔁 Synchronous vs Asynchronous Replication

#### Synchronous

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant R as Replica
    C->>L: WRITE x=5
    L->>R: replicate x=5
    R-->>L: ACK ✅
    L-->>C: Success (only after replica confirms)
```

#### Asynchronous

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant R as Replica
    C->>L: WRITE x=5
    L-->>C: Success (immediately)
    L->>R: replicate x=5 (later, in background)
    R-->>L: ACK
```

| | Synchronous | Asynchronous |
|---|---|---|
| Write latency | ❌ High (waits for replica) | ✅ Low |
| Durability | ✅ No data loss on leader crash | ❌ Recent writes can be lost |
| Availability | ❌ If replica is down, writes block | ✅ Writes continue |
| Consistency | ✅ Replicas always current | ❌ Replication lag |

### ⚖️ Hybrid / Semi-Synchronous

**One** replica is synchronous (guaranteed copy), the rest are asynchronous (fast).

```
                  ┌──────────┐
   WRITE ───────▶ │  Leader  │
                  └────┬─────┘
          ┌────────────┼────────────┐
     SYNC │       ASYNC│       ASYNC│
   (wait ✓)      (no wait)    (no wait)
          ▼            ▼            ▼
   ┌──────────┐ ┌──────────┐ ┌──────────┐
   │Replica 1 │ │Replica 2 │ │Replica 3 │
   │ always   │ │ may lag  │ │ may lag  │
   │ current  │ │          │ │          │
   └──────────┘ └──────────┘ └──────────┘

  ✓ At least 2 copies of every write  ✓ Low latency
  If sync replica dies → promote an async one to sync
```

Used by MySQL semi-sync replication and PostgreSQL `synchronous_standby_names`.

### 🔺 CAP Theorem

In a distributed system, during a **network partition (P)** you must choose between **Consistency (C)** and **Availability (A)**.

```
                       Consistency (C)
                    "every read sees the
                       latest write"
                            ▲
                           ╱ ╲
                          ╱   ╲
                   CP    ╱     ╲    CA
           (MongoDB,    ╱       ╲   (single-node RDBMS:
            HBase,     ╱         ╲   not realistic in a
            etcd,     ╱           ╲  distributed system)
            ZooKeeper)╱             ╲
                    ╱_______________╲
     Partition Tolerance (P)    Availability (A)
     "system works despite      "every request gets
      network splits"            a response"
                    AP: Cassandra, DynamoDB, CouchDB, Riak
```

```
 During a partition:
  ┌────────┐      x network cut x      ┌────────┐
  │ Node A │ ──────────╳╳╳───────────── │ Node B │
  │ x = 5  │                              │ x = 1  │
  └────────┘                              └────────┘
       ▲                                       ▲
  Client writes x=5                      Client reads x

  CP choice: Node B refuses to answer (error) → consistent, not available
  AP choice: Node B answers x=1 (stale)        → available, not consistent
```

> 💡 Partitions **will** happen in real networks, so the real choice is **CP vs AP**.
> The **PACELC** extension adds: *Else* (no partition), choose between **Latency** and **Consistency**.

### 👤 Read-Your-Own-Writes (Read-After-Write Consistency)

**The problem:**

```mermaid
sequenceDiagram
    participant U as User
    participant L as Leader
    participant R as Replica (lagging)
    U->>L: Update profile name = "Rahul V."
    L-->>U: Saved ✅
    U->>R: Reload profile page
    R-->>U: name = "Rahul" (OLD!) 😡
    Note over U,R: "Did my change get lost?"
```

**Solutions:**

| Technique | How |
|---|---|
| **Read own data from leader** | Profile/settings the user edits → always read from leader |
| **Time window** | For 1 minute after a write, route that user's reads to the leader |
| **Version / timestamp tracking** | Client remembers last write's log position; replica serves only if caught up |
| **Sticky sessions** | Pin user to one replica (also gives *monotonic reads*) |

```
  Recent write?  ── yes ──▶  route to LEADER
        │
        no
        ▼
   route to any REPLICA
```

**Related guarantees:**
- **Monotonic reads:** a user never sees data go "back in time" (reading new then old)
- **Consistent prefix reads:** causally related writes are seen in order (answer never appears before question)

### 🌐 Cross-Region (Geo) Replication

```
        US us-east                 EU eu-west                 IN ap-south
   ┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐
   │ Leader + replicas│◀─────▶│ Leader + replicas│◀─────▶│ Leader + replicas│
   └──────────────────┘ ~80ms └──────────────────┘ ~120ms└──────────────────┘
          async cross-region replication (sync would add 100+ ms per write)
```

✅ Disaster recovery (whole region outage), low local read latency
❌ Cross-region links are slow, so replication is almost always async → conflicts/lag

> 🧠 **Key takeaways**
> - Sync = safe but slow; async = fast but can lose data; semi-sync is the common middle ground.
> - CAP: when the network splits you pick **consistency or availability**. Choose per feature, not per company.
> - Read-your-own-writes is the consistency guarantee users notice most.

---

## 10. Approach #4: Caching (Bonus: Filling the Gap)

> The board numbers indexing as **Approach #5**, but no Approach #4 is clearly visible. Caching is the standard missing piece in this sequence and it reappears in the Uber case study (Redis), so it's covered here.

### 📖 Theory

A **cache** keeps frequently read data in **memory** (Redis, Memcached) so most reads never reach the database. Since RAM is ~1,000× faster than SSD, a cache with a **90% hit rate** cuts database read load by **10×**.

```
 Without cache:  100,000 reads/sec ──────────────────────▶ DB (melts)
 With cache:     100,000 reads/sec ──▶ Redis ── 90% hit ──▶ return in ~1 ms
                                         └──── 10% miss ──▶ DB sees only 10,000/sec
```

### 🔁 Cache-Aside (Lazy Loading), the Most Common Pattern

```mermaid
sequenceDiagram
    participant App
    participant Cache as Redis
    participant DB
    App->>Cache: GET user:42
    alt Cache HIT
        Cache-->>App: data (fast)
    else Cache MISS
        Cache-->>App: null
        App->>DB: SELECT * FROM users WHERE id=42
        DB-->>App: row
        App->>Cache: SET user:42 row EX 300 (TTL 5 min)
    end
```

```python
def get_user(user_id):
    key = f"user:{user_id}"
    cached = redis.get(key)
    if cached:
        return json.loads(cached)                  # HIT
    row = db.query("SELECT * FROM users WHERE id=%s", user_id)   # MISS
    redis.set(key, json.dumps(row), ex=300)        # populate with TTL
    return row

def update_user(user_id, data):
    db.execute("UPDATE users SET ... WHERE id=%s", user_id)
    redis.delete(f"user:{user_id}")                # invalidate, don't update
```

### ✍️ Write Strategies Compared

```
 WRITE-THROUGH                 WRITE-BACK (write-behind)        WRITE-AROUND
 App ─▶ Cache ─▶ DB            App ─▶ Cache ··(later)··▶ DB      App ─────────▶ DB
      (both, synchronously)         (DB updated in batches)      Cache filled only on read
```

| Strategy | Write speed | Consistency | Risk |
|---|---|---|---|
| Cache-aside + invalidate | Normal | Good (brief staleness) | Race conditions if done carelessly |
| Write-through | Slower | Strong (cache = DB) | Caches data that may never be read |
| Write-back | Fastest | Weak | **Data loss** if cache dies before flush |
| Write-around | Normal | Good | First read after write is always a miss |

### 🧹 Eviction Policies

When memory is full, something must go:

| Policy | Evicts | Good for |
|---|---|---|
| **LRU** (Least Recently Used) | Item untouched the longest | General purpose (default choice) |
| **LFU** (Least Frequently Used) | Item used the fewest times | Stable popularity (top products) |
| **TTL** | Item past its expiry time | Data that goes stale (prices, sessions) |
| **FIFO** | Oldest inserted item | Simple, rarely optimal |

### ⚠️ Classic Cache Problems

| Problem | What happens | Fix |
|---|---|---|
| **Stale data** | Cache shows old value after DB update | Invalidate on write, short TTLs |
| **Cache stampede** (thundering herd) | Popular key expires, 10,000 requests all miss and hit DB together | Lock so one request rebuilds; serve stale while refreshing; jitter TTLs |
| **Cache penetration** | Requests for keys that don't exist always miss | Cache "null" results briefly; Bloom filter |
| **Hot key** | One key gets huge traffic on one cache node | Replicate hot keys; local in-process cache |

```
 Cache stampede:
   t=0   key "trending" expires
   t=0+  ████████████ 10,000 requests → all MISS → all hit DB → DB overload

 With a rebuild lock:
   t=0+  1 request rebuilds ─▶ DB
         9,999 requests wait briefly or get the stale value ✓
```

> 🧠 **Key takeaways**
> - Cache is the cheapest, biggest win for **read-heavy** systems.
> - Prefer **cache-aside + delete on write**; always set a **TTL**.
> - Two hard problems remain: **invalidation** and **stampedes**.

---

## 11. Approach #5: Indexing & Query Optimization

### 📖 Theory: The Library Analogy

```
  WITHOUT A CATALOG                        WITH A CATALOG (INDEX)
  ┌────────────────────────────┐           ┌──────────────────────┐
  │ |||||||||||||||||||||||||| │           │  Catalog: "System    │
  │ |||||||||||||||||||||||||| │           │  Design" → Shelf 42, │
  │ |||||||||||||||||||||||||| │           │  Row C, Position 7   │
  └────────────────────────────┘           └──────────┬───────────┘
   Walk every shelf, check every book                 │
   = FULL TABLE SCAN O(N) (slow)                      ▼  go directly
                                         = INDEX LOOKUP O(log N) (fast)
```

An **index** is a separate, **sorted** data structure that maps column values → row locations. It trades **extra storage + slower writes** for **much faster reads**.

### 🔑 Primary Key Index

```sql
CREATE TABLE users (
    id         BIGINT PRIMARY KEY,   -- automatically indexed
    first_name VARCHAR(50),
    last_name  VARCHAR(50)
);

SELECT * FROM users WHERE id = 70;         -- O(log N) via PK index ⚡
SELECT * FROM users WHERE first_name='A';  -- O(N) full scan 🐢 (no index)
```

### 🌳 Why Not a Binary Search Tree?

```
  Binary tree (2 children/node)        B-tree (hundreds of children/node)
  1B rows → depth ≈ 30                 1B rows → depth ≈ 3–4
  = 30 disk reads (slow)                    = 3–4 disk reads (fast)

  Disk reads happen in PAGES (e.g. 8–16 KB). A B-tree node = one page,
  packed with hundreds of keys → very wide, very shallow tree.
```

### 🌳 B-Tree Structure

Balanced tree: every leaf is at the **same depth**. Keys and data can live in **every** node.

```
                         ┌───────────┐
                         │  13 │ 30  │                ← root
                         └─┬───┬───┬─┘
              ┌────────────┘   │   └────────────┐
         ┌────▼────┐      ┌────▼────┐      ┌────▼────┐
         │  4 │ 9  │      │ 16 │ 25 │      │ 35 │ 40 │   ← internal
         └┬───┬───┬┘      └┬───┬───┬┘      └┬───┬───┬┘
          ▼   ▼   ▼        ▼   ▼   ▼        ▼   ▼   ▼
       [1,3][5,7][10,12][14,15][18,20][26,28][31,33][36,38][41,45]  ← leaves
```

### 🌲 B+ Tree Structure (used by MySQL InnoDB, PostgreSQL, most RDBMS)

Differences from a B-tree:
1. **Internal nodes hold only keys** (signposts) → more keys per page → shallower tree
2. **All data lives in the leaves**
3. **Leaves are linked** in a doubly-linked list → super-fast range scans

```
                              ┌────────┐
                              │   13   │                         ROOT
                              └───┬────┘                       (keys only)
                    ┌─────────────┴─────────────┐
               ┌────▼────┐                 ┌────▼────┐
               │  9 │ 11 │                 │ 16 │ 20 │          INTERNAL
               └┬───┬───┬┘                 └┬───┬───┬┘        (keys only)
        ┌───────┘   │   └──────┐    ┌───────┘   │   └───────┐
        ▼           ▼          ▼    ▼           ▼           ▼
   ┌─────────┐ ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
   │ 1  4  8 │⇄│ 9  10   │⇄│ 11  12   │⇄│ 13 15    │⇄│ 16 18 19 │⇄│ 20 23 28 │
   │ ↓  ↓  ↓ │ │ ↓  ↓    │ │ ↓   ↓    │ │ ↓  ↓     │ │ ↓  ↓  ↓  │ │ ↓  ↓  ↓  │
   │ rows... │ │ rows... │ │ rows...  │ │ rows...  │ │ rows...  │ │ rows...  │
   └─────────┘ └─────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘
        ◀════════════════ linked leaves (sorted order) ════════════════▶
```

**Point lookup `WHERE id = 18`:**
```
 root[13] → 18 ≥ 13 → go right → internal[16|20] → 16 ≤ 18 < 20 → middle leaf
 → scan leaf [16, 18, 19] → found 18 ✓      (3 page reads total)
```

**Range scan `WHERE id BETWEEN 10 AND 18`:**
```
 descend once to the leaf containing 10 →
 [9 (10)] ⇄ [11 12] ⇄ [13 15] ⇄ [16 18] stop
  ─────────────────────────────────▶   just follow the linked list (fast)
```

### ✂️ Index Maintenance: Insertion & Page Split

Each node has a max capacity (say **3 keys**). Inserting into a full node **splits** it.

```
 Insert 14 into leaf [11 12 13] (full!)

  BEFORE:          parent: [ 11 │ 20 ]
                             │
                     ┌───────▼───────┐
                     │  11  12  13   │  ← FULL
                     └───────────────┘

  STEP 1: overflow → [11 12 13 14]

  STEP 2: SPLIT in the middle, push separator key up

  AFTER:           parent: [ 11 │ 13 │ 20 ]   ← 13 pushed up
                             │    │
                ┌────────────┘    └────────────┐
         ┌──────▼──────┐               ┌───────▼──────┐
         │   11   12   │ ⇄             │   13   14    │
         └─────────────┘               └──────────────┘

  If the PARENT is also full, the split cascades upward.
  If the ROOT splits, the tree grows one level taller (stays balanced ✓).
```

### 🧹 Deletion & Merge

```
 Delete 14 from [13 14] → [13] is under minimum fill (underflow)

  Option A: BORROW a key from a sibling that has spare keys
  Option B: MERGE with a sibling, remove separator from parent

      parent [ 11 │ 13 ]                   parent [ 11 ]
            │    │            ═════▶             │
      [11 12]  [13]                        [11 12 13]   (merged)
```

> 💡 **Why random UUID primary keys hurt:** new keys land in random leaves → constant page splits, fragmentation, cache misses. **Sequential IDs** (auto-increment, Snowflake, UUIDv7) always append to the rightmost leaf.

### 📚 Clustered vs Non-Clustered Index

#### Clustered Index: the table **IS** the index

The rows themselves are physically stored **in index order** inside the B+ tree leaves. Only **one** per table (you can only sort the physical rows one way). In MySQL InnoDB, the **primary key** is the clustered index.

```
                  [ 50 ]
                ╱        ╲
         [ 20 │ 35 ]    [ 70 │ 90 ]
          ╱   │   ╲       ╱   │   ╲
 ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
 │id=10 Amit  Delhi │⇄│id=50 Neha  Pune  │⇄│id=70 Ravi  Goa   │ ...
 │id=15 Priya Mumbai│ │id=55 Om    Agra  │ │id=72 Sara  Kochi │
 └──────────────────┘ └──────────────────┘ └──────────────────┘
   ▲ leaves contain the FULL ROWS, physically sorted by id
```

#### Non-Clustered (Secondary) Index: a separate sorted list with **pointers**

```
  SECONDARY INDEX on last_name             CLUSTERED INDEX (actual table, sorted by id)
  (sorted by last_name)                    ┌────┬───────┬───────┬─────────┐
  ┌─────────────┬────────┐                 │ id │ first │ last  │ city    │
  │ last_name   │ PK(id) │                 ├────┼───────┼───────┼─────────┤
  ├─────────────┼────────┤        ┌───────▶│ 10 │ Amit  │ Shah  │ Delhi   │
  │ Gupta       │   55 ──┼────┐   │  ┌────▶│ 15 │ Priya │ Rao   │ Mumbai  │
  │ Rao         │   15 ──┼────┼───┼──┘ ┌──▶│ 55 │ Om    │ Gupta │ Agra    │
  │ Shah        │   10 ──┼────┼───┘    │┌─▶│ 70 │ Ravi  │ Verma │ Goa     │
  │ Verma       │   70 ──┼──┐ └────────┘│  └────┴───────┴───────┴─────────┘
  └─────────────┴────────┘  └───────────┘
```

**Lookup with a secondary index = 2 steps ("double lookup" / bookmark lookup):**

```mermaid
flowchart LR
    Q["WHERE last_name = 'Rao'"] --> S["① Search secondary index<br/>B+ tree on last_name"]
    S -->|"finds PK = 15"| C["② Search clustered index<br/>B+ tree on id"]
    C --> R["Full row:<br/>15, Priya, Rao, Mumbai"]
```

| | Clustered | Non-Clustered |
|---|---|---|
| Per table | Only **1** | Many |
| Leaf contains | Full row | Key + pointer (PK or row ID) |
| Lookup cost | 1 tree traversal | 2 traversals (unless covering) |
| Range scans | Excellent (rows are contiguous) | Good for keys, extra lookups for rows |
| Example | PK in InnoDB / SQL Server | `CREATE INDEX idx_last ON users(last_name)` |

### ⚖️ Read vs Write Trade-off

```
                    Number of indexes on a table
     0 ──────────────────────────────────────────────▶ many

 Reads:   (slow) slow ─────────────────────────────────▶ (fast) fast
 Writes:  (fast) fast ─────────────────────────────────▶ (slow) slow
 Storage: (small) small ────────────────────────────────▶ (big) large

 Each INSERT must update: the table + EVERY index
 ┌──────┐   INSERT   ┌──────────┐ ┌────────────┐ ┌────────────┐ ┌──────────┐
 │ row  │ ─────────▶ │ PK index │ │ idx_email  │ │ idx_name   │ │ idx_city │
 └──────┘            └──────────┘ └────────────┘ └────────────┘ └──────────┘
                       4 B-tree writes for 1 row insert
```

**Rules of thumb:**
- Index columns used in `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`
- Don't index low-cardinality columns alone (e.g. `is_active`)
- Drop unused indexes on write-heavy tables
- Always verify with `EXPLAIN` / `EXPLAIN ANALYZE`

```sql
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'a@x.com';
-- Seq Scan on users ... (cost=0..18334)        ← 🐢 no index
-- Index Scan using idx_email ... (cost=0..8)   ← ⚡ index used
```

> 🧠 **Key takeaways**
> - Indexes turn O(N) into O(log N) using wide, shallow B+ trees.
> - Every index is a write tax: one extra B-tree update per insert.
> - Use sequential primary keys to avoid page splits; verify every index with `EXPLAIN`.

---

## 12. Types of Indexes

### Overview Map

```mermaid
flowchart TB
    I["Index Types"] --> B["B-tree / B+ tree<br/>default, equality + range"]
    I --> U["Unique<br/>no duplicates"]
    I --> C["Composite<br/>multiple columns"]
    I --> H["Hash<br/>equality only"]
    I --> F["Full-Text<br/>word search"]
    I --> CV["Covering<br/>index-only scans"]
    I --> P["Partial<br/>subset of rows"]
    I --> G["GIN / GiST<br/>JSON, arrays, geo"]
```

### 1️⃣ B-Tree Index (default)

```sql
CREATE INDEX idx_orders_created ON orders(created_at);

-- ✅ Uses it:
WHERE created_at = '2026-01-05'
WHERE created_at > '2026-01-01'
WHERE created_at BETWEEN '2026-01-01' AND '2026-01-31'
ORDER BY created_at
```
Supports `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, prefix `LIKE 'abc%'`.

### 2️⃣ Unique Index

```sql
CREATE UNIQUE INDEX idx_users_email ON users(email);

INSERT INTO users(email) VALUES ('a@x.com');  -- ✅
INSERT INTO users(email) VALUES ('a@x.com');  -- ❌ ERROR: duplicate key
```
Enforces data integrity **and** speeds up lookups.

### 3️⃣ Composite (Multi-Column) Index & the Leftmost-Prefix Rule

```sql
CREATE INDEX idx_city_age_name ON users(city, age, name);
```

The index is sorted **first by city, then age within city, then name within age**, like a phone book sorted by (last name, first name).

```
  ┌────────────┬─────┬────────┐
  │ city       │ age │ name   │
  ├────────────┼─────┼────────┤
  │ Delhi      │ 22  │ Amit   │
  │ Delhi      │ 22  │ Zoya   │
  │ Delhi      │ 30  │ Neha   │
  │ Mumbai     │ 19  │ Ravi   │
  │ Mumbai     │ 25  │ Om     │
  │ Mumbai     │ 25  │ Priya  │
  │ Pune       │ 40  │ Sara   │
  └────────────┴─────┴────────┘
     sorted ▶   sorted   sorted
     globally   within   within
                city     (city, age)
```

**Leftmost-prefix rule: the index is usable only if the query uses columns from the LEFT, without skipping.**

| Query `WHERE …` | Uses index? | Why |
|---|---|---|
| `city = 'Delhi'` | ✅ Yes | leftmost column |
| `city = 'Delhi' AND age = 22` | ✅ Yes | left prefix (city, age) |
| `city = 'Delhi' AND age = 22 AND name = 'Amit'` | ✅ Yes | full index |
| `city = 'Delhi' AND name = 'Amit'` | ⚠️ Partially | only `city` part; `age` skipped |
| `age = 22` | ❌ No | skips `city` |
| `name = 'Amit'` | ❌ No | skips `city`, `age` |
| `city = 'Delhi' AND age > 20 ORDER BY name` | ⚠️ Partially | range on `age` stops further use |

> 💡 **Column order tip:** put equality-filter columns first, range columns last, and high-selectivity columns early.

### 4️⃣ Hash Index

```
  key  ──▶ hash(key) ──▶ bucket ──▶ row pointer

  'a@x.com' → h=4821 → bucket 21 → row 15
  ┌────────┬──────────┐
  │ bucket │ entries  │
  ├────────┼──────────┤
  │  20    │ → row 7  │
  │  21    │ → row 15 │  ← O(1) lookup (fast)
  │  22    │ → row 3  │
  └────────┴──────────┘
```
```sql
CREATE INDEX idx_session_token ON sessions USING HASH (token);   -- PostgreSQL
```
✅ O(1) equality lookups
❌ No range queries, no sorting, no prefix matching (hashes destroy order)

### 5️⃣ Full-Text Search Index

For searching **words inside text**, which `LIKE '%word%'` can't do efficiently.

```
 Documents:                         Inverted Index:
 doc1: "database scaling basics"    ┌───────────┬──────────────┐
 doc2: "scaling web servers"        │ word      │ documents    │
 doc3: "database indexing guide"    ├───────────┼──────────────┤
                                    │ database  │ doc1, doc3   │
                                    │ scaling   │ doc1, doc2   │
                                    │ indexing  │ doc3         │
                                    │ servers   │ doc2         │
                                    └───────────┴──────────────┘
```
```sql
-- MySQL
CREATE FULLTEXT INDEX idx_ft_posts ON posts(title, body);
SELECT * FROM posts
WHERE MATCH(title, body) AGAINST('database scaling' IN NATURAL LANGUAGE MODE);

-- PostgreSQL
CREATE INDEX idx_ft ON posts USING GIN (to_tsvector('english', body));
```
Handles stemming ("scaling" ≈ "scale"), stop words, relevance ranking. For heavy search → **Elasticsearch / OpenSearch**.

### 6️⃣ Covering Index (Index-Only Scan)

If the index **contains every column the query needs**, the database never touches the table: no second lookup.

```sql
CREATE INDEX idx_cover ON users(last_name) INCLUDE (first_name, email);

SELECT first_name, email FROM users WHERE last_name = 'Rao';
```
```
  Normal secondary index:  index ──▶ PK ──▶ table row    (2 lookups)
  Covering index:          index (has everything)  ✓   (1 lookup)
```

### 7️⃣ Partial Index

Index only the rows you actually query → smaller, faster, cheaper to maintain.

```sql
CREATE INDEX idx_pending_orders ON orders(created_at)
WHERE status = 'PENDING';
```
```
  orders: 100M rows
  ████████████████████████████████████████  status = 'DELIVERED' (99%)
  ▌                                          status = 'PENDING'   (1%)
  └─ only this 1% is indexed → index is 100× smaller ✓
```

### 8️⃣ GIN / GiST Indexes (PostgreSQL)

| Index | Best for | Example |
|---|---|---|
| **GIN** (Generalized Inverted Index) | JSONB keys, arrays, full-text | `WHERE tags @> '{sql}'`, `WHERE data->>'brand' = 'Nike'` |
| **GiST** (Generalized Search Tree) | Geometry, location, ranges, nearest-neighbor | "Find drivers within 2 km" |

```sql
-- JSON
CREATE INDEX idx_products_attrs ON products USING GIN (attributes);
SELECT * FROM products WHERE attributes @> '{"color": "red"}';

-- Geo (with PostGIS)
CREATE INDEX idx_drivers_loc ON drivers USING GIST (location);
SELECT * FROM drivers
WHERE ST_DWithin(location, ST_MakePoint(72.87, 19.07)::geography, 2000);
```

GiST for geo works like an **R-tree**: nested bounding boxes.

```
 ┌───────────────────────────────────────────┐
 │ Root box (whole city)                     │
 │  ┌──────────────────┐ ┌─────────────────┐ │
 │  │ Box A (North)    │ │ Box B (South)   │ │
 │  │ ┌─────┐ ┌─────┐  │ │ ┌─────┐         │ │
 │  │ │ D D │ │  D  │  │ │ │D D D│  @ you  │ │
 │  │ └─────┘ └─────┘  │ │ └─────┘         │ │
 │  └──────────────────┘ └─────────────────┘ │
 └───────────────────────────────────────────┘
  Query skips Box A entirely → only search boxes near @
```

### 📋 Index Types Cheat Table

| Index | `=` | Range | Sort | Text search | JSON/Geo |
|---|---|---|---|---|---|
| B-tree | ✅ | ✅ | ✅ | prefix only | ❌ |
| Hash | ✅ | ❌ | ❌ | ❌ | ❌ |
| Full-text | ❌ | ❌ | ❌ | ✅ | ❌ |
| GIN | ✅ (contains) | ❌ | ❌ | ✅ | ✅ JSON/arrays |
| GiST | ✅ | ✅ | ❌ | ✅ | ✅ Geo/ranges |

> 🧠 **Key takeaways**
> - Match the index to the query: B-tree for ranges, hash for equality, full-text for words, GIN for JSON, GiST for geo.
> - In composite indexes, **column order matters** (leftmost-prefix rule).
> - Covering and partial indexes are cheap, high-impact optimizations.

---

## 13. Summary: The Big Picture

### The Three Goals (from the board)

```
 ┌───────────────────────────────────────────────────────────────┐
 │ ①  REDUCE THE SEARCH SPACE                                    │
 │     indexes, partition pruning, sharding → look at less data  │
 ├───────────────────────────────────────────────────────────────┤
 │ ②  MAKE SEARCH FAST                                           │
 │     B+ trees O(log N), hash O(1), caching, covering indexes   │
 ├───────────────────────────────────────────────────────────────┤
 │ ③  INCREASE THROUGHPUT  (trade-off: WRITES get slower)        │
 │     replicas for reads, shards for writes, queues for spikes  │
 └───────────────────────────────────────────────────────────────┘
```

### 🧭 Decision Flowchart: "My database is struggling, what do I do?"

```mermaid
flowchart TD
    A["Database is slow / struggling"] --> B{"Slow queries?"}
    B -- Yes --> C["Run EXPLAIN<br/>Add / fix indexes<br/>Rewrite queries"]
    C --> D{"Still slow?"}
    B -- No --> D
    D -- "Read-heavy" --> E["Add caching (Redis)<br/>+ Read replicas"]
    D -- "Need quick headroom" --> F["Vertical scaling<br/>(bigger machine)"]
    D -- "Large tables, time-based data" --> G["Partition the table<br/>(by date)"]
    E --> H{"Writes or data size<br/>beyond one machine?"}
    F --> H
    G --> H
    H -- Yes --> I["Shard<br/>(choose shard key carefully,<br/>consistent hashing)"]
    I --> J["Replicate each shard<br/>for high availability"]
    H -- No --> K["✅ Done: monitor"]
```

### 🏗️ Full Production Architecture (everything combined)

```
                                   ┌─────────────┐
                                   │   Clients   │
                                   └──────┬──────┘
                                          │
                                  ┌───────▼───────┐
                                  │ Load Balancer │
                                  └───────┬───────┘
                                          │
                                   ┌──────▼──────┐        ┌─────────────┐
                                   │ App Servers │◀──────▶│ Redis Cache │
                                   └──┬───────┬──┘        └─────────────┘
                        writes        │       │   reads
                                      │       │
                              ┌───────▼───────▼──────┐   ┌──────────────┐
                              │ Shard Router         │──▶│ Kafka (write │
                              │ (consistent hashing) │   │   buffer)    │
                              └──┬────────┬────────┬─┘   └──────────────┘
                 ┌───────────────┘        │        └───────────────┐
        ┌────────▼────────┐      ┌────────▼────────┐      ┌────────▼────────┐
        │    SHARD 1      │      │    SHARD 2      │      │    SHARD 3      │
        │ Leader ─▶ R ─▶ R│      │ Leader ─▶ R ─▶ R│      │ Leader ─▶ R ─▶ R│
        │ partitioned by  │      │ partitioned by  │      │ partitioned by  │
        │ month, indexed  │      │ month, indexed  │      │ month, indexed  │
        └────────┬────────┘      └────────┬────────┘      └────────┬────────┘
                 └──────── CDC ───────────┴────────────────────────┘
                                          │
                                 ┌────────▼────────┐
                                 │ Data Warehouse  │ (analytics)
                                 └─────────────────┘
```

---

## 14. Case Study: Uber App

### 📖 Requirements

| Functional | Non-Functional |
|---|---|
| Riders request rides | ~1M+ drivers sending GPS every **4 seconds** |
| Match to nearby drivers | Matching in < 1 second |
| Live driver tracking on map | High availability (no lost rides) |
| Trip history & payments | Global, multi-region, compliant |

**Write load estimate:**
```
 1,000,000 active drivers ÷ 4 sec = 250,000 location writes/sec  (!)
 → far beyond one relational DB → needs special handling
```

### 🏗️ High-Level Architecture

```mermaid
flowchart TB
    R["📱 Rider App"] --> GW["API Gateway"]
    D["🚗 Driver App"] -- "GPS every 4s" --> GW
    GW --> LS["Location Service"]
    GW --> MS["Matching Service"]
    GW --> TS["Trip Service"]
    GW --> PS["Payment Service"]
    LS --> RC[("Redis Geo<br/>live driver locations<br/>(in-memory)")]
    LS --> K[["Kafka<br/>location stream"]]
    K --> AN[("Analytics / ETA models")]
    MS --> RC
    TS --> TDB[("Trips DB<br/>sharded by city/region<br/>+ read replicas")]
    PS --> PDB[("Payments DB<br/>strong consistency<br/>sync replication")]
    TDB --> RR[("Read replicas<br/>trip history")]
```

### 📍 Problem 1: "Find drivers near me" (Geo search)

Naive SQL is a full scan over all drivers:
```sql
SELECT * FROM drivers
WHERE lat BETWEEN 19.0 AND 19.1 AND lng BETWEEN 72.8 AND 72.9;  -- 🐢
```

**Solution: Geospatial indexing (Geohash / Quadtree / H3 / GiST)**

**Geohash** encodes (lat, lng) into a string; nearby places share a prefix.

```
 ┌───────┬───────┬───────┬───────┐
 │ te7u4 │ te7u5 │ te7uh │ te7uj │
 ├───────┼───────┼───────┼───────┤
 │ te7u1 │ te7u3 │ te7u9 │ te7uc │    @ Rider in cell te7u3
 │       │ D  @  │   D   │       │    Search te7u3 + its 8 neighbours
 ├───────┼───────┼───────┼───────┤    → only a few hundred drivers checked,
 │ te7sc │ te7sf │ te7t4 │ te7t5 │      not 1 million ✓
 │   D   │       │       │       │
 └───────┴───────┴───────┴───────┘
   Longer prefix = smaller cell = more precise
```

**Quadtree** splits a region into 4 until each cell has ≤ K drivers, so dense cities get small cells and empty areas get big ones.

```
 ┌───────────────┬───────┬───────┐
 │               │ D  D  │   D   │  ← dense downtown:
 │   (empty      │   D   │ D   D │    this quadrant is
 │    suburb:    ├───────┼───────┤    split again into 4
 │    1 big      │ D   D │  D    │
 │    cell)      │   D   │    D  │
 ├───────────────┼───────┴───────┤
 │       D       │               │
 │               │      D        │
 └───────────────┴───────────────┘
```

In practice: **Redis `GEOADD` / `GEOSEARCH`** (uses geohash internally) for live positions; **PostGIS GiST** for persisted geo queries. Uber built **H3** (hexagonal cells).

### ⚡ Problem 2: 250k location writes/sec

```
 Driver GPS ──▶ Location Service ──┬──▶ Redis (overwrite latest position, in-memory, TTL)
                                   └──▶ Kafka ──▶ cold storage / analytics (batched)

 ✓ Don't write every GPS ping to the main SQL database.
 ✓ Only the LATEST location matters for matching → overwrite in Redis.
 ✓ History goes through a queue in batches.
```

### 🗃️ Problem 3: Storing trips (sharding + partitioning + replication)

```
 Shard key = city / region   (rides are local; also helps compliance)

 ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
 │ Shard: Mumbai    │ │ Shard: Delhi     │ │ Shard: NYC       │
 │ partitioned by   │ │ partitioned by   │ │ partitioned by   │
 │ month            │ │ month            │ │ month            │
 │ Leader + 2 reps  │ │ Leader + 2 reps  │ │ Leader + 2 reps  │
 └──────────────────┘ └──────────────────┘ └──────────────────┘
   ⚠️ Big cities (hot shards) → sub-shard by hash(rider_id)
```

**Indexes on `trips`:**
```sql
CREATE INDEX idx_trips_rider_time  ON trips(rider_id, created_at DESC);  -- "my trips"
CREATE INDEX idx_trips_driver_time ON trips(driver_id, created_at DESC); -- driver earnings
CREATE INDEX idx_active_trips ON trips(city_id) WHERE status = 'IN_PROGRESS'; -- partial
```

### 🔒 Problem 4: Consistency where it matters

| Data | Consistency need | Approach |
|---|---|---|
| Driver live location | Eventual is fine (a 4s-old position is OK) | Redis, async |
| Trip history | Eventual OK; read-your-own-writes for the rider | Read replicas + read-from-leader after write |
| Driver assignment | **Strong** (one driver must not get 2 riders) | Leader write / distributed lock / conditional update |
| Payments | **Strong**, no loss | Sync/semi-sync replication, idempotency keys, 2PC or Saga |

```sql
-- Prevent double-assigning a driver (optimistic, atomic)
UPDATE drivers SET status = 'ON_TRIP', trip_id = 9001
WHERE id = 42 AND status = 'AVAILABLE';
-- rows affected = 1 → assigned ✅    rows affected = 0 → someone else got him ❌
```

### 🗺️ Concept → Uber Mapping

| Lecture concept | Where it shows up in Uber |
|---|---|
| Sharding | Trips by city/region |
| Regional sharding | Data residency per country |
| Consistent hashing | Distributing drivers/cells across location servers |
| Partitioning | Trips partitioned by month |
| Read replicas | Trip history, receipts |
| Read-your-own-writes | Rider sees their just-finished trip |
| Caching (Redis) | Live driver locations |
| Kafka | GPS stream, events |
| GiST / geo index | Nearby driver search |
| Composite index | `(rider_id, created_at)` |
| Partial index | Active trips only |
| CAP | Location = AP, Payments = CP |

---

## 15. Quick Revision Cheat Sheet

| Topic | One-line summary |
|---|---|
| **Table scan** | No index → O(N) read of every row |
| **Sharding** | Split rows across machines → scales capacity + writes |
| **Shard key** | High-cardinality, evenly distributed, used in queries |
| **Range sharding** | Easy range queries, risk of hot spots |
| **Hash sharding** | Even spread, range queries hit all shards |
| **Hot shard** | One shard gets disproportionate load |
| **Modulo resharding** | 3→4 shards moves ~75% of keys |
| **Consistent hashing** | Ring; adding a node moves only ~1/N keys |
| **Virtual nodes** | Many ring positions per server → even load |
| **Scatter-gather** | Query all shards, merge results |
| **2PC** | Prepare → commit across shards; slow, blocking |
| **Saga** | Local txns + compensating actions |
| **Geo sharding** | Data near users; compliance + latency |
| **Tenant sharding** | Directory maps tenant → shard |
| **Partitioning** | Split within one server; pruning + easy archival |
| **Snowflake ID** | 41-bit time + 10-bit machine + 12-bit seq |
| **Vertical scaling** | Bigger box; simple but has ceiling + SPOF |
| **Leader–follower** | 1 writer, many readers; scales reads |
| **Replication lag** | Replicas behind leader → stale reads |
| **Failover** | Promote follower; beware split-brain & data loss |
| **Multi-leader** | Many writers; must resolve conflicts (LWW, CRDT) |
| **Leaderless** | Quorum W + R > N; tunable consistency |
| **Read repair / hinted handoff** | Heal stale replicas in leaderless systems |
| **Sync replication** | Durable, slower, blocks if replica down |
| **Async replication** | Fast, may lose recent writes |
| **Semi-sync** | One sync replica + rest async |
| **CAP** | During a partition, choose C or A |
| **Read-your-writes** | Route a user's recent reads to the leader |
| **Cache-aside** | Read cache → on miss read DB and fill cache; delete key on write |
| **Eviction** | LRU (default), LFU, TTL |
| **Cache stampede** | Hot key expires → herd hits DB; fix with locks / stale-while-revalidate |
| **B+ tree** | Shallow, keys in internal nodes, linked leaves |
| **Page split/merge** | Cost of inserts/deletes on indexes |
| **Clustered index** | Table stored in index order; one per table |
| **Secondary index** | Points to PK; double lookup |
| **Composite index** | Leftmost-prefix rule |
| **Hash index** | O(1) equality, no ranges |
| **Full-text** | Inverted index, `MATCH … AGAINST` |
| **Covering index** | Index has all needed columns → no table hit |
| **Partial index** | Index only a subset of rows |
| **GIN / GiST** | JSON/arrays/text / geo & ranges |

### 🎯 Common Interview Questions (with Model Answers)

Click a question to reveal the answer. Try answering out loud first.

<details>
<summary><b>1. How would you choose a shard key for a social media app? What could go wrong?</b></summary>

Pick a high-cardinality key that most queries filter on and that spreads evenly, usually `user_id` (hashed). Co-locate a user's posts and settings on the same shard. Risks: celebrity accounts create hot shards; queries like "all posts with hashtag X" become scatter-gather. Mitigate with caching, separate fan-out/feed services, and secondary search indexes (Elasticsearch).

</details>

<details>
<summary><b>2. Explain consistent hashing. Why do we need virtual nodes?</b></summary>

Servers and keys are hashed onto a ring; each key goes to the next server clockwise. Adding or removing a server moves only the keys in one arc (~1/N) instead of ~all keys with modulo. With few servers the arcs are uneven (our run: 3% / 57% / 40%), so each server gets many virtual positions; with 100 vNodes the split became 32% / 34% / 34%, and a failed server's load spreads over all survivors.

</details>

<details>
<summary><b>3. Sharding vs partitioning vs replication: when do you use each?</b></summary>

**Partitioning:** one server, large tables, especially time-series; speeds queries and archival. **Sharding:** data or write volume exceeds one machine. **Replication:** need read scale, high availability, or geographic proximity. Real systems combine all three: each shard is partitioned and replicated.

</details>

<details>
<summary><b>4. A user updates their profile and the old value still shows. Why, and how do you fix it?</b></summary>

The write went to the leader but the read was served by a lagging replica (asynchronous replication). Fix with read-your-own-writes: read the user's own data from the leader, route reads to the leader for a short window after a write, or have replicas serve only if they've caught up to the client's last write position. Also check caches are invalidated on write.

</details>

<details>
<summary><b>5. What does W + R > N guarantee? What happens with W = 1, R = 1?</b></summary>

Every read quorum overlaps every write quorum in at least one node, so a read always contacts at least one node holding the latest acknowledged write. With N=3, W=1, R=1 (sum 2 ≤ 3) the read might hit only nodes that missed the write, so stale reads are possible, in exchange for the lowest latency and highest availability.

</details>

<details>
<summary><b>6. Synchronous vs asynchronous replication: trade-offs?</b></summary>

Synchronous: no data loss on leader failure and up-to-date replicas, but higher write latency and writes block if a replica is down. Asynchronous: fast, available, but recent writes can be lost on failover and replicas lag. Semi-synchronous (one sync replica, rest async) is the usual compromise.

</details>

<details>
<summary><b>7. Explain CAP with a real example. Is your system CP or AP?</b></summary>

During a network partition, a node can either refuse requests (stay Consistent) or answer with possibly stale data (stay Available). A bank balance or payment ledger should be CP; a social feed, likes counter, or driver location map can be AP. Most real systems mix: choose per feature.

</details>

<details>
<summary><b>8. Why do databases use B+ trees instead of binary trees or hash tables?</b></summary>

Disks read whole pages, so a node should fill a page with hundreds of keys. That makes the tree very shallow (3–4 levels for a billion rows) compared with ~30 levels for a binary tree. Unlike hash tables, B+ trees keep keys sorted, so they support range queries and ORDER BY; linked leaves make range scans sequential.

</details>

<details>
<summary><b>9. Clustered vs non-clustered index: what's the difference?</b></summary>

A clustered index stores the full rows in its leaves in key order; the table *is* the index, so there's only one. A non-clustered (secondary) index stores the key plus a pointer (often the primary key), so a lookup needs a second traversal of the clustered index unless the index is covering.

</details>

<details>
<summary><b>10. Given `INDEX(a, b, c)`, which queries can use it?</b></summary>

Queries filtering on `a`, `a,b`, or `a,b,c` (leftmost prefix). `a` with `c` uses only the `a` part. Queries on `b` or `c` alone can't seek the index. A range condition on `b` stops `c` from being used for seeking.

</details>

<details>
<summary><b>11. Why can too many indexes slow down a system?</b></summary>

Each INSERT/UPDATE/DELETE must also update every affected index (extra B-tree writes, page splits, WAL volume, locks), indexes use memory that could cache data, and the optimizer has more plans to consider. Write-heavy tables should keep only indexes that queries actually use.

</details>

<details>
<summary><b>12. Design the "find nearby drivers" feature for Uber.</b></summary>

Drivers send GPS every few seconds to a location service that overwrites their latest position in an in-memory geo index (Redis GEO / geohash or H3 cells), with a TTL so offline drivers disappear. A rider query looks up their cell plus neighbors, ranks candidates by distance/ETA, and the matching service atomically assigns one driver (conditional update). Location history streams through Kafka to cold storage. Shard the geo index by region/cell.

</details>

### 📖 Glossary

| Term | Meaning |
|---|---|
| **QPS** | Queries per second |
| **Cardinality** | Number of distinct values in a column |
| **Hot spot / hot shard** | A node receiving a disproportionate share of traffic |
| **Rebalancing** | Moving data between nodes after adding/removing one |
| **Scatter-gather** | Sending a query to all shards and merging results |
| **2PC** | Two-Phase Commit: prepare, then commit, across nodes |
| **Saga** | Sequence of local transactions with compensating undo steps |
| **CDC** | Change Data Capture: streaming DB changes (e.g. Debezium) |
| **WAL / binlog** | The database's ordered log of changes, used for replication |
| **Replication lag** | Delay before a replica reflects a leader's write |
| **Failover** | Promoting a replica when the leader fails |
| **Split-brain** | Two nodes both believing they are leader |
| **Quorum** | Minimum number of nodes that must agree (W, R) |
| **CRDT** | Conflict-free Replicated Data Type; merges automatically |
| **Fan-out** | One request triggering many downstream requests |
| **TTL** | Time-to-live; automatic expiry |
| **Page** | Fixed-size disk block (8–16 KB) a DB reads/writes at once |
| **Selectivity** | Fraction of rows a filter returns (low = good for indexes) |

---

*End of notes. Built from Lecture 04, System Design Masterclass (Cohort 6).*

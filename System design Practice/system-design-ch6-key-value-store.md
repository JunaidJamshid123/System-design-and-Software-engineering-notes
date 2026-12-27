# Design a Key-Value Store

### A complete guide to Chapter 6 of *System Design Interview*: requirements, CAP, partitioning, replication, quorum consistency, vector clocks, failure handling, Merkle trees, the write and read paths, and interview questions

> **What this covers:** how to design a distributed key-value store with `put(key, value)` and `get(key)`: from a single in-memory hash table to a **decentralized, replicated, partitioned** system in the style of Amazon Dynamo, Apache Cassandra and Google Bigtable. Every technique comes with theory, diagrams and working code.
>
> **Verified examples:** the vector clock traces, quorum statistics, Merkle tree hashes, gossip measurements, hinted handoff demo, Bloom filter rates and storage-engine numbers in this guide all come from running the Java code included here.
>
> **Builds on:** the Chapter 5 guide (consistent hashing) and the distributed systems guide (CAP, PACELC, replication).

---

## Table of contents

| Part | Topic |
| --- | --- |
| 0 | What a key-value store is |
| 1 | Step 1: Understand the problem and establish design scope |
| 2 | A single-server key-value store |
| 3 | Going distributed: the CAP theorem |
| 4 | System components overview |
| 5 | Data partition |
| 6 | Data replication |
| 7 | Consistency: quorum consensus and consistency models |
| 8 | Inconsistency resolution: versioning and vector clocks |
| 9 | Handling failures: detection, temporary, permanent, data center |
| 10 | System architecture |
| 11 | The write path |
| 12 | The read path and Bloom filters |
| 13 | Summary: goals and techniques |
| 14 | Real-world systems |
| 15 | Mock interview walkthrough |
| 16 | Interview questions and answers |
| 17 | Cheat sheet |

---

# 0. What a Key-Value Store Is

A **key-value store** (key-value database) is a non-relational database that stores data as **pairs**: a **unique key** and the **value** associated with it. You read and write a value only through its key.

```mermaid
flowchart LR
    K1["key: session:7f3a"] --> V1["value: {userId: 42, cart: 3 items}"]
    K2["key: product:mug"] --> V2["value: JSON document"]
    K3["key: 253DDEC4"] --> V3["value: binary blob"]
```

| Element | Details |
| --- | --- |
| **Key** | Unique. Plain text (`last_logged_in_at`) or a hashed value (`253DDEC4`). Shorter keys perform better |
| **Value** | Strings, lists, objects, blobs. Usually **opaque**: the store doesn't interpret it |
| **API** | `put(key, value)` stores a value; `get(key)` returns it |

### Example data

| Key | Value |
| --- | --- |
| `user:42:name` | `"John"` |
| `session:7f3a` | `{"userId":42,"expires":"2026-12-26T18:00Z"}` |
| `cart:42` | `{"items":[{"sku":"MUG-1","qty":2}]}` |
| `product:mug:views` | `18734` |

### Well-known key-value stores

| System | Type |
| --- | --- |
| Redis, Memcached | In-memory, mostly single node or clustered caches |
| Amazon Dynamo (paper) / DynamoDB | Distributed, highly available |
| Apache Cassandra | Distributed wide-column store with key-value access |
| RocksDB, LevelDB | Embedded storage engines (single node) |

### ShopSphere use cases

| Data | Why a key-value store fits |
| --- | --- |
| Shopping carts | Always looked up by user/cart ID; must accept writes even during failures |
| Sessions | Simple lookup by session ID, high read/write rate |
| Product view counters | High write volume, simple key access |
| Feature flags, user preferences | Small values, frequent reads |

### Key takeaways

- A key-value store maps unique keys to opaque values.
- The API is tiny: `put(key, value)` and `get(key)`.
- Simplicity enables massive scale and very low latency.

---

# 1. Step 1: Understand the Problem and Establish Design Scope

There's **no perfect design**: every key-value store balances reads, writes and memory use, and chooses between consistency and availability.

## 1.1 Clarifying conversation (example)

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer
    C->>I: How large are keys and values?
    I-->>C: Small: each pair under 10 KB.
    C->>I: How much data in total?
    I-->>C: Big data: far more than one machine can hold.
    C->>I: Availability or consistency during failures?
    I-->>C: Highly available, and consistency should be tunable.
    C->>I: Should the cluster grow and shrink automatically?
    I-->>C: Yes, servers are added or removed based on traffic.
    C->>I: Latency expectations?
    I-->>C: Low latency for both reads and writes.
```

## 1.2 Requirements

| Requirement | Meaning | Design consequence |
| --- | --- | --- |
| Small pairs (< 10 KB) | No large blobs | Simple storage format, fast replication |
| Store big data | Beyond one server | Partitioning |
| High availability | Respond quickly even during failures | Replication, sloppy quorum, no single point of failure |
| High scalability | Support very large data sets | Horizontal scaling |
| Automatic scaling | Add/remove servers based on traffic | Consistent hashing, decentralized membership |
| Tunable consistency | Choose per use case | Quorum parameters N, W, R |
| Low latency | Fast responses | In-memory writes, LSM storage, Bloom filters |

```mermaid
mindmap
  root((Key-value store goals))
    Big data
      partitioning
    High availability
      replication
      sloppy quorum
      hinted handoff
    Scalability
      consistent hashing
      decentralized
    Tunable consistency
      N W R
    Low latency
      memtable
      Bloom filters
```

## 1.3 Back-of-the-envelope (example)

A ShopSphere-scale store for carts, sessions and counters:

```
Keys:            1 billion
Average pair:    1 KB
Raw data:        1B × 1 KB = 1 TB
Replicas (N=3):  3 TB on disk
Traffic:         100,000 ops/s at peak (80% reads)
Per node:        ~2 TB SSD at ≤ 50% fill → ≥ 3 nodes for space
                 ~10,000–20,000 ops/s per node → 5–10 nodes for throughput
Choice:          12 nodes, room to grow, each with many virtual nodes
```

Throughput, not storage, decides the node count here.

### Key takeaways

- Clarify pair size, data volume, availability vs consistency, scaling and latency.
- The chapter's target: small pairs, big data, high availability and scalability, automatic scaling, tunable consistency, low latency.
- Estimate both storage and throughput; either can drive the cluster size.

---

# 2. A Single-Server Key-Value Store

The simplest version: a **hash table in memory**.

```java
public final class InMemoryKeyValueStore {
    private final ConcurrentHashMap<String, byte[]> table = new ConcurrentHashMap<>();

    public void put(String key, byte[] value) { table.put(key, value); }
    public Optional<byte[]> get(String key) { return Optional.ofNullable(table.get(key)); }
}
```

```mermaid
flowchart LR
    C["Client"] -->|"put / get"| S["One server"]
    S --> HT["Hash table in memory<br/>O(1) put and get"]
```

Memory is fast but limited. Two optimizations fit more data on one machine:

| Optimization | How |
| --- | --- |
| **Data compression** | Compress values (e.g. Snappy, LZ4, Zstandard) |
| **Hot data in memory, the rest on disk** | Keep frequently used pairs in RAM; spill the rest to SSD |

```mermaid
flowchart TB
    S["Single server"] --> MEM["Memory: hot keys"]
    S --> DISK["Disk: cold keys"]
    MEM -.->|"evict cold"| DISK
    DISK -.->|"load hot"| MEM
```

Even so, one server fills up quickly and is a single point of failure. **Big data requires a distributed key-value store.**

### Key takeaways

- A single-server store is just an in-memory hash table.
- Compression and hot/cold tiering stretch it further.
- Capacity limits and the single point of failure force distribution.

---

# 3. Going Distributed: the CAP Theorem

A **distributed key-value store** (also called a **distributed hash table**) spreads pairs across many servers. Before designing one, understand the CAP theorem.

## 3.1 The three guarantees

| Guarantee | Meaning |
| --- | --- |
| **Consistency (C)** | All clients see the same data at the same time, whichever node they ask |
| **Availability (A)** | Every request gets a response, even if some nodes are down |
| **Partition tolerance (P)** | The system keeps working despite communication breaks between nodes |

The CAP theorem: a distributed system **can't provide all three at once**; it can offer at most two.

```mermaid
flowchart TB
    CAP["CAP theorem"] --> CP["CP: consistency + partition tolerance<br/>sacrifices availability"]
    CAP --> AP["AP: availability + partition tolerance<br/>sacrifices consistency"]
    CAP --> CA["CA: consistency + availability<br/>sacrifices partition tolerance<br/>impossible in real networks"]
```

Network failures are unavoidable, so a real distributed system **must** tolerate partitions. **CA systems can't exist in practice**; the real choice is CP or AP **when a partition happens**.

## 3.2 A concrete example: three replicas

Data is replicated on three nodes: n1, n2 and n3.

### Ideal world: no partitions

```mermaid
flowchart LR
    C["Client"] -->|"write"| N1["n1"]
    N1 -->|"replicate"| N2["n2"]
    N1 -->|"replicate"| N3["n3"]
    N2 <--> N3
```

Writes to n1 propagate to n2 and n3 automatically: both consistency and availability hold.

### Real world: n3 is cut off

```mermaid
flowchart LR
    C1["Clients"] -->|"writes"| N1["n1"]
    C1 -->|"writes"| N2["n2"]
    N1 <--> N2
    N1 -.-x|"partition"| N3["n3"]
    N2 -.-x|"partition"| N3
    C2["Other clients"] --> N3
```

- Writes to n1 or n2 can't reach n3.
- Writes accepted by n3 can't reach n1 and n2, so they hold stale data.

## 3.3 Choosing CP or AP

```mermaid
flowchart TD
    P["Partition: n3 unreachable"] --> Q{"What matters more?"}
    Q -->|"consistency"| CP["CP: block writes on n1 and n2<br/>until the partition heals<br/>→ system unavailable for writes"]
    Q -->|"availability"| AP["AP: keep accepting reads and writes<br/>reads may be stale<br/>→ sync n3 after the partition heals"]
```

| Choice | Behavior during the partition | Example use case |
| --- | --- | --- |
| **CP** | Return errors instead of risking inconsistent data | Bank balances: showing a wrong balance is worse than an error |
| **AP** | Keep serving; reconcile later | Shopping carts, sessions, social feeds |

For ShopSphere's cart store, **AP** is right: a customer must always be able to add items; a rare conflict can be merged later. This matches the original Dynamo design, which was built for Amazon's shopping cart.

### Key takeaways

- CAP: consistency, availability, partition tolerance; you can't have all three.
- Partitions happen, so choose CP or AP for partition time.
- Choose per use case and discuss it with the interviewer.

---

# 4. System Components Overview

The design draws on three famous systems: **Dynamo**, **Cassandra** and **Bigtable**.

```mermaid
flowchart TB
    KV["Distributed key-value store"] --> DP["Data partition<br/>consistent hashing"]
    KV --> DR["Data replication<br/>N replicas clockwise"]
    KV --> CON["Consistency<br/>quorum N, W, R"]
    KV --> IR["Inconsistency resolution<br/>vector clocks"]
    KV --> HF["Handling failures<br/>gossip, sloppy quorum,<br/>hinted handoff, Merkle trees"]
    KV --> ARCH["Architecture<br/>decentralized, coordinator"]
    KV --> WP["Write path<br/>commit log, memtable, SSTable"]
    KV --> RP["Read path<br/>memtable, Bloom filter, SSTable"]
```

---

# 5. Data Partition

A large data set can't fit on one server, so we split it into **partitions** stored on different servers. Two challenges:

| Challenge | Solution |
| --- | --- |
| Distribute data **evenly** across servers | Consistent hashing with virtual nodes |
| **Minimize data movement** when nodes are added or removed | Consistent hashing: only ~1/N of keys move |

## 5.1 Consistent hashing recap

```mermaid
pie showData
    title Eight servers on a hash ring (arcs, clockwise)
    "s0" : 45
    "s1 (key0 lands here)" : 45
    "s2" : 45
    "s3" : 45
    "s4" : 45
    "s5" : 45
    "s6" : 45
    "s7" : 45
```

1. Servers are placed on the hash ring.
2. A key is hashed onto the same ring and stored on the **first server clockwise**.

With virtual nodes, each server owns many small arcs (see the Chapter 5 guide for the measurements: std dev ~9% of the mean with 200 vnodes per server).

## 5.2 Advantages for a key-value store

| Advantage | How |
| --- | --- |
| **Automatic scaling** | Servers join and leave based on load; only neighboring ranges move |
| **Heterogeneity** | Virtual nodes proportional to capacity: bigger servers get more vnodes |

### Key takeaways

- Partition data so it fits across many servers.
- Consistent hashing spreads data evenly and minimizes movement.
- Virtual nodes give automatic scaling and capacity-weighted placement.

---

# 6. Data Replication

For high availability and reliability, each pair is stored on **N servers** (N is configurable, typically 3), replicated **asynchronously**.

## 6.1 Choosing the N replicas

From the key's position, **walk clockwise** and take the **first N servers**.

```mermaid
flowchart LR
    K(["key0"]) -->|"clockwise"| S1["s1: replica 1"]
    S1 --> S2["s2: replica 2"]
    S2 --> S3["s3: replica 3"]
    S3 -.-> S4["s4 (not used for key0)"]
```

With N = 3, key0 is stored on s1, s2 and s3. This ordered list is the key's **preference list**.

## 6.2 Virtual nodes complicate it

With virtual nodes, the next N **ring positions** may belong to fewer than N **physical** servers. Skip vnodes of servers already chosen.

```mermaid
flowchart LR
    K(["key"]) --> A["vnode A_3<br/>server A ✓"]
    A --> B["vnode A_7<br/>server A again: skip"]
    B --> C["vnode C_1<br/>server C ✓"]
    C --> D["vnode F_2<br/>server F ✓"]
```

## 6.3 Spread replicas across data centers

Nodes in the same data center tend to fail together (power, network, natural disasters). Place replicas in **different data centers** (or at least racks/zones) connected by fast networks.

```mermaid
flowchart LR
    subgraph dc1["Data center 1"]
        R1[("replica 1")]
    end
    subgraph dc2["Data center 2"]
        R2[("replica 2")]
    end
    subgraph dc3["Data center 3"]
        R3[("replica 3")]
    end
    R1 <-->|"high-speed links"| R2
    R2 <--> R3
    R1 <--> R3
```

### Key takeaways

- Replicate each key on N servers: the first N distinct servers clockwise.
- Skip vnodes belonging to servers already chosen.
- Spread replicas across racks, zones or data centers.

---

# 7. Consistency: Quorum Consensus and Consistency Models

Replicas must be kept in sync. **Quorum consensus** lets us tune consistency for reads and writes.

## 7.1 N, W, R

| Symbol | Meaning |
| --- | --- |
| **N** | Number of replicas |
| **W** | Write quorum: a write succeeds after **W** replicas acknowledge |
| **R** | Read quorum: a read succeeds after **R** replicas respond |

```mermaid
sequenceDiagram
    participant C as Client
    participant CO as Coordinator
    participant S0 as s0
    participant S1 as s1
    participant S2 as s2
    C->>CO: put(cart:42, v2)
    CO->>S0: write
    CO->>S1: write
    CO->>S2: write
    S1-->>CO: ack (first)
    Note over CO: W = 1: success already
    CO-->>C: OK
    S0-->>CO: ack
    S2-->>CO: ack
```

**W = 1 doesn't mean the data is written to only one server.** The coordinator still sends the write to all N replicas; it just **reports success** after the first acknowledgment. The **coordinator** is the node acting as a proxy between the client and the replicas.

## 7.2 Why W + R > N gives strong consistency

If the write set and read set **must overlap**, at least one replica in every read has the latest write.

```mermaid
flowchart TB
    subgraph n3["N = 3 replicas"]
        A["s0"]
        B["s1"]
        C["s2"]
    end
    W["Write acknowledged by W = 2:<br/>s0, s1"] --> A
    W --> B
    R["Read from R = 2:<br/>s1, s2"] --> B
    R --> C
    B --> OV["s1 is in both sets:<br/>the read sees the latest value"]
```

| Configuration | Effect |
| --- | --- |
| R = 1, W = N | Fast reads (writes wait for all replicas) |
| W = 1, R = N | Fast writes (reads wait for all replicas) |
| **W + R > N** | **Strong consistency** (typically N = 3, W = R = 2) |
| W + R ≤ N | Strong consistency **not** guaranteed |

It's a **latency vs consistency** trade-off: waiting for more replicas means waiting for the **slowest** of them.

## 7.3 Measured: stale reads and latency (N = 3)

Simulation: 200,000 write-then-read pairs; each replica receives writes and answers reads after random delays (1 ms + exponential, mean 5 ms); reads start right after the write is acknowledged.

| W | R | W + R > N? | Stale reads | Write p99 | Read p99 |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | no | **51.55%** | 8.7 ms | 8.6 ms |
| 1 | 2 | no | 16.30% | 8.7 ms | 15.2 ms |
| 2 | 1 | no | 26.04% | 15.2 ms | 8.7 ms |
| 2 | 2 | yes | **0.00%** | 15.2 ms | 15.2 ms |
| 3 | 1 | yes | 0.00% | 29.5 ms | 8.7 ms |
| 1 | 3 | yes | 0.00% | 8.7 ms | 29.4 ms |
| 3 | 3 | yes | 0.00% | 29.4 ms | 29.4 ms |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#dc2626"
---
xychart-beta
    title "Stale reads by quorum configuration, N = 3 (%)"
    x-axis ["W1 R1", "W1 R2", "W2 R1", "W2 R2", "W3 R1", "W1 R3", "W3 R3"]
    y-axis "% stale reads" 0 --> 60
    bar [51.55, 16.30, 26.04, 0, 0, 0, 0]
```

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb, #16a34a"
---
xychart-beta
    title "p99 latency by quorum configuration (ms)"
    x-axis ["W1 R1", "W1 R2", "W2 R1", "W2 R2", "W3 R1", "W1 R3", "W3 R3"]
    y-axis "milliseconds" 0 --> 32
    line [8.7, 8.7, 15.2, 15.2, 29.5, 8.7, 29.4]
    line [8.6, 15.2, 8.7, 15.2, 8.7, 29.4, 29.4]
```

> Blue: write p99. Green: read p99. Waiting for all 3 replicas roughly doubles p99 latency compared with waiting for 2.

**W = R = 2** is the sweet spot: no stale reads and moderate latency, and it still tolerates one slow or failed replica.

## 7.4 A quorum coordinator in code (tested)

```java
public final class QuorumCoordinator {
    private final List<Replica> replicas;      // the key's preference list (N replicas)
    private final int w, r;
    private final ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor();

    QuorumCoordinator(List<Replica> replicas, int w, int r) { this.replicas = replicas; this.w = w; this.r = r; }

    /** Send to all N replicas; succeed as soon as W acknowledge. */
    boolean put(String key, String value, long version, long timeoutMs) throws InterruptedException {
        CountDownLatch acks = new CountDownLatch(w);
        for (Replica rep : replicas) rep.write(key, value, version, pool).thenRun(acks::countDown);
        return acks.await(timeoutMs, TimeUnit.MILLISECONDS);
    }

    /** Ask all N replicas; wait for the first R answers; return the newest version. */
    Optional<String> get(String key, long timeoutMs) throws InterruptedException {
        BlockingQueue<Map.Entry<Long, String>> answers = new LinkedBlockingQueue<>();
        for (Replica rep : replicas) rep.read(key, pool).thenAccept(answers::add);
        Map.Entry<Long, String> newest = null;
        long deadline = System.currentTimeMillis() + timeoutMs;
        for (int i = 0; i < r; i++) {
            var a = answers.poll(Math.max(0, deadline - System.currentTimeMillis()), TimeUnit.MILLISECONDS);
            if (a == null) return Optional.empty();                      // quorum not reached in time
            if (newest == null || a.getKey() > newest.getKey()) newest = a;
        }
        return Optional.of(newest.getValue());
    }
}
```

Output with N = 3, W = 2, R = 2:

```
put v1 (W=2): true
put v2 (W=2): true
get   (R=2): {mug:2}
s2 down -> put v3 (W=2): true, get (R=2): {mug:3}
s1 and s2 down -> put v4 (W=2): false, get (R=2): FAILED
```

With one replica down, quorum operations still succeed; with two down, a **strict** quorum fails. Section 9.2 shows how a **sloppy** quorum keeps the store available.

## 7.5 Consistency models

```mermaid
flowchart LR
    STRONG["Strong consistency<br/>every read returns the latest write"] --> WEAK["Weak consistency<br/>later reads may miss the latest write"]
    WEAK --> EV["Eventual consistency<br/>(a form of weak)<br/>all replicas converge given time"]
```

| Model | Guarantee | Cost |
| --- | --- | --- |
| **Strong** | Clients never see out-of-date data | Replicas must agree before accepting new operations: can block, hurting availability |
| **Weak** | Reads may not see the latest value | Fast |
| **Eventual** | Given enough time without new writes, all replicas converge | Fast and available; conflicts must be resolved |

Dynamo and Cassandra use **eventual consistency**, which is the recommended model for this design. It lets concurrent writes create **conflicting versions**; the system (or client) reconciles them on read, which requires **versioning**.

> Cassandra exposes this as a per-request **consistency level**: `ONE`, `QUORUM`, `LOCAL_QUORUM`, `ALL`, etc. `QUORUM` reads plus `QUORUM` writes satisfy W + R > N.

### Key takeaways

- N replicas, W write acks, R read responses; W + R > N guarantees overlap.
- Small W or R is fast; larger values are consistent but wait for slower replicas.
- In our simulation W = R = 2 eliminated stale reads at roughly 15 ms p99.

---

# 8. Inconsistency Resolution: Versioning and Vector Clocks

Replication gives availability but allows replicas to diverge. **Versioning** treats every modification as a **new, immutable version** of the data.

## 8.1 How a conflict happens

```mermaid
sequenceDiagram
    participant A as Server 1
    participant N1 as Replica n1
    participant N2 as Replica n2
    participant B as Server 2
    A->>N1: get(name) → "john"
    B->>N2: get(name) → "john"
    Note over A,B: both start from the same original value
    A->>N1: put(name, "johnSanFrancisco") → version v1
    B->>N2: put(name, "johnNewYork") → version v2
    Note over N1,N2: v1 and v2 were written concurrently: conflict
```

The original value can be discarded (both updates were based on it), but there's **no obvious way to pick between v1 and v2**. We need a versioning scheme that can **detect** conflicts and help **reconcile** them.

## 8.2 Vector clocks

A **vector clock** is a set of `[server, counter]` pairs attached to a data item: `D([S1, v1], [S2, v2], …, [Sn, vn])`.

When data item D is written on server **Si**:
- if `[Si, vi]` exists, **increment** vi;
- otherwise, **add** `[Si, 1]`.

### Worked example (output of our `VectorClock` class)

```mermaid
flowchart TB
    D1["D1 ([Sx, 1])<br/>first write, handled by Sx"] --> D2["D2 ([Sx, 2])<br/>update of D1, again on Sx"]
    D2 --> D3["D3 ([Sx, 2], [Sy, 1])<br/>update of D2 handled by Sy"]
    D2 --> D4["D4 ([Sx, 2], [Sz, 1])<br/>update of D2 handled by Sz"]
    D3 --> CONF{"D3 vs D4:<br/>CONCURRENT"}
    D4 --> CONF
    CONF --> D5["D5 ([Sx, 3], [Sy, 1], [Sz, 1])<br/>client merges, write handled by Sx"]
```

| Step | Event | Vector clock |
| --- | --- | --- |
| 1 | Client writes D1, handled by Sx | `([Sx, 1])` |
| 2 | Client reads D1, updates to D2, Sx handles it | `([Sx, 2])`: overwrites D1 |
| 3 | Client reads D2, updates to D3, **Sy** handles it | `([Sx, 2], [Sy, 1])` |
| 4 | Another client reads D2, updates to D4, **Sz** handles it | `([Sx, 2], [Sz, 1])` |
| 5 | A client reads D3 and D4, sees a conflict, merges, Sx handles the write | `([Sx, 3], [Sy, 1], [Sz, 1])` |

Comparisons computed by the code:

```
D1 vs D2: BEFORE
D3 vs D4: CONCURRENT
D5 vs D3: AFTER, D5 vs D4: AFTER
```

## 8.3 Comparing vector clocks

| Relationship | Rule | Example (computed) |
| --- | --- | --- |
| X is an **ancestor** of Y (no conflict) | Every counter in Y ≥ the matching counter in X | `([s0,1],[s1,1])` vs `([s0,1],[s1,2])` → **BEFORE** |
| X and Y are **siblings** (conflict) | Each has some counter larger than the other's | `([s0,1],[s1,2])` vs `([s0,2],[s1,1])` → **CONCURRENT** |

```java
enum Order { BEFORE, AFTER, EQUAL, CONCURRENT }

final class VectorClock {
    final TreeMap<String, Integer> counters = new TreeMap<>();

    VectorClock increment(String node) {
        VectorClock v = copy(); v.counters.merge(node, 1, Integer::sum); return v;
    }

    VectorClock merge(VectorClock other) {                       // used after the client resolves a conflict
        VectorClock v = copy(); other.counters.forEach((k, x) -> v.counters.merge(k, x, Math::max)); return v;
    }

    Order compare(VectorClock other) {
        boolean less = false, greater = false;
        Set<String> nodes = new TreeSet<>(counters.keySet()); nodes.addAll(other.counters.keySet());
        for (String n : nodes) {
            int a = counters.getOrDefault(n, 0), b = other.counters.getOrDefault(n, 0);
            if (a < b) less = true;
            if (a > b) greater = true;
        }
        if (less && greater) return Order.CONCURRENT;
        if (less) return Order.BEFORE;
        if (greater) return Order.AFTER;
        return Order.EQUAL;
    }

    private VectorClock copy() { VectorClock v = new VectorClock(); v.counters.putAll(counters); return v; }
}
```

## 8.4 Reconciling siblings

```mermaid
sequenceDiagram
    participant C as Client
    participant KV as Key-value store
    C->>KV: get(cart:42)
    KV-->>C: two siblings: D3 {mug} and D4 {pen}, plus their clocks
    C->>C: merge business-wise: {mug, pen}
    C->>KV: put(cart:42, {mug, pen}, context = merged clock)
    KV->>KV: new version D5 supersedes D3 and D4
```

For a shopping cart, the natural merge is the **union** of items (Dynamo's famous trade-off: deleted items can occasionally reappear, but an "add to cart" is never lost).

## 8.5 Downsides of vector clocks

| Downside | Mitigation |
| --- | --- |
| Clients must implement conflict resolution logic | Provide merge helpers, or resolve on the server with rules |
| Clocks grow with every server that handles writes | Cap the length and drop the oldest pairs (loses some precision; the Dynamo paper reports this wasn't a problem in production) |

### Alternatives used in practice

| Approach | Used by | Trade-off |
| --- | --- | --- |
| Vector clocks / dotted version vectors | Dynamo (paper), Riak | Detect true conflicts; client merges |
| **Last-write-wins** (timestamps) | Cassandra | Simple; concurrent updates can silently lose data; needs synchronized clocks |
| CRDTs (conflict-free replicated data types) | Riak data types, Redis Enterprise active-active | Automatic merges for counters, sets, maps |

### Key takeaways

- Versioning makes every write a new immutable version.
- Vector clocks detect whether versions are ordered or concurrent.
- Concurrent versions are merged (often by the client); clocks are capped to limit growth.

---

# 9. Handling Failures

At scale, failures are **common**, not exceptional. We need to **detect** them and **resolve** them.

```mermaid
flowchart TB
    F["Failure handling"] --> DET["Detection<br/>gossip protocol"]
    F --> TEMP["Temporary failures<br/>sloppy quorum + hinted handoff"]
    F --> PERM["Permanent failures<br/>anti-entropy with Merkle trees"]
    F --> DC["Data center outage<br/>cross-DC replication"]
```

## 9.1 Failure detection

One node's opinion isn't enough to declare another node dead (the observer's own network might be broken). Typically **at least two independent sources** must agree.

### Option 1: all-to-all multicasting

```mermaid
flowchart LR
    S0["s0"] <--> S1["s1"]
    S0 <--> S2["s2"]
    S0 <--> S3["s3"]
    S1 <--> S2
    S1 <--> S3
    S2 <--> S3
```

Simple, but every node heartbeats every other node: **O(n²) messages**. Fine for 4 nodes, wasteful for 1,000.

### Option 2: gossip protocol (decentralized)

1. Each node keeps a **membership list**: member IDs and **heartbeat counters**.
2. Each node periodically **increments its own** heartbeat counter.
3. Each node periodically sends its list to a few **random** nodes, which pass information on.
4. Receivers update their lists with the latest counters.
5. If a member's heartbeat **hasn't increased** for a set period, it's considered **offline**.

#### Example membership list on node s0

| Member ID | Heartbeat counter | Last updated (local time) |
| --- | --- | --- |
| 0 | 10232 | 12:00:20 |
| 1 | 10224 | 12:00:19 |
| 2 | **9908** | **11:59:40** ← no progress for 40 s |
| 3 | 10230 | 12:00:20 |
| 4 | 10229 | 12:00:18 |

```mermaid
sequenceDiagram
    participant S0 as s0
    participant S3 as s3 (random peer)
    participant S4 as s4 (random peer)
    participant ALL as Other nodes
    Note over S0: s2's heartbeat stuck at 9908 for 40 s
    S0->>S3: gossip: my membership list (s2 suspicious)
    S0->>S4: gossip: my membership list
    S3->>S3: s2 also stale in my list: confirm
    S3->>ALL: gossip: s2 is down
    S4->>ALL: gossip: s2 is down
    Note over ALL: within a few rounds, every node marks s2 down
```

#### Measured: how fast gossip spreads (fanout 3, average of 20 runs)

| Nodes | Rounds until every node knows | log₂(n) |
| --- | --- | --- |
| 10 | 3.2 | 3.3 |
| 100 | 5.7 | 6.6 |
| 1,000 | 8.0 | 10.0 |
| 10,000 | 10.5 | 13.3 |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb, #9ca3af"
---
xychart-beta
    title "Gossip rounds grow logarithmically with cluster size"
    x-axis ["10", "100", "1,000", "10,000"]
    y-axis "rounds" 0 --> 14
    line [3.2, 5.7, 8.0, 10.5]
    line [3.3, 6.6, 10.0, 13.3]
```

> Blue: measured rounds. Grey: log₂(n). A 1,000× bigger cluster needs only about 3× more rounds.

Cassandra uses gossip plus a **phi accrual failure detector**, which outputs a suspicion level based on the history of heartbeat arrival times instead of a fixed timeout.

## 9.2 Handling temporary failures: sloppy quorum and hinted handoff

With a **strict quorum**, reads and writes can be blocked when replicas are down (as our coordinator showed). To stay available:

- **Sloppy quorum:** use the **first W healthy servers** for writes and the **first R healthy servers** for reads on the ring, ignoring offline servers.
- **Hinted handoff:** a stand-in server keeps the data with a **hint** naming the intended owner and hands it back when the owner recovers.

```mermaid
flowchart LR
    K(["cart:42"]) --> S1["s1 ✓"]
    S1 --> S2["s2 ✗ down"]
    S2 --> S3["s3 ✓"]
    S3 --> S4["s4: stand-in for s2,<br/>stores data + hint"]
```

### Demo output (N = 3, W = 2)

```
preference list for cart:42: [s1, s2, s3]
s2 goes down
s1 stores it; s4 stores it with a hint for s2; s3 stores it -> acks 3 (write succeeds)
s2 recovers
s4 hands off [cart:42] to s2 and deletes its hint
s2 now has: {cart:42={mug:2}}
```

```mermaid
sequenceDiagram
    participant CO as Coordinator
    participant S1 as s1
    participant S2 as s2 (down)
    participant S3 as s3
    participant S4 as s4 (next healthy node)
    CO->>S1: write cart:42
    CO->>S3: write cart:42
    CO->>S4: write cart:42 + hint "belongs to s2"
    S1-->>CO: ack
    S3-->>CO: ack
    S4-->>CO: ack
    Note over S2: s2 recovers
    S4->>S2: hinted handoff: cart:42
    S2-->>S4: stored
    S4->>S4: delete hint
```

## 9.3 Handling permanent failures: anti-entropy with Merkle trees

Hinted handoff covers **temporary** outages. If a replica is **permanently** lost or has drifted, an **anti-entropy** process compares replicas and updates them to the newest versions. Comparing every key would be far too expensive, so we compare **Merkle trees**.

A **Merkle tree** (hash tree) labels every leaf with the hash of a data block and every inner node with the hash of its children. Comparing two trees finds differences while transferring very little data.

### Building one: keys 1–12, four buckets

Replica B has a different value for key 8.

1. Divide the key space into **buckets**: [1–3], [4–6], [7–9], [10–12].
2. Hash each key's value.
3. Make one hash per bucket from its keys' hashes.
4. Build upward: each parent is the hash of its children, up to the root.

Real hashes (first 8 hex characters of MD5) from our run:

| Level | Replica A | Replica B |
| --- | --- | --- |
| Root | `0d4475a8` | `199649be` ← differs |
| Level 1 | `69b2a048`, `680d78db` | `69b2a048`, `83da29bc` ← right differs |
| Buckets | `d749b204`, `8aa2e60b`, `a5251061`, `4e0679f4` | `d749b204`, `8aa2e60b`, `4b193a1e`, `4e0679f4` ← bucket 3 differs |

```mermaid
flowchart TB
    ROOT["root<br/>A 0d4475a8 / B 199649be"] --> L["left<br/>69b2a048 = 69b2a048"]
    ROOT --> R["right<br/>A 680d78db / B 83da29bc"]
    L --> B1["bucket 1: keys 1-3<br/>d749b204 = d749b204"]
    L --> B2["bucket 2: keys 4-6<br/>8aa2e60b = 8aa2e60b"]
    R --> B3["bucket 3: keys 7-9<br/>A a5251061 / B 4b193a1e"]
    R --> B4["bucket 4: keys 10-12<br/>4e0679f4 = 4e0679f4"]
    classDef diff fill:#fecaca,stroke:#dc2626
    class ROOT,R,B3 diff
```

### Comparing two trees

```mermaid
flowchart TD
    A["Compare root hashes"] -->|"equal"| SAME["Replicas identical: done"]
    A -->|"different"| B["Compare children"]
    B --> C["Skip any subtree whose hash matches"]
    C --> D["Recurse into differing subtrees"]
    D --> E["Reach differing buckets:<br/>sync only those keys"]
```

Result: **bucket 3 (keys 7–9) is the only one to sync**, found with **5 hash comparisons**.

### At scale (measured)

| Setup | Result |
| --- | --- |
| 1,048,576 keys, 1,024 buckets, 3 divergent keys | Tree depth 10 |
| Hash comparisons needed | **55** |
| Keys transferred | 3,072 of 1,048,576 (**0.29%**) |

The data to synchronize is proportional to the **differences**, not the total data size. Real systems use large bucket counts; for example, about one million buckets for one billion keys means roughly 1,000 keys per bucket.

## 9.4 Handling a data center outage

Power cuts, network outages or natural disasters can take out a whole data center. Replicate data **across data centers** so users can still reach their data through the others.

```mermaid
flowchart LR
    U["Users"] --> DC1["Data center 1 ✗ offline"]
    U --> DC2["Data center 2 ✓"]
    U --> DC3["Data center 3 ✓"]
    DC2 <-->|"replication"| DC3
    DC1 -.->|"resync when back"| DC2
```

### Key takeaways

- Gossip detects failures without O(n²) heartbeats and spreads news in about log(n) rounds.
- Sloppy quorum + hinted handoff keep the store writable during temporary failures.
- Merkle trees repair permanent divergence by transferring only differing buckets; cross-DC replication survives data center loss.

---

# 10. System Architecture

```mermaid
flowchart TB
    C["Client"] -->|"get(key) / put(key, value)"| CO["Coordinator<br/>(any node can play this role)"]
    subgraph ring["Nodes on a consistent hash ring"]
        N0["n0"] --- N1["n1"]
        N1 --- N2["n2"]
        N2 --- N3["n3"]
        N3 --- N4["n4"]
        N4 --- N5["n5"]
        N5 --- N6["n6"]
        N6 --- N7["n7"]
        N7 --- N0
    end
    CO --> N1
    CO --> N2
    CO --> N3
```

| Feature | Detail |
| --- | --- |
| Simple API | `get(key)` and `put(key, value)` |
| Coordinator | A node acting as a proxy between the client and the replicas |
| Consistent hashing | Nodes and keys on a ring |
| Decentralized | Adding and removing nodes can be automatic |
| Replication | Each key stored on N nodes |
| No single point of failure | Every node has the same responsibilities |

## 10.1 What every node does

Because the design is decentralized, **each node performs every role**:

```mermaid
flowchart TB
    NODE["Each node"] --> API["Client API<br/>get, put"]
    NODE --> COORD["Coordination<br/>quorums, routing"]
    NODE --> FD["Failure detection<br/>gossip"]
    NODE --> CR["Conflict resolution<br/>vector clocks"]
    NODE --> REP["Replication<br/>hinted handoff"]
    NODE --> REPAIR["Failure repair<br/>anti-entropy, Merkle trees"]
    NODE --> STORE["Storage engine<br/>commit log, memtable, SSTables"]
```

### How a client reaches the coordinator

| Option | How |
| --- | --- |
| Load balancer | Any node becomes the coordinator, then forwards to the replicas |
| Partition-aware client | The client library knows the ring and contacts a replica directly (one hop less) |

---

# 11. The Write Path

Inside a node, writes follow an **LSM tree** design (log-structured merge tree), as in Cassandra.

```mermaid
flowchart LR
    W["Write request"] --> CL["1 Append to commit log<br/>(sequential disk write: durability)"]
    CL --> MT["2 Insert into memtable<br/>(sorted in-memory table)"]
    MT -->|"3 full: flush"| SST["SSTable on disk<br/>(sorted, immutable)"]
```

1. **Commit log:** the write is appended to a log file first, so it survives a crash.
2. **Memory cache (memtable):** the data is stored in a sorted in-memory structure.
3. **Flush:** when the memtable reaches a threshold, it's written to disk as an **SSTable** (Sorted String Table: a sorted list of key-value pairs), and the commit log segment can be dropped.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant N as Node
    participant LOG as Commit log (disk)
    participant MEM as Memtable (RAM)
    participant SST as SSTables (disk)
    C->>N: put(cart:42, v)
    N->>LOG: append "cart:42 → v"
    N->>MEM: insert, keep sorted
    N-->>C: ack
    Note over MEM: memtable reaches its limit
    MEM->>SST: flush as a new sorted SSTable
    N->>LOG: discard flushed log segment
```

### Why this design is fast

| Choice | Benefit |
| --- | --- |
| Append-only commit log | Sequential disk writes, no seeks (latency numbers: disk seeks are slow) |
| Memtable in RAM | Writes complete at memory speed |
| Immutable SSTables | No in-place updates; easy to cache, replicate and compact |

### Compaction

Over time, many SSTables accumulate, and the same key may appear in several. **Compaction** merges SSTables, keeps only the newest version of each key and drops deleted keys (**tombstones**).

```mermaid
flowchart LR
    A["SSTable 1<br/>k5=v5, k6=v6"] --> M["Compaction:<br/>merge, newest wins,<br/>drop tombstones"]
    B["SSTable 2<br/>k5=v5-updated, k6=deleted"] --> M
    M --> C["New SSTable<br/>k5=v5-updated (k6 gone)"]
```

### Storage engine in code (tested)

```java
final class LsmStore {
    private TreeMap<String, String> memtable = new TreeMap<>();
    private final List<SSTable> sstables = new ArrayList<>();          // oldest first
    private final Path commitLog;
    private final int memtableLimit;

    void put(String key, String value) throws IOException {
        Files.writeString(commitLog, key + "\t" + value + "\n",
                StandardOpenOption.CREATE, StandardOpenOption.APPEND);   // 1 commit log
        memtable.put(key, value);                                        // 2 memtable
        if (memtable.size() >= memtableLimit) flush();                   // 3 flush to SSTable
    }

    void delete(String key) throws IOException { put(key, TOMBSTONE); }  // deletes are writes too

    void flush() throws IOException {
        sstables.add(new SSTable(nextFile(), memtable));                 // sorted file + sparse index + Bloom filter
        memtable = new TreeMap<>();
        Files.deleteIfExists(commitLog);                                 // data is durable in the SSTable now
    }
}
```

Crash-recovery test: 502 writes were only in the commit log and memtable when the process "crashed". On restart, **replaying the commit log restored all 502**, including an update (`k5 = v5-updated`) and a delete (`k6` returned null). After flush and compaction, the store had 1 SSTable with the same results.

### Key takeaways

- Write = append to commit log → insert into memtable → flush to SSTable when full.
- Sequential writes and in-memory buffering make writes fast; the log makes them durable.
- Compaction merges SSTables and removes overwritten and deleted data.

---

# 12. The Read Path and Bloom Filters

## 12.1 Read path

```mermaid
flowchart TD
    R["Read request: get(key)"] --> M{"In memtable?"}
    M -->|"yes"| RET["Return value"]
    M -->|"no"| BF["Check Bloom filters<br/>of SSTables, newest first"]
    BF --> CAND["SSTables that might<br/>contain the key"]
    CAND --> READ["Read those SSTables<br/>(sparse index → seek → scan)"]
    READ --> RES["Newest version found"]
    RES --> RET
```

1. Check the **memtable**; if the key is there, return it.
2. Otherwise check each SSTable's **Bloom filter** to find which SSTables **might** contain the key.
3. Read only those SSTables (newest first).
4. Return the result to the client.

## 12.2 Bloom filters

A **Bloom filter** is a compact bit array that answers "is this key in the set?" with **"definitely not"** or **"probably yes"**. False positives are possible; false negatives are not.

```mermaid
flowchart LR
    K["key: cart:42"] --> H1["hash 1 → bit 3"]
    K --> H2["hash 2 → bit 11"]
    K --> H3["hash 3 → bit 17"]
    H1 --> BITS["bit array:<br/>all k bits set → maybe present<br/>any bit 0 → definitely absent"]
    H2 --> BITS
    H3 --> BITS
```

| Parameter | Effect |
| --- | --- |
| m (bits) | More bits → fewer false positives |
| k (hash functions) | Optimal k ≈ (m/n) × ln 2 |
| False-positive rate | ≈ (1 − e^(−kn/m))^k |

### Measured: false-positive rate (10,000 keys, 100,000 lookups of absent keys)

| Bits per key | k | Measured | Theory | Filter size |
| --- | --- | --- | --- | --- |
| 5 | 3 | 9.14% | 9.18% | 6,250 bytes |
| 10 | 7 | **0.82%** | 0.82% | 12,500 bytes |
| 15 | 10 | 0.08% | 0.07% | 18,750 bytes |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Bloom filter false positives vs bits per key (%)"
    x-axis ["5 bits/key", "10 bits/key", "15 bits/key"]
    y-axis "false-positive rate %" 0 --> 10
    bar [9.14, 0.82, 0.08]
```

About **10 bits per key** gives ~1% false positives: tiny compared with the data it protects.

## 12.3 Measured: Bloom filters in the read path

Our storage engine with 10,000 keys spread over **10 SSTables** (memtable limit 1,000, random insert order):

| Lookups | Without Bloom filters | With Bloom filters |
| --- | --- | --- |
| 1,000 existing keys: SSTable files read | 5,544 | **1,039** |
| 1,000 missing keys: SSTable files read | 10,000 | **96** |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#dc2626"
---
xychart-beta
    title "SSTable reads for 1,000 lookups of missing keys"
    x-axis ["Without Bloom filters", "With Bloom filters"]
    y-axis "SSTable reads" 0 --> 10500
    bar [10000, 96]
```

Without filters, a missing key forces a read of **every** SSTable. With them, almost all reads are skipped (the remaining 96 are false positives, ~1% as predicted).

## 12.4 Read repair (bonus)

When a coordinator reads from R replicas and sees **different versions**, it returns the newest and writes it back to the stale replicas. This fixes divergence opportunistically during normal reads, complementing Merkle-tree anti-entropy.

```mermaid
sequenceDiagram
    participant CO as Coordinator
    participant A as Replica A (v5)
    participant B as Replica B (v4, stale)
    CO->>A: read
    CO->>B: read
    A-->>CO: v5
    B-->>CO: v4
    CO-->>CO: return v5 to the client
    CO->>B: repair: write v5
```

### Key takeaways

- Read: memtable first, then Bloom filters, then only the SSTables that may contain the key.
- Bloom filters answer "definitely not" cheaply; 10 bits per key give ~1% false positives.
- In our engine, Bloom filters cut SSTable reads for missing keys from 10,000 to 96.

---

# 13. Summary: Goals and Techniques

| Goal / problem | Technique |
| --- | --- |
| Store big data | Consistent hashing to spread load across servers |
| Highly available reads | Data replication; multiple data centers |
| Highly available writes | Versioning and conflict resolution with vector clocks |
| Partition the data set | Consistent hashing |
| Incremental scalability | Consistent hashing |
| Heterogeneous servers | Consistent hashing (virtual nodes per capacity) |
| Tunable consistency | Quorum consensus (N, W, R) |
| Handle temporary failures | Sloppy quorum and hinted handoff |
| Handle permanent failures | Anti-entropy with Merkle trees |
| Handle data center outages | Cross-data center replication |
| Fast writes | Commit log + memtable + SSTables (LSM) |
| Fast reads of absent keys | Bloom filters |

```mermaid
flowchart LR
    subgraph cluster["Cluster level"]
        CH["Consistent hashing"] --> REP["Replication N"]
        REP --> Q["Quorum N, W, R"]
        Q --> VC["Vector clocks"]
        VC --> FAIL["Gossip, hinted handoff,<br/>Merkle trees"]
    end
    subgraph node["Node level"]
        LOG["Commit log"] --> MEM["Memtable"] --> SST["SSTables + Bloom filters"]
    end
    cluster --> node
```

---

# 14. Real-World Systems

| System | What it takes from this design | Notable differences |
| --- | --- | --- |
| **Amazon Dynamo** (2007 paper) | Consistent hashing, vnodes, N/W/R quorums, vector clocks, sloppy quorum, hinted handoff, Merkle trees, gossip | The blueprint of this chapter; built for Amazon's shopping cart |
| **Amazon DynamoDB** | Partitioning and replication across availability zones | A different system from the paper: each partition has a leader elected with Multi-Paxos, offers strongly or eventually consistent reads, and doesn't expose vector clocks to clients (USENIX ATC 2022 paper) |
| **Apache Cassandra** | Ring with tokens, gossip, tunable consistency levels, hinted handoff, Merkle-tree repair, commit log + memtable + SSTables, Bloom filters | Conflicts resolved by **last-write-wins** timestamps, not vector clocks |
| **Riak** | Dynamo-style ring, sloppy quorum, hinted handoff | Dotted version vectors and CRDT data types |
| **Google Bigtable / HBase** | SSTables, memtables, commit logs (the storage engine ideas) | Range-partitioned and CP: a master assigns tablets; uses a lock service (Chubby / ZooKeeper) |
| **RocksDB / LevelDB** | LSM storage engine for a single node | Embedded libraries used inside many databases |
| **Redis / Memcached** | Key-value API, in-memory speed | Primarily single-node or primary-replica; Redis Cluster uses hash slots |

```mermaid
flowchart LR
    DYN["Dynamo paper 2007<br/>ring, quorums,<br/>vector clocks, gossip"] --> CAS["Cassandra<br/>+ Bigtable-style storage"]
    BT["Bigtable paper 2006<br/>SSTable, memtable,<br/>commit log"] --> CAS
    BT --> HB["HBase"]
    BT --> LDB["LevelDB → RocksDB"]
    DYN --> RIAK["Riak"]
```

---

# 15. Mock Interview Walkthrough

```mermaid
gantt
    title Key-value store interview, 45 minutes
    dateFormat HH:mm
    axisFormat %H:%M
    section Step 1
    Scope - API, pair size, big data, HA, tunable consistency : 00:00, 5m
    section Step 2
    Single server, then distributed and CAP choice             : 00:05, 6m
    Partition and replication on the ring                      : 00:11, 5m
    section Step 3
    Quorum N W R and consistency models                        : 00:16, 6m
    Vector clocks and conflict resolution                      : 00:22, 6m
    Failures - gossip, hinted handoff, Merkle trees            : 00:28, 7m
    Write path and read path                                   : 00:35, 6m
    section Step 4
    Summary table, trade-offs, improvements                    : 00:41, 4m
```

### Talking track (condensed)

| Phase | What to say |
| --- | --- |
| Scope | "`get`/`put`, pairs under 10 KB, big data, highly available and scalable with automatic scaling, tunable consistency, low latency." |
| CAP | "Partitions happen, so CP or AP. For carts and sessions I'd choose AP with eventual consistency and tunable quorums." |
| Partition + replication | "Consistent hashing with virtual nodes; each key replicated on the next N=3 distinct servers clockwise, across zones." |
| Quorum | "N=3, W=2, R=2 for strong-enough reads; W+R>N guarantees overlap. Lower values for latency-critical, staleness-tolerant data." |
| Conflicts | "Vector clocks detect concurrent versions; the client merges, e.g. a union of cart items." |
| Failures | "Gossip for detection, sloppy quorum and hinted handoff for temporary failures, Merkle-tree anti-entropy for permanent ones, replication across data centers." |
| Storage | "Writes: commit log, memtable, flush to SSTables, with compaction. Reads: memtable, Bloom filters, SSTables." |
| Wrap up | "Trade-offs: eventual consistency complexity, client merges, compaction overhead. Improvements: read repair, LWW or CRDTs instead of client merges, monitoring of repair and hint backlogs." |

---

# 16. Interview Questions and Answers

**Q1. What is a key-value store and what operations does it support?**
A: A non-relational database storing unique keys with opaque values. The core API is `put(key, value)` and `get(key)`.

**Q2. Why not keep everything in one server's hash table?**
A: Memory and disk capacity run out, and one server is a single point of failure. Compression and keeping only hot data in memory help, but big data needs a distributed store.

**Q3. Explain the CAP theorem in the context of a key-value store.**
A: A distributed store can't guarantee consistency, availability and partition tolerance simultaneously. Since partitions are inevitable, during a partition you either refuse requests to stay consistent (CP, e.g. banking) or keep serving possibly stale data (AP, e.g. shopping carts).

**Q4. Why can't a CA system exist in practice?**
A: Real networks partition. A system that can't tolerate partitions can't stay up across networked nodes, so partition tolerance isn't optional.

**Q5. How is data partitioned?**
A: With consistent hashing: servers (as virtual nodes) and keys are hashed onto a ring; a key belongs to the first server clockwise. This spreads data evenly and moves few keys when servers change.

**Q6. How are replicas chosen?**
A: Walk clockwise from the key's position and pick the first N distinct physical servers (skipping extra vnodes of servers already chosen), ideally across racks, zones or data centers.

**Q7. What do N, W and R mean?**
A: N is the number of replicas, W the number of acknowledgments a write needs, and R the number of responses a read needs before succeeding.

**Q8. Why does W + R > N give strong consistency?**
A: The write set and read set must overlap in at least one replica, so every read includes a replica that has the latest write.

**Q9. Does W = 1 mean data is written to only one node?**
A: No. The coordinator sends the write to all N replicas but reports success after the first acknowledgment.

**Q10. How would you configure N, W, R for fast reads? Fast writes? Strong consistency?**
A: Fast reads: R = 1, W = N. Fast writes: W = 1, R = N. Strong consistency: W + R > N, typically N = 3, W = R = 2.

**Q11. What are strong, weak and eventual consistency?**
A: Strong: every read sees the latest write. Weak: reads may miss recent writes. Eventual: a form of weak consistency where all replicas converge if updates stop.

**Q12. What is a vector clock?**
A: A list of [server, counter] pairs attached to each version. A write handled by server S increments S's counter (or adds [S, 1]). Comparing clocks tells whether one version descends from another or whether they're concurrent.

**Q13. How do you detect a conflict with vector clocks?**
A: Version X is an ancestor of Y if every counter in Y is ≥ the matching counter in X. If each version has at least one counter greater than the other's, they're concurrent siblings: a conflict.

**Q14. What are the downsides of vector clocks?**
A: Clients must implement conflict resolution, and clocks grow as more servers handle writes. Growth is limited by truncating the oldest entries, at some loss of precision.

**Q15. How does Cassandra resolve conflicts differently?**
A: Last-write-wins based on per-cell timestamps. It's simpler but can silently drop one of two concurrent updates and depends on synchronized clocks.

**Q16. How does the gossip protocol detect failures?**
A: Each node keeps a membership list with heartbeat counters, increments its own counter, and periodically sends its list to random peers. A member whose counter hasn't increased for a set time is marked down, and that information spreads to all nodes in about log(n) rounds.

**Q17. Why not have every node heartbeat every other node?**
A: All-to-all multicasting needs O(n²) messages, which doesn't scale to large clusters.

**Q18. What are sloppy quorum and hinted handoff?**
A: Sloppy quorum uses the first W (or R) healthy nodes on the ring instead of insisting on the exact preference list. If a replica is down, a stand-in stores the data with a hint and hands it back when the owner recovers (hinted handoff).

**Q19. How are permanent failures and divergence repaired?**
A: With anti-entropy: replicas build Merkle trees over key ranges and compare them top-down, syncing only the buckets whose hashes differ. Transfer is proportional to the differences, not the data size.

**Q20. How does a Merkle tree comparison work?**
A: Compare root hashes; if equal, the replicas match. Otherwise compare children and recurse only into subtrees whose hashes differ until you reach the differing buckets.

**Q21. How do you survive a data center outage?**
A: Replicate data across multiple data centers so clients can be served from the remaining ones.

**Q22. Describe the write path.**
A: Append the write to the commit log for durability, insert it into the in-memory memtable, and when the memtable is full, flush it to disk as a sorted, immutable SSTable. Compaction later merges SSTables.

**Q23. Describe the read path.**
A: Check the memtable; if absent, use each SSTable's Bloom filter to skip those that definitely don't contain the key, read the remaining candidates newest first, and return the newest version.

**Q24. What is a Bloom filter and why is it useful here?**
A: A compact probabilistic set that answers "definitely not present" or "maybe present". It lets the read path skip SSTables that don't contain a key; about 10 bits per key give ~1% false positives.

**Q25. What is an SSTable?**
A: A Sorted String Table: an immutable file of key-value pairs sorted by key, usually with an index and a Bloom filter, enabling efficient lookups and merges.

**Q26. Why is there no single point of failure in this design?**
A: The system is decentralized: every node has the same responsibilities (coordination, storage, failure detection, repair), and data is replicated on multiple nodes.

**Q27. What is read repair?**
A: When a read sees replicas with different versions, the coordinator returns the newest and writes it back to the stale replicas, healing divergence during normal operation.

---

# 17. Cheat Sheet

## The design in one picture

```mermaid
flowchart TB
    C["Client: get / put"] --> CO["Coordinator node"]
    CO -->|"consistent hashing:<br/>preference list of N nodes"| REPS["N replicas<br/>(W acks for writes,<br/>R answers for reads)"]
    REPS --> NODE["Each node:<br/>commit log → memtable → SSTables<br/>+ Bloom filters + compaction"]
    REPS -.-> GOS["Gossip: failure detection"]
    REPS -.-> HH["Sloppy quorum + hinted handoff"]
    REPS -.-> MK["Merkle-tree anti-entropy"]
    REPS -.-> VCK["Vector clocks: conflict detection"]
```

## Key numbers (from our runs)

| Item | Value |
| --- | --- |
| Stale reads, W = 1, R = 1 (N = 3) | 51.55% |
| Stale reads, W = 2, R = 2 | 0% (p99 ≈ 15 ms in the model) |
| Merkle tree: 1M keys, 3 divergent | 55 comparisons, 0.29% of keys transferred |
| Gossip: 10,000 nodes | ~10.5 rounds |
| Bloom filter, 10 bits/key | 0.82% false positives |
| Missing-key SSTable reads, 10 SSTables | 10,000 → 96 with Bloom filters |

## Formulas

```
Strong consistency:         W + R > N
Typical:                    N = 3, W = 2, R = 2
Fast reads:                 R = 1, W = N
Fast writes:                W = 1, R = N
Bloom false positives:      ≈ (1 − e^(−kn/m))^k,   optimal k ≈ (m/n) ln 2
```

## Checklist

- [ ] Scope: API, pair size, big data, HA, scaling, tunable consistency, latency
- [ ] Single server → distributed; CAP choice (AP for carts, CP for balances)
- [ ] Partition: consistent hashing + virtual nodes
- [ ] Replication: N distinct servers clockwise, across data centers
- [ ] Quorum N/W/R; W + R > N; consistency models
- [ ] Vector clocks: increment rule, ancestor vs sibling, downsides
- [ ] Failures: gossip, sloppy quorum + hinted handoff, Merkle trees, cross-DC
- [ ] Architecture: coordinator, decentralized, no single point of failure
- [ ] Write path: commit log → memtable → SSTable (+ compaction)
- [ ] Read path: memtable → Bloom filters → SSTables (+ read repair)

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 6
- DeCandia et al., "Dynamo: Amazon's Highly Available Key-value Store" (SOSP 2007)
- Chang et al., "Bigtable: A Distributed Storage System for Structured Data" (OSDI 2006)
- Lakshman and Malik, "Cassandra: A Decentralized Structured Storage System" (2009)
- Elhemali et al., "Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service" (USENIX ATC 2022)
- Apache Cassandra documentation: architecture, consistency levels, hinted handoff, repair
- Ilya Grigorik, "SSTable and Log Structured Storage: LevelDB"
- Bloom filter and Merkle tree entries on Wikipedia

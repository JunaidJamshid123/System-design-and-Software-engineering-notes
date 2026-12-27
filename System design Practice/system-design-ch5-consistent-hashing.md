# Design Consistent Hashing

### A complete guide to Chapter 5 of *System Design Interview*: the rehashing problem, the hash ring, virtual nodes, finding affected keys, implementation, replication, alternatives and interview questions

> **What this covers:** why `hash(key) % N` breaks when servers come and go, how consistent hashing fixes it with a **hash ring**, how servers and keys are placed and looked up, what happens when servers are **added or removed**, the two weaknesses of the basic approach, **virtual nodes**, how to find the keys that must move, a working Java implementation, replication on the ring, real-world systems, alternative algorithms and interview questions.
>
> **Verified examples:** all walkthrough positions, tables and statistics in this guide were computed by running the Java code in Part 9 (1 million keys for the experiments).
>
> **Diagram convention:** the ring diagrams use pie charts. Each slice is an **arc of the ring**, drawn clockwise from 12 o'clock, and labeled with the server that owns it.

---

## Table of contents

| Part | Topic |
| --- | --- |
| 0 | Why we need it: distributing data across servers |
| 1 | The rehashing problem |
| 2 | Consistent hashing: the idea |
| 3 | Hash space, hash ring, placing servers and keys, lookup |
| 4 | Adding and removing servers |
| 5 | Two issues with the basic approach |
| 6 | Virtual nodes |
| 7 | Finding affected keys and rebalancing |
| 8 | Replication on the ring |
| 9 | Implementation in Java (with experiments) |
| 10 | Benefits, hotspots and real-world systems |
| 11 | Alternatives: rendezvous, jump hash, Maglev, bounded loads, hash slots |
| 12 | How to explain it in an interview |
| 13 | Interview questions and answers |
| 14 | Cheat sheet |

---

# 0. Why We Need It

Horizontal scaling means spreading **requests and data** over many servers. Every client needs a fast, deterministic answer to one question:

> **Given a key, which server holds it?**

```mermaid
flowchart LR
    K["key: user:alice"] --> F{"Mapping function"}
    F --> S0["Server 0"]
    F --> S1["Server 1"]
    F --> S2["Server 2"]
    F --> S3["Server 3"]
```

| Where this question appears | Example |
| --- | --- |
| Distributed cache | Which Memcached/Redis node caches `product:mug`? |
| Sharded database | Which shard stores customer 42's orders? |
| Key-value store | Which nodes replicate key `cart:42`? (Chapter 6) |
| Load balancing | Which backend should handle this user's connection? |
| CDN | Which edge server caches this file? |

A good mapping function should:

| Property | Why |
| --- | --- |
| Spread keys **evenly** | No server overloaded |
| Be **deterministic** | Every client computes the same answer without coordination |
| Move **few keys** when servers change | Scaling and failures don't trigger mass data movement or cache misses |
| Be **fast** | Runs on every request |

The obvious solution satisfies the first three properties only while the server count stays fixed.

---

# 1. The Rehashing Problem

## 1.1 Modulo hashing

```
serverIndex = hash(key) % N        (N = number of servers)
```

```mermaid
flowchart LR
    K["key"] --> H["hash(key)<br/>e.g. MD5 → 64-bit number"] --> M["% N"] --> IDX["server index 0..N-1"]
```

### Example: 4 servers, 8 keys (computed with MD5)

| Key | hash % 4 → server |
| --- | --- |
| `user:alice` | 3 |
| `user:bob` | 1 |
| `cart:42` | 0 |
| `product:mug` | 2 |
| `order:981` | 0 |
| `session:7f3a` | 1 |
| `product:pen` | 3 |
| `user:carol` | 3 |

```mermaid
flowchart TB
    subgraph s0["Server 0"]
        k1["cart:42"]
        k2["order:981"]
    end
    subgraph s1["Server 1"]
        k3["user:bob"]
        k4["session:7f3a"]
    end
    subgraph s2["Server 2"]
        k5["product:mug"]
    end
    subgraph s3["Server 3"]
        k6["user:alice"]
        k7["product:pen"]
        k8["user:carol"]
    end
```

This works well **while N is fixed** and keys are evenly spread.

## 1.2 What happens when a server goes offline

Server 1 fails, so N becomes 3. The hash values don't change, but **`% 3` gives different indexes**:

| Key | % 4 (before) | % 3 (after) | Moved? |
| --- | --- | --- | --- |
| `user:alice` | 3 | 1 | **yes** |
| `user:bob` | 1 | 2 | **yes** |
| `cart:42` | 0 | 1 | **yes** |
| `product:mug` | 2 | 1 | **yes** |
| `order:981` | 0 | 2 | **yes** |
| `session:7f3a` | 1 | 0 | **yes** |
| `product:pen` | 3 | 1 | **yes** |
| `user:carol` | 3 | 1 | **yes** |

In this small sample **all 8 keys** land on a different server, not only the two that lived on the failed server.

```mermaid
flowchart LR
    subgraph before["Before: % 4"]
        B0["S0: cart:42, order:981"]
        B1["S1: user:bob, session:7f3a"]
        B2["S2: product:mug"]
        B3["S3: user:alice, product:pen, user:carol"]
    end
    subgraph after["After S1 fails: % 3"]
        A0["S0: session:7f3a"]
        A1["S1: user:alice, cart:42, product:mug,<br/>product:pen, user:carol"]
        A2["S2: user:bob, order:981"]
    end
    before -->|"every key moved"| after
```

## 1.3 Why that hurts: a cache-miss storm

```mermaid
sequenceDiagram
    participant C as Cache clients
    participant S as Cache servers
    participant DB as Database
    Note over S: server 1 fails, N goes from 4 to 3
    C->>S: get user:alice (now looks on server 1, was on server 3)
    S-->>C: miss
    C->>DB: load user:alice
    C->>S: get cart:42 (now server 1, was server 0)
    S-->>C: miss
    C->>DB: load cart:42
    Note over C,DB: most keys miss at once: database overload
```

Most clients now ask the **wrong server**: the data still exists on the old server, but nobody looks there. The resulting flood of misses can overload the database.

## 1.4 Measured at scale (1 million keys)

| Change | Modulo hashing moves | Consistent hashing moves | Ideal |
| --- | --- | --- | --- |
| 4 → 3 servers | **75.0%** | 23.8% | 25.0% |
| 4 → 5 servers | **80.0%** | 18.2% | 20.0% |
| 10 → 9 servers | **90.0%** | 9.5% | 10.0% |
| 10 → 11 servers | **90.9%** | 10.2% | 9.1% |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#dc2626, #2563eb"
---
xychart-beta
    title "Percent of keys that move when one server changes (1M keys)"
    x-axis ["4 to 3", "4 to 5", "10 to 9", "10 to 11"]
    y-axis "% of keys moved" 0 --> 100
    bar [75, 80, 90, 90.9]
    bar [23.8, 18.2, 9.5, 10.2]
```

> Red bars: modulo hashing. Blue bars, drawn in front of the red: consistent hashing with virtual nodes. The red visible above each blue bar is the extra data movement modulo hashing causes.

With modulo hashing, the moved fraction is about **N/(N+1)** and **gets worse as the cluster grows**. Consistent hashing moves about **1/N**: only the keys that must move.

### Key takeaways

- `hash(key) % N` balances well only while N is fixed.
- Changing N remaps most keys (75–91% in our runs), not just the affected server's keys.
- For caches this means a storm of misses; for databases, mass data movement.

---

# 2. Consistent Hashing: The Idea

**Consistent hashing** is a hashing scheme in which resizing the set of slots (servers) remaps only about **k/n** keys on average (k = number of keys, n = number of slots). In a traditional hash table, changing the number of slots remaps nearly every key.

It was introduced by **Karger et al. at MIT (1997)**, originally to spread web caching load.

```mermaid
flowchart LR
    subgraph modulo["Modulo hashing"]
        M1["Server position depends on N"] --> M2["N changes → almost every key moves"]
    end
    subgraph consistent["Consistent hashing"]
        C1["Servers and keys placed on a fixed ring,<br/>independent of N"] --> C2["N changes → only keys next to<br/>the changed server move"]
    end
```

The trick: **hash servers and keys into the same fixed space**, and assign each key to the nearest server in one direction. Adding or removing a server only changes ownership of the neighboring section.

---

# 3. Hash Space, Hash Ring, Servers, Keys and Lookup

## 3.1 Hash space

A hash function maps inputs to a fixed range of numbers. For **SHA-1**, the range is **0 to 2¹⁶⁰ − 1**. Implementations often use a 32-bit or 64-bit range (e.g. the first 8 bytes of MD5, or MurmurHash3).

```mermaid
flowchart LR
    X0["x0 = 0"] --> X1["x1"] --> X2["x2"] --> DOTS["..."] --> XN["xn = 2^160 − 1"]
```

## 3.2 Hash ring

Join the two ends and the linear space becomes a **ring**: after the largest value comes 0 again.

```mermaid
flowchart LR
    A["0"] --> B["2^158"] --> C["2^159"] --> D["2^159 + 2^158"] --> E["2^160 − 1"]
    E -->|"wraps around"| A
```

For readability, this guide's walkthrough uses a ring measured in **degrees: 0° to 359°** (position = hash % 360). Real systems use the full 32/64/160-bit space, but the logic is identical.

## 3.3 Placing servers on the ring

Hash each server's **IP address or name** with the same function.

| Server | Name hashed | Position |
| --- | --- | --- |
| s0 | `10.0.0.9` | **66°** |
| s1 | `10.0.0.1` | **135°** |
| s2 | `10.0.0.12` | **222°** |
| s3 | `10.0.0.13` | **302°** |

## 3.4 Placing keys on the ring

Keys are hashed with the **same function**, and there is **no modulo by N**.

| Key | Position |
| --- | --- |
| `user:bob` | 41° |
| `product:pen` | 79° |
| `cart:42` | 100° |
| `product:mug` | 178° |
| `user:carol` | 187° |
| `session:7f3a` | 249° |
| `user:alice` | 259° |
| `order:981` | 320° |

## 3.5 Server lookup: go clockwise

**A key belongs to the first server found by moving clockwise from the key's position.** If you pass the top of the ring (359° → 0°), keep going.

```mermaid
flowchart LR
    K1(["user:bob 41°"]) --> S0["s0 66°"]
    S0 --> K2(["product:pen 79°"]) --> K3(["cart:42 100°"]) --> S1["s1 135°"]
    S1 --> K4(["product:mug 178°"]) --> K5(["user:carol 187°"]) --> S2["s2 222°"]
    S2 --> K6(["session:7f3a 249°"]) --> K7(["user:alice 259°"]) --> S3["s3 302°"]
    S3 --> K8(["order:981 320°"])
    K8 -->|"wrap past 359° to 0°"| K1
```

> The ring drawn as a line: rounded boxes are keys, square boxes are servers. Each key belongs to the next square box to its right; `order:981` wraps around to s0.

| Key | Position | Owner |
| --- | --- | --- |
| `user:bob` | 41° | s0 |
| `product:pen` | 79° | s1 |
| `cart:42` | 100° | s1 |
| `product:mug` | 178° | s2 |
| `user:carol` | 187° | s2 |
| `session:7f3a` | 249° | s3 |
| `user:alice` | 259° | s3 |
| `order:981` | 320° | s0 (wrapped around) |

### The ring as arcs

Each server owns the **arc ending at its position** (from the previous server, exclusive, to itself, inclusive). In this chart, 12 o'clock is **302°** (server s3).

```mermaid
pie showData
    title Arcs owned on the ring (degrees, clockwise from s3 at 302°)
    "s0 owns 302° to 66°" : 124
    "s1 owns 66° to 135°" : 69
    "s2 owns 135° to 222°" : 87
    "s3 owns 222° to 302°" : 80
```

A **partition** is the hash space between two adjacent servers. Here the partitions differ in size (124° vs 69°), which matters in Part 5.

### Key takeaways

- Servers and keys are hashed into the same ring; no modulo by N.
- A key belongs to the first server clockwise from it, wrapping around at the top.
- Each server owns the arc between its predecessor and itself.

---

# 4. Adding and Removing Servers

## 4.1 Adding a server

Add **s4** (`10.0.0.11`) at **185°**, between s1 (135°) and s2 (222°).

```mermaid
flowchart LR
    S1["s1 135°"] --> K4(["product:mug 178°"]) --> S4["NEW s4 185°"] --> K5(["user:carol 187°"]) --> S2["s2 222°"]
```

| Key | Before | After |
| --- | --- | --- |
| `product:mug` (178°) | s2 | **s4** |
| every other key | unchanged | unchanged |

Only keys in the arc **(135°, 185°]**, between s4's predecessor and s4, move, and they move **from s2 to s4**. Here that's one key out of eight.

```mermaid
pie showData
    title After adding s4 at 185° (degrees, from 302°)
    "s0 owns 302° to 66°" : 124
    "s1 owns 66° to 135°" : 69
    "s4 owns 135° to 185° (new)" : 50
    "s2 owns 185° to 222°" : 37
    "s3 owns 222° to 302°" : 80
```

## 4.2 Removing a server

Back to the original four servers. Now **s1 (135°) goes offline**.

```mermaid
flowchart LR
    S0["s0 66°"] --> K2(["product:pen 79°"]) --> K3(["cart:42 100°"]) --> X["s1 135° removed"] --> K4(["product:mug 178°"]) --> S2["s2 222°"]
```

| Key | Before | After |
| --- | --- | --- |
| `product:pen` (79°) | s1 | **s2** |
| `cart:42` (100°) | s1 | **s2** |
| every other key | unchanged | unchanged |

Only s1's keys move, to the **next server clockwise** (s2).

```mermaid
pie showData
    title After removing s1 (degrees, from 302°)
    "s0 owns 302° to 66°" : 124
    "s2 owns 66° to 222° (absorbed s1's arc)" : 156
    "s3 owns 222° to 302°" : 80
```

## 4.3 Side by side

```mermaid
flowchart TB
    subgraph add["Add a server"]
        A1["New server takes part of its<br/>clockwise successor's arc"] --> A2["Only keys in that part move"]
    end
    subgraph rem["Remove a server"]
        R1["Removed server's whole arc goes<br/>to its clockwise successor"] --> R2["Only the removed server's keys move"]
    end
```

### Key takeaways

- Adding a server moves only keys between its predecessor and itself, taken from its successor.
- Removing a server moves only its own keys, to its successor.
- All other keys stay put: no cache-miss storm.

---

# 5. Two Issues with the Basic Approach

The basic algorithm (Karger et al.):
1. Map servers and keys onto the ring with a uniformly distributed hash function.
2. A key belongs to the first server clockwise from it.

It has two problems.

## 5.1 Issue 1: partitions can't stay equal in size

Servers land wherever the hash puts them, and adding or removing servers changes arc sizes. After removing s1 above, **s2's arc (156°) is more than twice s3's (80°)**.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Arc size per server after removing s1 (degrees)"
    x-axis ["s0", "s2", "s3"]
    y-axis "degrees of the ring" 0 --> 180
    bar [124, 156, 80]
```

## 5.2 Issue 2: keys can be distributed unevenly

If server positions happen to cluster, one server can own most of the ring and most of the keys, while others get almost nothing (illustrative example):

```mermaid
pie showData
    title Clustered servers (illustrative): one server owns most of the ring
    "s0 owns 10°" : 10
    "s1 owns 15°" : 15
    "s2 owns 310°" : 310
    "s3 owns 25°" : 25
```

### Measured: one position per server is very uneven

With **10 servers, one ring position each, 1 million keys**:

| Metric | Value |
| --- | --- |
| Standard deviation of keys per server | **99.1% of the mean** |
| Busiest server | **3.05× the average** |
| Least loaded server | **0.13× the average** |

And when a server is removed, **one** successor absorbs everything: in our run, the successor took all 88,804 moved keys and became **2.74× the average** load.

### Key takeaways

- Arc sizes vary and change unevenly as servers come and go.
- Key distribution can be badly skewed (3× the average on one server in our test).
- The fix is virtual nodes.

---

# 6. Virtual Nodes

## 6.1 The idea

Instead of placing each server **once**, place it **many times** under different names. Each placement is a **virtual node** (vnode); every vnode refers to a real server.

```mermaid
flowchart LR
    S0["Server 0"] --> V00["s0_0"]
    S0 --> V01["s0_1"]
    S0 --> V02["s0_2"]
    S1["Server 1"] --> V10["s1_0"]
    S1 --> V11["s1_1"]
    S1 --> V12["s1_2"]
```

Each vnode name (`s0_0`, `s0_1`, ...) is hashed to its own position, so a server owns **many small arcs** scattered around the ring instead of one big arc.

### Example: 2 servers, 3 vnodes each (real positions)

| Vnode | Position | Real server |
| --- | --- | --- |
| s0_0 | 53° | server 0 |
| s1_1 | 103° | server 1 |
| s1_0 | 131° | server 1 |
| s1_2 | 270° | server 1 |
| s0_1 | 274° | server 0 |
| s0_2 | 308° | server 0 |

```mermaid
pie showData
    title Arcs owned by vnodes (degrees, clockwise from s0_2 at 308°)
    "s0_0 (server 0): 308° to 53°" : 105
    "s1_1 (server 1): 53° to 103°" : 50
    "s1_0 (server 1): 103° to 131°" : 28
    "s1_2 (server 1): 131° to 270°" : 139
    "s0_1 (server 0): 270° to 274°" : 4
    "s0_2 (server 0): 274° to 308°" : 34
```

With only 3 vnodes each, server 0 owns 143° and server 1 owns 217°: better than a single random position, but still uneven. **Real systems use far more vnodes per server.**

## 6.2 Lookup with virtual nodes

Go clockwise to the **first vnode**, then map it to its real server.

```mermaid
flowchart LR
    K(["product:pen at 79°"]) -->|"clockwise"| V["first vnode: s1_1 at 103°"] --> S["real server: server 1"]
```

| Key | Position | First vnode clockwise | Server |
| --- | --- | --- | --- |
| `user:bob` | 41° | s0_0 (53°) | server 0 |
| `product:pen` | 79° | s1_1 (103°) | server 1 |
| `cart:42` | 100° | s1_1 (103°) | server 1 |
| `product:mug` | 178° | s1_2 (270°) | server 1 |
| `user:alice` | 259° | s1_2 (270°) | server 1 |
| `order:981` | 320° | s0_0 (53°, wrapped) | server 0 |

## 6.3 More vnodes, better balance

As the number of vnodes grows, each server's total share approaches 1/N, because many small random arcs average out. The book cites an online experiment reporting a standard deviation of about **10% of the mean with 100 vnodes** and **5% with 200**. Our run (10 servers, 1 million keys) shows the same trend:

| Vnodes per server | Std dev (% of mean) | Busiest server | Least loaded server |
| --- | --- | --- | --- |
| 1 | 99.1% | 3.05× | 0.13× |
| 10 | 32.6% | 1.69× | 0.43× |
| 50 | 19.0% | 1.36× | 0.78× |
| 100 | 11.5% | 1.23× | 0.80× |
| 200 | 8.8% | 1.14× | 0.88× |
| 500 | 5.1% | 1.13× | 0.94× |
| 1,000 | 3.3% | 1.06× | 0.94× |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Imbalance falls as vnodes increase (std dev as % of mean)"
    x-axis ["1", "10", "50", "100", "200", "500", "1000"]
    y-axis "std dev % of mean" 0 --> 100
    line [99.1, 32.6, 19.0, 11.5, 8.8, 5.1, 3.3]
```

**Trade-off:** more vnodes means better balance but a bigger ring to store and maintain (10 servers × 200 vnodes = 2,000 ring entries; still tiny). Tune the number to your needs.

## 6.4 Vnodes spread the load when a server leaves

```mermaid
flowchart TB
    subgraph one["1 position per server"]
        X1["server-3 removed"] --> Y1["its whole arc goes to<br/>ONE successor"]
        Y1 --> Z1["successor now 2.74× the average"]
    end
    subgraph many["200 vnodes per server"]
        X2["server-3 removed"] --> Y2["its 200 small arcs go to<br/>many different successors"]
        Y2 --> Z2["absorbed by all 9 servers;<br/>busiest only 1.16× the average"]
    end
```

| Measured (10 servers, 1M keys, remove server-3) | 1 vnode | 200 vnodes |
| --- | --- | --- |
| Keys moved | 88,804 | 103,083 |
| Servers receiving them | **1** | **9** |
| Busiest server afterwards | **2.74×** mean | **1.16×** mean |

The same effect helps when **adding** a server: it takes small slices from many servers instead of a big slice from one.

## 6.5 Bonus: weighted servers

Give powerful servers **more vnodes**. With `server-big` at 400 vnodes and two others at 200:

| Server | Vnodes | Share of keys (measured) |
| --- | --- | --- |
| server-a | 200 | 22.2% |
| server-b | 200 | 25.5% |
| server-big | 400 | **52.3%** (target 50%) |

### Key takeaways

- Each server appears many times on the ring as virtual nodes.
- More vnodes give more even load: std dev fell from 99% (1 vnode) to under 9% (200 vnodes).
- Vnodes spread a departing server's load over all remaining servers and allow weighting by capacity.

---

# 7. Finding Affected Keys and Rebalancing

When the server set changes, we must know **which key ranges to move**.

## 7.1 Adding a server

**Rule:** the affected range starts at the **new server** and runs **anticlockwise** until the **previous server** is reached. Keys in that range move to the new server (from its clockwise successor).

```mermaid
flowchart LR
    S3["s3 (previous server)"] -->|"affected range:<br/>keys here move to s4"| S4["s4 (new)"] --> S0["s0 (successor,<br/>used to own the range)"]
```

In our walkthrough: s4 at 185°, previous server s1 at 135° → range **(135°, 185°]** moves from s2 to s4 (`product:mug`).

## 7.2 Removing a server

**Rule:** the affected range starts at the **removed server** and runs **anticlockwise** until the **previous server** is reached. Keys in that range move to the removed server's **clockwise successor**.

```mermaid
flowchart LR
    S0["s0 (previous server)"] -->|"affected range:<br/>keys here move to s2"| S1["s1 (removed)"] --> S2["s2 (successor,<br/>receives the keys)"]
```

In our walkthrough: s1 at 135° removed, previous server s0 at 66° → range **(66°, 135°]** moves to s2 (`product:pen`, `cart:42`).

## 7.3 With virtual nodes

Each vnode of the changed server defines its own affected range, so there are **many small ranges**, each moving to/from a different neighbor.

```mermaid
flowchart TB
    NEW["New server s4 with 3 vnodes"] --> R1["range before s4_0 ← taken from server 1"]
    NEW --> R2["range before s4_1 ← taken from server 0"]
    NEW --> R3["range before s4_2 ← taken from server 2"]
```

## 7.4 Rebalancing process (for stateful stores)

For a **cache**, moved keys simply miss once and get reloaded. For a **database or key-value store**, data must be copied:

```mermaid
sequenceDiagram
    participant Admin as Cluster manager
    participant New as New node s4
    participant Old as Current owner s2
    participant Clients as Clients
    Admin->>Admin: compute affected ranges for s4's vnodes
    Admin->>New: join as "joining" (not serving yet)
    New->>Old: stream keys in range (135°, 185°]
    Old-->>New: data snapshot + ongoing changes
    Admin->>Clients: publish new ring (s4 owns the range)
    Clients->>New: requests for keys in range
    Admin->>Old: delete transferred range after grace period
```

| Step | Why |
| --- | --- |
| Stream the range before switching ownership | No data loss or unavailability |
| Forward writes during transfer | Keep the new owner up to date |
| Publish the new ring atomically / with a version | Clients agree on ownership |
| Clean up old copies later | Safety during rollbacks |

### Key takeaways

- Added server: affected range = from the new server anticlockwise to its predecessor.
- Removed server: affected range = from the removed server anticlockwise to its predecessor; keys go to its successor.
- With vnodes there are many small ranges; stateful systems stream them before switching ownership.

---

# 8. Replication on the Ring

Consistent hashing also tells us **where replicas go**: walk clockwise from the key and take the first **N distinct physical servers**. This is how Amazon's Dynamo and Cassandra place replicas (covered in depth in Chapter 6).

```mermaid
flowchart LR
    K(["key: cart:42"]) --> A["1st server clockwise:<br/>primary replica"]
    A --> B["2nd distinct server:<br/>replica 2"]
    B --> C["3rd distinct server:<br/>replica 3"]
    C -.->|"skip vnodes that belong to<br/>servers already chosen"| SKIP["..."]
```

**Measured preference lists** (6 servers, 200 vnodes, N = 3):

| Key | Replicas (in order) |
| --- | --- |
| `user:alice` | server-5, server-1, server-0 |
| `cart:42` | server-3, server-2, server-4 |
| `order:981` | server-4, server-2, server-3 |

| Rule | Why |
| --- | --- |
| Skip vnodes of already-chosen physical servers | Replicas must be on different machines |
| Prefer different racks/zones | Survive rack or zone failure |
| The list is deterministic | Any node can compute where a key's replicas live |

---

# 9. Implementation in Java (with Experiments)

## 9.1 The ring

```java
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.util.*;

public final class HashRing {

    private final NavigableMap<Long, String> ring = new TreeMap<>();   // position → server
    private final int virtualNodes;

    public HashRing(int virtualNodes) { this.virtualNodes = virtualNodes; }

    /** 64-bit ring position from the first 8 bytes of MD5. MurmurHash3 or xxHash are faster alternatives. */
    static long hash(String s) {
        try {
            byte[] d = MessageDigest.getInstance("MD5").digest(s.getBytes(StandardCharsets.UTF_8));
            long v = 0;
            for (int i = 0; i < 8; i++) v = (v << 8) | (d[i] & 0xff);
            return v;
        } catch (Exception e) { throw new IllegalStateException(e); }
    }

    public void addServer(String server) { addServer(server, virtualNodes); }

    public void addServer(String server, int vnodes) {                  // more vnodes = more capacity
        for (int i = 0; i < vnodes; i++) ring.put(hash(server + "#" + i), server);
    }

    public void removeServer(String server) { ring.values().removeIf(server::equals); }

    /** First server clockwise from the key's position, wrapping around. */
    public String serverFor(String key) {
        Map.Entry<Long, String> e = ring.ceilingEntry(hash(key));
        return (e != null ? e : ring.firstEntry()).getValue();
    }

    /** N distinct physical servers clockwise from the key (replica placement). */
    public List<String> preferenceList(String key, int n) {
        LinkedHashSet<String> result = new LinkedHashSet<>();
        for (String s : ring.tailMap(hash(key), true).values()) { result.add(s); if (result.size() == n) break; }
        if (result.size() < n) for (String s : ring.values()) { result.add(s); if (result.size() == n) break; }
        return new ArrayList<>(result);
    }
}
```

```mermaid
flowchart LR
    KEY["serverFor(key)"] --> H["hash(key) → 64-bit position"]
    H --> CE["TreeMap.ceilingEntry(position)<br/>O(log V) binary search"]
    CE -->|"found"| S["server"]
    CE -->|"null: past the top"| FE["firstEntry(): wrap around"] --> S
```

| Design point | Detail |
| --- | --- |
| Data structure | Sorted map (`TreeMap`) of position → server; `ceilingEntry` = "next clockwise" |
| Lookup cost | O(log V) where V = total vnodes; measured ~225 ns per lookup including ~150 ns of MD5 (2,000 entries) |
| Hash function | Uniform and stable across languages/versions: MD5, MurmurHash3, xxHash. **Not** Java's `String.hashCode()` (weak distribution, language-specific) |
| Vnode naming | `server + "#" + i` (any deterministic scheme works) |
| Collisions | Two vnodes on the same position are extremely unlikely in 64 bits; last write wins in this simple version |
| Concurrency | Rebuild an immutable ring and swap the reference (copy-on-write), or use `ConcurrentSkipListMap` |
| Consistency across clients | All clients must use the same hash function, vnode count and server list |

## 9.2 Experiment summary (1 million keys)

| Experiment | Result |
| --- | --- |
| Keys moved, 10 → 11 servers | Modulo 90.9%, ring 10.2% |
| Balance with 1 vs 200 vnodes | Std dev 99.1% vs 8.8% of mean |
| Removing a server, 1 vs 200 vnodes | 1 receiver (2.74× load) vs 9 receivers (1.16×) |
| Weighted server with 2× vnodes | 52.3% of keys |
| Lookup cost (2,000 ring entries) | ~225 ns including hashing |

## 9.3 Example: a sharded cache client in Spring

ShopSphere spreads its product cache over several Redis nodes (without Redis Cluster), using the ring on the client side.

```java
@Component
public class ShardedProductCache {

    private final Map<String, StringRedisTemplate> nodes;               // node name → connection
    private volatile HashRing ring;                                      // swapped atomically on changes

    public ShardedProductCache(Map<String, StringRedisTemplate> nodes) {
        this.nodes = nodes;
        this.ring = buildRing(nodes.keySet());
    }

    private static HashRing buildRing(Set<String> names) {
        HashRing r = new HashRing(200);
        names.forEach(r::addServer);
        return r;
    }

    public Optional<String> get(String sku) {
        String key = "product:" + sku;
        return Optional.ofNullable(nodes.get(ring.serverFor(key)).opsForValue().get(key));
    }

    public void put(String sku, String json) {
        String key = "product:" + sku;
        nodes.get(ring.serverFor(key)).opsForValue().set(key, json, Duration.ofMinutes(30));
    }

    /** Called when the node list changes (e.g. from service discovery): only ~1/N keys now miss. */
    public void onNodesChanged(Set<String> healthyNodes) {
        this.ring = buildRing(healthyNodes);
    }
}
```

```mermaid
flowchart LR
    APP["ShopSphere service"] --> RING["HashRing<br/>(200 vnodes per node)"]
    RING -->|"product:mug"| R1[("Redis node A")]
    RING -->|"product:pen"| R2[("Redis node B")]
    RING -->|"product:cup"| R3[("Redis node C")]
```

If node B dies, only the keys that lived on B are re-fetched from the database; A's and C's keys still hit.

### Key takeaways

- A sorted map plus `ceilingEntry` with wrap-around is the whole lookup.
- Use a well-distributed, stable hash; avoid language-specific `hashCode()`.
- Swap an immutable ring when membership changes; all clients must share the same configuration.

---

# 10. Benefits, Hotspots and Real-World Systems

## 10.1 Benefits

```mermaid
flowchart TB
    B["Consistent hashing benefits"] --> B1["Minimal key movement<br/>when servers are added or removed"]
    B --> B2["Easy horizontal scaling<br/>data spread evenly with vnodes"]
    B --> B3["Mitigates hotspots<br/>popular keys spread across shards"]
```

| Benefit | Explanation |
| --- | --- |
| Minimal redistribution | Only ~1/N of keys move per server change |
| Easy horizontal scaling | Add capacity without reshuffling everything; vnodes keep shards even |
| Hotspot mitigation | Spreading data evenly makes it less likely that several very popular keys (e.g. several celebrities' data) pile up on one shard |

## 10.2 A note on hotspots

Consistent hashing spreads **many keys** evenly, but it can't split **one** extremely hot key: every request for `celebrity:123` still goes to the same server.

```mermaid
flowchart LR
    HOT["Millions of requests for<br/>one key: celebrity:123"] --> ONE["Always the same server<br/>(consistent hashing can't split it)"]
    ONE --> FIX1["Cache it locally / in a CDN"]
    ONE --> FIX2["Replicate it to several servers,<br/>read from any"]
    ONE --> FIX3["Split the key:<br/>celebrity:123#0 ... #9"]
```

**Consistent hashing with bounded loads** (section 11.4) also helps by capping how much load any server accepts.

## 10.3 Real-world systems

| System | How it uses consistent hashing |
| --- | --- |
| **Amazon Dynamo** | Partitions and replicates keys on a ring with virtual nodes; replicas on the next N distinct nodes (the 2007 Dynamo paper) |
| **Apache Cassandra** | Each node owns token ranges on a ring; multiple tokens per node (`num_tokens`, 16 by default since Cassandra 4.0, 256 before) |
| **Discord** | Routes users and guilds to Elixir processes/nodes with a hash ring |
| **Akamai CDN** | Consistent hashing originated at MIT and Akamai to assign content to cache servers |
| **Google Maglev** | Network load balancer using its own consistent hashing table (section 11.3) |
| Memcached clients (Ketama) | Client-side ring to pick a cache node |
| NGINX | `hash $request_uri consistent;` in an `upstream` block |
| Envoy | `RING_HASH` and `MAGLEV` load-balancing policies |

```nginx
upstream product_cache_servers {
    hash $request_uri consistent;          # ketama-style consistent hashing
    server cache-a:8080;
    server cache-b:8080;
    server cache-c:8080;
}
```

---

# 11. Alternatives and Variations

## 11.1 Rendezvous hashing (highest random weight, 1996)

For each key, compute `score = hash(server + key)` for **every** server and pick the highest.

```mermaid
flowchart LR
    K["key"] --> SA["score(A, key) = 812"]
    K --> SB["score(B, key) = 977"]
    K --> SC["score(C, key) = 155"]
    SB --> WIN["highest wins: server B"]
```

No ring, no vnodes, excellent balance; removing a server only affects keys it won. Cost: **O(N)** per lookup.

## 11.2 Jump consistent hash (Google, 2014)

A tiny, memory-free algorithm mapping a key to a bucket number `0..N-1`, moving only ~1/N keys when N grows.

```java
static int jump(long key, int buckets) {
    long b = -1, j = 0;
    while (j < buckets) {
        b = j;
        key = key * 2862933555777941757L + 1;
        j = (long) ((b + 1) * ((double) (1L << 31) / (double) ((key >>> 33) + 1)));
    }
    return (int) b;
}
```

Limitation: buckets are **numbered**; you can add or remove only at the **end** (bucket N-1), not remove an arbitrary server. Good for sharding with renumbered shards, less so for caches where any node can fail.

## 11.3 Maglev hashing (Google, 2016)

Builds a **fixed-size lookup table** (e.g. 65,537 entries) where each backend fills slots in its own permutation order. Lookups are O(1) and balance is nearly perfect; membership changes cause slightly more disruption than a ring. Used by Google's Maglev load balancer and Envoy's `MAGLEV` policy.

## 11.4 Consistent hashing with bounded loads (Google, 2016–2017)

Each server has a capacity of `(1 + ε) × average load`. If a key's server is full, continue clockwise to the next server with room. This caps hotspots; used by HAProxy and others.

```mermaid
flowchart LR
    K["key"] --> S1["first server clockwise:<br/>at capacity"]
    S1 -->|"skip"| S2["next server:<br/>has room → use it"]
```

## 11.5 Fixed hash slots (Redis Cluster)

Redis Cluster doesn't use a ring: it computes `CRC16(key) mod 16384` to get a **hash slot**, and each node owns a set of slots. Resharding **moves whole slots** between nodes. The number of slots never changes, so keys never remap unless their slot moves.

```mermaid
flowchart LR
    K["key"] --> CRC["CRC16(key) mod 16384"] --> SLOT["slot 5,798"]
    SLOT --> MAP["slot table:<br/>0–5460 → node A<br/>5461–10922 → node B<br/>10923–16383 → node C"]
    MAP --> NODEB["node B"]
```

## 11.6 Comparison (measured where noted, 1M keys, 10 servers)

| Method | Balance | Moved when 10 → 11 | Lookup | Remove any server? |
| --- | --- | --- | --- | --- |
| Modulo | Good | **90.9%** | O(1) | Yes, but remaps almost everything |
| Ring, 200 vnodes | Std dev 8.8% | 10.2% | O(log V) | Yes |
| Rendezvous | Std dev 0.3% | 9.1% | O(N) | Yes |
| Jump hash | Std dev 0.3% | 9.1% | O(log N) | Only the last bucket |
| Maglev | Near perfect | Slightly above ideal | O(1) | Yes |
| Fixed slots (Redis Cluster) | Depends on slot assignment | Only slots you move | O(1) | Move its slots first |

```mermaid
flowchart TD
    Q1{"Servers can fail or leave<br/>in any order?"} -->|no, shards only grow| JUMP["Jump consistent hash"]
    Q1 -->|yes| Q2{"Many servers and<br/>very hot lookups?"}
    Q2 -->|"yes, need O(1)"| MAG["Maglev / fixed slots"]
    Q2 -->|no| Q3{"Few servers (< ~100)?"}
    Q3 -->|yes| RDV["Rendezvous hashing<br/>(simple, perfect balance)"]
    Q3 -->|no| RING["Ring with virtual nodes"]
```

---

# 12. How to Explain It in an Interview

```mermaid
flowchart LR
    P1["1 Problem:<br/>hash % N remaps<br/>most keys"] --> P2["2 Ring:<br/>hash servers and keys,<br/>go clockwise"]
    P2 --> P3["3 Add/remove:<br/>only neighbors' keys move"]
    P3 --> P4["4 Issues:<br/>uneven arcs,<br/>skewed keys"]
    P4 --> P5["5 Virtual nodes:<br/>balance + spread load"]
    P5 --> P6["6 Extras:<br/>affected ranges,<br/>replication, real systems"]
```

### Talking track (about 5 minutes)

| Step | Say |
| --- | --- |
| Problem | "With `hash(key) % N`, changing N remaps nearly every key: a cache-miss storm or a massive data migration." |
| Ring | "Instead, hash servers and keys into the same space and bend it into a ring. A key belongs to the first server clockwise." |
| Changes | "Adding a server takes only the keys between it and its predecessor; removing one gives its keys to its successor. About 1/N of keys move." |
| Issues | "With one position per server, arcs are uneven and keys skew; a removed server dumps all its load on one neighbor." |
| Vnodes | "So each server gets hundreds of virtual nodes. Balance improves (std dev ~10% at 100–200 vnodes) and load spreads over all servers on changes. Capacity can be weighted with more vnodes." |
| Practical | "Implementation is a sorted map with ceiling lookup. Replicas are the next N distinct servers clockwise. Dynamo, Cassandra, Discord and Akamai use this." |

---

# 13. Interview Questions and Answers

**Q1. What problem does consistent hashing solve?**
A: With `hash(key) % N`, changing N remaps almost every key (about N/(N+1) of them), causing cache-miss storms or huge data migrations. Consistent hashing remaps only about k/n keys when a server is added or removed.

**Q2. How does consistent hashing work?**
A: Servers and keys are hashed into the same circular space (the ring). A key is stored on the first server found moving clockwise from the key's position, wrapping around at the end.

**Q3. What happens when a server is added?**
A: It takes over keys between its predecessor and itself, which previously belonged to its successor. No other keys move.

**Q4. What happens when a server is removed?**
A: Its keys move to the next server clockwise. Keys on other servers are untouched.

**Q5. Why is the basic ring not enough?**
A: Partition sizes are uneven and change unpredictably as servers join and leave, and keys can be skewed onto a few servers. When a server leaves, a single successor absorbs all its load.

**Q6. What are virtual nodes and why use them?**
A: Each physical server is placed on the ring many times under different names. Each owns many small arcs, so loads average out, a departing server's keys spread across many servers, and capacity can be weighted by giving bigger servers more vnodes.

**Q7. How many virtual nodes should you use?**
A: Typically tens to hundreds per server. More vnodes mean better balance (about 10% std dev at 100, ~5–9% at 200) but more memory and metadata. Tune to requirements; Cassandra defaults to 16 tokens per node with a smarter token allocation algorithm.

**Q8. How do you find the keys affected by adding a server?**
A: From the new server, move anticlockwise to the previous server; keys in that range move from the new server's successor to the new server. With vnodes, do this for each new vnode.

**Q9. How do you find the keys affected by removing a server?**
A: From the removed server, move anticlockwise to the previous server; keys in that range go to the removed server's successor.

**Q10. How would you implement the ring?**
A: A sorted map from ring position to server (e.g. Java `TreeMap`). Lookup: `ceilingEntry(hash(key))`, falling back to `firstEntry()` to wrap around. O(log V) per lookup.

**Q11. Which hash function would you use?**
A: A fast, uniformly distributed, stable hash such as MurmurHash3, xxHash or MD5/SHA-1 truncated to 64 bits. Avoid language-specific functions like Java's `hashCode()`, since all clients and servers must agree.

**Q12. How does consistent hashing handle replication?**
A: Walk clockwise from the key and pick the first N distinct physical servers (skipping vnodes of servers already chosen, preferably across racks/zones). That's the key's preference list, as in Dynamo and Cassandra.

**Q13. Does consistent hashing solve the hot key problem?**
A: Partly. It spreads many popular keys across shards, but a single extremely hot key still maps to one server. Use caching, replication of hot keys, key splitting or bounded-load consistent hashing.

**Q14. How does Redis Cluster distribute keys?**
A: Not with a ring: `CRC16(key) mod 16384` gives a hash slot, and slots are assigned to nodes. Resharding moves slots between nodes; the slot count never changes, so keys don't remap unless their slot moves.

**Q15. Compare consistent hashing with rendezvous hashing.**
A: Rendezvous hashing scores every server for a key and picks the highest. It has near-perfect balance and minimal disruption without vnodes, but costs O(N) per lookup. Rings cost O(log V) and suit large clusters.

**Q16. What is jump consistent hash and when would you use it?**
A: A memory-free algorithm mapping keys to numbered buckets with minimal movement as buckets are added. It can only add or remove the last bucket, so it suits sharded storage with stable shard numbers rather than caches with arbitrary failures.

**Q17. Where is consistent hashing used in practice?**
A: Amazon Dynamo, Apache Cassandra, Discord, Akamai's CDN, Google's Maglev load balancer, Memcached client libraries, NGINX and Envoy load-balancing policies.

**Q18. What's the lookup cost and memory footprint?**
A: O(log V) lookup; V entries in memory (servers × vnodes). For 10 servers × 200 vnodes that's 2,000 entries, a few tens of KB; measured lookup ~225 ns including hashing.

**Q19. How do clients learn about ring changes?**
A: Through service discovery or a coordination service (ZooKeeper, etcd, gossip protocols in Cassandra/Dynamo). The ring should be versioned, and clients swap in the new ring atomically.

**Q20. In a cache cluster, what happens to keys that moved?**
A: Their first lookup after the change misses on the new server and is reloaded from the database. Only ~1/N of keys are affected, so the database sees a manageable burst instead of a full miss storm.

**Q21. How do you weight servers with different capacities?**
A: Give each server a number of vnodes proportional to its capacity. In our test, a server with 2× the vnodes received 52% of keys versus about 25% each for the others.

**Q22. Why is a modulo approach still sometimes acceptable?**
A: When the number of servers truly never changes, or when remapping everything is cheap (a small cache that warms quickly). It's simpler and O(1).

---

# 14. Cheat Sheet

## The algorithm in five lines

1. Hash each server (or each of its virtual nodes) onto a ring.
2. Hash each key onto the same ring (no `% N`).
3. A key belongs to the first server clockwise; wrap around at the top.
4. Add a server: it takes the keys between its predecessor and itself.
5. Remove a server: its keys go to its successor.

## Key numbers (from our 1M-key experiments)

| Metric | Value |
| --- | --- |
| Keys moved by modulo when 10 → 11 servers | 90.9% |
| Keys moved by ring when 10 → 11 servers | 10.2% (ideal 9.1%) |
| Std dev with 1 / 100 / 200 / 1,000 vnodes | 99% / 11.5% / 8.8% / 3.3% of mean |
| Busiest server after a removal, 1 vs 200 vnodes | 2.74× vs 1.16× the mean |
| Lookup time, 2,000-entry ring | ~225 ns including MD5 |

## One-picture summary

```mermaid
flowchart LR
    PROB["hash % N<br/>remaps most keys"] --> RING["Hash ring<br/>clockwise lookup"]
    RING --> ISS["Uneven arcs<br/>skewed keys"]
    ISS --> VN["Virtual nodes<br/>balanced, weighted,<br/>load spread on changes"]
    VN --> USE["Dynamo, Cassandra,<br/>Discord, Akamai, Maglev"]
```

## Interview checklist

- [ ] Explain the rehashing problem with `% N` and the cache-miss storm
- [ ] Draw the ring; servers and keys hashed into the same space
- [ ] Clockwise lookup with wrap-around
- [ ] Add and remove a server: which keys move
- [ ] Two issues: uneven partitions, skewed keys
- [ ] Virtual nodes: balance, load spreading, weighting, trade-off
- [ ] Affected ranges for add/remove
- [ ] Replication: next N distinct servers
- [ ] Real systems and alternatives (rendezvous, jump hash, Maglev, Redis slots)

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 5 (and Chapter 6, which builds a key-value store on this)
- Karger et al., "Consistent Hashing and Random Trees" (STOC 1997)
- DeCandia et al., "Dynamo: Amazon's Highly Available Key-value Store" (SOSP 2007)
- Lakshman and Malik, "Cassandra: A Decentralized Structured Storage System" (2009)
- Lamping and Veach, "A Fast, Minimal Memory, Consistent Hash Algorithm" (jump consistent hash, 2014)
- Eisenbud et al., "Maglev: A Fast and Reliable Software Network Load Balancer" (NSDI 2016)
- Mirrokni, Thorup and Zadimoghaddam, "Consistent Hashing with Bounded Loads" (2016)
- Tom White, "Consistent Hashing" (2007 blog post with the virtual node experiment)
- Redis Cluster specification (hash slots)

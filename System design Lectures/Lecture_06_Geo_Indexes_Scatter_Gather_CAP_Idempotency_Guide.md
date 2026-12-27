# Proximity Search Part 2 — Geo Indexes, Quadtrees, Scatter-Gather, CAP, Idempotency & Cassandra

> **Source:** Lecture 06 — System Design Masterclass (Cohort 6), whiteboard session.
> **Continues from:** Lecture 05 (Proximity Search / Booking.com — grid partitioning + Redis).
> **Scope:** Everything on the Lecture 6 whiteboard, expanded with theory, diagrams, worked calculations and interview-style reasoning.
> **How to read:** Diagrams are given in **Mermaid** (renders in most Markdown viewers) and **ASCII** (renders everywhere). Sections marked **➕ Extra** go beyond the whiteboard to give you the full picture. A few handwritten numbers on the board were hard to read or were rough illustrations; those are marked with `~`.

---

## Table of Contents

1. [Recap: Where Lecture 5 Ended](#1-recap-where-lecture-5-ended)
2. [The Cost Problem & the Need for "Magic"](#2-the-cost-problem--the-need-for-magic)
3. [Trade-offs / Issues in the Grid Approach](#3-trade-offs--issues-in-the-grid-approach)
4. [Approach #3 — Better Search Algorithms (Overview)](#4-approach-3--better-search-algorithms-overview)
5. [Algo #1 — Geohash](#5-algo-1--geohash)
6. [Algo #2 — Google S2 & Hilbert Curves](#6-algo-2--google-s2--hilbert-curves)
7. [Algo #3 — Quadtrees](#7-algo-3--quadtrees)
8. [Searching a Quadtree & Its Memory Footprint](#8-searching-a-quadtree--its-memory-footprint)
9. [Approach #4 — Quadtree in Server Memory](#9-approach-4--quadtree-in-server-memory)
10. [The Memory Problem & Approach #5 — Sharding](#10-the-memory-problem--approach-5--sharding)
11. [Parallel Processing: CPU vs GPU, CUDA](#11-parallel-processing-cpu-vs-gpu-cuda)
12. [Scatter & Gather Applied to Proximity Search](#12-scatter--gather-applied-to-proximity-search)
13. [Big Data Analysis: Hadoop & Spark](#13-big-data-analysis-hadoop--spark)
14. [Vendor Adds a New Location: Quadtree Updates & Availability](#14-vendor-adds-a-new-location-quadtree-updates--availability)
15. [Ranking & Caching Popular Searches](#15-ranking--caching-popular-searches)
16. [Tail Latency & Straggler Nodes](#16-tail-latency--straggler-nodes)
17. [CAP Theorem](#17-cap-theorem)
18. [Idempotency (At-Least-Once vs Exactly-Once)](#18-idempotency-at-least-once-vs-exactly-once)
19. [Choosing a Database: The Landscape](#19-choosing-a-database-the-landscape)
20. [Apache Cassandra](#20-apache-cassandra)
21. [LSM Trees vs B-Trees](#21-lsm-trees-vs-b-trees)
22. [Row Stores vs Column Stores (Analytics)](#22-row-stores-vs-column-stores-analytics)
23. [Final Architecture](#23-final-architecture)
24. [Interview Cheat Sheet & Q&A](#24-interview-cheat-sheet--qa)
25. [Glossary](#25-glossary)

---

# 1. Recap: Where Lecture 5 Ended

## 1.1 Approach #3 (from Lecture 5): offload the grid to a better service

At the end of Lecture 5, the design moved the grid lookup out of the database and into an **in-memory key-value store** (Redis):

```
  ┌───────────┐                 ┌──────────────────────────┐
  │  grid_id  │  ───────────►   │  [loc_13, loc_17, …]     │
  │   (key)   │                 │  location_id[] (value)   │
  └───────────┘                 └──────────────────────────┘
             in-memory key-value DB (Redis)

  grid-101 = [loc_13, loc_17, …]
  grid-102 = [loc_100, loc_200, …]
```

**The read path became two hops:**

```mermaid
flowchart LR
    A["(longitude, latitude)"] -->|"f(x, y)"| B["grid_id"]
    B -->|"Redis GET"| C["location_id[]"]
    C -->|"DB lookup by PK"| D["Location details"]
```

## 1.2 Memory calculation (recap)

| Item | Value |
|---|---|
| Earth's surface area | ~198 M mi² → round to **200 M mi²** |
| Grid size | 10 mi² (this is the knob you can change) |
| Number of grids (keys) | 200 M ÷ 10 = **20 M grids** |
| Locations | **500 M** |
| `location_id` | 8 B |
| `grid_id` | 4 B |

```
500 M location IDs       = 500 M × 8 B           =  4 GB
500 M × (id + lat + long) = 500 M × (8 + 8 + 8)  = 12 GB
20 M grid keys           = 20 M × 4 B            = 80 MB
                                                  ───────
                                       Total  ≈ 12 GB of RAM
```

> **Key insight:** 12 GB of RAM is small enough for one machine. Searching in **CPU + memory** is orders of magnitude faster than searching in a database.

## 1.3 Recap architecture

```mermaid
flowchart LR
    C["Clients<br/>100,000 QPS"] --> LB["Load Balancer"]
    LB --> BE1["Backend 1"]
    LB --> BE2["Backend 2"]
    BE1 --> R["Redis<br/>(grid → loc_ids)<br/>highly available"]
    BE2 --> R
    BE1 --> DB[("DB<br/>location details<br/>O(log N) by PK")]
    BE2 --> DB
    DB --> RR[("Read replicas")]
    DB -. "sync" .-> MB["Memory builder<br/>(rebuilds the 12 GB<br/>in-memory index)"]
```

Notes from the board:
- Redis also has to serve ~100,000 QPS, and it adds a network hop (latency).
- An alternative sketched on the board: keep the grid index **inside each backend's own memory** (e.g. an Islamabad backend holding `grid_id → locations` for its region), rebuilt by a memory builder that syncs from the DB.

---

# 2. The Cost Problem & the Need for "Magic"

## 2.1 How many CPU cores do we need?

The core-count formula from the board:

```
# of cores = QPS × Response (service) time × Safety factor
```

**Worked example (P99 target of 150 ms):**

```
# cores = 100,000 QPS × 0.150 s × 1.5
        = 22,500 cores

With 4-core servers:  22,500 ÷ 4 ≈ 5,620 servers
With 8-core servers:  22,500 ÷ 8 ≈ 2,810 servers

Cost at ~100 USD per server per month:
5,620 × 100 = 562,000 USD / month   😱
```

**What if each request took 15 ms instead?**

```
# cores = 100,000 × 0.015 × 1.5 = 2,250 cores
→ ~562 servers (4-core) or ~281 servers (8-core)
→ 10× cheaper
```

> **Lesson:** Cost scales **linearly with response time**. Cutting latency by 10× cuts the server bill by 10×. Performance work is cost work.

## 2.2 Database scalability

```
           ┌──────┐
 100,000 ─►│  DB  │  "Too much"
   QPS     └──────┘  One DB handles ~5,000 QPS

 # of replicas = 100,000 ÷ 5,000 = 20 replicas

 DB cost for 500 M locations ≈ 3,000 USD / month
 With 20 replicas            = 3,000 × 20 = 60,000 USD / month
```

```mermaid
flowchart LR
    Q["100,000 QPS"] --> P[("Primary")]
    P --> R1[("Replica 1")]
    P --> R2[("Replica 2")]
    P --> R3[("…")]
    P --> R20[("Replica 20")]
```

## 2.3 "We need some magic"

The whole of Lecture 6 is about this arrow:

```
   150 ms  ──────►  15 ms  ──────►  1.5 ms
      └───────────── magic ─────────────┘
```

The "magic" turns out to be: **better spatial data structures (geohash, S2, quadtree), kept in memory, sharded, and queried in parallel.**

---

# 3. Trade-offs / Issues in the Grid Approach

The fixed-grid approach from Lecture 5 works, but it has five problems.

## 3.1 Why a small search space matters

```
 ┌──────────────────────────────────────┐
 │  ✗        ✗          ✗         ✗     │
 │       ✗       ┌───┐        ✗         │
 │   ✗           │ • │ O(n)   ✗         │   Only scan the small box
 │        ✗      └───┘ Search space     │   around the user, not
 │   ✗                 very small   ✗   │   the whole world.
 └──────────────────────────────────────┘
```

Also on the board: fetching many separate keys (`IN (…, …, …)`) is slower than reading **one sequential range**, because sequential reads are cheap and random reads are expensive. Keep this in mind; it is the whole reason geohash and S2 are useful (§5, §6).

## 3.2 Problem #1 — Choosing the grid size

```
  Small grid             Large grid
  ┌──┐                   ┌────────────┐
  │  │  → often empty    │ • • • • •  │ → hot grid (and that's where
  └──┘                   │ • • • • •  │   the revenue is!)
                         └────────────┘
```

If a small grid is empty, you must **expand** the search ring by ring:

```
  Step ①: 1 cell     Step ②: + 4 neighbours   Step ③: + next ring
     ┌─┐               ┌─┬─┬─┐                  ┌─┬─┬─┬─┬─┐
     │■│               │ │■│ │                  │ │ │■│ │ │
     └─┘               ├─┼─┼─┤                  ├─┼─┼─┼─┼─┤
                       │■│■│■│                  │ │■│■│■│ │
   ~100,000 QPS        ├─┼─┼─┤                  ├─┼─┼─┼─┼─┤
                       │ │■│ │                  │■│■│■│■│■│
                       └─┴─┴─┘                  …
                    ~200,000 QPS             ~300,000 QPS
```

Every expansion multiplies the number of lookups. **Finding the right fixed grid size is a hard problem** — any single size is wrong somewhere on Earth.

## 3.3 Problem #2 — Hot grids / hotspots

```
grid-hotspot : [ id1, id2, …………………………, id400,000 ]
grid-normal  : [ id1, …, id50 ]
```

- A downtown cell might hold **~400 K** locations, a rural one **~50**.
- Pulling 400 K IDs from Redis means moving **GBs** across the network → latency ↑.
- You then must **sort 400 K items to rank the top 10** → CPU ↑.
- Result: **P99 = 150 ms is violated** exactly in the busiest (most profitable) areas.

## 3.4 Problem #3 — Static grids (no zoom in/out, no resizing)

When a grid gets too dense, the natural fix is to **split it into 4**:

```
 ┌───────────────┐          ┌───────┬───────┐
 │ • • • • • ①   │          │ • • ① │ • • ② │
 │ • • • •       │   ───►   ├───────┼───────┤
 │ • • • •       │          │ • ? ③ │ • • ④ │
 └───────────────┘          └───────┴───────┘
```

But splitting means:

1. Every affected location's `grid_id` must be **updated** in the 500 M-row table → heavy I/O.
2. The Redis key-value index must be **rebuilt / updated** too.

So in practice fixed grids are **static**: you can't zoom in or out cheaply.

## 3.5 Problem #4 — Hierarchy / boundary problem

```
 ┌─────────────────────────────────────────────┐
 │╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱│◄─┐
 │╱  ┌─┐                                     ╱│  │ wraps around
 │╱ ┌┼─┼┐       ┌─┐ ┌─┐                      ╱│  │ (−180° = +180°)
 │╱ └┼─┼┘       └─┘─┘ │                      ╱│  │
 │╱  └─┘                                     ╱│  │
 │╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱│──┘
 └─────────────────────────────────────────────┘
```

- Cells on the **edges of the map** have neighbours on the other side (the antimeridian at ±180° longitude, and the poles).
- A flat grid has **no hierarchy**: you can't say "this cell belongs to that bigger cell", so moving between levels of detail (traversal) is awkward.

## 3.6 Problem #5 — Memory growth

```
500 M locations : 12 GB  ──►  25 GB   (growth)
10× growth      : 50 GB  ──► 100 GB
```

```
 ┌────────────┐   latency   ┌───────┐        ┌────────────┐
 │ Backend    │────────────►│ Redis │        │ Backend    │
 │ [100 GB]   │             │ cheap │        │  [100 GB]  │ 100,000 QPS
 └────────────┘             └───────┘        │  O(1)      │ in-process
                                             └────────────┘ memory
   Network hop = latency          A 100 GB box per backend = expensive
```

A single node eventually **cannot** hold the index.

## 3.7 Summary of the issues

| Issue | Why it matters | What fixes it (later in this lecture) |
|---|---|---|
| **Dynamic grid** needed | Density varies wildly; we need traversal across levels | Geohash / S2 levels, **Quadtree** (§5–§8) |
| **Hot spots** | Dense cities = potential huge revenue, but they break P99 | Quadtree leaf **threshold** (§7) |
| **Memory growth** | A single node won't be possible in the future | **Sharding** + **scatter-gather** (§10–§12) |

---

# 4. Approach #3 — Better Search Algorithms (Overview)

The board labels this **R&D**: big companies solved these problems and published the solutions. You don't invent them; you **pick the right one**.

| Algorithm | Core idea | Where you've seen it |
|---|---|---|
| **Geohash** | Recursively split the world into 4 (or 32); encode the cell as a string; nearby points share a prefix | Redis `GEO*`, Elasticsearch `geohash_grid`, MongoDB |
| **Google S2** | Project Earth onto a cube; order cells along a **Hilbert curve**; each cell is a **64-bit integer** | Google Maps, Foursquare, MongoDB `2dsphere`, CockroachDB |
| **Quadtree** | A tree where each node has 4 children; split a node **only when it gets too dense** | Yelp-style designs, game engines, image compression |

The common theme: **turn 2-D proximity into something a computer searches quickly** — a string prefix, an integer range, or a short tree walk.

---

# 5. Algo #1 — Geohash

## 5.1 Recursive division into 4

```
   Level 0                 Level 1                   Level 2
 ┌───────────┐         ┌─────┬─────┐         ┌────┬────┬────┬────┐
 │ . .   . ① │         │ 0 . │ 1 . │         │ 00 │ 01 │ 10 │ 11 │
 │ .   . .   │   ───►  ├─────┼─────┤   ───►  ├────┼────┼────┼────┤
 │  .  .   . │         │ 2 . │ 3 . │         │ 02 │ 03 │ 12 │ 13 │
 └───────────┘         └─────┴─────┘         ├────┼────┼────┼────┤
                                             │ 20 │ 21 │ 30 │ 31 │
                                             ├────┼────┼────┼────┤
                                             │ 22 │ 23 │ 32 │ 33 │
                                             └────┴────┴────┴────┘
```

- Each level splits every cell into 4 and **appends one digit** to the cell's name.
- **A child always starts with its parent's name.** Cell `01` contains `010`, `011`, `012`, `013`.
- This gives you the **hierarchy** that the flat grid was missing (Problem #4).

```mermaid
flowchart TB
    W["World (Level 0)"] --> A0["0"] & A1["1"] & A2["2"] & A3["3"]
    A0 --> B00["00"] & B01["01"] & B02["02"] & B03["03"]
    B01 --> C010["010"] & C011["011"] & C012["012"] & C013["013"]
```

## 5.2 From quadrants to bits (interleaving)

Under the hood, geohash works in **bits**. Each step halves either longitude or latitude:

```
Longitude range: [−180, 180]  → is x ≥ 0 ?   1 : 0
Latitude  range: [ −90,  90]  → is y ≥ 0 ?   1 : 0
Then halve the chosen half again, and so on…

Bits are INTERLEAVED: lon, lat, lon, lat, …
```

The board's world map labelled cells like `00`, `01`, `10`, `11` at level 1, then `0100`, `0101`, `0110`, `0111` inside `01`, and `100000 … 101111` inside `10`. Read as binary integers:

```
00 → 0     01 → 1     10 → 2     11 → 3
```

Following the codes in order traces a **Z-shaped path** (the "Z-order" or Morton curve) across the map:

```
 ┌─────┬─────┐
 │ 01 ─┼─► 11│      0100 → 0101 → 0110 → 0111 → 1000 → …
 │  ▲  │  ╱  │
 ├──┼──┼╱────┤      The dashed Z-path on the board connects
 │ 00  │ 10  │      cells in sorted order.
 └─────┴─────┘
```

## 5.3 Base-32 strings

Real geohashes group bits **5 at a time** and encode them in base-32 (`0–9`, `b–z` without `a, i, l, o`):

```
 Level 1 (32 cells):                 Zoom into cell "t" (32 sub-cells):
 ┌──┬──┬──┬──┬──┬──┬──┬──┐           ┌───┬───┬───┬───┐
 │b │c │f │g │u │v │y │z │           │tp │tr │tx │tz │
 ├──┼──┼──┼──┼──┼──┼──┼──┤           ├───┼───┼───┼───┤
 │8 │9 │d │e │s │t │w │x │           │tn │tq │tw │ty │
 ├──┼──┼──┼──┼──┼──┼──┼──┤           ├───┼───┼───┼───┤
 │2 │3 │6 │7 │k │m │q │r │           │tj │tm │tt │tv │
 ├──┼──┼──┼──┼──┼──┼──┼──┤           ├───┼───┼───┼───┤
 │0 │1 │4 │5 │h │j │n │p │           │th │tk │ts │tu │
 └──┴──┴──┴──┴──┴──┴──┴──┘           ├───┼───┼───┼───┤
                                     │t5 │t7 │te │tg │
                                     ├───┼───┼───┼───┤
                                     │t4 │t6 │td │tf │
                                     ├───┼───┼───┼───┤
                                     │t1 │t3 │t9 │tc │
                                     ├───┼───┼───┼───┤
                                     │t0 │t2 │t8 │tb │
                                     └───┴───┴───┴───┘
```

Each extra character = one more level of zoom (precision).

## 5.4 Precision: how big is a cell?

The board noted *"5 chars ≈ 50 km, 12 chars ≈ 2 km → building level"* `~` as a rough illustration of "more characters = more precision". The standard geohash cell sizes are:

| Length | Cell width × height (approx.) | Typical use |
|---|---|---|
| 1 | 5,000 km × 5,000 km | Continent |
| 2 | 1,250 km × 625 km | Large country |
| 3 | 156 km × 156 km | Region |
| 4 | 39 km × 19.5 km | City |
| **5** | **4.9 km × 4.9 km** | **Neighbourhood ("near me")** |
| **6** | **1.2 km × 0.6 km** | **A few blocks** |
| 7 | 153 m × 153 m | Street |
| 8 | 38 m × 19 m | Building |
| 9 | 4.8 m × 4.8 m | Room-level |
| 12 | 3.7 cm × 1.9 cm | Overkill for maps |

> **Rule of thumb for proximity search:** store a long geohash (e.g. 12 chars), and **query with a shorter prefix** that matches the search radius (5–6 chars for a few km).

## 5.5 Querying with prefixes (SQL)

Because nearby points share a prefix, a radius search becomes a **prefix search** on the user's cell plus its 8 neighbours:

```sql
SELECT * FROM locations
WHERE geohash LIKE 'dr5ruj6%'   -- user's own cell
   OR geohash LIKE 'dr5ruj7%'   -- neighbour
   OR geohash LIKE 'dr5ruj3%'   -- neighbour
   OR geohash LIKE 'dr5ruj2%'
   OR geohash LIKE 'dr5ruj4%'
   OR geohash LIKE 'dr5ruj5%'
   OR geohash LIKE 'dr5ruj0%'
   OR geohash LIKE 'dr5ruj1%'
   OR geohash LIKE 'dr5ruj8%';
```

- The `%` wildcard means **"anything in this cell, at any deeper level"**.
- Choosing the zoom level = choosing the prefix length:

```
'dr5%'   → level 3   (big area)
'dr%'    → level 2
'd%'     → level 1
'%'      → level 0   (the whole world)
```

- A B-tree index on `geohash` makes `LIKE 'prefix%'` a fast **index range scan** (a trailing wildcard can use the index; a leading wildcard cannot).
- Board estimate for 500 M rows: **~50–100 ms** `~` with a DB index. Better than a table scan, but still not the "magic" 1.5 ms.

## 5.6 Why "SORTED" is beautiful

```
 0 0
 0 1 0 0        Sorted geohash list:
 0 1 0 1        ┌──────────────────────────────────────┐
 0 1 1 0        │ … ── dr5rujq ──[ dr5ruj% ]── dr5rujz │
 0 1 1 1        │        ◄──── scan neighbours ────►   │
 1 0 0 0        └──────────────────────────────────────┘
   ⋮                     one SEQUENTIAL read → return
```

- Sorting by geohash puts **nearby places next to each other** on disk or in memory.
- "Find everything in `dr5ruj`" = jump to the first match, then **read sequentially** until the prefix changes.
- Works in a **DB** (B-tree index) or in **Redis sorted sets** — Redis's `GEOADD` / `GEOSEARCH` store a 52-bit geohash as the sorted-set score.

```bash
# ➕ Extra: Redis geo commands (geohash in a sorted set under the hood)
GEOADD hotels 74.3587 31.5204 "hotel:42"
GEOSEARCH hotels FROMLONLAT 74.35 31.52 BYRADIUS 5 km ASC COUNT 20
```

## 5.7 ➕ Extra: Geohash pitfalls

| Pitfall | Explanation | Fix |
|---|---|---|
| **Edge effect** | Two points 10 m apart can sit on opposite sides of a cell border and share **no** prefix (e.g. across the equator or prime meridian) | Always query the cell **plus its 8 neighbours** |
| **Z-curve jumps** | The Z-order path makes big jumps between quadrants, so "close in the string" isn't always "close on the map" | Use S2's Hilbert curve (§6) for better locality |
| **Non-uniform cells** | Cells shrink in width toward the poles | Acceptable for most apps; S2 handles the sphere better |
| **Still fixed per level** | A level is still a fixed grid; dense areas still overflow | Quadtree (§7) adapts to density |

---

# 6. Algo #2 — Google S2 & Hilbert Curves

## 6.1 The idea in one picture

```mermaid
flowchart LR
    E["Sphere (Earth)"] -->|"project"| CU["Cube: 6 faces"]
    CU -->|"split each face recursively<br/>(quadtree, up to 30 levels)"| CELLS["Cells"]
    CELLS -->|"order along a Hilbert curve"| ID["64-bit cell ID"]
```

1. Project the sphere onto the **6 faces of a cube** (less distortion than a flat map).
2. Split each face recursively into 4 (like a quadtree), up to **level 30** (~1 cm² cells).
3. Number the cells in the order a **Hilbert curve** visits them.
4. Each cell becomes a **64-bit integer**. Nearby places → nearby integers.

## 6.2 Hilbert curves

A Hilbert curve is a **space-filling curve**: a single line that visits every cell of a grid exactly once without jumping.

```
 Order 1 (4 cells)       Order 2 (16 cells)
  2 ──── 3                6 ── 7    10 ── 11
  │      │                │    │     │     │
  │      │                5    8 ── 9     12
  1      4                │               │
                          4 ── 3   14 ── 13
                               │    │
                          1 ── 2   15 ── 16
```

- Each order repeats the basic **"U"** shape 4 times, with rotations and mirroring.
- **Key property:** consecutive numbers are always **adjacent cells** — the curve never teleports. Geohash's Z-curve does make jumps.

| Property | Z-order (geohash) | Hilbert (S2) |
|---|---|---|
| Consecutive IDs adjacent? | Not always (jumps between quadrants) | **Always** |
| Locality preservation | Good | **Better** |
| Encoding complexity | Simple bit interleaving | More complex (rotations) |

## 6.3 Querying S2: integer ranges

The board's 8×8 Hilbert grid (cells numbered 0–63) shows the trick. The places near the user fall into a few **contiguous runs** of numbers (e.g. 5–9, 53–58), so the query becomes a handful of `BETWEEN` range scans:

```sql
SELECT * FROM locations
WHERE (s2_cell_id BETWEEN 102434000 AND 102434999)
   OR (s2_cell_id BETWEEN 102438500 AND 102439200)
   OR (s2_cell_id BETWEEN 102450000 AND 102451000);
```

```
  Index on s2_cell_id (sorted 64-bit integers)
  ┌────────────────────────────────────────────────────┐
  │ … [■■■■■] ……… [■■■] …………………… [■■■■] …             │
  │    range 1      range 2          range 3           │
  └────────────────────────────────────────────────────┘
       Each range = one fast sequential RANGE SCAN
```

- **One contiguous range (`1 — 10`) = fast ✓.** Scattered single lookups = slow ✗.
- A region covering cells 1–7 is returned in one sweep.
- Board estimate: **500 M locations → ~15–20 ms** with range scans on an integer index.

## 6.4 Why integers beat strings

| | Geohash string | S2 64-bit integer |
|---|---|---|
| Storage | 12 bytes (12 chars) | 8 bytes |
| Comparison | String compare | One CPU instruction |
| Query | `LIKE 'prefix%'` | `BETWEEN a AND b` |
| Covering a circle | Cell + 8 neighbours | `RegionCoverer` returns a tight set of ranges |

> **➕ Extra:** In the S2 library, `S2RegionCoverer` takes a circle (cap) and returns a small set of cells of mixed levels that cover it tightly. Each cell maps to an ID range `[range_min, range_max]`. This is exactly what produces the 3 `BETWEEN` clauses above. Uber's **H3** is a similar idea using **hexagons**, which have uniform distances to all 6 neighbours.

---

# 7. Algo #3 — Quadtrees

## 7.1 Quad tree vs binary tree

```
     Quad tree              Binary tree
        ○                       ○
     ╱ ╱ ╲ ╲                  ╱   ╲
    ○ ○   ○ ○                ○     ○
                            ╱ ╲   ╱ ╲
  4 children per node      ○  ○  ○  ○
                         2 children per node
```

A quadtree node represents a **rectangle** of the map; its 4 children are its 4 quadrants (NW, NE, SW, SE).

## 7.2 Building it: split only where it's dense

**Rule: threshold = 500 locations per node.** If a node holds more than 500, split it into 4 and push its locations down.

```
 Step 1: world map, root empty      Step 2: >500 locations → split
 ┌─────────────────┐                ┌────────┬────────┐
 │                 │   root ○       │ ① • •  │ ② • •  │
 │                 │   empty        │   • •  │   •    │
 └─────────────────┘                ├────────┼────────┤
                                    │③•••••• │ ④ •  • │  ③ still > 500
 Step 3: split ③ again              │ •••••• │        │
 ┌────────┬────────┐                └────────┴────────┘
 │ ①  •   │ ②  • • │
 ├───┬────┼────────┤          Tree:          ○ (empty)
 │④  │ ⑤  │ ③  • • │                    ╱   │   │   ╲
 ├───┼────┤        │                   ①    ②   ○    ④      ← leaf nodes
 │⑥  │ ⑦  │        │                         ╱ │ │ ╲           hold locations
 └───┴────┴────────┘                        ⑤ ⑥ ⑦ ⑧
```

- **Internal nodes are empty** — they only hold 4 pointers.
- **Leaf nodes hold the locations** (≤ 500 each).
- Dense areas (downtown) get **deep, small** cells; empty areas (oceans, deserts) stay **shallow, large**.

```
 "half" splits, repeated only where needed:
 ┌──────────────────┬─────────┬────┬────┐
 │                  │         ├──┬─┤    │
 │                  │         ├──┼─┤    │
 │                  ├───┬──┬──┴──┴─┴────┤
 ├────┬────┬────────┼───┼──┼──┬─┬───────┤
 │    │    │        │   ├──┼──┼─┤       │
 │    ├──┬─┤        │   │  │  │ │       │
 └────┴──┴─┴────────┴───┴──┴──┴─┴───────┘
```

## 7.3 PR quadtree example (from the board)

```
 Space partition                     Tree structure
 ┌───────┬───────┬─────────────┐            [root]
 │ A     │ F     │        J    │     ╱      │     │       ╲
 │       │   G   │             │   [NW]    [NE]  [I,J]    [SE]
 ├──┬──┬─┼───────┤      I      │  ╱ │ │ ╲               ╱  │  │  ╲
 │B │C │ │ H     │             │ A [ ] F,G H         [K]  L  [ ]  T
 │  │ D│ │       │             │  ╱ │ │ ╲                  ╱ │ │ ╲
 ├──┴──┤ │       │             │ B [ ] C,D E               [ ] Q R S
 │  E  │ │       │             │                          ╱ │ │ ╲
 ├─────┴─┴───────┼──────┬──────┤                          M  N O  P
 │               │  K   │MNOP R│
 │               │  •←you│ Q  S│   Search for "near K":
 │               ├──────┼──────┤   walk root → SE → leaf K
 │               │  L   │   T  │   return K's neighbours
 └───────────────┴──────┴──────┘
```

## 7.4 Why the threshold matters

```
 threshold = 500
      ┌──────┐
      │  ○   │ ── max 500 locations per leaf
      └──────┘ ── no more hot grids / hot shards ✗
```

- Every leaf is **bounded**: a search never has to scan or sort 400 K items again (fixes Problem #2).
- The tree **resizes itself** as data is added (fixes Problem #3).
- The tree **is** the hierarchy (fixes Problem #4).
- Built for **high read QPS**: a read is a short pointer walk in memory.

---

# 8. Searching a Quadtree & Its Memory Footprint

## 8.1 How do you search?

```
 ┌────────────────────────┬─────────────────────────┐
 │        ✗               │                    ✗    │
 │                        │                         │
 ├────────────────────────┼──────┬───────┬──────────┤
 │        ✗               │  ④   │ ┌─┬─┐ │    ✗  ✓  │
 │                        │      │ │•│ │ │  (x, y)  │
 │                        ├──────┼─┴─┴─┘─┼──────────┤
 │                        │      │   ✗   │    ✗     │
 └────────────────────────┴──────┴───────┴──────────┘
   Walk from the root, at each level pick the quadrant containing
   (x, y). Discard the other 3 (✗). Stop at the leaf; return its
   ≤500 locations (and neighbouring leaves if you need more).
```

```mermaid
flowchart TB
    R["Root"] -->|"(x,y) in SE"| L1["Level 1: SE"]
    L1 -->|"(x,y) in NW"| L2["Level 2"]
    L2 -->|"…"| L3["…"]
    L3 --> LEAF["Leaf: ≤ 500 locations<br/>return nearby"]
```

## 8.2 Complexity

| Structure | Lookup cost |
|---|---|
| Binary tree / B-tree (base 2) | O(log₂ N) |
| **Quadtree** | **O(log₄ N)** |

```
log₄(500 M) = ln(500,000,000) / ln(4) ≈ 20.03 / 1.386 ≈ 14.5
→ about 14–15 levels (cycles of the loop)
```

> **➕ Extra:** Because each leaf holds up to 500 points, the real depth is closer to log₄(500 M ÷ 500) = log₄(1 M) ≈ 10 levels for a balanced tree. Dense cities will be deeper, oceans shallower. Either way it's a tiny number.

## 8.3 Turning cycles into time

```
for (i = 0 to 15) {
    pick the child quadrant that contains (x, y)
}
```

- A modern CPU core runs at **~1–2 GHz** = 1–2 billion cycles per second.
- 15 loop iterations over pointers that are **already in RAM** take **nanoseconds to microseconds**.
- Even after collecting and ranking ~500 candidates, the whole search lands around **~1 ms**.

> That's the **"magic"**: 150 ms → 1 ms, simply by using the right data structure in memory.

## 8.4 Memory calculation

**Per location (stored in leaves):**

| Field | Size |
|---|---|
| latitude | 8 B |
| longitude | 8 B |
| location_id | 8 B |
| **Total** | **24 B** |

```
Data in leaves = 500 M × 24 B = 12 GB     (same as the grid approach)

# of leaf nodes = 500 M ÷ 500 (threshold) = 1 Million non-empty leaves

Quadtree overhead (internal nodes):
  internal nodes ≈ leaves ÷ 3 ≈ 1 M ÷ 3 ≈ 333 K
  each internal node = 4 pointers × 8 B = 32 B
  overhead ≈ 333 K × 32 B ≈ 10–12 MB   ≪ 12 GB  ✓
```

> **Why ÷ 3?** In a tree where every internal node has exactly 4 children, `#internal = (#leaves − 1) ÷ 3`. The structure is almost free; the data dominates.

> **Board note:** quadtrees are good at **empty space** — an empty ocean is one big leaf, not millions of empty grid keys.

---

# 9. Approach #4 — Quadtree in Server Memory

## 9.1 Architecture

```mermaid
flowchart LR
    U["Users<br/>100,000 QPS"] --> LB["Load Balancer"]
    LB --> BE1["Backend 1<br/>[Quadtree 12 GB in RAM]"]
    LB --> BE2["Backend 2<br/>[Quadtree 12 GB in RAM]"]
    BE1 -->|"top-10 loc_ids → details"| RR[("Read replicas (R)")]
    BE2 --> RR
    W["Vendor writes<br/>~3 QPS"] --> P[("Primary (P)")]
    P --> RR
```

```
           ┌──────────────────────┐
     ┌────►│ BE  [QT 12 GB]       │──── (R) read details
     │     │  • 500 locations      │
 ┌──┴─┐   │  • top-10 → O(1)      │
 │ LB │   │  • loc_ids ✓          │──(W)──► [P] primary
 └──┬─┘   └──────────────────────┘         │
     │     ┌──────────────────────┐         ▼
     └────►│ BE  [QT 12 GB]       │──── (R) replicas
           └──────────────────────┘
```

**Read path:**
1. LB sends the request to any backend.
2. Backend walks its **in-process quadtree** (no network hop) → ~500 candidates.
3. Picks the **top 10** (see §15 for ranking).
4. Fetches details for those 10 `location_id`s from a **read replica**.

**Write path:** vendor changes (~3 QPS) go to the **primary DB**; quadtrees are refreshed from it (§14).

## 9.2 How many cores now?

Using `# cores = QPS × service time × 1.5`:

| Scenario | Service time | Calculation | Cores | Servers |
|---|---|---|---|---|
| ① Best case | 1 µs | 100,000 × 0.000001 × 1.5 | **0.15** | 1 (2 for redundancy) |
| ② Optimistic ✓ | 1 ms | 100,000 × 0.001 × 1.5 | **150** | ~19 (8-core) |
| ③ Worst case | 10 ms | 100,000 × 0.01 × 1.5 | **1,500** | ~188 (8-core) |

Compare with the **22,500 cores** at 150 ms (§2.1):

```
 22,500 cores  ──►  150 cores      → 150× fewer servers
 562,000 USD/mo ──► ~4,000 USD/mo  (rough, at ~100 USD/server)
```

---

# 10. The Memory Problem & Approach #5 — Sharding

## 10.1 The memory problem

```
 12 GB ────(~20 % growth per year)────► 25 GB

 ┌──────────────────────┐        ┌──────────────────────┐
 │ BE  [16 GB RAM]      │   ?    │ BE  [QT 12 GB → 25]  │
 │ QT barely fits       │        │ doesn't fit anymore  │
 └──────────────────────┘        └──────────────────────┘
                 └──────► Horizontal scale
```

Buying ever-bigger machines (vertical scaling) has a ceiling and gets expensive. The answer is **horizontal scaling**: split the quadtree across machines.

## 10.2 Approach #5 — Sharding by region

```mermaid
flowchart LR
    U["Users"] --> RLB["Regional LB<br/>(routes by user location)"]
    RLB --> ALB["Asia LB"]
    RLB --> ULB["US LB"]
    RLB --> OLB["Others LB"]
    ALB --> A1["BE [QT Asia ~5–12 GB]"]
    ALB --> A2["BE [QT Asia]"]
    ULB --> U1["BE [QT US ~4 GB]"]
    ULB --> U2["BE [QT US]"]
    OLB --> O1["BE [QT Others ~2 GB]"]
    OLB --> O2["BE [QT Others]"]
    P[("Primary DB")] --> QB["Quadtree Builder<br/>(builds one tree per region)"]
    QB -.-> A1 & A2 & U1 & U2 & O1 & O2
```

- Each shard holds the quadtree for **one region**; each region has replicas for QPS and availability.
- A **Quadtree Builder** reads from the primary DB and builds the per-region trees (Asia, US, Others).
- Each backend now needs only **2–12 GB** instead of 25 GB.

## 10.3 Problems with regional sharding

| Problem | Explanation |
|---|---|
| **Hot shard** | Asia has far more locations and users than "Others" → uneven load |
| **Scalability → complex management** | As a region grows, you must split it again |

**Example — splitting Pakistan:**

```
                  ┌──────────────┐
             ┌───►│ ISB   7 GB   │◄── Islamabad users
 ┌────────┐  │    └──────────────┘
 │  Pak   │──┼───►┌──────────────┐
 │ 25 GB  │  │    │ LHR   7 GB   │◄── Lahore users
 └────────┘  │    └──────────────┘
             └───►┌──────────────┐
                  │ Other 8 GB   │◄── everyone else
                  └──────────────┘

 Shard ──► solves Memory ──► via horizontal scale
```

> **Takeaway:** sharding fixes memory, but **manual geographic sharding** creates hot shards and operational pain. The next idea — **scatter & gather** — lets us shard by size instead of by geography.

---

# 11. Parallel Processing: CPU vs GPU, CUDA

The lecture used an image-processing example to introduce the idea of **splitting work across many workers**.

## 11.1 The problem: one CPU, one big job

```
 ┌──────────────┐   Black & White    ┌──────────────┐
 │              │ ─────────────────► │ ▀▀▀▀         │
 │  Image 1 GB  │        CPU         │   1 sec      │
 │              │                    │  (1 CPU)     │
 └──────────────┘                    └──────────────┘
                                     few sec → mins
```

One CPU converts the image pixel by pixel. A big image takes **seconds to minutes**.

## 11.2 GPUs: thousands of simple cores

```
 ┌───┬───┬───┬───┬───┐
 │ ① │ ② │ ③ │ ④ │ ⑤ │     # CPUs = 1,000
 ├───┼───┼───┼───┼───┤
 │ ⑥ │   │   │   │   │     time = 1 sec ÷ 1,000 = 1 ms
 ├───┼───┼───┼───┼───┤
 │   │   │   │ ⑧ │ ⑨ │     Processing fast — but needs
 └───┴───┴───┴───┴───┘     more resources
        1 GB image split into tiles, one core per tile
```

| | CPU | GPU |
|---|---|---|
| Cores | A few (4–64), powerful | **Thousands**, simple |
| Good at | Complex, branching, sequential logic | The **same simple operation on lots of data** |
| Example | Running your backend | Image filters, ML training, matrix math |

**CUDA** is NVIDIA's platform for programming GPU cores:

| Card | CUDA cores (approx.) |
|---|---|
| RTX 3080 | ~8,700 (board: ~8,000 `~`) |
| RTX 4080 | ~9,700 (board: ~10,000 `~`) |

## 11.3 The GPU workflow = Scatter & Gather

```
 ┌───────┐ ① Distribute    ┌───────────────┐ ② Fetch chunk ┌─────────────────┐
 │ CPU   │ ──(latency)───► │ Shared memory │ ────────────► │ GPU cores       │
 │ 1 GB  │                 │    24 GB      │               │ [1] [2] [3] [4] │
 └───────┘                 │               │ ◄──────────── │ ③ Process       │
     ▲                     │  ▢▢▢▢▢▢       │ ④ Save result └─────────────────┘
     │ ⑤ Collect           └───────────────┘
 ┌───────┐
 │ CPU   │ → B/W image
 └───────┘
```

```mermaid
sequenceDiagram
    participant CPU
    participant MEM as Shared memory (24 GB)
    participant GPU as GPU cores (×1000s)
    CPU->>MEM: ① Distribute the 1 GB image
    GPU->>MEM: ② Each core fetches its chunk
    GPU->>GPU: ③ Process chunk in parallel
    GPU->>MEM: ④ Save results to shared memory
    CPU->>MEM: ⑤ Collect the finished image
```

> **This pattern has a name: Scatter & Gather.** Split the work (scatter), process in parallel, combine the results (gather). Note the cost: moving data (step ①) adds latency, so it only pays off when the parallel work is large.

---

# 12. Scatter & Gather Applied to Proximity Search

## 12.1 The idea

Instead of sharding by geography, split the quadtree into **many small shards** (any split that keeps each one small), and let an **aggregator** ask all relevant shards at once.

```
                       ┌──────────────┐
                ┌─────►│ shard  1 GB  │ ✗ (nothing nearby)
                │      └──────────────┘
                ├─────►┌──────────────┐
 ┌───────────┐  │      │ shard  2 GB  │ ✗
 │ Aggregator│──┤      └──────────────┘
 │  node     │  ├─────►┌──────────────┐
 │ (ISB user)│  │      │ shard  3 GB  │ ≡ results
 │    ⊙      │◄─┤      └──────────────┘
 └───────────┘  ├─────►┌──────────────┐
                │      │ shard 0.5 GB │ ≡ results
                │      └──────────────┘
                └─────►┌──────────────┐
                       │ shard  5 GB  │ ✗
                       └──────────────┘
   Scatter (red) the query → Gather (blue) the partial results
```

Each shard searches its own quadtree in **< 1 ms** (µs to ns), so asking several shards in parallel is still fast. Those are **high-throughput nodes**.

## 12.2 Architecture

```mermaid
flowchart LR
    U["Users"] --> LB["Load Balancer"]
    LB --> AG1["Aggregator 1"]
    LB --> AG2["Aggregator 2"]
    LB --> AG3["Aggregator 3"]
    AG1 & AG2 & AG3 --> S1["BE shard 1<br/>[QT 8 GB]"]
    AG1 & AG2 & AG3 --> S2["BE shard 2<br/>[QT 4 GB]"]
    AG1 & AG2 & AG3 --> S3["BE shard 3<br/>[QT 8 GB]"]
    AG1 & AG2 & AG3 --> S4["BE shard 4<br/>[QT 4 GB]"]
    POOL[("loc_id pool<br/>P + replicas")] --> QB["Quadtree Builder"]
    QB -.-> S1 & S2 & S3 & S4
```

**Quadtree Builder** assigns each shard its own pool of locations:

```
BE_1 : [ loc …, loc …, loc … ]   ← pool for shard 1
BE_2 : [ loc …, loc … ]
BE_3 : [ loc …, loc …, loc … ]
  ⋮
```

## 12.3 Request flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Aggregator
    participant S1 as Shard 1
    participant S2 as Shard 2
    participant S3 as Shard 3
    participant DB as Read replica
    C->>A: search(x, y, R)
    par scatter
        A->>S1: search(x, y, R)
        A->>S2: search(x, y, R)
        A->>S3: search(x, y, R)
    end
    S1-->>A: top-k partial
    S2-->>A: top-k partial
    S3-->>A: (empty)
    A->>A: gather: merge + rank → top 10
    A->>DB: details for 10 loc_ids
    A-->>C: results
```

## 12.4 Why this beats geographic sharding

| | Geographic shards (§10) | Scatter & gather |
|---|---|---|
| Shard size | Uneven (Asia ≫ Others) | **Even** — you choose the size |
| Hot shards | Yes | Load spreads across all shards |
| Adding capacity | Re-split a region manually | Add shards; builder rebalances pools |
| Query cost | 1 shard | N shards in parallel (cheap: each < 1 ms) |
| New risk | — | **Tail latency** from slow shards (see §16) |

> **➕ Extra:** If shards *are* split by geography (e.g. by S2 cell ranges), the aggregator can **prune** and only ask the shards whose area overlaps the search circle. Elasticsearch, Google Search and most distributed databases use exactly this scatter-gather pattern.

---

# 13. Big Data Analysis: Hadoop & Spark

Scatter & gather isn't only for search. The same idea powers **big data analytics**.

```
                 ┌──────┐
                 │  ≡   │
   ┌──────┐      └──┬───┘        ┌──────┐
   │  ─   │◄────┐   │      ┌────►│  ≡   │ avg age
   └──────┘     │ ┌─┴──────┴┐    └──────┘
   ┌──────┐     └─┤Coordina-├───►┌──────┐
   │  ≡   │◄──────┤  tor    │    │  ≡   │ avg age
   └──────┘       │ 200 TB  ├───►└──────┘
   ┌──────┐     ┌─┤         │    ┌──────┐
   │  ≡   │◄────┘ └─┬─────┬─┘───►│  ≡   │ avg age
   └──────┘         │     │      └──────┘
                ┌───┴┐  ┌─┴──┐
                │ ≡  │  │ ≡  │
                └────┘  └────┘
```

**Example:** "What is the average age of 200 TB of users?"

1. Split the 200 TB into chunks stored on many nodes.
2. **Map / scatter:** each node computes `(sum_of_ages, count)` for its chunk.
3. **Reduce / gather:** the coordinator adds them up: `avg = Σsum ÷ Σcount`.

> Careful: you can't just average the averages — chunks have different sizes. Send `(sum, count)` pairs.

| Tool | What it is |
|---|---|
| **Hadoop** (HDFS + MapReduce) | Distributed storage + batch compute on disk |
| **Spark** | Distributed compute, mostly in memory → much faster for iterative jobs |

> **Hadoop / Spark = distributed compute + storage.** The data is too big for one machine, so you bring the computation to where the data lives.

---

# 14. Vendor Adds a New Location: Quadtree Updates & Availability

## 14.1 How often do writes happen?

```
Vendor adds an apartment ──► verification (24–72 h) ──► Primary DB ──► QT update
```

- New listings are **verified** before going live (24–72 hours). There is no need for a write to appear in search within milliseconds.
- Write rate is tiny: **~3 QPS** (vs 100,000 read QPS).
- So **don't update the in-memory quadtree on every write** (✗ 3 QPS of tree mutations on every replica). Rebuild in batches instead.

## 14.2 Nightly rebuild

```
            ┌──────────────┐
      ┌────►│ BE [QT] ✗    │◄──┐  rebuild at 12:30 AM
 ┌──┐ │     └──────────────┘   │  (low traffic)
 │LB├─┤                        │
 └──┘ │     ┌──────────────┐   │      ┌──────────────────────┐
      └────►│ BE [QT 8 GB] │◄──┴──────│ Tool: 500 M locations│
            └──────────────┘          │ + inserts (cheap)    │
                                      └──────────────────────┘
```

A builder job reads all locations from the DB and constructs a fresh quadtree, e.g. once a night at **12:30 AM** when traffic is lowest.

## 14.3 Availability during the rebuild (blue/green swap)

Problem: rebuilding takes **~10 minutes**. If a backend stops serving while it rebuilds, availability drops.

**Solution: build new nodes alongside old ones, then switch traffic.**

```
 Phase 1: old nodes serve, new nodes build          Phase 2: switch
 ┌──┐ ──►[old] serving                              ┌──┐ ✗ [old]
 │LB│ ──►[old] serving                              │LB│ ✗ [old]
 └──┘                                               └──┘ ──►[new 8 GB]
       [new 8 GB] ◄── build from DB                      ──►[new 8 GB]
                      (500 M + 1 locations:
                       loc_id, lat, long)
```

```mermaid
sequenceDiagram
    participant LB
    participant Old as Old nodes (serving)
    participant New as New nodes
    participant DB as Primary DB
    Note over Old: keep serving traffic
    New->>DB: read 500M + new locations
    New->>New: build quadtree (~10 min)
    New-->>LB: health check OK
    LB->>New: switch traffic
    LB--xOld: drain & shut down
```

> **Takeaway:** the system stays **available** the whole time; new listings appear after the next rebuild. That trade-off is fine because the business already waits 24–72 h to verify them.

> **➕ Extra:** If you need fresher data, add a small **delta index**: new locations go into a tiny in-memory list that every query also checks, and the next full rebuild folds them in.

---

# 15. Ranking & Caching Popular Searches

## 15.1 Ranking the ~500 candidates

The leaf returns up to 500 nearby places. The user wants the **top 10** (e.g. by max average rating).

**Option A — fetch scores from the DB:** look up 500 IDs → sort → top 10. That's 500 lookups per search: slow.

**Option B (board) — store ranking fields in the leaf itself:**

```
 Leaf entry: { loc_id, long, lat, avg_rating (4 B), sponsored (bool) }

 ┌───────────────┐
 │  • • •        │      sort by avg score / rating
 │  • • •   500  │ ───────────────────────────────► Top 10 → DB (details only)
 │   • •         │
 └───────────────┘
```

- Adding ~5 bytes per entry (4 B rating + 1 B flag) costs 500 M × 5 B ≈ **2.5 GB** more RAM, but removes 500 DB lookups per search.
- Picking the top 10 of 500 is trivial: a **heap of size 10** does it in O(500 · log 10).

```python
# ➕ Extra: top-k selection with a heap
import heapq
top10 = heapq.nlargest(10, candidates, key=lambda c: (c.sponsored, c.avg_rating))
```

## 15.2 Popular searches → cache

```
 Popular: "Paris" during the Olympics → huge spike of identical searches

 ┌───────────┐   finds popular   ┌──────────────┐
 │ Analytics │ ────────────────► │ Cache        │
 └───────────┘   searches        │ "Paris" → ≡  │ cached results
                                 └──────────────┘
```

- **Analytics** identifies the most popular searches (cities, events).
- Their results are **pre-computed and cached**, so the spike never reaches the quadtree shards.

---

# 16. Tail Latency & Straggler Nodes

## 16.1 The problem with scatter & gather

```
              ┌────────┐
         ┌───►│ BE     │  1 ms
 ┌─────┐ │    └────────┘
 │ Agg │─┼───►┌────────┐
 │     │ │    │ BE     │  slow / down → 1 sec
 └─────┘ │    └────────┘
 timeout └───►┌────────┐
              │ BE     │  1 ms
              └────────┘
```

**The aggregator must wait for the slowest shard.** If one shard takes 1 sec, the response takes 1 sec.

```
Trade-off:  Response = 1 sec
            Target P(99) = 150 ms
            Actual  P(99) = 2 sec  ✗
```

A node that's much slower than its peers is called a **straggler node**.

## 16.2 Why it gets worse as you add nodes

If each node is slow **1 %** of the time, the chance that **at least one** of N nodes is slow on a given request is:

```
P(request is slow) = 1 − (0.99)^N
```

| Nodes (N) | P(at least one straggler) |
|---|---|
| 1 | 1 % |
| 10 | 9.6 % |
| 50 | 39.5 % |
| 100 | **63.4 %** |

```
 1 node slow 1 % of the time ──► with many nodes,
 most requests hit a straggler ──► P(99) = 2 sec
 # nodes ──► ∞  ⇒  P(slow) ──► 100 %
```

> **Lesson:** in a fan-out system, the **tail latency of one node becomes the typical latency of the whole system.** This is from Google's famous paper *"The Tail at Scale"* (Dean & Barroso).

## 16.3 ➕ Extra: Mitigations

| Technique | How it works |
|---|---|
| **Timeouts + partial results** | Wait at most ~X ms; return what you have. For "nearby hotels", 9 of 10 shards is usually fine. |
| **Hedged requests** | If a shard hasn't answered by its P95 time, send the same request to a **replica**; take whichever answers first. |
| **Replicas per shard** | Each shard has 2–3 copies so a slow or dead node can be skipped. |
| **Fewer, bigger fan-outs** | Prune shards that can't contain results (geo-aware routing). |
| **Health-based routing** | Stop sending traffic to nodes with rising latency. |

---

# 17. CAP Theorem

## 17.1 Definitions

In a **distributed system**, you can guarantee at most two of these three during a network failure:

| Letter | Property | Meaning |
|---|---|---|
| **C** | Consistency | Every read returns the **latest** write (or an error) |
| **A** | Availability | Every request gets a **non-error** response (e.g. 99.9 % uptime), even if it might be stale |
| **P** | Partition tolerance | The system keeps working even when the network between nodes fails |

## 17.2 The board's example

```
 ┌─────────────────┐   sync ✗   ┌─────────────────┐
 │ node A          │ ◄────────  │ node B          │
 │ user_id: 1      │  (network  │ user_id: 2      │
 │ bal = 1000      │   broken)  │ bal = 1000      │
 └─────────────────┘            │      ↓          │
          ▲                     │   2000 (update) │
          │                     └─────────────────┘
   Client asks node A: "user's balance = ?"
```

The update to 2000 reached node B, but the network between A and B is down (**partition**). A client asks node A. Node A must choose:

| Choice | What node A does | Good for |
|---|---|---|
| **CP** (consistency) | Return an **error** ("try again later") | Banking, payments, inventory |
| **AP** (availability) | Return **bal = 1000** (stale) | Social media (an old post is fine), feeds, hotel search |

```mermaid
flowchart TB
    P["Network partition happens"] --> Q{"Node A gets a read"}
    Q -->|"Choose C"| C["Refuse / error<br/>(no stale data)"]
    Q -->|"Choose A"| A["Answer with what it has<br/>(possibly stale)"]
    C --> CB["e.g. bank balance"]
    A --> AS["e.g. social media feed"]
```

## 17.3 Why not all three?

```
 CAP ──► only a single node
```

- Partitions **will** happen in any real network, so **P is not optional** for a distributed system.
- The real choice is **CP vs AP** during a partition.
- A **single node** can be "CA" only because it has no network between nodes — but it's a single point of failure.

> **For our proximity search:** showing a hotel list that's a few minutes stale is fine → choose **AP**. For the **payment** at checkout → choose **CP** (and use idempotency, §18).

> **➕ Extra — PACELC:** even with **no** partition (**E**lse), you trade **L**atency vs **C**onsistency. Cassandra is PA/EL (available, low-latency); a traditional single-primary SQL DB is PC/EC.

---

# 18. Idempotency (At-Least-Once vs Exactly-Once)

## 18.1 The double-payment problem

```
 ┌──────────────┐            ┌──────┐
 │ Pay Now      │ ─────────► │ BE   │ ──── Process (charges card) ✓
 │ Order Now    │ ✗ ◄─ ack ─ │      │
 │ Book Now     │  (lost)    └──────┘
 └──────────────┘                ▲
        │  Retry (user taps again │
        └─────────────────────────┘ ──── Process again ✗  DOUBLE PAY
```

- The backend **processed** the payment, but the **acknowledgement was lost** (timeout, network drop).
- The frontend (or the user) **retries** → the payment is processed **twice**.

| Delivery guarantee | Meaning |
|---|---|
| **At-most-once** | Never retry; might lose the request |
| **At-least-once** | Retry until acknowledged; might **duplicate** |
| **Exactly-once** | Effect happens once — achieved as **at-least-once delivery + idempotent processing** |

**Idempotent** = doing it twice has the same effect as doing it once.

## 18.2 Idempotency key (a global key)

The client generates a **unique key** (e.g. `ABC`, usually a UUID) **once per user intent** and sends it with every retry.

```
 ┌──────────┐  key = ABC   ┌──────┐  1st time: process ──► store ABC: Complete
 │ Pay Now  │ ───────────► │ BE   │
 │          │  ✗ ack lost  │      │
 │          │  retry (ABC) │      │  2nd time: "ABC already Complete"
 │          │ ───────────► │      │  ──► return stored result, DON'T charge again
 └──────────┘  ◄──── OK ── └──────┘
```

Store the key's **status** in Redis or the DB:

```
ABC : Pending  ──► Complete
          └──────► Error
```

```mermaid
stateDiagram-v2
    [*] --> Pending: first request with key ABC
    Pending --> Complete: payment succeeded
    Pending --> Error: payment failed
    Complete --> Complete: retry → return saved response
    Error --> Pending: retry allowed (new attempt)
```

## 18.3 The race condition: concurrent retries

```
 Pay Now ──①──► ABC ┐
         ──②──► ABC ├──► BE checks Redis: "ABC exists?"
         ──③──► ABC │      all 4 see "no" at the same instant
         ──④──► ABC ┘      ──► all 4 process ──► MULTIPLE PAY ✗
```

A "check, then insert" is **not atomic**. Four requests arriving together can all pass the check.

**Fix: claim the key atomically** using a **unique** constraint:

```
 ① insert ABC  ──► succeeds ✓ (this request owns the payment)
 ② insert ABC  ──► fails (duplicate)
 ③ insert ABC  ──► fails
 ④ insert ABC  ──► fails
```

```sql
-- Option 1: database unique constraint
CREATE TABLE idempotency_keys (
    idem_key    VARCHAR(64) PRIMARY KEY,   -- unique!
    status      VARCHAR(16) NOT NULL,      -- PENDING / COMPLETE / ERROR
    response    JSONB,
    created_at  TIMESTAMP DEFAULT now()
);

INSERT INTO idempotency_keys (idem_key, status) VALUES ('ABC', 'PENDING');
-- 1 request succeeds; the rest get a duplicate-key error
```

```bash
# Option 2: Redis atomic "set if not exists" with an expiry
SET idem:ABC PENDING NX EX 86400
# returns OK for the first caller, nil for everyone else
```

```python
# ➕ Extra: the full handler pattern
def pay(request):
    key = request.headers["Idempotency-Key"]
    if not claim(key):                         # atomic INSERT / SET NX
        rec = get_record(key)
        if rec.status == "COMPLETE":
            return rec.response                # replay the saved result
        return error(409, "In progress, retry later")
    try:
        result = charge_card(request)
        save(key, "COMPLETE", result)
        return result
    except PaymentError as e:
        save(key, "ERROR", str(e))
        raise
```

## 18.4 Bank example (Askari) — key from a hash of the transaction

```
 ① Umar ──► Ali   60,000   "Rent"   ──► Error (timeout)
      │
      └─ hash(U→A, 60,000, Rent) = Key_A

 ② If you retry with Key_A ──► "Error: Duplicate"
      (the bank already recorded Key_A)

 ③ Reversal generated:  −60,000  then  +60,000
      (the failed/uncertain transfer is rolled back)

 ④ Retry with Key_A ──► Successful
```

- The key here is derived from a **hash of the transaction's fields** (sender, receiver, amount, purpose), so the same transfer always produces the same key.
- If the first attempt is in an unknown state, the bank **reverses** it, and only then can the same key go through again.

> **➕ Extra:** Hash-derived keys have a downside: two **legitimate** identical transfers (rent paid twice in one month on purpose) collide. That's why APIs like Stripe use a **client-generated UUID per intent**, not a hash.

## 18.5 Multi-step flows: one key per step

```
 Reserve ──(Key 2)──► Book Now ──(Key)──► Pay Now ──(Key)──► BE
```

Each step of a booking flow (reserve the room, book it, pay) gets **its own** idempotency key, so retrying one step never repeats another.

## 18.6 Related: short-URL keys

The board noted *Shorty → URL → Base64*: a URL shortener also generates **unique keys** (encoded in base62/base64) and must avoid collisions with the same atomic-insert technique.

> **Board note:** even at **~2 write QPS**, concurrency matters. Low traffic does not mean no race conditions — a single user double-tapping is enough.

---

# 19. Choosing a Database: The Landscape

```
            ┌──────────────────────────────────────────────┐
            │  Postgres (SQL) · Oracle SQL                 │
            │  DynamoDB · MongoDB · Cassandra               │
            │  Elasticsearch / Solr                        │
            │  InfluxDB · Azure Cosmos DB                  │
            └──────────────────────────────────────────────┘
                 ▲
                 │ "Advanced" — Postgres can do a lot
                 │ (JSON, full-text, PostGIS, extensions)
```

| Database | Type | Pick it when… |
|---|---|---|
| **PostgreSQL / Oracle / MySQL** | Relational (SQL) | You need joins, transactions, strong consistency. **Default choice.** |
| **MongoDB** | Document | Flexible, nested JSON documents |
| **DynamoDB** | Key-value / wide-column (managed) | Predictable key lookups at massive scale, serverless |
| **Cassandra** | Wide-column | Very high **write** throughput, multi-region, always-on |
| **Elasticsearch / Solr** | Search engine | Full-text search, autocomplete, geo queries |
| **InfluxDB** | Time-series | Metrics, IoT sensor data |
| **Azure Cosmos DB** | Multi-model (managed) | Global distribution with tunable consistency |
| **Graph DB (Neo4j)** | Graph | Deep relationship queries |

## 19.1 When do you need a graph database?

```
  A ──relation── B          emp ──has── score       (SQL join: fine)

  "Friends of friends of friends … 14 hops away?"
   (14) graph query ──► in SQL = 14 self-joins ──► painful
                    ──► in a graph DB = natural traversal
```

- One or two relationships: SQL joins handle it.
- **Many hops** (social networks, fraud rings, recommendations) → a **graph DB**.

> **Board advice:** start with **SQL (Postgres)**; move to a specialised store (Mongo, Cassandra, graph) only when a concrete requirement forces you to.

---

# 20. Apache Cassandra

## 20.1 The ring and the partition key

Cassandra is a **distributed NoSQL** database. Nodes form a **ring**, and each row is placed on a node based on its **partition key**.

```
 Table (partition key = COUNTRY)          Distributed on the ring
 ┌─────────┬─────────────┬────────────┐
 │ COUNTRY │ CITY        │ POPULATION │         [USA: New York, LA]
 ├─────────┼─────────────┼────────────┤               ●
 │ USA     │ New York    │ 8,000,000  │   [DE]  ●         ●  [FR: Paris, Toulouse]
 │ USA     │ Los Angeles │ 4,000,000  │
 │ FR      │ Paris       │ 2,230,000  │   [UK]  ●  ring   ●  [JP: Tokyo]
 │ DE      │ Berlin      │ 3,350,000  │
 │ UK      │ London      │ 9,200,000  │  [AU,IN] ●       ●  [CA: Toronto, Montreal]
 │ AU      │ Sydney      │ 4,900,000  │
 │ …       │ …           │ …          │
 └─────────┴─────────────┴────────────┘
   All rows with the same partition key live together on the same node.
```

- The partition key is **hashed** (Murmur3) to a token; each node owns a range of tokens (**consistent hashing**).
- Adding a node only moves the keys from its neighbours, not the whole dataset.
- **Choose the partition key carefully:** "USA" holding far more data than "LUX" creates a hot partition.

## 20.2 Replication & tunable consistency

```
            ┌────────┐
 Client ──► │Coordin-│──► replica 1 ✓
        ◄── │ator    │──► replica 2 ✓     RF = 3
            │ node   │──► replica 3        CL = QUORUM (2 of 3)
            └────────┘
```

- **RF (replication factor) = 3:** every row is stored on 3 nodes.
- Any node can be the **coordinator** for a request.
- **CL (consistency level) = QUORUM:** the coordinator waits for a majority, ⌊3/2⌋ + 1 = **2** replicas.

| Consistency level | Waits for | Trade-off |
|---|---|---|
| ONE | 1 replica | Fastest, may read stale data |
| QUORUM | majority (2 of 3) | Balanced |
| ALL | every replica | Strongest, fails if any replica is down |

> **Rule:** if `R + W > RF` (e.g. QUORUM writes + QUORUM reads: 2 + 2 > 3), every read overlaps the latest write → strong consistency.

## 20.3 Multi-cloud / multi-region

```
  ┌──────────────┐ ◄────────► ┌──────────────┐
  │ Azure ring   │            │ AWS ring     │
  │ (PAK, USA…)  │            │              │
  └──────┬───────┘            └──────┬───────┘
         │          ╲      ╱         │
  ┌──────┴───────┐   ╲    ╱   ┌──────┴───────┐
  │ Google Cloud │ ◄────────► │ On-premises  │
  │ ring         │            │ ring         │
  └──────────────┘            └──────────────┘
```

A single Cassandra cluster can span **data centres and clouds** — no single primary, every DC accepts writes.

## 20.4 What Cassandra is not good at

| ✗ | Why |
|---|---|
| **Relations / joins** | No joins; you model one table **per query** (denormalise) |
| Ad-hoc queries | You must query by the partition key |
| Multi-row transactions | Only lightweight transactions (Paxos), which are slow |

| ✓ Great for | |
|---|---|
| **Writes** | Very high write throughput (LSM tree, §21) |
| Availability | AP system, no single point of failure |
| Time-series, logs, messages, IoT | Append-heavy workloads |

---

# 21. LSM Trees vs B-Trees

## 21.1 Side by side

```
        LSM-Tree (writes)                       B-Tree (reads)
 ┌───────────────────────────┐        ┌───────────────────────────────┐
 │ Level 0                   │        │ Level 0   [200 | ref | 300]   │
 │ SSTable①      SSTable②    │        │             ╱          ╲      │
 │ key11 11      key11 14    │        │ Level 1  [210|230]  [320|350] │
 │ key12 12      key12 15    │        │            │            │     │
 │ key13 13      key14 16    │        │ Level 2  [215|221]  [355|360] │
 │    ╲ merge   ╱ merge      │        │           11  12     13  14   │
 │ Level 1 (sorted)          │        │                               │
 │ key11 14 ← newest wins    │        │ update data IN PLACE          │
 │ key12 15                  │        │                               │
 │ key13 13                  │        │                               │
 │ key14 16                  │        │                               │
 └───────────────────────────┘        └───────────────────────────────┘
 Elasticsearch, Cassandra,            Oracle, MySQL, PostgreSQL,
 ScyllaDB, RocksDB, InfluxDB,         MongoDB, Azure Cosmos DB,
 SingleStore                          Timescale
```

## 21.2 How an LSM tree writes

```mermaid
flowchart LR
    W["Write"] --> CL["Commit log<br/>(append, for durability)"]
    W --> MT["Memtable<br/>(sorted, in RAM)"]
    MT -->|"full → flush"| L0["SSTable on disk<br/>(immutable, sorted)"]
    L0 -->|"compaction:<br/>merge, keep newest"| L1["Bigger SSTable"]
```

**Append only** — the board's balance example:

```
 bal = 1000   ─┐
 bal = 2000    ├─ appended, never overwritten in place
 bal = 3000   ─┘

 Compaction later merges files and keeps only bal = 3000.
```

**Reading** a key means checking the memtable, then SSTables **newest to oldest**, until you find it:

```
 Read(key1) ──► [key1?] [key1?] [ ] ──► [ ] [key1 ✓ updated] [ ]
                                           └── return the newest version
```

> **➕ Extra:** **Bloom filters** let a read skip SSTables that definitely don't contain the key, which keeps LSM reads acceptable.

## 21.3 Comparison

| | LSM tree | B-tree |
|---|---|---|
| Write | **Fast** — sequential appends | OK — random in-place updates, page splits |
| Read | OK — may check several files | **Fast** — one path from root to leaf |
| Updates | New version appended; old removed by compaction | Overwritten in place |
| Space | Temporary duplicates until compaction | Some empty space in pages |
| Typical DBs | Cassandra, RocksDB, ScyllaDB, InfluxDB | PostgreSQL, MySQL, Oracle |

```
 LSM:   Writes → fast    Reads → OK
 B-tree: Reads → fast    Writes → OK
```

---

# 22. Row Stores vs Column Stores (Analytics)

```
   Row store (OLTP)                  Column store (OLAP / analytics)
 ┌─────────────────────────┐         ┌───┐ ┌───┐ ┌───┐ ┌───┐
 │ id | name | age | city  │ row 1   │ i │ │ n │ │ a │ │ c │
 ├─────────────────────────┤         │ d │ │ a │ │ g │ │ i │
 │ id | name | age | city  │ row 2   │   │ │ m │ │ e │ │ t │
 ├─────────────────────────┤         │   │ │ e │ │   │ │ y │
 │ id | name | age | city  │ row 3   └───┘ └───┘ └───┘ └───┘
 └─────────────────────────┘          each column stored together
```

| | Row store | Column store |
|---|---|---|
| Stores | Whole rows together | Each column together |
| Good at | Fetch/update one record (`SELECT * WHERE id = 7`) | Aggregate one column over billions of rows (`AVG(age)`) |
| Compression | Moderate | **Excellent** (similar values side by side) |
| Examples | PostgreSQL, MySQL | ClickHouse, Redshift, BigQuery, Snowflake, Parquet files |

> `AVG(age)` over 200 TB in a column store reads **only the age column**, not every field of every row. That's why analytics systems are columnar.

**Recommended reading from the board:**
- 📘 *Database Internals* — Alex Petrov (how storage engines, B-trees and LSM trees work)
- 📗 *Designing Data-Intensive Applications (DDIA)* — Martin Kleppmann (the system design bible)

---

# 23. Final Architecture

## 23.1 End-to-end diagram

```mermaid
flowchart TB
    U["Users (100,000 QPS)"] --> CDN["CDN (photos, static)"]
    U --> GLB["Global / Regional LB"]
    GLB --> CACHE["Popular-search cache<br/>(fed by Analytics)"]
    GLB --> AG["Aggregators<br/>(scatter & gather, timeouts, hedging)"]
    AG --> S1["Search shard 1<br/>[Quadtree in RAM]"]
    AG --> S2["Search shard 2<br/>[Quadtree in RAM]"]
    AG --> SN["Search shard N<br/>[Quadtree in RAM]"]
    AG --> RR[("Read replicas<br/>location details")]
    V["Vendors (~3 write QPS)"] --> API["Vendor API<br/>+ verification 24–72 h"]
    API --> PDB[("Primary DB")]
    PDB --> RR
    PDB --> QB["Quadtree Builder<br/>(nightly, blue/green swap)"]
    QB -.-> S1 & S2 & SN
    PAY["Booking / Payment<br/>(idempotency keys, CP)"] --> PDB
    PDB --> AN["Analytics<br/>(Spark, column store)"]
    AN --> CACHE
```

## 23.2 Read path walk-through

1. The user searches "hotels near me".
2. If it's a popular query (e.g. Paris during the Olympics), return the **cached** result.
3. Otherwise an **aggregator** scatters the query to the relevant **quadtree shards**.
4. Each shard walks its in-memory quadtree (~log₄ N steps) and returns its local top-k in **< 1 ms**.
5. The aggregator gathers, merges and ranks the **top 10**, giving up on stragglers after a timeout.
6. Details for the 10 IDs come from a **read replica**.
7. Photos load from the **CDN**.

## 23.3 Evolution summary (Lectures 5 + 6)

| Approach | Idea | Latency | What it fixed | What broke next |
|---|---|---|---|---|
| 1. Table scan | Check every row | Seconds | — | Way too slow |
| 2. Fixed grid + index | `grid_id` column | ~150 ms | Tiny search space | Grid size, hot grids |
| 3. Grid in Redis | `grid_id → [loc_ids]` in RAM | ~15 ms | DB load | Static grids, memory, 22,500 cores |
| 3b. Geohash / S2 | Prefix / integer range scans | 15–100 ms | Hierarchy, sequential reads | Still DB-bound |
| **4. Quadtree in BE RAM** | Adaptive tree, threshold 500 | **~1 ms** | Hot grids, resizing | Memory growth |
| **5. Sharding** | Split tree by region | ~1 ms | Memory | Hot shards, management |
| **6. Scatter & gather** | Many small shards, aggregator | ~1 ms + fan-out | Even load, scalability | Tail latency → timeouts / hedging |

---

# 24. Interview Cheat Sheet & Q&A

## 24.1 Key numbers to memorise

| Number | Value |
|---|---|
| Earth's surface | ~200 M mi² |
| Locations | 500 M |
| In-memory index (id + lat + long) | 500 M × 24 B = **12 GB** |
| Quadtree leaf threshold | 500 → **1 M leaves** |
| Quadtree overhead | **~10–12 MB** |
| Quadtree depth | log₄(500 M) ≈ **14–15** |
| Cores at 150 ms / 15 ms / 1 ms | **22,500 / 2,250 / 150** |
| One DB | ~5,000 QPS → 20 replicas for 100 K QPS |
| Geohash 5 / 6 chars | ~4.9 km / ~1.2 km |
| S2 cell ID | 64-bit integer, 30 levels |
| Straggler maths | P(slow) = 1 − 0.99ᴺ → 63 % at N = 100 |
| Cassandra QUORUM (RF 3) | 2 replicas |

## 24.2 Formula sheet

```
# cores          = QPS × service time (s) × safety factor (1.5)
# DB replicas    = total QPS ÷ QPS per DB
Index memory     = # locations × bytes per entry
Quadtree leaves  = # locations ÷ threshold
Internal nodes   ≈ leaves ÷ 3
Quadtree depth   = log₄(N)
P(fan-out slow)  = 1 − (1 − p)^N
Quorum           = ⌊RF / 2⌋ + 1
Strong consistency if R + W > RF
```

## 24.3 Likely interview questions

**Q: Why not just use a fixed grid?**
A: No single grid size fits both Manhattan and the Sahara. Small cells are empty (many expansions); big cells become hot grids that break P99. Grids are also static: splitting means rewriting `grid_id` for millions of rows.

**Q: Geohash vs S2 vs quadtree?**
A: Geohash = string prefixes on a Z-curve; simple, works with any DB index, but has edge effects. S2 = Hilbert curve on a cube, 64-bit integers, better locality, range scans. Quadtree = an adaptive in-memory tree that splits by density; best for an in-memory search service with hotspots.

**Q: Why is a quadtree lookup so fast?**
A: About 15 pointer hops in RAM, no network, no disk. That's nanoseconds to microseconds; with ranking, ~1 ms.

**Q: How much memory does a quadtree need?**
A: The data (12 GB for 500 M × 24 B) dominates. With a 500 threshold there are ~1 M leaves and ~333 K internal nodes × 32 B ≈ 10–12 MB of overhead.

**Q: How do you handle a new hotel listing?**
A: Writes are ~3 QPS and verified over 24–72 h, so rebuild the quadtree nightly. Build new nodes while old ones serve, then switch the load balancer (blue/green). Optionally add a small delta index for freshness.

**Q: What happens when the index doesn't fit on one machine?**
A: Shard it. Geographic shards are simple but create hot shards. Scatter-gather over many evenly sized shards spreads the load; an aggregator merges results.

**Q: What's the risk of scatter-gather?**
A: Tail latency: the response waits for the slowest shard, and with N shards the chance of hitting a straggler is 1 − 0.99ᴺ. Mitigate with timeouts, partial results, hedged requests and replicas.

**Q: Explain CAP with an example.**
A: Two nodes hold a balance; the network between them breaks after one gets an update. The other can return an error (CP — banking) or the stale value (AP — social feed). Partitions are unavoidable, so the real choice is C vs A during one.

**Q: How do you prevent double payments?**
A: An idempotency key per user intent, sent with every retry. Claim it atomically (unique insert or `SET NX`); store the status and response; replay the saved response on retries.

**Q: Why is Cassandra good for writes?**
A: It's built on an LSM tree: writes are sequential appends to a commit log and an in-memory memtable, flushed to immutable SSTables and compacted later. No in-place updates, no page splits.

**Q: When would you use a column store?**
A: Analytics: aggregating a few columns over billions of rows (e.g. average age over 200 TB). It reads only the needed columns and compresses them well.

---

# 25. Glossary

| Term | Definition |
|---|---|
| **Aggregator** | Node that fans a query out to shards and merges the results |
| **AP / CP** | During a partition, choose Availability (stale answers) or Consistency (errors) |
| **At-least-once** | Delivery that retries until acknowledged; may duplicate |
| **Blue/green deployment** | Build new instances beside old ones, then switch traffic |
| **Bloom filter** | Probabilistic structure that says "definitely not here" or "maybe here" |
| **CAP theorem** | A distributed system can't guarantee C, A and P at once |
| **Compaction** | Merging LSM SSTables and discarding old versions |
| **Consistent hashing** | Placing keys on a ring so adding a node moves few keys |
| **Coordinator node** | The Cassandra node that handles a client request and talks to replicas |
| **CUDA** | NVIDIA's platform for programming GPU cores |
| **Exactly-once** | At-least-once delivery + idempotent processing |
| **Geohash** | Base-32 string encoding of a cell from interleaved lat/long bits |
| **Hedged request** | Sending a duplicate request to a replica if the first is slow |
| **Hilbert curve** | Space-filling curve where consecutive cells are always adjacent |
| **Hot shard / hot grid** | A partition receiving far more data or traffic than others |
| **Idempotency key** | Unique key that lets the server recognise a retried request |
| **Idempotent** | Repeating an operation has the same effect as doing it once |
| **LSM tree** | Log-Structured Merge tree; write-optimised storage engine |
| **Memtable** | In-memory sorted buffer of recent writes in an LSM engine |
| **PACELC** | Extension of CAP: else (no partition), trade Latency vs Consistency |
| **Partition key** | Column whose hash decides which node stores a row |
| **Quadtree** | Tree where each node has 4 children covering 4 quadrants |
| **Quorum** | A majority of replicas: ⌊RF/2⌋ + 1 |
| **Range scan** | Reading a contiguous run of sorted keys |
| **Replication factor (RF)** | Number of copies of each row |
| **S2** | Google's library mapping the sphere to 64-bit cell IDs via a cube + Hilbert curve |
| **Scatter & gather** | Split work across nodes, run in parallel, combine results |
| **Space-filling curve** | A line that visits every cell of a grid, mapping 2-D to 1-D |
| **SSTable** | Sorted String Table: immutable sorted file in an LSM engine |
| **Straggler node** | A node much slower than its peers, dominating fan-out latency |
| **Tail latency** | The slowest responses (P99, P99.9) |
| **Z-order curve** | The space-filling curve produced by bit interleaving (used by geohash) |

# Designing Proximity Search (Booking.com) — Complete System Design Guide

> **Source:** Lecture 05 — System Design Masterclass (Cohort 6), whiteboard session.
> **Scope:** Everything discussed on the whiteboard, expanded with theory, diagrams, worked calculations and interview-style reasoning.
> **How to read:** Diagrams are given in **Mermaid** (renders in most Markdown viewers) and **ASCII** (renders everywhere). Sections marked **➕ Extra** go beyond the whiteboard to give you the full picture. A few handwritten numbers on the board were hard to read; those are marked with `~`.

---

## Table of Contents

1. [Problem Overview & Mental Model](#1-problem-overview--mental-model)
2. [Requirements](#2-requirements)
3. [Capacity Estimation (Step 1)](#3-capacity-estimation-step-1)
4. [Data Model & Schema Design](#4-data-model--schema-design)
5. [Indexing Deep Dive (Clustered, Covering, Page Splits)](#5-indexing-deep-dive)
6. [Media Storage: Photos, S3, Tiering, CDN](#6-media-storage-photos-s3-tiering-cdn)
7. [API Design (Step 2)](#7-api-design-step-2)
8. [Read/Write Analysis & Vendor Onboarding Pipeline](#8-readwrite-analysis--vendor-onboarding-pipeline)
9. [High-Level Design (Step 3)](#9-high-level-design-step-3)
10. [Approach 1 — Brute Force (Table Scan)](#10-approach-1--brute-force-table-scan)
11. [Approach 2 — Grid Partitioning](#11-approach-2--grid-partitioning)
12. [Approach 2 (cont.) — Cache the Grid in Memory (Redis)](#12-approach-2-cont--cache-the-grid-in-memory-redis)
13. [Scaling: Sharding, Hot Grids, Replication](#13-scaling-sharding-hot-grids-replication)
14. [Compute Sizing & Cost Estimation](#14-compute-sizing--cost-estimation)
15. [Cost Reduction & Optimization Strategy](#15-cost-reduction--optimization-strategy)
16. [➕ Extra: Production-Grade Geo Indexes (Geohash, Quadtree, S2, H3, R-tree)](#16-extra-production-grade-geo-indexes)
17. [➕ Extra: Ranking, Filtering, Pagination, Autocomplete](#17-extra-ranking-filtering-pagination-autocomplete)
18. [➕ Extra: Availability, Consistency, Failure Handling](#18-extra-availability-consistency-failure-handling)
19. [Final Architecture](#19-final-architecture)
20. [Static vs Dynamic Locations (Booking.com vs Uber/Careem)](#20-static-vs-dynamic-locations-bookingcom-vs-ubercareem)
21. [Business & Soft-Skill Lessons from the Lecture](#21-business--soft-skill-lessons-from-the-lecture)
22. [Interview Cheat Sheet & Q&A](#22-interview-cheat-sheet--qa)
23. [Glossary](#23-glossary)

---

# 1. Problem Overview & Mental Model

## 1.1 What is Proximity Search?

**Proximity search** answers one question:

> *"Given my position (x, y), which places are within distance **R** of me — and which are the best `n` of them?"*

Examples: hotels near you on Booking.com, restaurants on Google Maps, ATMs nearby, Yelp, Foodpanda, Airbnb.

## 1.2 The core difficulty

A naïve system would compute the distance between you and **every** location. With hundreds of millions of locations and 100,000 searches per second, that is impossible. The whole lecture is a journey of **shrinking the search space**:

```
 500M locations  ──►  a few thousand candidates  ──►  top 10-20 results
   (all points)         (nearby grid cells)             (ranked, paginated)
```

## 1.3 Visual: what you are trying to do

```
 ┌──────────────────────────────────────────────────────────────┐
 │  .            .               .                .             │
 │      ╭ ─ ─ ─ ─ ─ ╮                                           │
 │     ╱  o     o    ╲        .            .                    │
 │    │      5 km     │                                         │
 │    │ o     YOU     │        .       .         .             │
 │    │      ╱ │ ╲    │                                         │
 │     ╲  o       o  ╱           .          c                   │
 │      ╰ ─ ─ ─ ─ ─ ╯      .                                    │
 │                                                              │
 └──────────────────────────────────────────────────────────────┘
   o  = locations inside radius (we want these)
   .  = locations outside radius (we must ignore these cheaply)
```

```mermaid
flowchart LR
    U["User at (x, y)"] --> Q["Query: find n locations within radius R"]
    Q --> S["Search System"]
    S --> R["Ranked & paginated results"]
    style S fill:#e8f0fe,stroke:#4285f4
```

## 1.4 Static vs dynamic (preview)

| Property | Booking.com | Uber / Careem |
|---|---|---|
| What moves? | Nothing — hotels don't move | Drivers & riders move constantly |
| Location updates | Rare (vendor adds/edits) | Every few seconds |
| Dominant load | **Reads** | **Reads and writes** |
| Index strategy | Can pre-compute and cache heavily | Must support rapid updates (see §20) |

---

# 2. Requirements

Always start system design by separating **what the system does** (functional) from **how well it does it** (non-functional).

## 2.1 Functional requirements

```mermaid
mindmap
  root((Proximity Search))
    Search
      Given x y find n locations
      Radius R
    Vendors
      Add location
      Edit location
      Delete location
      Detail page
        Photos
        Description
        Metadata
    Reviews
      Ratings 1 to 5
      Comments
      Photos
    Discovery features
      Pagination
      Autocomplete
      Filters
      Ranking
```

### Core search
- **Input:** coordinates `(x, y)` (latitude/longitude), radius `R` (or "n nearest").
- **Output:** list of nearby locations.

### Vendors (hotel owners / businesses)
- Add, edit, delete a location page.
- Page contents (the "detail page"): **photos**, **description**, **metadata** (amenities, category, price, etc.).

### Reviews
- Star rating (1–5), text comment, optional photos.

### Pagination & Autocomplete
- **Pagination** — results come in pages (page 1: top 20, page 2: next 20…).
- **Autocomplete** — typing "Lah…" suggests "Lahore". The lecture flags this as *"another feature"* (a separate design, not deep-dived here).

### Filters → Rank
Users filter and re-order by:

| Filter / Rank signal | Meaning |
|---|---|
| **Sponsored ad** | Paid placement boosts a listing |
| **Popularity** | Booking/click volume |
| **Average rating** | Mean review score |
| **Price** | Cheapest/most expensive first |
| **Max # reviews** | Most-reviewed first |

## 2.2 Non-functional requirements

| NFR | Target | Why it matters |
|---|---|---|
| **Search QPS** | ~**100,000 QPS** | Peak global traffic |
| **Latency** | **P99 < 150 ms** | User experience; slow search → lost bookings |
| **Availability** | **High, regional** | Search is the front door of the business |
| **Scale (today)** | Booking.com ≈ **50 M locations** (Dec 2025) | Real-world baseline |
| **Scale (design target)** | **500 M locations** | Design for ~10× headroom |
| **Growth** | **20 % per year** | Plan for 5-year horizon |

### 2.2.1 What does "P99 < 150 ms" really mean?

**Percentile latency.** Sort all response times from fastest to slowest. P99 is the value below which 99 % of requests fall.

```
 100 requests, sorted by latency:
 ├───────────────────────────────────────────────┤┤
 │ 99 requests ≤ 150 ms        ✔ meets target    ││ 1 request may be slower
 └───────────────────────────────────────────────┘└─ (the "1 %" tail)

 At 100,000 requests:  99,000 must be < 150 ms
                        1,000 are allowed to exceed 150 ms
```

**Why P99 instead of average?** An average hides pain. If 1 % of 100K users wait 5 seconds, that is **1,000 unhappy users every second** even though the average looks great.

```mermaid
xychart-beta
    title "Latency distribution (illustrative)"
    x-axis ["P50", "P90", "P95", "P99", "P99.9"]
    y-axis "Latency (ms)" 0 --> 400
    bar [40, 80, 110, 150, 380]
```

### 2.2.2 Availability vs consistency (CAP intuition)
For search, **availability beats strict consistency**. If a newly added hotel appears 24–72 hours late (it must be verified anyway), nobody is harmed. If search is *down*, revenue stops. → Choose **AP** (available, eventually consistent) for the search path.

---

# 3. Capacity Estimation (Step 1)

> **Why estimate first?** Numbers decide architecture. Whether data fits on one machine, whether it fits in RAM, how many servers you need, and what it costs — all come from here.

## 3.1 Inputs

| Quantity | Value |
|---|---|
| Locations today (design) | 500 M |
| Search QPS | 100 K |
| Growth | 20 % / year |
| Horizon | 5 years |

## 3.2 Growth projection (compound growth)

Formula: `future = present × (1 + g)^years`

| Year | ×1.20 each year | Locations | Search QPS |
|---|---|---|---|
| 0 | — | 500 M | 100 K |
| 1 | ×1.2 | 600 M | 120 K |
| 2 | ×1.2 | 720 M | 144 K |
| 3 | ×1.2 | 864 M | 173 K |
| 4 | ×1.2 | 1,037 M | 207 K |
| 5 | ×1.2 | **1,245 M** | **~250 K** |

```mermaid
xychart-beta
    title "Projected locations (millions) over 5 years"
    x-axis ["Y0", "Y1", "Y2", "Y3", "Y4", "Y5"]
    y-axis "Millions" 0 --> 1300
    line [500, 600, 720, 864, 1037, 1245]
```

**Rule of thumb:** `1.2^5 ≈ 2.49`, so 20 %/year growth ≈ **2.5× in 5 years**. Use this shortcut for every number below.

## 3.3 Storage categories

The lecture splits storage into: **Locations**, **Reviews**, **Location photos**, **Review photos** — and then separates **metadata (database)** from **blobs (object storage)**.

```mermaid
flowchart TB
    S["Total Storage"] --> D["Structured data → Database"]
    S --> B["Binary data → Object storage S3"]
    D --> L["Location table ~0.4 TB"]
    D --> R["Review table ~0.25 TB"]
    D --> LP["Location-photo metadata ~1.3 TB"]
    B --> PB["Location photo blobs ~2 PB"]
    B --> RB["Review photo blobs ~1 PB"]
```

(Details of each in §4 and §6.)

## 3.4 Quick reference table (all storage numbers)

| Dataset | Row size | Count | Today | In 5 years (×2.5) |
|---|---|---|---|---|
| Location table | ~793 B | 500 M | ~**396 GB** (~0.4 TB) | ~**1 TB** |
| Review table | ~525 B | 500 M × 1 review | ~**250 GB** | ~**625 GB** |
| Location-photo table | ~528 B | 500 M × 5 photos | ~**1.3 TB** | ~**3.3 TB** |
| Location-photo blobs | 750 KB | 2.5 B photos | ~**2 PB** | ~**4.5 PB** |
| Review-photo blobs | 250 KB | 500 M × 5 | ~**1 PB** | ~2.5 PB |

> **Key insight:** Structured data (the part we search) is only **~2 TB**. Photos are **petabytes**. So the search *index* is small and can live on a handful of nodes or even in RAM; photos need a completely different storage system.

---

# 4. Data Model & Schema Design

> The board says: **Storage estimate → Schema.** You cannot estimate storage without knowing the columns and their byte sizes, so schema and estimation are done together.

## 4.1 Byte sizes cheat-sheet (needed to size columns)

| Type | Size | Range / note |
|---|---|---|
| 1 bit | — | 0 or 1 → 2 values |
| 1 byte | 8 bits | 2⁸ = 256 values (enum, rating) |
| 2 bytes | 16 bits | 65,536 values |
| 4 bytes | 32 bits | 2³² ≈ 4.29 billion values |
| 8 bytes | 64 bits | 2⁶⁴ ≈ 1.8 × 10¹⁹ values (≫ 1,245 M locations) |
| double | 8 bytes | latitude/longitude |

**Choosing ID size:** `n` bits can label `2ⁿ` things.
- Locations: 1,245 M ≪ 2⁶⁴ → **8-byte ID** is plenty (a 4-byte ID would also fit: 4.29 B > 1.245 B, but 8 B gives headroom for sharded/global IDs).
- Reviews (global count much larger): board debates **4 B vs 8 B vs 16 B** (16 B = UUID).
- Ratings: 5 stars → 1 byte enum is enough (board notes 2⁸ = 256 ≥ 5).

```
 1 bit  : 0 , 1                    → 2 labels   (A, B)
 2 bits : 00 01 10 11              → 4 labels   (A, B, C, D)
 8 bits = 1 Byte                   → 256 labels
 n bits                            → 2ⁿ labels
```

## 4.2 Location table

| Column | Type | Size | Notes |
|---|---|---|---|
| `location_id` (PK) | bigint | 8 B | |
| `name` | varchar | 256 B | |
| `longitude` | double | 8 B | |
| `latitude` | double | 8 B | |
| `description` | varchar | 512 B | |
| `category_id` | enum/tinyint | 1 B | Normalized → separate Category table |
| **Row total** | | **≈ 793 B** | (shown as 793 on the board) |

### Category normalization

Instead of storing the string `"Restaurant"` (many bytes) in every one of 500 M rows, store a **1-byte `category_id`** and keep the names in a tiny lookup table.

```
 Category table                     Location table
 ┌────────────┬──────────────┐      ┌─────────────┬──────┬─────────────┐
 │ category_id│ name         │      │ location_id │ ...  │ category_id │
 ├────────────┼──────────────┤      ├─────────────┼──────┼─────────────┤
 │ 0          │ Apartment    │◄─────│ 1001        │ ...  │ 1           │
 │ 1          │ Hotel        │      │ 1002        │ ...  │ 0           │
 │ 2          │ Studio       │      └─────────────┴──────┴─────────────┘
 │ 3          │ Restaurant   │
 │ 4          │ Coffee shop  │      Saves ~15 B × 500 M = ~7.5 GB
 └────────────┴──────────────┘      and makes category filtering fast.
```

```mermaid
erDiagram
    CATEGORY ||--o{ LOCATION : classifies
    LOCATION ||--o{ REVIEW : has
    LOCATION ||--o{ LOCATION_PHOTO : has
    REVIEW   ||--o{ REVIEW_PHOTO : has
    CATEGORY {
        tinyint category_id PK
        string  name
    }
    LOCATION {
        bigint  location_id PK
        string  name
        double  longitude
        double  latitude
        string  description
        tinyint category_id FK
    }
    REVIEW {
        int     review_id
        bigint  location_id
        tinyint rating
        string  text
    }
    LOCATION_PHOTO {
        int     photo_id PK
        bigint  location_id FK
        string  photo_url
        int     updated_at
        string  caption
    }
    REVIEW_PHOTO {
        int     photo_id PK
        int     review_id FK
        string  photo_url
    }
```

### Storage maths

```
 Single row            = 8 + 256 + 8 + 8 + 512 + 1  = 793 B
 500 M rows            = 500 × 10⁶ × 793 B          ≈ 396.5 GB   (~0.4 TB)
 1,245 M rows (5 yrs)  = 1,245 × 10⁶ × 793 B        ≈ 987 GB     (~1 TB)
```

> **Conclusion:** the whole location table is ~1 TB even after 5 years. It fits on a **single node's disk**. Storage is *not* the bottleneck for the location table — **QPS is**. (This is why the board says "< 1 TB → single node" next to the 100K QPS note.)

## 4.3 Review table

| Column | Type | Size | Notes |
|---|---|---|---|
| `review_id` | int | 4 B | Global review counter |
| `location_id` | bigint | 8 B | FK to location |
| `rating` | enum | 1 B | 1–5 stars |
| `text` | varchar | 512 B | Review body |
| **Row total** | | **≈ 525 B** | |

**Primary key options (important decision):**

| Option | Size | Pros | Cons |
|---|---|---|---|
| `review_id` only | 4–8 B (or 16 B UUID) | Small, append-only | Reviews of one location are scattered |
| **Composite `(location_id, review_id)`** | **12 B** | All reviews of a location are physically together | Writes cause **page splits** |

**Storage maths** (assume **1 review per location on average**):

```
 500 M × 525 B × 1  ≈ 262 GB   → board: ~250 GB
 After 5 yrs (×2.5) ≈ 625 GB
```

### Review photos
Handled by a separate **Review-Photo table** (board shows a box with "?" — students design it). Pattern is identical to the Location-Photo table: `photo_id, review_id, url, ...`.

## 4.4 Location-Photo table

| Column | Type | Size | Notes |
|---|---|---|---|
| `photo_id` | int | 4 B | |
| `location_id` | bigint | 8 B | |
| `photo_url` | varchar | 256 B | **S3 link** (custom/CDN domain) |
| `updated_at` | int | 4 B | |
| `caption` | varchar | 256 B | |
| **Row total** | | **≈ 528 B** | |

```
 500 M locations × 5 photos × 528 B ≈ 1.32 TB   (~1.3 TB)
 After 5 years (×2.5)               ≈ 3.3 TB
```

> **Design rule:** *Never store image bytes in the database.* Store only the **URL/key** pointing to object storage. The DB holds ~528 B of metadata; the S3 object holds the ~750 KB image.

---

# 5. Indexing Deep Dive

The board spends significant time here because **index design decides read/write performance** of the Review table.

## 5.1 Theory: how a database stores rows

A relational DB stores rows in fixed-size **pages** (e.g., 8–16 KB). A **clustered index** decides the *physical order of rows on disk*: the table **is** a B+Tree sorted by the clustered key. A table has **only one** clustered index.

```
                    B+Tree (clustered index)
                         ┌───────┐
                         │ root  │
                         └───┬───┘
               ┌─────────────┼─────────────┐
           ┌───▼───┐     ┌───▼───┐     ┌───▼───┐
           │ inner │     │ inner │     │ inner │
           └───┬───┘     └───┬───┘     └───┬───┘
        ┌──────┼──────┐      ...           ...
   ┌────▼───┐ ┌▼───────┐
   │ leaf   │→│ leaf   │→ ...   Leaf pages hold the actual rows,
   │ page   │ │ page   │        linked left-to-right for range scans
   └────────┘ └────────┘
```

## 5.2 Random I/O vs Sequential I/O

| | Sequential I/O | Random I/O |
|---|---|---|
| Pattern | Read neighbouring blocks in order | Jump to scattered blocks |
| Speed | **Fast** (disk read-ahead, cache friendly) | **Slow** (seek / many page fetches) |
| When | Range scan on clustered key | Lookup by non-clustered key then fetch rows |

### Problem scenario — clustered on `review_id` only

Reviews are inserted in time order, so reviews of *different locations are interleaved* on disk:

```
 Page A (reviewId order)            Page B                     Page C
 ┌──────────────────────┐       ┌──────────────────────┐   ┌──────────────────────┐
 │ r=7   loc=500        │       │ r=6   loc=501        │   │ r=16  loc=403        │
 │ r=8   loc=102        │       │ r=9   loc=500        │   │ r=17  loc=500        │
 └──────────────────────┘       └──────────────────────┘   └──────────────────────┘

 Query: "all reviews for location 500"  →  must hit A, B, C ... (RANDOM I/O)
```

The board labels this: **PK = review_id → clustered index → random I/O when reading by location.**

## 5.3 Fix: composite clustered index `(location_id, review_id)`

Now all reviews of a location sit **next to each other** on disk:

```
 Page 1                          Page 2
 ┌─────────────────────┐        ┌─────────────────────┐
 │ 500  1   "..."      │        │ 500  6   "..."      │
 │ 500  2   "..."      │        │ 500  7   "..."      │
 │ 500  3   "..."      │        │ 500  8   "..."      │
 │ 500  4   "..."      │        │ 500  9   "..."      │
 │ 500  5   "..."      │        │ 500  10  "..."      │
 └─────────────────────┘        └─────────────────────┘
        └──────────── SEQUENTIAL I/O  →  FAST ───────────►
```

> **Note on the board:** The board also warns that `location_id` as a random UUID is **not sortable/sequential** → bad for clustered order; prefer sortable (monotonic) IDs.

## 5.4 The trade-off: Page Splits (writes get slow)

Pages have limited room. If a new row `(500, 11)` must be inserted into a **full** page, the DB must **split** the page into two and move half the rows:

```
 BEFORE: page is full (5 rows of location 500)
 ┌──────────────────────┐
 │ 500,1  500,2  500,3  │
 │ 500,4  500,5         │   ← no room for (500, 11)
 └──────────────────────┘

 AFTER page split:
 ┌──────────────────────┐   ┌──────────────────────┐
 │ 500,1  500,2         │ → │ 500,3  500,4  500,5  │ ... then insert (500,11)
 └──────────────────────┘   └──────────────────────┘
        old page                    NEW page   (extra I/O, extra index updates)
```

```mermaid
sequenceDiagram
    participant App
    participant DB as DB Engine
    participant P1 as Full Page
    participant P2 as New Page
    App->>DB: INSERT (500, 11)
    DB->>P1: find target page by key
    P1-->>DB: page is full
    DB->>P2: allocate new page
    DB->>P2: move ~half of rows
    DB->>P1: update links and parent index
    DB->>P2: insert (500, 11)
    DB-->>App: OK (slow)
```

**Therefore:** `(location_id, review_id)` → **reads fast, writes slow**.

## 5.5 Alternative: `review_id` as the clustered key (append-only)

If `review_id` is an **ever-increasing** number, every new review goes to the *end* of the last page. No page splits → **writes are very fast** (append-only log style). But reading all reviews of one location becomes random I/O again.

```
 Clustered by review_id (append-only):

 [r1][r2][r3][r4][r5][r6][r7] ─► always append at the right edge   ✔ writes fast
                                  but reviews of one location are scattered ✘ reads slow
```

## 5.6 Which one to choose for Booking.com?

Reviews are **write-light, read-heavy** (people read reviews far more often than they write them). → Choose **composite clustered `(location_id, review_id)`**, accept slower writes.

| Workload | Best clustered key |
|---|---|
| Read-heavy (Booking.com reviews) | `(location_id, review_id)` |
| Write-heavy (logs, chat messages) | `review_id` / timestamp (append-only) |

## 5.7 Covering Index (extra read optimization)

A **non-clustered (secondary) index** stores `(key → row pointer)`. After finding matching entries, the DB must **jump to the base table** to fetch other columns — each jump = random I/O.

A **covering index** *includes* the needed columns in the index leaf pages, so the query is answered **from the index alone**.

```
 WITHOUT covering index                       WITH covering index
 Index on REVIEWS(location_id)                Index on REVIEWS(location_id)
                                              INCLUDE (text, rating)

 leaf: 101 → row 7  ─┐                        leaf: 101 | "Great food" | 5
       101 → row 22 ─┼─► jump to base table   leaf: 101 | "Nice vibe"  | 4
       101 → row 85 ─┤   (RANDOM I/O ×N)      leaf: 101 | "Service slow"| 3
       101 → row 130┘                         ──► answer directly from index ✔
```

```mermaid
flowchart LR
    subgraph W["Without covering index"]
        A1["Index lookup location=101"] --> A2["Row pointers"]
        A2 --> A3["Random fetch from base table pages"]
    end
    subgraph C["With covering index"]
        B1["Index lookup location=101"] --> B2["Leaf has text + rating"]
        B2 --> B3["Return immediately"]
    end
```

**Trade-off:** the index becomes larger (duplicates `text`, `rating`) and writes update more structures. Worth it when the same query shape is run at massive QPS.

---

# 6. Media Storage: Photos, S3, Tiering, CDN

## 6.1 Why object storage?

Relational databases are poor at storing large binaries (bloat, slow backups, expensive). **Object storage (Amazon S3)** is cheap, durable (11 nines), and scales to petabytes.

```mermaid
flowchart LR
    V["Vendor / User uploads photo"] --> API["Upload API"]
    API --> S3[("S3 bucket - private")]
    API --> DB[("Photo table: photo_id, url, caption")]
    S3 --> CDN["CDN e.g. CloudFront"]
    CDN --> U["Viewer anywhere"]
```

## 6.2 Photo storage maths

```
 Raw photo           ≈ 6 MB
 After compression   ≈ 750 KB     (resized / WebP / JPEG optimization)

 Location photos     = 500 M locations × 5 photos × 750 KB
                     = 1.875 × 10⁶ GB  ≈ 1.9 PB  ≈ 2 PB
 After 5 years (×2.5)≈ 4.5–4.7 PB

 Review photos       = 500 M × 5 × 250 KB  ≈ 625 TB ≈ ~1 PB (board rounds up)
```

**Why compression matters:** without compression it would be 6 MB × 2.5 B = **15 PB**. Compression alone saves ~12 PB — the cheapest "optimization" in the system.

## 6.3 Cost of S3 storage

The lecture shows a cost estimate for **4.5 PB**:

| Tier | Cost per month (as noted on board) |
|---|---|
| Frequent access (S3 Standard) | **≈ $96,768** |
| Infrequent access | **≈ $18,432 – $40,960** |

This large gap motivates **storage tiering**.

## 6.4 S3 storage classes & the "Waterfall Model"

Photos get colder as they age. Move them *down* to cheaper classes automatically with **lifecycle policies**.

| Storage class | Access pattern | Retrieval speed | Relative price (illustrative) |
|---|---|---|---|
| **S3 Standard** | Frequent | Milliseconds | ~$0.021 / GB (highest) |
| **S3 Intelligent-Tiering** | Unknown/changing | Milliseconds | $0.021 → $0.0125 + monitoring fee |
| **S3 Standard-IA** | Infrequent | Milliseconds | ~$0.0125 / GB + retrieval fee |
| **S3 One Zone-IA** | Infrequent, re-creatable | Milliseconds | ~$0.010 / GB (single AZ ⇒ lower durability) |
| **S3 Glacier** | Archive | Minutes–hours | ~$0.004 / GB |
| **S3 Glacier Deep Archive** | Rare archive | Hours (12–48 h) | ~$0.00099 / GB (lowest) |

```
  FREQUENT ACCESS  ◄────────────────────────────────────────►  INFREQUENT
  faster, costly                                           slower, cheapest

  [S3 Standard] → [Std-IA] → [Intelligent] → [One-Zone IA] → [Glacier] → [Deep Archive]
       ▲                                                                       │
       └───────────────── WATERFALL: data flows only downward ────────────────┘
```

### Board's lifecycle example

```mermaid
flowchart LR
    N["New photo - S3 Standard"] -->|"5 years old"| D1["Move down a class"]
    D1 -->|"10 years old"| D2["Deep archive"]
    D2 -->|"15 years old"| D3["Ready for deletion"]
```

| Photo age | Action |
|---|---|
| 0–5 y | Hot tier (fast, expensive) |
| 5 y | Move **down a class** |
| 10 y | **Deep** archive |
| 15 y | **Ready for deletion** |

> **Practical note:** many real systems tier after weeks/months (e.g., 30 days → IA), because most photo views happen in the first weeks. The 5/10/15-year numbers are the lecture's illustrative schedule.

## 6.5 CDN and data-transfer cost

Photos are served to users worldwide (e.g., a photo uploaded in the **USA** viewed in **Dubai**). Serving directly from S3 across continents is **slow and expensive** (S3 egress/data-transfer fees).

```
 Without CDN:   User (Dubai) ───────── long distance ─────────► S3 (US)     slow + egress $$
 With CDN:      User (Dubai) ──► CDN edge (Dubai) ──cache hit──► photo       fast + cheap
                                      │ cache miss
                                      └──────► S3 (US) (fetched once, then cached)
```

```mermaid
flowchart LR
    U1["User Dubai"] --> E1["CDN Edge Dubai"]
    U2["User Lahore"] --> E2["CDN Edge Karachi"]
    E1 -- miss --> S3[("S3 Origin - private")]
    E2 -- miss --> S3
    E1 -. cached .-> U1
```

- **S3 is private**; only the **CDN** (CloudFront) is public-facing — this protects the origin.
- The `photo_url` in the DB is a **custom domain** pointing to the CDN, so storage can be migrated without changing URLs.
- **Data Transfer Cost** is a separate budget line from storage — high-traffic images are the main cost driver, which is why CDN cache-hit ratio matters.

---

# 7. API Design (Step 2)

## 7.1 Endpoint

```
GET /v1/search_location
```

REST, read-only, **idempotent**, cache-friendly, versioned (`v1`).

## 7.2 Parameters

| Parameter | Type | Purpose |
|---|---|---|
| `search_area` | string | Text area e.g. "Lahore" (optional when using coordinates) |
| `location_to_search` | `{lat, long}` (double) | The user's point |
| `radius_in_meters` | number | Search radius `R` |
| `category_filter` | enum / number | Hotel, restaurant, etc. |
| `sort_by_filter` | enum / number | Price, rating, distance… |
| `tokenization` | string | Free-text query tokens ("pool near beach") |
| *(pagination)* | `page_token` / `cursor` / `limit` | Next page of results |

```http
GET /v1/search_location?lat=31.5204&long=74.3587&radius_in_meters=5000
    &category_filter=1&sort_by_filter=2&limit=20&page_token=eyJvIjoyMH0
```

## 7.3 Ranking algorithm choices

The API's sort/filter parameters feed a **ranking algorithm** with 3 modes from the board:

| Mode | Ordering signal |
|---|---|
| **Best match** | Weighted blend: relevance + rating + popularity + price + sponsored boost |
| **Nearest** | Ascending distance |
| **Highest rated** | Descending average rating |

## 7.4 Pagination

Two main patterns:

| Pattern | How | Pros | Cons |
|---|---|---|---|
| **Offset/limit** | `?offset=40&limit=20` | Simple | Slow for deep pages; unstable if data changes |
| **Cursor / token** | `?page_token=abc` | Stable, efficient | Slightly more complex |

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Search Service
    C->>S: GET /search?lat&long&limit=20
    S-->>C: results[1..20] + next_page_token
    C->>S: GET /search?...&page_token=T1
    S-->>C: results[21..40] + next_page_token
```

Search results are typically computed once, **cached with the token**, then sliced per page — avoids recomputing the geo-query for each page.

---

# 8. Read/Write Analysis & Vendor Onboarding Pipeline

## 8.1 Summary of the system's character (from the board)

1. **Read-intensive system** (100 K read QPS).
2. **Vendors add new locations** — very low write rate.
3. Writes are **asynchronous and verified** → **eventual consistency (delay is OK)**.
4. (Contrast) Uber/Careem — location updates are write-heavy (see §20).

## 8.2 Write QPS calculation

```
 Locations: 500 M → 620 M after 1 year  (20 % growth... board writes ~620 M)
 New locations / year = 620 − 500 = ~120 M

 Write QPS = 120,000,000 / (365 × 24 × 60 × 60)
           = 120,000,000 / 31,536,000
           ≈ 3.8 ≈ 4 QPS
```

> **Reads 100,000 QPS vs writes 4 QPS → read:write ≈ 25,000 : 1.**
> This ratio justifies: heavy caching, read replicas, denormalized indexes, and **async** writes.

## 8.3 Vendor onboarding with a queue + batch

Because a new listing must be **verified** (24–72 h), there is no need for synchronous writes into the search index.

```mermaid
flowchart LR
    V["Vendor submits location"] --> Q[["Message Queue"]]
    Q --> W1["Worker 1 - verify"]
    Q --> W2["Worker 2 - verify"]
    W1 --> DB[("Primary DB")]
    W2 --> DB
    DB --> B["Batch job: rebuild/update grid index"]
    B --> R[("Redis grid cache")]
```

```
 Vendor ──► [ ▌▌▌▌▌▌▌ queue ] ──► Worker ─┐
                                          ├──► DB ──► nightly/periodic BATCH ──► search index
            Worker ──────────────────────┘
            verify (24–72 h)                     ⇒ Consistency is delayed, and that's fine ✔
```

**Why queue?** Smooths spikes, retries failures, decouples vendor UX from verification, allows manual review.

---

# 9. High-Level Design (Step 3)

Before diving into approaches, recall the **building blocks** the board sketches around the search path:

```mermaid
flowchart LR
    C["Client app"] --> LB["Load Balancer"]
    LB --> S["Search service"]
    LB --> I["Inventory service"]
    LB --> R["Reservation service"]
    LB --> P["Payment service"]
    S -. events .-> K[["Kafka"]]
    R -. events .-> K
    P -. events .-> K
    S --> DB[("Location DB")]
```

- **Load Balancer** distributes the 100K QPS across backend (BE) servers.
- **Separate microservices** for Search, Reservation, Payment, Inventory (the board shows boxes labelled Search / Inv / R / Pay).
- **Kafka** decouples services (e.g., a reservation event updates availability that search later reads).
- **Search as its own service** — the board also shows Search, Reservation and Trip as modules that could live in one deployment *sharing resources*, versus **splitting search out** so it can scale independently.

### Why isolate Search?

| Shared deployment (monolith/shared resources) | Search split out |
|---|---|
| A spike in search steals CPU from payments | Search scales on its own |
| One failure affects everything | Failure isolation |
| Simple | More ops cost, but independent optimization |

Search is **by far** the heaviest component (100K QPS vs ~4 writes/s), so it deserves its own fleet, cache and DB design.

---

# 10. Approach 1 — Brute Force (Table Scan)

The board calls this **"Approach #1: FYP"** (a first-year-project–level solution — simple, naïve).

## 10.1 Architecture

```mermaid
flowchart LR
    C["Client"] --> LB["Load Balancer"]
    LB --> BE1["Backend 1"]
    LB --> BE2["Backend 2"]
    BE1 --> DB[("Single database 500M locations, <1 TB")]
    BE2 --> DB
```

```
            100,000 QPS                     100,000 QPS
 Client ──► [ LB ] ──┬──► [ BE ] ───┐
                     └──► [ BE ] ───┼──►  ( database )   500 M locations
                                    │                     < 1 TB → fits on a single node
```

## 10.2 How the query works — Table Scan

The DB checks **every row**, computes its distance from the user, and keeps the matches. Complexity is **O(N)** where N = 500 M … 1,245 M.

```
 Table (500 M rows)
 ┌────────────────────────┐
 │ row 1      → too far   │ ─┐
 │ row 2      → too far   │  │ scan EVERY row
 │ row 3      → MATCH ✔   │  │  O(N)
 │ ...                    │  │
 │ row 500 M  → too far   │ ─┘
 └────────────────────────┘
```

## 10.3 SQL — Bounding Box

A rectangle around the user (size ±D) is a cheap first filter. With user at `(x, y)` and half-width `D`:

```sql
SELECT *
FROM   locations
WHERE  latitude  BETWEEN x - D AND x + D
  AND  longitude BETWEEN y - D AND y + D;
```

```
                 y + D
        ┌─────────┬─────────┐
        │         │         │
        │         │    D    │
  x - D ├─────────●(x,y)────┤ x + D          ● = user
        │         │         │                inside square = candidates
        │         │         │
        └─────────┴─────────┘
                 y - D
```

> A bounding box returns a **square**; the true search area is a **circle**. Corners of the square can be farther than `R`, so a second exact-distance step follows.

## 10.4 SQL — Euclidean distance (Pythagoras)

For points `(x, y)` and `(lat, long)`:

```
        c² = a² + b²           a = lat − x
                               b = long − y
        c  = √( (lat − x)² + (long − y)² )
```

```
        (lat, long) ●
                   ╱│
               c  ╱ │ b = long − y
                 ╱  │
        (x, y) ●────┘
              a = lat − x
```

```sql
SELECT *
FROM   locations
WHERE  SQRT(POWER(latitude - :x, 2) + POWER(longitude - :y, 2)) <= :R;
```

This evaluates `SQRT()` and `POWER()` on **every** row → expensive: **table scan O(N)**, CPU heavy, and the index cannot be used because the expression wraps the columns.

```
              ┌────────── result set returned ─────────┐
   ┌──────────┴────────────┐
   │  ╭───────────╮        │
   │ ╱  x   x      ╲       │     ● user   x = matched location (within R)
   ││     ●─────x   │      │     points outside circle are scanned but discarded
   │ ╲  x    x     ╱       │
   │  ╰───────────╯        │
   └───────────────────────┘
        Table scan O(N)
```

## 10.5 The Earth is not flat (caveat)

Using flat-plane Pythagoras on latitude/longitude is only accurate for **short distances** (a few km/miles). Longitude lines converge toward the poles, so 1° of longitude is shorter at high latitudes than at the equator.

```
   Parallels of latitude (horizontal rings)    Meridians of longitude (vertical lines meeting at poles)

            North Pole  90°N
              ╱─────╲
           ──╱───────╲──   60°N      1° longitude ≈ 111 km  at equator
          ──┤         ├──  30°N      1° longitude ≈  55 km  at 60°N
          ──┤─────────├──  0° Equator       1° latitude ≈ 111 km everywhere
```

For long distances use the **Haversine (great-circle) formula**; for proximity search on small radii, the bounding-box + planar approximation is acceptable.

## 10.6 Pros & Cons

| ✅ PROS | ❌ CONS |
|---|---|
| **Simple** to build and reason about | **Table scan O(N)** → slow (painful) |
| Fine for small data (1,000 – 10,000 rows) | **Cannot handle 100,000 QPS** |
| Fine when distance is small (< km / miles) and accuracy needs are modest | **SPOF** — single database is a single point of failure |
| | Accuracy limited by flat-earth approximation |

**Why 100K QPS is impossible here:** 100,000 queries/s × 500 M rows = **5 × 10¹³ row-checks per second**. No database on Earth does that.

## 10.7 A note on built-in spatial indexes

The board mentions **GiST** and **R-tree** with an "✗ — extension" note: databases like PostgreSQL (PostGIS, GiST) and MySQL/others (R-tree) have spatial index **extensions** that speed up geo queries. The lecture deliberately avoids them and teaches the **underlying idea** (grid partitioning) so you can design it yourself. (See §16 for how these relate.)

---

# 11. Approach 2 — Grid Partitioning

## 11.1 The big idea

> **Don't compare against all 500 M points. Slice the world into cells (grids). Search only the user's cell and its neighbours; ignore the rest.**

```
 Entire map  (500 M locations)
 ┌───────────────────────────────────────────────────────────┐
 │  ┌─────────────────┐      x    x     x      x             │
 │  │ x   x     x     │   ◄── ignore (far away cells)        │
 │  │   x  ╭───╮   x  │                                      │
 │  │ x   ╱ ●  ╲ x    │      .      .      .                 │
 │  │    │  x   │     │                                      │
 │  │ x   ╲    ╱   x  │      .      .      .                 │
 │  │   x  ╰──╯       │                                      │
 │  └─────────────────┘                                      │
 │   ▲ search only this region (a few cells)                 │
 └───────────────────────────────────────────────────────────┘
        Brute force: O(N)       Grid:  O(points in a few cells)  ≪ N
```

## 11.2 Step-by-step

### (1) Partition the map into equal grid cells

Each cell has an ID (e.g., 1…N). Cell width example from the board: **5 km**.

```
        ◄──────────── width ─────────────►
        ┌──────┬──────┬──────┬──────┬──────┐
        │ 5km  │ 5km  │ 5km  │ 5km  │  …   │
        ├──────┼──────┼──────┼──────┼──────┤
        │  1   │  2   │  3   │  4   │  5   │
        ├──────┼──────┼──────┼──────┼──────┤
        │  6   │  7●  │  8   │  9   │  10  │   ● = user is in cell 7
        ├──────┼──────┼──────┼──────┼──────┤
        │  11  │  12  │  13  │  14  │  15  │
        └──────┴──────┴──────┴──────┴──────┘
```

### (2) Add a `grid_id` column to each location and **index it**

```
 Location table (updated)
 ┌─────────────┬───────────┬────────────┬──────────┐
 │ location_id │ longitude │  latitude  │ grid_id  │  ← NEW, indexed
 ├─────────────┼───────────┼────────────┼──────────┤
 │ 9001        │ 74.35     │ 31.52      │ 7        │
 │ 9002        │ 74.36     │ 31.53      │ 7        │
 │ 9003        │ 74.40     │ 31.60      │ 8        │
 └─────────────┴───────────┴────────────┴──────────┘
```

### (3) Query algorithm

```
 1. (x, y)  ──► f()  ──► grid_id          (pure arithmetic, O(1), CPU nanoseconds)
 2. grid_id ──► g()  ──► neighbour grids  (O(1) lookup, e.g. 7 → {2, 6, 8, 12})
 3. Query:  SELECT * FROM locations WHERE grid_id IN (7, 2, 8, 12, 6)
 4. Apply exact distance filter (square or radial) on this small candidate set
```

```mermaid
flowchart LR
    A["User x, y"] -->|"f - O(1)"| B["grid_id = 7"]
    B -->|"g - O(1)"| C["neighbours 2, 6, 8, 12"]
    C --> D["SELECT ... WHERE grid_id IN (7,2,6,8,12)"]
    D --> E["Exact distance filter (square or radial)"]
    E --> F["Ranked results"]
```

### How `f(x, y) → grid_id` works (simple version)

```
 cell_size = 5 km
 col = floor(x / cell_size)
 row = floor(y / cell_size)
 grid_id = row * NUM_COLS + col          ← pure math; no DB call
```

### Why also fetch the neighbours?

If the user stands near the **edge** of a cell, the nearest hotels may be in the **adjacent** cell:

```
        ┌───────┬───────┐
        │   2   │   3   │
        ├───────┼───────┤
        │ x   ● │ x  x  │     ● is in cell 7 but near its right edge;
        │   7   │   8   │     hotels in cell 8 are closer than hotels in 7's far corner
        └───────┴───────┘     → must search 7 AND neighbours
```

## 11.3 Search radius vs search space

| | Brute force | Grid |
|---|---|---|
| Rows examined | 500 M | ≈ 10,000 – 20,000 (the board writes 20,000 / 10,000) |
| Complexity | O(N) | O(k), k ≪ N |
| Index usable | No (expression on columns) | **Yes** (`grid_id` indexed) |

The board: **"Search radius space → reduce → table scan is faster"** — a table scan over ~10–20 K rows is trivial.

```
  500 M rows  ──grid──►  ~20,000 rows  ──grid──► ~10,000 rows   (depends on cell size & density)
```

## 11.4 The trade-off: fixed grid size → **hot grids**

> *"Trade-off — grid ID fixed."*

Population is **not uniform**. A 5 km × 5 km cell in central Paris or Dubai may hold **100 M…** (board: "100M — Hot grid") more locations than a cell in the Sahara.

```
 Sparse cell (desert)                 Dense cell (Manhattan / Dubai Marina)
 ┌─────────┐                           ┌─────────┐
 │    .    │   ~10 locations           │x x x x x│   ~100,000 locations
 │         │   ✔ trivial               │x x x x x│   ✘ HOT GRID: scanning is slow
 │    .    │                           │x x x x x│     and this single shard melts
 └─────────┘                           └─────────┘
```

Consequences:
1. A **hot grid** makes queries inside it slow (P99 blown).
2. The **shard/node** that holds the hot grid receives disproportionate traffic (**hot shard**).

Solutions are in §13 (smaller cells in dense areas, shard by region, quadtree/adaptive cells, replicas) and §16 (quadtree, geohash, S2, H3).

## 11.5 The "expanding radius" problem

What if the user's cell and neighbours contain **zero** results (e.g., rural area)? The system **widens the search**:

```
 Attempt 1: search radius r      → empty
 Attempt 2: search radius 2r     → empty
 Attempt 3: search radius 3r     → empty
 Attempt 4: search radius 4r     → found ✔

 1 user search  =  up to 4 DB queries
```

```mermaid
flowchart TD
    S["Start: radius r"] --> Q1{"Any results?"}
    Q1 -- Yes --> OK["Return results"]
    Q1 -- No --> W["Widen radius: 2r, 3r, 4r ..."]
    W --> Q1
```

**Capacity impact:** `100,000 QPS × 4 queries = 400,000 DB QPS` — the board labels this a **"disaster"** (4× amplification!). Mitigations: cap the number of expansions, pre-compute "empty cell → nearest populated cell", and cache.

## 11.6 Square vs radial filtering

After selecting candidate cells, the exact condition is either:
- **Square** — keep everything inside the combined cells (cheap, slightly generous).
- **Radial** — keep only those within true distance `R` (more accurate; apply `distance ≤ R` on the small candidate set).

```sql
SELECT *
FROM   locations
WHERE  grid_id IN (7, 2, 8, 12, 6)       -- cheap, uses index
  AND  <square | radial distance check>; -- only on ~10K rows
```

---

# 12. Approach 2 (cont.) — Cache the Grid in Memory (Redis)

## 12.1 Motivation

Even with `grid_id`, one DB node cannot serve **100K QPS** (a typical DB node handles maybe ~5 K QPS). The index is small enough to hold **in memory**, so **offload** the lookup to a fast in-memory store.

## 12.2 Data structure: `grid_id → [location_id, …]`

A **key-value** mapping:

| Key (`grid_id`, 4 B) | Value (list of `location_id`, 8 B each) |
|---|---|
| `grid-101` | `[loc-1, loc-2, loc-3]` |
| `grid-102` | `[loc-500, loc-501, loc-501, …]` |
| `grid-7` | `[ … 500 ids … ]` |
| `grid-8` | `[ … 1,700 ids … ]` |
| `grid-10` | `[ … 1,000 ids … ]` |

Lookup in a hash map is **O(1)**.

```
  Redis (hash map)
  ┌──────────┬────────────────────────────────────────┐
  │ grid-7   │ [ loc_a, loc_b, loc_c, ... 500 ids ]   │   O(1)
  │ grid-8   │ [ ......................... 1,700 ids ]│   O(1)
  │ grid-10  │ [ ......................... 1,000 ids ]│   O(1)
  └──────────┴────────────────────────────────────────┘
```

## 12.3 Query flow (2 hops)

1. Backend computes `grid_id` and neighbours (CPU, ns).
2. Backend asks **Redis**: `MGET grid-7 grid-2 grid-8 grid-12 grid-6` → candidate `location_id`s.
3. Backend (optionally) filters/sorts these (e.g., take top 10 by nearest/rating).
4. For the top results only, fetch **metadata** (name, photo URL, price) by `location_id` from the **database / replicas** — an O(1) primary-key lookup.

```mermaid
sequenceDiagram
    participant U as User
    participant LB as Load Balancer
    participant BE as Backend
    participant RD as Redis (grid index)
    participant RP as DB Read Replicas
    U->>LB: search(lat, long, R)
    LB->>BE: forward
    BE->>BE: compute grid_id + neighbours (CPU, ns)
    BE->>RD: MGET grid ids   (O(1) each)
    RD-->>BE: candidate location_ids
    BE->>BE: filter by distance, sort, take top 10
    BE->>RP: get metadata by location_id  (O(1) PK lookup)
    RP-->>BE: name, photos, rating ...
    BE-->>U: ranked, paginated results
```

```
                                   ┌────────► Redis (grid → location_ids)  O(1)
 User ─► LB ─► Backend ───────────┤
                │                  └────────► Replica DB (metadata by id)   O(1)
                └─ in-memory: compute grid_id / neighbours (CPU, nanoseconds)
```

## 12.4 Memory calculation (does it fit in RAM?)

**Step 1 — number of grids**

```
 Earth surface area ≈ 200 million sq. miles   (board: 200 M)
 Grid cell size     = 10 sq. miles
 # grids = 200 M / 10 = 20 M grids            → 20 M keys
```

> The board notes **20 M grids ↔ 500 M locations** → average ≈ 25 locations per grid (very non-uniform in reality; hence hot grids).

**Step 2 — memory for values (location IDs)**

```
 location_id = 8 B
 500 M locations × 8 B = 4 GB                 ← memory for all location IDs
```

**Step 3 — memory for keys**

```
 grid_id = 4 B
 20 M grids × 4 B = 80 MB                     ← keys only (tiny)
```

**Step 4 — optional: also keep coordinates in memory (to filter by exact distance without hitting the DB)**

```
 per location: location_id 8 B + lat 8 B + long 8 B (doubles)
 500 M × (8 + 8 + 8) B ≈ 12 GB                ← board: "~12 GB {long, lat, loc_id}"
```

**Step 5 — 5-year projection (×2.5)**

```
  4 GB  ──► ~10 GB   (location ids only)
 12 GB  ──► ~25–30 GB (ids + coordinates)
```

**Conclusion:** the entire geo index fits in **a single large machine's RAM** (tens of GB). Memory is cheap relative to a 400 GB database.

| Component | Today | 5 years |
|---|---|---|
| Keys (80 MB) | 80 MB | ~200 MB |
| IDs only | ~4 GB | ~10 GB |
| IDs + lat/long | ~12 GB | ~25–30 GB |

## 12.5 Why "12 GB in memory" vs "20 GB"?

The board contrasts the in-memory index (~12 GB growing to ~25 GB) against the **~400 GB database** (growing to ~1 TB, or ~1.2 TB with larger scale). Serving the hot path from a **~12–25 GB cache** is vastly cheaper and faster than scaling a 400 GB+ DB to 100K QPS.

## 12.6 Redis vs database for this lookup

| | Database lookup | Redis lookup |
|---|---|---|
| Medium | Disk (+ buffer cache) | RAM |
| Latency | ms | sub-ms |
| QPS per node | ~5 K | ~100 K |
| Cost per QPS | High | Low |
| Persistence | Durable | Rebuildable from DB (cache) |

## 12.7 Keeping the cache fresh

Since writes are rare (~4/s), **batch updates** rebuild or incrementally patch the grid lists after vendor verification. **Redis key expiry (TTL)** can also refresh stale entries; on a miss, the backend rebuilds the key from the DB.

```mermaid
flowchart LR
    DB[("DB")] -- "periodic batch" --> RD[("Redis grid index")]
    V["Vendor adds location"] --> Q[["Queue"]] --> W["Verify worker"] --> DB
    BE["Backend"] -- "cache miss" --> DB
    BE -- "read" --> RD
```

---

# 13. Scaling: Sharding, Hot Grids, Replication

## 13.1 Why shard?

Even if the data fits one box, **throughput** doesn't. Sharding splits data **horizontally** across nodes; replication copies it for **read throughput & availability**.

## 13.2 Regional sharding

Because users search *near themselves*, it is natural to shard **by region**: a search from Pakistan rarely needs data from the USA.

```
              ┌────────────┐
 Query (PAK) ─►  Router    ├──► Shard PAK
 Query (EU)  ─►  (by lat/   ├──► Shard EU   (e.g., ~400 M locations — heavier)
 Query (USA) ─►   long)     ├──► Shard USA
 Query (Asia)─►            ├──► Shard Asia
              └────────────┘
```

```mermaid
flowchart TB
    Q["Search request"] --> R["Geo router"]
    R --> S1[("Shard PAK")]
    R --> S2[("Shard EU")]
    R --> S3[("Shard USA")]
    R --> S4[("Shard Asia")]
```

### Edge case: searching near a shard border

A search near a boundary needs **both** shards. Use **overlapping regions** (border strips, ~1 km shown on board) so each shard also holds a thin band of its neighbour's data, avoiding cross-shard fan-out.

```
        ┌─────────────┐
        │   shard A   │
   ┌────┼─────────────┼────┐
   │ B' │             │ C' │      B', C' = ~1 km overlap strips replicated from neighbours
   │    │   shard X   │    │
   └────┼─────────────┼────┘
        │   shard D   │
        └─────────────┘
```

## 13.3 Hot grids / hot shards

Dense areas overload the shard that owns them.

| Technique | How it helps |
|---|---|
| **Smaller cells in dense areas** (adaptive grid / quadtree) | Keeps per-cell candidate count bounded |
| **Dedicated shard for hot region** | Isolates blast radius |
| **More replicas for hot shards** | Spreads read load |
| **Cache hot results** (query-result cache) | Popular queries answered without recompute |
| **Consistent hashing within a region** | Even key distribution |

Visual from the board: a world map (satsig lat/long) with a **dense cluster over the Middle East/North Africa region** marked "hot shard/grid" — the real-world population is uneven.

```
 World map                                  Hot region  ───►  split into sub-grids
 ┌─────────────────────────────────┐        ┌───────────┐       ┌──┬──┬──┬──┐
 │                ▓▓▓▓             │        │▓▓▓▓▓▓▓▓▓▓▓│       │▓▓│▓▓│▓ │▓▓│
 │       ░░    ▓▓▓▓▓▓▓▓▓  ░░      │  ───►  │▓▓▓▓▓▓▓▓▓▓▓│  ───► ├──┼──┼──┼──┤
 │   ░░        ▓▓▓▓▓▓      ░░     │        │▓▓▓▓▓▓▓▓▓▓▓│       │▓▓│▓▓│▓▓│▓ │
 └─────────────────────────────────┘        └───────────┘       └──┴──┴──┴──┘
 ▓ = very dense   ░ = sparse                1 big hot cell      many small cells
```

## 13.4 Read replicas (QPS-driven)

```
 Capacity of one DB node        ≈ 5,000 QPS
 Required                       = 100,000 QPS
 Replicas needed                = 100,000 / 5,000 = 20 replicas
```

```mermaid
flowchart LR
    BE["Backends"] --> P[("Primary - writes")]
    P -- replicate --> R1[("Replica 1")]
    P -- replicate --> R2[("Replica 2")]
    P -- replicate --> R3[("Replica ...")]
    P -- replicate --> R20[("Replica 20")]
    BE -- "reads" --> R1
    BE -- "reads" --> R2
    BE -- "reads" --> R3
    BE -- "reads" --> R20
```

```
        writes (~4 QPS)                 reads (100,000 QPS)
            │                            │ │ │ │
            ▼                            ▼ ▼ ▼ ▼
        ┌───────┐   replication    ┌────┐┌────┐┌────┐ ... ┌────┐
        │ Primary│ ───────────────►│ R1 ││ R2 ││ R3 │     │R20 │   each ≈ 5,000 QPS
        └───────┘                  └────┘└────┘└────┘     └────┘
```

Because the system is **read-heavy with almost no writes**, replication lag is negligible and **eventual consistency is acceptable** (§8).

## 13.5 Redis scaling

If a single Redis can do ~100 K QPS, a handful of Redis replicas gives headroom for the 250 K QPS year-5 target plus burst/failover capacity. Place Redis **in each region** next to the backend to keep P99 < 150 ms.

---

# 14. Compute Sizing & Cost Estimation

## 14.1 How many servers? (core-based estimate)

**Little's-Law-style reasoning:** if each request occupies a core for `T` seconds and there are `Q` requests/second, you need about `Q × T` cores busy at once. Add a buffer for headroom.

```
 # cores = QPS × latency × safety_factor
        = 100,000 × 150 ms × 1.5
        = 100,000 × 0.15 s × 1.5
        ≈ 22,500 cores
```

| Machine type | Servers needed |
|---|---|
| 4-core machines | 22,500 / 4 ≈ **5,625 servers** |
| 8-core machines | 22,500 / 8 ≈ **2,800 servers** |

## 14.2 The power of latency reduction

The board shows how **cutting latency** cuts hardware **linearly**:

| Request time (compute) | Cores (×1.5) | 4-core servers | 8-core servers |
|---|---|---|---|
| **150 ms** | ~22,500 | **5,625** | **2,800** |
| **15 ms** | ~2,250 | **562** | **280** |
| **1.5 ms** | ~225 | **56** | **28** |

```mermaid
xychart-beta
    title "Servers needed vs per-request time (4-core machines)"
    x-axis ["150 ms", "15 ms", "1.5 ms"]
    y-axis "Servers" 0 --> 6000
    bar [5625, 562, 56]
```

> **Insight:** moving the work from a **150 ms DB scan** to a **1.5 ms in-memory lookup** shrinks the fleet from thousands of servers to dozens. That is *why* the cache design matters: it is mostly a **cost** decision, not just a speed one.

## 14.3 Cost estimate (board numbers)

| Item | Calculation | Monthly cost |
|---|---|---|
| App servers | ~5,000 servers × ~$50 | **≈ $250,000 / month** |
| DB replicas | 400 GB DB → ~$3,000/month per node × 20 replicas | **≈ $60,000 / month** |
| **Total infra** | | **≈ $310,000 ≈ $300 K / month** |

```
 servers : 5,000 × $50      = $250,000 / mo
 database: $3,000 × 20      = $ 60,000 / mo
 ─────────────────────────────────────────
 total                      ≈ $310,000 / mo  ("≈ 300 K USD/month" on board)
```

(The board also notes an alternative where Redis serves **~100K QPS** per node and a few DB nodes handle only the **~5,000 QPS** of cache misses/metadata — this is the intended optimized architecture.)

## 14.4 Business-perspective check

The system only makes sense if **profit > cost**. The lecture's argument: the product must generate at least the infrastructure cost (**~$300 K/month**) in value (bookings/commission/ads). Engineers must be able to justify cost vs business value.

```mermaid
flowchart LR
    I["Infra cost ~ $300K / month"] --> D{"Product value > cost?"}
    P["Revenue from bookings, ads, commissions"] --> D
    D -- Yes --> G["Build it, then optimize"]
    D -- No --> X["Reduce scope / cost, or rethink"]
```

---

# 15. Cost Reduction & Optimization Strategy

## 15.1 Cost-reduction methods listed on the board

| Method | Detail | Example impact |
|---|---|---|
| **Deletion policy** | Delete data older than N years (e.g., stale photos > 1 year, per board note "1 year → stale → delete") | Cuts petabytes of storage |
| **Image compression** | 6 MB → 750 KB (8× smaller) | Saves ~12 PB |
| **Schema optimization** | 1-byte category instead of string; right-sized ints | Saves GBs; fewer pages to read |
| **Memory optimization** | 4-byte grid IDs; store IDs not full rows in cache | Keeps index in RAM |
| **Extra VMs (only if needed)** | Scale out last, not first | Avoids over-provisioning |
| **Redis key expiry (TTL)** | Evict cold keys | Smaller memory footprint |
| **Infra optimization** | Right-size instances, reserved/spot, tiered storage | Direct $$ savings |

## 15.2 Cost optimization vs latency optimization

The board distinguishes **what to optimize**:

```
  P99 = 150 ms  ──optimize──►  1.5 ms        ← huge win on servers (§14.2)
        "Do the work RIGHT"  → optimize what actually matters
        "Premature optimization is the mother of all evils"
```

**Guideline:** first make it **work**, measure, then **optimize the real bottleneck**. Don't micro-optimize before knowing where the cost is.

## 15.3 Business angle: ROI of optimizations

A worked "business angle" example from the board:

```
 Photo storage:  750 KB per photo  →  ~$96,000 / month
 Option: shrink to 250 KB          →  roughly 1/3 the storage cost

 Retention policy trade-off:
    Keep photos 12 months  vs  5 years  vs  10 years
    ROI = (value of old photos to users/bookings) vs (storage cost)
```

Decision framing: *"Is a 10-year-old photo worth ~$X/month to keep hot?"* Almost always no → **tier it or delete it**.

## 15.4 Technical debt vs speed (board's side discussion)

- **Fast delivery** may create **technical debt**; sometimes that is the *right* business call (ship now, refactor later).
- The role of an engineer is to **make cost, feasibility and business value explicit** so leadership can decide (the board lists *Cost → Feasibility → Business* as the decision chain, with examples like "100 M users vs 99 M profit / 1 M loss").

```mermaid
flowchart LR
    C["Cost"] --> F["Feasibility"] --> B["Business value"]
    B --> D{"Decision"}
    D --> Ship["Ship fast (accept tech debt)"]
    D --> Opt["Invest in optimization"]
```

---

# 16. Extra: Production-Grade Geo Indexes

> The whiteboard teaches a **fixed grid**. Real systems use smarter variants of the *same idea*. Knowing these makes you interview-ready.

## 16.1 Comparison

| Index | Core idea | Handles uneven density? | Used by |
|---|---|---|---|
| **Fixed grid** (lecture) | Equal square cells + hash map | ❌ No (hot grids) | Simple systems |
| **Geohash** | Encode lat/long as a string; shared prefix ⇒ nearby | ⚠️ Partly (choose prefix length) | Redis GEO, Elasticsearch, DynamoDB patterns |
| **Quadtree** | Recursively split a cell into 4 when it holds > K points | ✅ Yes | Custom in-memory indexes, game engines |
| **Google S2** | Sphere mapped to a cube; Hilbert curve cell IDs (64-bit) | ✅ Hierarchical cells | Google Maps, MongoDB 2dsphere |
| **Uber H3** | Hexagonal hierarchical grid | ✅ Hierarchical, uniform neighbours | Uber |
| **R-tree / GiST** | Tree of bounding rectangles | ✅ Yes | PostGIS, MySQL spatial, SQLite R*Tree |

## 16.2 Geohash

Interleave bits of latitude and longitude → base-32 string. **Longer string = smaller cell.**

```
 Geohash   Approx. cell size
 ───────   ─────────────────
 "t"       ~5,000 km
 "tt"      ~1,250 km × 625 km
 "tt5"     ~156 km × 156 km
 "tt5x"    ~39 km × 19.5 km
 "tt5xb"   ~4.9 km × 4.9 km        ← neighbourhood level
 "tt5xbd"  ~1.2 km × 0.6 km

 Nearby places share a common prefix:
   Hotel A:  tt5xbd7q
   Hotel B:  tt5xbd9k      ← same prefix "tt5xbd" ⇒ close together
   Hotel C:  ttd0m2zp      ← different prefix ⇒ far
```

Search = compute user's geohash at the right precision + its 8 neighbours → `WHERE geohash LIKE 'tt5xb%'` (prefix index) or Redis `GEOSEARCH`.

**Weakness:** the *boundary problem* — two points can be adjacent yet have different prefixes (across a cell boundary). Fix: always query neighbours too (same as §11.2).

## 16.3 Quadtree

Split a cell into 4 children **only when it's overloaded** (e.g., > 500 locations). Dense areas get deep, sparse areas stay shallow.

```
 Level 0: whole world           Level 2 (dense city gets subdivided):
 ┌──────────┬──────────┐        ┌─────┬─────┬──────────┐
 │          │          │        │     │     │          │
 │    A     │    B     │        ├──┬──┼─────┤    B     │
 │          │          │        │▓▓│▓▓│  C  │          │
 ├──────────┼──────────┤        ├──┼──┤     │          │
 │          │          │        │▓▓│▓▓├─────┴──────────┤
 │    C     │    D     │        │  │  │       D        │
 └──────────┴──────────┘        └──┴──┴────────────────┘
                                 ▓ = dense city, subdivided further
```

```mermaid
flowchart TD
    W["World (root)"] --> A["NW"]
    W --> B["NE"]
    W --> C["SW"]
    W --> D["SE - dense"]
    D --> D1["SE-NW"]
    D --> D2["SE-NE"]
    D --> D3["SE-SW"]
    D --> D4["SE-SE - dense"]
    D4 --> D41["... leaf: ≤ K points"]
```

- **Search:** descend to the leaf containing the user, then expand to sibling/neighbour leaves until `n` results.
- **Memory:** only leaves with data are materialized → small.
- **Update cost:** splitting/merging nodes (fine for static data like hotels).

## 16.4 S2 / H3 (brief)

- **S2:** cells have **64-bit IDs** ordered along a space-filling (Hilbert) curve, so a region is a **small set of ID ranges** → ideal for B-tree range scans.
- **H3:** hexagons have **equidistant neighbours** (6), eliminating the diagonal-distance quirk of squares.

## 16.5 Relationship to what the lecture built

```
 Lecture's fixed grid  ──►  Geohash (string-encoded grid)
                        ──►  Quadtree (adaptive grid)
                        ──►  S2 / H3 (hierarchical, sphere-aware)
                        ──►  R-tree / GiST (database-native spatial index)

 All of them do the same thing: O(1)/O(log N) "where am I" → small candidate set → exact filter.
```

---

# 17. Extra: Ranking, Filtering, Pagination, Autocomplete

## 17.1 Two-stage pipeline: **Retrieve → Rank**

```mermaid
flowchart LR
    A["500M locations"] -->|"Stage 1: geo retrieval via grid/Redis"| B["~1,000-10,000 candidates"]
    B -->|"Stage 2: filter (category, price, availability)"| C["~500 candidates"]
    C -->|"Stage 3: rank (score)"| D["Top K"]
    D -->|"Stage 4: paginate"| E["Page of 20"]
```

Never rank 500 M items. Geography shrinks the set first; **then** the expensive scoring runs on a few hundred items.

## 17.2 Ranking score (illustrative)

```
 score = w1 · relevance(query)
       + w2 · (1 / distance)
       + w3 · avg_rating
       + w4 · log(#reviews)
       + w5 · popularity(bookings)
       − w6 · price_penalty
       + w7 · sponsored_boost
```

| Signal (from board) | Why |
|---|---|
| Sponsored ad | Monetization (clearly labelled) |
| Popularity | Social proof |
| Avg rating | Quality |
| Price | Budget match |
| Max # reviews | Confidence in rating |

Weights tuned via **A/B testing** on booking conversion.

## 17.3 Filters

- **Category** (1-byte enum) — cheap equality filter applied on candidates.
- **Price range, amenities, availability** — applied after geo retrieval; some via secondary indexes, availability via the Inventory service.

## 17.4 Pagination (design notes)

- Compute the ranked list **once**, store it under a **short-lived cache key** (`search_id`, TTL ≈ minutes), return `page_token = (search_id, offset)`.
- Subsequent pages are **O(1) slices** — no re-running the geo query.

## 17.5 Autocomplete (flagged by the board as "another feature")

Separate system: suggests places as the user types.

```
 User types "lah" ─► Autocomplete service ─► Trie / prefix index ─► ["Lahore", "Lahore Fort", "Lahore Airport"]
                           (cache hot prefixes; < 50 ms; rank by popularity)
```

```mermaid
flowchart LR
    T["Typing: 'lah'"] --> AC["Autocomplete service"]
    AC --> TR[("Trie / prefix index in memory")]
    AC --> CH[("Cache of hot prefixes")]
    TR --> S["Suggestions ranked by popularity"]
```

Key points: **trie** or **n-gram index**, **debounce** on the client, **top-K per prefix precomputed**, personalization optional.

---

# 18. Extra: Availability, Consistency, Failure Handling

## 18.1 Eliminating the SPOF

The brute-force design had a **single DB = SPOF**. Fixes:

| Component | Redundancy |
|---|---|
| Load balancer | Active-active pair / managed LB across AZs |
| Backend | Stateless, N instances behind LB, autoscaled |
| Redis | Primary + replicas, automatic failover (e.g., Sentinel/Cluster) |
| Database | Primary + replicas across AZs, automated failover |
| Region | Multi-region deployment ("high regional availability") |

## 18.2 Multi-region layout

```mermaid
flowchart TB
    DNS["Geo DNS / Global LB"] --> R1
    DNS --> R2
    subgraph R1["Region: Asia"]
        LB1["LB"] --> BE1["Backends"] --> RD1[("Redis")] 
        BE1 --> DB1[("DB primary + replicas")]
    end
    subgraph R2["Region: Europe"]
        LB2["LB"] --> BE2["Backends"] --> RD2[("Redis")]
        BE2 --> DB2[("DB primary + replicas")]
    end
    DB1 <-. async replication .-> DB2
```

## 18.3 Failure scenarios

| Failure | Impact | Mitigation |
|---|---|---|
| Redis node dies | Cache miss storm to DB | Replicas + failover; request coalescing; rate-limit; fallback to DB grid query |
| DB replica dies | Reduced read capacity | Spare capacity (N+2), LB health checks |
| Hot grid spike | One shard overloaded | Adaptive cells, extra replicas, result caching |
| Cache stampede (many keys expire at once) | DB overload | Jittered TTLs, locking/single-flight |
| Region outage | Region's users affected | Geo-failover to nearest region |
| Slow dependency (metadata DB) | P99 breach | Timeouts, circuit breaker, serve partial results |

## 18.4 Consistency model

- **Search index:** eventually consistent (24–72 h verification window anyway).
- **Reviews:** a new review may take seconds–minutes to appear in aggregates.
- **Availability/price:** *must* be accurate at booking time → the **Reservation/Inventory** services are strongly consistent; the search page shows a possibly-stale price and **re-validates on click/checkout**.

```
 Search (AP, eventually consistent)  ──►  Reservation (CP, strongly consistent)
   "fast, may be slightly stale"            "slow-path, must be right"
```

## 18.5 Monitoring (what to watch)

P50/P95/**P99 latency**, QPS, error rate, cache hit ratio, Redis memory, replica lag, hot-shard skew, CDN hit ratio, S3 egress cost, "empty-result rate" (expanding-radius frequency).

---

# 19. Final Architecture

## 19.1 End-to-end diagram

```mermaid
flowchart TB
    subgraph Client
        APP["Web / Mobile app"]
    end

    APP --> CDN["CDN (photos)"]
    APP --> GLB["Geo DNS / Global LB"]
    GLB --> LB["Regional Load Balancer"]

    subgraph SearchPath["Search path (read-heavy, ~100K QPS)"]
        LB --> BE["Search backends (stateless)"]
        BE --> RD[("Redis: grid_id → location_ids")]
        BE --> RR[("DB read replicas: location metadata")]
        BE --> RV[("Review store (covering index)")]
    end

    CDN --> S3[("S3 photos, tiered via lifecycle")]

    subgraph WritePath["Write path (~4 QPS, async)"]
        VEND["Vendor portal"] --> Q[["Queue / Kafka"]]
        Q --> VER["Verification workers 24-72h"]
        VER --> PDB[("Primary DB")]
        PDB --> RR
        PDB --> BATCH["Batch indexer"]
        BATCH --> RD
        VEND --> UP["Photo upload"] --> S3
    end

    BE -. ranking .-> RANK["Ranking / filter module"]
    BE -. availability check .-> INV["Inventory service"]
```

## 19.2 ASCII version

```
                                   ┌──────────────┐
   User ───► Geo DNS ───► LB ────► │ Search BE xN │ ───┬──► Redis (grid → ids)        ~O(1), RAM
     │                             └──────┬───────┘    ├──► DB read replicas (metadata) ~O(1) PK
     │                                    │            └──► Review store (covering idx)
     │                                    └─► Ranking / filters / availability check
     │
     └──► CDN ──► S3 (photos, tiered: Standard → IA → Glacier → delete)

   Vendor ─► Queue/Kafka ─► Verify workers (24-72h) ─► Primary DB ─┬─► replicas
                                                                   └─► Batch indexer ─► Redis
```

## 19.3 Request walk-through (the "read path")

1. User opens the app → sends `GET /v1/search_location?lat&long&radius`.
2. Load balancer → stateless **Search backend**.
3. Backend computes **grid_id + neighbours** in nanoseconds (pure math).
4. Backend `MGET`s the grids from **Redis** (O(1)).
5. Backend filters by distance, applies category/price filters, **ranks**, takes top 20.
6. Backend fetches **metadata** for those 20 ids from **read replicas** (O(1) each).
7. Response includes photo **CDN URLs**; the client loads images from the nearest CDN edge.
8. Total budget: **P99 < 150 ms** (typically a few ms in compute, a few ms in Redis, a few ms in DB, plus network).

## 19.4 Latency budget (illustrative)

```
 Network (client ↔ edge)              ~40 ms
 LB + backend compute (grid, filter)    ~5 ms
 Redis MGET                             ~2 ms
 DB metadata fetch (replicas, parallel) ~10 ms
 Ranking + serialization                ~8 ms
 Headroom for tail latency             ~85 ms
 ─────────────────────────────────────────────
 P99 target                          < 150 ms ✔
```

## 19.5 Evolution summary (what each approach fixed)

| Approach | Search cost | Throughput | Problem it solves | New problem introduced |
|---|---|---|---|---|
| 1. Table scan | O(N) | < 100 QPS | — | Too slow, SPOF |
| 2a. Grid + `grid_id` index | O(k) | ~5 K/node | Narrowed search space | Hot grids, DB still bottleneck |
| 2b. Grid in Redis | O(1) lookup | ~100 K/node | In-memory speed, tiny cost | Cache freshness, memory sizing |
| 3. Sharded/replicated + adaptive cells | O(1) | 250 K+ | Scale, hot shards, availability | Operational complexity |

---

# 20. Static vs Dynamic Locations (Booking.com vs Uber/Careem)

The board's last system-design note: **Uber / Careem** — location of **drivers and passengers** is **dynamic**.

## 20.1 Why the same design doesn't work as-is

| | Booking.com (static) | Uber/Careem (dynamic) |
|---|---|---|
| Entities moving | None | Drivers (and riders) |
| Update rate | ~4 writes/s | **~100,000 write QPS** (drivers updating positions every 3–5 s) |
| Read pattern | 100K search QPS | Reads (nearby drivers) also very high |
| Index freshness | Hours acceptable | **Seconds** |
| Storage of positions | Durable DB | **In-memory**, ephemeral (only the *latest* position matters) |

```
 Booking.com :  read-heavy      writes ≈ 4/s       ► cache aggressively, batch-update
 Uber        :  read AND write heavy, writes ≈ 100,000/s  ► in-memory geo index, frequent updates
```

## 20.2 How the grid idea adapts for Uber

```mermaid
flowchart LR
    D["Driver app: GPS every ~4s"] --> W["Location update service"]
    W --> M[("In-memory grid: grid_id → set of driver_ids")]
    P["Rider requests ride"] --> Q["Match service"]
    Q --> M
    M --> Q --> R["Nearest available drivers"]
    W -. "move driver old_grid → new_grid" .-> M
```

- Each update: **remove** driver from old grid set, **add** to new grid set (only when the driver crosses a cell boundary; otherwise just update coordinates).
- Use **smaller cells** (hundreds of metres) and **H3/S2**.
- Data is **ephemeral** (TTL on stale drivers) — losing it just means waiting for the next GPS ping.

---

# 21. Business & Soft-Skill Lessons from the Lecture

The last columns of the whiteboard are **not technical** but are part of the lecture's message.

## 21.1 "Business angle"
- Always attach **cost** and **value** to a design. An elegant design that costs more than it earns is a failed design.
- Express engineering trade-offs in **dollars** (servers, storage, egress), **time-to-market**, and **risk**.

## 21.2 ROI & technical debt
- ROI = value delivered ÷ cost incurred.
- **Technical debt** is a loan: speed now, interest later. Take it consciously, and document why.

## 21.3 Communication framework (from the board)

Three questions to ask in any discussion/negotiation:

```
 ① What is most important for THEM?                (understand their goals)
 ② What is most important for ME / YOU?            (clarify your own)
 ③ What is most important for the RELATIONSHIP?    →  "Yes" to long-term collaboration
```

## 21.4 "General conversation" model

| Element | Meaning |
|---|---|
| **Emotions** | Acknowledge feelings, yours and theirs |
| **Stakes** | What each side stands to win/lose |
| **Difference of opinion** | Normal; address it openly |

Outcome hierarchy:

```
  Lose–Lose   ✘   (both worse off)
  Win–Lose    ✘   (one side resentful → relationship damaged)
  Win–Win     ✔   (aim here — work to expand the pie)
```

```mermaid
flowchart LR
    LL["Lose-Lose (avoid)"] --> WW["Win-Win - target"]
    WL["Win-Lose (avoid)"] --> WW
```

---

# 22. Interview Cheat Sheet & Q&A

## 22.1 The 7-step answer template

```
 1. Clarify    → functional + non-functional requirements (QPS, latency, scale, growth)
 2. Estimate   → storage, memory, QPS, servers, cost (with 5-year growth ×2.5)
 3. Model      → schema + byte sizes + indexes
 4. API        → endpoints, params, pagination
 5. Design     → start naïve (table scan), find bottleneck, improve (grid → Redis)
 6. Scale      → shard, replicate, handle hot spots, availability, failure modes
 7. Optimize   → cost, latency, trade-offs, business justification
```

## 22.2 Key numbers to memorize

| Item | Number |
|---|---|
| Design scale | 500 M locations → 1,245 M (5 y), 100 K → 250 K QPS |
| Location row | ~793 B → ~400 GB → ~1 TB |
| Review row | ~525 B → ~250 GB → ~625 GB |
| Photo row | ~528 B → ~1.3 TB → ~3.3 TB |
| Photo blobs | 750 KB × 2.5 B ≈ 2 PB → ~4.5 PB |
| Write QPS | ~4 |
| Grids | 200 M sq mi ÷ 10 = 20 M (80 MB keys) |
| Redis index | ~4 GB (ids) / ~12 GB (ids+coords) → ~10 / ~25–30 GB |
| DB nodes for reads | 100 K / 5 K = 20 replicas |
| Cores | 100 K × 150 ms × 1.5 ≈ 22.5 K → 5.6 K (4-core) / 2.8 K (8-core) |
| Cost | ~$250 K servers + ~$60 K DB ≈ $300 K / month |

## 22.3 Likely interview questions

**Q1. Why not just use a lat/long B-tree index?**
A B-tree is one-dimensional; a `BETWEEN` on latitude returns a wide horizontal *band* that then needs filtering on longitude — still huge. Spatial indexes (grid/geohash/quadtree/R-tree) make proximity **two-dimensional** and local.

**Q2. How do you handle users on a cell edge?**
Always query the cell **plus its neighbours** (8 surrounding cells), then do an exact distance filter.

**Q3. What if a cell is huge (dense city)?**
Adaptive subdivision (quadtree), smaller cells for dense regions, dedicated shards + more replicas, and result caching.

**Q4. What if the area has no results?**
Expand the radius in bounded steps (cap attempts), or precompute nearest-populated-cell hints; beware **query amplification** (1 → 4 queries ⇒ 400 K QPS).

**Q5. Why Redis instead of the DB?**
Memory-resident, ~100 K QPS/node vs ~5 K, and the whole index is only tens of GB. It also reduces servers from thousands to dozens.

**Q6. How do new locations appear in search?**
Vendor → queue → verification (24–72 h) → primary DB → batch/incremental indexer → Redis. Eventual consistency is acceptable.

**Q7. How do you store photos?**
Binary in S3 (compressed 6 MB → 750 KB), metadata + URL in DB, served via CDN, lifecycle rules tier old photos down to Glacier and eventually delete.

**Q8. Clustered index choice for reviews?**
`(location_id, review_id)` — all reviews of a location contiguous (sequential I/O, fast reads) at the cost of page splits (slower writes). Reviews are read-heavy → worth it. Add a **covering index** for the hot read query.

**Q9. How is Uber different?**
Entities move → ~100 K write QPS; need in-memory, constantly-updated geo index with small cells (H3/S2) and ephemeral data.

**Q10. How would you cut cost further?**
Compression, lifecycle tiering, retention/deletion policy, CDN hit-ratio tuning, schema slimming, Redis TTLs, right-sized/reserved instances, caching ranked results.

---

# 23. Glossary

| Term | Meaning |
|---|---|
| **Proximity search** | Finding entities within a distance of a point |
| **QPS** | Queries per second |
| **P99** | 99th percentile latency |
| **SPOF** | Single point of failure |
| **Table scan** | Reading every row, O(N) |
| **Bounding box** | Rectangular pre-filter around a point |
| **Grid / cell** | Fixed-size square region of the map with an ID |
| **Hot grid / hot shard** | Over-loaded cell or node due to uneven density/traffic |
| **Sharding** | Splitting data horizontally across nodes |
| **Replication** | Copying data to extra nodes for read scale & HA |
| **Clustered index** | Index that defines the physical row order of the table |
| **Covering index** | Index containing all columns a query needs |
| **Page split** | Moving rows to a new page when inserting into a full page |
| **Random / sequential I/O** | Scattered vs contiguous disk access |
| **S3** | Amazon object storage |
| **Glacier / Deep Archive** | Cheapest, slowest S3 tiers |
| **Lifecycle policy** | Automatic tier-down/deletion rules |
| **CDN** | Edge cache network for static content |
| **Geohash** | String encoding of a lat/long cell |
| **Quadtree** | Adaptive recursive 4-way spatial partition |
| **S2 / H3** | Hierarchical spherical cell systems (Google / Uber) |
| **R-tree / GiST** | Tree-based database spatial indexes |
| **Eventual consistency** | Replicas converge after a delay |
| **ROI** | Return on investment |
| **Technical debt** | Future cost created by a shortcut taken now |

---

### Appendix: Quick formula sheet

```
 Compound growth      : future = present × 1.2^years         (1.2^5 ≈ 2.49)
 Write QPS            : writes_per_year / 31,536,000
 Cores needed         : QPS × latency_seconds × safety (1.5)
 Replicas needed      : target_QPS / QPS_per_node
 # grids              : surface_area / cell_area
 Cache memory         : #items × bytes_per_item
 Storage              : rows × row_bytes
 n bits               : 2ⁿ distinct values
```

*End of guide.*

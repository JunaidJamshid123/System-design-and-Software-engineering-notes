# Design a Search Autocomplete System

### A complete guide to Chapter 13 of *System Design Interview*: requirements and estimation, the data gathering and query services, the trie and its optimizations, the log/aggregate/build pipeline, trie storage, browser caching and sampling, trie updates and filtering, sharding, multiple languages and trending queries

> **What this covers:** the "design top-k" / typeahead question, the system behind the suggestions you see as you type into Google or Amazon. It follows the book's four steps:
> - the clarifying questions and the estimate (~24,000 QPS)
> - the simple design: a frequency table and a SQL query
> - the **trie** and its two key optimizations (cap the prefix length, cache the top k at every node)
> - the realistic **data gathering pipeline** (analytics logs → aggregators → workers → Trie DB → Trie Cache)
> - the **query service** (AJAX, browser caching, sampling), trie **create / update / delete**, and **sharding** with a shard map manager
> - the wrap-up: other languages, per-country tries and trending queries
>
> **Verified examples:** I implemented and measured everything:
> - the book's examples exactly (`tr` → true:35, try:29; the `be` node; updating `beer` from 10 to 30)
> - a Java trie over a synthetic workload of **994,092 distinct queries and 50 million searches**, built from real English word frequencies, comparing basic vs top-k-cached lookups
> - SQL `LIKE` vs range queries
> - the trie as a 6.5-million-key Redis table
> - log sampling accuracy, keystroke debounce and browser caching
> - shard balancing, trending queries with decayed counts, and Unicode pitfalls

---

## Table of contents

| Part | Topic |
| --- | --- |
| 0 | What autocomplete is |
| 1 | Step 1: Understand the problem and establish design scope |
| 2 | Step 2: High-level design (data gathering + query service) |
| 3 | Step 3: The trie data structure and its optimizations |
| 4 | Step 3: Data gathering service (logs → aggregators → workers → Trie DB/cache) |
| 5 | Step 3: Query service (AJAX, browser cache, sampling) |
| 6 | Step 3: Trie operations (create, update, delete) |
| 7 | Step 3: Scale the storage (sharding) |
| 8 | Step 4: Wrap-up (multiple languages, countries, trending queries) |
| 9 | A working implementation (Java, tested) |
| 10 | Mock interview walkthrough |
| 11 | Interview questions and answers |
| 12 | Cheat sheet |

---

# 0. What Autocomplete Is

As you type into Google's or Amazon's search box, matching searches appear under it. The feature goes by many names: **autocomplete, typeahead, search-as-you-type, incremental search**. The interview question is also called **"design top k"** or **"design top k most searched queries"**.

```mermaid
flowchart TB
    BOX["Search box: dinner|"] --> S1["dinner ideas"]
    BOX --> S2["dinner recipes"]
    BOX --> S3["dinner near me"]
    BOX --> S4["dinner rolls"]
    BOX --> S5["dinner party ideas"]
```

Every keystroke is a request: typing "dinner" sends six.

```mermaid
sequenceDiagram
    participant U as User typing
    participant S as Autocomplete service
    U->>S: search?q=d
    U->>S: search?q=di
    U->>S: search?q=din
    U->>S: search?q=dinn
    U->>S: search?q=dinne
    U->>S: search?q=dinner
    S-->>U: top 5 suggestions for each prefix
```

---

# 1. Step 1: Understand the Problem and Establish Design Scope

## 1.1 Clarifying conversation

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer
    C->>I: Match only at the beginning of a query, or in the middle too?
    I-->>C: Only at the beginning.
    C->>I: How many suggestions?
    I-->>C: 5.
    C->>I: How do we choose the 5?
    I-->>C: Popularity, by historical query frequency.
    C->>I: Spell check?
    I-->>C: No spell check or autocorrect.
    C->>I: English only?
    I-->>C: Yes. Multi-language if time allows.
    C->>I: Capital letters and special characters?
    I-->>C: No, all queries are lowercase alphabetic.
    C->>I: How many users?
    I-->>C: 10 million DAU.
```

## 1.2 Requirements

| Requirement | Meaning |
| --- | --- |
| **Fast response time** | Suggestions must appear as the user types. Facebook's typeahead article says results must come back within **100 ms**, or the UI stutters |
| **Relevant** | Suggestions match the search term |
| **Sorted** | By popularity (or another ranking model) |
| **Scalable** | Handles high traffic |
| **Highly available** | Keeps working when parts of the system are offline, slow or hitting network errors |

## 1.3 Back-of-the-envelope estimation

| Assumption / step | Value |
| --- | --- |
| DAU | 10 million |
| Searches per user per day | 10 |
| Bytes per query | 4 words × 5 characters = **20 bytes** (ASCII) |
| Requests per search | One per character typed ≈ **20** |
| **QPS** | 10M × 10 × 20 ÷ 86,400 ≈ 23,100, rounded to **~24,000** |
| **Peak QPS** | × 2 ≈ **48,000** |
| New data per day | 10M × 10 × 20 bytes × 20% new = **0.4 GB/day** |

```mermaid
flowchart LR
    U["10M DAU"] -->|"× 10 searches"| S["100M searches/day"]
    S -->|"× 20 keystrokes"| R["2B requests/day<br/>≈24K QPS, peak 48K"]
    S -->|"× 20 B × 20% new"| D["0.4 GB of new data/day"]
```

### Two corrections from our measurements

- **Real queries are short.** Weighted by popularity, the average query in our workload was **10.7 characters**: popular searches tend to be short.
- **Clients shouldn't send a request for every keystroke.** A **debounce** sends a request only when the user pauses. Simulating realistic typing (median 180 ms between keys, occasional pauses):

| Debounce | Requests per search | Share of keystrokes that hit the server |
| --- | --- | --- |
| None | 10.7 | 100% |
| 100 ms | 9.6 | 90% |
| **150 ms** | **7.4** | **69%** |
| 300 ms | 3.0 | 28% |

A 150 ms debounce cuts the book's 24,000 QPS to about **16,500**, without the user noticing.

### Key takeaways

- Prefix matching only, top 5 by historical frequency, lowercase English, 10M DAU.
- Responses within ~100 ms; ~24K QPS (48K peak); 0.4 GB of new data a day.
- Debouncing keystrokes on the client is the cheapest optimization of all.

---

# 2. Step 2: High-Level Design

The system has two parts:

```mermaid
flowchart LR
    subgraph dg["Data gathering service"]
        IN["user queries"] --> AGG["aggregate frequencies"]
    end
    subgraph qs["Query service"]
        P["prefix"] --> TOP["top 5 most searched"]
    end
    AGG --> FT[("Frequency table")]
    FT --> TOP
```

| Part | Job |
| --- | --- |
| **Data gathering service** | Gathers user queries and aggregates them (in real time at first; not practical at scale, see Part 4) |
| **Query service** | Given a prefix, returns the 5 most frequently searched terms |

## 2.1 Data gathering, simplified

A frequency table starts empty. Users search "twitch", "twitter", "twitter", "twillo":

| After query | Frequency table |
| --- | --- |
| twitch | twitch: 1 |
| twitter | twitch: 1, twitter: 1 |
| twitter | twitch: 1, twitter: 2 |
| twillo | twitch: 1, twitter: 2, twillo: 1 |

## 2.2 Query service, simplified

With a frequency table like:

| Query | Frequency |
| --- | --- |
| twitter | 35 |
| twitch | 29 |
| twilight | 25 |
| twin peak | 21 |
| twitch prime | 18 |
| twitter search | 14 |
| twillo | 10 |
| twin peak sf | 8 |

typing "tw" shows twitter, twitch, twilight, twin peak, twitch prime, using:

```sql
SELECT * FROM frequency_table
WHERE query LIKE 'prefix%'
ORDER BY frequency DESC
LIMIT 5;
```

Fine for small data; **a bottleneck at scale**. Measured on our **994,092 queries** in SQLite:

| Prefix length | `LIKE 'p%'` p50 / p99 | Range `query >= 'p' AND query < 'q'` p50 / p99 |
| --- | --- | --- |
| 1 | 36.5 / 46.5 ms | 39.0 / 76.2 ms |
| 2 | 35.0 / 38.9 ms | 9.7 / 28.6 ms |
| 3 | 34.7 / 37.9 ms | 2.9 / 15.7 ms |
| 5 | 34.5 / 38.5 ms | 0.76 / 7.6 ms |
| 8 | 34.6 / 36.9 ms | 0.07 / 0.84 ms |

Two lessons:
- **`LIKE` didn't use the index at all** (SQLite's `LIKE` is case-insensitive by default, so every query scanned the whole table, ~35 ms each). A range condition on an indexed column does use it.
- Even with the index, **short prefixes are slow** because every matching row must be read and sorted (`USE TEMP B-TREE FOR ORDER BY`). For "t", that's tens of thousands of rows per keystroke. That's what the trie fixes.

### Key takeaways

- Two services: data gathering (frequencies) and query (top 5 by prefix).
- A SQL `LIKE ... ORDER BY frequency LIMIT 5` works for small data but is slowest for exactly the short prefixes users type first.

---

# 3. Step 3: The Trie Data Structure

A **trie** (pronounced "try", from re**trie**val) is a tree that stores strings compactly:
- The **root** is the empty string.
- Each node stores a character and has up to **26 children** (empty links aren't drawn).
- Each node represents a **word or a prefix**.

Trie with "tree", "try", "true", "toy", "wish", "win" (complete queries marked ✔):

```mermaid
flowchart TB
    R(("root")) --> T(("t"))
    R --> W(("w"))
    T --> TR(("tr"))
    T --> TO(("to"))
    TR --> TRE(("tre"))
    TR --> TRY(("try ✔"))
    TR --> TRU(("tru"))
    TRE --> TREE(("tree ✔"))
    TRU --> TRUE(("true ✔"))
    TO --> TOY(("toy ✔"))
    W --> WI(("wi"))
    WI --> WIS(("wis"))
    WI --> WIN(("win ✔"))
    WIS --> WISH(("wish ✔"))
```

## 3.1 Adding frequencies

To sort by popularity, store the frequency on query nodes:

| Query | Frequency |
| --- | --- |
| tree | 10 |
| try | 29 |
| true | 35 |
| toy | 14 |
| wish | 25 |
| win | 50 |

```mermaid
flowchart TB
    R(("root")) --> T(("t"))
    R --> W(("w"))
    T --> TR(("tr"))
    T --> TO(("to"))
    TR --> TRE(("tre"))
    TR --> TRY(("try: 29"))
    TR --> TRU(("tru"))
    TRE --> TREE(("tree: 10"))
    TRU --> TRUE(("true: 35"))
    TO --> TOY(("toy: 14"))
    W --> WI(("wi"))
    WI --> WIS(("wis"))
    WI --> WIN(("win: 50"))
    WIS --> WISH(("wish: 25"))
```

## 3.2 The basic algorithm

Terms: **p** = prefix length, **n** = number of nodes in the trie, **c** = number of children (valid queries) under a node.

| Step | Cost |
| --- | --- |
| 1. Find the prefix node | O(p) |
| 2. Traverse its subtree to collect all valid queries | O(c) |
| 3. Sort them and take the top k | O(c log c) |
| **Total** | **O(p) + O(c) + O(c log c)** |

Example, k = 2, user types "tr":

```mermaid
flowchart LR
    S1["1. find node 'tr'"] --> S2["2. collect subtree:<br/>tree: 10, true: 35, try: 29"]
    S2 --> S3["3. sort, take top 2:<br/>true: 35, try: 29"]
```

Our implementation reproduces it: `prefix 'tr', k=2 → [true: 35, try: 29]`.

**Problem:** in the worst case (a one-letter prefix) you traverse a huge part of the trie on every keystroke.

## 3.3 Optimization 1: limit the max prefix length

Users rarely type long queries, so cap p at a small number, e.g. **50**. Finding the prefix becomes **O(small constant) = O(1)**.

## 3.4 Optimization 2: cache the top k queries at each node

Store the **top 5 queries at every node** so no traversal is needed. Since 5–10 suggestions are enough, k is small. This trades **space for time**, which is worth it because response time matters most.

Book example: the node for prefix "be" stores `[best: 35, bet: 29, bee: 20, be: 15, beer: 10]`.

```mermaid
flowchart TB
    R(("root")) --> B(("b<br/>[best:35, bet:29, bee:20,<br/>be:15, buy:14]"))
    B --> BE(("be: 15<br/>[best:35, bet:29, bee:20,<br/>be:15, beer:10]"))
    B --> BU(("bu<br/>[buy:14]"))
    BE --> BEE(("bee: 20<br/>[bee:20, beer:10]"))
    BE --> BES(("bes<br/>[best:35, bests:3]"))
    BE --> BET(("bet: 29<br/>[bet:29]"))
    BEE --> BEER(("beer: 10<br/>[beer:10]"))
    BES --> BEST(("best: 35<br/>[best:35, bests:3]"))
    BU --> BUY(("buy: 14<br/>[buy:14]"))
```

Our implementation printed exactly: `node 'be' caches: [best: 35, bet: 29, bee: 20, be: 15, beer: 10]`.

After both optimizations:

| Step | Cost |
| --- | --- |
| Find the prefix node (prefix length capped) | **O(1)** |
| Return the cached top k | **O(1)** |

## 3.5 Measured: basic vs cached trie on 994,092 queries

**Build** (Java):

| | Result |
| --- | --- |
| Trie nodes | **6,514,185** |
| Insert all queries | 2.8 s, 591 MB of heap |
| Top-5 caching pass (bottom-up) | **2.0 s**, +125 MB of heap |

**Lookup latency** (2,000 prefixes per row, sampled the way users type them, i.e. weighted by popularity):

| Prefix length | Queries under the prefix (avg) | Basic p50 / p99 | **Cached p50 / p99** | Same results |
| --- | --- | --- | --- | --- |
| 1 | 57,885 | 22.8 / 47.9 ms | **2.6 / 24.4 µs** | 2,000/2,000 |
| 2 | 12,593 | 4.1 / 13.0 ms | **0.9 / 2.1 µs** | 2,000/2,000 |
| 3 | 3,955 | 883 / 6,210 µs | **0.6 / 1.7 µs** | 2,000/2,000 |
| 5 | 1,396 | 271 / 2,034 µs | **0.3 / 1.7 µs** | 2,000/2,000 |
| 8 | 79 | 8.5 / 332 µs | **0.2 / 0.6 µs** | 2,000/2,000 |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#dc2626, #2563eb"
---
xychart-beta
    title "p50 lookup time by prefix length (log10 of nanoseconds)"
    x-axis ["1 char", "2 chars", "3 chars", "5 chars", "8 chars"]
    y-axis "log10(nanoseconds)" 0 --> 8
    bar [7.36, 6.62, 5.95, 5.43, 3.93]
    bar [3.42, 2.97, 2.76, 2.52, 2.36]
```

*Red: basic trie (traverse + sort). Blue: top-5 cached at each node. Values are log₁₀ of nanoseconds (7.36 ≈ 22.8 ms; 3.42 ≈ 2.6 µs), so each step on the axis is 10×. The bars overlap.*

Caching made one-letter prefixes about **8,700× faster** (22.8 ms → 2.6 µs) for **21% more memory**, and returned identical results for every prefix tested.

### Key takeaways

- A trie maps prefixes to nodes; the basic top-k algorithm is O(p + c + c log c), which is slowest for short prefixes.
- Cap the prefix length and cache the top k at every node: lookups become O(1).
- Measured: 22.8 ms → 2.6 µs for one-letter prefixes, for +21% memory.

---

# 4. Step 3: Data Gathering Service

Updating the trie on every search is impractical:
- Users enter **billions of queries per day**; updating on every one would slow the query service badly.
- **Top suggestions rarely change** once the trie is built.

Freshness needs vary: Twitter-like products need up-to-date suggestions, while many Google keywords barely change day to day. Either way, the data comes from **analytics or logging services**.

```mermaid
flowchart LR
    AL[("Analytics logs<br/>raw, append-only")] --> AG["Aggregators"]
    AG --> AD[("Aggregated data<br/>query, week, frequency")]
    AD --> W["Workers<br/>build the trie"]
    W --> TDB[("Trie DB")]
    TDB -->|"weekly snapshot"| TC[("Trie Cache")]
```

| Component | Role |
| --- | --- |
| **Analytics logs** | Raw search queries; append-only, not indexed |
| **Aggregators** | Turn huge raw logs into a processable format. Real-time products aggregate over short intervals; many others **weekly** (the book assumes a weekly rebuild) |
| **Aggregated data** | `(query, time = start of the week, frequency = sum for that week)` |
| **Workers** | Servers running asynchronous jobs at regular intervals: **build the trie and store it in the Trie DB** |
| **Trie Cache** | A distributed in-memory cache holding the trie for fast reads; takes a weekly snapshot of the DB |
| **Trie DB** | Persistent storage |

Log examples:

| query | time |
| --- | --- |
| tree | 2019-10-01 22:01:01 |
| try | 2019-10-01 22:01:05 |
| tree | 2019-10-01 22:01:30 |
| toy | 2019-10-01 22:02:22 |
| tree | 2019-10-02 22:02:42 |
| try | 2019-10-03 22:03:03 |

Weekly aggregate:

| query | time | frequency |
| --- | --- | --- |
| tree | 2019-10-01 | 12000 |
| tree | 2019-10-08 | 15000 |
| tree | 2019-10-15 | 9000 |
| toy | 2019-10-01 | 8500 |
| toy | 2019-10-08 | 6256 |
| toy | 2019-10-15 | 8866 |

```sql
-- aggregator job (weekly), e.g. in Spark SQL or any warehouse
INSERT INTO aggregated_queries (query, week_start, frequency)
SELECT query, date_trunc('week', ts), COUNT(*)
FROM analytics_log
WHERE ts >= :week_start AND ts < :week_start + INTERVAL '7 days'
GROUP BY query, date_trunc('week', ts);
```

## 4.1 Storing the trie: two options

**Option 1: document store.** A new trie is built weekly, so take a snapshot, serialize it and store it in a document store like **MongoDB**.

**Option 2: key-value store.** Represent the trie as a hash table:
- Every **prefix** becomes a **key**.
- The data on each node (its cached top k) becomes the **value**.

```mermaid
flowchart LR
    subgraph trie["Trie"]
        N1(("b: [be, bee, beer, best]"))
        N2(("be: [be, bee, beer, best]"))
        N3(("bee: [bee, beer]"))
        N4(("beer: [beer]"))
        N5(("bes: [best]"))
        N6(("best: [best]"))
        N1 --> N2 --> N3 --> N4
        N2 --> N5 --> N6
    end
    subgraph kv["Key-value store"]
        K1["b → [be, bee, beer, best]"]
        K2["be → [be, bee, beer, best]"]
        K3["bee → [bee, beer]"]
        K4["beer → [beer]"]
        K5["bes → [best]"]
        K6["best → [best]"]
    end
    N1 -.-> K1
    N2 -.-> K2
    N3 -.-> K3
    N4 -.-> K4
    N5 -.-> K5
    N6 -.-> K6
```

**Measured:** our trie as a Redis key-value table (`ac:{prefix}` → JSON list of 5):

| | Result |
| --- | --- |
| Keys | **6,514,185** (one per trie node) |
| Memory | **802 MB** (123 bytes per key) |
| `GET` latency (local) | p50 **~60 µs**, p99 ~110 µs for every prefix length |
| `ac:tw` | 5 suggestions starting with "two" |
| Keys with prefix ≤ 10 characters | 1,532,777 (24%): a cap of 10 would cut memory by about three quarters |

A lookup is a single `GET`: no traversal, and it's easy to shard by key (Part 7).

### Key takeaways

- Don't update the trie per query: log, aggregate (e.g. weekly), rebuild with offline workers.
- Store the trie as a serialized snapshot (document store) or as prefix → top-k pairs (key-value store).
- Measured: 6.5M prefix keys, 802 MB in Redis, ~60 µs per lookup.

---

# 5. Step 3: Query Service

```mermaid
flowchart LR
    U["User"] -->|"1"| LB["Load balancer"]
    LB -->|"2"| API["API servers"]
    API -->|"3"| TC[("Trie Cache")]
    TC -.->|"4. miss: replenish"| TDB[("Trie DB")]
```

| Step | What happens |
| --- | --- |
| 1 | The search request goes to the load balancer |
| 2 | The load balancer routes it to API servers |
| 3 | API servers get trie data from the **Trie Cache** and build the suggestions |
| 4 | On a cache miss (cache server out of memory or offline), data is **replenished** from the Trie DB, so later requests for that prefix hit the cache |

## 5.1 Optimizations for speed

| Optimization | What it does |
| --- | --- |
| **AJAX requests** | The browser fetches suggestions in the background without reloading the page |
| **Browser caching** | Suggestions change slowly, so the browser can reuse them. Google returns `Cache-Control: private, max-age=3600`: **private** (only this user's browser may cache it, not shared caches) and valid for **1 hour** |
| **Data sampling** | Logging every query costs a lot of processing and storage, so log only **1 out of every N** requests |

Our query service sends the same header (tested with `curl`):

```
$ curl -i "localhost:8790/autocomplete?q=din"
HTTP/1.1 200 OK
Content-type: application/json; charset=utf-8
Cache-control: private, max-age=3600

["dinosaur the","dining it","dinner a","dinner our","dining seen"]
```

(Our workload is synthetic, built from real English word frequencies, so the suggestions aren't real searches.)

### How much does the browser cache actually save? (measured)

| Scenario (20,000 users, 10 searches each over 16 hours, 1-hour cache) | Prefix requests served by the browser |
| --- | --- |
| Users type each query once | **0.7%** |
| 20% of searches include a typo: 3 backspaces and retyping | **8.7%** |

The browser cache mostly helps with **backspacing, retyping and repeated searches** within an hour, not with new queries. Debouncing (Part 1.3: 31% fewer requests) saves more. Use both.

### How much can you sample? (measured)

We thinned the 50 million logged searches to 1 in N and rebuilt the top-5 lists for the **2,000 most-typed prefixes**:

| Logging | Rows kept | Top-5 overlap with full data | Traffic-weighted overlap | Same #1 suggestion |
| --- | --- | --- | --- | --- |
| 1 in 10 | 5.0M | **93.2%** | 94.8% | **98.8%** |
| 1 in 100 | 500K | 82.2% | 87.4% | 96.2% |
| 1 in 1,000 | 50K | 64.6% | 74.7% | 87.2% |
| 1 in 10,000 | 5K | 36.9% | 55.8% | 61.9% |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Top-5 overlap with unsampled data (%)"
    x-axis ["1 in 10", "1 in 100", "1 in 1,000", "1 in 10,000"]
    y-axis "overlap (%)" 0 --> 100
    bar [93.2, 82.2, 64.6, 36.9]
```

What matters is the **number of rows kept**, not the ratio itself. At the book's scale (100 million searches a day, 700 million a week), 1-in-100 sampling keeps 7 million rows a week, more than our 1-in-10 run, which kept 93% overlap. Sample the logs harder as traffic grows.

### Key takeaways

- Query path: load balancer → API servers → Trie Cache (refill from the Trie DB on a miss).
- AJAX, browser caching (`private, max-age=3600`), data sampling and client debounce.
- Measured: the browser cache saves 1–9%; 1-in-N sampling stays accurate as long as the absolute sample is millions of rows.

---

# 6. Step 3: Trie Operations

## 6.1 Create

Workers build the trie from aggregated data (from the analytics log/DB). Our build: insert 994,092 queries (2.8 s), then one bottom-up pass to cache the top 5 at every node (2.0 s).

```java
Suggestion[] buildTopK(Node n, StringBuilder sb, int depth) {
    PriorityQueue<Suggestion> best = new PriorityQueue<>(BY_FREQ.reversed());   // min-heap of size k
    if (n.frequency > 0) offer(best, new Suggestion(sb.toString(), n.frequency));
    for (int i = 0; i < n.keys.length; i++) {
        sb.append(n.keys[i]);
        for (Suggestion s : buildTopK(n.kids[i], sb, depth + 1)) offer(best, s);   // children's top k
        sb.setLength(sb.length() - 1);
    }
    Suggestion[] top = best.toArray(new Suggestion[0]); Arrays.sort(top, BY_FREQ);
    if (depth <= maxPrefix) n.top = top;                                        // only prefixes users can type
    return top;
}
```

A node's top k is computed from its own frequency plus its children's top k lists, so the whole trie is built in a single pass.

## 6.2 Update

| Option | How | When |
| --- | --- | --- |
| **1. Weekly rebuild** | Build a new trie and replace the old one | Default |
| **2. Update individual nodes** | Change a node and **all its ancestors** (they cache their descendants' top queries) | Slow; acceptable only for small tries |

Book example: "beer" goes from 10 to 30.

```mermaid
flowchart LR
    subgraph before["Before"]
        B1(("b: best:35, bet:29, bee:20, be:15, buy:14"))
        BE1(("be: best:35, bet:29, bee:20, be:15, beer:10"))
        BEE1(("bee: bee:20, beer:10"))
        BEER1(("beer: 10"))
        B1 --> BE1 --> BEE1 --> BEER1
    end
    subgraph after["After"]
        B2(("b: best:35, beer:30, bet:29, bee:20, be:15"))
        BE2(("be: best:35, beer:30, bet:29, bee:20, be:15"))
        BEE2(("bee: beer:30, bee:20"))
        BEER2(("beer: 30"))
        B2 --> BE2 --> BEE2 --> BEER2
    end
    before -->|"update beer = 30"| after
```

Measured: the update touched **5 nodes** (beer, bee, be, b, root). The "be" node became `[best: 35, beer: 30, bet: 29, bee: 20, be: 15]`, and at node "b", beer (30) pushed buy (14) out of the top 5. Cost grows with query length, and the change must be applied to every cache replica, which is why weekly rebuilds are preferred.

```java
int update(String q, long newFreq) {
    Node[] path = new Node[q.length() + 1]; path[0] = root; Node n = root;
    for (int i = 0; i < q.length(); i++) { n = n.childOrCreate(q.charAt(i)); path[i + 1] = n; }
    n.frequency = newFreq;
    Suggestion s = new Suggestion(q, newFreq); int touched = 0;
    for (int d = q.length(); d >= 0; d--) {                          // the node and every ancestor up to the root
        List<Suggestion> l = new ArrayList<>(Arrays.asList(path[d].top));
        l.removeIf(x -> x.query().equals(q)); l.add(s); l.sort(BY_FREQ);
        path[d].top = l.subList(0, Math.min(k, l.size())).toArray(new Suggestion[0]); touched++;
    }
    return touched;
}
```

(This handles a frequency **increase** correctly. A decrease can push a query out of an ancestor's top k, and refilling that slot requires recomputing from the children. That's another reason to rebuild.)

## 6.3 Delete

Hateful, violent, sexually explicit or dangerous suggestions must be removed. Add a **filter layer in front of the Trie Cache**:

```mermaid
flowchart LR
    API["API servers"] --> F["Filter layer<br/>blocklists, rules, classifiers"]
    F --> TC[("Trie Cache")]
    F -.->|"async: remove from source data"| DB[("Trie DB / aggregated data")]
```

- The filter allows **different rules** (per country, per product, legal requests) without rebuilding.
- Unwanted suggestions are **physically removed from the database asynchronously**, so the next trie build uses clean data.
- Ask the trie for a few more than 5 (e.g. 10) so filtered results can be backfilled.

```java
List<Suggestion> suggest(String prefix) {
    return trieCache.topK(prefix, 10).stream()          // fetch extra to backfill filtered entries
            .filter(s -> !blocklist.matches(s.query()))
            .limit(5)
            .toList();
}
```

### Key takeaways

- Create: one bottom-up pass computes every node's top k.
- Update: rebuild weekly; per-node updates must touch every ancestor (5 nodes for "beer").
- Delete: a filter layer in front of the cache, plus asynchronous cleanup of the source data.

---

# 7. Step 3: Scale the Storage

When the trie no longer fits on one server, shard it.

## 7.1 Naive: shard by first character

- 2 servers: 'a'–'m' and 'n'–'z'
- 3 servers: 'a'–'i', 'j'–'r', 's'–'z'
- Up to 26 servers (first-level sharding); beyond that, shard on the second or third character, e.g. 'a' split into 'aa'–'ag', 'ah'–'an', 'ao'–'au', 'av'–'az'.

**The problem:** far more words start with 'c' than with 'x', so the data is uneven.

Measured on our workload (each keystroke counts as one request):

| First letter | Share of requests |
| --- | --- |
| t | 11.9% |
| s | 9.6% |
| h | 8.5% |
| ... | ... |
| q | 0.15% |
| z | 0.02% |
| x | 0.00% |

| Sharding | Largest shard vs average |
| --- | --- |
| 26 shards, one per letter | **3.08×** (and 'x' is almost empty) |
| 3 shards a–i / j–r / s–z | 1.22× |
| 2 shards a–m / n–z | 1.01× (lucky split) |

## 7.2 Smarter: the shard map manager

Analyze **historical data distribution** and split accordingly. If 's' has about as many queries as 'u'–'z' combined, use one shard for 's' and one for 'u'–'z'. A **shard map manager** keeps the lookup table that says which shard serves which prefix range.

```mermaid
flowchart LR
    W["Web servers"] -->|"1. which shard for 'sun'?"| SM["Shard map manager<br/>a-e → shard 1<br/>f-i → shard 2<br/>...<br/>s → shard 5<br/>u-z → shard 6"]
    SM -->|"2. shard 5"| W
    W -->|"3. fetch"| S5[("Shard 5")]
```

**Measured:** the best possible contiguous split for each prefix depth:

| Shards | Split on 1st letter | Split on 2-letter prefixes | Split on 3-letter prefixes |
| --- | --- | --- | --- |
| 6 | 1.23× | **1.08×** | **1.08×** |
| 26 | 3.08× | 2.38× | **1.96×** |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Largest shard vs average load, 26 shards"
    x-axis ["1 per letter", "Map on 2-letter", "Map on 3-letter"]
    y-axis "max / average" 0 --> 3.5
    bar [3.08, 2.38, 1.96]
```

Even at 26 shards on 3-letter prefixes, one shard carries about 2× the average, because a **single prefix is hot**: "the" alone was **7.5%** of all requests, more than 1/26 (3.8%). Prefix sharding can't split one prefix, so hot shards also need **read replicas** (and the Trie Cache and browser caches absorb repeat lookups).

```python
def best_contiguous_split(n, keys, load):
    """Shard map manager: cut the sorted prefix space into n ranges, minimising the largest shard."""
    w = [load[k] for k in keys]
    def parts(cap):                                  # greedy: open a new shard when the next key would overflow
        out, acc, start = [], 0, 0
        for i, x in enumerate(w):
            if acc + x > cap and acc > 0: out.append((start, i)); start, acc = i, 0
            acc += x
        return out + [(start, len(w))]
    lo, hi = max(w), sum(w)
    while lo < hi:                                   # binary search on the capacity
        mid = (lo + hi) // 2
        lo, hi = (lo, mid) if len(parts(mid)) <= n else (mid + 1, hi)
    return [(keys[a], keys[b - 1]) for a, b in parts(lo)]
```

### Key takeaways

- First-letter sharding is simple but badly unbalanced (3.08× at 26 shards).
- A shard map manager splits by historical volume on deeper prefixes (1.08× at 6 shards).
- Single hot prefixes need replicas, not more splitting.

---

# 8. Step 4: Wrap-Up

## 8.1 Multiple languages

Store **Unicode** characters in trie nodes. (Unicode is the standard that covers the characters of all the world's writing systems, modern and ancient.) Pitfalls we checked in Java:

| Pitfall | Example | Fix |
| --- | --- | --- |
| Same text, different encodings | "café" as precomposed é (12 UTF-16 units) vs e + combining accent (13 units): **not equal** | Normalize every query to **NFC** before inserting and looking up |
| Characters bigger than one Java `char` | An emoji needs 2 UTF-16 units (8 units, 7 code points for "😀 emoji") | Walk the trie by code point, not by `char` |
| Bytes per character | "北京天气": 4 characters, **12 UTF-8 bytes** | Size estimates change: CJK text is ~3 bytes per character |
| Locale-sensitive lowercasing | Turkish 'I' lowercases to dotless 'ı' | Lowercase with the query's locale, or `Locale.ROOT` consistently |
| Word boundaries | Chinese and Japanese have no spaces | Prefix matching still works; ranking may need segmentation |

## 8.2 Different countries

If top searches differ by country, **build a trie per country** and store them in **CDNs** for faster responses. Requests are routed by the user's region and language.

```mermaid
flowchart LR
    U1["User in Japan"] --> CDN1["CDN edge, Tokyo<br/>trie: ja-JP"]
    U2["User in Germany"] --> CDN2["CDN edge, Frankfurt<br/>trie: de-DE"]
    U3["User in the US"] --> CDN3["CDN edge, Virginia<br/>trie: en-US"]
    W["Weekly workers"] --> CDN1
    W --> CDN2
    W --> CDN3
```

## 8.3 Trending (real-time) queries

When news breaks, a query suddenly becomes popular. The weekly design fails:
- Workers aren't scheduled to rebuild yet (weekly).
- Even when they run, building the trie takes too long.

The book's ideas:
- **Reduce the working data set by sharding.**
- **Change the ranking model** to give more weight to recent searches.
- **Process data as streams** (Hadoop MapReduce, Spark Streaming, Storm, Kafka).

```mermaid
flowchart LR
    Q["Search events"] --> K[["Kafka topic"]]
    K --> SP["Stream processor<br/>per-minute counts,<br/>exponentially decayed scores"]
    SP --> RT[("Real-time top-k<br/>for affected prefixes")]
    BATCH["Weekly trie"] --> MERGE["Query service:<br/>merge weekly + trending"]
    RT --> MERGE
    MERGE --> U["Suggestions"]
```

### Measured: weekly batch vs a decayed streaming score

Simulation: a breaking query ("earthquake today") ramps up to 400 searches a minute against our normal traffic (about 5,000 searches a minute) and fades after 6 hours. Streaming scores decay with a **60-minute half-life** and are updated every minute.

| Prefix | Enters the top 5 after | Becomes #1 after | Leaves the top 5 after |
| --- | --- | --- | --- |
| e | 4 min | 8 min | 24.1 h |
| ea | 2 min | 6 min | 29.8 h |
| ear | 1 min | 2 min | 32.9 h |
| eart | 1 min | 1 min | 36.5 h |

The **weekly trie** shows it only after the next rebuild: 0 to 7 days later (3.5 days on average), when the event is already over. Decay also **removes** the query once interest fades, which a weekly count can't do.

```python
lam = math.log(2) / 60                                   # 60-minute half-life
score = score * math.exp(-lam) + searches_this_minute    # updated every minute per (prefix, query)
```

### Other follow-ups worth mentioning

| Topic | Idea |
| --- | --- |
| Personalization | Blend global top k with the user's own history (on the device or in a per-user store) |
| Spell tolerance | Fuzzy matching (edit distance) or "did you mean" (out of scope here) |
| Ranking beyond frequency | Recency, click-through rate, freshness, location |
| Middle-of-query matching | Index every word suffix, or use n-gram/inverted indexes (search engines like Elasticsearch offer this) |

---

# 9. A Working Implementation (Java, Tested)

The complete trie used in this guide: children in sorted arrays (cheaper than a `HashMap` per node), a basic top-k (traverse + sort), a cached top-k, ancestor updates, and an HTTP endpoint with the browser cache header.

```java
import com.sun.net.httpserver.HttpServer;
import java.net.InetSocketAddress;
import java.nio.charset.StandardCharsets;
import java.util.*;

public class Autocomplete {
    record Suggestion(String query, long frequency) {}
    static final Comparator<Suggestion> BY_FREQ =
            Comparator.comparingLong(Suggestion::frequency).reversed().thenComparing(Suggestion::query);

    static final class Node {
        char[] keys = new char[0]; Node[] kids = new Node[0];   // sorted children
        long frequency;                                         // > 0 if a complete query ends here
        Suggestion[] top = new Suggestion[0];                   // cached top k for this prefix
        Node child(char c) { int i = Arrays.binarySearch(keys, c); return i >= 0 ? kids[i] : null; }
        Node childOrCreate(char c) {
            int i = Arrays.binarySearch(keys, c);
            if (i >= 0) return kids[i];
            i = -i - 1; Node n = new Node();
            keys = Arrays.copyOf(keys, keys.length + 1); kids = Arrays.copyOf(kids, kids.length + 1);
            System.arraycopy(keys, i, keys, i + 1, keys.length - i - 1);
            System.arraycopy(kids, i, kids, i + 1, kids.length - i - 1);
            keys[i] = c; kids[i] = n; return n;
        }
    }

    static final class Trie {
        final Node root = new Node(); final int k, maxPrefix;
        Trie(int k, int maxPrefix) { this.k = k; this.maxPrefix = maxPrefix; }

        void insert(String q, long freq) {
            Node n = root;
            for (char c : q.toCharArray()) n = n.childOrCreate(c);
            n.frequency += freq;
        }
        Node find(String prefix) {                                           // O(1): prefix length is capped
            Node n = root;
            for (int i = 0; i < Math.min(prefix.length(), maxPrefix) && n != null; i++) n = n.child(prefix.charAt(i));
            return n;
        }
        List<Suggestion> topKBasic(String prefix) {                          // O(p) + O(c) + O(c log c)
            Node n = find(prefix); if (n == null) return List.of();
            List<Suggestion> all = new ArrayList<>();
            collect(n, new StringBuilder(prefix), all);
            all.sort(BY_FREQ);
            return all.subList(0, Math.min(k, all.size()));
        }
        void collect(Node n, StringBuilder sb, List<Suggestion> out) {
            if (n.frequency > 0) out.add(new Suggestion(sb.toString(), n.frequency));
            for (int i = 0; i < n.keys.length; i++) {
                sb.append(n.keys[i]); collect(n.kids[i], sb, out); sb.setLength(sb.length() - 1);
            }
        }
        List<Suggestion> topKCached(String prefix) {                         // O(1)
            Node n = find(prefix); return n == null ? List.of() : Arrays.asList(n.top);
        }
        // buildTopK(...) and update(...) as shown in Part 6
    }

    static void serve(Trie trie) throws Exception {
        HttpServer server = HttpServer.create(new InetSocketAddress(8790), 0);
        server.createContext("/autocomplete", ex -> {
            String q = ex.getRequestURI().getQuery().replaceFirst("^q=", "").replace('+', ' ').replace("%20", " ");
            StringBuilder json = new StringBuilder("[");
            for (Suggestion s : trie.topKCached(q.toLowerCase()))
                json.append(json.length() > 1 ? "," : "").append('"').append(s.query()).append('"');
            byte[] body = json.append("]").toString().getBytes(StandardCharsets.UTF_8);
            ex.getResponseHeaders().set("Content-Type", "application/json; charset=utf-8");
            ex.getResponseHeaders().set("Cache-Control", "private, max-age=3600");   // browser may reuse for 1 hour
            ex.sendResponseHeaders(200, body.length); ex.getResponseBody().write(body); ex.close();
        });
        server.start();
    }
}
```

### Test results

| Test | Result |
| --- | --- |
| Book example, k = 2, prefix "tr" | basic `[true: 35, try: 29]`, cached `[true: 35, try: 29]` |
| Node "be" | `[best: 35, bet: 29, bee: 20, be: 15, beer: 10]` |
| Update beer 10 → 30 | 5 nodes touched; "be" → `[best: 35, beer: 30, bet: 29, bee: 20, be: 15]` |
| 994,092 queries | 6,514,185 nodes; cached and basic agree on 10,000/10,000 prefixes |
| Lookup, 1-character prefix | basic 22.8 ms → cached 2.6 µs (p50) |
| HTTP endpoint | `Cache-Control: private, max-age=3600`, JSON array of 5 |

---

# 10. Mock Interview Walkthrough

```mermaid
gantt
    title Search autocomplete interview, 45 minutes
    dateFormat HH:mm
    axisFormat %H:%M
    section Step 1
    Clarify scope and requirements                : 00:00, 4m
    Estimation - 24K QPS, 0.4 GB per day          : 00:04, 3m
    section Step 2
    Data gathering and query services, SQL        : 00:07, 5m
    section Step 3
    Trie, basic algorithm, complexity             : 00:12, 6m
    Optimizations - prefix cap, top k per node    : 00:18, 5m
    Data gathering pipeline and trie storage      : 00:23, 6m
    Query service, caching, sampling              : 00:29, 4m
    Trie operations and filter layer              : 00:33, 3m
    Sharding with a shard map manager             : 00:36, 4m
    section Step 4
    Languages, countries, trending                : 00:40, 5m
```

### Talking track

| Phase | What to say |
| --- | --- |
| Scope | "Prefix matching only, top 5 by historical frequency, lowercase English, no spell check, 10M DAU, results within 100 ms." |
| Estimate | "10M × 10 searches × 20 keystrokes ≈ 24K QPS, 48K at peak; 0.4 GB of new data a day. A client debounce cuts requests by about 30%." |
| High level | "A data gathering service builds query frequencies; a query service returns the top 5 for a prefix. A SQL LIKE query works at first but is slowest for short prefixes." |
| Trie | "Basic lookup is O(p + c + c log c). Cap the prefix length and cache the top 5 at every node, so lookups are O(1): trading space for time." |
| Pipeline | "Analytics logs, aggregators (weekly), workers build the trie, Trie DB (document store snapshot or prefix → top-k key-value), Trie Cache in memory." |
| Query path | "Load balancer, API servers, Trie Cache with refill from the DB; AJAX, browser caching with private, max-age=3600, and sampled logging." |
| Operations | "Rebuild weekly; per-node updates touch all ancestors; a filter layer in front of the cache removes unsafe suggestions, with async cleanup of the data." |
| Scale | "Shard by prefix using a shard map manager built from historical traffic, with replicas for hot prefixes." |
| Wrap-up | "Unicode (normalized) for other languages, per-country tries on CDNs, and stream processing with time-decayed scores for trending queries." |

---

# 11. Interview Questions and Answers

**Q1. What are the key requirements of an autocomplete system?**
A: Fast responses (under ~100 ms), relevant prefix matches, results sorted by popularity, scalability and high availability.

**Q2. Walk through the estimate.**
A: 10M DAU × 10 searches × 20 requests per search (one per character) ÷ 86,400 s ≈ 24,000 QPS, 48,000 at peak. New data: 10M × 10 × 20 bytes × 20% new ≈ 0.4 GB/day.

**Q3. Why not just use SQL?**
A: `WHERE query LIKE 'p%' ORDER BY frequency DESC LIMIT 5` must read and sort every match. Short prefixes match huge numbers of rows: in our test, a one-letter prefix took ~39 ms even with an index, and `LIKE` didn't use the index at all (~35 ms for every prefix).

**Q4. What is a trie?**
A: A prefix tree: the root is the empty string, each node adds one character (up to 26 children for lowercase English), and each node represents a prefix or a complete query. Frequencies are stored on query nodes.

**Q5. What's the basic top-k algorithm and its complexity?**
A: Find the prefix node, O(p); collect every query in its subtree, O(c); sort and take k, O(c log c). The worst case traverses most of the trie.

**Q6. What two optimizations make it O(1)?**
A: Cap the prefix length (e.g. 50), making the walk a constant, and cache the top k queries at every node, so no traversal or sort is needed. In our test, one-letter prefixes went from 22.8 ms to 2.6 µs.

**Q7. What does caching top k at every node cost?**
A: Memory: every node stores k references. In our trie it added 125 MB to 591 MB (about 21%). Worth it, because latency matters most.

**Q8. Why not update the trie in real time on every search?**
A: Billions of searches a day would make the query service slow down under constant writes, and top suggestions barely change. Aggregate logs and rebuild periodically.

**Q9. Describe the data gathering pipeline.**
A: Analytics logs (raw, append-only) → aggregators (e.g. weekly counts per query) → aggregated data → workers that build the trie → Trie DB → Trie Cache (weekly snapshot in memory).

**Q10. How do you store a trie in a database?**
A: Either serialize a snapshot into a document store (e.g. MongoDB), or flatten it into a key-value store with prefix → cached top k. Ours: 6.5M keys, 802 MB in Redis, ~60 µs per `GET`.

**Q11. Describe the query service flow.**
A: Load balancer → API servers → Trie Cache; on a miss (cache out of memory or offline), load from the Trie DB and refill the cache.

**Q12. How does browser caching help?**
A: The response carries `Cache-Control: private, max-age=3600`, so the browser reuses suggestions for an hour (private means shared caches must not store it). In our simulation it served 0.7% of requests, or 8.7% when users backspace and retype; debouncing saved more (31%).

**Q13. Why sample logs, and how much?**
A: Logging every request costs a lot of storage and processing. Accuracy depends on the absolute number of rows kept: 5M rows kept 93% top-5 overlap and 98.8% the same #1 suggestion, while 50K rows dropped to 65% overlap. At 700M searches a week, 1-in-100 sampling is fine.

**Q14. How do you update the trie?**
A: Preferably rebuild weekly and swap. Updating a node in place must also update every ancestor's cached top k (5 nodes for "beer"). Decreases are harder, because a dropped entry must be refilled from the children.

**Q15. How do you remove offensive suggestions?**
A: A filter layer in front of the Trie Cache applies blocklists and rules (fetch a few extra results to backfill), while the data is removed from the DB asynchronously so the next build is clean.

**Q16. How do you shard the trie?**
A: By prefix ranges. First-letter sharding is uneven (26 shards: largest 3.08× the average). A shard map manager uses historical traffic to choose ranges (6 shards: 1.08×), going to 2- or 3-letter prefixes as needed.

**Q17. What if one prefix is too hot for one shard?**
A: Prefix sharding can't split it ("the" was 7.5% of requests, above 1/26). Add read replicas for that shard and rely on the Trie Cache and browser caches.

**Q18. How do you support multiple languages?**
A: Store Unicode characters in nodes and walk by code point. Normalize to NFC (otherwise "café" can be two different strings), lowercase consistently, and expect 3 bytes per character for CJK in UTF-8.

**Q19. What if different countries search for different things?**
A: Build a trie per country/language and serve it from CDNs close to users.

**Q20. How do you support trending queries?**
A: Stream search events (e.g. Kafka) into a processor that keeps exponentially decayed counts per prefix and query, and merge those with the weekly trie. In our simulation a breaking query reached the top 5 within 1–4 minutes, while the weekly trie would take days.

**Q21. How do you keep the system fast under 48K QPS?**
A: O(1) lookups in an in-memory Trie Cache, horizontally scaled API servers, client debounce, browser caching, CDN edges for country tries, and sharding plus replicas for storage.

**Q22. Why does the cached top-k approach give exactly the same results as the basic one?**
A: Each node's top k is computed from its own frequency plus the top k of each child; any query in a node's top k must be in the top k of the child subtree containing it. Our test confirmed identical results for 10,000 prefixes.

**Q23. How would you support matching in the middle of a query?**
A: Index each word start (or suffix) as an entry pointing to the full query, or use an inverted index / n-grams as search engines do. Memory grows accordingly.

**Q24. What would you monitor?**
A: p50/p99 latency per request, cache hit rate, QPS per shard (hot shards), trie build duration and freshness, the filter's block rate, and the share of empty results.

---

# 12. Cheat Sheet

```mermaid
flowchart LR
    subgraph gather["Data gathering (offline)"]
        L[("Analytics logs<br/>sampled 1 in N")] --> A["Aggregators<br/>weekly counts"]
        A --> W["Workers build trie<br/>+ top 5 per node"]
        W --> DB[("Trie DB")]
    end
    subgraph query["Query (online)"]
        C["Browser<br/>debounce + cache 1 h"] --> LB["LB"] --> API["API servers"]
        API --> F["Filter layer"] --> TC[("Trie Cache<br/>sharded by prefix")]
    end
    DB -->|"weekly snapshot"| TC
    SM["Shard map manager"] -.-> API
```

## Key numbers

| Item | Value |
| --- | --- |
| QPS | ~24,000 (peak 48,000) |
| New data | 0.4 GB/day |
| Latency budget | < 100 ms |
| k | 5 |
| Max prefix | ~50 characters |

## Measured in this guide

| Experiment | Result |
| --- | --- |
| 1-letter prefix, basic vs cached trie | 22.8 ms vs 2.6 µs (p50), identical results |
| Memory for top-5 caches | +125 MB on a 591 MB trie (6.5M nodes) |
| SQL `LIKE` | ~35 ms for every prefix (no index used) |
| Trie as KV in Redis | 6.5M keys, 802 MB, ~60 µs per GET |
| Debounce 150 ms | 31% fewer requests |
| Browser cache, 1 h | 0.7–8.7% of requests |
| Sampling 1 in 10 / 1 in 100 | 93% / 82% top-5 overlap |
| 26 first-letter shards vs a shard map | 3.08× vs 1.96× largest/average |
| Trending query, streaming | top 5 within 1–4 min (weekly trie: days) |

## Checklist

- [ ] Clarify: prefix only, k = 5, popularity, no spell check, English, lowercase, 10M DAU
- [ ] Requirements and estimate
- [ ] Data gathering + query service; SQL baseline and why it fails
- [ ] Trie, basic algorithm, O(p + c + c log c)
- [ ] Prefix cap + top k per node → O(1)
- [ ] Logs → aggregators → workers → Trie DB → Trie Cache; document vs KV storage
- [ ] Query service: cache refill, AJAX, browser cache, sampling
- [ ] Create / update (ancestors) / delete (filter layer)
- [ ] Sharding with a shard map manager
- [ ] Wrap-up: Unicode, per-country tries on CDNs, trending via streams and decayed scores

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 13
- Facebook Engineering, "The Life of a Typeahead Query"
- Prefixy team, "How We Built Prefixy: A Scalable Prefix Search Service for Powering Autocomplete"
- Ramabhadran et al., "Prefix Hash Tree: An Indexing Data Structure over Distributed Hash Tables"
- Unicode FAQ and Unicode Standard Annex #15 (normalization forms)
- Apache Kafka, Spark Structured Streaming and Apache Flink documentation (streaming top-k)
- MDN, "Cache-Control" header

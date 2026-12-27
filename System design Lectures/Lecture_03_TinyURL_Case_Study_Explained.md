# Lecture 3: Case Study, Designing TinyURL (URL Shortener)
### Detailed Revision Notes (System Design Masterclass, Umer Farooq)

> **This is the first full case study.** Everything from Lectures 1 and 2 (requirements, percentiles, QPS math, load balancers, caching, replicas, queues, SPOFs) now gets applied to one real system.
>
> Each section has: **Theory → Diagram → Key takeaways → Interview corner**.
> The final sections give the **complete design** and a **step-by-step interview script**.

---

## Table of Contents
1. [How TinyURL Works](#1-how-tinyurl-works)
2. [Requirements](#2-requirements)
3. [Step 1: Traffic Estimation (QPS)](#3-step-1-traffic-estimation-qps)
4. [Step 2: Key Length (Base62)](#4-step-2-key-length-base62)
5. [Key Generation Methods](#5-key-generation-methods)
6. [Types of Databases & Which One to Choose](#6-types-of-databases--which-one-to-choose)
7. [Step 3: Storage & Cost](#7-step-3-storage--cost)
8. [Time Complexity](#8-time-complexity)
9. [Primary Key & Indexing (Most Important Part)](#9-primary-key--indexing-the-most-important-part)
10. [Step 4: System Design Approaches 1–5](#10-step-4-system-design-approaches)
11. [Resource Calculation](#11-resource-calculation)
12. [Extras: Thread Safety, etcd, Consensus (Nikah Example)](#12-extras-thread-safety-etcd-consensus)
13. [Analytics, Rate Limiting, Security, Expiry](#13-analytics-rate-limiting-security-expiry)
14. [The Complete Final Design](#14-the-complete-final-design)
15. [How to Present This in an Interview (Script)](#15-how-to-present-this-in-an-interview)
16. [Final Revision Cheat Sheet](#16-final-revision-cheat-sheet)

---

## 1. How TinyURL Works

### Theory

A URL shortener converts a long URL into a short one, and redirects anyone who opens the short one back to the original.

```
Long URL:   https://amazon.com/a/b/c/d?utm_source=facebook&utm_medium=social&utm_campaign=eid_sale_2026
Short URL:  https://abc.com/ABC12
```

It does **two jobs**:

| Job | What it means |
|---|---|
| **1. Shortening + redirecting** | Store `shortKey → longURL`. When someone opens the short key, send them to the long URL |
| **2. Tracking (analytics)** | Record each click: how many, when, from which country, device, platform (Google, Facebook, email...) |

The **second job (analytics)** drives most of the design decisions.

### Why do long URLs exist? (UTM parameters)

Marketers add **UTM parameters** to track campaigns:

| Parameter | Meaning | Example |
|---|---|---|
| Base URL | Destination page | `https://shop.com/sale` |
| `?` | Start of parameters | |
| `utm_source` | Where traffic comes from | `facebook` |
| `utm_medium` | Marketing medium | `social`, `email`, `cpc` |
| `utm_campaign` | Campaign name | `eid_sale_2026` |
| `utm_content` | Which ad/creative | `banner_red` |
| `&` | Separates parameters | |

These URLs are long, ugly and impossible to remember, so we shorten them.

### The four steps of one click

```
 ┌──────────┐  ① GET abc.com/ABC12                ┌──────────────┐
 │          │ ─────────────────────────────────►  │   TinyURL    │
 │  Client  │  ② 301/302 + Location: long URL     │   Service    │
 │ (Browser)│ ◄─────────────────────────────────  └──────────────┘
 │          │                                      (OUR part: extra hop,
 │          │  ③ GET amazon.com/a/b/c/d?...         must be fast!)
 │          │ ─────────────────────────────────►  ┌──────────────┐
 │          │  ④ HTML / CSS / JS                  │ Amazon Server│
 │          │ ◄─────────────────────────────────  └──────────────┘
 └──────────┘
```

- Steps ①② are the only part **we control**. They are an **extra hop** that wouldn't exist if the user opened the long URL directly, so it's pure added latency and must stay very small.
- Steps ③④ are the normal page load from the real website.

### 301 vs 302 redirect

| | **301 Moved Permanently** | **302 Found (Temporary)** |
|---|---|---|
| Browser caches it? | ✅ Yes | ❌ No |
| Later clicks | Browser goes **directly** to long URL, skipping us | Every click comes back to **our** service |
| Load on our servers | Lower | Higher |
| Analytics | ❌ We miss repeat clicks | ✅ Every click recorded |
| Latency for repeat clicks | Lower (no extra hop) | Extra hop every time |
| Can we change destination later? | Hard (browsers cached old one) | Easy |

```
301:  1st click → us → long URL      2nd click → long URL directly (we never see it)
302:  1st click → us → long URL      2nd click → us → long URL     (we count it)
```

**Rule:** Want analytics → **302**. Don't need analytics and want less load → **301**.

This is the first trade-off of the session: **the cheaper option and the more informative option are not the same option.** (Bitly-style services use 301 in many cases but also track the first hit; the point is understanding the trade-off.)

### Interview corner

**Q: 301 or 302 for a URL shortener?**
A: It depends on analytics. 301 is cached by the browser, reducing our load and latency, but we lose visibility of repeat clicks. 302 is not cached, so every click reaches us and can be counted, at the cost of more traffic and an extra hop each time. Since analytics is a core requirement, I'd choose 302.

**Q: Why must the redirect be fast?**
A: Because it's an extra network hop added to every click before the real page even starts loading. Any latency we add directly makes the destination site feel slower.

---

## 2. Requirements

### Functional requirements (WHAT the system does)

| # | Requirement | Design impact |
|---|---|---|
| 1 | **Easy to remember** | Short key, only letters and digits (no `#`, `@`, `$`, which have special meanings in URLs) |
| 2 | **Custom branding** | Companies use their own domain: `nike.link/sale` instead of `abc.com/xyz` |
| 3 | **Expiry** | Link can have a lifetime; after that it stops working (`expiresAt` column + cleanup) |
| 4 | **Analytics** | Clicks, platform/referrer, country, device: needs 302 + analytics pipeline |
| 5 | **Uniqueness** | Two different long URLs never get the same short key (no collisions) |
| 6 | **Fixed length** | We choose the key length mathematically (Section 4) |
| 7 | **Custom URLs (aliases)** | User can choose `abc.com/eid-sale` instead of a generated key: must check availability |
| 8 | **No login to open a link** | Anyone can click. **Creating** can require login; **opening** cannot |

### Non-functional requirements (HOW WELL)

| Requirement | Meaning |
|---|---|
| **Performance** | The redirect happens on every click, so it must be very fast |
| **High availability** | If we're down, **every link ever shared breaks completely**: printed on posters, in emails, in tweets. Not slow, broken |
| **Response time: regional vs global** | "Fast" isn't one number. Same-region users vs other-side-of-the-world users get very different times. Specify which |
| **Percentiles, not averages** | Targets like "P50 < 20 ms, P99 < 70 ms in-region". Averages hide the slowest users (Lecture 1) |
| **Scalability** | Grow from 1M to 100M users without redesign |
| **Durability** | Once created, a link must not be lost |
| **Security** | Prevent abuse: spam/phishing links, enumeration, DDoS |

### Out of scope (say this in interviews)
Editing links after creation, user management details, billing. Stating scope shows maturity.

### The famous meme from class

> *"Waiting for the problem requirements"* → *"I thought a lot during my design interview, but I kept it all inside."*

**Lesson:** In interviews, **clarify requirements out loud first**, and **think out loud** the whole time.

### Interview corner

**Q: What questions would you ask before designing a URL shortener?**
A: Number of users and links per day? Read:write ratio? Do we need analytics (affects 301 vs 302)? Custom aliases? Expiry? Custom domains? Global or regional users? Latency and availability targets? How long must links live?

**Q: Why is availability more important than for many systems?**
A: Short links are embedded in places we can't update (printed material, old emails, social posts). If our service is down, all of those links break completely, and there's no fallback for the user.

---

## 3. Step 1: Traffic Estimation (QPS)

### Theory

Everything later depends on traffic: number of servers, DB size, need for caching. So we estimate first.

### Splitting the users

```
                         1 M users
                ┌───────────┴────────────┐
         Producers (20%)            Consumers (80%)
           create links               click links
             0.2 M                       0.8 M
               │ 50% daily active          │ 50% daily active
               ▼                           ▼
            0.1 M DAU                   0.4 M DAU
               │ 1 link/day                │ 1 click/day
               ▼                           ▼
       0.1 M writes/day             0.4 M reads/day
               │ ÷ 86,400                  │ ÷ 86,400
               ▼                           ▼
          ≈ 1.16 → 2 QPS              ≈ 4.63 → 5 QPS
               └──────────┬────────────────┘
                   Total ≈ 7 QPS
                   × peak factor 2
                   = 14 QPS (peak)
```

- **DAU** (Daily Active Users) drives QPS.
- **WAU** (Weekly Active Users) is a wider number, mainly for growth reports.
- Logged in or not affects tracking, not request count.

### Write traffic

```
Writers          = 1 M × 20%     = 0.2 M
Active writers   = 0.2 M × 50%   = 0.1 M DAU
Links per day    = 0.1 M × 1     = 100,000

Write QPS = 100,000 / 86,400 = 1.157 ≈ 2 QPS (rounded up)
```

### Links in the system's lifetime (10 years)

```
Total links = 0.1 M/day × 30 days × 12 months × 10 years
            = 0.1 M × 3,600
            = 360 M links
```

This number decides the **key length** (Section 4) and **storage** (Section 7).
(User growth is deliberately ignored for now; it would increase both QPS and key space.)

### Read traffic

```
Readers          = 1 M × 80%     = 0.8 M
Active readers   = 0.8 M × 50%   = 0.4 M DAU
Clicks per day   = 400,000

Read QPS = 400,000 / 86,400 = 4.63 ≈ 5 QPS
```

### Total and peak

```
Average QPS = 2 + 5 = 7 QPS
Peak QPS    = 7 × 2 = 14 QPS
```

Traffic is not flat: busy hours vs quiet hours (and viral spikes), so we multiply by a **peak factor** (2 here; often 2–5 in practice).

> **Say it clearly:** "We're designing for 1M users with a peak of 14 QPS. That's small." This stops you from over-engineering.

### What 14 QPS means for one thread: the 70 ms budget

Assume one CPU, one thread, processing requests one after another.

```
If each request takes t seconds → thread finishes 1/t requests per second.
We need 14/second, so:

Time budget per request = 1 s / 14 = 0.0714 s ≈ 70 ms
```

**What it IS:** the maximum work one thread can do per request and still keep up.
**What it is NOT:** a promise that the user gets a reply in 70 ms.

### What happens if we exceed the budget

```
Each request takes 200 ms → one thread finishes 5 req/s
Arriving: 14 req/s → 9 left over every second

Second 1: queue = 9
Second 2: queue = 18
Second 3: queue = 27
...      queue grows forever → latency grows forever 💥
```

When arrival rate > processing rate, the system **never recovers on its own**. (This is queueing theory: utilization above 100% means an unbounded queue.)

The budget belongs to **one thread**: with 2 threads, each needs only 7 req/s, so the budget per request doubles to ~140 ms. Section 11 uses the same relation in reverse to find how many cores we need.

### Keep the API layer light; send heavy work to workers

```
                    ┌─────────────────────────┐
  Clients ─14 QPS─► │  API Gateway / Server   │   light work only:
                    │  accept, validate,      │   ≈ 70 ms budget
                    │  pass on, reply         │
                    └───────────┬─────────────┘
                                │ queue
              ┌─────────────────┼──────────────────┐
              ▼                 ▼                  ▼
          Worker 1          Worker 2           Worker 3
       (key generation,  (database writes,  (analytics processing)
        heavy tasks)       batch jobs)

  ✗ Heavy work at the API layer → every later request waits → queue at the front door
```

This is the same idea as "queues and buffers" from Lecture 2: take slow work **off the request path**.

For TinyURL specifically: the redirect must be fast, so **click analytics** (geo lookup from IP, device parsing, writing to analytics store) should be pushed to a queue, not done before sending the redirect.

### Scaling the estimate (it's linear)

| Users | Average QPS | Peak QPS |
|---|---|---|
| 1 M | 7 | 14 |
| 10 M | 70 | 140 |
| 100 M | 700 | 1,400 |

**Shape of traffic matters:** reads are ~4x writes (0.4 M vs 0.1 M). This is a **read-heavy** system, which is why caching, read replicas and CDN become important.

**Scale check from class:** Facebook ≈ 2 billion messages/day on the read side → 2B / 86,400 ≈ 23,000 QPS, about **1,600x** our system.

### Key takeaways
- 1M users → 0.1M writes/day + 0.4M reads/day → 7 QPS avg, 14 QPS peak.
- 360M links in 10 years.
- Budget per request per thread ≈ 70 ms; exceeding it makes queues grow forever.
- Keep the API layer light; move heavy work (analytics) to async workers.
- Read-heavy (4:1) → caching and replicas.

### Interview corner

**Q: Walk me through the QPS estimate.**
A: 1M users, 20% create links and 80% click. 50% are daily active, each doing one action per day. That's 100K writes/day ≈ 1.2 → 2 QPS and 400K reads/day ≈ 4.6 → 5 QPS, total 7 QPS, 14 QPS at a peak factor of 2. Over 10 years that's 0.1M × 3,600 = 360M links.

**Q: What happens if a request takes longer than the time budget?**
A: The server processes fewer requests per second than arrive, so a backlog builds every second. The queue grows without limit and latency keeps increasing; it doesn't recover until load drops or capacity is added.

**Q: Why not do analytics in the redirect request itself?**
A: It adds latency to every click and uses up the request time budget. Instead, publish a lightweight click event to a queue and process it asynchronously.

---

## 4. Step 2: Key Length (Base62)

### The character set

Requirement: easy to remember, no special symbols.

| Characters | Count |
|---|---|
| A–Z | 26 |
| a–z | 26 |
| 0–9 | 10 |
| **Total** | **62** |

This is **Base62**. Each position has 62 choices, so a key of length n gives **62ⁿ** possible keys.

```
 abc.com/  [62] [62] [62] [62] [62]     n = 5  →  62⁵ combinations
```

(Why not Base64? Base64 adds `+` and `/`, which have special meanings in URLs. Some systems use URL-safe Base64 with `-` and `_`, but Base62 keeps it clean.)

### Finding the length

We need 62ⁿ ≥ 360 M:

```
62ⁿ ≥ 360,000,000
n · ln(62) ≥ ln(3.6 × 10⁸)
n ≥ 19.70 / 4.13
n ≥ 4.77
→ round up: n = 5
```

With 300 M (used in class): ln(3 × 10⁸) / ln 62 = 19.52 / 4.13 = 4.73 → also 5. The answer is **robust** to estimate errors.

### Checking the key space

| n | 62ⁿ | Verdict |
|---|---|---|
| 1 | 62 | far too few |
| 2 | 3,844 | far too few |
| 3 | 238,328 | far too few |
| 4 | 14.8 M | still < 360 M ❌ |
| **5** | **916 M** | **enough ✅ (~2.5x margin)** |
| 6 | 56.8 B | |
| 7 | 3.5 T | |
| 8 | 218 T | huge margin |

### What real services use

Real services (TinyURL, LinkedIn's lnkd.in, Bitly) use around **7–8 characters**:
- Many more users than 1M.
- Extra characters cost almost nothing (a few bytes).
- **Safety margin** against growth and **collisions**. With random generation, collisions start happening long before the key space is full. This is the **birthday paradox**: with N possible keys, there's a 50% chance of the first collision after only about 1.18 × √N random keys. For 916M keys, that's around **36,000 keys**, a tiny fraction of the space.

The key length is a **result** of the traffic estimate, not a separate guess. That's why Step 1 comes first.

### Interview corner

**Q: How do you decide the length of the short key?**
A: Estimate total links over the system's lifetime (360M), choose the character set (Base62), and solve 62ⁿ ≥ 360M, giving n ≥ 4.77 → 5 characters (916M keys). In practice I'd use 7 for growth margin; 62⁷ ≈ 3.5 trillion.

**Q: Why Base62 and not Base64?**
A: Base64 includes `+` and `/`, which have special meaning in URLs and need encoding. Base62 uses only alphanumerics, so keys are URL-safe and easy to read and type.

---

## 5. Key Generation Methods

Section 4 says **how many** characters. Now: **how do we produce them?**

### Method 1: Hash function

```
longURL ──► hash() ──► fixed-length string ──► take first N chars
```

| Hash | Output length |
|---|---|
| CRC32 | 8 hex chars (7+ in Base62) |
| MD5 | 32 hex chars |
| SHA-1 | 40 hex chars |
| SHA-256 | 64 hex chars |

**Problem:** output is too long. Interviewer: "Just take the first 6 characters."
That creates a new problem: **truncation drastically increases collisions**. Two different long URLs can share the same first 6 characters, so two people get the same short link.

```
URL A → SHA → 7f3a9c 2b1e...   → "7f3a9c"
URL B → SHA → 7f3a9c 88d0...   → "7f3a9c"   ← COLLISION ❌
```

Fixes (all add cost): check DB and re-hash with a salt/counter appended on collision.
**Side effect (sometimes useful):** the same long URL always gives the same hash, so duplicates can be detected. But different users shortening the same URL may want separate analytics, so that's not always desired.

### Method 2: Random number

```
random() ──► convert to Base62 ──► "k9Xa2" ──► does it exist in DB?
                                              ├─ no  → save ✅
                                              └─ yes → generate again 🔁
```

**Problem:** every new link needs one or more extra **DB round trips** to check uniqueness. That costs latency, and we only have ~70 ms. As the key space fills, collisions (and retries) become more frequent.

Also, random keys have **no order**: as we'll see in Section 9, that causes **random I/O** on writes if the key is the clustered index.

### Method 3: Counter / sequence + Base62 ✅ (chosen)

Keep a counter that only goes up. Convert each value to Base62.

| Counter | Short key (padded to 5) |
|---|---|
| 0 | AAAAA |
| 1 | AAAAB |
| 2 | AAAAC |
| 61 | AAAA9 |
| 62 | AAABA |
| ... | ... |

(Here A = 0 in our Base62 alphabet, so keys are padded with A to always be 5 chars.)

```python
ALPHABET = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789"

def encode_base62(num: int, length: int = 5) -> str:
    chars = []
    while num > 0:
        num, rem = divmod(num, 62)
        chars.append(ALPHABET[rem])
    key = "".join(reversed(chars))
    return key.rjust(length, ALPHABET[0])   # pad with 'A'

# encode_base62(0)  -> "AAAAA"
# encode_base62(1)  -> "AAAAB"
# encode_base62(62) -> "AAABA"
```

**Why it's great:**
- ✅ Counter never repeats → **no collisions** → **no DB check**.
- ✅ Keys always **increase** → new rows always go to the **end** of the index → **sequential writes** (Section 9).

**The new problem:** the counter must be **shared by all backend servers**. Two servers must never get the same number. Solving that is Section 10.

**Security note:** sequential keys are **predictable**: someone can enumerate `AAAAB`, `AAAAC`... and discover other people's links. Mitigations: rate limiting, larger key space, or scrambling the counter with a reversible permutation before encoding (but scrambling loses the sequential-write benefit, a trade-off).

### Comparison

| Method | Collisions | DB check needed | Write pattern | Predictable |
|---|---|---|---|---|
| Hash + truncate | Yes | Yes (on collision) | Random | No |
| Random number | Yes | **Yes, every time** | Random | No |
| **Counter + Base62** | **No** | **No** | **Sequential ✅** | Yes (mitigate) |

### Interview corner

**Q: How would you generate unique short keys?**
A: A distributed counter converted to Base62. It guarantees uniqueness without checking the database and produces increasing keys, which keeps inserts sequential in the index. To make it distributed, each server gets a range of counter values from a coordination service.

**Q: Why not just hash the URL?**
A: The hash output is too long, and truncating it to 5–7 characters causes collisions, requiring a DB check and retry logic. It also produces random keys, causing random I/O on inserts.

**Q: What's the downside of counter-based keys?**
A: They're predictable, so links can be enumerated. Mitigate with rate limiting, longer keys, or obfuscating the counter, and avoid putting sensitive data behind unguessable-looking but guessable links.

---

## 6. Types of Databases & Which One to Choose

Each database family is built for a different **access pattern**. Picking the wrong one is very hard to undo later.

| Family | How it stores data | Examples | Best for |
|---|---|---|---|
| **Relational (SQL)** | Tables, rows, columns, SQL, ACID | MySQL, PostgreSQL | Structured data, transactions, joins |
| **Key-Value** | key → value | Redis, DynamoDB | Simple lookups by key, caching |
| **Document** | JSON-like documents | MongoDB, CouchDB | Semi-structured, flexible schema |
| **Graph** | Nodes and edges | Neo4j, ArangoDB | Relationships (social graphs, recommendations) |
| **Wide-Column** | Column families, partition + sort key | Cassandra, HBase | Huge write-heavy data, time series at scale |
| **In-Memory** | RAM | Redis, Memcached | Ultra-fast access, caching |
| **Time-Series** | Time-stamped entries | InfluxDB, TimescaleDB | Metrics, IoT, monitoring |
| **Object-Oriented** | Objects | db4o, ObjectDB | OOP-style storage (rare) |
| **Text-Search** | Inverted indexes | Elasticsearch, Solr | Full-text search |
| **Spatial** | Geographic data | PostGIS, SpatiaLite | Maps, location queries |
| **Blob / Object storage** | Large binary files | Amazon S3, Azure Blob | Images, videos, backups |
| **Ledger** | Immutable, tamper-proof | Amazon QLDB, Hyperledger | Audit trails, financial records |
| **Hierarchical** | Tree structure | IBM IMS, Windows Registry | Parent-child data |
| **Vector** | High-dimensional vectors | Chroma, Pinecone | AI similarity search, embeddings |
| **Embedded** | Inside the application | SQLite, BerkeleyDB | Mobile/local apps |

### Which ones matter for TinyURL?

```
                 ┌───────────────────────────────────────────┐
                 │ Access pattern:                           │
                 │ "Given shortKey, return longURL"          │
                 │ → single-key lookup, no joins, read-heavy │
                 └───────────────────────────────────────────┘
                     │                │                  │
                     ▼                ▼                  ▼
              Relational (SQL)   Key-Value (Redis)   Wide-Column
              main table         counter + cache     (Cassandra)
              (simple, ACID,     (fast, in-memory)   partition-key idea,
               small data)                            option at huge scale
```

- **Relational** for the main table: data is simple, small (~100 GB), and we only ever look up one row by key. PostgreSQL/MySQL handle this easily.
- **Key-Value (Redis)** for the counter (Approach 3) and the cache (Approach 5).
- **Wide-Column / key-value at scale** (Cassandra, DynamoDB): a good choice if we had billions of links and huge global traffic; the shortKey becomes the partition key.
- **Analytics** data (billions of click events) goes elsewhere: a data warehouse / columnar store (ClickHouse, BigQuery, Redshift), not the main DB.

### Interview corner

**Q: SQL or NoSQL for a URL shortener?**
A: Either works because the access pattern is a simple key lookup. At our scale (360M rows, ~100 GB, 14 QPS), SQL is simple and gives strong consistency for custom-alias uniqueness. At massive scale, a key-value or wide-column store like DynamoDB or Cassandra scales horizontally with shortKey as the partition key. The decision is driven by access pattern and scale.

---

## 7. Step 3: Storage & Cost

### Schema: first attempt

| Column | Size |
|---|---|
| AutoKey (auto-increment id) | 10 B |
| shortUrl | 40 B |
| longUrl | 255 B |
| **Total** | **≈ 300 B** |

**This schema was rejected in class.** Nobody ever looks up a row by the auto-increment id; every read comes in as a **short URL**. So the auto key only adds size and helps no query. The column we **search on** should be the primary key (Section 9).

### Improved schema

```sql
CREATE TABLE urls (
    short_key   VARCHAR(8)    PRIMARY KEY,   -- clustered index, Base62 key
    long_url    VARCHAR(2048) NOT NULL,
    user_id     BIGINT        NULL,          -- creator (null for anonymous)
    created_at  TIMESTAMP     NOT NULL,
    expires_at  TIMESTAMP     NULL,          -- expiry requirement
    is_custom   BOOLEAN       DEFAULT FALSE  -- custom alias?
);
```

Custom domains/branding can live in a small separate table (`domain → owner`), with the primary key becoming `(domain, short_key)` if keys are unique per domain.

### Total storage

```
Row size ≈ 10 + 40 + 255 = 305 B ≈ 300 B

With 300 M links:   300 M × 300 B = 3×10⁸ × 3×10² = 9×10¹⁰ B = 90 GB
With 360 M links:   360 M × 300 B = 1.08×10¹¹ B  ≈ 108 GB
```

Either way: **~100 GB over 10 years, which is small.** It fits on one database server. (Add indexes, replicas and backups when estimating real disk: roughly ×3 to ×5.)

### What a database costs

Database capacity depends on **three** things together:

```
                 ┌─────────────┐
     Cores ─────►│             │  how many queries can run at the same time
     RAM   ─────►│  DATABASE   │  how much data/index fits in memory (fast reads)
     Storage ───►│  CAPACITY   │  how much data we keep + disk speed (IOPS)
                 └─────────────┘
           monthly cost grows with all three
```

For 14 QPS, **4 cores + 4 GB RAM** is enough:

| Item | Cost / month |
|---|---|
| Database (4 cores, 4 GB) | $150 |
| Two backups | $300 |
| Regional backup (USA) | $150 |
| **Total** | **≈ $600/month** |

### Hidden cost: data transfer

Moving data **between regions** (replication to a USA backup, cross-region reads) is billed separately as **Data Transfer Cost**. It doesn't appear in the machine price, so it's easy to forget. (Same lesson as egress cost in Lecture 1.)

### Interview corner

**Q: Estimate storage for the URL shortener.**
A: About 300 bytes per row × 360M links ≈ 108 GB over 10 years, call it ~100 GB. Even with replication and indexes, a few hundred GB, so a single database instance can hold it; sharding isn't needed at this scale.

**Q: Why was the auto-increment id column removed?**
A: Because no query uses it. All lookups are by short key, so making short_key the primary key gives direct indexed lookups, and the extra id just wastes space and maintains an index nobody uses.

---

## 8. Time Complexity

Time complexity = how the work grows as the input size n grows.

| Notation | Name | Example | 1 billion items |
|---|---|---|---|
| **O(1)** | Constant | Hash map lookup | 1 step |
| **O(log n)** | Logarithmic | B-tree index, binary search | ~30 steps |
| **O(n)** | Linear | Table scan / sequential search | 1,000,000,000 steps |
| O(n log n) | Log-linear | Sorting | ~30 billion |
| O(n²) | Quadratic | Nested loop comparing all pairs | 10¹⁸ 💥 |
| O(2ⁿ), O(n!) | Exponential / factorial | Brute force combinations | impossible |

```
 # operations
   ▲        O(n!) O(2ⁿ)  O(n²)
   │          │    /      /      O(n log n)
   │          │   /     /      /
   │          │  /    /     /        O(n)
   │          │ /   /    /       /
   │          │/  /   /      /
   │          / /  /     /             O(log n)
   │         //./   /  ___________________
   │        ///..________________________ O(1)
   └──────────────────────────────────────────► input size n
```

**Rule for system design:** stay in the first three regions: **O(1), O(log n), O(n)**. Anything above grows too fast at our data sizes.

Why O(log n) is amazing: log₂(1 billion) ≈ 30. Going from 1 million to 1 billion rows only adds ~10 steps.

---

## 9. Primary Key & Indexing (The Most Important Part)

> In an interview, the **choice of primary key and use of indexing** is what the interviewer is really checking.

### 9.1 The problem: table scan

User opens `abc.com/abc12` → DB must find the row where `short_key = 'abc12'`.

Without an index, the DB checks **every row** one by one: a **table scan**, **O(N)**.

```
Row 1: AAAAA? no
Row 2: AAAAB? no
...
Row 299,999,999: abc11? no
Row 300,000,000: abc12? YES   ← after 300M checks 🐢
```

300M rows → O(300M). 10B rows → O(10B). Slow, and huge DB load.

### 9.2 The fix: make the short URL the key

| Column | Role |
|---|---|
| short_key | **Primary key (indexed)** |
| long_url | data |

Now the DB uses the index to go directly to the record. It stays fast even at 10B rows.

**O(1) or O(log N)?**
- Hash index → O(1)
- Normal SQL index = **B-tree** → **O(log N)** ← what we use
Both are massively better than O(N).

### 9.3 What indexing actually is

**The book example:** the index at the back of a book.

| Word | Pages |
|---|---|
| ACID | 20, 139, 400 |
| CAP | 60, 74 |
| latency | 100, 200, 300 |

To study ACID, you check the index and jump to pages 20, 139, 400. You don't read the whole book.

**In a database:** data lives on disk, divided into numbered **blocks/pages**. An index stores **key → location (block/page number)**. Search `AAABC` → index says block 12 → go straight there.

### The B-tree

Keys are kept **sorted** in a tree. Each level tells you which branch to follow, discarding most of the remaining data at each step. The bottom level (**leaf nodes**) holds pointers (PTR) to the actual rows.

```
B-TREE INDEX ON AGE                              PERSONS TABLE
                  ┌──────────┐                  ┌──────┬─────┐
                  │  3 | 17  │  root            │  ID  │ Age │
                  └──┬────┬──┘                  ├──────┼─────┤
          ┌──────────┘    └──────────┐          │ 1001 │ 16  │
     ┌─────────┐                ┌─────────┐     │ 1002 │  3  │
     │ 3 | 10  │                │ 17 | 32 │     │ 1003 │  4  │
     └─┬────┬──┘                └─┬────┬──┘     │ 1004 │ 17  │
   ┌───┘    └───┐             ┌───┘    └───┐    │ 1005 │ 32  │◄─┐
┌──────┐   ┌───────┐     ┌───────┐   ┌───────┐  │ 1006 │ 10  │  │
│ 3, 4 │   │10, 16 │     │17, 21 │   │32, 60 │──┼─PTR──┼─────┼──┘
└──────┘   └───────┘     └───────┘   └───────┘  │ 1007 │ 21  │
              leaf nodes (hold pointers)        │ 1008 │ 60  │
                                                └──────┴─────┘
Search Age = 32: root → right of 17 → node [17|32] → leaf [32,60] → PTR → row 1005
3 steps instead of 8. Still ~3–4 levels for billions of rows.
```

Real B-trees have **hundreds of keys per node** (one node = one disk page), so even billions of rows need only **3–4 levels**, i.e. 3–4 page reads.

### 9.4 Sequential I/O vs Random I/O ("Mother of All Evils")

Whether an index helps depends on **how data is laid out** vs **how it's read**.

```
SEQUENTIAL ORDER: query ids 3 to 7
 ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬────┐
 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 8 │ 9 │ 10 │
 └───┴───┴─▲─┴───┴───┴───┴─▲─┴───┴───┴────┘
           └── one seek, read straight through ──┘     ✅ fast

RANDOM ORDER: same query ids 3 to 7
 ┌───┬────┬───┬───┬───┬───┬───┬───┬───┬───┐
 │ 7 │ 10 │ 2 │ 1 │ 3 │ 6 │ 9 │ 4 │ 8 │ 5 │
 └─▲─┴────┴───┴───┴─▲─┴─▲─┴───┴─▲─┴───┴─▲─┘
   hop          hop   hop     hop     hop     ❌ every value is a separate jump
                                                 = RANDOM I/O (mother of all evils)
```

### What happens on the real disk

```
 Application (Database)
        │ asks
        ▼
 Operating System
        │ asks
        ▼
 SSD Controller
        │ reads
        ▼
 ┌────────────── SSD ───────────────┐
 │ Block                            │
 │ ┌────┬────┬────┬────┐            │   Block = group of pages
 │ │page│page│page│page│ ...        │   Page  = smallest readable unit
 │ └────┴────┴────┴────┘            │
 └──────────────────────────────────┘

 Random:     values 1..5 sit in 5 different pages → 5 page reads
 Sequential: values 1..5 sit in 1 page            → 1 page read
```

**The real cost of a query = number of pages it reads.** Random layout = more pages = slower, even for the same amount of data.

**The bookshelf example:** if books are in random order and you need all books starting with A or B, you must check the whole shelf. If they're sorted alphabetically, you go to one spot and pick them up together.

> **Golden rule: arrange your data the way you read it.**

### 9.5 Clustered index

**Who decides the physical order of rows on disk? The clustered index.**
- By default, the **primary key becomes the clustered index** (e.g. MySQL InnoDB).
- The clustered index **is** the table: rows are stored sorted by it.

In our design: `short_key` = primary key = clustered index → sorted by short key → lookups O(log N).

**The access pattern decides the clustered index, not personal preference.**

### Why counter-based keys make this safe

The clustered index decides where **every new row is written**.

```
COUNTER KEYS (AAAAA, AAAAB, AAAAC...) ── always increasing
 [AAAAA][AAAAB][AAAAC][AAAAD] ... [new row goes at the END] ✅
 → sequential writes, pages fill neatly, no splits

RANDOM / HASH KEYS (k9Xa2, B71qp, 0zzR4...) ── no order
 [B71qp] ... [k9Xa2] ... [zz01A]
        ▲ new "Cx3" must be inserted HERE, in the middle ❌
 → random writes, constant page splits, fragmented index
```

So the counter does **two** jobs:
1. Avoids collisions (Section 5).
2. Keeps writes **sequential** in the clustered index.

**Key generation and clustered index choice are not separate decisions.**

### Inside one page

```
┌──────────────┬────────┬────────┬────────┬───────────────┬────────┬────────┬────────┬─────────┐
│ Page Header  │ Item 3 │ Item 4 │ Item ► │  FREE SPACE   │◄ Tuple │ Tuple 4│ Tuple 3│ Special │
│ (checksum,   │ (ptr)  │ (ptr)  │  new   │               │  new   │ (row)  │ (row)  │         │
│  metadata)   │        │        │        │               │        │        │        │         │
└──────────────┴────────┴────────┴────────┴───────────────┴────────┴────────┴────────┴─────────┘
               items grow →                                  ← tuples grow
```

| Part | Contents |
|---|---|
| **Page header** | Bookkeeping, including a **checksum** to detect corruption |
| **Items (line pointers)** | Small pointers saying where in the page each row sits; grow left → right |
| **Tuples** | The actual rows with column data; written from the end backwards |
| **Special space** | At the very end (used by some index types) |
| **Free space** | The gap in the middle; when it's used up, the page is **full** |

(This layout is how PostgreSQL pages work; default page size is 8 KB.)

### Page splits

When a row must go **in the middle** of a full page, the DB splits the page: half the rows move to a new page to make room.

```
Before: page full with ids  1 2 3 4 5 _ 7 8 9 10 11 12 13 14   (6 is missing)
Insert 6 → belongs in the MIDDLE → page is full
After split:
   Page A: 1 2 3 4 5 6 7      Page B: 8 9 10 11 12 13 14
   → extra I/O, half-empty pages, fragmentation
```

**Inserting in increasing order (at the end) avoids page splits.** Another reason for counter keys.

### 9.6 The same idea in NoSQL

NoSQL primary key = **two parts**:

| Part | Role |
|---|---|
| **Partition key** | Decides **which partition/node** the data lives in |
| **Sort key** | Decides the **order** inside that partition |

```
Partition key = city, Sort key = date

 ┌── Partition: Islamabad ──┐  ┌── Partition: Lahore ──┐  ┌── Partition: Karachi ──┐
 │ 2026-08-01 ...           │  │ 2026-08-01 ...        │  │ 2026-08-01 ...         │
 │ 2026-08-02 ...           │  │ 2026-08-02 ...        │  │ 2026-08-02 ...         │
 │ 2026-08-03 ...  (sorted) │  │ ...                   │  │ ...                    │
 └──────────────────────────┘  └───────────────────────┘  └────────────────────────┘

Query "Islamabad, August" → goes ONLY to Islamabad partition, reads a sorted range ✅
Never touches Lahore or Karachi.
```

Same idea as the clustered index: **design the key around the access pattern.** For TinyURL in DynamoDB/Cassandra: partition key = `short_key`.

**Hot partitions:** if one partition key gets most traffic (a viral link), that node overloads; that's the celebrity/hotspot problem from Lecture 1. Fix with caching.

### 9.7 A note on UUIDs

| Version | How generated | Ordered? | Good as clustered index? |
|---|---|---|---|
| **v1** | Timestamp + MAC address | Time-based | Better (but byte order isn't naturally sortable in all DBs) |
| **v4** | Fully random | ❌ No | ❌ Random I/O, page splits |
| **v5** | Hash of a name in a namespace | ❌ No (deterministic, not time-based) | ❌ |
| **v7** | Unix timestamp first + random | ✅ Time-ordered | ✅ New rows go at the end |

A **random v4 UUID as clustered index = random I/O on every insert**. Use **v7** (or ULID / Snowflake IDs) when you need globally unique, roughly sortable IDs.

Our Base62 counter key is on the safe side: always increasing, like a time-based ID.

### 9.8 Questions on indexing

**Non-clustered index:**
Only **one** clustered index per table (data can be physically sorted only one way). All other indexes are **non-clustered (secondary)**: separate B-trees storing `indexed value → primary key` (or row pointer).

```
Query by secondary index:
 Secondary index (user_id) ──► finds short_key ──► Clustered index ──► full row
                       (two lookups: index → "bookmark lookup" → data)
```

For TinyURL, we might add a non-clustered index on `user_id` for "show all my links."

**Composite index: column order matters:**
A clustered index can use multiple columns, e.g. `(deviceId, timestamp)`.

```
(deviceId, timestamp) ✅            (timestamp, deviceId) ❌
Sorted by device, then time         Sorted by time, devices mixed together
 dev1: t1, t2, t3                    t1: dev7, dev1, dev3
 dev2: t1, t2                        t2: dev1, dev9 ...
"All readings for dev1" → one       "All readings for dev1" → scattered
 contiguous range ✅                  everywhere → random I/O 💥
```

Rule: put the column you **filter by equality first** (deviceId), then the **range** column (timestamp). Also the **leftmost prefix rule**: an index on `(A, B)` helps queries on A, or A+B, but not B alone.

**What if we index every column?**
Every index is a separate B-tree. 9 columns → 9 B-trees.
- Every **write** must update all 9 → writes become slower.
- More storage.
- More page splits.

> **Trade-off: speeding up reads slows down writes.** Index only what your queries actually use.

**What if we change the clustered index later?**
The **entire table must be physically re-sorted and rewritten** on disk. In production with huge data, this can mean long downtime or a complex online migration. That's why **schema design must be right from the start**.

### Key takeaways
- Table scan = O(N). Index on the lookup column = O(log N) (B-tree) or O(1) (hash).
- Make the column you search by (`short_key`) the primary key = clustered index.
- Random I/O is the mother of all evils; arrange data the way you read it.
- Counter keys → sequential inserts → no page splits. Random/v4 UUID keys → random I/O.
- NoSQL: partition key (where) + sort key (order).
- Composite index: equality column first, range column second.
- More indexes = faster reads, slower writes.
- Changing the clustered index later is very expensive.

### Interview corner

**Q: What would you choose as the primary key for the URL table, and why?**
A: The short key itself. Every read is "find the long URL for this short key," so making it the primary/clustered key gives an O(log N) B-tree lookup directly to the row. Because keys come from an increasing counter, inserts also land at the end of the index, keeping writes sequential.

**Q: What is a clustered index?**
A: The index that determines the physical order of rows on disk; in many databases the table data is stored in the clustered index's B-tree leaves. A table can have only one, usually the primary key.

**Q: Clustered vs non-clustered index?**
A: The clustered index stores the actual rows in sorted order (one per table). A non-clustered index is a separate structure pointing to the rows (or to the primary key), and a table can have many. Lookups via non-clustered indexes may need an extra lookup into the clustered index.

**Q: Why is a random UUID a bad primary key?**
A: In databases with clustered primary keys, random UUIDs place each new row at a random position, causing random I/O, page splits, fragmentation and poor cache usage. Time-ordered IDs (UUIDv7, Snowflake, auto-increment) append at the end.

**Q: Why not index every column?**
A: Each index is a separate B-tree that must be updated on every insert/update/delete, so writes get slower and storage increases. Index only columns used in frequent queries.

**Q: What's a page split?**
A: When a row must be inserted into a full page in the middle of a sorted index, the database splits the page into two, moving roughly half the rows. It costs extra I/O and leaves half-empty, fragmented pages. Inserting in key order avoids it.

**Q: You have a table of IoT readings. How would you design the composite key?**
A: (device_id, timestamp): device first because queries ask for one device's readings, then timestamp so that device's readings are stored contiguously in time order for efficient range scans.

---

## 10. Step 4: System Design Approaches

We use the **counter + Base62** idea and build a real system around it. Each approach fixes the previous one and reveals a new problem.

### Approach 1: The Simple ("Final Year Project") Design

```
                    ┌────────────┐
                    │     LB     │
                    └──┬──────┬──┘
                       ▼      ▼
              ┌──────────┐ ┌──────────┐
              │Backend 1 │ │Backend 2 │   both read & write
              └────┬─────┘ └─────┬────┘   the SAME counter
                   └──────┬──────┘
                          ▼
                 ┌──────────────────┐
                 │   DB  + Counter  │  ✖ single point of failure
                 └──────────────────┘
```

Each backend, for every new link:
1. **Fetch** the counter
2. **Generate** the key from the value
3. **Increment** the counter
4. **Save** the link

**Problem 1: Race condition** (read-modify-write is not atomic):

```
 Time   Backend 1                 Backend 2              Counter in DB
 t1     read counter = 100                                  100
 t2                               read counter = 100        100
 t3     key = encode(100)                                   100
 t4                               key = encode(100)         100
 t5     write counter = 101                                 101
 t6                               write counter = 101       101
        → BOTH generated the SAME short key ❌ (duplicate link)
```

**Problem 2: DB is a SPOF.** If it goes down, no links can be created (or opened).

**Problem 3: Can't fix with pessimistic locking.** Locking the counter row (`SELECT ... FOR UPDATE`) makes every request wait in line for the lock, which pushes up P95/P99 latency and limits throughput.

(An atomic DB operation like `UPDATE counter SET v = v + 1 RETURNING v` or a DB sequence would fix the race, but every link creation would still hit the DB, and the SPOF remains.)

### Approach 2: Even and Odd

Give Backend 1 the **even** numbers and Backend 2 the **odd** numbers. Each keeps its own counter in memory and steps by 2.

```
                    ┌────────────┐
                    │     LB     │
                    └──┬──────┬──┘
              ┌────────┘      └────────┐
              ▼                        ▼
      ┌──────────────┐         ┌──────────────┐
      │  Backend 1   │         │  Backend 2   │
      │ 0,2,4,6,8... │         │ 1,3,5,7...   │
      │ (even only)  │         │ (odd only)   │
      └──────────────┘         └──────────────┘
                     ┌──────────────┐
                     │  Backend 3?  │ which numbers does this one get?
                     └──────────────┘ → whole rule must be rewritten
```

- ✅ No race condition between servers, no shared counter, no lock.
- ❌ **Not scalable**: fixed to 2 servers. Adding a 3rd/4th means redividing numbers (mod 3, mod 4...) and reconfiguring every server. Autoscaling becomes impossible.
- ❌ If a server restarts, it must remember where its counter was.

### Approach 3: Redis counter

Keep the counter in **Redis** and use `INCR`.

```
 Backend 1 ──INCR url_counter──┐
 Backend 2 ──INCR url_counter──┼──► ┌─────────┐   returns 101, 102, 103...
 Backend 3 ──INCR url_counter──┘    │  Redis  │   (each caller gets a unique value)
                                    └─────────┘
```

- ✅ Redis is **single-threaded** for command execution: `INCR` is **atomic**, increments happen one at a time → no race condition.
- ✅ In-memory → very fast.
- ❌ **Reboot = data loss**: memory is wiped and the counter could restart from an older value → duplicate keys.
- ❌ **Persistent Redis** (RDB snapshots / AOF logs) uses checkpoints; it reduces loss but doesn't fully remove it (writes since the last checkpoint/fsync can be lost) → possible duplicates.
- ❌ **Fallback to DB** when Redis is down → two sources of truth → **data consistency issues**.
- ❌ Still a network call to Redis for every new link, and Redis itself is a SPOF unless replicated (and replication is async).

### Approach 4: Ranges ✅ (the core idea)

Instead of asking for **one number at a time**, each backend gets a **block (range)** of numbers.

```
                 ┌──────────────────────┐
                 │   Range Generator    │  ✖ single point of failure?
                 │ next free range: 3001│
                 └──┬─────────┬──────┬──┘
     "give me a     │         │      │
      range"        ▼         ▼      ▼
            ┌───────────┐ ┌───────────┐ ┌───────────┐
            │ Backend 1 │ │ Backend 2 │ │ Backend 3 │
            │ 0 – 1000  │ │1001 – 2000│ │2001 – 3000│
            │(in memory)│ │(in memory)│ │(in memory)│
            └───────────┘ └───────────┘ └───────────┘
       uses 0,1,2,... locally; when exhausted, asks for a new range
```

- ✅ No two backends can clash (ranges never overlap).
- ✅ No DB/Redis round trip per link: only one call per 1,000 links → very fast.
- ✅ Scales: new servers just request a range (works with autoscaling).

Problems:
- ❌ **Range generator is a SPOF.** If it's down, servers can't get new ranges (though they can keep using their current range for a while).
- ❌ **If a backend dies, the unused part of its range is lost forever.** Backend 2 used 1001–1400 and crashed → 1401–2000 are never used.
- ❌ **Lost ranges eat the key space.** With n = 5 we have 916M keys. Wasted ranges shrink this, and 5 characters start to look tight. (Another reason real services use 7–8.)

**How to fix the range generator SPOF:**
Store the "next free range" in a **highly available, consistent coordination store**: **ZooKeeper** or **etcd** (which use consensus, Section 12), or a replicated DB using an atomic update:

```sql
UPDATE range_allocator
SET next_start = next_start + 1000
RETURNING next_start - 1000;   -- atomic: each caller gets a distinct range
```

Losing a few unused ranges is an **acceptable trade-off** with a large key space (e.g. 62⁷ = 3.5 trillion). Keep range sizes moderate: bigger ranges = fewer calls but more waste on crash.

### Approach 5: Cache (for the read path)

So far we focused on **creating** links (writes). But reads are 4x more. Popular links get clicked again and again, so cache them.

```
                       ① check cache
  Client ──► Backend ─────────────────► ┌─────────┐
                │                        │  Redis  │  ~50% of requests answered here
                │ ② only on a miss       └─────────┘
                ▼
           ┌─────────┐
           │   DB    │
           └─────────┘

  ✖ If Redis dies → 100% of traffic hits the DB at once → THUNDERING HERD
```

- We know **which links are popular** because we already collect **analytics** (Requirement 4), so we can pre-load hot links.
- In the class example, caching only the popular links gave **~50% cache hit rate**.
- Cache-aside: on a miss, read DB and populate cache with a TTL. Mappings almost never change, so caching is easy (invalidate only on delete/expiry).

**Problem: Thundering herd.** If Redis goes down, all the requests it was answering hit the DB **at the same moment**. The DB suddenly gets double its normal traffic, response times spike, and it may crash.

**Mitigations:**
- Replicated / clustered Redis (no single cache node).
- Size the DB to survive cache loss (capacity planning).
- Request coalescing (only one request reloads a key).
- Local in-process cache on each backend for the hottest links.
- **Load testing**: test what happens when the cache is removed, *before* it happens in production.

### Approach summary

| Approach | Solves | New problem |
|---|---|---|
| 1. Simple shared counter | Basic functionality | Race condition, DB SPOF, locking hurts P95 |
| 2. Even / odd | Race condition | Doesn't scale beyond fixed servers |
| 3. Redis INCR | Race (atomic), speed | Data loss on reboot, consistency with DB fallback |
| 4. Ranges | Scale + speed + no per-link round trip | Range generator SPOF, lost ranges |
| 5. Cache | Read load and latency | Thundering herd if cache dies |

### Interview corner

**Q: How do you generate unique IDs across multiple servers without a race condition?**
A: Pre-allocate ranges: a coordination service (ZooKeeper/etcd or a DB with an atomic update) hands each server a block like 1001–2000. The server issues IDs from memory, using a thread-safe counter, and requests a new block when exhausted. This avoids per-request coordination; the cost is losing unused IDs when a server crashes.

**Q: Why not use a database auto-increment for keys?**
A: It works at small scale, but every create hits a single primary database, which becomes a bottleneck and SPOF, and it's hard to scale writes across multiple DBs without overlapping IDs.

**Q: Why is Redis INCR atomic?**
A: Redis executes commands on a single thread, one at a time, so two INCRs can never interleave.

**Q: What happens if the cache fails?**
A: All reads fall through to the database at once (thundering herd), potentially overwhelming it. We prevent this with a replicated cache cluster, DB capacity for cache-miss scenarios, request coalescing, local caches, and by load-testing cache failure.

**Q: Alternatives to range-based ID generation?**
A: Twitter's **Snowflake** IDs: 64-bit IDs made of timestamp + machine ID + per-machine sequence. They're unique without coordination per request and roughly time-ordered (good for clustered indexes). Then encode in Base62.

---

## 11. Resource Calculation

### Backend cores

```
Cores = QPS × service time × safety margin

Average:  7 QPS × 0.07 s × 1.5 = 0.735 ≈ 1 core
Peak:    14 QPS × 0.07 s × 1.5 = 1.47  ≈ 2 cores
```

This is the **same relation** as the 70 ms budget (Section 3), read in reverse:
- Section 3: "given the traffic, how much time can each request take?"
- Here: "given each request takes ~70 ms, how many cores do we need?"

(This is **Little's Law**: work in progress = arrival rate × time in system.)

**Decision:**
- 4-core machines are plenty.
- Run a **minimum of 2 backend servers** (redundancy: never 1, that's a SPOF).
- **Autoscaling max = 4** servers, and load-test beyond that limit.

### Database replicas

Suppose one DB handles **5,000 QPS** and measured traffic is **15,000 QPS**:

```
Needed     = 15,000 / 5,000 = 3 databases' worth of capacity
Deploy     = 1 primary + 3 replicas = 4 nodes
Capacity   = 4 × 5,000 = 20,000 QPS  (headroom ✅)
```

(Replicas serve reads; the primary handles writes. For our 14 QPS, one primary + one replica for failover is plenty.)

### Interview corner

**Q: How many servers do you need for this system?**
A: Peak QPS × service time × safety margin = 14 × 0.07 × 1.5 ≈ 1.5 cores. A single small server is enough for capacity, but I'd run at least 2 behind a load balancer for availability, with autoscaling to 4 and load tests above that.

---

## 12. Extras: Thread Safety, etcd, Consensus

### Thread safety inside one server's range

**Q from class:** With ranges, can there still be a race condition?
**A: Yes, inside one backend.** A server handles many requests in parallel threads; two threads could take the same "next number" from the range.

```
Backend 2 (range 1001–2000), current = 1050
 Thread A: read 1050 ─┐
 Thread B: read 1050 ─┼─ both use 1050 ❌
 Thread A: write 1051 │
 Thread B: write 1051 ┘
```

Fix: a **thread-safe counter** using an atomic operation or a mutex:

```java
AtomicLong current = new AtomicLong(1001);
long id = current.getAndIncrement();   // atomic, no duplicates
```

Good news: this is a **memory-level lock** (nanoseconds), **far** cheaper than a database lock (milliseconds + network).

### etcd in Kubernetes

**etcd** is a distributed key-value store that holds the **entire cluster state** of Kubernetes: which pods exist, where they run, configs, secrets.

It uses a **consensus algorithm (Raft)** to keep that state correct across multiple nodes.

**Why consensus?** Copies can disagree. Example from class: a node is running **3** copies of a pod, but the master believes only **2** are running. Two different views of reality → wrong decisions → "that is how a disaster starts."

### Consensus explained with the Nikah example 💍

The instructor's analogy:

```
            Molvi: "Qabool hai?"
          ┌───────────┴───────────┐
          ▼                       ▼
       Dulha: "Qabool hai" ✅   Dulhan: "Qabool hai" ✅
          │                       │
          └────► Witnesses hear BOTH clearly ✅
                       │
                       ▼
                 Nikah COMMITTED ✅

If the dulhan's answer doesn't reach the witnesses:
   → not confirmed → nobody can declare the nikah complete
   → rishta breaks. "Taa taa, bye bye." ❌
```

**Mapping to distributed systems:**

| Nikah | Distributed system (Raft) |
|---|---|
| Molvi asking | **Leader** proposing a change |
| Dulha/Dulhan saying yes | **Nodes accepting** the change |
| Witnesses hearing | Agreement **recorded** in the log on a **majority** of nodes |
| Nikah complete | Change **committed** |
| Answer not heard | Change **not applied at all** |

**Core rule:** A change is committed only when **enough nodes (a majority/quorum) agree and record it**. If agreement isn't reached, nothing is applied. **It is better to do nothing than to have half the nodes think "yes" and half think "no."**

### How Raft works (simplified)

```
1. LEADER ELECTION
   Nodes start as followers. If a follower hears nothing from a leader for a while,
   it becomes a candidate and asks for votes. Majority of votes → new leader.

2. LOG REPLICATION
   Client ─write─► Leader ─append─► Follower 1 ✅
                          └─append─► Follower 2 ✅
                          └─append─► Follower 3 (slow/down)
   Leader + Followers 1 and 2 have it = 3 of 4 nodes (a majority) → COMMITTED
   Leader applies it and tells followers to apply.

3. SAFETY
   A node can only become leader if its log is up to date.
   Network partition: only the side with a MAJORITY can elect a leader
   → prevents split brain (Lecture 2).
```

| Cluster size | Majority needed | Failures tolerated |
|---|---|---|
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

Used by: **etcd** (Kubernetes), Consul, CockroachDB, TiDB, Kafka KRaft. ZooKeeper uses a similar protocol (ZAB). Paxos is the older, more academic equivalent.

**Connection to TinyURL:** our **range generator** can store its "next range" in etcd/ZooKeeper, so it's replicated with consensus, which removes the SPOF without risking two servers getting the same range.

---

## 13. Analytics, Rate Limiting, Security, Expiry

### Analytics pipeline (don't slow down the redirect)

```
 Click ─► Backend ─┬─► (1) lookup cache/DB ─► 302 redirect to user  (fast path, ~ms)
                   │
                   └─► (2) publish click event (async, fire-and-forget) to Kafka
                                         │
                                         ▼
                          ┌──────────────────────────────┐
                          │ Stream processors / workers  │
                          │ • IP → country (GeoIP)       │
                          │ • User-Agent → device/browser│
                          │ • Referrer → platform        │
                          │ • aggregate counts           │
                          └──────────────┬───────────────┘
                                         ▼
                          ┌──────────────────────────────┐
                          │ Data Warehouse / OLAP store  │
                          │ (ClickHouse, BigQuery,       │
                          │  Redshift, Snowflake)        │
                          └──────────────┬───────────────┘
                                         ▼
                                Analytics dashboard
```

- Click events are huge in volume (every click), and analytics queries are aggregations ("clicks per country last week"), so they belong in a **data warehouse / columnar store**, not the main URL table.
- Delivery semantics: **at-least-once** is fine; exact counts can be deduped by event ID if needed (Lecture 2).
- Use analytics output to decide which links to **pre-warm in cache**.

### Rate limiting

Protect the service from spam bots creating millions of links and from DDoS on redirects.

| Algorithm | Idea |
|---|---|
| **Fixed window** | Max N requests per minute per user/IP |
| **Sliding window** | Smoother version, avoids bursts at window edges |
| **Token bucket** | Bucket refills at a steady rate; each request takes a token; allows short bursts |
| **Leaky bucket** | Requests processed at a constant rate; excess queued/dropped |

Apply at the **API Gateway**, e.g. anonymous: 10 links/hour per IP; logged in: 1,000/day; return **HTTP 429 Too Many Requests**. Counters typically live in Redis.

### Security

| Threat | Mitigation |
|---|---|
| **Phishing / malware links** | Scan long URLs against blocklists (e.g. Google Safe Browsing) at creation; allow reporting; ban domains |
| **Enumeration** of sequential keys | Rate limit redirects, longer keys, optional key obfuscation, private links |
| **Spam link creation** | Rate limiting, CAPTCHA for anonymous, login for bulk |
| **DDoS** | CDN/WAF in front, rate limiting, autoscaling |
| **Open redirect abuse** | Validate URLs (scheme http/https only, no `javascript:`) |
| **Data in transit** | HTTPS everywhere |

### Expiry

- `expires_at` column. On redirect: if expired → return **404/410 Gone**.
- Background **cleanup job** (worker/cron) deletes expired rows in batches during off-peak hours (lazy deletion on read + periodic cleanup).
- Cache TTL should not exceed the link's remaining lifetime.

### Custom URLs (aliases)

- User requests `abc.com/eid-sale`: insert with that key; the **primary key's uniqueness constraint** rejects duplicates → return "alias taken."
- Restrict allowed characters and length, and reserve words (`admin`, `api`, `login`).
- Custom aliases don't come from the counter, so they can't collide with generated keys if generated keys use a different length or a reserved prefix scheme, or simply because the PK constraint catches any clash.

### Distributed tracing & monitoring

- **AWS X-Ray** / Jaeger to trace each request across gateway → backend → cache → DB.
- Monitor **P99 latency** of redirects (e.g. target P99 ≤ 100 ms), cache hit ratio, error rate, queue lag.

---

## 14. The Complete Final Design

### API design

```
POST /api/v1/urls                    (create; login optional/required)
Body:     { "longUrl": "https://...", "customAlias": "eid-sale",
            "expiresAt": "2026-12-31T00:00:00Z", "domain": "nike.link" }
Response: 201 { "shortUrl": "https://abc.com/aB3x9Kq", "expiresAt": "..." }
Errors:   400 invalid URL | 409 alias taken | 429 rate limited

GET /{shortKey}                      (redirect; NO login)
Response: 302 Found, Location: <longUrl>
          404 not found | 410 expired

GET /api/v1/urls/{shortKey}/stats    (analytics; owner only)
Response: { "clicks": 12345, "byCountry": {...}, "byDevice": {...}, "byReferrer": {...} }

DELETE /api/v1/urls/{shortKey}       (owner only)
```

### Architecture diagram

```
                               ┌──────────────────────┐
             Users ──────────► │ DNS (geo/latency)    │
                               └──────────┬───────────┘
                                          ▼
                               ┌──────────────────────┐
                               │ CDN / WAF (DDoS)     │
                               └──────────┬───────────┘
                                          ▼
                               ┌──────────────────────┐
                               │ Load Balancer (L7)   │  (redundant pair)
                               └──────────┬───────────┘
                                          ▼
                               ┌──────────────────────┐
                               │ API Gateway          │  auth (create only),
                               │                      │  rate limiting, TLS
                               └─────┬──────────┬─────┘
                     WRITE path      │          │      READ path (redirect)
                                     ▼          ▼
               ┌────────────────────────┐   ┌────────────────────────┐
               │ URL Service (Write)    │   │ Redirect Service (Read)│
               │ ≥2 instances,autoscale │   │ ≥2 instances,autoscale │
               │ in-memory range +      │   │ local hot cache        │
               │ AtomicLong counter     │   └──┬────────────┬────────┘
               └──┬──────────────┬──────┘      │            │ publish click
     get range    │              │ insert      │ ① cache    │ event (async)
     (rarely)     ▼              │             ▼            ▼
      ┌────────────────────┐     │      ┌─────────────┐  ┌──────────────┐
      │ Range Allocator    │     │      │ Redis Cluster│  │    Kafka     │
      │ (etcd/ZooKeeper,   │     │      │ (replicated) │  │ click-events │
      │  Raft consensus)   │     │      └──────┬───────┘  └──────┬───────┘
      └────────────────────┘     │       ② miss│                 ▼
                                 ▼             ▼          ┌──────────────┐
                        ┌────────────────────────────┐    │ Analytics    │
                        │ URL DB (PostgreSQL)        │    │ workers      │
                        │ PK = short_key (clustered) │    └──────┬───────┘
                        │ Primary ──► Replica(s)     │           ▼
                        │ + backups + regional backup│    ┌──────────────┐
                        └────────────────────────────┘    │Data Warehouse│
                                                          │ (ClickHouse/ │
                        Cleanup worker: deletes expired   │  BigQuery)   │
                        links in batches (off-peak)       └──────────────┘
```

### Write flow (create a short link)

```
1. Client POST /api/v1/urls
2. Gateway: TLS, auth, rate limit
3. URL Service validates URL (scheme, blocklist check)
4. If customAlias → use it; else id = counter.getAndIncrement() from local range
   (if range exhausted → fetch new range from allocator)
5. shortKey = base62(id)
6. INSERT into DB (PK uniqueness guarantees no duplicates)
7. Return 201 with short URL
```

### Read flow (click a short link)

```
1. Client GET /aB3x9Kq
2. Redirect Service → local cache → Redis → (miss) DB replica/primary
3. Not found → 404; expired → 410
4. Publish click event to Kafka (async, don't wait)
5. Return 302 with Location header
   (target: P99 in-region well under the request budget)
```

### How each requirement is satisfied

| Requirement | How |
|---|---|
| Easy to remember | Base62, 5–7 chars, no symbols |
| Custom branding | `domain` field + custom domain table, DNS CNAME to us |
| Expiry | `expires_at`, 410 response, cleanup job |
| Analytics | 302 redirect + async Kafka pipeline + warehouse |
| Uniqueness | Non-overlapping ranges + atomic local counter + PK constraint |
| Fixed length | Base62 padded to n characters |
| Custom URLs | PK uniqueness check, reserved words |
| No login to open | Redirect endpoint public; only creation is authenticated |
| Performance | Cache (Redis + local), O(log N) PK lookup, light API layer, async analytics |
| High availability | ≥2 servers per service, LB, DB replica + failover, Redis cluster, consensus-backed allocator, regional backup |
| Scalability | Stateless services + autoscaling; shard by short_key or move to DynamoDB/Cassandra at huge scale |
| Percentile targets | Measure P50/P95/P99 per region with tracing |

### Scaling to 100M+ users (what changes)

| At scale | Change |
|---|---|
| ~1,400+ QPS | More redirect instances, bigger Redis cluster, multiple read replicas |
| Billions of links | Shard DB by `short_key` (hash-based) or use DynamoDB/Cassandra |
| Global users | Multi-region read replicas + caches; geo-DNS; writes to home region |
| Key space | 7–8 character keys (3.5T–218T keys) |
| Viral links (hotspots) | Local in-memory cache + CDN-level caching of redirects |

---

## 15. How to Present This in an Interview

A good 45-minute structure:

```
 ┌──────────────────────────────────────────────────────────────────────┐
 │ 1. Clarify requirements (5 min)                                      │
 │    Functional + non-functional; say what's out of scope              │
 ├──────────────────────────────────────────────────────────────────────┤
 │ 2. Back-of-envelope estimates (5 min)                                │
 │    Users → DAU → QPS (avg + peak) → links over lifetime → storage    │
 ├──────────────────────────────────────────────────────────────────────┤
 │ 3. Key length & generation (5 min)                                   │
 │    Base62, 62ⁿ ≥ N, compare hash / random / counter                  │
 ├──────────────────────────────────────────────────────────────────────┤
 │ 4. API + data model (5 min)                                          │
 │    POST create, GET redirect (301 vs 302), schema, PRIMARY KEY       │
 ├──────────────────────────────────────────────────────────────────────┤
 │ 5. High-level design (10 min)                                        │
 │    Start simple (Approach 1) → evolve: even/odd → Redis → ranges     │
 │    → cache. Name each problem as you fix it                          │
 ├──────────────────────────────────────────────────────────────────────┤
 │ 6. Deep dives (10 min)                                               │
 │    Indexing & clustered key, SPOFs, thundering herd, consensus,      │
 │    analytics pipeline, rate limiting                                 │
 ├──────────────────────────────────────────────────────────────────────┤
 │ 7. Wrap up (5 min)                                                   │
 │    Trade-offs made, bottlenecks, how it scales 10x/100x              │
 └──────────────────────────────────────────────────────────────────────┘
```

**Phrases that score points:**
- "Before I design, can I clarify the requirements?"
- "This is read-heavy at 4:1, so I'll optimize the read path with caching."
- "The choice of primary key is driven by the access pattern."
- "This component is a single point of failure; here's how I'd remove it."
- "The trade-off here is ___ versus ___. Given our requirements, I'd choose ___."

### Rapid-fire interview questions (with short answers)

| Question | Short answer |
|---|---|
| 301 vs 302? | 302 for analytics; 301 for lower load |
| Why Base62? | URL-safe, readable, 62ⁿ keys |
| Key length for 360M links? | 5 (62⁵ = 916M); use 7 in practice |
| Best key generation? | Counter/ranges + Base62: unique, no DB check, sequential |
| Why not hash? | Truncation → collisions → DB checks |
| Primary key? | short_key, because all reads are by short key |
| Lookup complexity? | O(log N) with B-tree |
| Why avoid random keys? | Random I/O and page splits in clustered index |
| Race condition fix? | Ranges per server + atomic in-memory counter |
| Range generator SPOF fix? | Store state in etcd/ZooKeeper (Raft/consensus) |
| Cache failure risk? | Thundering herd on DB |
| Where do analytics go? | Async via Kafka into a data warehouse |
| Storage over 10 years? | ~100 GB |
| QPS? | 7 avg, 14 peak for 1M users |
| Servers? | ≥2 for availability; ~1.5 cores needed at peak |

---

## 16. Final Revision Cheat Sheet

| Topic | One-line memory |
|---|---|
| Two jobs | Shorten + track (analytics drives design) |
| 301 / 302 | Cached, less load, no analytics / not cached, every click tracked |
| Extra hop | Our redirect adds latency to every click; keep it tiny |
| No login to open | Creating may need login; opening never |
| Percentiles | P50/P95/P99, not averages; say regional vs global |
| Users split | 20% producers, 80% consumers, 50% DAU, 1 action/day |
| QPS | 2 write + 5 read = 7 avg, ×2 = 14 peak |
| Lifetime links | 0.1M × 3600 = 360M (10 years) |
| Time budget | 1 s / 14 ≈ 70 ms per request per thread |
| Over budget | Queue grows forever, never recovers on its own |
| API layer | Light: accept, check, pass on, reply; heavy work → workers |
| Read-heavy | 4:1 → cache, replicas, CDN |
| Base62 | A–Z, a–z, 0–9 = 62 characters |
| Key length | 62ⁿ ≥ 360M → n = 5 (916M); real services ~7–8 |
| Hash | Too long; truncation → collisions |
| Random | DB check per link + random I/O |
| Counter | No collisions, no check, sequential writes ✅ |
| DB choice | SQL main table, Redis counter/cache, wide-column at huge scale |
| Storage | ~300 B × 360M ≈ 100 GB |
| DB cost | Cores + RAM + storage; ~$600/month with backups; data transfer is hidden cost |
| Complexity | Stay in O(1), O(log n), O(n) |
| Table scan | O(N) |
| B-tree index | O(log N); hash index O(1) |
| Random I/O | Mother of all evils; arrange data the way you read it |
| Clustered index | Decides physical order; usually the PK; one per table |
| Page | Header, items →, free space, ← tuples, special |
| Page split | Insert in middle of full page; avoid by appending in order |
| NoSQL key | Partition key (where) + sort key (order) |
| UUID | v4 random ❌ for clustered key; v7 time-ordered ✅ |
| Composite index | Equality column first, range column second |
| Index every column | Faster reads, slower writes, more storage |
| Change clustered index | Rebuild whole table; get schema right early |
| Approach 1 | Shared counter → race condition, DB SPOF, locks hurt P95 |
| Approach 2 | Even/odd → no race, doesn't scale |
| Approach 3 | Redis INCR → atomic & fast, data loss on reboot |
| Approach 4 | Ranges → fast & scalable; allocator SPOF, lost ranges |
| Approach 5 | Cache → ~50% hit; thundering herd if Redis dies |
| Cores | QPS × service time × 1.5 ≈ 1–2 cores; run ≥ 2 servers |
| DB replicas | 4 × 5,000 = 20,000 QPS |
| Thread safety | Atomic counter in memory (much cheaper than DB lock) |
| etcd | Kubernetes cluster state, uses Raft consensus |
| Consensus (nikah) | Commit only when a majority agrees and it's recorded; otherwise do nothing |
| Analytics | Async Kafka → workers → data warehouse |
| Rate limiting | Token bucket at gateway; 429 response |
| Golden rule | **Every choice is a trade-off; tie it to requirements** |

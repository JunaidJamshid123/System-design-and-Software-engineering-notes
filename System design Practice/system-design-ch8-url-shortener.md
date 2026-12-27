# Design a URL Shortener

### A complete guide to Chapter 8 of *System Design Interview*: requirements, estimation, API, 301 vs 302 redirects, hash + collision resolution vs base62, the shortening and redirecting flows, caching, scaling, analytics and interview questions

> **What this covers:** how a service like TinyURL works end to end. You'll see the clarifying questions, the capacity estimate (with a correction to a well-known slip in the book's storage math), the two REST endpoints, why the choice between **301 and 302** matters, how to size the short code (**7 base62 characters**), the two ways to make codes (**hash + collision resolution** and **base62 conversion of a unique ID**), the full shortening and redirecting flows, caching, database design, scaling, analytics, custom aliases, abuse protection and a mock interview.
>
> **Verified examples:** every number in this guide was produced by code that was actually run:
> - base62 conversions (including the book's `11157 → 2TX` and `2009215674938 → zn9edcu`)
> - a 1.5-million-URL collision simulation, with and without a Bloom filter
> - a working Java URL shortener tested with `curl` (real 301/302 headers, idempotency, 5,000 concurrent creates)
> - an LRU cache simulation on skewed (Zipf) traffic
> - custom-alias races on a real Redis server
> - an SQLite index-size comparison

---

## Table of contents

| Part | Topic |
| --- | --- |
| 0 | What a URL shortener does |
| 1 | Step 1: Understand the problem and establish design scope |
| 2 | Step 2: High-level design (API, redirects, the core idea) |
| 3 | Step 3a: Data model and short-code length |
| 4 | Step 3b: Hash + collision resolution |
| 5 | Step 3c: Base62 conversion |
| 6 | Step 3d: The URL shortening flow |
| 7 | Step 3e: The URL redirecting flow and caching |
| 8 | A working implementation (tested) |
| 9 | Step 4: Wrap-up topics (rate limiting, scaling, analytics, availability) |
| 10 | Beyond the book: custom aliases, expiry, abuse, multi-region |
| 11 | The complete architecture |
| 12 | Mock interview walkthrough |
| 13 | Interview questions and answers |
| 14 | Cheat sheet |

---

# 0. What a URL Shortener Does

A URL shortener takes a long, unwieldy link and gives back a short alias. When anyone opens the alias, the service sends their browser on to the original page.

```
Long:   https://www.systeminterview.com/q=chatsystem&c=loggedin&v=v3&l=long
Short:  https://tinyurl.com/y7keocwj
```

```mermaid
flowchart LR
    U["User"] -->|"1. long URL"| S["URL shortener"]
    S -->|"2. short URL"| U
    U -->|"3. shares short URL"| F["Friends, tweets,<br/>SMS, print"]
    F -->|"4. click short URL"| S
    S -->|"5. redirect"| T["Original website"]
```

### Why people use them

| Use | Example |
| --- | --- |
| Character limits | SMS, social posts |
| Readability and print | QR codes, posters, slide decks |
| Click tracking | Marketing campaigns (who clicked, when, from where) |
| Changeable destinations | Point a printed link to a new page later (if the product allows updates) |
| Branding | `amzn.to`, `youtu.be`, `t.co` |

### Why it's a classic interview question

It looks tiny (a key-value lookup), but it touches almost every topic in the book:

```mermaid
mindmap
  root((URL shortener))
    Estimation
      Writes and reads per second
      Storage for 10 years
    API design
      POST to shorten
      GET to redirect
    HTTP
      301 vs 302
    Encoding
      base62
      Hash collisions
      Bloom filters
    Unique IDs
      Chapter 7
    Caching
      Read-heavy
      Hot links
    Databases
      Indexes
      Sharding
      Replication
    Wrap-up
      Rate limiting
      Analytics
      Abuse
```

### Key takeaways

- Two operations: **shorten** (long → short) and **redirect** (short → long).
- The system is read-heavy and the data is a simple mapping.
- The interesting parts are code generation, redirect semantics, caching and scale.

---

# 1. Step 1: Understand the Problem and Establish Design Scope

## 1.1 Clarifying conversation

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer
    C->>I: Can you give an example of how it works?
    I-->>C: A long URL gets a short alias. Clicking the alias redirects to the original.
    C->>I: What is the traffic volume?
    I-->>C: 100 million URLs generated per day.
    C->>I: How long should the short URL be?
    I-->>C: As short as possible.
    C->>I: Which characters are allowed?
    I-->>C: Digits 0-9 and letters a-z, A-Z.
    C->>I: Can short URLs be deleted or updated?
    I-->>C: No, assume they are permanent, for simplicity.
```

## 1.2 Use cases

| Use case | Description |
| --- | --- |
| **URL shortening** | Given a long URL, return a much shorter one |
| **URL redirecting** | Given a short URL, redirect to the original long URL |
| **Non-functional** | High availability, scalability and fault tolerance |

### Extra questions worth asking

| Question | Why it changes the design |
| --- | --- |
| Same long URL twice: same or new short URL? | Decides whether we need a lookup by long URL (the book says reuse) |
| Custom aliases (`/black-friday`)? | Needs a separate namespace and race-free claiming |
| Do links expire? | TTL, cleanup jobs, reuse of codes |
| Is click analytics required? | Pushes us toward 302 redirects and an event pipeline |
| Must codes be unguessable? | Sequential codes are easy to enumerate |
| Single region or global? | Latency, replication, ID generation per region |

## 1.3 Back-of-the-envelope estimation

| Quantity | Calculation | Result |
| --- | --- | --- |
| Writes per second | 100 million ÷ 86,400 s | **≈ 1,160/s** |
| Reads per second (10:1 read:write) | 1,160 × 10 | **≈ 11,600/s** |
| Records over 10 years | 100 million × 365 × 10 | **365 billion** |
| Average long URL | assumption | 100 bytes |
| Storage over 10 years | 365 billion × 100 bytes | **36.5 TB** |

> **A note on the storage figure.** The book writes "365 billion × 100 bytes × 10 years = 365 TB", but the 10 years is already inside the 365 billion records, so it's counted twice. The raw URL data is **36.5 TB**. Indexes, other columns and 3× replication can multiply the real disk footprint several times, so "a few hundred TB of provisioned storage" is still a fair planning number. Say this out loud in an interview: it shows you check your math.

### Supporting numbers (our own assumptions)

| Quantity | Calculation | Result |
| --- | --- | --- |
| Peak writes (2× average) | 1,160 × 2 | ≈ 2,300/s |
| Redirects per day | 11,600 × 86,400 | ≈ 1 billion |
| Row size | id 8 + code 7 + URL 100 + hash 8 + timestamp 8 | ≈ 131 bytes |
| Cache for hot links | 20 million entries × ~150 B | ≈ 3 GB (one Redis node) |
| Write bandwidth | 1,160 × ~200 B | ≈ 230 KB/s |
| Read bandwidth | 11,600 × ~500 B response | ≈ 5.8 MB/s |

```mermaid
flowchart LR
    W["100M URLs/day"] --> WS["≈1,160 writes/s"]
    WS -->|"× 10 reads per write"| RS["≈11,600 reads/s"]
    W -->|"× 365 × 10"| REC["365 billion rows"]
    REC -->|"× 100 B"| ST["36.5 TB raw URL data"]
    REC --> LEN["needs 62^n ≥ 365B<br/>→ 7 characters"]
```

### Key takeaways

- ~1,160 writes/s, ~11,600 reads/s, 365 billion URLs in 10 years.
- Raw storage is 36.5 TB (the book's 365 TB double-counts the years).
- The system is read-heavy, so caching matters most.

---

# 2. Step 2: High-Level Design

## 2.1 API endpoints

Two REST endpoints are enough.

| Purpose | Method and path | Request | Response |
| --- | --- | --- | --- |
| Shorten | `POST /api/v1/data/shorten` | `{"longUrl": "https://..."}` | the short URL |
| Redirect | `GET /api/v1/{shortUrl}` (in practice `GET /{shortUrl}`) | — | an HTTP redirect to the long URL |

```http
POST /api/v1/data/shorten HTTP/1.1
Content-Type: application/json

{"longUrl": "https://en.wikipedia.org/wiki/Systems_design"}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{"shortUrl": "https://tinyurl.com/zn9edcu"}
```

A production API typically adds authentication (API keys), an optional custom alias, an optional expiry date, and error codes: `400` invalid URL, `409` alias taken, `429` rate limited.

## 2.2 URL redirecting

When the server receives a short URL, it looks up the long URL and answers with a **redirect status code** and a `Location` header. The browser then follows that header.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as tinyurl server
    participant T as Original site
    B->>S: GET /zn9edcu
    S->>S: look up long URL
    S-->>B: 301 or 302, Location = long URL
    B->>T: GET the long URL
    T-->>B: 200 OK page content
```

Real headers from our implementation (section 8):

```
$ curl -i localhost:8082/1000000          # server running in 301 mode
HTTP/1.1 301 Moved Permanently
Location: https://en.wikipedia.org/wiki/Systems_design
Cache-control: public, max-age=86400

$ curl -i localhost:8081/1000000          # server running in 302 mode
HTTP/1.1 302 Temporary Redirect
Location: https://en.wikipedia.org/wiki/Systems_design
Cache-control: private, no-store
```

(The JDK's built-in server labels 302 "Temporary Redirect"; the standard reason phrase is "Found". Browsers only look at the number.)

## 2.3 301 vs 302

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Shortener
    participant T as Target
    Note over B,T: 301 Moved Permanently
    B->>S: first click
    S-->>B: 301, Location = long URL
    B->>T: follow
    B->>B: later clicks, redirect served from browser cache
    B->>T: goes straight to the target, shortener never sees it
    Note over B,T: 302 Found (temporary)
    B->>S: every click
    S-->>B: 302, Location = long URL
    B->>T: follow
```

| | **301 Moved Permanently** | **302 Found (temporary)** |
| --- | --- | --- |
| Meaning | The URL has moved for good | The URL is temporarily elsewhere |
| Browser behavior | Caches the redirect; later clicks skip the shortener | Asks the shortener every time |
| Server load | **Lower** | Higher |
| Analytics (click counts, referrers, geography) | Only the first click is seen | **Every click is seen** |
| Changing the destination later | Hard: browsers keep the old answer | Easy |
| Pick it when | Reducing load is the priority | Analytics matter |

> **Related codes:** **307** and **308** behave like 302 and 301 but guarantee the HTTP method is not changed (a POST stays a POST). Shorteners handle GETs, so 301/302 are the usual choice. Many commercial shorteners use 301 with short cache lifetimes, or 302, because analytics is their business.

## 2.4 The core idea: a hash table

Conceptually the whole service is one map from short URL to long URL:

```
longURL = hashTable.get(shortURL)       → redirect
hashTable.put(shortURL, longURL)        ← shorten
```

```mermaid
flowchart LR
    L["https://en.wikipedia.org/wiki/Systems_design"] -->|"function fx"| H["zn9edcu"]
    H -->|"stored mapping"| L2["back to the long URL"]
```

The function `fx` that turns a long URL into the short value must satisfy:

| Requirement | Meaning |
| --- | --- |
| Each long URL maps to **one** hash value | Deterministic per URL |
| Each hash value maps **back** to its long URL | No two long URLs may share a code |

The deep dive (Parts 3–7) is about making `fx` work at 365 billion URLs.

### Key takeaways

- Two endpoints: POST to shorten, GET to redirect.
- 301 lowers load (browsers cache it); 302 enables analytics (every click comes back).
- At its core the service is a key-value lookup; the hard parts are generating keys and serving lookups at scale.

---

# 3. Step 3a: Data Model and Short-Code Length

## 3.1 From hash table to database

An in-memory hash table can't hold 365 billion rows, and it disappears when the server restarts. Store the mapping in a **database**; the book's simplified table has three columns:

```mermaid
erDiagram
    URL {
        BIGINT id PK "unique ID"
        VARCHAR shortURL "7 characters, unique"
        VARCHAR longURL "original URL"
    }
```

A more realistic schema:

```sql
CREATE TABLE url (
    id          BIGINT       PRIMARY KEY,         -- from the unique ID generator
    short_url   VARCHAR(11)  NOT NULL UNIQUE,     -- the code, e.g. zn9edcu
    long_url    VARCHAR(2048) NOT NULL,
    long_hash   BINARY(8)    NOT NULL,            -- first 8 bytes of SHA-256(long_url)
    created_at  TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    expires_at  TIMESTAMP    NULL,
    owner_id    BIGINT       NULL
);
CREATE INDEX ix_url_long_hash ON url (long_hash);   -- "was this long URL shortened before?"
```

### Why index a hash of the long URL instead of the URL itself?

Long URLs can be up to ~2 KB. Indexing them directly makes a huge index. We inserted **500,000 URLs** (116 characters on average) into SQLite and compared:

| Index | Index size | 50,000 lookups |
| --- | --- | --- |
| On `long_url` (full text) | **75.0 MB** | 0.25 s |
| On `long_hash` (8 bytes), then compare `long_url` | **11.1 MB** | 0.24 s |

The hash index was **6.8× smaller** and just as fast. The query checks both columns so that an 8-byte hash collision can never return the wrong row:

```sql
SELECT short_url FROM url WHERE long_hash = ? AND long_url = ?;
```

## 3.2 How long must the short code be?

Allowed characters: `0-9`, `a-z`, `A-Z` → **10 + 26 + 26 = 62** characters. Find the smallest *n* with **62ⁿ ≥ 365 billion**.

| n | 62ⁿ | Enough for 365 billion? |
| --- | --- | --- |
| 1 | 62 | |
| 2 | 3,844 | |
| 3 | 238,328 | |
| 4 | 14,776,336 | |
| 5 | 916,132,832 | |
| 6 | 56,800,235,584 (~56.8 billion) | ✗ |
| **7** | **3,521,614,606,208 (~3.5 trillion)** | **✓** |
| 8 | 218,340,105,584,896 (~218 trillion) | ✓ |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb, #dc2626"
---
xychart-beta
    title "Capacity of an n-character base62 code (log10 of 62^n)"
    x-axis ["n=4", "n=5", "n=6", "n=7", "n=8"]
    y-axis "log10(number of codes)" 6 --> 15
    bar [7.17, 8.96, 10.75, 12.55, 14.34]
    line [11.56, 11.56, 11.56, 11.56, 11.56]
```

*Blue bars: log₁₀ of the number of codes. Red line: log₁₀(365 billion) = 11.56. Seven characters is the first bar above the line.*

So the short code is **7 characters**. At 10 years of data, only **10.4%** of the 3.5 trillion codes are used.

### Key takeaways

- Store the mapping in a database, not memory; index a short hash of the long URL.
- 62 characters, 365 billion URLs → **7 characters** (62⁷ ≈ 3.5 trillion).

---

# 4. Step 3b: Hash + Collision Resolution

## 4.1 Use a standard hash function?

Hash the long URL with CRC32, MD5 or SHA-1. Our results for `https://en.wikipedia.org/wiki/Systems_design`:

| Hash function | Output (hex) | Length |
| --- | --- | --- |
| CRC32 | `5cb54054` | 8 characters |
| MD5 | `5a62509a84df9ee03fe1230b9df8b84e` | 32 characters |
| SHA-1 | `0eeae7916c06853901d9ccbefbfcaf4de57ed85b` | 40 characters |

Even the shortest (CRC32) is longer than 7 characters. So **take only the first 7 characters**, which means different URLs can end up with the same code (**collisions**).

## 4.2 Resolving collisions

If the 7-character code is already taken by a *different* long URL, append a predefined string to the long URL and hash again. Repeat until the code is free.

```mermaid
flowchart TD
    IN["longURL"] --> H["hash function"]
    H --> SH["shortURL = first 7 characters"]
    SH --> EX{"shortURL exists in DB?"}
    EX -->|"no"| SAVE["save shortURL to DB"]
    EX -->|"yes, collision"| AP["longURL + predefined string"]
    AP --> H
```

The catch: **every attempt queries the database** to check whether the code exists. That's expensive at 1,160 writes per second.

## 4.3 Bloom filters cut the database checks

A **Bloom filter** is a compact bit array that answers "definitely not present" or "maybe present" (covered in Chapter 6). If it says *not present*, skip the database query entirely.

```mermaid
flowchart TD
    C["candidate code"] --> BF{"Bloom filter:<br/>might it exist?"}
    BF -->|"definitely not"| FREE["code is free: insert"]
    BF -->|"maybe"| DB{"check database"}
    DB -->|"not there (false positive)"| FREE
    DB -->|"exists"| RETRY["collision: rehash"]
```

## 4.4 Experiment: how many collisions, and how much does the Bloom filter help?

To keep it fast, we shrank the code to **4 characters** (62⁴ ≈ 14.8 million codes) and inserted **1.5 million URLs**. That's 10.2% full, the same fill level the 7-character space reaches after 10 years.

| Method | Collisions | Worst retries for one URL |
| --- | --- | --- |
| Hash to base62, then **take the first 4 characters** | **69.0%** of inserts | 30 |
| Hash, then **reduce modulo 62⁴** (uniform) | **5.5%** of inserts | 5 |

### Pitfall: don't take a prefix of a base62 number

MD5 is 128 bits, which is about 21.5 base62 digits, so the **leading digit can only be 0–7** (the number is never big enough for a higher digit). Taking the first characters keeps that skew: most codes crowd into a small part of the space, and collisions jump **about 13×**. Instead, reduce the hash with `hash mod 62⁷` and then encode it. Taking the first 7 **hex** characters, as the book describes, gives only 16⁷ ≈ 268 million values, which is far too few for 365 billion URLs.

### Bloom filter effect (uniform version)

| | Database existence checks |
| --- | --- |
| Without a Bloom filter | 1,581,910 |
| With a Bloom filter (10 bits per entry, 1.9 MB, 7 hash functions) | **83,964 (5.3%)** |
| Bloom false positives (needless DB checks) | 2,054 |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Database checks for 1.5M inserts (thousands)"
    x-axis ["No Bloom filter", "With Bloom filter"]
    y-axis "thousands of DB checks" 0 --> 1700
    bar [1582, 84]
```

## 4.5 Collisions at full scale (7 characters)

Using the birthday approximation (expected colliding pairs ≈ N² ÷ 2M, with M = 62⁷):

| URLs stored | Expected colliding pairs | Chance a *new* code collides |
| --- | --- | --- |
| 1 million | 0.1 | ~0% |
| 100 million (day 1) | **~1,420** | 0.003% |
| 100 billion | — | 2.8% |
| 365 billion (year 10) | — | **10.4%** |

Collisions start on the very first day, and the collision rate keeps climbing as the table fills.

### Key takeaways

- Hash, truncate to 7 characters, and on collision append a string and rehash.
- Every candidate code needs an existence check; a Bloom filter removes ~95% of those queries.
- Truncate with `mod 62⁷`, not by taking a prefix of the base62 or hex string.

---

# 5. Step 3c: Base62 Conversion

## 5.1 The idea

Get a **unique numeric ID** first (Chapter 7), then write that number in **base 62**. Different IDs always give different strings, so **there are no collisions to resolve**.

Digit mapping: `0–9 → '0'–'9'`, `10–35 → 'a'–'z'`, `36–61 → 'A'–'Z'`.

## 5.2 Worked example: 11157 in base 62

Divide by 62 repeatedly and keep the remainders:

```mermaid
flowchart TD
    A["11157 ÷ 62 = 179, remainder 59 → 'X'"] --> B["179 ÷ 62 = 2, remainder 55 → 'T'"]
    B --> C["2 ÷ 62 = 0, remainder 2 → '2'"]
    C --> D["Read remainders from last to first: 2TX"]
```

Check: 2 × 62² + 55 × 62¹ + 59 × 62⁰ = 7,688 + 3,410 + 59 = **11,157** ✓ → short URL `https://tinyurl.com/2TX`.

The book's main example also checks out: ID **2009215674938 → `zn9edcu`** (computed by our code).

## 5.3 Code

```java
public final class Base62 {
    private static final String ALPHABET =
        "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";

    public static String encode(long n) {
        if (n < 0) throw new IllegalArgumentException("negative id");
        if (n == 0) return "0";
        StringBuilder sb = new StringBuilder();
        while (n > 0) {
            sb.append(ALPHABET.charAt((int) (n % 62)));   // remainder = next digit (from the right)
            n /= 62;
        }
        return sb.reverse().toString();
    }

    public static long decode(String s) {
        long n = 0;
        for (char c : s.toCharArray()) {
            int digit = ALPHABET.indexOf(c);
            if (digit < 0) throw new IllegalArgumentException("invalid character: " + c);
            n = n * 62 + digit;
        }
        return n;
    }
}
```

| ID | Base62 | Length |
| --- | --- | --- |
| 11157 | `2TX` | 3 |
| 56,800,235,584 (62⁶) | `1000000` | 7 |
| 2,009,215,674,938 | `zn9edcu` | 7 |
| 3,521,614,606,207 (62⁷ − 1) | `ZZZZZZZ` | 7 |
| 2,136,767,853,352,128,512 (a Chapter 7 Snowflake ID) | `2xQq0jMbH0c` | **11** |

## 5.4 Which ID generator?

The length of the code depends on how big the IDs are:

```mermaid
flowchart LR
    SF["Snowflake 64-bit IDs<br/>≈ 2 × 10^18"] --> L11["11-character codes"]
    CT["Counter / ticket ranges<br/>starting at 62^6"] --> L7["7-character codes<br/>for ~95 years at 36.5B/year"]
```

- **Snowflake IDs** (Chapter 7) are unique without coordination but produce **11-character** codes, which breaks "as short as possible".
- A **counter** with range allocation (a ticket server handing out blocks of 1,000, or Redis `INCRBY`) keeps codes at **7 characters**. Starting the counter at 62⁶ = 56,800,235,584 makes every code exactly 7 characters (`1000000` onwards). At 36.5 billion URLs per year, the 7-character space lasts about **95 years**.

```mermaid
sequenceDiagram
    participant A as Shortener instance A
    participant B as Shortener instance B
    participant R as Counter store (Redis or DB)
    A->>R: INCRBY url-id 1000
    R-->>A: 1000, so A owns IDs 1 to 1000
    B->>R: INCRBY url-id 1000
    R-->>B: 2000, so B owns IDs 1001 to 2000
    Note over A,B: each instance hands out IDs from memory, one counter call per 1,000 URLs
```

(We checked this on a real Redis server: two `INCRBY 1000` calls returned 1000 and 2000.)

## 5.5 The security problem: codes are guessable

Sequential IDs make sequential codes: `1000000`, `1000001`, `1000002`... Anyone can walk the whole space and find private links (shared documents, password-reset pages, unlisted videos).

**Fix: scramble the ID with a reversible permutation before encoding.** A small **Feistel network** (a building block from block ciphers) with a secret key shuffles the 42-bit ID space. We use "cycle walking": if a result lands outside 0..62⁷−1, apply the permutation again until it lands inside, so codes stay 7 characters.

```python
def scramble(i):
    x = feistel_permute_42bit(i, key)     # 4 rounds, keyed hash as the round function
    while x >= 62**7:                     # ~20% of 2^42 is outside 62^7: walk again
        x = feistel_permute_42bit(x, key)
    return x
```

Measured:

| ID | Plain base62 | Scrambled base62 | Unscrambled back |
| --- | --- | --- | --- |
| 1000001 | `0004c93` | `A0RV0Hg` | 1000001 ✓ |
| 1000002 | `0004c94` | `npcCo0R` | 1000002 ✓ |
| 1000003 | `0004c95` | `M08Knv3` | 1000003 ✓ |
| 1000004 | `0004c96` | `Oi2kXz8` | 1000004 ✓ |

200,000 random IDs round-tripped correctly, so it's a true one-to-one mapping and still collision-free.

> **Don't use a simple multiply-and-add** (`(id × P + X) mod 62⁷`). We tried it: consecutive IDs still gave codes like `IVGK5C0`, `IXpFJDD`, `IZ8BnFg`, which are visibly sequential. A keyed Feistel permutation is needed.

Note that scrambling only hides the order; 7 characters can still be brute-forced. Truly private links also need longer random codes or authentication.

## 5.6 Comparing the two approaches

| | **Hash + collision resolution** | **Base62 conversion** |
| --- | --- | --- |
| Code length | Fixed (7) | Grows with the ID (fixed if the counter starts at 62⁶) |
| Needs a unique ID generator? | No | **Yes** |
| Collisions | **Possible**; must be checked and resolved | **Impossible** (unique ID → unique code) |
| Database checks per write | One or more (Bloom filter helps) | None for uniqueness |
| Predictable next code? | No | **Yes** if IDs are sequential (scramble to fix) |
| Same long URL → same code automatically? | Yes (deterministic hash) | No: needs a lookup by long URL |

```mermaid
quadrantChart
    title Short code strategies
    x-axis "Low write cost" --> "High write cost"
    y-axis "Predictable codes" --> "Unpredictable codes"
    quadrant-1 "Safe but costly"
    quadrant-2 "Best of both"
    quadrant-3 "Cheap but guessable"
    quadrant-4 "Avoid"
    "Hash + collision check": [0.82, 0.72]
    "Hash + Bloom filter": [0.5, 0.62]
    "Base62 of counter": [0.18, 0.15]
    "Base62 of scrambled counter": [0.22, 0.88]
    "Random code + retry": [0.68, 0.93]
```

The book picks **base62 conversion** for the design.

### Key takeaways

- Base62 of a unique ID is collision-free and needs no existence check.
- Use a counter with range allocation to keep codes at 7 characters; Snowflake IDs would give 11.
- Sequential codes are guessable; scramble IDs with a keyed permutation if that matters.

---

# 6. Step 3d: The URL Shortening Flow

```mermaid
flowchart TD
    A["1. Input: longURL"] --> B{"2. Is longURL in the DB?"}
    B -->|"yes"| C["3. Return the existing shortURL"]
    B -->|"no"| D["4. Generate a new unique ID"]
    D --> E["5. Convert the ID to shortURL with base62"]
    E --> F["6. Save id, shortURL, longURL in the DB"]
    F --> G["Return shortURL"]
```

### Worked example (from the book, verified)

| Step | Value |
| --- | --- |
| Input long URL | `https://en.wikipedia.org/wiki/Systems_design` |
| ID from the unique ID generator | `2009215674938` |
| Base62 | `zn9edcu` |
| Saved row | id `2009215674938`, shortURL `zn9edcu`, longURL `https://en.wikipedia.org/wiki/Systems_design` |

```mermaid
sequenceDiagram
    participant C as Client
    participant W as Web server
    participant DB as Database
    participant G as ID generator
    C->>W: POST /api/v1/data/shorten with longUrl
    W->>DB: find by long_hash and long_url
    alt already shortened
        DB-->>W: zn9edcu
    else new URL
        DB-->>W: not found
        W->>G: next ID
        G-->>W: 2009215674938
        W->>W: base62 gives zn9edcu
        W->>DB: INSERT id, zn9edcu, longUrl
    end
    W-->>C: 201, shortUrl = https://tinyurl.com/zn9edcu
```

### Concurrency detail: two requests for the same new long URL

If two requests for the same new URL arrive together, both may see "not found" and create two codes. Options:

| Fix | How |
| --- | --- |
| Unique constraint on `(long_hash, long_url)` | The second insert fails; re-read and return the winner's code |
| Atomic "get or create" | `computeIfAbsent` in memory, `INSERT ... ON CONFLICT DO NOTHING` in SQL |
| Accept duplicates | Two codes for one URL is harmless if the product allows it |

Our implementation (section 8) handled **200 concurrent requests for the same long URL → exactly 1 short URL**.

---

# 7. Step 3e: The URL Redirecting Flow and Caching

## 7.1 Flow

There are far more reads than writes, so the `<shortURL, longURL>` mapping is cached.

```mermaid
flowchart LR
    U["User clicks<br/>tinyurl.com/zn9edcu"] --> LB["Load balancer"]
    LB --> WS["Web servers"]
    WS -->|"1. look up"| CA[("Cache")]
    CA -->|"miss"| DB[("Database")]
    DB -->|"fill cache"| CA
    WS -->|"301/302 with Location"| U
```

```mermaid
sequenceDiagram
    participant U as User
    participant LB as Load balancer
    participant W as Web server
    participant C as Cache
    participant D as Database
    U->>LB: GET /zn9edcu
    LB->>W: forward
    W->>C: get zn9edcu
    alt cache hit
        C-->>W: long URL
    else cache miss
        C-->>W: nothing
        W->>D: SELECT long_url WHERE short_url = zn9edcu
        alt found
            D-->>W: long URL
            W->>C: set zn9edcu with a TTL
        else not found
            D-->>W: no row
            W-->>U: 404, invalid short URL
        end
    end
    W-->>U: 302, Location = long URL
```

Steps, in short:
1. The user clicks a short link.
2. The load balancer forwards the request to a web server.
3. If the code is in the cache, return the long URL right away.
4. Otherwise read it from the database. If it's not there either, the user probably entered an invalid short URL.
5. Return the long URL as a redirect.

## 7.2 How well does caching work?

Link popularity is very uneven: a few links go viral, and most are clicked a handful of times. We simulated **2 million clicks over 1 million links** following a Zipf distribution (a common model for popularity):

- The **top 1% of links received 68.3% of clicks**; the top 20% received 92.9%.

```mermaid
pie title Share of clicks
    "Top 1% of links" : 68.3
    "Next 19% of links" : 24.6
    "Remaining 80% of links" : 7.1
```

| LRU cache size (share of all links) | Hit rate |
| --- | --- |
| 0.1% (1,000 entries) | 40.3% |
| 1% (10,000) | 58.4% |
| 5% (50,000) | 71.4% |
| 10% (100,000) | 76.8% |
| 20% (200,000) | 81.3% |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "LRU cache hit rate vs cache size (Zipf traffic)"
    x-axis ["0.1%", "1%", "5%", "10%", "20%"]
    y-axis "hit rate (%)" 0 --> 100
    line [40.3, 58.4, 71.4, 76.8, 81.3]
```

A cache holding 1% of links already absorbs more than half of all reads. Real traffic (where new links are hottest) usually does even better.

### Caching details worth mentioning

| Topic | Choice |
| --- | --- |
| Pattern | Cache-aside: read from the cache, on a miss read the DB and fill the cache |
| Eviction | LRU (or LFU) |
| TTL | Hours to days (mappings never change in this design, so staleness isn't a risk) |
| Negative caching | Cache "not found" briefly so repeated invalid codes don't hit the DB |
| Store | Redis or Memcached cluster; a local in-process cache in each web server for the hottest links |
| Edge | With 301 or `Cache-Control`, browsers and CDNs absorb repeat clicks |

### Key takeaways

- Redirect = cache lookup → DB on miss → 404 if missing → redirect.
- Click popularity is very skewed, so a small cache serves most traffic.
- Cache-aside with LRU and long TTLs fits well, because mappings never change.

---

# 8. A Working Implementation (Tested)

A complete, dependency-free Java service (`java UrlShortener.java`), using the JDK's built-in HTTP server. It includes base62 codes from a counter starting at 62⁶, idempotent shortening, an LRU cache, URL validation, configurable 301/302 and a stats endpoint.

```java
import com.sun.net.httpserver.*;
import java.io.*;
import java.net.*;
import java.nio.charset.StandardCharsets;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import java.util.regex.*;

public class UrlShortener {
    static final String ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
    static String toBase62(long n) {
        if (n == 0) return "0";
        StringBuilder sb = new StringBuilder();
        while (n > 0) { sb.append(ALPHABET.charAt((int) (n % 62))); n /= 62; }
        return sb.reverse().toString();
    }

    // "Database": rows by short code, plus an index by long URL
    record UrlRow(long id, String shortUrl, String longUrl) {}
    static final ConcurrentHashMap<String, UrlRow> byShort = new ConcurrentHashMap<>();
    static final ConcurrentHashMap<String, UrlRow> byLong = new ConcurrentHashMap<>();
    static final AtomicLong dbReads = new AtomicLong();

    // ID generator: counter starting at 62^6, so every code is 7 characters
    static final AtomicLong nextId = new AtomicLong(56_800_235_584L);

    // LRU cache in front of the database
    static final int CACHE_SIZE = 10_000;
    static final Map<String, String> cache = Collections.synchronizedMap(new LinkedHashMap<>(16, 0.75f, true) {
        protected boolean removeEldestEntry(Map.Entry<String, String> e) { return size() > CACHE_SIZE; }
    });
    static final AtomicLong cacheHits = new AtomicLong(), cacheMisses = new AtomicLong();

    static final int REDIRECT_STATUS = Integer.getInteger("redirect", 302);   // 301 or 302
    static final Pattern CODE = Pattern.compile("^/([0-9a-zA-Z]{1,11})$");
    static final Pattern LONG_URL_JSON = Pattern.compile("\"longUrl\"\\s*:\\s*\"([^\"]+)\"");

    static String shorten(String longUrl) {
        UrlRow existing = byLong.get(longUrl);                  // already shortened?
        if (existing != null) return existing.shortUrl();
        return byLong.computeIfAbsent(longUrl, u -> {           // atomic per long URL
            long id = nextId.getAndIncrement();                 // new unique ID
            String code = toBase62(id);                         // base62
            UrlRow row = new UrlRow(id, code, u);
            byShort.put(code, row);                             // save
            return row;
        }).shortUrl();
    }

    static Optional<String> resolve(String code) {
        String hit = cache.get(code);
        if (hit != null) { cacheHits.incrementAndGet(); return Optional.of(hit); }
        cacheMisses.incrementAndGet();
        dbReads.incrementAndGet();
        UrlRow row = byShort.get(code);
        if (row == null) return Optional.empty();
        cache.put(code, row.longUrl());
        return Optional.of(row.longUrl());
    }

    static boolean validLongUrl(String s) {
        try {
            URI u = new URI(s);
            return ("http".equals(u.getScheme()) || "https".equals(u.getScheme()))
                    && u.getHost() != null && s.length() <= 2048;
        } catch (URISyntaxException e) { return false; }
    }

    static void send(HttpExchange ex, int status, String body) throws IOException {
        byte[] b = body.getBytes(StandardCharsets.UTF_8);
        ex.getResponseHeaders().set("Content-Type", "application/json");
        ex.sendResponseHeaders(status, b.length == 0 ? -1 : b.length);
        if (b.length > 0) try (OutputStream os = ex.getResponseBody()) { os.write(b); }
        ex.close();
    }

    public static void main(String[] args) throws Exception {
        int port = Integer.getInteger("port", 8080);
        String base = "http://localhost:" + port + "/";
        HttpServer server = HttpServer.create(new InetSocketAddress(port), 0);

        server.createContext("/api/v1/data/shorten", ex -> {
            if (!"POST".equals(ex.getRequestMethod())) { send(ex, 405, "{\"error\":\"POST only\"}"); return; }
            String body = new String(ex.getRequestBody().readAllBytes(), StandardCharsets.UTF_8);
            Matcher m = LONG_URL_JSON.matcher(body);
            if (!m.find() || !validLongUrl(m.group(1))) { send(ex, 400, "{\"error\":\"invalid longUrl\"}"); return; }
            send(ex, 201, "{\"shortUrl\":\"" + base + shorten(m.group(1)) + "\"}");
        });

        server.createContext("/stats", ex -> send(ex, 200, String.format(
            "{\"urls\":%d,\"cacheHits\":%d,\"cacheMisses\":%d,\"dbReads\":%d}",
            byShort.size(), cacheHits.get(), cacheMisses.get(), dbReads.get())));

        server.createContext("/", ex -> {
            Matcher m = CODE.matcher(ex.getRequestURI().getPath());
            if (!"GET".equals(ex.getRequestMethod()) || !m.matches()) { send(ex, 404, "{\"error\":\"not found\"}"); return; }
            Optional<String> longUrl = resolve(m.group(1));
            if (longUrl.isEmpty()) { send(ex, 404, "{\"error\":\"unknown short URL\"}"); return; }
            ex.getResponseHeaders().set("Location", longUrl.get());
            ex.getResponseHeaders().set("Cache-Control",
                    REDIRECT_STATUS == 301 ? "public, max-age=86400" : "private, no-store");
            ex.sendResponseHeaders(REDIRECT_STATUS, -1);
            ex.close();
        });

        server.setExecutor(Executors.newFixedThreadPool(16));
        server.start();
        System.out.println("URL shortener on " + base + " redirect=" + REDIRECT_STATUS);
    }
}
```

### Test session (real output)

```
$ java -Dport=8081 UrlShortener.java &
$ curl -i -X POST localhost:8081/api/v1/data/shorten \
       -d '{"longUrl":"https://en.wikipedia.org/wiki/Systems_design"}'
HTTP/1.1 201 Created
{"shortUrl":"http://localhost:8081/1000000"}

$ curl -X POST localhost:8081/api/v1/data/shorten \
       -d '{"longUrl":"https://en.wikipedia.org/wiki/Systems_design"}'      # same URL again
{"shortUrl":"http://localhost:8081/1000000"}

$ curl -X POST localhost:8081/api/v1/data/shorten -d '{"longUrl":"https://shop.example.com/p/123?utm=x"}'
{"shortUrl":"http://localhost:8081/1000001"}

$ curl -i -X POST localhost:8081/api/v1/data/shorten -d '{"longUrl":"javascript:alert(1)"}'
HTTP/1.1 400 Bad Request

$ curl -i localhost:8081/1000000
HTTP/1.1 302 Temporary Redirect
Location: https://en.wikipedia.org/wiki/Systems_design
Cache-control: private, no-store

$ curl -i localhost:8081/zzzzzzz
HTTP/1.1 404 Not Found
```

| Test | Result |
| --- | --- |
| Same long URL shortened twice | Same code `1000000` (idempotent) |
| `javascript:` URL | Rejected with 400 |
| Unknown code | 404 |
| 200 concurrent requests for one new long URL | **1** distinct short URL |
| 5,000 concurrent requests for different long URLs | **5,000** distinct short URLs |
| 20,000 redirects for one hot link (8 client threads) | 20,000 × 302; cache hits 20,020, DB reads 25 in total |

## 8.1 The same thing in Spring Boot (sketch)

```java
@RestController
public class ShortUrlController {
    private final ShortUrlService service;
    public ShortUrlController(ShortUrlService service) { this.service = service; }

    @PostMapping("/api/v1/data/shorten")
    public ResponseEntity<Map<String, String>> shorten(@Valid @RequestBody ShortenRequest req) {
        String code = service.shorten(req.longUrl());
        return ResponseEntity.status(HttpStatus.CREATED)
                .body(Map.of("shortUrl", "https://sho.rt/" + code));
    }

    @GetMapping("/{code:[0-9a-zA-Z]{1,11}}")
    public ResponseEntity<Void> redirect(@PathVariable String code) {
        return service.resolve(code)
                .map(url -> ResponseEntity.status(HttpStatus.FOUND)          // 302
                        .location(URI.create(url))
                        .cacheControl(CacheControl.noStore())
                        .<Void>build())
                .orElse(ResponseEntity.notFound().build());
    }
}

public record ShortenRequest(@NotBlank @URL(protocol = "https") @Size(max = 2048) String longUrl) { }

@Service
public class ShortUrlService {
    private final UrlRepository repo;
    private final IdRangeAllocator ids;            // hands out IDs from blocks reserved in Redis/DB

    public ShortUrlService(UrlRepository repo, IdRangeAllocator ids) { this.repo = repo; this.ids = ids; }

    @Transactional
    public String shorten(String longUrl) {
        byte[] hash = Hashing.sha256Prefix(longUrl, 8);
        return repo.findByLongHashAndLongUrl(hash, longUrl)
                .map(UrlEntity::getShortUrl)
                .orElseGet(() -> {
                    long id = ids.next();
                    String code = Base62.encode(IdScrambler.scramble(id));
                    repo.save(new UrlEntity(id, code, longUrl, hash));
                    return code;
                });
    }

    @Cacheable(cacheNames = "short-urls", unless = "#result == null")   // Redis via spring-boot-starter-data-redis
    public Optional<String> resolve(String code) {
        return repo.findByShortUrl(code).map(UrlEntity::getLongUrl);
    }
}
```

(`@URL` is Hibernate Validator's URL constraint. `IdRangeAllocator`, `Hashing` and `IdScrambler` are small helpers built on the ideas in sections 3.1, 5.4 and 5.5.)

---

# 9. Step 4: Wrap-Up Topics

## 9.1 Rate limiter

Malicious users could flood the service with shortening requests (filling the database, or bulk-creating spam links). Put a rate limiter (Chapter 4) in front: per IP, per API key, per account.

```mermaid
flowchart LR
    C["Clients"] --> RL{"Rate limiter<br/>e.g. 100 shortens per hour per key"}
    RL -->|"allowed"| API["Shorten API"]
    RL -->|"over the limit"| R429["429 Too Many Requests"]
```

Redirects usually get looser limits than creates, because they're cheap and come from the general public.

## 9.2 Web server scaling

The web tier is **stateless** (all state lives in the cache and the database), so you add or remove servers behind the load balancer freely, with autoscaling based on CPU or requests per second.

## 9.3 Database scaling

| Technique | How it applies |
| --- | --- |
| **Replication** | Reads (redirect cache misses) go to replicas; writes go to the primary |
| **Sharding** | Partition by short code (hash of the code, or a range of IDs) so a redirect touches exactly one shard |
| **NoSQL key-value store** | The access pattern is a pure key lookup, a natural fit for Cassandra or DynamoDB (Chapter 6 concepts) |

```mermaid
flowchart TB
    W["Web servers"] --> R{"Shard router<br/>hash of short code mod N"}
    R --> S1[("Shard 1<br/>primary + replicas")]
    R --> S2[("Shard 2<br/>primary + replicas")]
    R --> S3[("Shard 3<br/>primary + replicas")]
    R --> SN[("Shard N")]
```

Sizing example: 365 billion rows × ~131 bytes ≈ 48 TB of row data. Across **64 shards**, that's ~5.7 billion rows and ~0.75 TB per shard before indexes and replicas, which is comfortable for one database server. Use consistent hashing (Chapter 5) if shards will be added often.

**Sharding catch:** "is this long URL already shortened?" is a lookup by long URL, but the data is sharded by short code. Options: a separate index table sharded by `long_hash`, or drop the "reuse the existing code" requirement.

## 9.4 Analytics

Questions the business wants answered: how many clicks, when, from which country, device and referrer.

```mermaid
flowchart LR
    U["Click"] --> W["Redirect service<br/>(302)"]
    W -->|"redirect immediately"| U
    W -->|"async click event"| K[["Kafka topic: clicks"]]
    K --> SP["Stream processor<br/>(Flink / Kafka Streams)"]
    SP --> AGG[("Aggregates<br/>clicks per link per hour")]
    K --> DL[("Data lake<br/>raw events")]
    AGG --> DASH["Dashboard / API"]
```

- Use **302** (or short-lived 301s) so clicks reach the server.
- **Never slow down the redirect** for analytics: publish the event asynchronously.
- Click event fields: code, timestamp, IP-derived country, user agent, referrer.

## 9.5 Availability, consistency, reliability

| Concern | Approach |
| --- | --- |
| Availability | Multiple web servers, replicated cache and DB, multiple data centers (Chapter 1) |
| Consistency | A new mapping must be readable right after creation: read your own writes from the primary, or write-through to the cache |
| Reliability | Backups, monitoring of redirect error rates and latency, alerting on 404 spikes |
| Graceful degradation | If the DB is down, keep serving cached redirects; queue or reject new shortens |

### Key takeaways

- Rate-limit creates; scale the stateless web tier horizontally.
- Shard by short code; a lookup by long URL needs its own index or a relaxed requirement.
- Analytics: 302 plus asynchronous click events into a stream pipeline.

---

# 10. Beyond the Book: Custom Aliases, Expiry, Abuse, Multi-Region

## 10.1 Custom aliases

Users want `sho.rt/black-friday`. Requirements: validate characters and length, keep a list of reserved words (`api`, `admin`, `login`), and **claim aliases atomically**.

```
SET alias:black-friday "https://shop.example.com/sale/bf" NX    → OK
SET alias:black-friday "https://evil.example.com" NX            → (nil)  already taken
```

On real Redis, **500 concurrent claims of the same alias produced exactly 1 winner**. In SQL the equivalent is a `UNIQUE` constraint; the losing insert gets `409 Conflict`.

Keep custom aliases out of the base62 ID space (for example, require at least 8 characters, or a separate table) so they never clash with generated codes.

## 10.2 Expiry and deletion

| Feature | Design |
| --- | --- |
| `expires_at` column | Redirects check it; expired links return 404 or 410 Gone |
| Cleanup | Background job deletes or archives expired rows in batches |
| Cache | Cache TTL must not be longer than the link's remaining lifetime |
| Code reuse | Usually **don't** reuse codes: old printed links would point to new content |

## 10.3 Abuse and safety

```mermaid
flowchart TD
    IN["New long URL"] --> V{"Valid http/https URL?"}
    V -->|"no"| REJ["400"]
    V -->|"yes"| BL{"On a malware/phishing blocklist?"}
    BL -->|"yes"| REJ2["Reject"]
    BL -->|"no"| LOOP{"Points to our own<br/>shortener domain?"}
    LOOP -->|"yes"| REJ3["Reject: redirect loops"]
    LOOP -->|"no"| OK["Create short URL"]
    OK --> SCAN["Re-scan periodically,<br/>disable bad links later"]
```

Other measures: an interstitial preview page (`sho.rt/abc+` shows the destination), only allowing `http`/`https` (our implementation rejected `javascript:`), and the ability to disable links.

## 10.4 Multi-region

- Redirects are read-only lookups: serve them from every region using replicated data, or even from **edge workers or a CDN**.
- IDs: give each region its own ID ranges (or a region prefix) so regions can create codes without coordinating.
- Writes go to the local region and replicate asynchronously; read-your-own-writes in the creating region.

---

# 11. The Complete Architecture

```mermaid
flowchart TB
    subgraph clients["Clients"]
        BR["Browsers / apps"]
        APIC["API clients"]
    end
    BR --> CDN["CDN / edge<br/>(caches 301s)"]
    CDN --> LB["Load balancer"]
    APIC --> LB
    LB --> RL["Rate limiter"]
    RL --> WS["Stateless web servers<br/>shorten + redirect"]
    WS --> CACHE[("Redis cache<br/>code to long URL")]
    WS --> IDG["ID range allocator<br/>blocks of IDs"]
    WS --> DBR{"Shard router"}
    DBR --> DB1[("DB shard 1<br/>+ replicas")]
    DBR --> DB2[("DB shard 2<br/>+ replicas")]
    DBR --> DBN[("DB shard N<br/>+ replicas")]
    WS -->|"click events"| KF[["Kafka"]]
    KF --> AN["Analytics pipeline"]
    WS --> SAFE["URL safety check<br/>(blocklists)"]
```

| Component | Role |
| --- | --- |
| CDN / edge | Absorbs repeat clicks on cacheable (301) redirects |
| Load balancer | Spreads traffic over web servers |
| Rate limiter | Stops abuse of the create API |
| Web servers | Stateless shorten and redirect logic |
| Redis cache | Serves most redirects from memory |
| ID range allocator | Unique IDs → 7-character base62 codes |
| Sharded DB with replicas | Durable mapping storage, 365 billion rows |
| Kafka + analytics | Click tracking without slowing redirects |
| Safety service | Blocks malicious destinations |

---

# 12. Mock Interview Walkthrough

```mermaid
gantt
    title URL shortener interview, 45 minutes
    dateFormat HH:mm
    axisFormat %H:%M
    section Step 1
    Clarify scope and use cases          : 00:00, 4m
    Estimation - QPS, storage, code length : 00:04, 5m
    section Step 2
    API endpoints                        : 00:09, 3m
    Redirect flow, 301 vs 302            : 00:12, 5m
    Hash table idea and fx requirements  : 00:17, 3m
    section Step 3
    Data model                           : 00:20, 3m
    Hash plus collision vs base62        : 00:23, 8m
    Shortening flow and ID generator     : 00:31, 5m
    Redirect flow with cache             : 00:36, 4m
    section Step 4
    Rate limit, scaling, analytics, HA   : 00:40, 5m
```

### Talking track

| Phase | What to say |
| --- | --- |
| Scope | "Shorten and redirect, 100 million new URLs a day, codes from [0-9a-zA-Z], permanent links." |
| Estimate | "About 1,160 writes/s and 11,600 reads/s; 365 billion URLs in 10 years, about 36.5 TB of raw URL data; 62⁷ ≈ 3.5 trillion, so 7 characters." |
| API | "POST /api/v1/data/shorten returns the short URL; GET /{code} returns a redirect." |
| Redirect | "301 lets browsers cache and cuts load; 302 sends every click to us for analytics. I'd use 302 if analytics matters." |
| Codes | "Hash + collision resolution needs a DB check per attempt (Bloom filter helps). Base62 of a unique ID never collides, so I'll use that, with a counter that hands out ID ranges to keep codes at 7 characters." |
| Security | "Sequential codes are guessable, so I'd scramble IDs with a keyed permutation before encoding." |
| Reads | "Read-heavy and skewed, so cache-aside in Redis with LRU; 404 for unknown codes." |
| Wrap-up | "Rate-limit creates, stateless web tier, shard by short code with replicas, asynchronous click events into Kafka for analytics." |

---

# 13. Interview Questions and Answers

**Q1. What are the core functional requirements of a URL shortener?**
A: Shortening (long URL in, short URL out) and redirecting (short URL in, redirect to the long URL out), plus high availability, scalability and fault tolerance.

**Q2. Estimate the traffic for 100 million new URLs per day.**
A: 100M ÷ 86,400 ≈ 1,160 writes/s. At a 10:1 read ratio, ≈ 11,600 reads/s. Over 10 years, 365 billion records.

**Q3. How much storage over 10 years?**
A: 365 billion × 100 bytes ≈ 36.5 TB of raw URL data (the book's 365 TB counts the 10 years twice). Indexes, other columns and replication multiply the real footprint.

**Q4. How long should the short code be, and why?**
A: With 62 characters, 62⁶ ≈ 56.8 billion is too small and 62⁷ ≈ 3.5 trillion covers 365 billion, so 7 characters.

**Q5. What's the difference between 301 and 302 redirects?**
A: 301 is permanent: browsers cache it, so later clicks bypass the shortener (less load, no analytics). 302 is temporary: every click hits the shortener (more load, full analytics, the destination can change).

**Q6. Which redirect would you pick for a marketing link service?**
A: 302 (or a 301 with a short cache lifetime), because counting every click is the product.

**Q7. Why not keep everything in an in-memory hash table?**
A: 365 billion entries don't fit in memory, it's expensive, and the data would be lost on a restart. Use a database plus a cache for hot entries.

**Q8. Explain hash + collision resolution.**
A: Hash the long URL (CRC32/MD5/SHA-1), keep 7 characters; if that code is already used by a different URL, append a predefined string and rehash until there's no collision.

**Q9. What's the main drawback of that approach, and how do you mitigate it?**
A: Every attempt needs a database existence check. A Bloom filter answers "definitely not present" for most free codes; in our simulation it cut DB checks by about 95%.

**Q10. What's wrong with taking the first 7 characters of a hex hash?**
A: Seven hex characters give only 16⁷ ≈ 268 million values, too few for 365 billion URLs. Taking a prefix of the hash's base62 form is skewed, because the leading digit can only be 0–7 for a 128-bit value; we measured about 13× more collisions. Reduce the hash modulo 62⁷ instead.

**Q11. Explain base62 conversion with an example.**
A: Repeatedly divide by 62 and map the remainders to characters: 11157 → remainders 59, 55, 2 → read backwards "2TX". The book's ID 2009215674938 becomes "zn9edcu".

**Q12. Compare the two approaches.**
A: Hash: fixed length, no ID generator, but collisions need checks, and the next code isn't predictable. Base62: no collisions and no checks, but it needs a unique ID generator, the length grows with the ID, and sequential IDs make codes guessable.

**Q13. Walk through the shortening flow.**
A: Check if the long URL already exists (return its code if so); otherwise get a new unique ID, base62 it, save (id, shortURL, longURL), and return the short URL.

**Q14. Can you use Snowflake IDs from Chapter 7?**
A: They're unique, but a 64-bit Snowflake ID is about 2 × 10¹⁸, which is 11 base62 characters. To keep 7 characters, use a counter with range allocation starting at 62⁶, which lasts ~95 years at 36.5 billion URLs per year.

**Q15. How do you generate unique IDs across many web servers without a bottleneck?**
A: Each server reserves a block of IDs (e.g. 1,000) from a central counter (Redis `INCRBY` or a ticket DB) and hands them out from memory, so there's one central call per 1,000 URLs. Separate ranges per region also work.

**Q16. How do you stop people enumerating short URLs?**
A: Scramble the sequential ID with a keyed, reversible permutation (e.g. a small Feistel network with cycle walking) before base62 encoding. It stays collision-free and 7 characters. For truly private links, use longer random codes and access control.

**Q17. Walk through the redirect flow.**
A: The load balancer sends the request to a web server, which checks the cache; on a miss it reads the database and fills the cache. If the code isn't found, return 404. Otherwise return 301/302 with the `Location` header.

**Q18. How effective is caching here?**
A: Very effective, because popularity is skewed. In our Zipf simulation, caching 1% of links gave a 58% hit rate and 10% gave 77%; one hot link took 20,000 redirects with only 25 database reads.

**Q19. How would you scale the database?**
A: Read replicas for redirect misses; shard by short code so a redirect hits one shard; or use a key-value store like Cassandra or DynamoDB. A lookup by long URL needs a secondary index sharded by the long-URL hash.

**Q20. How do you avoid creating two codes when the same long URL is submitted twice at once?**
A: A unique constraint on the long-URL hash plus URL (the losing insert re-reads the winner's row), or an atomic get-or-create. Our implementation returned one code for 200 concurrent identical requests.

**Q21. How do you support custom aliases safely?**
A: Validate them, block reserved words, keep them out of the generated-code space, and claim them atomically (`SET NX` in Redis or a unique constraint), returning 409 if taken. 500 concurrent claims on Redis gave exactly one winner.

**Q22. How do you add analytics without slowing redirects?**
A: Use 302, return the redirect immediately, and publish a click event asynchronously to Kafka; stream processors aggregate clicks per link per time window.

**Q23. What abuse risks exist, and how do you handle them?**
A: Spam and phishing links, mass creation, redirect loops. Rate-limit creates, check destinations against blocklists, allow only http/https, reject links to the shortener's own domain, rescan and disable bad links, and offer preview pages.

**Q24. What should happen to the cache and links when links expire?**
A: Store `expires_at`; redirects return 404/410 after expiry; the cache TTL must not outlive the link; a background job cleans up. Don't reuse codes, because printed links would point to unexpected content.

---

# 14. Cheat Sheet

```mermaid
flowchart LR
    subgraph shorten["Shorten"]
        A1["long URL"] --> A2{"exists?"}
        A2 -->|"yes"| A3["return code"]
        A2 -->|"no"| A4["ID from range"] --> A5["scramble + base62"] --> A6["save"] --> A3
    end
    subgraph redirect["Redirect"]
        B1["GET /code"] --> B2{"cache?"}
        B2 -->|"hit"| B5["302 Location"]
        B2 -->|"miss"| B3{"DB?"}
        B3 -->|"found"| B4["fill cache"] --> B5
        B3 -->|"missing"| B6["404"]
    end
```

## Key numbers

| Item | Value |
| --- | --- |
| Writes | 100M/day ≈ 1,160/s |
| Reads (10:1) | ≈ 11,600/s |
| Records in 10 years | 365 billion |
| Raw storage | 365B × 100 B = **36.5 TB** |
| Characters | 62 (0-9, a-z, A-Z) |
| Code length | **7** (62⁷ ≈ 3.5 trillion) |
| First 7-character code | 62⁶ = 56,800,235,584 → `1000000` |
| Book examples | 11157 → `2TX`, 2009215674938 → `zn9edcu` |

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Code generation | Base62 of a unique ID | No collisions, no existence checks |
| ID source | Counter with range allocation | 7-character codes; Snowflake gives 11 |
| Guessability | Keyed Feistel scramble | Unpredictable codes, still one-to-one |
| Redirect | 302 for analytics, 301 for lower load | Browser caching behavior |
| Reads | Cache-aside Redis, LRU | Read-heavy, skewed popularity |
| Storage | Sharded by code, replicas; index on long-URL hash | Scale and small indexes |

## Checklist

- [ ] Clarify: volume, length, characters, updates and deletes, analytics, custom aliases
- [ ] Estimate: QPS, 365B records, 36.5 TB, 7 characters
- [ ] API: POST shorten, GET redirect
- [ ] 301 vs 302 trade-off
- [ ] Hash + collision (Bloom filter) vs base62 (ID generator) comparison
- [ ] Shortening flow with "already exists" check
- [ ] Redirect flow with cache and 404
- [ ] Wrap-up: rate limiter, stateless web tier, DB replication and sharding, analytics, availability

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 8
- RFC 9110, *HTTP Semantics* (sections on 301, 302, 307, 308)
- Bloom filter (Wikipedia), and Chapter 6 of this series
- Chapter 4 (rate limiter), Chapter 5 (consistent hashing), Chapter 7 (unique ID generator) of this series
- Luby and Rackoff, on building pseudorandom permutations from Feistel networks
- Google Safe Browsing API (checking URLs against malware and phishing lists)

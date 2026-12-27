# Design a News Feed System

### A complete guide to Chapter 11 of *System Design Interview*: requirements, the feed APIs, the publishing and building flows, fanout on write vs fanout on read vs hybrid, the fanout service, feed retrieval and hydration, the five-layer cache, pagination, hot keys, scaling and interview questions

> **What this covers:** how Facebook's News Feed, Instagram's feed or the Twitter/X home timeline work. It follows the book's four steps:
> - the clarifying questions and the two APIs
> - the **feed publishing** and **news feed building** flows
> - the deep dive into the **fanout service**: push vs pull vs the hybrid model, filtering by user settings, the message queue and workers, the `<post_id, user_id>` feed cache
> - **feed retrieval** with hydration from the user and post caches, media on a CDN, and the **five cache layers**
>
> It also adds topics past the book: cursor pagination, hot keys, sorted-set memory tuning, active-only fanout, the celebrity threshold, deletes and ranking.
>
> **Verified examples:** every number below was measured on a **real Redis server**. I used a 100,000-user follower graph with a realistic skew (67 "celebrities", the largest with 84,585 followers) and 20,335 posts, and loaded 2,000 feeds per model. Supporting experiments:
> - a tested Java hybrid feed service (500/500 feeds match the ground truth)
> - offset vs cursor pagination
> - hydration with GET vs pipeline vs MGET
> - a hot-key simulation over 16 cache shards
> - a friend-of-friend SQL query

---

## Table of contents

| Part | Topic |
| --- | --- |
| 0 | What a news feed is |
| 1 | Step 1: Understand the problem and establish design scope |
| 2 | Step 2: APIs and the two flows |
| 3 | Step 3: Feed publishing deep dive (web servers, fanout models) |
| 4 | Step 3: The fanout service, step by step |
| 5 | Step 3: News feed retrieval deep dive |
| 6 | Step 3: Cache architecture |
| 7 | A working implementation (Java, tested) |
| 8 | The social graph: why a graph database |
| 9 | Beyond the book |
| 10 | Step 4: Wrap-up (scaling) |
| 11 | Mock interview walkthrough |
| 12 | Interview questions and answers |
| 13 | Cheat sheet |

---

# 0. What a News Feed Is

Facebook's help center describes the News Feed as the constantly updating list of stories in the middle of the home page: status updates, photos, videos, links, app activity and likes from the people, pages and groups you follow.

```mermaid
flowchart TB
    subgraph feed["Your news feed (newest first)"]
        P1["Ana: Hello! (2 min ago)"]
        P2["Ben: photo from the trail (15 min ago)"]
        P3["TechPage: link to an article (1 h ago)"]
        P4["Chen: video (3 h ago)"]
    end
    A["Ana"] -.-> P1
    B["Ben"] -.-> P2
    T["TechPage"] -.-> P3
    C["Chen"] -.-> P4
```

Variants of the same question: **design Facebook news feed, Instagram feed, Twitter timeline.**

The core challenge: **one post must appear in many feeds, and every feed combines posts from many authors**, quickly and for millions of users.

```mermaid
flowchart LR
    subgraph authors["Authors"]
        A1["Ana"]
        A2["Ben"]
        A3["Celebrity<br/>(84,585 followers)"]
    end
    subgraph feeds["Feeds"]
        F1["Your feed"]
        F2["Friend 1's feed"]
        F3["...84,585 feeds"]
    end
    A1 --> F1
    A1 --> F2
    A2 --> F1
    A3 --> F1
    A3 --> F2
    A3 --> F3
```

### Key takeaways

- A news feed is a personalized, constantly updating list of posts from accounts you follow.
- It's a many-to-many problem: each post goes to many feeds, and each feed reads from many authors.
- The design choice is **when** to do the combining: at write time (push) or read time (pull).

---

# 1. Step 1: Understand the Problem and Establish Design Scope

## 1.1 Clarifying conversation

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer
    C->>I: Mobile app, web app, or both?
    I-->>C: Both.
    C->>I: What are the important features?
    I-->>C: Publish a post, and see friends' posts on the news feed page.
    C->>I: Reverse chronological order, or ranked by something like topic scores?
    I-->>C: Keep it simple, reverse chronological.
    C->>I: How many friends can a user have?
    I-->>C: 5,000.
    C->>I: Traffic volume?
    I-->>C: 10 million DAU.
    C->>I: Can the feed contain images and videos, or just text?
    I-->>C: Media files, both images and videos.
```

## 1.2 Requirements summary

| Requirement | Value |
| --- | --- |
| Platforms | Web and mobile |
| Features | Publish a post; see friends' posts in a news feed |
| Order | Reverse chronological |
| Friends | Up to 5,000 per user |
| Scale | 10 million DAU |
| Content | Text, images, videos |

### Extra questions worth asking

| Question | Why |
| --- | --- |
| Friends (two-way) or followers (one-way)? | Followers allow celebrities with millions of followers, which changes the fanout design |
| How fresh must feeds be? | Seconds of delay allow asynchronous fanout |
| Can posts be edited or deleted? | Feed caches hold IDs, so deletes must be filtered on read |
| Privacy: friends-only, custom lists? | Filtering during fanout and on read |
| Ranking later? | Feed caches would then store candidates rather than the final order |

## 1.3 Back-of-the-envelope estimation (our assumptions)

| Quantity | Assumption / calculation | Result |
| --- | --- | --- |
| Feed loads | 10M DAU × 10 refreshes a day | 100M/day ≈ **1,160 QPS** (peak ~2,300) |
| New posts | 10% of DAU post twice a day | 2M/day ≈ **23 posts/s** |
| Fanout writes (pure push) | 2M posts × 200 friends on average | 400M/day ≈ **4,600 writes/s** |
| Feed cache | 10M users × 500 post IDs | 5 billion entries (sizing in Part 6.2) |
| Media | Stored in blob storage, served by a CDN | Not in the feed path |

```mermaid
flowchart LR
    DAU["10M DAU"] -->|"× 10 refreshes"| R["≈1,160 feed reads/s"]
    DAU -->|"× 10% × 2 posts"| W["≈23 posts/s"]
    W -->|"× 200 friends"| FO["≈4,600 feed-cache writes/s"]
```

Reads outnumber posts 50 to 1, but each post multiplies into hundreds of writes. That tension drives the whole design.

### Key takeaways

- Publish posts and read a reverse-chronological feed; 5,000 friends maximum; 10M DAU; media included.
- Reads are frequent; writes are rarer but multiplied by fanout.

---

# 2. Step 2: APIs and the Two Flows

## 2.1 APIs

HTTP APIs let clients post a status, retrieve the feed, add friends and so on. The two most important:

| API | Method and path | Parameters |
| --- | --- | --- |
| **Feed publishing** | `POST /v1/me/feed` | `content` (the text of the post), `auth_token` |
| **News feed retrieval** | `GET /v1/me/feed` | `auth_token` |

Practical versions add media IDs, visibility and cursor pagination:

```http
POST /v1/me/feed
Authorization: Bearer <token>
Content-Type: application/json

{"content": "Hello", "media_ids": ["m_88213"], "visibility": "friends"}
```

```http
GET /v1/me/feed?limit=20&cursor=2136767853352128512
Authorization: Bearer <token>
```

```json
{
  "items": [
    {"post_id": "2136767874826960896",
     "author": {"id": "1201", "name": "Ana", "avatar": "https://cdn.example/a/1201.jpg"},
     "content": "Hello",
     "media": [{"type": "image", "url": "https://cdn.example/p/88213.jpg"}],
     "created_at": "2026-12-27T09:14:03Z",
     "like_count": 12, "reply_count": 3, "liked_by_me": true}
  ],
  "next_cursor": "2136767853352128512"
}
```

(IDs are strings because 64-bit IDs lose precision in JavaScript; see Chapter 7.)

## 2.2 Feed publishing flow

When a user publishes a post, it's written to the cache and database and then **populated into her friends' news feeds**.

```mermaid
flowchart TB
    U["User<br/>POST /v1/me/feed?content=Hello"] --> LB["Load balancer"]
    LB --> WS["Web servers"]
    WS --> PS["Post service"]
    WS --> FS["Fanout service"]
    WS --> NS["Notification service"]
    PS --> PC[("Post cache")]
    PS --> PDB[("Post DB")]
    FS --> NFC[("News feed cache")]
```

| Component | Role |
| --- | --- |
| User | Views the feed in a browser or app; makes a post through the API |
| Load balancer | Distributes traffic to web servers |
| Web servers | Route traffic to internal services |
| **Post service** | Persists the post in the database and cache |
| **Fanout service** | Pushes the new content to friends' news feeds (stored in a cache for fast retrieval) |
| **Notification service** | Tells friends new content is available; sends push notifications (Chapter 10) |

## 2.3 News feed building flow

```mermaid
flowchart TB
    U["User<br/>GET /v1/me/feed"] --> LB["Load balancer"]
    LB --> WS["Web servers"]
    WS --> NFS["Newsfeed service"]
    NFS --> NFC[("Newsfeed cache<br/>post IDs per user")]
```

| Component | Role |
| --- | --- |
| Newsfeed service | Fetches the news feed from the cache |
| **Newsfeed cache** | Stores the news feed IDs needed to render the feed |

### Key takeaways

- Two APIs: `POST /v1/me/feed` and `GET /v1/me/feed`.
- Publishing: post service (store) + fanout service (deliver) + notification service (alert).
- Building: the newsfeed service reads precomputed post IDs from the newsfeed cache.

---

# 3. Step 3: Feed Publishing Deep Dive

```mermaid
flowchart TB
    U["User"] --> LB["Load balancer"]
    LB --> WS["Web servers<br/>authentication + rate limiting"]
    WS --> PS["Post service"]
    WS --> FS["Fanout service"]
    WS --> NS["Notification service"]
    PS --> PC[("Post cache")]
    PS --> PDB[("Post DB")]
    FS -->|"1. friend IDs"| GDB[("Graph DB")]
    FS -->|"2. friends' data and settings"| UC[("User cache")]
    UC --- UDB[("User DB")]
    FS -->|"3. friend list + post ID"| MQ[["Message queue"]]
    MQ -->|"4"| FW["Fanout workers"]
    FW -->|"5. post_id, user_id"| NFC[("News feed cache")]
```

## 3.1 Web servers

Besides talking to clients, web servers enforce:

| Concern | Why |
| --- | --- |
| **Authentication** | Only signed-in users with a valid `auth_token` may post |
| **Rate limiting** | Limits how many posts a user can make in a period, which is vital against spam and abuse (Chapter 4) |

## 3.2 Fanout: delivering a post to all friends

Two models:

```mermaid
flowchart LR
    subgraph push["Fanout on WRITE (push)"]
        A1["Ana posts"] --> W1["write post ID into<br/>every friend's feed cache"]
        W1 --> R1["read = one cache lookup"]
    end
    subgraph pull["Fanout on READ (pull)"]
        A2["Ana posts"] --> W2["store in Ana's own timeline only"]
        R2["reader loads feed"] --> M2["fetch recent posts from<br/>every followed account and merge"]
        W2 -.-> M2
    end
```

| | **Fanout on write (push)** | **Fanout on read (pull)** |
| --- | --- | --- |
| When the feed is built | At write time, precomputed | At read time, on demand |
| Pros | Real-time: the feed can be pushed to friends immediately; **fast reads** | **No wasted work** for inactive users; **no hotkey problem** |
| Cons | **Hotkey problem**: a user with many friends makes fetching the friend list and writing all those feeds slow. **Wasted work** for users who rarely log in | **Slow reads**: the feed isn't precomputed |

## 3.3 Measured: push vs pull vs hybrid on real Redis

**Setup:**
- **Graph:** 100,000 users. Each follows ~99 accounts on average (max 5,000). The median account has 31 followers; 67 accounts have over 10,000 followers (the largest has 84,585) and receive 15% of all follows.
- **Activity:** 30% of users open the app that day; 20,335 posts are published, 346 of them by celebrities.
- **Storage:** feeds are Redis sorted sets capped at 500 post IDs. Feed loads read the top 20 and hydrate them.

**Write side**

| | Push | Hybrid (celebrities pulled) | Pull |
| --- | --- | --- | --- |
| Feed-cache writes | **9,634,800** | **1,750,475** (82% fewer) | 0 |
| Writes to users who never opened the app that day | 6.76M (70%) | 1.23M (70%) | 0 |
| Total fanout time | 127.9 s | 23.2 s | 0 |
| One celebrity post (84,585 followers) | **1,275 ms** of writes | 0 | 0 |
| Feed cache memory | 808.6 MB | 65.7 MB (92% less) | 0 |

**Read side (2,000 feed loads)**

| | Push | Hybrid | Pull |
| --- | --- | --- | --- |
| p50 latency | **0.33 ms** | 0.43 ms | 0.79 ms |
| p99 latency | **0.41 ms** | 1.01 ms | **4.20 ms** |
| Max latency | 2.5 ms | 2.3 ms | **18.7 ms** |
| Sorted sets read per request, average (max) | 1 (1) | 16 (67) | 96 (**2,871**) |
| Identical top-20 feeds | 2,000 / 2,000 across all three models | | |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Feed-cache writes for one day of posts (millions)"
    x-axis ["Push", "Hybrid", "Pull"]
    y-axis "millions of writes" 0 --> 10
    bar [9.63, 1.75, 0]
```

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#dc2626"
---
xychart-beta
    title "p99 feed read latency on local Redis (ms)"
    x-axis ["Push", "Hybrid", "Pull"]
    y-axis "ms" 0 --> 5
    bar [0.41, 1.01, 4.20]
```

All three models returned **the same feeds**; they differ only in where the work happens. Pull's tail latency comes from users who follow thousands of accounts (one request read 2,871 sorted sets). In production each of those reads crosses the network and many cache shards, so the gap is much larger than on one local Redis.

## 3.4 The hybrid approach

The book's choice:
- **Push for the majority of users**, because fast feed reads are crucial.
- **Pull for celebrities** (users with many friends or followers): their followers fetch their posts on demand, which avoids overloading the system.

```mermaid
flowchart TD
    P["New post"] --> Q{"Author has more than<br/>N followers?"}
    Q -->|"no (most users)"| PUSH["Fanout on write:<br/>push post ID to followers' feed caches"]
    Q -->|"yes (celebrity)"| STORE["Store only in the author's<br/>own timeline"]
    R["Reader loads feed"] --> C1["Read own feed cache<br/>(pushed posts)"]
    R --> C2["Fetch recent posts of the<br/>celebrities they follow"]
    C1 --> MERGE["Merge by post ID (time)"]
    C2 --> MERGE
    MERGE --> OUT["Top 20"]
```

The book also suggests **consistent hashing** (Chapter 5) to spread requests and data evenly, which helps with hot keys. Part 6.3 shows its limit: it spreads many keys well but can't split a single very hot key.

### Key takeaways

- Push gives the fastest reads but explodes on celebrity posts and wastes work on inactive users.
- Pull wastes nothing but makes reads slow, especially for users who follow many accounts.
- Hybrid: push for normal users, pull for celebrities. 82% fewer writes than push, and a p99 read of 1 ms vs 4.2 ms for pull, in our test.

---

# 4. Step 3: The Fanout Service, Step by Step

```mermaid
sequenceDiagram
    participant PS as Post service
    participant FS as Fanout service
    participant G as Graph DB
    participant UC as User cache
    participant MQ as Message queue
    participant FW as Fanout workers
    participant NF as News feed cache
    PS->>FS: new post_id by author A
    FS->>G: 1. get friend IDs of A
    G-->>FS: friend IDs
    FS->>UC: 2. get friends' info and settings
    FS->>FS: filter out friends who muted A or are excluded by A's sharing settings
    FS->>MQ: 3. friend list + post_id (in batches)
    MQ->>FW: 4. consume
    FW->>NF: 5. append post_id to each friend's feed, trim to limit
```

| Step | Detail |
| --- | --- |
| 1 | **Fetch friend IDs from the graph database.** Graph databases suit friend relationships and friend recommendations (Part 8) |
| 2 | **Get friends' info from the user cache and filter by settings.** If you **mute** someone, their posts don't appear even though you're still friends. A post may also be **shared selectively** with some friends or hidden from others |
| 3 | **Send the friend list and the new post ID to the message queue** |
| 4 | **Fanout workers** fetch from the queue |
| 5 | **Store `<post_id, user_id>` in the news feed cache** |

## 4.1 The news feed cache

Think of it as a `<post_id, user_id>` mapping table; each new post is appended:

| post_id | user_id |
| --- | --- |
| post_id | user_id |
| post_id | user_id |
| post_id | user_id |

Design decisions:
- **Store IDs only.** Storing whole user and post objects would use far too much memory.
- **Keep a configurable limit** per user. Few people scroll through thousands of posts; most only want the latest, so the **cache miss rate stays low**. (Older pages can be rebuilt from the database.)

In Redis, a sorted set per user does exactly this:

```python
def fanout_batch(post_id, follower_ids, cap=500):
    member = f"{post_id:020d}"                            # fixed width: text order = numeric order
    p = redis.pipeline(transaction=False)                 # one round trip per batch
    for f in follower_ids:
        p.zadd(f"feed:{f}", {member: 0})                  # all scores 0: Redis orders members lexicographically
        p.zremrangebyrank(f"feed:{f}", 0, -cap - 1)       # keep only the newest `cap`
    p.execute()
```

Because post IDs are **time-ordered** (Snowflake, Chapter 7), "newest first" is just a descending range read.

> **Pitfall we hit: Redis sorted-set scores are 64-bit floating-point numbers.** They hold integers exactly only up to 2⁵³ (about 9 × 10¹⁵), and Snowflake IDs are about 2 × 10¹⁸. We stored 6 posts from the same millisecond with score = ID. All six got the **same** score, so the query "posts older than ID …515" returned **nothing**. With score 0 and zero-padded 20-digit members, `ZREVRANGEBYLEX feed "(00…515" -` returned the three older posts correctly. Use the member (lexicographic) order, or score = the millisecond timestamp (`id >> 22`) with the ID as a tie-breaker, but never the raw 64-bit ID as a score.

## 4.2 Why a message queue between the fanout service and the workers

```mermaid
flowchart LR
    FS["Fanout service"] -->|"batches of 1,000 recipients"| MQ[["Message queue"]]
    MQ --> W1["worker 1"]
    MQ --> W2["worker 2"]
    MQ --> W3["worker N"]
    W1 --> NFC[("News feed cache shards")]
    W2 --> NFC
    W3 --> NFC
```

- The post API returns as soon as the post is stored; feed delivery happens **asynchronously**.
- Large fanouts are split into batches and processed **in parallel**; workers scale with queue depth.
- Retries are safe because a sorted-set insert of the same post ID is **idempotent**.

## 4.3 Two refinements we measured

**Fan out only to recently active users.** Hybrid still wrote 70% of its entries into feeds nobody opened that day. Pushing only to followers active in the last 7 days (50% of users in our model) cut writes from 1,750,475 to **870,951 (50% fewer)**. Users who return after a long break get their feed **rebuilt by pull** on first load.

**Choose the celebrity threshold with hysteresis.** If an author crosses the threshold back and forth, posts can fall into the gap: posts made while they were a "celebrity" were never pushed, and once they drop below the threshold, readers stop pulling them. Use a sticky flag (e.g. become a celebrity above 10,000 followers, stop being one below 8,000), or keep pulling an author for a while after a change.

### Key takeaways

- Fanout: graph DB → user cache and settings filter → message queue → workers → feed cache.
- The feed cache holds only post IDs, capped per user (e.g. 500).
- Fan out asynchronously through a queue; skip inactive users; make the celebrity threshold sticky.

---

# 5. Step 3: News Feed Retrieval Deep Dive

```mermaid
flowchart TB
    U["User<br/>GET /v1/me/feed"] -->|"1"| LB["Load balancer"]
    LB -->|"2"| WS["Web servers"]
    WS -->|"3"| NFS["News feed service"]
    NFS -->|"4. post IDs"| NFC[("News feed cache")]
    NFS -->|"5. user objects"| UC[("User cache")]
    UC --- UDB[("User DB")]
    NFS -->|"5. post objects"| PC[("Post cache")]
    PC --- PDB[("Post DB")]
    U -.->|"images and videos"| CDN["CDN"]
    NFS -->|"6. hydrated JSON"| U
```

| Step | What happens |
| --- | --- |
| 1 | User sends `GET /v1/me/feed` |
| 2 | Load balancer redistributes requests to web servers |
| 3 | Web servers call the news feed service |
| 4 | The news feed service gets a list of **post IDs** from the news feed cache |
| 5 | A feed is more than IDs: it needs usernames, profile pictures, content and images. The service fetches the complete **user and post objects** from the user cache and post cache to build a **fully hydrated** feed |
| 6 | The hydrated feed is returned as JSON for rendering |

**Media (images, videos) is stored in a CDN** for fast retrieval. The JSON only carries URLs.

## 5.1 Hydration: batch the lookups

Building one page of 20 posts means 20 post objects plus their authors. How you fetch them matters:

| Method (local Redis, 2,000 runs) | p50 | p99 |
| --- | --- | --- |
| 20 separate `GET`s | 1.255 ms | 1.373 ms |
| Pipeline of 20 `GET`s | 0.164 ms | 0.229 ms |
| **One `MGET`** | **0.089 ms** | **0.143 ms** |

Batching was **14× faster** even with almost no network distance. In a real data center, every extra round trip adds roughly 0.2–1 ms, so the gap grows.

```python
def get_feed(user_id, limit=20, cursor=None):
    upper = f"({int(cursor):020d}" if cursor else "+"                   # exclusive: strictly older than the cursor
    ids = [int(m) for m in redis.zrevrangebylex(f"feed:{user_id}", upper, "-", start=0, num=limit)]
    posts = [json.loads(p) for p in redis.mget([f"post:{i}" for i in ids]) if p]   # deleted posts disappear here
    authors = sorted({p["author"] for p in posts})
    users = dict(zip(authors, redis.mget([f"user:{a}" for a in authors])))      # one batched call per object type
    return {"items": [{**p, "author": json.loads(users[p["author"]])} for p in posts],
            "next_cursor": str(ids[-1]) if len(ids) == limit else None}
```

## 5.2 Pagination: use a cursor, not an offset

Feeds change constantly. With offset pagination (`page=2` → items 20–39), new posts shift everything down, and the user sees duplicates.

Measured: we read page 1, then 5 new posts arrived, then we read page 2:

| Method | Duplicates on page 2 |
| --- | --- |
| Offset (`ZREVRANGE feed 20 39`) | **5** |
| Cursor (`max_id`: "posts older than the last ID I saw", `ZREVRANGEBYLEX`) | **0** |

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Feed service
    C->>S: GET /v1/me/feed?limit=20
    S-->>C: posts 120..101, next_cursor = 101
    Note over S: 5 new posts arrive (125..121)
    C->>S: GET /v1/me/feed?limit=20&cursor=101
    S-->>C: posts 100..81, no duplicates
    C->>S: pull to refresh, no cursor
    S-->>C: posts 125..106, new posts on top
```

### Key takeaways

- Retrieval: get IDs from the feed cache, hydrate from the user and post caches, return JSON; media comes from the CDN.
- Batch hydration (`MGET`/pipelines) instead of one lookup per post.
- Paginate with a cursor (the last post ID), never an offset.

---

# 6. Step 3: Cache Architecture

The cache is extremely important for a news feed system. The book divides it into **five layers**:

```mermaid
flowchart TB
    L1["<b>News Feed</b><br/>news feed: post IDs per user"]
    L2["<b>Content</b><br/>hot cache · normal"]
    L3["<b>Social Graph</b><br/>follower · following"]
    L4["<b>Action</b><br/>liked · replied · others"]
    L5["<b>Counters</b><br/>like counter · reply counter · other counters"]
    L1 ~~~ L2
    L2 ~~~ L3
    L3 ~~~ L4
    L4 ~~~ L5
```

| Layer | Stores | Example Redis structure |
| --- | --- | --- |
| **News Feed** | IDs of news feed posts | `ZSET feed:{user}` (20-digit IDs as members, score 0), capped at 500 |
| **Content** | Every post's data; **popular content in a hot cache** | `STRING post:{id}` (JSON) + an in-process L1 cache for viral posts |
| **Social Graph** | Who follows whom | `SET followers:{user}`, `SET following:{user}` |
| **Action** | Whether a user liked or replied to a post, etc. | `SET likes:{post}` or a Bloom filter for "liked_by_me" |
| **Counters** | Like, reply, follower, following counts | `HINCRBY counters:{post} likes 1` |

## 6.1 Why separate layers?

Each layer has a different size, access pattern and invalidation rule:
- Feeds are per user and written by fanout.
- Content is shared and read heavily.
- Counters change constantly but tolerate approximation.

Separating them lets each be sized, evicted and scaled independently.

## 6.2 Sizing the news feed layer (measured)

Redis stores small sorted sets in a compact **listpack** encoding and switches to a **skiplist** above `zset-max-listpack-entries` (128 by default). We measured feeds of 64-bit post IDs:

| Feed | Encoding | Size | Bytes per entry |
| --- | --- | --- | --- |
| 100 entries | listpack (default) | 2,104 B | 21 |
| 500 entries | skiplist (default) | 56,888 B | **114** |
| 500 entries, `zset-max-listpack-entries 512` | listpack | 10,288 B | **21** |

Raising the threshold made 500-entry feeds **5.5× smaller**. The cost was slower writes: 57,000 vs 101,000 insert-and-trim operations per second on one connection, because listpack inserts copy memory.

At the scale of the book (10M users × 500 IDs = 5 billion entries):

| Option | Feed cache size |
| --- | --- |
| Skiplist (default for 500 entries) | ~570 GB |
| Listpack (threshold raised) | ~105 GB |
| Raw `<post_id, user_id>` pairs, 16 bytes | 80 GB (lower bound) |

Either fits a sharded Redis cluster. The cap per user is the main lever.

## 6.3 Hot keys

A viral post's content key is read by millions of users and lands on **one** cache shard. We simulated 5 million reads over 1 million post keys with skewed popularity (Zipf, s = 1.1) on 16 shards:

| Setup | Hottest shard vs average |
| --- | --- |
| Plain hashing (one hot key took 12.4% of **all** reads) | **2.69×** |
| Top-100 hot keys replicated to every shard, random replica per read | **1.01×** |
| In-process L1 cache on web servers for the top 1,000 keys | Absorbs **69%** of reads; the rest spread evenly (1.01×) |

```mermaid
flowchart LR
    R["Reads of a viral post"] --> L1{"L1 cache in the<br/>web server?"}
    L1 -->|"hit"| OK["return"]
    L1 -->|"miss"| PICK["pick a random replica<br/>post:123#0..15"]
    PICK --> S1[("shard 1")]
    PICK --> S2[("shard 7")]
    PICK --> S3[("shard 12")]
```

Consistent hashing balances **many** keys across shards, but **a single hot key always hashes to one place**. Replicating hot keys or caching them in-process is what flattens the load. That's the "hot cache" in the content layer.

### Key takeaways

- Five cache layers: news feed, content (with a hot cache), social graph, action, counters.
- Feed memory depends on the per-user cap and the encoding: 21 vs 114 bytes per entry in Redis.
- Hot keys need replication or an in-process cache; consistent hashing alone doesn't split them.

---

# 7. A Working Implementation (Java, Tested)

An in-memory version of the hybrid design. Its pieces stand in for the book's components: the graph DB, the post store, a capped news feed cache, a fanout service with a queue and workers, and a feed service that merges pushed and pulled posts with cursor pagination.

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class NewsFeed {
    record Post(long id, long authorId, String text) {}
    record FeedPage(List<Post> items, Long nextCursor) {}

    static final class SocialGraph {
        final Map<Long, Set<Long>> followers = new ConcurrentHashMap<>(), following = new ConcurrentHashMap<>();
        final Map<Long, Set<Long>> muted = new ConcurrentHashMap<>();          // user -> authors they muted
        void follow(long user, long author) {
            following.computeIfAbsent(user, k -> ConcurrentHashMap.newKeySet()).add(author);
            followers.computeIfAbsent(author, k -> ConcurrentHashMap.newKeySet()).add(user);
        }
        Set<Long> followersOf(long a) { return followers.getOrDefault(a, Set.of()); }
        Set<Long> followingOf(long u) { return following.getOrDefault(u, Set.of()); }
        boolean hasMuted(long user, long author) { return muted.getOrDefault(user, Set.of()).contains(author); }
    }

    static final class PostStore {
        final Map<Long, Post> byId = new ConcurrentHashMap<>();
        final Map<Long, ConcurrentSkipListSet<Long>> byAuthor = new ConcurrentHashMap<>();
        void save(Post p) {
            byId.put(p.id(), p);
            byAuthor.computeIfAbsent(p.authorId(), k -> new ConcurrentSkipListSet<>(Comparator.reverseOrder())).add(p.id());
        }
    }

    /** News feed cache: per user, only post IDs, newest first, capped. */
    static final class FeedCache {
        final Map<Long, ConcurrentSkipListSet<Long>> feeds = new ConcurrentHashMap<>();
        final int cap;
        FeedCache(int cap) { this.cap = cap; }
        void add(long userId, long postId) {
            var f = feeds.computeIfAbsent(userId, k -> new ConcurrentSkipListSet<>(Comparator.reverseOrder()));
            f.add(postId);
            while (f.size() > cap) f.pollLast();                 // drop the oldest
        }
    }

    static final class FanoutService implements AutoCloseable {
        record Job(long postId, long authorId, List<Long> recipients) {}
        final SocialGraph graph; final FeedCache cache; final int celebrityThreshold;
        final BlockingQueue<Job> queue = new LinkedBlockingQueue<>();      // stand-in for the message queue
        final ExecutorService workers; final AtomicLong writes = new AtomicLong(); final Phaser inFlight = new Phaser(1);

        FanoutService(SocialGraph g, FeedCache c, int threshold, int nWorkers) {
            graph = g; cache = c; celebrityThreshold = threshold;
            workers = Executors.newFixedThreadPool(nWorkers);
            for (int i = 0; i < nWorkers; i++) workers.submit(this::workerLoop);
        }
        boolean isCelebrity(long author) { return graph.followersOf(author).size() > celebrityThreshold; }

        void onNewPost(Post p) {
            if (isCelebrity(p.authorId())) return;                          // followers will pull it at read time
            List<Long> recipients = graph.followersOf(p.authorId()).stream()          // 1. friend IDs from the graph DB
                    .filter(f -> !graph.hasMuted(f, p.authorId()))                     // 2. filter by user settings
                    .toList();
            for (int i = 0; i < recipients.size(); i += 1000) {                        // 3. batches to the queue
                inFlight.register();
                queue.add(new Job(p.id(), p.authorId(), recipients.subList(i, Math.min(i + 1000, recipients.size()))));
            }
        }
        void workerLoop() {
            try {
                while (true) {
                    Job j = queue.take();                                               // 4. workers consume
                    for (long r : j.recipients()) { cache.add(r, j.postId()); writes.incrementAndGet(); }  // 5. store
                    inFlight.arriveAndDeregister();
                }
            } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        }
        void awaitIdle() { inFlight.arriveAndAwaitAdvance(); }
        public void close() { workers.shutdownNow(); }
    }

    static final class FeedService {
        final SocialGraph graph; final PostStore posts; final FeedCache cache; final FanoutService fanout;
        FeedService(SocialGraph g, PostStore p, FeedCache c, FanoutService f) { graph = g; posts = p; cache = c; fanout = f; }

        FeedPage getFeed(long userId, int limit, Long cursor) {                 // cursor = last post ID already seen
            long below = cursor == null ? Long.MAX_VALUE : cursor;
            List<Long> candidates = new ArrayList<>();
            var cached = cache.feeds.getOrDefault(userId, new ConcurrentSkipListSet<>(Comparator.reverseOrder()));
            cached.tailSet(below, false).stream().limit(limit).forEach(candidates::add);      // pushed posts
            for (long author : graph.followingOf(userId)) {                                   // pulled: celebrities only
                if (!fanout.isCelebrity(author) || graph.hasMuted(userId, author)) continue;
                var theirs = posts.byAuthor.get(author);
                if (theirs != null) theirs.tailSet(below, false).stream().limit(limit).forEach(candidates::add);
            }
            List<Post> page = candidates.stream().sorted(Comparator.reverseOrder()).distinct().limit(limit)
                    .map(posts.byId::get).toList();                               // hydrate from the post cache
            Long next = page.size() == limit ? page.get(page.size() - 1).id() : null;
            return new FeedPage(page, next);
        }
    }
}
```

### Test results

Setup: 5,000 users with skewed popularity, 51 celebrities (over 500 followers), 300 random mutes, 30,000 posts and 4 fanout workers.

| Check | Result |
| --- | --- |
| Fanout writes, hybrid vs all-push | **864,453 vs 6,855,065 (87% fewer)**, 0.67 s |
| Hybrid feed (3 pages of 20 via cursor) equals the pull-model ground truth | **500 / 500 users** |
| Posts from muted authors shown | **0** |
| 5 new posts arrive between page 1 and page 2 | Page 2 duplicates: **0**; refreshing shows the 5 new posts on top |

---

# 8. The Social Graph: Why a Graph Database

The fanout service starts by asking the **graph database** for friend IDs. Graph databases (e.g. Neo4j) store relationships directly and make multi-hop questions natural, such as friend-of-friend recommendations.

```mermaid
flowchart LR
    ME(("You")) --- A(("Ana"))
    ME --- B(("Ben"))
    A --- C(("Chen"))
    B --- C
    A --- D(("Dee"))
    C -.->|"suggest: 2 mutual friends"| ME
```

The same question in SQL works, but each hop is another self-join. We tested it on 50,000 users with 2.5 million friendships (~100 friends each) in SQLite:

```sql
SELECT f2.friend_id AS suggestion, COUNT(*) AS mutual_friends
FROM friendship f1
JOIN friendship f2 ON f2.user_id = f1.friend_id
WHERE f1.user_id = :me
  AND f2.friend_id <> :me
  AND f2.friend_id NOT IN (SELECT friend_id FROM friendship WHERE user_id = :me)
GROUP BY f2.friend_id
ORDER BY mutual_friends DESC
LIMIT 5;
```

It took **6.0 ms** for one user. The real problem is how fast the neighborhood grows:

| Hops from one user | New people reached | Total |
| --- | --- | --- |
| 1 | 90 | 91 |
| 2 | 8,293 | 8,384 |
| 3 | 41,616 | **50,000 (everyone)** |

```cypher
// The same recommendation in Neo4j's Cypher (shown for comparison; not run here)
MATCH (me:User {id: $me})-[:FRIEND]-(f)-[:FRIEND]-(fof)
WHERE fof <> me AND NOT (me)-[:FRIEND]-(fof)
RETURN fof.id AS suggestion, count(f) AS mutual_friends
ORDER BY mutual_friends DESC LIMIT 5
```

For the feed itself, the graph lookup is just "followers of A", which any store can serve. Large social networks often use a sharded key-value or SQL store (Facebook's TAO, for example) with an adjacency-list cache in front. That's the **social graph cache layer**.

---

# 9. Beyond the Book

| Topic | How to handle it |
| --- | --- |
| **Ranking** | Real feeds aren't purely chronological. Keep the feed cache as a **candidate set**, then score candidates at read time (affinity with the author, engagement, recency, content type) |
| **Deleted or edited posts** | Feed caches only hold IDs, so a deleted post disappears at hydration (missing in the post cache/DB). Fetch a few extra IDs to keep pages full; edits need no fanout |
| **Privacy changes** | Filter on read as well as at fanout: unfriending or changing audience after fanout must take effect immediately |
| **Unfollow / mute later** | Filter on read; clean the feed cache lazily |
| **Cold start / cache miss** | A new or returning user has no feed cache: build it by pull, then keep pushing |
| **Counters** | Likes on viral posts are hot writes: sharded counters or batched increments, eventually consistent |
| **Multiple data centers** | Fan out within each region; replicate posts across regions asynchronously |
| **Real-world example** | Twitter's timeline architecture (talks by Raffi Krikorian, 2012–2013) pushed tweet IDs into per-user Redis timelines and merged in very large accounts at read time: the same hybrid idea |

```mermaid
flowchart LR
    CAND["Candidates<br/>(feed cache + celebrity pulls)"] --> FILT["Filter<br/>deleted, blocked, muted, privacy"]
    FILT --> RANK["Rank<br/>recency, affinity, engagement"]
    RANK --> HYD["Hydrate<br/>post, user, counters, liked_by_me"]
    HYD --> JSON["Page of 20 + cursor"]
```

---

# 10. Step 4: Wrap-Up

There's no perfect design; every company has its own constraints, so understand the **trade-offs**. If time remains, discuss scalability.

## 10.1 Scaling the database

| Topic | Note for a news feed |
| --- | --- |
| Vertical vs horizontal scaling | Posts and the graph outgrow one machine: scale horizontally |
| SQL vs NoSQL | Posts: wide-column/KV stores (e.g. Cassandra) fit append-heavy, ID-keyed access; users: SQL is fine |
| Master-slave replication | Writes to the primary, reads from replicas |
| Read replicas | Absorb the hydration reads that miss the cache |
| Consistency models | Feeds tolerate eventual consistency; "my own post appears in my feed" needs read-your-writes |
| Database sharding | Posts by post ID or author ID; feeds by user ID (Chapter 5) |

## 10.2 Other talking points

| Point | Why |
| --- | --- |
| Keep the web tier stateless | Easy horizontal scaling |
| Cache data as much as you can | The five cache layers |
| Support multiple data centers | Latency and availability |
| Loosely couple components with message queues | Asynchronous fanout, burst absorption |
| Monitor key metrics | QPS at peak hours, feed refresh latency, fanout lag, cache hit rates |

```mermaid
flowchart TB
    U["Users (web, mobile)"] --> CDN["CDN (images, videos)"]
    U --> LB["Load balancer"]
    LB --> WS["Stateless web servers<br/>auth, rate limiting"]
    WS --> PS["Post service"]
    WS --> NFS["News feed service"]
    WS --> NOT["Notification service"]
    PS --> PDB[("Post DB<br/>sharded, replicated")]
    PS --> FS["Fanout service"]
    FS --> GDB[("Graph DB")]
    FS --> MQ[["Message queue"]]
    MQ --> FW["Fanout workers"]
    subgraph cache["Cache tier"]
        NFC[("News feed")]
        CC[("Content + hot cache")]
        SGC[("Social graph")]
        AC[("Action")]
        CTR[("Counters")]
    end
    FW --> NFC
    NFS --> NFC
    NFS --> CC
    NFS --> AC
    NFS --> CTR
    FS --> SGC
    PS --> CC
```

---

# 11. Mock Interview Walkthrough

```mermaid
gantt
    title News feed interview, 45 minutes
    dateFormat HH:mm
    axisFormat %H:%M
    section Step 1
    Scope - platforms, features, order, friends, DAU, media : 00:00, 4m
    Rough numbers                                          : 00:04, 3m
    section Step 2
    APIs                                                   : 00:07, 3m
    Publishing and building flows                          : 00:10, 6m
    section Step 3
    Web servers, fanout on write vs read                   : 00:16, 7m
    Hybrid and the fanout service steps                    : 00:23, 6m
    Retrieval and hydration                                : 00:29, 5m
    Cache architecture, hot keys, pagination               : 00:34, 6m
    section Step 4
    Scaling and wrap-up                                    : 00:40, 5m
```

### Talking track

| Phase | What to say |
| --- | --- |
| Scope | "Web and mobile; publish posts and see friends' posts in reverse chronological order; up to 5,000 friends; 10M DAU; images and videos." |
| APIs | "POST /v1/me/feed to publish and GET /v1/me/feed to read, both authenticated; the read uses cursor pagination." |
| Flows | "Publishing: post service stores the post, fanout service delivers it, notification service alerts. Building: the newsfeed service reads post IDs from the feed cache." |
| Fanout | "Push makes reads fast but celebrity posts explode into huge writes and inactive users waste work. Pull is cheap to write but slow to read. Hybrid: push for most users, pull for celebrities." |
| Fanout service | "Friend IDs from the graph DB, filter by settings like mutes, send batches to a queue, workers append post IDs to capped feed caches." |
| Retrieval | "Get IDs, hydrate users and posts from caches with batched reads, media from the CDN, return JSON." |
| Cache | "Five layers: news feed, content with a hot cache, social graph, action, counters. Hot keys get replicated or cached in-process." |
| Wrap-up | "Shard and replicate the databases, keep web servers stateless, use queues, multiple data centers, and monitor feed latency and fanout lag." |

---

# 12. Interview Questions and Answers

**Q1. What are the two main flows in a news feed system?**
A: Feed publishing (store the post and deliver it to friends' feeds) and news feed building/retrieval (assemble and return a user's feed).

**Q2. What are the core APIs?**
A: `POST /v1/me/feed` with the content and an auth token to publish, and `GET /v1/me/feed` with an auth token to read (plus a limit and cursor in practice).

**Q3. What do the web servers do besides routing?**
A: Authentication (only signed-in users with valid tokens can post) and rate limiting (cap posts per user per period to stop spam and abuse).

**Q4. Explain fanout on write.**
A: When a post is published, its ID is written into every friend's precomputed feed in the cache. Reads are fast and real-time, but users with many friends cause huge write bursts (the hotkey problem), and work is wasted on inactive users.

**Q5. Explain fanout on read.**
A: Nothing is precomputed; when a user opens the feed, recent posts from everyone they follow are fetched and merged. No wasted work and no write hotkeys, but reads are slow.

**Q6. Which model would you choose?**
A: Hybrid: push for most users, because fast reads matter, and pull for celebrities. In our test, hybrid cut feed writes by 82% compared with push and kept p99 reads at 1.0 ms vs 4.2 ms for pull, with identical feeds.

**Q7. Why is a celebrity post a problem for push?**
A: One post becomes one write per follower. Our 84,585-follower account generated 1.3 seconds of writes for a single post on local Redis; with millions of followers, and network hops to many shards, it's far worse.

**Q8. Walk through the fanout service.**
A: Get friend IDs from the graph DB; get friend data from the user cache and filter by settings (mutes, selective sharing); send the friend list and post ID to a message queue; workers consume and append `<post_id, user_id>` to the news feed cache.

**Q9. Why store only IDs in the news feed cache, and why cap it?**
A: Full user and post objects would use enormous memory, and the objects already live in their own caches. Users rarely scroll past the most recent few hundred posts, so a cap keeps memory bounded with a low miss rate.

**Q10. How does feed retrieval work?**
A: Get post IDs from the feed cache, fetch the full user and post objects from the user and post caches (hydration), and return JSON. Images and videos come from a CDN.

**Q11. How would you make hydration fast?**
A: Batch the lookups (`MGET`, pipelines, multi-get) instead of one call per post. In our test that was 14× faster on local Redis, and the gap grows with network latency.

**Q12. Why cursor pagination instead of page numbers?**
A: New posts shift offsets, so offset pages repeat items (5 duplicates in our test). A cursor ("older than post ID X") is stable: 0 duplicates.

**Q13. What are the five cache layers?**
A: News feed (post IDs), content (post data, with a hot cache for popular posts), social graph (followers and following), action (liked, replied...), and counters (like, reply, follower counts).

**Q14. How do you handle hot keys like a viral post?**
A: Replicate hot keys to several shards and read a random replica, and/or cache them in-process on web servers. In our simulation the hottest shard went from 2.69× to 1.01× the average load. Consistent hashing alone can't split a single hot key.

**Q15. Why use a graph database for relationships?**
A: Relationships are first-class, so multi-hop queries like friend-of-friend recommendations are natural. In SQL each hop is a self-join, and the neighborhood explodes: 91 → 8,384 → everyone within 3 hops in our test.

**Q16. How do mutes and privacy settings affect the design?**
A: The fanout service filters recipients using user settings, but changes made after fanout must also be enforced on read, so filter again during retrieval.

**Q17. How do you avoid wasting fanout on inactive users?**
A: Push only to recently active followers and rebuild feeds by pull when inactive users return. That halved writes in our model.

**Q18. What happens when a post is deleted?**
A: Feed caches still hold its ID, but hydration finds it missing or marked deleted and drops it. Fetch a few extra IDs so pages stay full; optionally clean caches lazily.

**Q19. What's the risk with a fixed celebrity threshold?**
A: Authors who flip across it can have posts that were neither pushed (while a celebrity) nor pulled (after dropping below). Use hysteresis, a sticky flag, or a transition period.

**Q20. How big is the news feed cache?**
A: At 10M users × 500 IDs, about 570 GB with Redis's default skiplist sorted sets, or about 105 GB with the compact listpack encoding (we measured 114 vs 21 bytes per entry), with slower inserts as the trade-off.

**Q21. How would you add ranking?**
A: Treat the feed cache as a candidate set, then filter and score candidates at read time (affinity, engagement, recency, content type) before hydration.

**Q22. Why put a message queue between the fanout service and workers?**
A: The post API returns immediately, big fanouts are split into batches processed in parallel, workers scale with backlog, and failed batches can be retried (inserting the same post ID is idempotent).

**Q23. How do you scale the databases?**
A: Horizontal scaling with sharding (posts by ID, feeds by user), replication with read replicas, NoSQL where access is key-based, and eventual consistency for feeds with read-your-writes for a user's own posts.

**Q24. Any gotcha storing 64-bit post IDs in Redis sorted sets?**
A: Scores are doubles, exact only up to 2⁵³. Snowflake IDs (~2⁶¹) collapse to the same score, which breaks ordering and cursors (our cursor query returned nothing). Use score 0 with fixed-width members and lexicographic range queries, or score = millisecond timestamp with the ID as a tie-breaker.

**Q25. What metrics would you monitor?**
A: Peak QPS, feed refresh latency (p99), fanout lag (time from post to appearing in feeds), queue depth, cache hit rates per layer and hot-key load.

---

# 13. Cheat Sheet

```mermaid
flowchart LR
    subgraph publish["Publish"]
        P1["POST /v1/me/feed"] --> P2["Post service<br/>DB + cache"]
        P2 --> P3{"celebrity?"}
        P3 -->|"no"| P4["Fanout: graph DB, filter,<br/>queue, workers, feed cache"]
        P3 -->|"yes"| P5["no fanout"]
    end
    subgraph read["Read"]
        R1["GET /v1/me/feed?cursor"] --> R2["feed cache IDs<br/>+ celebrity posts"]
        R2 --> R3["merge, filter"]
        R3 --> R4["hydrate: MGET users, posts"]
        R4 --> R5["JSON + CDN URLs"]
    end
```

## Key numbers

| Item | Value |
| --- | --- |
| Scope | 10M DAU, 5,000 friends maximum, reverse chronological, media |
| Feed reads (assumed 10 per DAU) | ≈ 1,160 QPS |
| Posts (assumed) | ≈ 23/s → ≈ 4,600 fanout writes/s at 200 friends |
| Feed cache | 500 IDs/user: ~105–570 GB for 10M users |

## Measured in this guide

| Experiment | Result |
| --- | --- |
| Push vs hybrid writes | 9.63M vs 1.75M (82% fewer); memory 809 MB vs 66 MB |
| Read p99: push / hybrid / pull | 0.41 / 1.01 / 4.20 ms |
| One celebrity post via push | 84,585 writes, 1.3 s |
| Correctness | identical feeds 2,000/2,000 (Redis), 500/500 (Java) |
| Hydration | 20 GETs 1.26 ms vs MGET 0.09 ms |
| Pagination | offset 5 duplicates vs cursor 0 |
| Hot key | hottest shard 2.69× → 1.01× with replication |
| 64-bit IDs as Redis scores | precision lost: cursor query returned 0 of 3 older posts; lexicographic members fix it |

## Checklist

- [ ] Clarify platforms, features, order, friend limit, DAU, media
- [ ] Two APIs; publishing and building flows
- [ ] Web servers: auth + rate limiting
- [ ] Fanout on write vs read, then hybrid for celebrities
- [ ] Fanout service: graph DB → user cache and settings → MQ → workers → feed cache (IDs, capped)
- [ ] Retrieval: IDs → hydrate from user and post caches → JSON; media via CDN
- [ ] Five cache layers
- [ ] Extras: cursor pagination, hot keys, inactive users, deletes, ranking, 64-bit ID precision
- [ ] Wrap-up: DB scaling, stateless web tier, caching, multiple DCs, queues, metrics

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 11
- Facebook Help Center, "How News Feed Works"
- Raffi Krikorian, "Timelines at Scale" (QCon 2013)
- Bronson et al., "TAO: Facebook's Distributed Data Store for the Social Graph" (USENIX ATC 2013)
- Redis documentation: sorted sets, memory optimization (`zset-max-listpack-entries`)
- Chapters 4 (rate limiter), 5 (consistent hashing), 7 (unique IDs) and 10 (notifications) of this series

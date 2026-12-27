# A Framework for System Design Interviews

### A complete guide to Chapter 3 of *System Design Interview*: the 4-step framework, theory, diagrams, worked examples, scripts and practice questions

> **What this covers:** what a system design interview really tests, the **4-step framework** (understand the problem, high-level design, deep dive, wrap up), how to manage your time, the dos and don'ts, and two complete walkthroughs: the chapter's **news feed** example and a full **URL shortener** mock interview that applies every step.
>
> **How to read it:** Parts 0–1 explain the interview. Parts 2–5 cover the four steps in depth. Parts 6–7 cover dos, don'ts and time. Parts 8–9 are full worked examples. Parts 10–13 are communication techniques, evaluation rubric, practice questions and a cheat sheet.

---

## Table of contents

| Part | Topic |
| --- | --- |
| 0 | What a system design interview really is |
| 1 | The 4-step framework at a glance |
| 2 | Step 1: Understand the problem and establish design scope |
| 3 | Step 2: Propose a high-level design and get buy-in |
| 4 | Step 3: Design deep dive |
| 5 | Step 4: Wrap up |
| 6 | Dos and don'ts |
| 7 | Time allocation |
| 8 | Worked example: the chapter's news feed system |
| 9 | Full mock interview: URL shortener with all four steps |
| 10 | Communication techniques and useful phrases |
| 11 | How interviewers evaluate you |
| 12 | Practice prompts and interview questions |
| 13 | Cheat sheet and checklists |

---

# 0. What a System Design Interview Really Is

## 0.1 The intimidating question

"Design YouTube." "Design a news feed." "Design Google Drive." These questions are deliberately **vague and huge**. Real products like these took hundreds or thousands of engineers years to build. Nobody expects you to design one in an hour.

```mermaid
flowchart LR
    REAL["Real product<br/>thousands of engineers,<br/>years of work"] -.->|"not expected"| YOU["You in 45–60 minutes"]
    YOU -->|"expected"| SIM["A reasonable design for<br/>clarified requirements,<br/>with clear trade-offs"]
```

## 0.2 What the interview simulates

The interview simulates **two coworkers solving an ambiguous problem together**. The problem is open-ended and **there is no perfect answer**. The **design process** matters more than the final diagram.

```mermaid
flowchart LR
    AMB["Ambiguous problem"] --> COL["Collaborate:<br/>ask, propose, discuss"]
    COL --> SOL["Solution that meets<br/>agreed goals"]
    COL --> DEF["Defend choices<br/>with trade-offs"]
    COL --> FB["Respond to feedback<br/>constructively"]
```

| It lets you demonstrate | How |
| --- | --- |
| Design skill | Sensible components, data flow, scaling techniques |
| Defending choices | Explaining why, with trade-offs |
| Responding to feedback | Adjusting the design when the interviewer pushes back |

## 0.3 What's going on in the interviewer's head

The interviewer's main goal is to **assess you accurately**. Their worst outcome is an inconclusive interview with **not enough signals**. Give them signals.

```mermaid
mindmap
  root((Signals the interviewer looks for))
    Technical design
      components
      scaling techniques
      trade-offs
    Collaboration
      treats interviewer as teammate
      takes feedback
    Working under pressure
      stays calm
      keeps moving
    Resolving ambiguity
      clarifies requirements
      states assumptions
    Asking good questions
      specific
      relevant to the design
```

Many people think the interview is only about technical skill. It's much more: **collaboration, working under pressure, resolving ambiguity and asking good questions** are all evaluated, and many interviewers specifically look for good questions.

## 0.4 Red flags

```mermaid
flowchart TB
    RF["Red flags"] --> OE["Over-engineering<br/>design purity, ignoring trade-offs<br/>and compounding costs"]
    RF --> NM["Narrow-mindedness<br/>only one way to do things"]
    RF --> ST["Stubbornness<br/>ignoring feedback and hints"]
    RF --> JMP["Jumping to a solution<br/>without clarifying"]
    RF --> SIL["Thinking in silence"]
```

| Red flag | What it looks like | Better |
| --- | --- | --- |
| Over-engineering | Kafka, Kubernetes, sharding and microservices for 1,000 users | Fit the design to the stated scale |
| Narrow-mindedness | "The only right way is X" | "X or Y; I'd pick X because..." |
| Stubbornness | Ignoring the interviewer's concern | "Good point, let's adjust..." |
| Jumping in | Drawing boxes in minute one | Clarify for 3–10 minutes first |
| Silence | Long pauses with no explanation | Think out loud |

> **Over-engineering is costly in real life too:** complex systems cost more to build, run, debug and change, and companies pay for that. Interviewers watch for this tendency.

### Key takeaways

- The interview simulates collaborative problem solving on an ambiguous problem.
- The process and signals matter more than a "correct" final design.
- Avoid over-engineering, narrow-mindedness, stubbornness, jumping in and silence.

---

# 1. The 4-Step Framework at a Glance

Every system design interview is different, but every good one covers the same ground.

```mermaid
flowchart LR
    S1["Step 1<br/>Understand the problem<br/>and establish design scope"] --> S2["Step 2<br/>Propose high-level design<br/>and get buy-in"]
    S2 --> S3["Step 3<br/>Design deep dive"]
    S3 --> S4["Step 4<br/>Wrap up"]
```

| Step | Goal | Output | Time (45 min) |
| --- | --- | --- | --- |
| 1. Understand the problem | Know exactly what to build | Requirements, scale, assumptions | 3–10 min |
| 2. High-level design | Agree on a blueprint | Box diagram, data flows, APIs, estimates | 10–15 min |
| 3. Deep dive | Show depth on what matters most | Detailed design of 1–3 components, trade-offs | 10–25 min |
| 4. Wrap up | Leave a strong final impression | Bottlenecks, failures, operations, next scale | 3–5 min |

```mermaid
gantt
    title 45-minute interview plan
    dateFormat HH:mm
    axisFormat %H:%M
    section Step 1
    Clarify requirements and scope : 00:00, 8m
    section Step 2
    High-level design and buy-in : 00:08, 14m
    section Step 3
    Deep dive : 00:22, 18m
    section Step 4
    Wrap up : 00:40, 5m
```

> The axis shows elapsed time as hours:minutes (00:22 = minute 22).

### The framework is a loop, not a straight line

```mermaid
flowchart TD
    A["Clarify"] --> B["Propose"]
    B --> C{"Interviewer agrees?"}
    C -->|"no: feedback or new constraint"| A
    C -->|"yes"| D["Deep dive"]
    D --> E{"New issue found?"}
    E -->|"yes"| B
    E -->|"no"| F["Wrap up"]
```

### Key takeaways

- Four steps: understand, high-level design, deep dive, wrap up.
- Spend time in roughly the proportions shown; adjust to the interviewer.
- Expect to loop back as you learn more.

---

# 2. Step 1: Understand the Problem and Establish Design Scope

## 2.1 Don't be like Jimmy

The chapter tells the story of Jimmy, the student who always answers first, whether or not he has understood the question. In a classroom that might win praise. **In a system design interview it's a red flag.**

```mermaid
flowchart LR
    subgraph jimmy["Jimmy's approach"]
        J1["Hear question"] --> J2["Answer immediately"] --> J3["Designs the wrong system"]
    end
    subgraph better["Better approach"]
        B1["Hear question"] --> B2["Slow down, ask,<br/>state assumptions"] --> B3["Design the right system"]
    end
```

| Why fast answers hurt | Explanation |
| --- | --- |
| No bonus for speed | It isn't a trivia contest |
| Answering without understanding requirements | One of the biggest red flags |
| There's no single right answer | Requirements decide the design |
| Jumping to the final design | Likely leads to the **wrong** system |

One of an engineer's most important skills: **ask the right questions, make proper assumptions and gather the information needed to build the system.**

## 2.2 How the clarification loop works

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer
    participant W as Whiteboard
    C->>I: Specific question about requirements
    alt interviewer answers
        I-->>C: Direct answer
        C->>W: Write it under Requirements
    else interviewer says "you decide"
        I-->>C: Make an assumption
        C->>W: Write it under Assumptions
    end
    Note over C,W: these notes are reused in every later step
```

When the interviewer asks you to assume, **write the assumption down** (whiteboard, shared doc or paper). You'll need it later for estimates and trade-offs.

## 2.3 What to ask: the starter questions from the chapter

| Question | Why it matters |
| --- | --- |
| What specific features are we building? | Defines functional scope |
| How many users does the product have? | Drives scale, estimates, architecture |
| How fast does the company expect to scale (3 months, 6 months, 1 year)? | Avoids under- and over-engineering |
| What's the company's tech stack? What existing services can we use? | Simplifies the design (e.g. existing auth, queue, storage) |

## 2.4 A fuller question bank (by category)

```mermaid
flowchart TB
    Q["Clarifying questions"] --> F["Functional<br/>what does it do?"]
    Q --> SC["Scale<br/>how big?"]
    Q --> NF["Non-functional<br/>how well?"]
    Q --> CON["Constraints<br/>what limits us?"]
    Q --> OUT["Out of scope<br/>what can we skip?"]
```

| Category | Example questions |
| --- | --- |
| **Users and clients** | Web, mobile or both? Who are the users (consumers, businesses, internal)? |
| **Features** | What are the 2–3 most important features? Read-heavy or write-heavy? Real-time? |
| **Scale** | DAU/MAU? Requests per second? Data volume? Growth over 1 year? |
| **Data** | What data types (text, images, video)? Size limits? Retention? |
| **Performance** | Latency expectations (e.g. p99 < 200 ms)? Freshness? |
| **Availability and consistency** | Can we show slightly stale data? Is losing data acceptable? Availability target? |
| **Geography** | One region or global? |
| **Security and compliance** | Authentication? Privacy (GDPR)? Payments (PCI)? |
| **Existing systems** | Can we use existing services (auth, storage, queues)? Cloud provider? |
| **Out of scope** | Can we skip analytics, admin tools, billing? |

### Functional vs non-functional requirements

| Functional (what) | Non-functional (how well) |
| --- | --- |
| Users can publish posts | Feed loads in < 200 ms (p99) |
| Users see friends' posts in their feed | 99.99% availability |
| Posts can include images and videos | Eventual consistency acceptable (seconds) |
| Feed ordered newest first | Supports 10M DAU, growing 2× per year |

## 2.5 The chapter's example: clarifying a news feed system

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer
    C->>I: Is this a mobile app, a web app, or both?
    I-->>C: Both.
    C->>I: What are the most important features?
    I-->>C: Make a post and see friends' news feed.
    C->>I: Is the feed reverse chronological, or ranked by weight?
    I-->>C: Keep it simple: reverse chronological.
    C->>I: How many friends can a user have?
    I-->>C: 5,000.
    C->>I: What is the traffic volume?
    I-->>C: 10 million DAU.
    C->>I: Can the feed contain images and videos, or only text?
    I-->>C: Media files, both images and videos.
```

### Turning the answers into a requirements board

```mermaid
flowchart TB
    subgraph req["Requirements board: News feed"]
        direction TB
        FR["Functional<br/>• Publish a post<br/>• View friends' feed<br/>• Reverse chronological<br/>• Text, images, video"]
        SCALE["Scale<br/>• 10M DAU<br/>• Up to 5,000 friends per user"]
        CL["Clients<br/>• Web + mobile"]
        AS["Assumptions (write as you go)<br/>• Eventual consistency OK<br/>• Feed load p99 < 300 ms"]
        OOS["Out of scope<br/>• Ranking algorithm<br/>• Ads, comments, likes"]
    end
```

**Why each answer matters:**

| Answer | Design consequence |
| --- | --- |
| Web + mobile | One API backend serving both |
| Post + view feed | Two main flows: feed publishing and feed building |
| Reverse chronological | No ranking service needed; simple sort by time |
| 5,000 friends | Fanout to up to 5,000 feeds per post: matters for publishing |
| 10M DAU | Needs caching, horizontal scaling |
| Images and videos | Object storage + CDN |

## 2.6 Example 2: clarifying "Design a URL shortener"

| Candidate asks | Interviewer answers | Written as |
| --- | --- | --- |
| Can you give an example of how it works? | `https://long.example.com/a/b?c=d` → `https://tiny.url/y7keocwj` | Core use case |
| What's the traffic? | 100 million URLs generated per day | Scale |
| How short should the short URL be? | As short as possible | Constraint |
| Which characters are allowed? | 0–9, a–z, A–Z | Constraint |
| Can URLs be deleted or updated? | Assume no | Simplification |
| How long do we keep them? | 10 years | Retention |

## 2.7 Step 1 output checklist

| ✓ | Item |
| --- | --- |
| ☐ | 2–4 core features agreed |
| ☐ | Clients identified |
| ☐ | Scale numbers (DAU, data size, growth) |
| ☐ | Non-functional targets (latency, availability, consistency) |
| ☐ | Assumptions written down |
| ☐ | Out-of-scope list |

### Key takeaways

- Don't jump in: slow down and clarify for 3–10 minutes.
- Ask about features, users, scale, growth and the existing tech stack.
- Write answers and assumptions down; they drive every later decision.

---

# 3. Step 2: Propose a High-Level Design and Get Buy-In

## 3.1 Goals

Develop a **high-level design** and reach **agreement** with the interviewer. Collaborate throughout.

```mermaid
flowchart LR
    BP["1 Initial blueprint"] --> BOX["2 Box diagram<br/>key components"]
    BOX --> EST["3 Back-of-the-envelope<br/>does it fit the scale?"]
    EST --> UC["4 Walk through<br/>concrete use cases"]
    UC --> FB{"5 Interviewer<br/>feedback"}
    FB -->|"adjust"| BP
    FB -->|"buy-in"| NEXT["Step 3: deep dive"]
```

| Activity | Detail |
| --- | --- |
| Initial blueprint, ask for feedback | Treat the interviewer as a teammate; many good interviewers enjoy getting involved |
| Draw box diagrams | Clients (web/mobile), APIs, web servers, data stores, cache, CDN, message queue... |
| Back-of-the-envelope estimates | Check the blueprint fits the scale; **think out loud**; ask whether estimates are wanted before diving in |
| Walk through use cases | Frames the design and surfaces edge cases you hadn't considered |

## 3.2 The building blocks palette

These come straight from Chapter 1. Use only what the requirements justify.

```mermaid
flowchart TB
    subgraph clients["Clients"]
        WEB["Web"]
        MOB["Mobile"]
    end
    subgraph edge["Edge"]
        DNS["DNS"]
        CDN["CDN"]
        LB["Load balancer / API gateway"]
    end
    subgraph compute["Compute"]
        WS["Web / API servers"]
        WK["Workers"]
    end
    subgraph data["Data"]
        CACHE["Cache"]
        DB[("Database")]
        OBJ[("Object storage")]
        MQ[("Message queue")]
    end
    clients --> edge --> compute --> data
```

## 3.3 Should you include API endpoints and database schema?

**It depends on the problem.** Communicate with the interviewer.

| Problem | APIs/schema at this step? | Why |
| --- | --- | --- |
| "Design Google search" | Too low-level | The challenge is crawling, indexing, ranking at scale |
| "Design the backend of a multiplayer poker game" | Fair game | Game state, actions and data model are the core |
| "Design a URL shortener" | Yes, briefly | Two endpoints define the whole system |
| "Design a chat system" | Briefly | Message format and connection protocol matter |

```mermaid
flowchart TD
    Q{"Is the problem's difficulty mainly<br/>in the data model and API contract?"} -->|yes| YES["Sketch APIs and schema in Step 2"]
    Q -->|"no: mainly scale or algorithms"| NO["Keep to boxes and flows,<br/>add APIs in the deep dive if asked"]
    YES --> ASK["Either way: ask the interviewer"]
    NO --> ASK
```

## 3.4 Example: news feed high-level design

At the high level, the news feed has **two flows**:

| Flow | What happens |
| --- | --- |
| **Feed publishing** | A user publishes a post: data is written to cache/database and the post is populated into friends' news feeds |
| **News feed building** | A user's feed is built by aggregating friends' posts in reverse chronological order |

### APIs

```http
POST /v1/me/feed
Authorization: Bearer <token>
Content-Type: application/json

{ "content": "Hello world", "mediaIds": ["m_123"] }
```

```http
GET /v1/me/feed?cursor=<last_seen_post_id>&limit=20
Authorization: Bearer <token>
```

### Feed publishing (high level)

> The book's Figures 3-1 to 3-4 didn't survive the text extraction; the diagrams below are illustrations of the same flows. Chapter 11 of the book covers the full design.

```mermaid
flowchart TB
    U["User"] -->|"POST /v1/me/feed"| LB["Load balancer"]
    LB --> WS["Web servers"]
    WS --> PS["Post service"]
    WS --> FS["Fanout service"]
    WS --> NS["Notification service"]
    PS --> PC["Post cache"]
    PS --> PDB[("Post DB")]
    FS --> FC["News feed cache"]
```

### News feed building (high level)

```mermaid
flowchart TB
    U["User"] -->|"GET /v1/me/feed"| LB["Load balancer"]
    LB --> WS["Web servers"]
    WS --> NFS["News feed service"]
    NFS --> FC["News feed cache<br/>(post IDs per user)"]
```

### Walking through a concrete use case

```mermaid
sequenceDiagram
    participant A as Alice
    participant API as Web servers
    participant P as Post service
    participant F as Fanout service
    participant C as Feed cache
    participant B as Bob (Alice's friend)
    A->>API: publish "Hello world"
    API->>P: store post
    API->>F: fan out to Alice's friends
    F->>C: prepend post id to Bob's feed (and other friends')
    B->>API: open feed
    API->>C: read Bob's post ids
    API-->>B: feed including Alice's post
```

Walking through it raises good questions to discuss next: "What if Alice has 5,000 friends?", "What about celebrities with millions of followers?", "What if Bob blocked Alice?".

## 3.5 Back-of-the-envelope for the blueprint (quick)

```
10M DAU; assume each user loads the feed 10×/day and posts 2×/day
Feed reads  = 100M/day ÷ 10⁵ ≈ 1,000 QPS average (peak ~3,000)
Posts       = 20M/day  ÷ 10⁵ ≈ 200 QPS average
Fanout      = 200 posts/s × avg 500 friends ≈ 100K feed-cache writes/s → needs a queue and workers
```

The estimate immediately shows that **fanout is the hard part**, which is a natural candidate for the deep dive. (Ask the interviewer whether they want estimates before spending time on them.)

### Key takeaways

- Propose a blueprint, draw boxes, estimate, walk through use cases, then get agreement.
- Include APIs and schema only if they're central to the problem; ask.
- Use use cases to discover edge cases and candidate deep-dive topics.

---

# 4. Step 3: Design Deep Dive

## 4.1 Where you should be before diving in

```mermaid
flowchart LR
    A["✓ Agreed goals<br/>and feature scope"] --> B["✓ High-level blueprint<br/>sketched"]
    B --> C["✓ Feedback on the<br/>high-level design"]
    C --> D["✓ Ideas on what to focus on,<br/>based on the feedback"]
    D --> DD["Deep dive"]
```

## 4.2 Choosing what to dive into

Work with the interviewer to **identify and prioritize** components. Every interview differs:

```mermaid
flowchart TD
    H{"What does the interviewer signal?"} -->|"likes the high-level picture"| HL["Stay broad:<br/>more components, interactions,<br/>trade-offs"]
    H -->|"senior candidate"| PERF["Performance characteristics:<br/>bottlenecks, resource estimates"]
    H -->|"most common"| COMP["Details of specific components"]
```

| Problem | Interesting deep-dive topics |
| --- | --- |
| URL shortener | **Hash function** design: turning a long URL into a short one |
| Chat system | **Reducing latency**; **online/offline presence** |
| News feed | Fanout on write vs read; celebrity problem; feed cache design |
| Rate limiter | Algorithms (token bucket, sliding window); distributed counters |
| Key-value store | Partitioning, replication, consistency, failure detection |
| Web crawler | URL frontier, politeness, deduplication |
| Notification system | Reliability, retries, deduplication, third-party providers |
| YouTube | Video transcoding pipeline, CDN cost |
| Google Drive | File sync, conflict resolution, block-level upload |

### How to prioritize

```mermaid
quadrantChart
    title Choosing deep-dive topics
    x-axis Low relevance to requirements --> High relevance
    y-axis Low difficulty or risk --> High difficulty or risk
    quadrant-1 Dive here first
    quadrant-2 Mention briefly
    quadrant-3 Skip
    quadrant-4 Cover quickly
    Fanout for 5000 friends: [0.85, 0.85]
    Feed cache design: [0.75, 0.6]
    Media upload to CDN: [0.6, 0.35]
    Ranking algorithm details: [0.2, 0.8]
    Logging format: [0.15, 0.15]
```

## 4.3 Time management and avoiding unnecessary detail

It's easy to get carried away with minor details that **don't demonstrate your abilities**. Example from the chapter: explaining Facebook's EdgeRank feed-ranking algorithm in detail wastes precious time and doesn't show that you can design a scalable system.

| Spend time on | Avoid |
| --- | --- |
| Components that make the system scale or stay reliable | Proprietary algorithms in depth (EdgeRank) |
| Trade-offs between approaches | Exact library or framework configuration |
| Data flow and failure handling | Minor UI details |
| The interviewer's areas of interest | Topics you happen to know well but that don't matter here |

## 4.4 Example: news feed deep dive

The two most important use cases: **feed publishing** and **news feed retrieval**.

### Feed publishing deep dive

```mermaid
flowchart TB
    U["User"] -->|"POST /v1/me/feed"| LB["Load balancer"]
    LB --> WS["Web servers<br/>auth + rate limiting"]
    WS --> PS["Post service"] --> PC["Post cache"] & PDB[("Post DB")]
    WS --> NS["Notification service"]
    WS --> FS["Fanout service"]
    FS -->|"1 get friend ids"| GDB[("Graph DB<br/>friendships")]
    FS -->|"2 get friend settings<br/>(muted, blocked)"| UC["User cache / DB"]
    FS -->|"3 send friend list + post id"| MQ[("Message queue")]
    MQ --> FW["Fanout workers"]
    FW -->|"4 store post id<br/>in each friend's feed"| FC["News feed cache<br/>user id → list of post ids"]
```

#### Fanout on write vs fanout on read

```mermaid
flowchart LR
    subgraph push["Fanout on write (push)"]
        P1["New post"] --> P2["Write post id into every<br/>friend's feed cache now"]
        P2 --> P3["Reading the feed is fast"]
    end
    subgraph pull["Fanout on read (pull)"]
        Q1["New post"] --> Q2["Store once"]
        Q3["User opens feed"] --> Q4["Fetch recent posts from<br/>all friends and merge"]
    end
```

| | Fanout on write (push) | Fanout on read (pull) |
| --- | --- | --- |
| Feed read latency | Fast (precomputed) | Slower (computed on demand) |
| Write cost | High for users with many friends (the celebrity problem) | Low |
| Wasted work | Feeds computed for inactive users | None for inactive users |
| Freshness | Immediate | Immediate when read |
| Best for | Most users | Celebrities, inactive users |

**Hybrid approach:** push for most users, pull for celebrities (fetch their posts at read time and merge). Use consistent hashing to spread hot keys and load.

### News feed retrieval deep dive

```mermaid
flowchart TB
    U["User"] -->|"GET /v1/me/feed"| CDN["CDN<br/>(images, videos)"]
    U -->|"GET /v1/me/feed"| LB["Load balancer"]
    LB --> WS["Web servers"]
    WS --> NFS["News feed service"]
    NFS -->|"1 get post ids"| FC["News feed cache"]
    NFS -->|"2 hydrate posts"| PC["Post cache"]
    NFS -->|"3 hydrate authors"| UC["User cache"]
    NFS -->|"merge celebrity posts<br/>(pull)"| PC
    NFS -->|"4 fully hydrated feed JSON"| U
```

#### Cache layers

| Cache | Content |
| --- | --- |
| News feed | Post IDs per user (keep only recent N, e.g. 500) |
| Content | Post data; hot posts in a separate cache |
| Social graph | Followers / following |
| Action | Liked, replied, shared |
| Counters | Like, reply, follower counts |

### Key takeaways

- Before diving in, have agreed goals, a blueprint and feedback.
- Pick deep-dive topics with the interviewer: the most relevant and hardest parts first.
- Manage time; skip details that don't show system design skill.

---

# 5. Step 4: Wrap Up

## 5.1 Directions to take

```mermaid
flowchart TB
    W["Wrap up"] --> BN["Identify bottlenecks<br/>and improvements"]
    W --> RC["Recap the design"]
    W --> ERR["Error cases<br/>server failure, network loss"]
    W --> OPS["Operations<br/>monitoring, logs, rollout"]
    W --> NXT["Next scale curve<br/>1M → 10M users"]
    W --> REF["Refinements<br/>with more time"]
```

| Direction | What to say | Example (news feed) |
| --- | --- | --- |
| **Bottlenecks and improvements** | Never claim the design is perfect | "Fanout workers could lag during viral events; I'd add autoscaling on queue depth" |
| **Recap** | Especially if you proposed several options | "We push for normal users, pull for celebrities, cache post IDs..." |
| **Error cases** | Server failure, network loss | "If a fanout worker dies, the message is redelivered; writes to the feed cache are idempotent" |
| **Operations** | Metrics, logs, rollout | "Monitor feed latency p99, fanout lag, cache hit ratio; roll out behind a feature flag" |
| **Next scale curve** | What changes for 10× | "At 100M DAU: shard the post DB, multi-region, separate hot-post cache" |
| **Refinements** | What you'd add with more time | "Ranking, ads, notifications batching" |

## 5.2 Thinking about the next scale curve

```mermaid
flowchart LR
    A["Today: 1M users<br/>single DB + replicas,<br/>one region"] -->|"10×"| B["10M users<br/>cache everywhere,<br/>queues, CDN"]
    B -->|"10×"| C["100M users<br/>sharding,<br/>multiple data centers,<br/>split services"]
```

## 5.3 Error cases to mention

```mermaid
flowchart TD
    E["Failure"] --> E1["Web server dies<br/>→ load balancer removes it"]
    E --> E2["Cache node dies<br/>→ rebuild from DB, replicas"]
    E --> E3["Database primary dies<br/>→ promote replica"]
    E --> E4["Queue consumer dies<br/>→ message redelivered, idempotent handling"]
    E --> E5["Network partition / region outage<br/>→ failover to another region"]
```

### Key takeaways

- Never say the design is perfect; name bottlenecks and improvements.
- Recap, discuss failures and operations, and explain how to reach the next scale.
- The wrap-up is your last impression: make it count.

---

# 6. Dos and Don'ts

```mermaid
flowchart LR
    subgraph do["DO"]
        D1["Ask for clarification"]
        D2["Understand requirements"]
        D3["Remember: no single right answer"]
        D4["Communicate your thinking"]
        D5["Suggest multiple approaches"]
        D6["Design critical components first"]
        D7["Bounce ideas off the interviewer"]
        D8["Never give up"]
    end
    subgraph dont["DON'T"]
        N1["Be unprepared for typical questions"]
        N2["Jump in without clarifying"]
        N3["Go deep on one component too early"]
        N4["Hesitate to ask for hints"]
        N5["Think in silence"]
        N6["Assume you're done after the design"]
    end
```

## 6.1 Dos

| Do | Why |
| --- | --- |
| **Always ask for clarification**; don't assume your assumption is right | Avoid designing the wrong system |
| **Understand the requirements** | They determine every decision |
| **Remember there's no right or best answer** | A startup's design differs from one for millions of users |
| **Let the interviewer know what you're thinking** | They can only evaluate what they hear |
| **Suggest multiple approaches** | Shows breadth and trade-off thinking |
| **Agree on the blueprint, then detail components, critical ones first** | Spend time where it matters |
| **Bounce ideas off the interviewer** | A good interviewer acts like a teammate |
| **Never give up** | Persistence is a signal too |

## 6.2 Don'ts

| Don't | Instead |
| --- | --- |
| Be unprepared for typical questions | Practice common problems (rate limiter, URL shortener, chat, feed...) |
| Jump into a solution without clarifying | Spend 3–10 minutes on requirements |
| Go into too much detail on one component early | High-level first, then drill down |
| Hesitate to ask for hints when stuck | "Could you point me toward which area you'd like to explore?" |
| Think in silence | Narrate your reasoning |
| Think you're done once you've drawn the design | You're done when the interviewer says so; ask for feedback early and often |

### Startup vs large company: same question, different answers

```mermaid
flowchart LR
    Q["Design a photo-sharing app"] --> S["Startup, 10K users<br/>monolith + one DB + S3<br/>ship fast, low cost"]
    Q --> L["Big company, 100M users<br/>CDN, caches, sharding,<br/>queues, multi-region"]
```

Both answers are correct **for their requirements**. That's why clarifying matters.

---

# 7. Time Allocation

System design questions are broad; 45–60 minutes isn't enough to cover everything. **Time management is essential.** The chapter's rough guide for a **45-minute** session:

| Step | Time | Share |
| --- | --- | --- |
| 1. Understand the problem and establish design scope | 3–10 min | ~15% |
| 2. Propose high-level design and get buy-in | 10–15 min | ~30% |
| 3. Design deep dive | 10–25 min | ~45% |
| 4. Wrap up | 3–5 min | ~10% |

```mermaid
pie title Rough time split in a 45-minute interview
    "Step 1 Clarify (≈7 min)" : 7
    "Step 2 High-level (≈13 min)" : 13
    "Step 3 Deep dive (≈20 min)" : 20
    "Step 4 Wrap up (≈5 min)" : 5
```

These are rough numbers; the real split depends on the problem and the interviewer.

### Adapting for a 60-minute interview (suggested)

| Step | 45 min | 60 min |
| --- | --- | --- |
| Introductions | (often outside the 45) | ~3–5 min |
| 1. Clarify | 3–10 | 5–10 |
| 2. High-level design | 10–15 | 15–20 |
| 3. Deep dive | 10–25 | 20–25 |
| 4. Wrap up | 3–5 | 5 |
| Your questions for the interviewer | — | ~5 |

### Time checkpoints to watch

```mermaid
flowchart LR
    T0["0 min<br/>start clarifying"] --> T10["~10 min<br/>requirements done?<br/>if not, wrap them up"]
    T10 --> T25["~25 min<br/>high-level agreed?<br/>if not, ask to move on"]
    T25 --> T40["~40 min<br/>start wrap-up<br/>whatever the deep-dive state"]
    T40 --> T45["45 min<br/>end"]
```

### Key takeaways

- 45 minutes: ~3–10 clarify, 10–15 high-level, 10–25 deep dive, 3–5 wrap up.
- Use checkpoints to stay on track.
- The deep dive gets the most time; don't let Step 1 or 2 eat it.

---

# 8. Worked Example: The Chapter's News Feed System, Start to Finish

Parts 2–5 used the news feed example step by step. Here is the whole interview as one timeline, so you can see how the steps connect.

```mermaid
gantt
    title News feed interview, 45 minutes
    dateFormat HH:mm
    axisFormat %H:%M
    section Step 1
    Clients, features, ordering, friends, DAU, media : 00:00, 7m
    section Step 2
    APIs POST and GET feed : 00:07, 3m
    Publishing and building flows (boxes) : 00:10, 6m
    Quick estimates show fanout is the hard part : 00:16, 4m
    section Step 3
    Fanout service, queue, workers : 00:20, 8m
    Push vs pull, celebrity hybrid : 00:28, 6m
    Retrieval path and cache layers : 00:34, 6m
    section Step 4
    Bottlenecks, failures, monitoring, 10x scale : 00:40, 5m
```

### Final design (combined view)

```mermaid
flowchart TB
    U["Web + mobile clients"] --> CDN["CDN (media)"]
    U --> LB["Load balancer"]
    LB --> WS["Web servers<br/>auth, rate limiting"]
    WS --> PS["Post service"]
    WS --> NFS["News feed service"]
    WS --> FS["Fanout service"]
    WS --> NOTIF["Notification service"]
    PS --> PC["Post cache"]
    PS --> PDB[("Post DB")]
    FS --> GDB[("Graph DB")]
    FS --> MQ[("Message queue")]
    MQ --> FW["Fanout workers"]
    FW --> FC["News feed cache"]
    NFS --> FC
    NFS --> PC
    NFS --> UC["User cache"]
    PS --> OBJ[("Object storage<br/>images, videos")]
    OBJ --> CDN
```

### What made this a strong interview

| Step | Strong signal shown |
| --- | --- |
| 1 | Asked about clients, key features, ordering, friend limit, traffic, media: each answer changed the design |
| 2 | Two clear flows, simple APIs, estimate that pointed to fanout as the challenge |
| 3 | Push vs pull trade-off, hybrid for celebrities, queue + workers, cache layers |
| 4 | Named bottlenecks (viral posts, worker lag), failure handling, metrics, path to 10× |

---

# 9. Full Mock Interview: URL Shortener, All Four Steps

A complete walkthrough applying the framework to a classic, compact problem. (The book covers this system in full in Chapter 8; here the focus is on **how** to run the interview.)

## 9.1 Step 1: Understand the problem (≈ 5 min)

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer
    C->>I: Can you give an example of how it works?
    I-->>C: Long URL in, short URL out. Visiting the short URL redirects to the long one.
    C->>I: What is the traffic volume?
    I-->>C: 100 million URLs created per day.
    C->>I: How short should the short URL be?
    I-->>C: As short as possible.
    C->>I: Which characters are allowed?
    I-->>C: Digits and letters: 0-9, a-z, A-Z.
    C->>I: Can short URLs be deleted or updated?
    I-->>C: Assume no.
    C->>I: How long do we keep them?
    I-->>C: Assume 10 years.
    C->>I: Do we need analytics like click counts?
    I-->>C: Nice to have, not required.
```

**Requirements board:**

| Functional | Non-functional | Assumptions |
| --- | --- | --- |
| Shorten a long URL | High availability | 100M new URLs/day |
| Redirect short → long | Low redirect latency | Read:write = 10:1 |
| Short URL as short as possible, [0-9a-zA-Z] | Scalable, fault tolerant | 10-year retention, avg long URL 100 bytes |

## 9.2 Quick estimates (≈ 3 min)

```
Writes:  100M/day ÷ 86,400        ≈ 1,160/s
Reads:   10 × 1,160               ≈ 11,600/s
Records: 100M × 365 × 10          = 365 billion
Storage: 365B × 100 bytes         ≈ 36.5 TB
Length:  62^n ≥ 365 billion  →  n = 7   (62^7 ≈ 3.5 trillion)
```

```mermaid
flowchart LR
    N6["62^6 ≈ 56.8 billion<br/>too small"] --> N7["62^7 ≈ 3.5 trillion<br/>enough for 365 billion"]
```

## 9.3 Step 2: High-level design and buy-in (≈ 10 min)

### APIs

```http
POST /api/v1/data/shorten
Content-Type: application/json

{ "longUrl": "https://www.example.com/articles/2026/12/system-design?ref=newsletter" }

→ 201 Created
{ "shortUrl": "https://tiny.url/y7keocw" }
```

```http
GET /y7keocw

→ 301 Moved Permanently   (or 302 Found)
Location: https://www.example.com/articles/2026/12/system-design?ref=newsletter
```

### 301 vs 302 (a trade-off to raise)

| | 301 Moved Permanently | 302 Found (temporary) |
| --- | --- | --- |
| Browser caching | Browser caches; later clicks skip our server | Every click hits our server |
| Server load | Lower | Higher |
| Analytics | Lost after first visit | Every click trackable |
| Choose when | Minimizing load | Click analytics matter |

### Redirect flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as URL shortener
    participant T as Target site
    B->>S: GET https://tiny.url/y7keocw
    S->>S: look up y7keocw → long URL
    S-->>B: 301/302, Location: long URL
    B->>T: GET long URL
    T-->>B: page
```

### High-level architecture

```mermaid
flowchart TB
    U["Clients"] --> LB["Load balancer"]
    LB --> WS["Web servers (stateless)"]
    WS -->|"redirect: read"| CACHE["Cache<br/>shortURL → longURL"]
    CACHE -.->|"miss"| DB[("Database<br/>id, shortURL, longURL")]
    WS -->|"shorten: write"| DB
```

**Getting buy-in:** "Does this look reasonable before I dive into how short URLs are generated?"

## 9.4 Step 3: Deep dive (≈ 20 min)

### Data model

```sql
CREATE TABLE url (
    id        BIGINT PRIMARY KEY,
    short_url VARCHAR(7) UNIQUE NOT NULL,
    long_url  VARCHAR(2048) NOT NULL,
    created_at TIMESTAMP NOT NULL
);
CREATE INDEX idx_url_long ON url (long_url);   -- to return the same short URL for repeated long URLs
```

### Option A: hash + collision resolution

```mermaid
flowchart TD
    A["long URL"] --> B["hash (CRC32 / MD5 / SHA-1)"]
    B --> C["take first 7 characters"]
    C --> D{"short URL already in DB?"}
    D -->|"no"| E["save"]
    D -->|"yes: collision"| F["append a predefined string<br/>to the long URL"]
    F --> B
```

| Hash | Output length | First 7 chars used |
| --- | --- | --- |
| CRC32 | 8 hex chars | Yes |
| MD5 | 32 hex chars | Yes |
| SHA-1 | 40 hex chars | Yes |

Checking the DB for every collision is expensive; a **Bloom filter** can quickly test whether a short URL might already exist.

### Option B: base 62 conversion of a unique ID

```mermaid
flowchart LR
    LONG["long URL"] --> IDG["Unique ID generator<br/>(distributed, see Chapter 7)"]
    IDG -->|"id = 2009215674938"| B62["Base 62 encode"]
    B62 -->|"zn9edcu"| SAVE["save (id, shortURL, longURL)"]
```

Base 62 uses `0-9` (values 0–9), `a-z` (10–35) and `A-Z` (36–61).

```
Example: 11157 in base 62
11157 = 2 × 62² + 55 × 62 + 59
        2  → '2'
        55 → 'T'
        59 → 'X'
→ "2TX"
```

```java
public final class Base62 {
    private static final String ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";

    public static String encode(long id) {
        if (id == 0) return "0";
        StringBuilder sb = new StringBuilder();
        while (id > 0) {
            sb.append(ALPHABET.charAt((int) (id % 62)));
            id /= 62;
        }
        return sb.reverse().toString();
    }

    public static long decode(String s) {
        long id = 0;
        for (char c : s.toCharArray()) id = id * 62 + ALPHABET.indexOf(c);
        return id;
    }

    public static void main(String[] args) {
        System.out.println(encode(11157));   // 2TX
        System.out.println(decode("2TX"));   // 11157
    }
}
```

### Comparing the two options (the trade-off discussion)

| | Hash + collision resolution | Base 62 of unique ID |
| --- | --- | --- |
| Short URL length | Fixed (7) | Grows with the ID |
| Needs unique ID generator | No | Yes |
| Collisions | Possible, must resolve | None |
| Predictable next URL | No | Yes (security concern; can be mitigated) |

### Shortening flow (with base 62)

```mermaid
flowchart TD
    IN["long URL"] --> Q{"long URL already in DB?"}
    Q -->|"yes"| RET["return existing short URL"]
    Q -->|"no"| GEN["generate unique ID"]
    GEN --> ENC["base 62 encode"]
    ENC --> SAVE["save id, shortURL, longURL"]
    SAVE --> OUT["return short URL"]
```

### Redirect flow (with cache)

```mermaid
flowchart LR
    U["User clicks tiny.url/zn9edcu"] --> LB["Load balancer"] --> WS["Web server"]
    WS --> C{"in cache?"}
    C -->|"hit"| R["302 to long URL"]
    C -->|"miss"| DB[("DB")] --> FILL["store in cache"] --> R
```

## 9.5 Step 4: Wrap up (≈ 5 min)

| Topic | What to say |
| --- | --- |
| Bottlenecks | Hot short URLs: cache with high hit ratio; ID generator must be highly available |
| Rate limiting | Limit shorten requests per IP/user to prevent abuse |
| Scaling web tier | Stateless servers behind the load balancer, autoscaled |
| Scaling data tier | Replicas for reads; shard by short URL or ID at 36.5 TB over 10 years |
| Analytics | Use 302 + async click events to a queue |
| Availability and consistency | Replicated cache and DB, multi-zone |
| Recap | "Base 62 of a distributed unique ID, cache-first redirects, replicated DB..." |

### Final design

```mermaid
flowchart TB
    U["Clients"] --> RL["Rate limiter"]
    RL --> LB["Load balancer"]
    LB --> WS["Stateless web servers"]
    WS --> IDG["Distributed ID generator"]
    WS --> CACHE["Redis cache"]
    WS --> DB[("DB primary + replicas<br/>sharded at scale")]
    WS -->|"click events"| MQ[("Queue")] --> AN["Analytics"]
```

---

# 10. Communication Techniques and Useful Phrases

## 10.1 Think out loud

```mermaid
flowchart LR
    TH["What you're thinking"] --> SAY["Say it"] --> INT["Interviewer can<br/>follow, help, evaluate"]
```

| Situation | Useful phrase |
| --- | --- |
| Starting | "Before designing, I'd like to clarify a few requirements." |
| Assuming | "I'll assume X. Does that sound reasonable?" |
| Prioritizing | "I'll focus on posting and reading the feed; ranking is out of scope unless you'd like it." |
| Estimating | "Would a quick back-of-the-envelope estimate be useful here?" |
| Proposing | "Here's an initial blueprint. I'd love your feedback before going deeper." |
| Offering options | "We could do A or B. A is simpler but B scales better for celebrities; I'd start with A and..." |
| Choosing a deep dive | "Which area would you like me to go deeper into: fanout or caching?" |
| Stuck | "I'm weighing two approaches; could you give me a hint about which direction you're interested in?" |
| Receiving pushback | "Good point. That would break under X; let me adjust by..." |
| Time check | "I'm conscious of time. Should I move to the deep dive?" |
| Wrapping up | "Let me recap the design and then discuss bottlenecks and what I'd improve." |

## 10.2 Handling hints and pushback

```mermaid
flowchart TD
    H["Interviewer pushes back<br/>or gives a hint"] --> L["Listen fully"]
    L --> A["Acknowledge<br/>'That's a good point'"]
    A --> E{"Is the concern valid<br/>for our requirements?"}
    E -->|"yes"| ADJ["Adjust the design,<br/>explain the change"]
    E -->|"partly / no"| EXP["Explain your reasoning politely,<br/>offer an alternative"]
    ADJ --> CONT["Continue"]
    EXP --> CONT
```

Hints are not penalties; **ignoring** them is. Interviewers often steer you toward the topics they want to evaluate.

## 10.3 Whiteboard / shared-doc layout

```mermaid
flowchart LR
    subgraph board["Suggested board layout"]
        direction LR
        L["LEFT column<br/>Requirements<br/>Assumptions<br/>Estimates<br/>APIs"]
        M["CENTER<br/>Architecture<br/>diagram"]
        R["RIGHT column<br/>Deep-dive details<br/>Trade-off tables<br/>Open questions"]
    end
```

Keeping requirements and estimates visible lets you refer back to them ("we said 10M DAU, so...").

---

# 11. How Interviewers Evaluate You

## 11.1 Typical evaluation dimensions

```mermaid
flowchart TB
    EV["Evaluation"] --> P["Problem exploration<br/>requirements, ambiguity"]
    EV --> D["Design quality<br/>components, data flow, scale"]
    EV --> T["Trade-offs<br/>alternatives, justification"]
    EV --> DEP["Technical depth<br/>deep dive knowledge"]
    EV --> C["Communication<br/>clarity, collaboration"]
    EV --> TM["Time management<br/>pacing, prioritization"]
```

| Dimension | Weak signal | Strong signal |
| --- | --- | --- |
| Problem exploration | Starts drawing immediately; misses key requirements | Asks targeted questions; writes requirements and assumptions |
| High-level design | Missing core components or flows | Clear, complete blueprint matching requirements |
| Trade-offs | One option, no justification | Multiple options with reasoned choice |
| Depth | Vague on how components work | Detailed, correct reasoning on critical parts |
| Scalability | Ignores scale or over-engineers | Design fits stated scale and explains next steps |
| Communication | Silent, defensive, unclear | Narrates, collaborates, adapts to feedback |
| Time management | Stuck on one detail, no wrap-up | Balanced steps, clear wrap-up |

## 11.2 What changes with seniority

| Level | Typical expectations |
| --- | --- |
| Junior / mid | Reasonable high-level design, basic scaling concepts, good communication |
| Senior | Drives the interview, identifies bottlenecks proactively, deep trade-offs, resource estimates |
| Staff+ | Broader context (operations, cost, org impact), multiple valid architectures, failure modes, evolution over time |

---

# 12. Practice Prompts and Interview Questions

## 12.1 Practice prompts: what to clarify and where to dive

| Prompt | Key clarifying questions | Likely deep-dive topics |
| --- | --- | --- |
| Design a rate limiter | Client or server side? Limit by IP, user, API key? Distributed? | Token bucket vs sliding window; Redis counters; race conditions |
| Design a chat system | 1:1 or group? Group size? Online presence? Message history retention? | WebSockets; message storage; presence; latency |
| Design a notification system | Push, SMS, email? Volume? Soft real-time? | Queues per channel; retries; deduplication; templates |
| Design a web crawler | Purpose (search, archive)? Pages per month? Content types? | URL frontier; politeness; dedup; robots.txt |
| Design YouTube | Upload and watch? Video sizes? Resolutions? Global? | Transcoding pipeline; CDN cost; resumable upload |
| Design Google Drive | File size limits? Sync across devices? Sharing? | Block-level upload/sync; conflict resolution; metadata DB |
| Design an e-commerce checkout | Payment methods? Inventory consistency? Peak events? | Saga/outbox; idempotent payments; inventory reservation |

## 12.2 Questions about the framework itself

**Q1. What's the purpose of a system design interview if nobody can design a real product in an hour?**
A: It simulates two coworkers solving an ambiguous problem, testing design skill, ability to defend choices, respond to feedback, collaborate, handle ambiguity and ask good questions. The process matters more than the final design.

**Q2. What are the four steps of the framework?**
A: (1) Understand the problem and establish design scope, (2) propose a high-level design and get buy-in, (3) design deep dive, (4) wrap up.

**Q3. Why shouldn't you answer immediately?**
A: Answering without understanding requirements is a major red flag and likely leads to designing the wrong system. There's no bonus for speed.

**Q4. What should you do if the interviewer tells you to make your own assumptions?**
A: Make reasonable ones, state them clearly and write them down; you'll reference them later for estimates and trade-offs.

**Q5. Name four questions you'd ask in Step 1.**
A: What specific features are we building? How many users? How fast will it scale over 3, 6 and 12 months? What's the existing tech stack and which services can we reuse? (Plus latency, availability, consistency and data questions.)

**Q6. What does "get buy-in" mean in Step 2?**
A: Present an initial blueprint, ask for feedback and reach agreement with the interviewer before investing time in details, treating them as a teammate.

**Q7. When should you include API endpoints and database schema?**
A: When they're central to the problem (e.g. a multiplayer poker backend, a URL shortener). For very large problems (e.g. Google search) they're too low-level at that stage. Ask the interviewer.

**Q8. How do you choose what to deep dive into?**
A: Work with the interviewer to identify and prioritize components: usually the most critical, hardest or riskiest parts for the requirements (e.g. hash function for a URL shortener, latency and presence for chat). Follow hints about what they want.

**Q9. Why is discussing EdgeRank in detail a bad idea?**
A: It consumes time without demonstrating the ability to design a scalable system. Focus on details that show system design skill.

**Q10. What should you cover in the wrap-up?**
A: Bottlenecks and improvements (never claim perfection), a recap, error cases, operations (monitoring, logs, rollout), the next scale curve (e.g. 1M → 10M users) and refinements you'd make with more time.

**Q11. How would you split 45 minutes?**
A: Roughly 3–10 minutes clarifying, 10–15 on high-level design, 10–25 on the deep dive and 3–5 wrapping up, adjusted to the problem and the interviewer.

**Q12. What is over-engineering and why is it a red flag?**
A: Designing for purity or hypothetical scale while ignoring trade-offs and costs. Over-engineered systems are costly to build and operate, and interviewers watch for this tendency.

**Q13. What should you do if you get stuck?**
A: Say what you're considering, ask for a hint, simplify the problem or move to another component and come back. Don't stay silent and don't give up.

**Q14. Why "suggest multiple approaches"?**
A: It shows breadth and trade-off reasoning, and lets the interviewer steer toward what they want to evaluate.

**Q15. Why does "no right answer" matter?**
A: Solutions depend on requirements: a startup's design differs from one for millions of users. Your job is to design for the clarified requirements and explain why.

**Q16. When is the interview over?**
A: When the interviewer says so. Ask for feedback early and often rather than assuming you're done once the design is drawn.

---

# 13. Cheat Sheet and Checklists

## 13.1 The framework on one page

```mermaid
flowchart TB
    subgraph s1["STEP 1 · Understand (3–10 min)"]
        A1["Features, users, scale, growth,<br/>tech stack, constraints"]
        A2["Write requirements + assumptions"]
    end
    subgraph s2["STEP 2 · High-level (10–15 min)"]
        B1["Blueprint + box diagram"]
        B2["Estimates, use cases,<br/>APIs if relevant"]
        B3["Get buy-in"]
    end
    subgraph s3["STEP 3 · Deep dive (10–25 min)"]
        C1["Prioritize critical components<br/>with the interviewer"]
        C2["Trade-offs, avoid irrelevant detail"]
    end
    subgraph s4["STEP 4 · Wrap up (3–5 min)"]
        D1["Bottlenecks, recap, errors,<br/>operations, next scale, refinements"]
    end
    s1 --> s2 --> s3 --> s4
```

## 13.2 Printable checklists

**Step 1: Understand**
- [ ] Asked about features (top 2–3)
- [ ] Asked about users, DAU, growth
- [ ] Asked about data types, latency, availability, consistency
- [ ] Asked about existing stack/services
- [ ] Wrote requirements, assumptions, out-of-scope

**Step 2: High-level design**
- [ ] Drew clients → edge → services → data
- [ ] Sketched APIs/schema if relevant
- [ ] Did quick estimates (after asking)
- [ ] Walked through 1–2 use cases
- [ ] Asked: "Does this look reasonable?"

**Step 3: Deep dive**
- [ ] Agreed on focus areas
- [ ] Explained critical components in detail
- [ ] Compared alternatives with trade-offs
- [ ] Watched the clock

**Step 4: Wrap up**
- [ ] Named bottlenecks and improvements
- [ ] Recapped the design
- [ ] Covered failures and operations
- [ ] Explained the next scale curve

## 13.3 Dos and don'ts summary

| Do | Don't |
| --- | --- |
| Clarify; don't trust your own assumptions blindly | Jump in without clarifying |
| Understand the requirements | Be unprepared for common problems |
| Remember there's no single right answer | Go deep on one component too early |
| Communicate your thinking | Think in silence |
| Offer multiple approaches | Hesitate to ask for hints |
| Detail critical components first | Assume you're done before the interviewer says so |
| Treat the interviewer as a teammate | Over-engineer |
| Never give up | Be stubborn about your first idea |

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 3 (this framework), Chapter 8 (URL shortener) and Chapter 11 (news feed)
- The Chapter 1 and Chapter 2 guides in this series: building blocks and estimation used in Steps 2 and 3

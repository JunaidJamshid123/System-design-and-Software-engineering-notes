# Design a Rate Limiter

### A complete guide to Chapter 4 of *System Design Interview*: theory, algorithms, diagrams, the full system design, Redis and Spring Boot implementations, and interview questions

> **What this covers:** why rate limiters exist, how to scope the problem, where to place a rate limiter, the **five rate-limiting algorithms** (each with diagrams, worked examples, pros and cons and code), the high-level and detailed architecture, rules, HTTP responses and headers, **distributed challenges** (race conditions, synchronization, fault tolerance), performance, monitoring, capacity estimates and a ready-to-use Spring Boot + Redis implementation.
>
> **Verified examples:** every algorithm trace in this guide was produced by running the Java code in section 3.8, and every Redis Lua script was tested against a real Redis server. The race-condition numbers in section 6.2 come from an actual run.
>
> **Running example:** ShopSphere, the e-commerce platform from the Chapter 2 guide (78K requests/s at the daily peak, 260K/s on Black Friday).

---

## Table of contents

| Part | Topic |
| --- | --- |
| 0 | What a rate limiter is and why we need it |
| 1 | Step 1: Understand the problem and establish design scope |
| 2 | Step 2: Where to put the rate limiter |
| 3 | Rate-limiting algorithms (all five, with code) |
| 4 | High-level architecture |
| 5 | Step 3 deep dive: rules, responses, headers, detailed design |
| 6 | Rate limiting in a distributed environment |
| 7 | Performance optimization and fault tolerance |
| 8 | Monitoring and tuning |
| 9 | Capacity estimation for the rate limiter |
| 10 | Implementations: Redis Lua, Spring Boot filter, gateways, NGINX, iptables |
| 11 | Step 4 wrap-up topics |
| 12 | Mock interview walkthrough |
| 13 | Interview questions and answers |
| 14 | Cheat sheet |

---

# 0. What a Rate Limiter Is and Why We Need It

## 0.1 Definition

A **rate limiter** controls how much traffic a client or service can send in a given period. For HTTP APIs, it caps the **number of requests** allowed per time window; requests beyond the threshold are **blocked** (or delayed).

```mermaid
flowchart LR
    C["Client"] -->|"requests"| RL{"Rate limiter<br/>within the limit?"}
    RL -->|"yes"| API["API servers"]
    RL -->|"no"| REJ["Blocked<br/>HTTP 429 Too Many Requests"]
```

### Everyday examples

| Rule | Limited by | Window |
| --- | --- | --- |
| A user can write no more than 2 posts per second | User ID | 1 second |
| At most 10 accounts can be created per day from one IP address | IP address | 1 day |
| Rewards can be claimed at most 5 times per week from one device | Device ID | 1 week |
| ShopSphere: at most 5 login attempts per minute per IP | IP | 1 minute |
| ShopSphere: at most 10 checkout requests per minute per user | User ID | 1 minute |

## 0.2 Why rate limit?

```mermaid
flowchart TB
    W["Why rate limit?"] --> DOS["Prevent resource starvation<br/>from DoS attacks,<br/>intentional or not"]
    W --> COST["Reduce cost<br/>fewer servers, protect<br/>paid third-party APIs"]
    W --> OVL["Prevent overload<br/>filter bots and<br/>misbehaving clients"]
    W --> FAIR["Fairness<br/>one tenant can't starve others"]
    W --> SEC["Security<br/>slow brute-force logins,<br/>scraping, card testing"]
```

| Benefit | Explanation | Example |
| --- | --- | --- |
| **Prevent DoS / resource starvation** | Excess calls are blocked before they consume resources | Almost all large public APIs enforce limits; the book cites Twitter (300 tweets per 3 hours) and Google Docs (300 read requests per user per 60 s) as examples at the time of writing |
| **Reduce cost** | Fewer servers; reserve capacity for high-priority APIs; cap per-call charges | Credit checks, payment calls, health records from paid APIs |
| **Prevent server overload** | Filter traffic from bots and misbehaving users | A buggy mobile release retrying in a tight loop |
| Fairness (extra) | Per-tenant quotas in multi-tenant systems | Each seller's API key limited separately |
| Security (extra) | Slows brute-force and abuse | Login, password reset, coupon redemption |

```mermaid
sequenceDiagram
    participant Bot as Misbehaving client
    participant RL as Rate limiter
    participant API as API servers
    participant PAY as Paid credit-check API
    Bot->>RL: 1,000 credit checks per second
    RL->>API: first 10 per second
    API->>PAY: 10 paid calls per second
    RL-->>Bot: 990 per second rejected with 429
    Note over API,PAY: servers stay healthy, cost stays bounded
```

### Key takeaways

- A rate limiter caps requests per client per time window and blocks the excess.
- It prevents DoS, controls cost and protects servers; it also improves fairness and security.
- Limits can apply to users, IPs, devices, API keys or the whole system.

---

# 1. Step 1: Understand the Problem and Establish Design Scope

## 1.1 Clarifying conversation (from the chapter)

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer
    C->>I: Client-side rate limiter or server-side API rate limiter?
    I-->>C: Server-side API rate limiter.
    C->>I: Throttle by IP, user ID or other properties?
    I-->>C: Flexible enough to support different sets of throttle rules.
    C->>I: What scale? Startup or a big company with many users?
    I-->>C: It must handle a large number of requests.
    C->>I: Will it work in a distributed environment?
    I-->>C: Yes.
    C->>I: A separate service, or implemented in application code?
    I-->>C: Your design decision.
    C->>I: Do we need to inform users who are throttled?
    I-->>C: Yes.
```

### Extra questions worth asking

| Question | Why it matters |
| --- | --- |
| Hard limit, or can clients briefly exceed it? | Hard vs soft limiting, algorithm choice |
| Should bursts be allowed? | Token bucket vs leaky bucket |
| How accurate must it be? | Sliding log (exact) vs sliding counter (approximate) |
| What happens if the rate limiter fails: allow or block? | Fail-open vs fail-closed |
| One region or global? | Synchronization and latency |
| Should throttled requests be dropped or queued? | Queue for later processing (e.g. orders) |

## 1.2 Requirements

```mermaid
flowchart TB
    subgraph fr["Functional"]
        F1["Accurately limit excessive requests"]
        F2["Flexible rules: by IP, user, API key, endpoint..."]
        F3["Inform throttled users clearly<br/>(429 + headers)"]
    end
    subgraph nfr["Non-functional"]
        N1["Low latency: must not slow down HTTP responses"]
        N2["Use as little memory as possible"]
        N3["Distributed: shared across servers and processes"]
        N4["High fault tolerance: a cache outage<br/>must not take down the system"]
    end
```

| Requirement | Design implication |
| --- | --- |
| Accurately limit excessive requests | Atomic counters, suitable algorithm |
| Low latency | In-memory store (Redis), one round trip per check, no locks |
| Little memory | Counter-based algorithms, TTLs on keys |
| Distributed | Centralized shared state, not per-server memory |
| Exception handling | HTTP 429, rate-limit headers |
| High fault tolerance | Timeouts, fail-open policy, Redis replication |

### Key takeaways

- Scope: server-side, flexible rules, large scale, distributed, inform throttled users.
- Non-functional goals: accuracy, low latency, low memory, fault tolerance.
- Also clarify bursts, accuracy, failure policy and geography.

---

# 2. Step 2: Where to Put the Rate Limiter

## 2.1 Three options

```mermaid
flowchart TB
    subgraph a["A. Client side"]
        C1["Client with built-in limiter"] --> S1["API servers"]
    end
    subgraph b["B. Server side (inside the API servers)"]
        C2["Client"] --> S2["API servers<br/>+ rate limiter in code"]
    end
    subgraph c["C. Middleware / API gateway"]
        C3["Client"] --> MW["Rate limiter middleware<br/>or API gateway"] --> S3["API servers"]
    end
```

| Placement | Pros | Cons |
| --- | --- | --- |
| **Client side** | Saves network calls when clients cooperate | Unreliable: requests can be forged by malicious actors; you may not control the client |
| **Server side (in application code)** | Full control of algorithm and rules; access to user context | Every service must implement it; couples limiting with business code |
| **Middleware / API gateway** | One place for all APIs; requests blocked before reaching services | Gateway's algorithm choices may be limited; another component |

Client-side limiting is still useful as **good manners** (e.g. a mobile app throttling its own retries), but it can never be the enforcement point.

## 2.2 How the middleware throttles: the 2 requests/second example

```mermaid
sequenceDiagram
    participant C as Client
    participant RL as Rate limiter middleware
    participant API as API servers
    Note over RL: rule: 2 requests per second
    C->>RL: request 1 (t = 0.1 s)
    RL->>API: forward
    API-->>C: 200 OK
    C->>RL: request 2 (t = 0.4 s)
    RL->>API: forward
    API-->>C: 200 OK
    C->>RL: request 3 (t = 0.8 s)
    RL-->>C: 429 Too Many Requests
```

**HTTP 429 Too Many Requests** means the user has sent too many requests in a given amount of time.

## 2.3 API gateways

In microservice architectures, rate limiting is usually implemented in an **API gateway**: a (often fully managed) component that also handles SSL termination, authentication, IP allow-listing, static content and routing.

```mermaid
flowchart LR
    C["Clients"] --> GW["API gateway<br/>• rate limiting<br/>• TLS termination<br/>• authentication<br/>• IP allow-list<br/>• routing"]
    GW --> O["order-service"]
    GW --> P["payment-service"]
    GW --> CAT["catalog-service"]
```

Examples: AWS API Gateway, Azure API Management, Google Apigee, Kong, Spring Cloud Gateway, Envoy-based gateways, NGINX.

## 2.4 Server code or gateway? Guidelines

There's **no absolute answer**. It depends on your tech stack, engineering resources, priorities and goals.

```mermaid
flowchart TD
    Q1{"Already using an API gateway<br/>for auth, routing, IP allow-list?"} -->|yes| GW["Add rate limiting to the gateway"]
    Q1 -->|no| Q2{"Enough engineering time<br/>to build and run your own?"}
    Q2 -->|no| COMM["Use a commercial / managed gateway"]
    Q2 -->|yes| Q3{"Need a specific algorithm or<br/>rules the gateway can't do?"}
    Q3 -->|yes| OWN["Implement server-side<br/>(or a dedicated rate limiter service)"]
    Q3 -->|no| GW2["Gateway or library-based filter"]
```

| Guideline | Detail |
| --- | --- |
| Evaluate your tech stack | Is your language efficient for this? Do you have a cache (Redis)? |
| Pick the algorithm that fits the business | Own implementation = full control; third-party gateway = limited choices |
| Already have a gateway? | Add rate limiting there |
| Limited engineering resources? | A commercial API gateway is the better option |

### Layered limits in practice

```mermaid
flowchart LR
    C["Client"] --> EDGE["CDN / WAF<br/>coarse per-IP limits,<br/>DDoS protection"]
    EDGE --> GW["API gateway<br/>per user / API key limits"]
    GW --> SVC["Service<br/>business limits:<br/>5 coupon redemptions per day"]
    SVC --> OUT["Outbound limiter<br/>protects paid third-party APIs"]
```

### Key takeaways

- Client-side limiting can't be trusted for enforcement.
- Middleware or an API gateway is the common choice; server code gives full control.
- Decide based on existing stack, algorithm needs and engineering capacity.

---

# 3. Rate-Limiting Algorithms

```mermaid
flowchart TB
    ALG["Rate-limiting algorithms"] --> TB["Token bucket"]
    ALG --> LB["Leaking (leaky) bucket"]
    ALG --> FW["Fixed window counter"]
    ALG --> SL["Sliding window log"]
    ALG --> SC["Sliding window counter"]
```

## 3.1 Token bucket

The most widely used algorithm: simple, well understood and used by many internet companies; the chapter notes that **Amazon and Stripe** use it to throttle API requests.

### How it works

```mermaid
flowchart LR
    REF["Refiller<br/>adds tokens at a fixed rate<br/>(e.g. 2 per second)"] -->|"tokens"| BUCKET["Bucket<br/>capacity 4"]
    BUCKET -.->|"full: extra tokens overflow"| OVF["discarded"]
    REQ["Request"] --> CHK{"Token available?"}
    BUCKET --> CHK
    CHK -->|"yes: take 1 token"| PASS["Forward to API"]
    CHK -->|"no"| DROP["Drop (429)"]
```

1. The bucket has a **predefined capacity**. Tokens are added at a preset rate; once full, extra tokens overflow.
2. **Each request consumes one token.**
3. Enough tokens → take one and let the request through. Not enough → drop the request.

### Worked trace (capacity 4, refill 2 tokens/second)

Produced by running the `TokenBucket` class in section 3.8:

| Time | Requests | Result | Tokens left |
| --- | --- | --- | --- |
| 0.0 s | 5 (burst) | allow, allow, allow, allow, **DROP** | 0 |
| 0.5 s | 1 | allow (1 token refilled) | 0 |
| 1.0 s | 2 | allow, **DROP** | 0 |
| 3.0 s | 3 | allow, allow, allow (refilled to the cap of 4) | 1 |

```mermaid
sequenceDiagram
    participant C as Client
    participant B as Token bucket (cap 4, +2/s)
    Note over B: t=0.0 s tokens = 4
    C->>B: 5 requests
    B-->>C: 4 allowed, 1 dropped (tokens 0)
    Note over B: t=0.5 s +1 token
    C->>B: 1 request
    B-->>C: allowed (tokens 0)
    Note over B: t=1.0 s +1 token
    C->>B: 2 requests
    B-->>C: 1 allowed, 1 dropped
    Note over B: t=3.0 s +4 tokens, capped at 4
    C->>B: 3 requests
    B-->>C: 3 allowed (tokens 1)
```

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb, #dc2626"
---
xychart-beta
    title "Tokens in the bucket just before each burst (cap 4, +2/s)"
    x-axis ["t=0.0", "t=0.5", "t=1.0", "t=3.0"]
    y-axis "tokens" 0 --> 4
    bar [4, 1, 1, 4]
```

### Parameters

| Parameter | Meaning |
| --- | --- |
| **Bucket size** | Maximum tokens = maximum burst |
| **Refill rate** | Tokens added per second = sustained rate |

### How many buckets?

| Rule | Buckets |
| --- | --- |
| 1 post/s, 150 friend adds/day, 5 likes/s per user | **3 buckets per user** (one per endpoint) |
| Throttle by IP address | One bucket per IP |
| Global cap of 10,000 requests/s | One global bucket shared by all requests |

### Pros and cons

| Pros | Cons |
| --- | --- |
| Easy to implement | Two parameters (size, refill rate) can be hard to tune |
| Memory efficient (two numbers per bucket) | |
| **Allows short bursts** while enforcing an average rate | |

## 3.2 Leaking (leaky) bucket

Like the token bucket, but requests are **processed at a fixed rate**, usually with a **FIFO queue**. The chapter mentions **Shopify** uses leaky buckets.

```mermaid
flowchart LR
    REQ["Incoming requests"] --> FULL{"Queue full?"}
    FULL -->|"no"| Q[["FIFO queue<br/>(bucket size)"]]
    FULL -->|"yes"| DROP["Drop"]
    Q -->|"fixed outflow rate<br/>e.g. 1 request/s"| PROC["Process"]
```

1. Request arrives → if the queue isn't full, add it; otherwise drop it.
2. Requests are pulled from the queue and processed at **regular intervals**.

### Worked trace (queue size 3, outflow 1 request/second)

| Time | Request | Result |
| --- | --- | --- |
| 0 s | 5 requests | queued, queued, queued, **DROP**, **DROP** |
| 1 s | 1 request | queued (one slot freed by the outflow) |
| 1 s | 1 more | **DROP** (queue full again) |

### Parameters

| Parameter | Meaning |
| --- | --- |
| **Bucket size** | Queue size: how many requests can wait |
| **Outflow rate** | How many requests are processed per second |

### Token bucket vs leaky bucket

```mermaid
flowchart LR
    subgraph tb["Token bucket output"]
        T1["Bursty: up to capacity at once,<br/>then the refill rate"]
    end
    subgraph lb["Leaky bucket output"]
        L1["Smooth: always the fixed<br/>outflow rate"]
    end
```

| Pros | Cons |
| --- | --- |
| Memory efficient (bounded queue) | A burst fills the queue with old requests; newer requests get dropped if old ones aren't processed in time |
| **Stable, fixed outflow rate**: ideal when downstream needs a steady rate | Two parameters to tune |

> NGINX's `limit_req` module is a well-known leaky-bucket implementation (section 10.5).

## 3.3 Fixed window counter

```mermaid
flowchart LR
    W1["Window 1:00:00–1:00:01<br/>counter"] --> W2["Window 1:00:01–1:00:02<br/>counter"] --> W3["Window 1:00:02–1:00:03<br/>counter"]
```

1. Divide time into fixed-size windows; each window has a counter.
2. Each request increments the counter.
3. When the counter reaches the threshold, drop requests until the next window starts.

### Example: max 3 requests per 1-second window

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb, #dc2626"
---
xychart-beta
    title "Requests per 1-second window (limit 3: anything above is dropped)"
    x-axis ["1:00:00", "1:00:01", "1:00:02", "1:00:03", "1:00:04"]
    y-axis "requests received" 0 --> 6
    bar [2, 5, 3, 4, 1]
    line [3, 3, 3, 3, 3]
```

> Blue bars: requests received. Red line: the limit of 3 per window.

| Window | Received | Allowed | Dropped |
| --- | --- | --- | --- |
| 1:00:00 | 2 | 2 | 0 |
| 1:00:01 | 5 | 3 | 2 |
| 1:00:02 | 3 | 3 | 0 |
| 1:00:03 | 4 | 3 | 1 |
| 1:00:04 | 1 | 1 | 0 |

### The major problem: bursts at window edges

Limit: **5 requests per minute**, windows reset on the round minute.

```mermaid
flowchart LR
    subgraph w1["Window 2:00:00 – 2:01:00 (5 allowed)"]
        A["5 requests between<br/>2:00:30 and 2:00:59"]
    end
    subgraph w2["Window 2:01:00 – 2:02:00 (5 allowed)"]
        B["5 requests between<br/>2:01:00 and 2:01:29"]
    end
    A --> B
    R["Rolling minute 2:00:30 – 2:01:30<br/>10 requests allowed = 2× the limit"]
```

Our Java simulation confirms it: **10 requests were allowed between 2:00:30 and 2:01:30** with a limit of 5 per minute.

| Pros | Cons |
| --- | --- |
| Memory efficient (one counter per window) | Traffic spikes at window edges let up to 2× the quota through |
| Easy to understand | |
| Resetting the quota at the end of a time unit fits some use cases ("10 per calendar day") | |

## 3.4 Sliding window log

Fixes the edge problem by tracking **individual request timestamps**, typically in a **Redis sorted set**.

1. Keep a log of request timestamps.
2. On a new request, **remove timestamps older than the start of the current window**.
3. Add the new request's timestamp to the log.
4. If the log size ≤ allowed count → accept; otherwise reject.

### Worked example: limit 2 requests per minute (from the chapter, reproduced by our code)

```mermaid
sequenceDiagram
    participant R as Requests
    participant L as Log (sorted set)
    R->>L: 1:00:01
    Note over L: log [1:00:01], size 1 ≤ 2: ACCEPT
    R->>L: 1:00:30
    Note over L: log [1:00:01, 1:00:30], size 2 ≤ 2: ACCEPT
    R->>L: 1:00:50
    Note over L: log [1:00:01, 1:00:30, 1:00:50], size 3 > 2: REJECT (timestamp stays)
    R->>L: 1:01:40
    Note over L: remove entries before 1:00:40, so 1:00:01 and 1:00:30 go
    Note over L: log [1:00:50, 1:01:40], size 2 ≤ 2: ACCEPT
```

| Time | Action | Log after | Size | Result |
| --- | --- | --- | --- | --- |
| 1:00:01 | add | [1:00:01] | 1 | accepted |
| 1:00:30 | add | [1:00:01, 1:00:30] | 2 | accepted |
| 1:00:50 | add | [1:00:01, 1:00:30, 1:00:50] | 3 | **rejected** |
| 1:01:40 | remove < 1:00:40, add | [1:00:50, 1:01:40] | 2 | accepted |

> **Variant note:** the book's version keeps rejected timestamps in the log, which means a client that keeps hammering stays blocked. Many implementations (including the Lua script in section 10.1) record **only accepted** requests, so rejected attempts don't extend the block.

| Pros | Cons |
| --- | --- |
| **Very accurate**: in any rolling window, requests never exceed the limit | **Consumes a lot of memory**: one entry per request (and in the book's variant, even rejected ones) |

Measured on Redis: a sorted set holding 100 timestamps uses about **1.6 KB per key**, versus about **174 bytes** for a token bucket key, roughly 9× more (and more again once a set exceeds Redis's compact-encoding threshold of 128 entries).

## 3.5 Sliding window counter

A **hybrid** of fixed window counter and sliding window log: keep counters for the current and previous fixed windows, and estimate the rolling-window count.

```
requests in rolling window ≈ requests in current window
                             + requests in previous window × overlap of rolling window with previous window
```

### Worked example: limit 7 per minute

5 requests in the previous minute, 3 in the current minute; a new request arrives **30% into** the current minute, so the rolling window overlaps **70%** of the previous minute.

```mermaid
flowchart LR
    subgraph prev["Previous minute: 5 requests"]
        P1["30% not in rolling window"]
        P2["70% inside rolling window"]
    end
    subgraph curr["Current minute: 3 requests so far"]
        C1["first 30%: now"]
    end
    P2 --- C1
    RW["Rolling 1-minute window"] -.-> P2
    RW -.-> C1
```

```
estimate = 3 + 5 × 0.7 = 6.5  → rounded down to 6  < 7 → ALLOWED
```

> **Typo in the book:** the printed formula shows "5 × 0.7%"; it should be 70% (0.7), which gives the stated 6.5.

Our simulation: the request at 30% is **allowed** (estimate 6.5). The next request sees 4 in the current window: 4 + 3.5 = 7.5 → **rejected**. The limit is reached after one more request, as the chapter says.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb, #dc2626"
---
xychart-beta
    title "Estimated count as the current minute progresses (prev = 5, curr = 3)"
    x-axis ["0%", "20%", "30%", "50%", "70%", "100%"]
    y-axis "estimated requests" 0 --> 9
    line [8, 7, 6.5, 5.5, 4.5, 3]
    line [7, 7, 7, 7, 7, 7]
```

> Blue: estimated requests in the rolling window. Red: the limit of 7. A new request is allowed when blue is below red.

As time passes, the previous window's weight shrinks, so more capacity frees up gradually instead of all at once.

| Pros | Cons |
| --- | --- |
| Smooths out spikes (based on the average rate of the previous window) | Approximation: assumes the previous window's requests were evenly distributed |
| Memory efficient (two counters) | Only for a "not-so-strict" look-back window |

How bad is the approximation? The chapter cites **Cloudflare's** experiments: only **0.003%** of 400 million requests were wrongly allowed or rate limited.

**Other implementation:** split the window into small sub-windows (e.g. 60 one-second buckets for a one-minute limit) and sum them. More counters, more accuracy.

## 3.6 Comparison

| Algorithm | Accuracy | Memory per key | Bursts | Main use |
| --- | --- | --- | --- | --- |
| Token bucket | Good (average + bounded burst) | 2 numbers | **Allows** controlled bursts | General API limits (AWS, Stripe) |
| Leaking bucket | Good | Queue (bounded) | Smooths to a fixed rate | Steady outflow to fragile downstreams (Shopify, NGINX) |
| Fixed window counter | Poor at window edges (up to 2×) | 1 counter | Edge bursts slip through | Simple quotas per calendar unit |
| Sliding window log | **Exact** | One entry per request | Strictly bounded | Low-volume, strict limits (logins, payments) |
| Sliding window counter | Very good approximation | 2 counters | Smoothed | High-volume general limits (Cloudflare) |

```mermaid
quadrantChart
    title Accuracy vs memory cost
    x-axis Low memory --> High memory
    y-axis Lower accuracy --> Higher accuracy
    quadrant-1 Accurate but expensive
    quadrant-2 Best value
    quadrant-3 Cheap but rough
    quadrant-4 Avoid
    Sliding window log: [0.88, 0.95]
    Sliding window counter: [0.25, 0.8]
    Token bucket: [0.18, 0.72]
    Leaking bucket: [0.35, 0.7]
    Fixed window counter: [0.1, 0.3]
```

## 3.7 Choosing an algorithm

```mermaid
flowchart TD
    Q1{"Must the limit be exact<br/>in every rolling window?"} -->|"yes, low volume"| SL["Sliding window log"]
    Q1 -->|"no"| Q2{"Should short bursts be allowed?"}
    Q2 -->|"yes"| TB["Token bucket"]
    Q2 -->|"no: need a steady outflow"| LB["Leaking bucket"]
    Q2 -->|"neither matters much"| Q3{"Quota tied to calendar units<br/>(per day, per month)?"}
    Q3 -->|"yes"| FW["Fixed window counter"]
    Q3 -->|"no"| SC["Sliding window counter"]
```

## 3.8 Java implementations (single node)

These are the classes used to produce every trace above.

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class RateLimiters {

    interface RateLimiter { boolean tryAcquire(long nowMillis); }

    /** Token bucket: capacity tokens, refilled continuously at refillPerSecond. */
    static final class TokenBucket implements RateLimiter {
        private final long capacity;
        private final double refillPerMilli;
        private double tokens;
        private long lastRefill;

        TokenBucket(long capacity, double refillPerSecond, long startMillis) {
            this.capacity = capacity;
            this.refillPerMilli = refillPerSecond / 1000.0;
            this.tokens = capacity;                       // start full
            this.lastRefill = startMillis;
        }

        @Override
        public synchronized boolean tryAcquire(long now) {
            tokens = Math.min(capacity, tokens + (now - lastRefill) * refillPerMilli);   // lazy refill
            lastRefill = now;
            if (tokens >= 1) { tokens -= 1; return true; }
            return false;
        }
    }

    /** Leaking bucket as a meter: a queue of size capacity drains at leakPerSecond. */
    static final class LeakingBucket implements RateLimiter {
        private final long capacity;
        private final double leakPerMilli;
        private double water;
        private long lastLeak;

        LeakingBucket(long capacity, double leakPerSecond, long startMillis) {
            this.capacity = capacity;
            this.leakPerMilli = leakPerSecond / 1000.0;
            this.lastLeak = startMillis;
        }

        @Override
        public synchronized boolean tryAcquire(long now) {
            water = Math.max(0, water - (now - lastLeak) * leakPerMilli);
            lastLeak = now;
            if (water + 1 <= capacity) { water += 1; return true; }   // fits in the queue
            return false;                                              // queue full
        }
    }

    /** Fixed window counter. */
    static final class FixedWindowCounter implements RateLimiter {
        private final long limit, windowMillis;
        private long windowStart = -1, count;

        FixedWindowCounter(long limit, long windowMillis) { this.limit = limit; this.windowMillis = windowMillis; }

        @Override
        public synchronized boolean tryAcquire(long now) {
            long start = now - (now % windowMillis);
            if (start != windowStart) { windowStart = start; count = 0; }
            if (count < limit) { count++; return true; }
            return false;
        }
    }

    /** Sliding window log (book variant: rejected timestamps stay in the log). */
    static final class SlidingWindowLog implements RateLimiter {
        private final long limit, windowMillis;
        private final Deque<Long> log = new ArrayDeque<>();

        SlidingWindowLog(long limit, long windowMillis) { this.limit = limit; this.windowMillis = windowMillis; }

        @Override
        public synchronized boolean tryAcquire(long now) {
            while (!log.isEmpty() && log.peekFirst() <= now - windowMillis) log.pollFirst();
            log.addLast(now);
            return log.size() <= limit;
        }
    }

    /** Sliding window counter: current + previous x overlap. */
    static final class SlidingWindowCounter implements RateLimiter {
        private final long limit, windowMillis;
        private long currentStart, currentCount, previousCount;

        SlidingWindowCounter(long limit, long windowMillis) { this.limit = limit; this.windowMillis = windowMillis; }

        double estimate(long now) {
            double position = (double) (now - currentStart) / windowMillis;     // 0.0 .. 1.0 into the window
            return currentCount + previousCount * (1 - position);
        }

        @Override
        public synchronized boolean tryAcquire(long now) {
            long start = now - (now % windowMillis);
            if (start != currentStart) {
                previousCount = (start - currentStart == windowMillis) ? currentCount : 0;
                currentCount = 0;
                currentStart = start;
            }
            if (Math.floor(estimate(now)) < limit) { currentCount++; return true; }
            return false;
        }
    }
}
```

Output of the demo (`main` method replays the chapter's examples):

```
== Token bucket: capacity 4, refill 2 tokens/s ==
t=0.0s  5 request(s): allow allow allow allow DROP  tokens left=0
t=0.5s  1 request(s): allow  tokens left=0
t=1.0s  2 request(s): allow DROP  tokens left=0
t=3.0s  3 request(s): allow allow allow  tokens left=1

== Leaking bucket: queue 3, leaks 1 request/s ==
t=0s    5 requests: queued queued queued DROP DROP
t=1s    1 request:  queued
t=1s    1 request:  DROP

== Fixed window: 5 per minute, burst at the boundary ==
Requests allowed between 2:00:30 and 2:01:30 = 10 (limit is 5 per minute)

== Sliding window log: 2 per minute (book example) ==
1:00:01 -> accepted (log size 1)
1:00:30 -> accepted (log size 2)
1:00:50 -> rejected (log size 3)
1:01:40 -> accepted (log size 2)

== Sliding window counter: 7 per minute, prev=5, curr=3, at 30% ==
estimate = 3 + 5 x 0.7 = 6.5 -> allowed
next request estimate = 7.5 -> rejected
```

These in-memory classes are correct for **one** server. Across many servers they each see only part of the traffic; Part 6 explains how to share state.

### Key takeaways

- Token bucket allows bursts; leaky bucket enforces a steady rate.
- Fixed window is simple but leaks up to 2× at edges; sliding log is exact but memory-hungry.
- Sliding window counter is the practical high-volume compromise.

---

# 4. High-Level Architecture

## 4.1 The core idea

Every algorithm boils down to: **keep a counter** per client (user, IP, API key...) and **reject requests once the counter passes the limit**.

## 4.2 Where to store counters?

```mermaid
flowchart LR
    Q{"Where do counters live?"} --> DB[("Database<br/>disk access: too slow<br/>for every request")]
    Q --> LOCAL["Server memory<br/>fast, but each server<br/>sees only its own traffic"]
    Q --> REDIS["In-memory cache (Redis)<br/>fast + shared +<br/>time-based expiry ✓"]
```

| Option | Verdict |
| --- | --- |
| Database | Disk access is too slow for a check on every request |
| Local server memory | Fast, but wrong in a distributed setup (Part 6) |
| **Redis** | In-memory, shared by all servers, supports expiry: the popular choice |

Redis offers exactly what a simple counter needs:

| Command | Purpose |
| --- | --- |
| `INCR key` | Increment the counter by 1 (atomic) |
| `EXPIRE key seconds` | Delete the counter automatically after the timeout |

```bash
# Fixed window by hand: user 42, window 28977345 (= epoch minute)
> INCR rl:user42:28977345
(integer) 1
> EXPIRE rl:user42:28977345 60
(integer) 1
> INCR rl:user42:28977345
(integer) 2
```

## 4.3 High-level flow

```mermaid
flowchart LR
    C["Client"] --> RL["Rate limiter middleware"]
    RL -->|"1 fetch counter<br/>from the bucket"| R[("Redis")]
    RL -->|"limit not reached: forward"| API["API servers"]
    RL -->|"limit reached: reject 429"| C
    RL -->|"2 increment counter"| R
```

```mermaid
sequenceDiagram
    participant C as Client
    participant RL as Rate limiter
    participant R as Redis
    participant A as API servers
    C->>RL: GET /api/products
    RL->>R: fetch counter for user 42
    R-->>RL: 57 (limit 100 per minute)
    RL->>R: increment counter
    RL->>A: forward request
    A-->>C: 200 OK
    C->>RL: request 101 this minute
    RL->>R: fetch counter
    R-->>RL: 100
    RL-->>C: 429 Too Many Requests
```

> As written, "fetch, check, then increment" has a **race condition** when many requests arrive at once. Part 6 fixes it with atomic operations.

### Key takeaways

- Rate limiting = counters + thresholds.
- Store counters in Redis: in-memory, shared, with expiry (`INCR`, `EXPIRE`).
- The middleware checks the counter and either forwards or rejects with 429.

---

# 5. Step 3 Deep Dive: Rules, Responses, Headers, Detailed Design

The high-level design leaves open questions:
- How are rules created and where are they stored?
- How are rate-limited requests handled?

## 5.1 Rate-limiting rules

Lyft open-sourced its rate-limiting service; its rules look like this:

```yaml
# At most 5 marketing messages per day
domain: messaging
descriptors:
  - key: message_type
    value: marketing
    rate_limit:
      unit: day
      requests_per_unit: 5
```

```yaml
# Clients can't log in more than 5 times per minute
domain: auth
descriptors:
  - key: auth_type
    value: login
    rate_limit:
      unit: minute
      requests_per_unit: 5
```

Rules are generally written in **configuration files** and saved on disk (or in a config service).

### ShopSphere rule set (example)

```yaml
shop:
  rate-limit:
    fail-open: true
    rules:
      - name: login
        path: /api/auth/login
        method: POST
        key: IP
        capacity: 5                 # burst
        refill-per-second: 0.0833   # ≈ 5 per minute
      - name: checkout
        path: /api/orders/**
        method: POST
        key: USER
        capacity: 10
        refill-per-second: 0.1667   # ≈ 10 per minute
      - name: search
        path: /api/search/**
        key: USER_OR_IP
        capacity: 30
        refill-per-second: 10
      - name: default
        path: /api/**
        key: USER_OR_IP
        capacity: 200
        refill-per-second: 100
```

| Rule design point | Recommendation |
| --- | --- |
| Identity key | User ID for logged-in users; IP for anonymous; API key for partners |
| Multiple rules per request | Evaluate the most specific rule (or several: per-endpoint + global) |
| Tiers | Free vs premium API keys get different limits |
| Rule changes | Reload without redeploying (config service, periodic refresh) |
| Safety | Start new rules in **shadow mode** (log, don't block) to check their effect |

## 5.2 Exceeding the rate limit

```mermaid
flowchart TD
    RL["Request is rate limited"] --> RESP["Return HTTP 429<br/>+ rate-limit headers"]
    RL --> CHOICE{"What to do with the request?"}
    CHOICE -->|"most APIs"| DROP["Drop it"]
    CHOICE -->|"important work, e.g. orders<br/>during overload"| QUEUE["Enqueue for later processing"]
```

Example: if some orders are rate-limited because the system is overloaded, they can be kept in a queue and processed later instead of being lost.

## 5.3 Rate-limiter headers

How does a client know it's being throttled, and how many requests it has left? Through **HTTP response headers**.

### The headers from the chapter

| Header | Meaning |
| --- | --- |
| `X-Ratelimit-Remaining` | Remaining allowed requests in the current window |
| `X-Ratelimit-Limit` | How many calls the client can make per window |
| `X-Ratelimit-Retry-After` | Seconds to wait before a request will succeed again |

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/problem+json
X-Ratelimit-Limit: 10
X-Ratelimit-Remaining: 0
X-Ratelimit-Retry-After: 12
Retry-After: 12

{
  "type": "https://shopsphere.example/problems/rate-limited",
  "title": "Too Many Requests",
  "status": 429,
  "detail": "Checkout limit of 10 requests per minute exceeded. Retry in 12 seconds."
}
```

### Modern standard headers (IETF draft)

The `X-` headers are a convention, not a standard. The IETF HTTPAPI working group is standardizing two fields:

| Field | Meaning | Example |
| --- | --- | --- |
| `RateLimit-Policy` | The quota policies the server applies | `RateLimit-Policy: "checkout";q=10;w=60` (10 requests per 60 s) |
| `RateLimit` | Current remaining quota and time to reset for a policy | `RateLimit: "checkout";r=0;t=12` (0 remaining, resets in 12 s) |
| `Retry-After` (RFC 9110, already standard) | Seconds to wait | `Retry-After: 12` |

```http
HTTP/1.1 200 OK
RateLimit-Policy: "checkout";q=10;w=60
RateLimit: "checkout";r=7;t=41
```

The specification is still an Internet-Draft, so many APIs send both the traditional `X-RateLimit-*` headers and `Retry-After`.

## 5.4 Detailed design

```mermaid
flowchart TB
    subgraph rules["Rule management"]
        CFG[("Rules on disk /<br/>config repository")] --> WK["Workers pull rules<br/>periodically"]
        WK --> RC["Rules cache"]
    end
    C["Client"] --> RLM["Rate limiter middleware"]
    RLM -->|"load rules"| RC
    RLM -->|"read counters and<br/>last request timestamp"| REDIS[("Redis")]
    RLM -->|"not limited"| API["API servers"]
    RLM -->|"limited: 429"| C
    RLM -->|"limited: optional"| MQ[("Message queue<br/>process later")]
    RLM -.->|"or drop"| DROP["Dropped"]
```

1. Rules are stored on disk; **workers** frequently pull them into a **cache**.
2. A client request goes to the **rate limiter middleware** first.
3. The middleware loads rules from the cache and fetches **counters and the last request timestamp** from Redis.
4. Not limited → forward to API servers. Limited → return **429**; the request is either **dropped** or **forwarded to a queue**.

### Key takeaways

- Rules live in config (e.g. Lyft's YAML format), cached by workers.
- Throttled requests get 429 plus headers; important ones can be queued.
- Prefer standard `Retry-After` and the emerging `RateLimit` / `RateLimit-Policy` fields alongside `X-RateLimit-*`.

---

# 6. Rate Limiting in a Distributed Environment

One server is easy. Many servers and concurrent threads raise two challenges: **race conditions** and **synchronization**.

## 6.1 Race condition

The naive flow:
1. Read the counter from Redis.
2. Check whether counter + 1 exceeds the threshold.
3. If not, write counter + 1 back.

```mermaid
sequenceDiagram
    participant A as Request A
    participant R as Redis (counter = 3)
    participant B as Request B
    A->>R: GET counter
    B->>R: GET counter
    R-->>A: 3
    R-->>B: 3
    A->>A: 3 + 1 = 4 ≤ limit
    B->>B: 3 + 1 = 4 ≤ limit
    A->>R: SET counter 4
    B->>R: SET counter 4
    Note over R: counter = 4, but it should be 5: one update lost
```

### Real measurement

We ran 300 concurrent requests (30 threads) against a real Redis with a **limit of 100**:

| Implementation | Requests allowed | Final counter |
| --- | --- | --- |
| Naive GET → check → SET | **300** (limit completely bypassed) | 23 (most updates lost) |
| Atomic Lua script | **100** (exactly the limit) | 300 (every request counted) |

### Solutions

```mermaid
flowchart TB
    RC["Race condition"] --> LOCK["Locks<br/>correct but significantly<br/>slow the system ✗"]
    RC --> LUA["Lua script in Redis<br/>whole check-and-update<br/>runs atomically ✓"]
    RC --> ZSET["Redis sorted set<br/>+ MULTI/EXEC transaction<br/>(sliding window log) ✓"]
    RC --> ATOMIC["Atomic commands<br/>INCR first, then compare ✓"]
```

| Approach | How it avoids the race |
| --- | --- |
| Lua script | Redis runs a script without interleaving other commands |
| Sorted set + `MULTI`/`EXEC` | Remove old entries, add, count in one transaction |
| Increment first | `INCR` returns the new value atomically; reject if it's over the limit |

```lua
-- Atomic fixed window (tested): INCR first, then decide
local count = redis.call('INCR', KEYS[1])
if count == 1 then redis.call('EXPIRE', KEYS[1], ARGV[2]) end
if count > tonumber(ARGV[1]) then return { 0, 0, redis.call('TTL', KEYS[1]) } end
return { 1, tonumber(ARGV[1]) - count, 0 }
```

## 6.2 Synchronization

With millions of users, one rate limiter instance isn't enough. With several, **where does the state live?**

```mermaid
flowchart TB
    subgraph bad["No synchronization: each limiter keeps local counters"]
        C1["Client 1"] --> RL1["Rate limiter 1<br/>knows only client 1's requests"]
        C2["Client 2"] --> RL2["Rate limiter 2"]
        C2 -.->|"next request lands here<br/>(stateless web tier)"| RL1
    end
```

Because the web tier is stateless, a client's requests can hit **any** rate limiter. Without shared state, rate limiter 1 knows nothing about client 2, so limits are wrong.

| Solution | Verdict |
| --- | --- |
| Sticky sessions (client always goes to the same limiter) | Not advisable: neither scalable nor flexible |
| **Centralized data store (Redis)** | All limiters share the same counters ✓ |

```mermaid
flowchart TB
    C1["Client 1"] --> RL1["Rate limiter 1"]
    C2["Client 2"] --> RL2["Rate limiter 2"]
    C1 -.-> RL2
    C2 -.-> RL1
    RL1 --> R[("Redis<br/>shared counters")]
    RL2 --> R
```

## 6.3 Scaling Redis itself

| Concern | Approach |
| --- | --- |
| Throughput | **Redis Cluster**: keys spread across shards by hash slot |
| Multi-key scripts in a cluster | All keys must be in the same slot: use **hash tags** `rl:{user42}:cur`, `rl:{user42}:prev` |
| Global limits (one hot key) | Split into N sub-keys (`global:{0..9}`) each with limit/N, or use local leasing |
| Availability | Replicas with automatic failover (Sentinel or Cluster) |
| Memory | TTL on every key so idle buckets disappear |

```mermaid
flowchart LR
    RL["Rate limiters"] -->|"rl:{user1}:*"| S1[("Shard 1")]
    RL -->|"rl:{user2}:*"| S2[("Shard 2")]
    RL -->|"rl:{user3}:*"| S3[("Shard 3")]
    S1 --- R1[("Replica")]
    S2 --- R2[("Replica")]
    S3 --- R3[("Replica")]
```

### Key takeaways

- Read-check-write across concurrent requests loses updates and over-admits traffic.
- Use atomic Redis operations (Lua scripts, transactions), not locks.
- Share counters in a central store; avoid sticky sessions; shard with hash tags.

---

# 7. Performance Optimization and Fault Tolerance

## 7.1 Multi-data center and edge

Latency is high for users far from the data center. Cloud and CDN providers run rate limiting at **edge locations** close to users (the chapter notes Cloudflare had 194 edge locations in May 2020; providers now run hundreds), and traffic is routed to the nearest one.

```mermaid
flowchart TB
    U1["Users in Europe"] --> E1["Edge / regional limiter EU"]
    U2["Users in US"] --> E2["Edge / regional limiter US"]
    U3["Users in Asia"] --> E3["Edge / regional limiter APAC"]
    E1 --> R1[("Regional Redis EU")]
    E2 --> R2[("Regional Redis US")]
    E3 --> R3[("Regional Redis APAC")]
    R1 <-.->|"async sync<br/>(eventual consistency)"| R2
    R2 <-.->|"async sync"| R3
```

## 7.2 Eventual consistency

Synchronizing counters between regions **synchronously** would add cross-region latency (~100+ ms) to every request. Instead, synchronize **eventually**: each region enforces limits locally and shares counts asynchronously. The trade-off: a client spreading requests across regions may briefly exceed the global limit.

## 7.3 More optimizations

| Optimization | Effect |
| --- | --- |
| One Redis round trip per check (Lua) | ~0.5 ms within a data center |
| Cache rules locally | No rule lookups per request |
| Short Redis timeouts (e.g. 20–50 ms) | A slow Redis can't stall requests |
| Local token leasing | Each server takes tokens in batches (e.g. 10 at a time) from Redis: fewer calls, slightly less precise |
| Local pre-filter for obvious abuse | Per-instance limit catches floods before Redis |
| Pipelining for multiple rules | Several checks in one round trip |

```mermaid
sequenceDiagram
    participant S as App server (local bucket)
    participant R as Redis (global bucket)
    S->>R: lease 10 tokens for user 42
    R-->>S: granted 10
    Note over S: next 10 requests decided locally, no Redis call
    S->>R: lease 10 more when exhausted
    R-->>S: granted 4 (global limit nearly reached)
```

## 7.4 Fault tolerance: what if Redis is down?

Requirement: problems with the rate limiter must **not** take down the whole system.

| Policy | Behavior when Redis fails | Use for |
| --- | --- | --- |
| **Fail open** | Allow requests (no limiting) | Most APIs: availability matters more than strict limits |
| **Fail closed** | Reject requests | Security-critical endpoints (login, OTP, payments abuse) where unlimited attempts are dangerous |
| Degraded local limiting | Fall back to per-instance in-memory buckets (limit ÷ number of instances) | Best of both, at the cost of accuracy |

```mermaid
flowchart TD
    REQ["Request"] --> TRY["Check Redis (timeout 50 ms)"]
    TRY -->|"ok"| DEC["Allow / 429 per result"]
    TRY -->|"error or timeout"| POL{"Rule policy"}
    POL -->|"fail open"| ALLOW["Allow + count metric"]
    POL -->|"fail closed"| BLOCK["503 / 429"]
    POL -->|"local fallback"| LOCAL["In-memory bucket<br/>limit / N instances"]
```

### Key takeaways

- Use edge/regional limiters and synchronize regions with eventual consistency.
- Keep checks to one fast round trip with short timeouts.
- Decide fail-open vs fail-closed per rule; consider local fallback buckets.

---

# 8. Monitoring and Tuning

After deployment, gather analytics to confirm that:
- the **algorithm** is effective, and
- the **rules** are effective.

```mermaid
flowchart LR
    M["Metrics: allowed vs throttled<br/>per rule, per client tier"] --> A{"What do they show?"}
    A -->|"many valid requests dropped"| RELAX["Rules too strict: relax them"]
    A -->|"limiter ineffective during<br/>flash sales"| BURST["Switch to an algorithm<br/>supporting bursts: token bucket"]
    A -->|"abuse still gets through"| TIGHT["Tighten rules or add keys<br/>(device, account)"]
    RELAX --> M
    BURST --> M
    TIGHT --> M
```

| Metric | Why |
| --- | --- |
| `ratelimit_decisions_total{rule, outcome}` | Allowed vs throttled per rule |
| Throttle rate per client / API key | Find abusers, or rules that hurt good customers |
| Redis latency (p99) and errors | Rate limiter's own health |
| Fail-open count | How often limits weren't enforced |
| 429s seen by top clients | Support and communication |
| Business KPIs during throttling | Are we blocking revenue (e.g. checkouts)? |

```java
// Micrometer counter inside the filter
meters.counter("ratelimit.decisions", "rule", rule.name(), "outcome", allowed ? "allowed" : "throttled").increment();
```

```promql
# Share of throttled requests per rule over 5 minutes
sum by (rule) (rate(ratelimit_decisions_total{outcome="throttled"}[5m]))
  / sum by (rule) (rate(ratelimit_decisions_total[5m]))
```

### Key takeaways

- Measure allowed vs throttled per rule and the limiter's own health.
- Relax rules that block valid traffic; switch algorithms for bursty events.
- Track how often you fail open.

---

# 9. Capacity Estimation for the Rate Limiter

Using ShopSphere's traffic from the Chapter 2 guide:

| Input | Value |
| --- | --- |
| API requests at daily peak | 78,000/s |
| API requests on Black Friday | 260,000/s |
| Rules checked per request | 2 (endpoint rule + default rule) |
| Daily active users | 25 million |

### Throughput

```
Redis script calls (peak)        = 78,000 × 2  = 156,000/s
Redis script calls (Black Friday)= 260,000 × 2 = 520,000/s
Assume ~50,000 Lua token-bucket calls/s per Redis shard (conservative)
Shards needed: ~4 at daily peak, ~11 on Black Friday (+ a replica each)
```

### Memory

Measured on a real Redis: one token-bucket key (hash with `tokens` and `ts` + TTL) ≈ **174 bytes**; a sliding-log key with 100 timestamps ≈ **1.6 KB**.

```
Token bucket, worst case (all DAU active at once, 2 buckets each):
  25M × 2 × ~175 bytes ≈ 8.75 GB
Realistic (keys expire when idle; ~10% active at a time):
  ≈ 0.9 GB
Sliding window log, worst case (100 entries per key):
  25M × 2 × ~1.6 KB ≈ 80 GB
```

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb, #dc2626"
---
xychart-beta
    title "Worst-case Redis memory by algorithm (GB, 25M users x 2 rules)"
    x-axis ["Token bucket", "Sliding window log (100/min)"]
    y-axis "GB" 0 --> 90
    bar [8.75, 80]
```

### Latency

```
Redis round trip in the same data center ≈ 0.5 ms
Added latency per request ≈ 0.5–1 ms (one Lua call, rules cached locally)
```

**Decisions:** token bucket or sliding window counter in a small Redis Cluster (4 shards normally, scaled to ~11 for Black Friday), TTLs on all keys, rules cached in each limiter instance.

---

# 10. Implementations

## 10.1 Redis Lua scripts (tested on a real Redis server)

### Token bucket

```lua
-- KEYS[1] = bucket key
-- ARGV[1] = capacity, ARGV[2] = refill tokens per second, ARGV[3] = tokens requested (usually 1)
local capacity  = tonumber(ARGV[1])
local rate      = tonumber(ARGV[2])
local requested = tonumber(ARGV[3])

local t   = redis.call('TIME')                                  -- server clock: no client clock skew
local now = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)

local state  = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(state[1]) or capacity                   -- a new bucket starts full
local ts     = tonumber(state[2]) or now

tokens = math.min(capacity, tokens + (math.max(0, now - ts) / 1000) * rate)

local allowed = 0
if tokens >= requested then
  tokens = tokens - requested
  allowed = 1
end

redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(capacity / rate * 1000) + 1000)   -- idle buckets disappear

local retry_after_ms = 0
if allowed == 0 then retry_after_ms = math.ceil((requested - tokens) / rate * 1000) end
return { allowed, math.floor(tokens), retry_after_ms }
```

Test output (capacity 4, 2 tokens/s), returning `[allowed, remaining, retryAfterMs]`:

```
5 rapid calls: [1,3,0] [1,2,0] [1,1,0] [1,0,0] [0,0,500]
after 1 s:     [1,1,0] [1,0,0] [0,0,448]
```

### Sliding window log (sorted set)

```lua
-- KEYS[1] = log key; ARGV[1] = limit, ARGV[2] = window in ms, ARGV[3] = unique request id
local limit  = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local t   = redis.call('TIME')
local now = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)

redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, now - window)        -- drop outdated timestamps
local count = redis.call('ZCARD', KEYS[1])
if count < limit then
  redis.call('ZADD', KEYS[1], now, ARGV[3])                     -- record only accepted requests
  redis.call('PEXPIRE', KEYS[1], window)
  return { 1, limit - count - 1 }
end
return { 0, 0 }
```

### Sliding window counter

```lua
-- KEYS[1] = current-window key, KEYS[2] = previous-window key (same hash tag in Redis Cluster)
-- ARGV[1] = limit, ARGV[2] = window in seconds, ARGV[3] = current window start (epoch seconds)
local limit  = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local start  = tonumber(ARGV[3])
local t   = redis.call('TIME')
local now = tonumber(t[1]) + tonumber(t[2]) / 1e6

local current  = tonumber(redis.call('GET', KEYS[1]) or '0')
local previous = tonumber(redis.call('GET', KEYS[2]) or '0')
local overlap  = 1 - (now - start) / window
local estimate = current + previous * overlap

if math.floor(estimate) < limit then
  redis.call('INCR', KEYS[1])
  redis.call('EXPIRE', KEYS[1], window * 2)
  return { 1, limit - math.floor(estimate) - 1 }
end
return { 0, 0 }
```

Keys passed explicitly, e.g. `rl:{user42}:api:1766540400` and `rl:{user42}:api:1766540340`: the `{user42}` hash tag keeps both in the same Redis Cluster slot.

## 10.2 Spring Boot filter with Redis (token bucket)

### Configuration properties

```java
@ConfigurationProperties(prefix = "shop.rate-limit")
public record RateLimitProperties(
        @DefaultValue("true") boolean failOpen,
        List<Rule> rules) {

    public record Rule(String name, String path, @DefaultValue("") String method,
                       KeyType key, long capacity, double refillPerSecond) { }

    public enum KeyType { IP, USER, USER_OR_IP, API_KEY }
}
```

```yaml
spring:
  data:
    redis:
      host: ratelimit-redis
      timeout: 50ms          # a slow Redis must not stall requests
```

### The filter

```java
@Component
@EnableConfigurationProperties(RateLimitProperties.class)
public class RateLimitFilter extends OncePerRequestFilter {

    @SuppressWarnings("rawtypes")
    private static final RedisScript<List> TOKEN_BUCKET =
            RedisScript.of(new ClassPathResource("scripts/token_bucket.lua"), List.class);

    private record CompiledRule(RateLimitProperties.Rule rule, PathPattern pattern) { }

    private final StringRedisTemplate redis;
    private final RateLimitProperties props;
    private final MeterRegistry meters;
    private final List<CompiledRule> rules;

    public RateLimitFilter(StringRedisTemplate redis, RateLimitProperties props, MeterRegistry meters) {
        this.redis = redis;
        this.props = props;
        this.meters = meters;
        this.rules = props.rules().stream()
                .map(r -> new CompiledRule(r, PathPatternParser.defaultInstance.parse(r.path())))
                .toList();
    }

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {

        PathContainer path = PathContainer.parsePath(req.getRequestURI());
        Optional<RateLimitProperties.Rule> match = rules.stream()
                .filter(c -> c.rule().method().isEmpty() || c.rule().method().equalsIgnoreCase(req.getMethod()))
                .filter(c -> c.pattern().matches(path))
                .map(CompiledRule::rule)
                .findFirst();                                        // first (most specific) rule wins

        if (match.isEmpty()) { chain.doFilter(req, res); return; }
        RateLimitProperties.Rule rule = match.get();
        String key = "rl:{" + identity(req, rule.key()) + "}:" + rule.name();

        List<Long> result;
        try {
            @SuppressWarnings("unchecked")
            List<Long> r = redis.execute(TOKEN_BUCKET, List.of(key),
                    String.valueOf(rule.capacity()), String.valueOf(rule.refillPerSecond()), "1");
            result = r;
        } catch (RuntimeException e) {                               // Redis down or too slow
            meters.counter("ratelimit.errors", "rule", rule.name()).increment();
            if (props.failOpen()) { chain.doFilter(req, res); return; }
            res.sendError(HttpStatus.SERVICE_UNAVAILABLE.value());
            return;
        }

        boolean allowed = result.get(0) == 1L;
        long remaining = result.get(1);
        long retryAfterSeconds = (long) Math.ceil(result.get(2) / 1000.0);
        long windowSeconds = Math.round(rule.capacity() / rule.refillPerSecond());

        res.setHeader("X-RateLimit-Limit", String.valueOf(rule.capacity()));
        res.setHeader("X-RateLimit-Remaining", String.valueOf(remaining));
        res.setHeader("RateLimit-Policy", "\"%s\";q=%d;w=%d".formatted(rule.name(), rule.capacity(), windowSeconds));
        res.setHeader("RateLimit", "\"%s\";r=%d;t=%d".formatted(rule.name(), remaining, retryAfterSeconds));

        meters.counter("ratelimit.decisions", "rule", rule.name(), "outcome", allowed ? "allowed" : "throttled")
              .increment();

        if (allowed) {
            chain.doFilter(req, res);
            return;
        }
        res.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
        res.setHeader("Retry-After", String.valueOf(retryAfterSeconds));
        res.setHeader("X-RateLimit-Retry-After", String.valueOf(retryAfterSeconds));
        res.setContentType("application/problem+json");
        res.getWriter().write("""
                {"type":"https://shopsphere.example/problems/rate-limited","title":"Too Many Requests",\
                "status":429,"detail":"Rate limit '%s' exceeded. Retry in %d seconds."}"""
                .formatted(rule.name(), retryAfterSeconds));
    }

    private String identity(HttpServletRequest req, RateLimitProperties.KeyType type) {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        boolean loggedIn = auth != null && auth.isAuthenticated() && !(auth instanceof AnonymousAuthenticationToken);
        return switch (type) {
            case USER -> loggedIn ? "user:" + auth.getName() : "ip:" + req.getRemoteAddr();
            case USER_OR_IP -> loggedIn ? "user:" + auth.getName() : "ip:" + req.getRemoteAddr();
            case IP -> "ip:" + req.getRemoteAddr();       // behind a proxy: enable server.forward-headers-strategy
            case API_KEY -> "key:" + Optional.ofNullable(req.getHeader("X-API-Key")).orElse("none");
        };
    }
}
```

| Detail | Why |
| --- | --- |
| Script file at `src/main/resources/scripts/token_bucket.lua` | Same tested script as 10.1 |
| Filter registered as a `@Component` | Boot adds it to the servlet chain after Spring Security's filter chain, so the user is already authenticated |
| `{identity}` hash tag in the key | All of a client's keys land on one Redis Cluster shard |
| `server.forward-headers-strategy=native` or `framework` | Correct client IP behind load balancers; never trust raw `X-Forwarded-For` from the internet |
| Fail-open with a metric | Availability first, with visibility |

### Integration test (Testcontainers)

```java
@SpringBootTest
@AutoConfigureMockMvc
@Testcontainers
@TestPropertySource(properties = {
        "shop.rate-limit.rules[0].name=test",
        "shop.rate-limit.rules[0].path=/api/ping",
        "shop.rate-limit.rules[0].key=IP",
        "shop.rate-limit.rules[0].capacity=3",
        "shop.rate-limit.rules[0].refill-per-second=0.01" })
class RateLimitFilterIT {

    @Container @ServiceConnection
    static RedisContainer redis = new RedisContainer("redis:8");

    @Autowired MockMvc mvc;

    @Test
    void fourthRequestIsThrottled() throws Exception {
        for (int i = 0; i < 3; i++) {
            mvc.perform(get("/api/ping")).andExpect(status().isOk());
        }
        mvc.perform(get("/api/ping"))
           .andExpect(status().isTooManyRequests())
           .andExpect(header().exists("Retry-After"))
           .andExpect(header().string("X-RateLimit-Remaining", "0"));
    }
}
```

## 10.3 Spring Cloud Gateway (WebFlux) with Redis

Spring Cloud Gateway's `RequestRateLimiter` filter implements a **token bucket** in Redis.

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: orders
              uri: lb://order-service
              predicates:
                - Path=/api/orders/**
              filters:
                - name: RequestRateLimiter
                  args:
                    redis-rate-limiter.replenishRate: 10     # tokens per second
                    redis-rate-limiter.burstCapacity: 20     # bucket size
                    redis-rate-limiter.requestedTokens: 1
                    key-resolver: "#{@userKeyResolver}"
```

```java
@Bean
KeyResolver userKeyResolver() {
    return exchange -> exchange.getPrincipal()
            .map(Principal::getName)
            .switchIfEmpty(Mono.justOrEmpty(exchange.getRequest().getRemoteAddress())
                    .map(a -> a.getAddress().getHostAddress()));
}
```

Requests over the limit get **429**, and the gateway adds `X-RateLimit-Remaining`, `X-RateLimit-Replenish-Rate`, `X-RateLimit-Burst-Capacity` and `X-RateLimit-Requested-Tokens` headers. (Property names follow Spring Cloud Gateway 4.3+; older versions used `spring.cloud.gateway.routes`.)

## 10.4 Other libraries

| Library | Use |
| --- | --- |
| **Bucket4j** | Java token-bucket library; local or distributed (Redis, Hazelcast, JCache, databases) |
| **Resilience4j RateLimiter** | Limits **outbound** calls from your service, e.g. to a paid third-party API |
| Envoy + Lyft ratelimit service | Global limits for service meshes and gateways using the descriptor rules from 5.1 |
| Managed gateways | AWS API Gateway (token bucket: rate + burst), Azure API Management, Apigee, Kong |

```java
// Resilience4j: at most 10 credit checks per second to a paid provider (client-side protection)
@RateLimiter(name = "creditCheck", fallbackMethod = "creditCheckUnavailable")
public CreditScore check(String customerId) { return creditClient.score(customerId); }
```

```yaml
resilience4j:
  ratelimiter:
    instances:
      creditCheck:
        limit-for-period: 10
        limit-refresh-period: 1s
        timeout-duration: 100ms     # wait at most 100 ms for permission
```

## 10.5 NGINX (leaky bucket)

```nginx
# 10 MB of shared memory holds state for roughly 160,000 IP addresses
limit_req_zone $binary_remote_addr zone=api_per_ip:10m rate=10r/s;

server {
    location /api/ {
        limit_req zone=api_per_ip burst=20 nodelay;   # queue up to 20 excess, serve them without delay
        limit_req_status 429;
        proxy_pass http://api_servers;
    }
}
```

## 10.6 Layer 3: iptables

```bash
# Drop new HTTPS connections from any single source IP above 20/s (burst 40)
iptables -A INPUT -p tcp --dport 443 --syn \
  -m hashlimit --hashlimit-name https --hashlimit-mode srcip \
  --hashlimit-above 20/second --hashlimit-burst 40 -j DROP
```

Layer-3 limits are cheap and stop floods early, but they can't see users, API keys or URLs.

### Key takeaways

- Atomic Lua scripts give correct distributed limits in one round trip.
- A Spring Boot filter needs rules, identity, headers, metrics and a fail-open policy.
- Gateways, Bucket4j, Resilience4j, NGINX and iptables cover the other layers.

---

# 11. Step 4 Wrap-Up Topics

## 11.1 Hard vs soft rate limiting

| | Hard | Soft |
| --- | --- | --- |
| Rule | Requests can **never** exceed the threshold | Requests may exceed it for a **short period** |
| Example | Login attempts, OTP sends | Burst allowance for API clients |
| Algorithm fit | Sliding window log, strict counters | Token bucket (burst), sliding window counter |

## 11.2 Rate limiting at different layers

The chapter focuses on **layer 7** (HTTP). Limits can also be applied lower in the stack.

| OSI layer | Name | Rate limiting example |
| --- | --- | --- |
| 7 | Application | Per user / API key / endpoint (this chapter) |
| 6 | Presentation | — |
| 5 | Session | — |
| 4 | Transport | Connections per IP, SYN flood protection |
| 3 | Network | Packets per IP with iptables |
| 2 | Data link | — |
| 1 | Physical | — |

```mermaid
flowchart TB
    L7["Layer 7: HTTP rules<br/>user, API key, endpoint"] --> L4["Layer 4: connections per IP<br/>load balancer, SYN protection"]
    L4 --> L3["Layer 3: packets per IP<br/>iptables, cloud firewall, DDoS scrubbing"]
```

## 11.3 Avoid being rate limited: client best practices

| Practice | Why |
| --- | --- |
| Use a client cache | Avoid repeated identical API calls |
| Understand the limits; don't burst | Stay within the quota |
| Catch exceptions and errors | Recover gracefully from 429 and 5xx |
| Back off before retrying (exponential + jitter, honor `Retry-After`) | Avoid retry storms that make throttling worse |

```java
public <T> T callWithBackoff(Supplier<ResponseEntity<T>> call) throws InterruptedException {
    long delayMs = 200;
    for (int attempt = 1; attempt <= 5; attempt++) {
        ResponseEntity<T> res = call.get();
        if (res.getStatusCode().value() != 429) return res.getBody();

        long serverHint = Optional.ofNullable(res.getHeaders().getFirst("Retry-After"))
                .map(s -> Long.parseLong(s) * 1000).orElse(0L);
        long jitter = ThreadLocalRandom.current().nextLong(delayMs / 2 + 1);
        Thread.sleep(Math.max(serverHint, delayMs + jitter));     // honor the server's hint
        delayMs = Math.min(delayMs * 2, 10_000);                  // exponential, capped
    }
    throw new IllegalStateException("Still rate limited after 5 attempts");
}
```

```mermaid
sequenceDiagram
    participant C as Well-behaved client
    participant API as API
    C->>API: request
    API-->>C: 429, Retry-After 2
    Note over C: wait 2 s (or backoff + jitter, whichever is longer)
    C->>API: retry
    API-->>C: 200 OK
```

---

# 12. Mock Interview Walkthrough

```mermaid
gantt
    title Rate limiter interview, 45 minutes
    dateFormat HH:mm
    axisFormat %H:%M
    section Step 1
    Scope - server side, flexible rules, distributed, inform users : 00:00, 6m
    section Step 2
    Placement - middleware or gateway                              : 00:06, 4m
    Algorithms overview and choice                                 : 00:10, 8m
    High-level design with Redis counters                          : 00:18, 4m
    section Step 3
    Rules, 429 and headers, detailed design                        : 00:22, 6m
    Race conditions and synchronization                            : 00:28, 7m
    Performance, fault tolerance, monitoring                       : 00:35, 5m
    section Step 4
    Hard vs soft, layers, client best practices                    : 00:40, 5m
```

### Talking track (condensed)

| Phase | What to say |
| --- | --- |
| Scope | "Server-side API limiter, flexible rules by user/IP/API key, high scale, distributed, inform users with 429 and headers, fault tolerant." |
| Placement | "As middleware in our API gateway, since we already have one for auth; services can add business-specific limits." |
| Algorithm | "Token bucket for general APIs because it allows short bursts and is memory-efficient; sliding window log for login attempts where accuracy matters." |
| High level | "Counters in Redis with TTL; middleware checks and either forwards or returns 429." |
| Deep dive | "Rules in config files cached by workers; Lua scripts make check-and-update atomic; central Redis Cluster with hash tags; regional limiters synchronized eventually." |
| Failures | "Short Redis timeouts; fail open for normal APIs, fail closed for login; metrics on throttles and fail-opens." |
| Wrap up | "Hard vs soft limits, L3/L4 protection with iptables or the cloud firewall, and client SDKs with backoff and Retry-After support." |

### Final architecture

```mermaid
flowchart TB
    C["Clients"] --> EDGE["Edge / WAF<br/>L3-L4 limits"]
    EDGE --> GW["API gateway / rate limiter middleware"]
    GW -->|"rules (cached)"| RC["Rules cache"]
    RCFG[("Rule config<br/>files / service")] --> WK["Rule workers"] --> RC
    GW -->|"atomic Lua check"| RED[("Redis Cluster<br/>+ replicas")]
    GW -->|"allowed"| API["API servers"]
    GW -->|"429 + headers"| C
    GW -.->|"throttled orders"| MQ[("Queue: process later")]
    GW -->|"metrics"| MON["Monitoring:<br/>allowed vs throttled,<br/>Redis latency, fail-opens"]
```

---

# 13. Interview Questions and Answers

**Q1. What is a rate limiter and why do we need one?**
A: A component that caps how many requests a client can send in a time window. It prevents resource starvation from DoS (intentional or accidental), reduces cost (fewer servers, bounded paid third-party calls) and prevents overload from bots or misbehaving clients.

**Q2. Where would you put the rate limiter?**
A: Server side, usually as middleware in an API gateway if one exists. Client-side limiting can't be trusted because clients can be modified. Implementing in service code gives full control over algorithms; a managed gateway saves engineering time.

**Q3. Explain the token bucket algorithm.**
A: A bucket holds up to N tokens and is refilled at a fixed rate. Each request takes a token; with no tokens left, the request is rejected. Parameters: bucket size (max burst) and refill rate (sustained rate). It's simple, memory-efficient and allows short bursts.

**Q4. Token bucket vs leaky bucket?**
A: Token bucket allows bursts up to the bucket size. Leaky bucket queues requests and processes them at a fixed outflow rate, producing a smooth rate; bursts fill the queue and newer requests may be dropped.

**Q5. What's wrong with the fixed window counter?**
A: Bursts at window edges: with 5 requests/minute, 5 requests at the end of one minute plus 5 at the start of the next let 10 through within one rolling minute, double the limit.

**Q6. How does the sliding window log fix that, and at what cost?**
A: It stores each request's timestamp, removes those outside the rolling window and counts the rest, so the limit holds in every rolling window. Cost: memory proportional to the number of requests (one entry each).

**Q7. Explain the sliding window counter with an example.**
A: Estimate = current window count + previous window count × overlap fraction. With a limit of 7, 5 requests last minute, 3 this minute, and a request 30% into the minute: 3 + 5 × 0.7 = 6.5 → allowed. It's memory-efficient and smooth but approximate (Cloudflare measured only 0.003% wrong decisions).

**Q8. Which algorithm would you choose for login attempts? For a public API?**
A: Login: strict and low volume, so a sliding window log (exact) or a strict counter. Public API: token bucket (bursty but bounded) or sliding window counter for high volume and low memory.

**Q9. Why store counters in Redis rather than a database?**
A: Every request performs a check; disk-based databases are too slow. Redis is in-memory, shared across servers, supports atomic `INCR` and automatic expiry.

**Q10. Describe the race condition in a distributed rate limiter and how to fix it.**
A: Two requests read the same counter value, both pass the check and both write back the same incremented value, so one increment is lost and limits are exceeded. Fix with atomic operations: Lua scripts, Redis transactions with sorted sets, or increment-first-then-check. Locks work but slow the system.

**Q11. What's the synchronization problem?**
A: With several rate limiter instances and a stateless web tier, a client's requests hit different instances. If each keeps local counters, none sees the full picture. Use a centralized store such as Redis instead of sticky sessions.

**Q12. How do you tell clients they're being throttled?**
A: Return HTTP 429 Too Many Requests with headers: remaining quota, limit and retry-after (`X-RateLimit-Remaining`, `X-RateLimit-Limit`, `X-RateLimit-Retry-After`, plus the standard `Retry-After`; the IETF is standardizing `RateLimit` and `RateLimit-Policy`).

**Q13. Where are rules stored and how are they updated?**
A: In configuration files or a config service (e.g. Lyft's descriptor YAML). Workers pull them periodically into a cache that the rate limiter reads, so rules change without redeploying.

**Q14. What happens to throttled requests?**
A: Usually dropped with a 429. For important work like orders during overload, they can be enqueued and processed later.

**Q15. What if Redis goes down?**
A: Use short timeouts and a per-rule policy: fail open (allow traffic) for most APIs to preserve availability, fail closed for security-sensitive endpoints, or fall back to local in-memory limiting. Run Redis with replicas and automatic failover.

**Q16. How do you rate limit across multiple data centers?**
A: Enforce limits in each region (or at the edge) close to users and synchronize counters asynchronously with eventual consistency. Synchronous cross-region checks would add too much latency; the trade-off is brief over-admission.

**Q17. How would you reduce load on Redis?**
A: One Lua call per check, local rule caching, local token leasing (take tokens in batches), local pre-filters for obvious floods, pipelining multiple rule checks, and sharding with Redis Cluster.

**Q18. How do you implement a global limit like 10,000 requests/s across the whole system?**
A: A single global bucket key becomes a hot key. Split it into N sub-buckets on different shards (each with limit/N) or let instances lease tokens in batches from the global bucket.

**Q19. How would you monitor a rate limiter?**
A: Track allowed vs throttled per rule and client tier, Redis latency and errors, and fail-open counts. If valid traffic is being dropped, relax rules; if the limiter is ineffective during flash sales, switch to a burst-friendly algorithm like token bucket.

**Q20. What's the difference between hard and soft rate limiting?**
A: Hard limiting never lets requests exceed the threshold; soft limiting allows exceeding it briefly (bursts).

**Q21. At which layers can rate limiting be applied?**
A: Layer 7 (HTTP: users, API keys, endpoints), layer 4 (connections per IP), layer 3 (packets per IP with iptables or firewalls). Lower layers are cheaper but less context-aware.

**Q22. How should clients avoid being rate limited?**
A: Cache responses, respect documented limits, handle 429 gracefully, and retry with exponential backoff, jitter and the server's `Retry-After`.

**Q23. How do you identify the client to rate limit?**
A: Authenticated user ID or API key where available; IP address for anonymous traffic (using trusted proxy headers correctly). Combine keys for abuse cases (user + device, IP + endpoint).

**Q24. How much memory would a token-bucket limiter need for 25M users with 2 rules each?**
A: About 175 bytes per Redis key (measured), so roughly 8.75 GB in the worst case if every bucket were live; with TTLs expiring idle buckets, typically under 1 GB.

**Q25. Why not use locks to prevent the race condition?**
A: Distributed locks add round trips and contention on every request, significantly slowing the limiter, which must add only around a millisecond of latency. Atomic server-side scripts achieve correctness without locks.

---

# 14. Cheat Sheet

## Algorithms in one table

| Algorithm | How | Parameters | Pro | Con |
| --- | --- | --- | --- | --- |
| Token bucket | Tokens refill at a rate; each request takes one | Bucket size, refill rate | Bursts allowed, simple, low memory | Tuning two parameters |
| Leaking bucket | FIFO queue drained at a fixed rate | Queue size, outflow rate | Steady output | Old requests can block new ones |
| Fixed window | Counter per fixed window | Limit, window | Simplest, calendar quotas | Up to 2× at window edges |
| Sliding window log | Timestamps in a sorted set | Limit, window | Exact | High memory |
| Sliding window counter | Current + previous × overlap | Limit, window | Smooth, low memory | Approximate |

## Design in one picture

```mermaid
flowchart LR
    C["Client"] --> RL["Rate limiter<br/>(gateway / middleware)"]
    RL <-->|"atomic Lua"| R[("Redis Cluster")]
    RL --> API["API servers"]
    RL -->|"429 + Retry-After"| C
    RULES["Rules (config)"] --> RL
```

## Key numbers

| Item | Value |
| --- | --- |
| Status code | 429 Too Many Requests |
| Headers | `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Retry-After`, `Retry-After`; IETF draft `RateLimit`, `RateLimit-Policy` |
| Redis round trip | ~0.5 ms in the same data center |
| Token bucket key size | ~174 bytes (measured) |
| Sliding log key (100 entries) | ~1.6 KB (measured) |
| Sliding counter error (Cloudflare) | 0.003% of 400M requests |

## Talking points checklist

- [ ] Clarify: client vs server, rule keys, scale, distributed, inform users
- [ ] Placement: gateway vs server code, with guidelines
- [ ] All 5 algorithms with pros and cons; justify the choice
- [ ] Redis counters with `INCR`/`EXPIRE`, high-level flow
- [ ] Rules (config + cache), 429, headers, queueing
- [ ] Race condition → Lua / atomic ops; synchronization → central Redis
- [ ] Multi-region with eventual consistency; fail-open vs fail-closed
- [ ] Monitoring and rule tuning
- [ ] Hard vs soft, L3/L4/L7, client backoff

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 4
- Stripe engineering blog: "Scaling your API with rate limiters"
- Cloudflare blog: "How we built rate limiting capable of scaling to millions of domains"
- Lyft ratelimit service (GitHub: lyft/ratelimit)
- IETF draft "RateLimit header fields for HTTP" (draft-ietf-httpapi-ratelimit-headers)
- Redis documentation: `INCR`, `EXPIRE`, sorted sets, Lua scripting
- Spring Cloud Gateway reference: RequestRateLimiter; Bucket4j and Resilience4j documentation

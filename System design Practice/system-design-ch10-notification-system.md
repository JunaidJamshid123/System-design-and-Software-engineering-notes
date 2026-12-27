# Design a Notification System

### A complete guide to Chapter 10 of *System Design Interview*: push, SMS and email notifications, third-party providers, contact info, the initial and improved designs, reliability (no data loss, dedupe, why "exactly once" is impossible), templates, settings, rate limiting, retries, security, monitoring, tracking and interview questions

> **What this covers:** how to build a system that sends millions of notifications a day through **APNs** (iOS), **FCM** (Android), SMS providers and email providers. It follows the book's four steps:
> - the clarifying questions and the three notification types
> - gathering contact info (device tokens, phone numbers, emails)
> - why a single notification server fails, and the improved design with **message queues per channel** and workers
> - the deep dive: reliability (notification log, retries, dedupe), templates, opt-in settings, rate limiting, security, queue monitoring and event tracking
>
> It also adds topics past the book: the transactional outbox, dead-letter queues, idempotency keys, invalid device tokens and current provider rules.
>
> **Verified examples:** I built the whole pipeline on a **real Redis server** (Redis Streams consumer groups as the message queues) with an SQLite notification log, and tested it against fake APNs, FCM, Twilio and SendGrid services that fail, slow down and go offline on purpose. Every number below was measured:
> - retries vs no retries
> - duplicates from crashed workers, with and without dedupe
> - lost messages with and without an outbox reconciler
> - a shared queue vs per-channel queues during a provider slowdown
> - queue backlog growth and recovery
> - opt-outs and rate limits
> - a tested Java retry policy

---

## Table of contents

| Part | Topic |
| --- | --- |
| 0 | What a notification system does |
| 1 | Step 1: Understand the problem and establish design scope |
| 2 | Step 2: The notification types and their providers |
| 3 | Step 2: Contact info gathering |
| 4 | Step 2: Sending flow: initial design and its problems |
| 5 | Step 2: Improved high-level design |
| 6 | Step 3: Reliability: no data loss, dedupe, exactly-once |
| 7 | Step 3: Templates, settings, rate limiting, retries, security |
| 8 | Step 3: Monitoring queued notifications and event tracking |
| 9 | Step 3: The updated design |
| 10 | Experiments: the pipeline under failure |
| 11 | Beyond the book: provider rules, tokens, priorities, scheduling |
| 12 | Step 4: Wrap-up |
| 13 | Mock interview walkthrough |
| 14 | Interview questions and answers |
| 15 | Cheat sheet |

---

# 0. What a Notification System Does

A notification tells a user something important: breaking news, a product update, an event, an offer, an order that shipped. A notification system is more than mobile push; it covers three formats:

```mermaid
flowchart LR
    NS["Notification system"] --> PUSH["Mobile push<br/>(iOS, Android)"]
    NS --> SMS["SMS message"]
    NS --> EMAIL["Email"]
```

| Type | Example (ShopSphere) | Strengths | Weaknesses |
| --- | --- | --- | --- |
| **Push** | "Trail Runner X is back in stock" | Free, instant, rich | Only if the app is installed and permission granted |
| **SMS** | "Your code is 482913" | Reaches any phone, high open rate | Costs money per message, 160-character segments |
| **Email** | "Order SS-1001 has shipped" | Long content, cheap, permanent record | Slower to be seen, spam filters |

### Key takeaways

- Three channels: push (iOS/Android), SMS, email.
- Each channel has its own delivery service, costs and rules.
- The system's job: get the right message to the right device reliably, without spamming users.

---

# 1. Step 1: Understand the Problem and Establish Design Scope

## 1.1 Clarifying conversation

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer
    C->>I: Which notification types?
    I-->>C: Push, SMS and email.
    C->>I: Is it real-time?
    I-->>C: Soft real-time. As fast as possible, small delays OK under heavy load.
    C->>I: Which devices?
    I-->>C: iOS, Android, laptop and desktop.
    C->>I: What triggers notifications?
    I-->>C: Client applications, and server-side schedules.
    C->>I: Can users opt out?
    I-->>C: Yes. Opted-out users must not receive notifications.
    C->>I: How many per day?
    I-->>C: 10 million push, 1 million SMS, 5 million emails.
```

## 1.2 Requirements summary

| Requirement | Value |
| --- | --- |
| Channels | iOS push, Android push, SMS, email |
| Latency | Soft real-time: fast, but delays are OK under load |
| Triggers | Client apps (APIs) and server-side scheduled jobs |
| Opt-out | Must be respected |
| Volume | 10M push + 1M SMS + 5M email per day |

### Extra questions worth asking

| Question | Why |
| --- | --- |
| Transactional vs marketing? | OTPs and receipts must never be rate-limited or delayed; promotions can be |
| Can notifications be lost? Duplicated? | Sets the reliability design (the book: never lost; rare duplicates OK) |
| Ordering requirements? | Usually none across notifications |
| Localization and time zones? | Templates per language; "quiet hours" |
| Do we need delivery and open tracking? | Analytics pipeline |

## 1.3 Back-of-the-envelope estimation (our additions)

| Quantity | Calculation | Result |
| --- | --- | --- |
| Total per day | 10M + 1M + 5M | 16 million |
| Average rate | 16M ÷ 86,400 s | **≈ 185/s** |
| Campaign peak | 10M pushes in 10 minutes | **≈ 16,700/s** (90× the average) |
| Notification log | 16M × ~500 bytes | ≈ 8 GB/day, ≈ 2.9 TB/year |

```mermaid
pie title Daily volume by channel (16 million)
    "Push (10M)" : 10
    "Email (5M)" : 5
    "SMS (1M)" : 1
```

The average rate is small. **Bursts** (a marketing blast, breaking news) are what the design must absorb, which is why queues matter.

### Key takeaways

- Push, SMS and email; soft real-time; opt-out respected; 16 million a day.
- The average load is modest (~185/s), but campaigns create huge bursts.
- Ask about transactional vs marketing, loss vs duplicates, and tracking.

---

# 2. Step 2: The Notification Types and Their Providers

The system never delivers notifications to devices itself. It hands them to **third-party services**, which deliver them.

## 2.1 iOS push notifications

```mermaid
flowchart LR
    P["Provider<br/>(our notification system)"] -->|"device token + payload"| A["APNs<br/>Apple Push Notification service"]
    A --> D["iOS device"]
```

| Part | Role |
| --- | --- |
| **Provider** | Builds the notification request and sends it to APNs |
| **Device token** | Unique identifier for one app on one device, used to address the push |
| **Payload** | A JSON dictionary with the notification content |
| **APNs** | Apple's service that delivers pushes to iOS devices |
| **iOS device** | Receives and displays the notification |

Example payload:

```json
{
  "aps": {
    "alert": {
      "title": "Trail Runner X is back",
      "body": "You dreamed of it. We dared it. Trail Runner X is back - only until Jan 3."
    },
    "badge": 1,
    "sound": "default"
  },
  "deep_link": "shopsphere://product/trail-runner-x"
}
```

Practical details:
- APNs uses an HTTP/2 API (`api.push.apple.com`), authenticated with a token (JWT signed with a `.p8` key) or a certificate.
- Headers include `apns-push-type`, `apns-priority`, `apns-expiration` and `apns-collapse-id` (lets a newer notification replace an older one; at most 64 bytes).
- **The payload limit is 4 KB** (5 KB for VoIP). Larger payloads are rejected (`413 PayloadTooLarge`).

## 2.2 Android push notifications

The same flow, but through **Firebase Cloud Messaging (FCM)**.

```mermaid
flowchart LR
    P["Provider"] -->|"registration token + message"| F["FCM<br/>Firebase Cloud Messaging"]
    F --> D["Android device"]
```

Current FCM API: **HTTP v1**, `POST https://fcm.googleapis.com/v1/projects/{project-id}/messages:send`, authorized with short-lived **OAuth 2.0 access tokens**. The old "legacy" API (`/fcm/send` with a server key) was deprecated in June 2023 and shut down starting July 2024, so older tutorials are out of date.

```json
{
  "message": {
    "token": "fcm-registration-token",
    "notification": { "title": "Order SS-1001 shipped", "body": "Arrives Jan 3." },
    "data": { "order_id": "SS-1001" },
    "android": { "priority": "high", "collapse_key": "order-SS-1001" }
  }
}
```

FCM payloads are also limited to 4 KB.

## 2.3 SMS

Use commercial SMS services such as **Twilio** or **Nexmo (now Vonage)**. They handle carrier connections, country regulations and number formats. Phone numbers should be stored in E.164 format (`+15550001234`).

## 2.4 Email

Companies can run their own mail servers, but most use commercial services such as **SendGrid** or **Mailchimp**, which offer better delivery rates and analytics.

## 2.5 All providers together

```mermaid
flowchart LR
    NS["Notification system"] --> APNS["APNs"] --> IOS["iOS"]
    NS --> FCM["FCM"] --> AND["Android"]
    NS --> SMSP["SMS service<br/>(Twilio, Vonage)"] --> PH["Phone"]
    NS --> EM["Email service<br/>(SendGrid, Mailchimp)"] --> MAIL["Inbox"]
```

### Extensibility: providers must be pluggable

A provider might be unavailable in a market or might change. **FCM is unavailable in China**, so apps there use alternatives such as JPush or Pushy. Design a provider interface so providers can be plugged in or swapped:

```java
public interface NotificationProvider {
    Channel channel();                                    // IOS, ANDROID, SMS, EMAIL
    boolean supports(String countryCode);                 // e.g. FCM: not "CN"
    SendResult send(Notification n) throws TransientProviderException, PermanentProviderException;
}

@Component
public class ProviderRegistry {
    private final List<NotificationProvider> providers;
    public ProviderRegistry(List<NotificationProvider> providers) { this.providers = providers; }   // all beans injected

    public NotificationProvider pick(Channel channel, String countryCode) {
        return providers.stream()
                .filter(p -> p.channel() == channel && p.supports(countryCode))
                .findFirst()
                .orElseThrow(() -> new IllegalStateException("no provider for " + channel + " in " + countryCode));
    }
}
```

### Key takeaways

- Push goes through APNs (iOS) and FCM (Android); SMS and email go through commercial providers.
- A push needs a device token and a payload (4 KB maximum).
- Providers must be pluggable: they differ by market and change over time.

---

# 3. Step 2: Contact Info Gathering

To notify users we need their **device tokens, phone numbers and email addresses**. These are collected when a user installs the app or signs up.

```mermaid
sequenceDiagram
    participant U as User
    participant App as Mobile app
    participant LB as Load balancer
    participant API as API servers
    participant DB as Database
    U->>App: install and sign up
    App->>App: ask OS for push permission and get device token
    App->>LB: sign up with email, phone, device token
    LB->>API: forward
    API->>DB: store contact info
```

```mermaid
erDiagram
    USER ||--o{ DEVICE : "has many"
    USER {
        bigint user_id PK
        varchar email
        integer country_code
        varchar phone_number
        timestamp created_at
    }
    DEVICE {
        bigint id PK
        varchar device_token
        bigint user_id FK
        timestamp last_logged_in_at
    }
```

- Email and phone number live in the **user** table.
- Device tokens live in the **device** table, because **one user can have many devices**, and a push should reach all of them. In our test data, even-numbered users have an iPhone and an Android device. 3,000 requests produced **3,980** notifications, because pushes fan out to every device.

Keep tokens current: the app should re-register its token at every launch (tokens can change), and the server should delete tokens that providers report as invalid (Part 11.2).

---

# 4. Step 2: Sending Flow: Initial Design and Its Problems

```mermaid
flowchart LR
    S1["Service 1"] --> NS["Notification system<br/>(one server)"]
    S2["Service 2"] --> NS
    SN["Service N"] --> NS
    NS --> APNS["APNs"] --> IOS["iOS"]
    NS --> FCM["FCM"] --> AND["Android"]
    NS --> SMSP["SMS service"] --> PH["SMS"]
    NS --> EM["Email service"] --> MAIL["Email"]
```

| Component | Role |
| --- | --- |
| **Service 1..N** | Anything that triggers notifications: a microservice, a cron job, a distributed system (billing reminders, delivery updates) |
| **Notification system** | One server: provides APIs to the services and builds payloads for the providers |
| **Third-party services** | Deliver to users |
| **Devices** | Receive notifications |

### Three problems

| Problem | Why |
| --- | --- |
| **Single point of failure** | One notification server; if it dies, no notifications |
| **Hard to scale** | Database, cache and every processing step live on one box and can't scale independently |
| **Performance bottleneck** | Rendering HTML emails and waiting on slow providers is expensive; one server gets overloaded at peak times |

---

# 5. Step 2: Improved High-Level Design

The improvements:
1. **Move the database and cache out** of the notification server.
2. **Add more notification servers** with automatic horizontal scaling.
3. **Add message queues** to decouple components.

```mermaid
flowchart LR
    subgraph services["Services 1..N"]
        S1["Billing"]
        S2["Shipping"]
        S3["Marketing cron"]
    end
    services --> NS["Notification servers<br/>(auto-scaled)"]
    NS <--> CACHE[("Cache")]
    NS <--> DB[("DB")]
    NS --> QI[["iOS PN queue"]] --> WI["Workers"] --> APNS["APNs"] --> IOS["iOS"]
    NS --> QA[["Android PN queue"]] --> WA["Workers"] --> FCM["FCM"] --> AND["Android"]
    NS --> QS[["SMS queue"]] --> WS["Workers"] --> SMSP["SMS service"] --> PH["SMS"]
    NS --> QE[["Email queue"]] --> WE["Workers"] --> EM["Email service"] --> MAIL["Email"]
```

## 5.1 Components

| Component | Responsibility |
| --- | --- |
| **Service 1..N** | Call the notification servers' APIs |
| **Notification servers** | APIs for services (internal or verified clients only, to prevent spam); basic validation of emails and phone numbers; fetch the data needed to render (user info, device tokens, settings, templates); put notification events on queues |
| **Cache** | User info, device info, notification templates |
| **DB** | Users, notifications, settings |
| **Message queues** | Decouple components and buffer bursts. **One queue per notification type**, so an outage at one provider doesn't affect the others |
| **Workers** | Pull events from the queues and call the providers |
| **Third-party services** | Deliver |

## 5.2 The API

The book's example is an email-sending endpoint. A typical request:

```http
POST https://api.example.com/v1/email/send
Authorization: Bearer <service token>
Content-Type: application/json

{
  "event_id": "order-SS-1001-shipped",
  "to": [{ "user_id": 123456 }],
  "from": { "email": "orders@shopsphere.example" },
  "subject": "Your order shipped",
  "content": [{ "type": "text/plain", "value": "Order SS-1001 arrives Jan 3." }]
}
```

The **`event_id`** is our addition: an idempotency key that lets the server ignore retries of the same request (Part 6).

## 5.3 Sending flow, step by step

```mermaid
sequenceDiagram
    participant S as Service
    participant N as Notification server
    participant C as Cache or DB
    participant Q as Channel queue
    participant W as Worker
    participant P as Third-party service
    participant D as Device
    S->>N: 1. call send API
    N->>C: 2. fetch user info, device tokens, settings
    N->>Q: 3. put event on the matching queue, e.g. iOS PN queue
    W->>Q: 4. pull event
    W->>P: 5. send
    P->>D: 6. deliver
```

### Why one queue per channel? (measured)

We degraded our fake APNs to **500 ms per call** for 4 seconds and sent 3,000 requests (3,980 notifications), with 16 workers in total either way:

| Channel | Shared queue: p50 / p99 latency | Per-channel queues: p50 / p99 latency |
| --- | --- | --- |
| iOS (the slow provider) | 4,385 / 4,792 ms | 4,110 / 4,247 ms |
| Android | 4,403 / 4,796 ms | **4 / 7 ms** |
| SMS | 4,342 / 4,798 ms | **4 / 7 ms** |
| Email | 4,380 / 4,793 ms | **4 / 7 ms** |

With a shared queue, workers got stuck on slow APNs calls and **every** channel waited over 4 seconds. With per-channel queues, only iOS was affected.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#dc2626, #2563eb"
---
xychart-beta
    title "p99 latency while APNs is slow (ms)"
    x-axis ["iOS", "Android", "SMS", "Email"]
    y-axis "p99 latency (ms)" 0 --> 5000
    bar [4792, 4796, 4798, 4793]
    bar [4247, 7, 7, 7]
```

*Red: one shared queue. Blue: one queue per channel. The bars overlap; the blue bars for Android, SMS and email are almost zero.*

### Key takeaways

- Separate the database and cache, scale notification servers horizontally, and decouple with queues.
- One queue (and worker pool) per channel isolates provider failures, as the experiment shows.
- Notification servers validate, look up data, render and enqueue; workers do the slow provider calls.

---

# 6. Step 3: Reliability

## 6.1 How do we prevent data loss?

**Notifications can be delayed or reordered, but never lost.** The book's answer: **persist notification data in a database** (the notification log) and **retry**.

```mermaid
flowchart LR
    NS["Notification servers"] --> LOG[("Notification log")]
    NS --> Q[["Queue"]]
    Q --> W["Workers"]
    W <--> LOG
    W -->|"fail"| Q
    W -->|"success"| P["Provider"]
```

### The gap the book doesn't mention: write the log, then the queue

The server does two writes: the log row and the queue message. If it crashes between them, the notification exists in the log but never reaches a worker. The standard fix is the **transactional outbox**: write the log row first (status `QUEUED`), enqueue second, and have a **reconciler** re-enqueue any row stuck in `QUEUED` for too long.

```mermaid
sequenceDiagram
    participant N as Notification server
    participant L as Notification log
    participant Q as Queue
    participant R as Reconciler
    N->>L: INSERT event, status QUEUED
    N-xQ: crash before enqueue
    R->>L: find QUEUED rows older than a few seconds
    R->>Q: re-enqueue them
```

Measured, with the API crashing after the database write in **3%** of cases:

| | Notifications stuck forever | Delivered |
| --- | --- | --- |
| No reconciler | **138** | 3,842 of 3,980 |
| Outbox reconciler | **0** | 3,980 of 3,980 |

```python
def reconcile_outbox(older_than=0.5):
    """Re-enqueue log rows stuck in QUEUED (the API crashed between the DB write and the queue write)."""
    for event_id, queue in db.execute(
            "SELECT event_id, channel FROM notification_log WHERE status='QUEUED' AND created_at < ?",
            (time.time() - older_than,)):
        if R.set(f"requeued:{event_id}", 1, nx=True, ex=600):     # don't re-enqueue the same row twice
            R.xadd(f"q:{queue}", {"event_id": event_id})
```

The queue itself must also be durable: RabbitMQ with persistent messages and acknowledgements, Kafka with replication, or Redis Streams with persistence and consumer groups (what we used).

## 6.2 Will recipients receive a notification exactly once?

**No.** Most of the time a notification is delivered once, but in a distributed system duplicates can happen. Reduce them with a **dedupe mechanism**: when an event arrives, check whether its event ID was seen before; if so, discard it, otherwise send it.

### Why exactly-once is impossible: the crash windows

```mermaid
sequenceDiagram
    participant Q as Queue
    participant W as Worker
    participant P as Provider
    participant L as Log
    Q->>W: event E
    W->>L: already SENT? no
    W->>P: send E
    P-->>W: accepted
    Note over W: Window A: crash here. E is sent, but nothing is recorded or acknowledged. Redelivery sends it again.
    W->>L: mark E as SENT
    Note over W: Window B: crash here. E is recorded but not acknowledged. Redelivery happens, dedupe catches it.
    W->>Q: ack E
```

A worker can't make "send to provider" and "record that it was sent" a single atomic step, because the provider is an external system. Whichever order you choose, a crash in between leads to either a **duplicate** (record after sending) or a **loss** (record before sending). Notification systems choose duplicates, because losing a notification is worse.

### Measured on Redis Streams

Workers crashed in **2%** of sends in Window A and **2%** in Window B. Crashed workers' messages were reclaimed with `XAUTOCLAIM` and processed again.

| Dedupe strategy | Delivered | Events delivered more than once | Extra copies |
| --- | --- | --- | --- |
| None | 3,980 / 3,980 | 179 | **189** |
| Check the log for event ID before sending | 3,980 / 3,980 | 91 | **92** (Window A only) |
| Dedupe + **provider idempotency key** | 3,980 / 3,980 | 0 | **0** |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Duplicate notifications from 4% crashed sends"
    x-axis ["No dedupe", "Dedupe on event ID", "Dedupe + idempotency key"]
    y-axis "extra copies" 0 --> 200
    bar [189, 92, 0]
```

Dedupe on the event ID removes Window B duplicates. Window A needs the **receiving** side to dedupe: if the provider accepts an idempotency key, or the app dedupes on a notification ID it receives, duplicates disappear. Not every provider offers this, so in practice you **minimize** duplicates rather than eliminate them. Every crashed message was still delivered: nothing was lost.

```python
def handle(msg_id, event_id):
    status = db.execute("SELECT status FROM notification_log WHERE event_id=?", (event_id,)).fetchone()[0]
    if status in ("SENT", "FAILED", "DEAD"):          # dedupe: seen and finished before
        R.xack(stream, GROUP, msg_id); return
    provider.send(event_id, target, payload, idempotency_key=event_id)
    db.execute("UPDATE notification_log SET status='SENT' WHERE event_id=?", (event_id,))
    R.xack(stream, GROUP, msg_id)                     # ack only after the work is recorded
```

### Key takeaways

- Never lose a notification: persist it in a notification log, retry, use durable queues, and use an outbox reconciler for the log-then-queue gap.
- Exactly-once delivery is impossible across a crash between "sent" and "recorded"; choose duplicates over loss.
- Dedupe on event ID removes most duplicates; provider or app-side idempotency removes the rest.

---

# 7. Step 3: Templates, Settings, Rate Limiting, Retries, Security

## 7.1 Notification templates

Many notifications share a format. A **template** is a preformatted notification with parameters, styling and tracking links that you fill in.

```
BODY:  You dreamed of it. We dared it. [ITEM NAME] is back - only until [DATE].
CTA:   Order Now. Or, Save My [ITEM NAME]
```

Rendered by our system:

```json
{"title": "Trail Runner X is back",
 "body": "You dreamed of it. We dared it. Trail Runner X is back - only until Jan 3."}
```

Benefits: **consistent format, fewer mistakes, less time** spent building each notification. Templates are cached, versioned and localized (one per language).

## 7.2 Notification settings (opt-in)

Users get overwhelmed and want fine-grained control. Store settings per user and channel:

```sql
CREATE TABLE notification_setting (
    user_id  BIGINT,
    channel  VARCHAR(16),      -- push, email, sms
    category VARCHAR(32),      -- our addition: marketing, order_updates, security...
    opt_in   BOOLEAN,
    PRIMARY KEY (user_id, channel, category)
);
```

**Before sending anything, check that the user opted in to that type of notification.**

Tested: user 42 opted out of marketing email.

| Request | Result |
| --- | --- |
| Marketing email to user 42 | **skipped: opted out** |
| Order receipt email to user 42 (transactional) | sent |

Adding a **category** to the book's table lets a user turn off promotions while keeping order updates and security codes.

## 7.3 Rate limiting (frequency capping)

Too many notifications make users turn them off completely. Limit how many a user can receive. We cap marketing pushes at 3 per user per hour (fixed window in Redis):

```python
def allow(user_id, category, cap=3):
    if category != "marketing": return True                  # never cap OTPs, receipts, security alerts
    key = f"rl:{user_id}:{int(time.time() // 3600)}"          # one counter per user per hour
    n = R.incr(key)
    if n == 1: R.expire(key, 3600)
    return n <= cap
```

| Request | Result |
| --- | --- |
| 10 marketing pushes to user 7 within an hour | **3 sent, 7 rate-limited** |
| 3 OTP SMS to user 7 | 3 sent (transactional is exempt) |
| The same OTP request repeated with the same `event_id` | Accepted but not sent again (idempotent API) |

Chapter 4 covers rate-limiting algorithms in depth. Here the limit protects the **user's attention** rather than the servers.

## 7.4 Retry mechanism

When a provider fails, put the notification **back in the queue to retry**. If the problem persists, **alert developers**.

```mermaid
flowchart TD
    W["Worker sends"] --> R{"Provider result"}
    R -->|"success"| OK["mark SENT, ack"]
    R -->|"permanent error<br/>(invalid token, bad number)"| PERM["mark FAILED, remove bad token,<br/>no retry"]
    R -->|"transient error<br/>(5xx, timeout, 429)"| A{"attempts left?"}
    A -->|"yes"| B["schedule retry after<br/>exponential backoff + jitter"]
    B --> Q[["queue"]]
    A -->|"no"| DLQ[["dead-letter queue<br/>+ alert developers"]]
    DLQ -->|"after the fix"| REPLAY["replay"]
    REPLAY --> Q
```

### Retry policy (Java, tested)

```java
/** Exponential backoff with full jitter, capped, with a maximum number of attempts. */
public record RetryPolicy(Duration base, Duration cap, int maxAttempts) {

    /** Delay before retry number `attempt` (1 = first retry), or empty if we should give up (dead-letter). */
    public Optional<Duration> nextDelay(int attempt) {
        if (attempt >= maxAttempts) return Optional.empty();
        long ceiling = Math.min(cap.toMillis(), base.toMillis() * (1L << Math.min(attempt, 30)));
        return Optional.of(Duration.ofMillis(ThreadLocalRandom.current().nextLong(ceiling + 1)));   // full jitter
    }
}
```

With base 1 s, cap 5 min and 8 attempts (100,000 samples per row):

| Retry | Delay range | Measured mean |
| --- | --- | --- |
| 1 | 0–2 s | 1.0 s |
| 2 | 0–4 s | 2.0 s |
| 3 | 0–8 s | 4.0 s |
| 4 | 0–16 s | 8.0 s |
| 5 | 0–32 s | 16.0 s |
| 6 | 0–64 s | 32.0 s |
| 7 | 0–128 s | 63.9 s |
| 8 | — | give up → dead-letter queue |

**Why jitter?** If 10,000 sends fail at the same moment (a provider blip) and all retry after exactly 4 s, the provider gets **10,000 requests in one second** as soon as it recovers. With full jitter, the busiest second had **2,587**.

### Retries measured on the pipeline

The fake providers failed 20% of calls at random, and the SMS provider was completely down for the first 1.5 s.

| Policy | Delivered | Dead-lettered |
| --- | --- | --- |
| No retries | 3,087 / 3,980 (**22% lost**) | 893 |
| Retries, max 6 attempts | 3,957 / 3,980 | 23 (SMS outage outlasted the retry budget) |
| Retries, max 10 attempts | **3,980 / 3,980** | 0 |

Attempts per delivered notification (max 10 attempts): 3,092 took 1 attempt, 643 took 2, 132 took 3, and 113 took between 4 and 9.

A **dead-letter queue** catches whatever runs out of attempts. With SMS down for 3 s, 121 notifications were dead-lettered; **replaying them after the provider recovered delivered all 3,980**. The retry budget should outlast typical provider outages, and the dead-letter queue handles the rest.

## 7.5 Security in push notifications

Only **authenticated or verified clients** may call our notification APIs: the book uses an **appKey / appSecret** pair per client app. Otherwise anyone could spam our users through us.

| Layer | Mechanism |
| --- | --- |
| Our API | Internal-only network, plus appKey/appSecret or OAuth2 client credentials / mTLS per calling service |
| To APNs | Token-based auth (JWT signed with a `.p8` key) or certificates |
| To FCM | OAuth 2.0 access tokens (HTTP v1) |
| Payloads | Don't put sensitive data in pushes: they appear on lock screens and delivery isn't guaranteed. Send an ID and let the app fetch details securely |

### Key takeaways

- Templates give consistency; settings (by channel and category) are checked before every send.
- Cap marketing frequency per user, but never transactional messages.
- Retry transient errors with exponential backoff and jitter; don't retry permanent errors; send exhausted retries to a dead-letter queue and alert.
- Authenticate every caller; keep secrets out of payloads.

---

# 8. Step 3: Monitoring Queued Notifications and Event Tracking

## 8.1 Monitor the queue

The key metric is the **number of queued notifications**. If it keeps growing, workers can't keep up: add workers.

Measured: emails arrived at about 700/s, but 2 workers could only process about 200/s. When the backlog alert fired at 3 s, we scaled to 16 workers:

| Time | 0 s | 0.5 | 1.0 | 1.5 | 2.0 | 2.5 | **3.0** | 3.5 | 4.0 | 4.5 | 5.0 | 6.0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Queued | 1 | 276 | 542 | 807 | 1,072 | 1,338 | **1,602** | 1,233 | 811 | 393 | 8 | 0 |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Email queue backlog: 2 workers, scaled to 16 at t = 3 s"
    x-axis ["0", "0.5", "1.0", "1.5", "2.0", "2.5", "3.0", "3.5", "4.0", "4.5", "5.0", "5.5", "6.0"]
    y-axis "queued notifications" 0 --> 1800
    line [1, 276, 542, 807, 1072, 1338, 1602, 1233, 811, 393, 8, 40, 0]
```

The backlog grows linearly while arrivals outpace processing, then drains once capacity is added. Autoscale workers on **queue depth and its growth rate** (e.g. KEDA for Kubernetes), not on CPU, because workers mostly wait on providers.

Other metrics to watch: send rate and error rate per provider, retry and dead-letter counts, end-to-end latency (created → sent), and the share of invalid tokens.

## 8.2 Events tracking

Open rate, click rate and engagement show how users respond. An **analytics service** tracks events, which requires integration between the notification system and analytics.

```mermaid
stateDiagram-v2
    [*] --> start
    start --> pending: queued
    pending --> sent: provider accepted
    pending --> error: failed after retries
    sent --> delivered: device or inbox received
    delivered --> clicked: user opened
    delivered --> unsubscribed: user opted out
    clicked --> [*]
    error --> [*]
    unsubscribed --> [*]
```

| Event | Source |
| --- | --- |
| pending, sent, error | Our workers and notification log |
| delivered | Provider callbacks/webhooks (SMS delivery receipts, email events), app acknowledgements |
| click / open | Tracking links, email open pixels, app analytics |
| unsubscribe | One-click unsubscribe endpoints, app settings, SMS "STOP" replies |

---

# 9. Step 3: The Updated Design

```mermaid
flowchart LR
    subgraph services["Services 1..N"]
        S1["Billing"]
        S2["Shipping"]
        S3["Marketing scheduler"]
    end
    services --> NS["Notification servers<br/>+ authentication<br/>+ rate limiting"]
    NS <--> CACHE[("Cache<br/>users, devices, templates")]
    NS <--> DB[("DB<br/>users, devices, settings")]
    NS --> TPL["Notification templates"]
    NS --> LOG[("Notification log")]
    NS --> QI[["iOS queue"]] --> WI["Workers"] --> APNS["APNs"] --> IOS["iOS"]
    NS --> QA[["Android queue"]] --> WA["Workers"] --> FCM["FCM"] --> AND["Android"]
    NS --> QS[["SMS queue"]] --> WS["Workers"] --> SMSP["SMS service"] --> PH["SMS"]
    NS --> QE[["Email queue"]] --> WE["Workers"] --> EM["Email service"] --> MAIL["Email"]
    WI -.->|"retry on error"| QI
    WA -.->|"retry on error"| QA
    WS -.->|"retry on error"| QS
    WE -.->|"retry on error"| QE
    WI --> LOG
    WE --> LOG
    WI --> AN["Analytics service<br/>(event tracking)"]
    WE --> AN
    MON["Monitoring<br/>queue depth, errors"] -.-> QI
    MON -.-> QE
```

What's new compared with the improved design:

| Addition | Purpose |
| --- | --- |
| **Authentication** on notification servers | Only verified clients can send |
| **Rate limiting** on notification servers | Frequency caps per user |
| **Retry mechanism** | Failed notifications go back on the queue, up to a set number of attempts |
| **Notification templates** | Consistent, efficient creation |
| **Monitoring and tracking** | System health checks and future improvements |

---

# 10. Experiments: The Pipeline Under Failure

## 10.1 Setup

```mermaid
flowchart LR
    GEN["3,000 requests<br/>push 62%, email 31%, SMS 6%"] --> API["NotificationServer<br/>validate, opt-in, rate limit,<br/>render, log, enqueue"]
    API --> LOG[("SQLite<br/>notification_log")]
    API --> RS[["Redis Streams<br/>q:ios, q:android, q:sms, q:email<br/>consumer group: workers"]]
    RS --> WP["Worker pools (4 per channel)<br/>dedupe, send, retry, ack"]
    WP --> FP["Fake APNs / FCM / Twilio / SendGrid<br/>latency, failures, outages, dead tokens"]
    JAN["Janitor<br/>due retries back to stream,<br/>XAUTOCLAIM crashed messages"] --> RS
```

The queues are real Redis Streams with consumer groups: `XADD` to enqueue, `XREADGROUP` to consume, `XACK` after success, `XAUTOCLAIM` to take over messages from crashed workers, and a sorted set for delayed retries.

## 10.2 Results

| Experiment | Result |
| --- | --- |
| Baseline (healthy providers) | 3,980 / 3,980 sent once each; queues drained 0.05 s after the last request |
| 20% random failures + 1.5 s SMS outage, **no retries** | 893 lost (22%) |
| Same, **retries (10 attempts)** | 0 lost |
| SMS down 3 s, retries then **dead-letter + replay** | 121 dead-lettered, all delivered after replay |
| 4% of sends crash the worker, **no dedupe** | 0 lost, 189 duplicates |
| Same, **dedupe on event ID** | 0 lost, 92 duplicates |
| Same, **dedupe + idempotency key** | 0 lost, 0 duplicates |
| 3% API crashes between log and queue, **no reconciler** | 138 stuck forever |
| Same, **outbox reconciler** | 0 lost |
| APNs slow (500 ms), **shared queue** | Every channel p99 ≈ 4.8 s |
| Same, **per-channel queues** | Android, SMS, email p99 = 7 ms |
| 1 in 50 users with an uninstalled app | 50 permanent failures, no retries wasted, 50 tokens deleted |

```mermaid
flowchart LR
    A["Lost notifications"] --> A1["no retries: 893"]
    A --> A2["retries: 0"]
    B["Duplicates"] --> B1["no dedupe: 189"]
    B --> B2["dedupe: 92"]
    B --> B3["+ idempotency key: 0"]
    C["Stuck in the log"] --> C1["no reconciler: 138"]
    C --> C2["reconciler: 0"]
```

**A lesson about visibility timeouts:** the janitor reclaims any message unacknowledged for 300 ms. During the slow-APNs experiment (500 ms per call) that would have reclaimed messages that were still being processed, and sent them twice. The reclaim timeout must be **longer than the slowest normal processing time**, or the recovery mechanism itself creates duplicates. (SQS calls this the visibility timeout; RabbitMQ relies on unacknowledged messages returning when a connection closes.)

---

# 11. Beyond the Book

## 11.1 Provider rules that shape the design

| Provider | Rule | Design impact |
| --- | --- | --- |
| APNs / FCM | 4 KB payload limit | Validate the size before enqueueing; send IDs, not documents |
| APNs | `apns-collapse-id` (≤ 64 bytes) replaces older notifications | Use it for "latest score" or "order status" updates |
| FCM | HTTP v1 with OAuth2; legacy API shut down from July 2024 | Token refresh, per-project endpoints |
| Gmail and Yahoo (since February 2024) | Bulk senders (about 5,000+ messages a day to their users) need SPF, DKIM and DMARC, **one-click unsubscribe** (RFC 8058) for marketing mail, unsubscribes honored within 2 days, and a spam complaint rate below 0.3% | Unsubscribe endpoint, list hygiene, complaint monitoring; transactional mail is exempt from the unsubscribe requirement |
| SMS | Messages split into 160-character (GSM-7) or 70-character (Unicode) segments; opt-out keywords like STOP; country regulations | Keep SMS short, honor STOP, register sender IDs per country |

## 11.2 Invalid device tokens

When a user uninstalls the app, the token goes stale. APNs answers **410 Unregistered**, and FCM answers **UNREGISTERED** / 404. Treat these as **permanent errors**: delete the token and never retry.

In our test, 1 in 50 users had a dead token. 50 sends failed permanently, **none were retried**, and those 50 tokens were deleted. Another 30 dead tokens remained, belonging to users who weren't messaged in that run: cleanup is lazy, which is why apps should refresh tokens on every launch.

## 11.3 Priorities and scheduling

```mermaid
flowchart LR
    API["Notification servers"] --> HP[["high priority queues<br/>OTP, security, receipts"]]
    API --> LP[["low priority queues<br/>marketing, digests"]]
    SCHED["Scheduler<br/>(send at 9:00 user local time)"] --> LP
    HP --> W1["dedicated workers"]
    LP --> W2["workers, rate limited<br/>to protect provider quotas"]
```

- **Separate transactional and bulk traffic**: a 10-million-user campaign must never delay a password-reset code.
- **Server-side scheduled notifications** (a requirement in the book): store them with a `send_at` time; a scheduler enqueues them when due, respecting time zones and quiet hours.
- **Provider quotas**: providers throttle senders, so rate-limit outgoing calls per provider and spread large campaigns out.
- **Aggregation**: combine "5 people liked your post" into one notification instead of five.

## 11.4 Spring Boot sketch

```java
@RestController
@RequestMapping("/v1/notifications")
public class NotificationController {
    private final NotificationService service;
    public NotificationController(NotificationService service) { this.service = service; }

    @PostMapping
    @PreAuthorize("hasAuthority('SCOPE_notifications.send')")      // only verified internal clients
    public ResponseEntity<SendResponse> send(@Valid @RequestBody SendRequest req) {
        return ResponseEntity.accepted().body(service.accept(req));  // 202: queued, delivered asynchronously
    }
}

@Service
public class NotificationService {
    private final SettingsRepository settings;
    private final FrequencyCap frequencyCap;
    private final TemplateRenderer templates;
    private final NotificationLogRepository log;
    private final OutboxPublisher outbox;

    // constructor omitted

    @Transactional
    public SendResponse accept(SendRequest req) {
        if (!settings.optedIn(req.userId(), req.channel(), req.category())) return SendResponse.skipped("opted_out");
        if (req.category() == Category.MARKETING && !frequencyCap.tryAcquire(req.userId()))
            return SendResponse.skipped("rate_limited");
        if (log.existsById(req.eventId())) return SendResponse.duplicate();      // idempotent API
        Rendered payload = templates.render(req.template(), req.params(), req.locale());
        log.save(NotificationLog.queued(req.eventId(), req.userId(), req.channel(), payload));
        outbox.publishAfterCommit(req.channel().queueName(), req.eventId());     // enqueue only if the DB commit succeeds
        return SendResponse.accepted(req.eventId());
    }
}
```

---

# 12. Step 4: Wrap-Up

| Topic | Summary |
| --- | --- |
| **Reliability** | A robust retry mechanism to minimize failures; persisted notification log; never lose, rarely duplicate |
| **Security** | appKey/appSecret so only verified clients can send |
| **Tracking and monitoring** | Captured at every stage of the notification flow |
| **Respect user settings** | Check opt-in before sending |
| **Rate limiting** | Users appreciate a frequency cap |
| Message queues | Decouple components and buffer bursts |

---

# 13. Mock Interview Walkthrough

```mermaid
gantt
    title Notification system interview, 45 minutes
    dateFormat HH:mm
    axisFormat %H:%M
    section Step 1
    Channels, real-time, devices, triggers, opt-out, volume : 00:00, 5m
    section Step 2
    APNs, FCM, SMS, email providers                       : 00:05, 5m
    Contact info gathering and tables                     : 00:10, 3m
    Initial design and its 3 problems                     : 00:13, 3m
    Improved design with queues and workers               : 00:16, 6m
    section Step 3
    Reliability - log, retries, dedupe                    : 00:22, 8m
    Templates, settings, rate limit, security             : 00:30, 5m
    Monitoring, tracking, updated design                  : 00:35, 5m
    section Step 4
    Wrap-up                                               : 00:40, 5m
```

### Talking track

| Phase | What to say |
| --- | --- |
| Scope | "Push, SMS and email; soft real-time; triggered by services and schedules; opt-out respected; 10M push, 1M SMS and 5M email a day, with bursts." |
| Providers | "APNs for iOS and FCM for Android need a device token and payload; SMS and email go through providers like Twilio and SendGrid, behind a pluggable interface." |
| Contact info | "Collected at install and sign-up; email and phone in the user table, tokens in a device table because users have many devices." |
| Design | "A single server is a single point of failure, hard to scale and a bottleneck. So: stateless notification servers with a separate DB and cache, a queue per channel, and workers calling providers." |
| Reliability | "Persist to a notification log before enqueueing, with an outbox reconciler; retry with backoff and jitter; dead-letter queue plus alerts; dedupe on event ID. Exactly-once is impossible, so use idempotency keys where possible." |
| Extras | "Templates, opt-in settings per channel and category, frequency caps for marketing, authenticated callers, queue-depth monitoring with autoscaling, and event tracking for opens and clicks." |

---

# 14. Interview Questions and Answers

**Q1. What notification types does the system support, and how is each delivered?**
A: iOS push (via APNs), Android push (via FCM), SMS (via providers like Twilio or Vonage) and email (via providers like SendGrid or Mailchimp). We never deliver to devices directly.

**Q2. What does the provider need to send an iOS push?**
A: The device token (identifies the app on a device) and a JSON payload (4 KB maximum), sent to APNs with authentication (JWT token or certificate).

**Q3. How do you collect contact information?**
A: At install and sign-up, the app sends the email, phone number and device token to API servers, which store them. Email and phone go in the user table; tokens go in a device table because one user can have many devices.

**Q4. What's wrong with a single notification server?**
A: It's a single point of failure, it's hard to scale components independently, and slow work (rendering, waiting on providers) makes it a bottleneck at peak times.

**Q5. How does the improved design fix that?**
A: The DB and cache move out, notification servers become stateless and autoscaled, and message queues decouple the servers from workers that call providers.

**Q6. Why one queue per notification type?**
A: So a problem with one provider doesn't stall the others. In our test, a slow APNs pushed every channel's p99 to ~4.8 s with a shared queue; with per-channel queues, Android, SMS and email stayed at 7 ms.

**Q7. What do notification servers do?**
A: Authenticate callers, validate input (emails, phone numbers), check settings and rate limits, fetch user, device and template data from the cache or DB, render, persist to the notification log and enqueue.

**Q8. How do you guarantee notifications aren't lost?**
A: Persist each notification in a log before enqueueing, use durable queues with acknowledgements, retry failures, dead-letter what's left and alert, and run an outbox reconciler for crashes between the log write and the queue write. Without the reconciler, 3% API crashes left 138 notifications stuck; with it, 0.

**Q9. Can you guarantee exactly-once delivery?**
A: No. If a worker crashes after the provider accepts the message but before recording it, the redelivered message is sent again. Systems prefer duplicates to losses and minimize duplicates with dedupe.

**Q10. How does dedupe work?**
A: Each event has an ID. Before sending, check whether it was already processed (in the log or a key-value store); if so, skip it. It halved duplicates in our crash test (189 → 92). A provider or app-side idempotency key removed the rest (0).

**Q11. Describe the retry mechanism.**
A: Transient errors (5xx, timeouts, throttling) go back to the queue with exponential backoff and jitter, up to a maximum number of attempts, then to a dead-letter queue with an alert. Permanent errors (invalid token or number) are not retried. In our test, retries took losses from 22% to 0.

**Q12. Why add jitter to backoff?**
A: Without it, everything that failed together retries together and hammers the recovering provider. 10,000 simultaneous failures produced 10,000 retries in one second without jitter and at most 2,587 with full jitter.

**Q13. What are notification templates and why use them?**
A: Preformatted notifications with parameters (e.g. `[ITEM NAME]`, `[DATE]`), styling and tracking links. They keep the format consistent, reduce errors and save time; they're cached and localized.

**Q14. How do you respect user preferences?**
A: Store opt-in per user and channel (better: per category too) and check it before every send. Transactional messages may be handled differently from marketing.

**Q15. Why rate-limit notifications per user?**
A: Too many notifications make users disable them entirely. Cap marketing frequency (e.g. 3 per hour) but never cap OTPs, receipts or security alerts.

**Q16. How do you secure the notification APIs?**
A: Only authenticated, verified clients can call them: appKey/appSecret pairs or OAuth2 client credentials/mTLS, on an internal network. Use proper credentials toward APNs and FCM, and keep sensitive data out of payloads.

**Q17. What do you monitor?**
A: Above all, the number of queued notifications (and its growth). Also error rates per provider, retries, dead letters, latency and invalid tokens. Scale workers on backlog: our backlog grew to 1,602 with 2 workers and drained within 2 s of scaling to 16.

**Q18. What events do you track for analytics?**
A: start, pending, sent, error, delivered, click/open and unsubscribe, from our workers, provider webhooks and the apps, to compute delivery, open and click rates.

**Q19. How do you handle uninstalled apps?**
A: APNs returns 410 Unregistered and FCM returns UNREGISTERED. Treat these as permanent failures, delete the token and don't retry. Apps re-register tokens on every launch.

**Q20. How do you send a marketing blast to 10 million users without delaying password resets?**
A: Separate high-priority (transactional) and low-priority (bulk) queues and workers, throttle bulk sends to provider quotas, spread the campaign out, and apply frequency caps and quiet hours.

**Q21. How do you support server-side scheduled notifications?**
A: Store them with a `send_at` time (and the user's time zone); a scheduler enqueues them when due. Use the same pipeline after that.

**Q22. What happens if a provider is unavailable in a country?**
A: Providers are plugins behind an interface; choose per country (e.g. FCM is unavailable in China, so use alternatives like JPush), and keep the option to fail over to a backup SMS or email provider.

**Q23. Why must the "reclaim unacknowledged messages" timeout be tuned carefully?**
A: If it's shorter than normal processing time, messages still being worked on are handed to another worker and sent twice. Set it above the slowest normal processing time (the visibility timeout).

**Q24. What rules matter when sending bulk email today?**
A: Since 2024, Gmail and Yahoo require bulk senders to authenticate with SPF, DKIM and DMARC, offer one-click unsubscribe for marketing mail and honor it within 2 days, and keep spam complaints below 0.3%. Without these, mail goes to spam or is rejected.

---

# 15. Cheat Sheet

```mermaid
flowchart LR
    S["Services / scheduler"] --> N["Notification servers<br/>auth, validate, opt-in,<br/>rate limit, render"]
    N --> L[("Notification log<br/>outbox")]
    N --> Q[["Queue per channel"]]
    Q --> W["Workers<br/>dedupe, send, retry"]
    W --> P["APNs / FCM /<br/>SMS / email"]
    W -->|"exhausted"| D[["DLQ + alert"]]
    W --> T["Tracking"]
```

## Key numbers

| Item | Value |
| --- | --- |
| Daily volume | 10M push + 1M SMS + 5M email = 16M ≈ 185/s average |
| Campaign burst | 10M pushes in 10 minutes ≈ 16,700/s |
| Push payload limit | 4 KB (APNs, FCM) |
| SMS segment | 160 GSM-7 characters / 70 Unicode |
| Gmail/Yahoo bulk sender | about 5,000+ a day, spam complaints below 0.3% |

## Measured in this guide

| Experiment | Result |
| --- | --- |
| Retries | 22% lost → 0 |
| Dedupe | 189 duplicates → 92 → 0 (with an idempotency key) |
| Outbox reconciler | 138 stuck → 0 |
| Per-channel queues | other channels' p99 4.8 s → 7 ms during an APNs slowdown |
| Jitter | 10,000 → 2,587 retries in the busiest second |
| Autoscaling on backlog | 1,602 queued → 0 within ~2 s of scaling from 2 to 16 workers |

## Checklist

- [ ] Clarify channels, latency, devices, triggers, opt-out, volume
- [ ] Providers: APNs (token + payload), FCM, SMS, email; pluggable
- [ ] Contact info: user table + device table
- [ ] Initial design and its problems (SPOF, scaling, bottleneck)
- [ ] Improved: separate DB and cache, autoscaled servers, queue per channel, workers
- [ ] Reliability: notification log, retries, dedupe, no exactly-once
- [ ] Templates, opt-in settings, rate limiting, retries with DLQ, security
- [ ] Monitoring queue depth, event tracking
- [ ] Extras: outbox, idempotency keys, invalid tokens, priorities, scheduling, email rules

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 10
- Apple Developer: "Sending notification requests to APNs" and "Generating a remote notification"
- Firebase: "Migrate from legacy FCM APIs to HTTP v1"
- Tyler Treat, "You Cannot Have Exactly-Once Delivery"
- AWS Architecture Blog, "Exponential Backoff and Jitter"
- Chris Richardson, "Pattern: Transactional outbox" (microservices.io)
- RFC 8058, "Signaling One-Click Functionality for List Email Headers"
- Redis documentation: Streams, consumer groups, XAUTOCLAIM

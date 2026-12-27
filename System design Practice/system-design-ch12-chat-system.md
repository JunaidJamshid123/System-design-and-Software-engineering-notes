# Design a Chat System

### A complete guide to Chapter 12 of *System Design Interview*: requirements, polling vs long polling vs WebSocket, stateless and stateful services, storage and data models, message IDs, service discovery, 1-on-1 / multi-device / group message flows, online presence, and interview questions

> **What this covers:** how apps like Facebook Messenger, WhatsApp, Slack and Discord deliver messages in real time. It follows the book's four steps:
> - the clarifying questions, and why **WebSocket** beats polling and long polling for the receiving side
> - the split into stateless services, the stateful chat service and third-party push
> - storage: why a **key-value store**, the message tables, and how to generate **message IDs**
> - the deep dive: **service discovery**, the **1-on-1 flow**, **multi-device sync** with `cur_max_message_id`, **small group chat** with per-user inboxes, and **online presence** with heartbeats and pub/sub fanout
>
> It also adds topics past the book: idempotent sends, out-of-order delivery, failover, login storms and end-to-end encryption.
>
> **Verified examples:** I built a working chat system on one machine: two WebSocket chat servers, an API server with service discovery, a presence server, Redis for routing, ID sequences and presence, and SQLite as the message store. Every number below was measured:
> - polling vs long polling vs WebSocket with 500 users
> - 1-on-1 delivery across servers, offline sync and push, multi-device sync
> - a 100-member group with concurrent senders
> - naive vs heartbeat presence on a flaky connection
> - killing a chat server with no messages lost
> - a 1,000-login storm on service discovery
> - memory per WebSocket connection

---

## Table of contents

| Part | Topic |
| --- | --- |
| 0 | What a chat system is |
| 1 | Step 1: Understand the problem and establish design scope |
| 2 | Step 2: How clients and servers communicate (polling, long polling, WebSocket) |
| 3 | Step 2: High-level design (stateless, stateful, third-party) |
| 4 | Step 2: Storage, data models and message IDs |
| 5 | Step 3: Service discovery |
| 6 | Step 3: Message flows (1-on-1, multiple devices, small groups) |
| 7 | Step 3: Online presence |
| 8 | Experiments: the system under failure |
| 9 | Step 4: Wrap-up topics |
| 10 | Mock interview walkthrough |
| 11 | Interview questions and answers |
| 12 | Cheat sheet |

---

# 0. What a Chat System Is

Almost everyone uses a chat app, but "chat" means different things:

```mermaid
mindmap
  root((Chat apps))
    One-on-one
      Facebook Messenger
      WhatsApp
      WeChat
    Office group chat
      Slack
    Large communities and gaming
      Discord
      Low-latency voice
```

It's **extremely important to nail down the exact requirements**: you don't want to design a group-chat system when the interviewer has one-on-one chat in mind.

At its core, a chat service does three things:

```mermaid
flowchart LR
    S["Sender"] -->|"message"| CS["Chat service<br/>1. receive messages<br/>2. find recipients and relay<br/>3. hold messages for offline users"]
    CS -->|"message"| R["Receiver"]
```

Clients never talk to each other directly; every message goes through the chat service.

---

# 1. Step 1: Understand the Problem and Establish Design Scope

## 1.1 Clarifying conversation

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer
    C->>I: One-on-one or group chat?
    I-->>C: Both.
    C->>I: Mobile app, web app, or both?
    I-->>C: Both.
    C->>I: What scale?
    I-->>C: 50 million daily active users.
    C->>I: Group member limit?
    I-->>C: A maximum of 100 people.
    C->>I: Which features? Attachments?
    I-->>C: 1-on-1, group chat, online indicator. Text only.
    C->>I: Message size limit?
    I-->>C: Less than 100,000 characters.
    C->>I: End-to-end encryption?
    I-->>C: Not required now, discuss if time allows.
    C->>I: How long do we keep chat history?
    I-->>C: Forever.
```

## 1.2 Requirements summary

| Feature | Detail |
| --- | --- |
| One-on-one chat | **Low delivery latency** |
| Small group chat | Up to **100** members |
| Online presence | Green dot for online friends |
| Multiple devices | One account logged in on several devices at once |
| Push notifications | For offline users |
| Scale | **50 million DAU** |
| Messages | Text only, < 100,000 characters, kept forever |

## 1.3 Back-of-the-envelope estimation (our assumptions)

| Quantity | Calculation | Result |
| --- | --- | --- |
| Messages per day | 50M DAU × 40 messages | 2 billion |
| Message rate | 2B ÷ 86,400 s | **≈ 23,000/s** (peak ~70,000/s) |
| Storage | 2B × ~100 bytes | ≈ 200 GB/day ≈ **73 TB/year** (before replication) |
| Concurrent connections | Book's example | 1M (each holds a WebSocket) |
| Memory for connections | 1M × 10 KB (book) / × 18.4 KB (we measured, Python) | 10–18 GB |
| Read:write ratio | 1-on-1 chat | ≈ 1:1 |

```mermaid
flowchart LR
    D["50M DAU"] -->|"× 40 msgs"| M["2B messages/day<br/>≈23K/s"]
    M -->|"× 100 B"| S["≈200 GB/day<br/>≈73 TB/year, kept forever"]
    D -->|"online at once"| C["millions of WebSockets<br/>→ many chat servers"]
```

### Key takeaways

- Scope: 1-on-1 + groups up to 100, presence, multiple devices, push, 50M DAU, text only, history forever.
- Storage grows without limit, and connections are long-lived: both shape the design.

---

# 2. Step 2: How Clients and Servers Communicate

The **sender** side is easy: the client opens an HTTP connection and sends the message. The **keep-alive** header keeps the connection open and avoids repeated TCP handshakes. Facebook originally sent messages over HTTP.

The **receiver** side is hard: HTTP is client-initiated, so the server can't simply push a message. Three techniques simulate server-initiated messages:

## 2.1 Polling

The client asks "any new messages?" at a fixed interval.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: new messages?
    S-->>C: no
    C->>S: new messages?
    S-->>C: no
    C->>S: new messages?
    S-->>C: yes, here they are
    C->>S: new messages?
    S-->>C: no
```

**Problem:** most answers are "no", which wastes server resources. A short interval means many wasted requests; a long interval means slow delivery.

## 2.2 Long polling

The client sends a request and the server **holds it open** until a message arrives or a timeout passes; then the client immediately asks again.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: new messages? (request held open)
    Note over S: waits...
    S-->>C: message arrives, response sent
    C->>S: new messages? (immediately again)
    Note over S: waits until timeout
    S-->>C: timeout, nothing new
    C->>S: new messages?
```

Drawbacks:
- **Sender and receiver may be on different servers.** HTTP servers are usually stateless; with round-robin load balancing, the server that receives the message may not hold the receiver's long-poll connection.
- **The server can't tell whether a client has disconnected.**
- **It's inefficient for quiet users**: they still reconnect after every timeout.

## 2.3 WebSocket

The most common solution. A WebSocket connection is **initiated by the client**, is **bidirectional and persistent**, and starts as an HTTP connection that is **upgraded** through a handshake. Because it uses ports 80/443, it usually works through firewalls.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: HTTP GET with Upgrade: websocket
    S-->>C: 101 Switching Protocols
    Note over C,S: persistent, bidirectional connection
    S-->>C: message
    C->>S: message
    S-->>C: message
```

Since WebSocket is bidirectional, there's no strong reason to use HTTP for sending either. **Using WebSocket for both sending and receiving simplifies the design.** Because the connections are persistent, **efficient connection management on the server is critical.**

```mermaid
flowchart LR
    S["Sender"] <-->|"ws"| CS["Chat service"]
    CS <-->|"ws"| R["Receiver"]
```

## 2.4 Measured: polling vs long polling vs WebSocket

500 users, each receiving messages at random (on average 1 every 5 s) for 20 s, about 2,000 messages in total. The server is aiohttp (Python):

| Technique | HTTP requests | Empty responses | Latency p50 | Latency p99 | Server CPU |
| --- | --- | --- | --- | --- | --- |
| Polling every 1 s | **10,500** | 8,772 (84%) | 505 ms | 997 ms | 1.21 s |
| Polling every 5 s | 2,500 | 1,257 | **2,428 ms** | **4,946 ms** | 0.54 s |
| Long polling (10 s timeout) | 2,735 | 727 | 0.4 ms | 1.4 ms | 1.23 s |
| **WebSocket** | **0** (500 connections, 2,007 frames) | 0 | **0.3 ms** | 1.7 ms | 0.63 s |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Server requests per delivered message"
    x-axis ["Poll 1 s", "Poll 5 s", "Long poll", "WebSocket"]
    y-axis "requests per message" 0 --> 6
    bar [5.47, 1.30, 1.36, 0]
```

- **Polling** trades load for latency: 1-second polling made 5.5 requests per message, and 84% of answers were empty. 5-second polling averaged 2.4 s of delay.
- **Long polling** is fast, but every message costs a new HTTP request, quiet users still reconnect on each timeout, and it has the routing and disconnect problems above.
- **WebSocket** pushes each message as one frame on an already-open connection, with the lowest latency and roughly half the server CPU of polling every second or long polling.

### Key takeaways

- HTTP with keep-alive is fine for sending; receiving needs a server push technique.
- Polling wastes requests; long polling is better but still per-message HTTP with routing and disconnect issues.
- WebSocket (bidirectional, persistent, starts as an HTTP upgrade) is the standard. Use it for both directions.

---

# 3. Step 2: High-Level Design

WebSocket is the main protocol for chat, but **everything else doesn't have to be**: sign-up, login and user profiles use ordinary HTTP request/response.

## 3.1 Three categories of services

```mermaid
flowchart TB
    U["User"] -->|"http"| LB["Load balancer"]
    U <-->|"ws"| CHAT
    subgraph stateless["Stateless services"]
        LB --> SD["Service discovery"]
        LB --> AUTH["Authentication service"]
        LB --> GM["Group management"]
        LB --> UP["User profile"]
    end
    subgraph stateful["Stateful service"]
        CHAT["Chat service"]
    end
    subgraph third["Third-party integration"]
        PN["Push notification"]
    end
    CHAT --> PN
```

| Category | Contents | Notes |
| --- | --- | --- |
| **Stateless services** | Login, sign-up, user profile, group management, service discovery | Behind a load balancer that routes by path; monolith or microservices; many can be bought off the shelf. **Service discovery** gives the client a list of chat server hostnames |
| **Stateful service** | The **chat service** | Each client keeps a persistent connection to one chat server and normally doesn't switch while that server is up. Service discovery works with it to avoid overloading servers |
| **Third-party integration** | **Push notifications** | Tell users about new messages when the app isn't running (Chapter 10) |

## 3.2 Scalability: why not one server?

At 1M concurrent users × 10 KB per connection, all connections fit in about **10 GB on one server**. We measured **18.4 KB per idle WebSocket** (Python/aiohttp, 5,000 connections: RSS 49 MB → 139 MB), so about 18 GB. Fitting is not the issue: **a single server is a single point of failure**, which is a deal breaker. Starting from a single-server design is fine, as long as you say it's only a starting point.

## 3.3 Adjusted high-level design

```mermaid
flowchart TB
    U1["User A"] <-->|"real-time messaging, ws"| CS["Chat servers"]
    U1 <-->|"ws"| PS["Presence servers"]
    U1 -->|"http"| LB["Load balancer"]
    LB --> API["API servers<br/>login, signup, profile"]
    CS --> NS["Notification servers"]
    API --> KV[("KV store")]
    CS --> KV
    PS --> KV
    NS --> KV
    U2["User B"] <-->|"ws"| CS
```

| Component | Responsibility |
| --- | --- |
| **Chat servers** | Send and receive messages over persistent WebSockets |
| **Presence servers** | Manage online/offline status |
| **API servers** | Everything else: login, sign-up, profile changes |
| **Notification servers** | Push notifications |
| **Key-value store** | Chat history; offline users see their history when they come back |

---

# 4. Step 2: Storage, Data Models and Message IDs

## 4.1 Relational or NoSQL?

Two kinds of data:

| Data | Store |
| --- | --- |
| **Generic data**: user profiles, settings, friend lists | Relational databases, with replication and sharding |
| **Chat history** | Depends on the read/write pattern |

Chat history's read/write pattern:
- **Enormous volume.** Messenger and WhatsApp were processing 60 billion messages a day in 2016.
- **Only recent chats are accessed frequently.**
- **Random access** is still needed sometimes: search, mentions, jump to a message.
- The **read:write ratio is about 1:1** for 1-on-1 chat.

The book recommends **key-value stores**:

| Reason | |
| --- | --- |
| Easy horizontal scaling | Add nodes as history grows forever |
| Very low latency | |
| Relational DBs handle the **long tail** poorly | Random access is expensive when indexes grow huge |
| Proven by chat apps | Facebook Messenger used **HBase**; Discord used **Cassandra** |

**Update:** Discord later moved its trillions of messages from Cassandra to **ScyllaDB**, a Cassandra-compatible database written in C++. The cluster shrank from 177 to 72 nodes and tail latencies dropped. The key-value, partitioned-by-channel model stayed the same.

## 4.2 Data models

```mermaid
erDiagram
    MESSAGE {
        bigint message_id PK
        bigint message_from
        bigint message_to
        text content
        timestamp created_at
    }
    GROUP_MESSAGE {
        bigint channel_id PK "partition key"
        bigint message_id PK "clustering key"
        bigint user_id
        text content
        timestamp created_at
    }
```

| Table | Primary key | Why |
| --- | --- | --- |
| **Message (1-on-1)** | `message_id` | It decides message order. **`created_at` can't**, because two messages can be created at the same moment |
| **Group message** | `(channel_id, message_id)` | `channel_id` is the **partition key**, because every group query works within one channel. "Channel" and "group" mean the same thing here |

In Cassandra/ScyllaDB terms (shown for illustration; our tests used SQLite with the same keys):

```sql
CREATE TABLE group_message (
    channel_id bigint,
    message_id bigint,
    user_id    bigint,
    content    text,
    created_at timestamp,
    PRIMARY KEY ((channel_id), message_id)          -- partition by channel, sort by message_id
) WITH CLUSTERING ORDER BY (message_id DESC);       -- newest first: "load the latest 50" is one sequential read

SELECT * FROM group_message WHERE channel_id = ? AND message_id < ? LIMIT 50;   -- scroll back
```

**Measured: why not order by `created_at`?** With 5 people sending concurrently into one group, **55 of 200 messages shared a millisecond** with another message. The timestamps can't say which came first; the message IDs can.

## 4.3 Message IDs

`message_id` must be:
1. **Unique**
2. **Sortable by time**: newer messages have higher IDs

| Option | Verdict |
| --- | --- |
| `auto_increment` (MySQL) | NoSQL stores usually don't offer it |
| **Global 64-bit generator** like Snowflake (Chapter 7) | Works everywhere |
| **Local sequence number generator** | IDs unique **within a channel** only. Enough, because order only matters within a 1-on-1 or group channel. **Easier** than a global generator |

```mermaid
flowchart LR
    M1["message in channel A"] --> GEN{"ID generator"}
    M2["message in channel B"] --> GEN
    GEN -->|"INCR seq:A → 41"| A[("channel A: ...39, 40, 41")]
    GEN -->|"INCR seq:B → 7"| B[("channel B: ...5, 6, 7")]
```

Our implementation uses a Redis counter per channel:

```python
mid = await redis.incr(f"seq:{channel}")        # unique and ordered within the channel, atomic
```

Measured: 500 alternating 1-on-1 messages got IDs **1..500, gapless and in order**. 200 group messages from 5 concurrent senders on two different chat servers got IDs **1..200, gapless**.

### Key takeaways

- Generic data in relational DBs; chat history in a horizontally scalable key-value store.
- 1-on-1: key `message_id`. Group: key `(channel_id, message_id)` with `channel_id` as the partition key.
- Order by `message_id`, never `created_at`. A local per-channel sequence is enough and simpler than a global ID.

---

# 5. Step 3: Service Discovery

Service discovery **recommends the best chat server** for a client, based on criteria like geographic location and server capacity. **Apache ZooKeeper** is a popular choice: chat servers register themselves, and discovery picks one.

```mermaid
sequenceDiagram
    participant A as User A
    participant LB as Load balancer
    participant API as API servers
    participant SD as Service discovery (ZooKeeper)
    participant C2 as Chat server 2
    A->>LB: 1. log in
    LB->>API: 2. forward
    API->>API: 3. authenticate
    API->>SD: find the best chat server
    SD-->>API: chat server 2
    API-->>A: connect to chat server 2
    A->>C2: 4. WebSocket connection
```

```mermaid
flowchart LR
    subgraph zk["Service discovery (ZooKeeper)"]
        R1["chat server 1: 230k connections"]
        R2["chat server 2: 120k connections"]
        R3["chat server 3: 310k connections"]
    end
    CS1["Chat server 1"] -.->|"registers, ephemeral node"| R1
    CS2["Chat server 2"] -.->|"registers"| R2
    CS3["Chat server 3"] -.->|"registers"| R3
    API["API server"] -->|"pick least loaded and alive"| zk
```

In our build, each chat server refreshes a registration key with a **2-second TTL** (like a ZooKeeper ephemeral node, it disappears if the server dies) and reports its connection count.

### Pitfall we hit: login storms

When a chat server dies, all its users log in again at once. Our first discovery logic read the server loads, then incremented the chosen server's count in a separate step. Concurrent logins all read the same "least loaded" server. We measured 1,000 simultaneous logins across 4 servers:

| Discovery logic | s1 | s2 | s3 | s4 |
| --- | --- | --- | --- | --- |
| Read, then increment (racy) | **443** | 244 | 182 | 131 |
| **Pick + increment atomically** (Lua script) | 250 | 250 | 250 | 250 |

```lua
-- runs atomically inside Redis: choose the least-loaded live server and count the login
for _, sid in ipairs(redis.call('ZRANGE', 'servers', 0, -1)) do
  local url = redis.call('GET', 'srv_alive:' .. sid)     -- skip servers whose registration expired
  if url then
    redis.call('ZINCRBY', 'servers', 1, sid)
    return {sid, url}
  end
end
return nil
```

In ZooKeeper, the same idea uses atomic operations or a short lock. Clients should also reconnect with **random jitter** so they don't all arrive in the same instant.

---

# 6. Step 3: Message Flows

## 6.1 One-on-one chat flow

```mermaid
flowchart LR
    A["User A"] -->|"1"| CS1["Chat server 1"]
    CS1 -->|"2"| IDG["ID generator"]
    CS1 -->|"3"| MQ[["Message sync queue"]]
    MQ -->|"4"| KV[("KV store")]
    MQ -->|"5.a if B online"| CS2["Chat server 2"]
    MQ -->|"5.b if B offline"| PN["PN servers"]
    CS2 -->|"6"| B["User B"]
```

| Step | What happens |
| --- | --- |
| 1 | User A sends a message to chat server 1 |
| 2 | Chat server 1 gets a message ID from the ID generator |
| 3 | Chat server 1 sends the message to the message sync queue |
| 4 | The message is stored in the key-value store |
| 5.a | If User B is **online**, the message goes to chat server 2, where B is connected |
| 5.b | If User B is **offline**, the push notification servers send a push |
| 6 | Chat server 2 forwards the message to User B over the persistent WebSocket |

**How does chat server 1 reach chat server 2?** It needs a **routing table**: `user → chat server(s)`. In our build, each chat server records `conn:{user} → {device: server}` in Redis on connect and subscribes to its own pub/sub channel `srv:{id}`. Forwarding a message means publishing to the recipient's server channel.

```python
async def handle_send(self, user, f):
    ch = f["channel"]
    if not await self.r.sismember(f"members:{ch}", user): return {"type": "error", "reason": "not a member"}
    dedupe = f"cmid:{user}:{f['client_msg_id']}"                 # client retries must not create duplicates
    if (prev := await self.r.get(dedupe)):
        return {"type": "ack", "client_msg_id": f["client_msg_id"], "message_id": int(prev), "duplicate": True}
    mid = await self.r.incr(f"seq:{ch}")                         # step 2: per-channel ID
    await self.r.set(dedupe, mid, ex=3600)
    now = int(time.time() * 1000)
    self.db.execute("INSERT INTO message VALUES (?,?,?,?,?)", (ch, mid, user, f["text"], now))   # step 4
    for m in await self.r.smembers(f"members:{ch}"):             # every member's inbox, including the sender's
        iid = await self.r.incr(f"inbox_seq:{m}")                # (so the sender's other devices get it too)
        self.db.execute("INSERT INTO inbox VALUES (?,?,?,?)", (m, iid, ch, mid))
        frame = {"type": "msg", "inbox_id": iid, "channel": ch, "message_id": mid, "from": user,
                 "text": f["text"], "created_at": now}
        await self.deliver_to_user(m, frame)                     # step 5.a / 5.b
    return {"type": "ack", "client_msg_id": f["client_msg_id"], "message_id": mid}

async def deliver_to_user(self, user, frame):
    conns = await self.r.hgetall(f"conn:{user}")                 # device -> chat server
    if not conns:
        await self.r.incr("push_notifications"); return          # 5.b offline: push notification
    for server in set(conns.values()):                           # 5.a online: route to the server(s)
        await self.r.publish(f"srv:{server}", json.dumps({"to": user, "frame": frame}))
```

(Our build stores and fans out synchronously inside the chat server; the book's **message sync queue** decouples that work so a slow store doesn't block the WebSocket.)

**Measured (Alice on chat server 1, Bob on chat server 2):**

| Test | Result |
| --- | --- |
| 500 messages across servers | All delivered; latency p50 **1.5 ms**, p99 **5.2 ms** |
| IDs | 1..500, gapless, in order |
| Client retries a send with the same `client_msg_id` | Same `message_id` returned, `duplicate=True`, no second message |
| Bob offline, Alice sends 5 | **5 push notifications**; on reconnect, `sync(cur_max)` returned exactly those 5 |

## 6.2 Message synchronization across multiple devices

User A has a phone and a laptop, each with its own WebSocket connection. **Each device keeps `cur_max_message_id`**, the latest message ID it has. A message is new for that device if:
- the recipient is the logged-in user, **and**
- its ID in the KV store is **greater than** the device's `cur_max_message_id`.

```mermaid
flowchart LR
    subgraph userA["User A"]
        PH["Phone<br/>cur_max_message_id = 653"]
        LT["Laptop<br/>cur_max_message_id = 842"]
    end
    PH <-->|"ws"| CS["Chat server 1"]
    LT <-->|"ws"| CS
    CS --> KV[("KV store")]
    PH -.->|"fetch messages with id > 653"| KV
    LT -.->|"fetch messages with id > 842"| KV
```

Each device catches up independently from the KV store.

**Our implementation:** every user has an **inbox** (the message sync queue) with its own sequence `inbox_id`; each device's cursor is its highest `inbox_id`. On connect, the device sends `{"type": "sync", "cur_max": N}`:

```python
def sync(self, user, cur_max):
    return self.db.execute("""SELECT i.inbox_id, i.channel_id, i.message_id, m.sender, m.content, m.created_at
                              FROM inbox i JOIN message m ON m.channel_id = i.channel_id AND m.message_id = i.message_id
                              WHERE i.user_id = ? AND i.inbox_id > ? ORDER BY i.inbox_id""", (user, cur_max)).fetchall()
```

**Measured:**

| Test | Result |
| --- | --- |
| Carol's phone (server 2) and laptop (server 1); Dave sends, Carol replies from her phone | Both devices show both messages (her own reply reaches her laptop too) |
| Laptop closed; Dave sends 3 | Laptop reconnects with `cur_max = 2` and syncs exactly 3; phone and laptop then hold **identical lists** |

### Pitfall: the cursor must be the highest *contiguous* ID

Live messages can arrive **out of order**: two senders on different servers both write into Bob's inbox, and the later inbox ID can be delivered first. In our 100-member group test, **183** live deliveries arrived out of inbox order. If a device sets `cur_max` to the highest ID it has seen and then disconnects, it never asks for the gap again: those messages are **silently lost** on that device. Our client keeps `cur_max` at the highest ID **with no gaps below it**, tracks out-of-order arrivals separately, and drops duplicates.

```python
def receive(self, m):
    iid = m["inbox_id"]
    if iid <= self.cur_max or iid in self.above: return            # duplicate (live + sync overlap)
    self.above.add(iid); self.messages.append(m)
    while self.cur_max + 1 in self.above:                          # advance only over contiguous IDs
        self.cur_max += 1; self.above.discard(self.cur_max)
```

## 6.3 Small group chat flow

When User A sends to a group of A, B and C, **the message is copied into each member's message sync queue**, one for B and one for C. Think of the sync queue as the recipient's **inbox**.

```mermaid
flowchart LR
    A["User A"] --> CS["Chat server"]
    CS --> QB[["Message sync queue<br/>(User B's inbox)"]]
    CS --> QC[["Message sync queue<br/>(User C's inbox)"]]
    QB --> B["User B"]
    QC --> C["User C"]
```

Why this works for small groups:
- **Sync is simple**: each client only checks its own inbox.
- **Copies are cheap when groups are small.** WeChat uses a similar approach and caps groups at 500 members.
- For very large groups, a copy per member isn't acceptable.

On the receiving side, one inbox collects messages from many senders and groups:

```mermaid
flowchart LR
    A["User A"] --> CS1["Chat server 1"]
    B["User B"] --> CS2["Chat server 2"]
    CS1 --> QC[["User C's message sync queue"]]
    CS2 --> QC
    QC --> C["User C"]
```

**Measured (100-member group, 5 concurrent senders on two chat servers, 200 messages):**

| Result | Value |
| --- | --- |
| Every member received | **200 / 200** (all 100 members) |
| Message IDs | 1..200, gapless |
| Inbox copies written | **20,000** (200 × 100 members): the cost of copy-per-member |
| Delivery latency to all members | p50 62 ms, p99 159 ms |
| Members whose arrival order differed from `message_id` order | **100 / 100**, so clients must sort each channel by `message_id` |

```mermaid
flowchart LR
    S["1 message"] -->|"group of 100"| C100["100 inbox writes"]
    S -->|"group of 500 (WeChat limit)"| C500["500 inbox writes"]
    S -->|"channel of 100,000"| CBIG["100,000 writes: too many,<br/>so readers fetch from the channel instead"]
```

For large channels (Slack/Discord-style), store each message once per channel and let clients read from the channel with a per-channel cursor, instead of copying into every inbox.

### Key takeaways

- 1-on-1: chat server → ID → sync queue → KV store → route to the recipient's chat server, or push if offline.
- Multiple devices: each device keeps its own cursor and fetches newer messages from the store.
- Small groups: copy each message into every member's inbox (cheap at ≤ 100–500 members).
- Use idempotent sends (`client_msg_id`), keep the cursor at the highest contiguous ID, and sort by `message_id`.

---

# 7. Step 3: Online Presence

The green dot next to a friend's name. **Presence servers** manage status and talk to clients over WebSocket.

## 7.1 Login and logout

```mermaid
sequenceDiagram
    participant A as User A
    participant P as Presence servers
    participant KV as KV store
    A->>P: WebSocket connected (login)
    P->>KV: A: status=online, last_active_at=now
    A->>P: logout
    P->>KV: A: status=offline
```

## 7.2 Disconnection and heartbeats

The naive approach marks a user offline on every disconnect and online on every reconnect. But users disconnect and reconnect constantly (driving through a tunnel, switching networks), so the indicator would **flicker**.

The fix is a **heartbeat**: an online client sends a heartbeat every few seconds; if no heartbeat arrives for **x seconds**, the user is considered offline.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Presence server
    C->>P: heartbeat (t = 0 s)
    C->>P: heartbeat (t = 5 s)
    C->>P: heartbeat (t = 10 s)
    Note over C: disconnected, no reconnect
    Note over P: no heartbeat for x = 30 s
    P->>P: t = 40 s, mark offline
```

```python
async def sweeper():                                   # presence server: runs every 200 ms
    now = time.time()
    async for key in r.scan_iter("presence:*"):
        user = key.split(":", 1)[1]
        status, last_hb = await r.hmget(key, "status", "last_hb")
        if status == "online" and last_hb and now - float(last_hb) > HB_TIMEOUT:
            await set_status(user, "offline")           # silence longer than x -> offline (and fan out)
```

**Measured** (timings scaled down 10×: heartbeat every 0.5 s, timeout x = 3 s). Erin drives through 5 tunnels, each a 1-second disconnect, and has 50 friends:

| Presence logic | Status changes during 5 short disconnects | Events sent to friends | Real disconnect shown offline after |
| --- | --- | --- | --- |
| Naive (connect/disconnect) | **10** (flicker) | 550 | 0.1 s |
| **Heartbeat** | **0** | 50 (only the initial "online") | 2.6 s |

The trade-off is visible: heartbeats hide short drops but show a real disconnect a few seconds late. **x** sets that balance.

## 7.3 Online status fanout

Friends learn about status changes through **publish-subscribe**: **each friend pair has a channel**. When A's status changes, the event goes to channels A-B, A-C and A-D, which B, C and D subscribe to over their WebSockets.

```mermaid
flowchart LR
    A["User A<br/>status change"] --> P["Presence servers"]
    P --> CAB[["channel A-B"]] --> B["User B"]
    P --> CAC[["channel A-C"]] --> C["User C"]
    P --> CAD[["channel A-D"]] --> D["User D"]
```

This works for small groups (WeChat caps groups at 500). For large groups it's expensive: a **100,000-member group** would generate **100,000 events per status change**. At our scale, 50M users × 10 status changes a day × 100 friends = **~580,000 presence events per second**. Fixes:
- **Fetch presence lazily**: only when a user opens a group or refreshes the friend list.
- **Subscribe only to friends currently on screen**, and batch updates.
- **Use heartbeats** to suppress flicker (which cut events 11× in our test).

### Key takeaways

- Login and logout set status directly; disconnections use heartbeats with a timeout x.
- Heartbeats remove flicker (10 changes → 0 in our test) at the cost of a few seconds' delay for real disconnects.
- Pub/sub per friend pair works for small groups; large groups need lazy fetching.

---

# 8. Experiments: The System Under Failure

## 8.1 What we built

```mermaid
flowchart TB
    CL["Test clients (aiohttp)<br/>phone / laptop devices,<br/>cursor + dedupe + auto-reconnect"] -->|"http: login"| API["API server<br/>service discovery (atomic Lua pick)"]
    CL <-->|"ws"| S1["Chat server s1"]
    CL <-->|"ws"| S2["Chat server s2"]
    S1 <--> RD[("Redis<br/>registry, routing pub/sub,<br/>seq per channel, inbox seq,<br/>presence")]
    S2 <--> RD
    API <--> RD
    PRES["Presence server<br/>heartbeat sweeper,<br/>friend-pair pub/sub"] <--> RD
    S1 --> DB[("SQLite (WAL)<br/>message, inbox tables")]
    S2 --> DB
```

## 8.2 Chat server crash

40 group members were split 20/20 across two chat servers. We **killed server s1** (SIGKILL) while messages kept flowing:

```mermaid
sequenceDiagram
    participant U as 20 users on s1
    participant API as API / discovery
    participant S2 as Chat server s2
    participant KV as Message store
    Note over U: s1 crashes, WebSockets drop
    U->>API: re-login after backoff
    API-->>U: s1 registration expired, use s2
    U->>S2: connect + sync(cur_max)
    S2->>KV: inbox messages after cur_max
    KV-->>U: everything sent during the outage
```

| Measure | Result |
| --- | --- |
| Before the crash | s1: 20, s2: 20 |
| Messages sent during the outage | 20 |
| After failover | s2: 40 (discovery skipped the dead server once its 2 s registration expired) |
| Messages per member at the end | **40 / 40 for all 40 members, gapless**; duplicates 0 |

Messages for users on the dead server were routed to a server that no longer existed, so live delivery failed. Because every message was **stored before routing** and clients **sync from their cursor on reconnect**, nothing was lost.

## 8.3 Summary of all measurements

| Experiment | Result |
| --- | --- |
| Polling (1 s) vs WebSocket | 10,500 requests vs 0; p50 505 ms vs 0.3 ms |
| 1-on-1 across servers | p50 1.5 ms, p99 5.2 ms, IDs gapless |
| Idempotent retry | Same `message_id`, no duplicate |
| Offline recipient | 5 pushes, 5 synced on reconnect |
| Multi-device | Laptop synced exactly the 3 missed messages |
| Group of 100, 5 concurrent senders | 200/200 delivered to all; 20,000 inbox copies; 55 `created_at` ties |
| Presence on a flaky network | Naive 10 flips vs heartbeat 0 |
| Chat server killed | 0 messages lost |
| Login storm | Racy 443/244/182/131 vs atomic 250 each |
| Memory per idle WebSocket | 18.4 KB (Python/aiohttp) |

---

# 9. Step 4: Wrap-Up Topics

| Topic | Notes |
| --- | --- |
| **Media files** (photos, videos) | Much larger than text: compression, cloud/object storage, thumbnails; messages carry only a URL |
| **End-to-end encryption** | Only sender and recipient can read messages. WhatsApp has used the **Signal Protocol** by default since 2016; Meta began enabling E2EE by default on Messenger in December 2023, built on the Signal Protocol plus its own **Labyrinth** protocol for encrypted message storage across devices. The server then only relays ciphertext |
| **Client-side caching** | Cache messages on the device to reduce data transfer |
| **Load time** | Slack built **Flannel**, a geographically distributed edge cache for users, channels and so on |
| **Chat server failure** | Hundreds of thousands of connections per server; service discovery (ZooKeeper) hands clients a new server. Clients reconnect with backoff and jitter, then sync |
| **Message resend** | Retries and queueing; make sends idempotent with a client message ID |

```mermaid
flowchart LR
    subgraph e2ee["End-to-end encryption"]
        A["Alice's device<br/>encrypts with Bob's keys"] -->|"ciphertext"| SRV["Chat servers<br/>store and forward ciphertext only"]
        SRV -->|"ciphertext"| B["Bob's device<br/>decrypts"]
    end
```

With E2EE, server-side features like search and spam filtering must move to the client or work on metadata only.

## The complete architecture

```mermaid
flowchart TB
    subgraph clients["Clients (web, mobile, multiple devices)"]
        C1["Phone"]
        C2["Laptop"]
    end
    clients -->|"http"| LB["Load balancer"]
    LB --> API["API servers<br/>auth, profile, groups"]
    API --> SD["Service discovery<br/>(ZooKeeper)"]
    clients <-->|"ws"| CS["Chat servers<br/>(stateful)"]
    clients <-->|"ws"| PS["Presence servers<br/>(heartbeats)"]
    CS --> IDG["ID generator<br/>(per-channel sequence)"]
    CS --> MQ[["Message sync queues<br/>(per-user inbox)"]]
    MQ --> KV[("KV store<br/>HBase / Cassandra / ScyllaDB")]
    CS <-->|"routing"| ROUTE[("User → chat server map<br/>+ pub/sub")]
    CS --> PN["Push notification servers"]
    PS --> KV
    API --> RDB[("Relational DB<br/>users, friends, settings")]
    SD -.-> CS
```

---

# 10. Mock Interview Walkthrough

```mermaid
gantt
    title Chat system interview, 45 minutes
    dateFormat HH:mm
    axisFormat %H:%M
    section Step 1
    Scope - 1on1, groups, presence, devices, scale : 00:00, 5m
    section Step 2
    Polling, long polling, WebSocket               : 00:05, 6m
    Stateless, stateful, third-party design        : 00:11, 4m
    Storage, data models, message IDs              : 00:15, 6m
    section Step 3
    Service discovery                              : 00:21, 4m
    1on1 flow and multi-device sync                : 00:25, 6m
    Group chat flow                                : 00:31, 4m
    Online presence                                : 00:35, 5m
    section Step 4
    Wrap-up - media, E2EE, failures                : 00:40, 5m
```

### Talking track

| Phase | What to say |
| --- | --- |
| Scope | "1-on-1 and groups up to 100, online presence, multiple devices, push notifications, 50M DAU, text under 100K characters, history forever." |
| Protocol | "Polling wastes requests and long polling has routing and disconnect problems, so WebSocket for both directions; HTTP for everything else." |
| Design | "Stateless API services behind a load balancer, including service discovery; a stateful chat service holding WebSockets; presence servers; push notifications as a third-party integration." |
| Storage | "Relational DB for users and friends; a key-value store like HBase or Cassandra for chat history. Primary key message_id for 1-on-1 and (channel_id, message_id) for groups. A per-channel sequence for IDs, because created_at can tie." |
| Flows | "Chat server gets an ID, goes through the sync queue, stores, then routes to the recipient's chat server or sends a push. Each device keeps cur_max_message_id and syncs. Groups copy messages into each member's inbox." |
| Presence | "Heartbeats with a timeout avoid flicker; pub/sub per friend pair for small groups; lazy fetch for big ones." |
| Wrap-up | "Media in object storage with thumbnails, E2EE with the Signal Protocol, client caching, reconnect with backoff, idempotent retries." |

---

# 11. Interview Questions and Answers

**Q1. Why is it important to clarify the type of chat app first?**
A: 1-on-1, office group chat and large community/gaming chat have very different designs (fanout, storage, latency). Designing the wrong one wastes the interview.

**Q2. What are the chat service's core functions?**
A: Receive messages from clients, find the recipients and relay messages to them, and hold messages for offline recipients until they come online.

**Q3. Compare polling, long polling and WebSocket.**
A: Polling asks repeatedly and mostly gets "no" (84% empty responses at a 1 s interval in our test). Long polling holds each request until there's data, which is faster, but every message costs a new request, the receiver may be connected to a different server, and disconnects are invisible. WebSocket is one persistent, bidirectional connection: lowest latency and no per-message requests.

**Q4. How does a WebSocket connection start?**
A: The client sends an HTTP request with an `Upgrade: websocket` header; the server answers `101 Switching Protocols`, and the same TCP connection becomes a persistent bidirectional channel on port 80/443.

**Q5. Should everything use WebSocket?**
A: No. Real-time messaging uses WebSocket; login, sign-up, profile and other request/response features use ordinary HTTP.

**Q6. Why is the chat service stateful, and what does that imply?**
A: Each client holds a persistent connection to a particular chat server, so the server holds per-connection state. Load balancing happens at connection time (service discovery), and a server failure forces its clients to reconnect elsewhere.

**Q7. Could one server hold all connections?**
A: In theory: 1M connections × ~10 KB is ~10 GB (we measured 18.4 KB per connection in Python). But a single server is a single point of failure, so it's only a starting point.

**Q8. What does service discovery do?**
A: It picks the best chat server for a client (location, capacity) from the registered, live servers, e.g. with ZooKeeper, and returns it at login. It must make the pick atomically: our racy version put 443 of 1,000 simultaneous logins on one of four servers.

**Q9. Relational database or key-value store for chat history?**
A: Key-value store: the volume is enormous and grows forever, recent data is hot, it scales horizontally with low latency, and relational indexes handle the long tail poorly. Messenger used HBase, and Discord used Cassandra, later ScyllaDB.

**Q10. Describe the message tables.**
A: 1-on-1: `message(message_id PK, message_from, message_to, content, created_at)`. Group: `group_message(channel_id, message_id, user_id, content, created_at)` with primary key `(channel_id, message_id)` and `channel_id` as the partition key.

**Q11. Why not order messages by `created_at`?**
A: Two messages can share a timestamp; in our concurrent group test, 55 of 200 did. The message ID provides an unambiguous order.

**Q12. How do you generate message IDs?**
A: They must be unique and time-sortable. Options: `auto_increment` (not available in most NoSQL stores), a global generator like Snowflake, or a local per-channel sequence. The local sequence is simpler and enough, because order only matters within a channel.

**Q13. Walk through the 1-on-1 flow.**
A: A sends to chat server 1, which gets an ID, puts the message on the sync queue, and stores it in the KV store. If B is online, the message is routed to chat server 2, which pushes it over B's WebSocket; if B is offline, a push notification is sent.

**Q14. How does chat server 1 know where User B is connected?**
A: A routing map (user → chat server(s)) maintained on connect and disconnect, plus a way to forward, such as pub/sub per chat server or a direct RPC.

**Q15. How do multiple devices stay in sync?**
A: Each device keeps its own `cur_max_message_id`; on reconnect it fetches messages for the user with a larger ID from the store. The cursor must be the highest contiguous ID, because live messages can arrive out of order (183 did in our test).

**Q16. How does small group chat work?**
A: The message is copied into each member's message sync queue (inbox), so clients only read their own inbox. It's cheap for small groups (100 here, 500 in WeChat), but not for huge channels.

**Q17. How would you handle groups with 100,000 members?**
A: Don't copy per member. Store the message once per channel and let clients read the channel with a per-channel cursor; send notifications selectively and fetch presence lazily.

**Q18. How do you avoid duplicate messages when a client retries a send?**
A: The client attaches a unique `client_msg_id`; the server remembers it and returns the original `message_id` for a retry. Clients also drop messages they've already seen (by inbox ID).

**Q19. How does online presence work?**
A: On login, status is online with `last_active_at`; on logout, offline. For disconnections, clients send heartbeats, and the presence server marks a user offline after x seconds without one. Status changes fan out via pub/sub channels per friend pair.

**Q20. Why heartbeats instead of connect/disconnect events?**
A: Mobile connections drop briefly all the time, so connect/disconnect events make the indicator flicker. In our test, 5 short drops produced 10 status changes with the naive approach and 0 with heartbeats. The cost: a real disconnect shows a few seconds late.

**Q21. Why is presence fanout expensive at scale, and what do you do?**
A: Each change goes to every friend or group member: a 100,000-member group means 100,000 events, and our rough estimate was ~580,000 events per second overall. Fetch presence lazily when a user opens a group, limit subscriptions to what's on screen, and batch updates.

**Q22. What happens when a chat server crashes?**
A: Its clients detect the closed connection, re-login with backoff and jitter, get a new server from service discovery, and sync from their cursor. In our test, killing a server lost 0 of 40 messages.

**Q23. How would you add photos and videos?**
A: Upload media to object storage (often directly from the client with a signed URL), generate thumbnails and compressed versions, serve them via a CDN, and send only the URL and metadata in the chat message.

**Q24. What changes with end-to-end encryption?**
A: Devices encrypt and decrypt (WhatsApp and Messenger use the Signal Protocol); servers store and forward ciphertext only. Multi-device history needs encrypted key and backup schemes (Messenger's Labyrinth), and server-side search or moderation must move to clients or metadata.

**Q25. What about message ordering across two senders in the same group?**
A: The per-channel sequence gives one total order per channel. Delivery can arrive out of order (all 100 members in our test saw a different arrival order than ID order), so clients sort by `message_id` before display.

---

# 12. Cheat Sheet

```mermaid
flowchart LR
    LOGIN["login (http)"] --> SDISC["service discovery<br/>atomic least-loaded pick"]
    SDISC --> WS["WebSocket to chat server"]
    WS --> SEND["send: ID per channel,<br/>store, inbox copies"]
    SEND --> ROUTE{"recipient online?"}
    ROUTE -->|"yes"| PUSHWS["route to their chat server(s)"]
    ROUTE -->|"no"| PN["push notification"]
    WS --> SYNC["reconnect: sync(cur_max)"]
    WS --> HB["heartbeats → presence"]
```

## Key numbers

| Item | Value |
| --- | --- |
| Scale | 50M DAU, groups ≤ 100, text < 100K characters, history forever |
| Messages (assumed 40/user/day) | 2B/day ≈ 23K/s, ≈ 73 TB/year |
| Connection memory | ~10 KB (book) / 18.4 KB measured → 10–18 GB per 1M connections |
| Presence heartbeat | every 5 s, offline after x = 30 s (book example) |
| WeChat group limit | 500 |

## Decisions

| Decision | Choice |
| --- | --- |
| Real-time protocol | WebSocket, both directions; HTTP for the rest |
| History store | Key-value / wide-column (HBase, Cassandra, ScyllaDB) |
| Keys | 1-on-1: message_id; group: (channel_id, message_id) |
| Message ID | Per-channel local sequence (or Snowflake) |
| Multi-device | Per-device cursor, contiguous |
| Groups | Copy into each member's inbox (small groups only) |
| Presence | Heartbeat + timeout; pub/sub per friend pair; lazy for big groups |

## Checklist

- [ ] Clarify the type of chat, platforms, scale, group size, features, size limit, E2EE, retention
- [ ] Polling vs long polling vs WebSocket
- [ ] Stateless / stateful / third-party; why not one server
- [ ] Relational vs KV storage; message tables; message ID requirements and options
- [ ] Service discovery (ZooKeeper)
- [ ] 1-on-1 flow, multi-device sync, small group flow
- [ ] Presence: login, logout, heartbeat, fanout
- [ ] Wrap-up: media, E2EE, client cache, edge cache, failures, resends

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 12
- Eugene Letuchy, "Erlang at Facebook" (Facebook Chat)
- Discord Engineering, "How Discord Stores Billions of Messages" (2017) and "How Discord Stores Trillions of Messages" (2023)
- Facebook Engineering, "The Underlying Technology of Messages" (HBase)
- Apache ZooKeeper documentation
- RFC 6455, "The WebSocket Protocol"
- Meta, "Launching Default End-to-End Encryption on Messenger" (2023) and the Labyrinth whitepaper
- Slack Engineering, "Flannel: An Application-Level Edge Cache to Make Slack Scale"

# Scale from Zero to Millions of Users

### A diagram-first guide to Chapter 1 of *System Design Interview*: theory, diagrams, examples and interview questions

> **What this covers:** the full journey of Chapter 1, from one server to an architecture that serves millions of users. Each stage explains **what problem appears**, **which technique solves it**, **how it works** (with diagrams), **what it costs**, and **how interviewers ask about it**.
>
> **How to read it:** follow the stages in order. Every stage ends with a "where we are now" architecture diagram, so you can watch the system grow. The last parts contain a complete question bank, a mock interview walkthrough and a one-page cheat sheet.

---

## Table of contents

| # | Stage | Problem it solves |
| --- | --- | --- |
| 0 | The journey at a glance | — |
| 1 | Single server setup | Getting started |
| 2 | Separating the database | Web and data compete for one machine |
| 3 | Vertical vs horizontal scaling | One machine has limits |
| 4 | Load balancer | Web tier failover and capacity |
| 5 | Database replication | Data tier failover and read capacity |
| 6 | Cache | Slow, repeated database reads |
| 7 | Content delivery network (CDN) | Slow static content for distant users |
| 8 | Stateless web tier | Servers can't be added or removed freely |
| 9 | Multiple data centers | Regional outages and global latency |
| 10 | Message queue | Tight coupling and slow synchronous work |
| 11 | Logging, metrics, automation | Running a large system blind |
| 12 | Database scaling and sharding | Database too big or too busy |
| 13 | Millions of users and beyond | Putting it all together |
| 14 | Interview question bank | Practice |
| 15 | Mock interview walkthrough | Practice |
| 16 | Cheat sheet | Revision |

---

# 0. The Journey at a Glance

The chapter's core idea: **you don't design for millions of users on day one**. You start simple, find the next bottleneck, fix it with a well-known technique, and repeat.

```mermaid
flowchart LR
    S1["1 Single server"] --> S2["2 Web + DB split"]
    S2 --> S3["3 Load balancer"]
    S3 --> S4["4 DB replication"]
    S4 --> S5["5 Cache"]
    S5 --> S6["6 CDN"]
    S6 --> S7["7 Stateless web tier"]
    S7 --> S8["8 Multiple data centers"]
    S8 --> S9["9 Message queue"]
    S9 --> S10["10 Logging, metrics, automation"]
    S10 --> S11["11 Database sharding"]
    S11 --> S12["12 Millions of users"]
```

### The bottleneck-driven mindset

```mermaid
flowchart TD
    A["Start with the simplest design"] --> B["Measure: what breaks first<br/>as traffic grows?"]
    B --> C{"Which tier is<br/>the bottleneck?"}
    C -->|"web servers overloaded<br/>or single point of failure"| D["Load balancer +<br/>more web servers"]
    C -->|"database reads too slow"| E["Replicas + cache"]
    C -->|"static files slow far away"| F["CDN"]
    C -->|"database writes / size too big"| G["Sharding"]
    C -->|"slow tasks block requests"| H["Message queue"]
    D --> B
    E --> B
    F --> B
    G --> B
    H --> B
```

### Approximate growth stages (illustrative)

| Users (rough) | Typical architecture | Main new technique |
| --- | --- | --- |
| 1 – 1,000 | Single server | — |
| 1K – 10K | Separate DB server | Tier separation |
| 10K – 100K | Load balancer, several web servers, DB replicas | Horizontal scaling, replication |
| 100K – 1M | Cache, CDN, stateless web tier, autoscaling | Caching, statelessness |
| 1M – 10M | Multiple data centers, message queues, monitoring | Geo-routing, async processing |
| 10M+ | Sharded databases, services split by function | Sharding, decomposition |

> These numbers depend heavily on the application. They show the **order** in which techniques usually become necessary, not hard thresholds.

---

# 1. Single Server Setup

## 1.1 The setup

Everything runs on **one machine**: the web application, the database and the cache.

```mermaid
flowchart LR
    subgraph users["Users"]
        WB["Web browser"]
        MA["Mobile app"]
    end
    DNS["DNS<br/>(third-party service)"]
    subgraph server["One server"]
        APP["Web application"]
        DB[("Database")]
        CACHE["Cache"]
        APP --- DB
        APP --- CACHE
    end
    WB -->|"api.mysite.com?"| DNS
    MA -->|"api.mysite.com?"| DNS
    DNS -->|"15.125.23.214"| WB
    DNS -->|"15.125.23.214"| MA
    WB -->|"HTTP"| APP
    MA -->|"HTTP"| APP
```

| Pros | Cons |
| --- | --- |
| Simplest possible setup | Single point of failure: if the server dies, everything is down |
| Cheap | Limited by one machine's CPU, RAM and disk |
| Easy to develop and debug | Web traffic and database compete for resources |
| Good for prototypes and MVPs | Can't scale parts independently |

## 1.2 Request flow

```mermaid
sequenceDiagram
    autonumber
    participant U as User (browser / app)
    participant D as DNS
    participant W as Web server (15.125.23.214)
    U->>D: Where is api.mysite.com?
    D-->>U: 15.125.23.214
    U->>W: HTTP GET /users/12
    W->>W: run business logic, query database
    W-->>U: HTML page or JSON response
```

1. The user types a **domain name**. DNS is usually a paid third-party service (Route 53, Cloudflare, etc.), not hosted on our server.
2. DNS returns the server's **IP address**.
3. The client sends **HTTP requests** directly to that IP.
4. The server returns **HTML** (for browsers) or **JSON** (for APIs and mobile apps).

## 1.3 How DNS resolution works (deeper)

```mermaid
sequenceDiagram
    participant B as Browser / OS cache
    participant R as Recursive resolver (ISP / 8.8.8.8)
    participant Root as Root server
    participant TLD as .com TLD server
    participant Auth as Authoritative DNS for mysite.com
    B->>B: check local cache
    B->>R: api.mysite.com?
    R->>Root: api.mysite.com?
    Root-->>R: ask the .com servers
    R->>TLD: api.mysite.com?
    TLD-->>R: ask ns1.mysite-dns.com
    R->>Auth: api.mysite.com?
    Auth-->>R: A 15.125.23.214, TTL 300
    R-->>B: 15.125.23.214 (cached for TTL)
```

```bash
$ dig api.mysite.com +short
15.125.23.214
```

| DNS concept | Meaning | Why it matters for scaling |
| --- | --- | --- |
| A record | Domain → IPv4 address | Points users to the server or load balancer |
| TTL | How long resolvers cache the answer | Low TTL = faster failover, more DNS queries |
| CNAME | Alias to another name | Point `www` to a load balancer or CDN hostname |
| GeoDNS | Different answers by user location | Route users to the nearest data center (Stage 9) |

## 1.4 Traffic sources

```mermaid
flowchart TB
    subgraph web["Web application"]
        SS["Server-side code<br/>Java, Python, Go...<br/>business logic, storage"]
        CS["Client-side code<br/>HTML, CSS, JavaScript<br/>presentation"]
    end
    subgraph mobile["Mobile application"]
        MOB["iOS / Android app"] -->|"HTTP + JSON"| API["Web server API"]
    end
```

**Web applications** combine server-side languages (business logic, storage) and client-side languages (presentation in the browser).

**Mobile applications** talk to the server over HTTP, usually exchanging **JSON** because it's simple and lightweight.

### Example: a JSON API

```http
GET /users/12 HTTP/1.1
Host: api.mysite.com
Accept: application/json
```

```json
{
  "id": 12,
  "firstName": "John",
  "lastName": "Smith",
  "address": {
    "streetAddress": "21 2nd Street",
    "city": "New York",
    "state": "NY",
    "postalCode": "10021"
  },
  "phoneNumbers": ["212 555-1234", "646 555-4567"]
}
```

```java
// Spring Boot endpoint serving the same response
@RestController
@RequestMapping("/users")
class UserController {
    private final UserRepository users;
    UserController(UserRepository users) { this.users = users; }

    @GetMapping("/{id}")
    UserDto get(@PathVariable long id) {
        return users.findById(id).map(UserDto::from)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
    }
}
```

### Key takeaways

- Everything starts on one server: simple, cheap and a single point of failure.
- DNS translates names to IPs; HTTP carries requests; JSON is the common API format.
- Web and mobile clients both hit the same server.

---

# 2. Separating the Database

## 2.1 Why split?

As users grow, the web application (CPU-heavy request handling) and the database (memory and disk-heavy) fight for the same resources. Separating them lets each tier **scale independently**.

```mermaid
flowchart LR
    U["Users"] --> DNS["DNS"]
    U -->|"HTTP"| WEB["Web tier<br/>web server"]
    WEB -->|"read / write / update"| DB[("Data tier<br/>database server")]
    DB -->|"return data"| WEB
```

| Before | After |
| --- | --- |
| One machine does everything | Web server and DB server are separate |
| Upgrading DB means upgrading everything | Each tier sized for its workload |
| Restart takes everything down | DB maintenance doesn't need web redeploy |

## 2.2 Which database to use?

```mermaid
flowchart TB
    DB["Databases"] --> SQL["Relational (RDBMS / SQL)"]
    DB --> NOSQL["Non-relational (NoSQL)"]
    SQL --> S1["MySQL"]
    SQL --> S2["PostgreSQL"]
    SQL --> S3["Oracle"]
    NOSQL --> KV["Key-value<br/>Redis, DynamoDB"]
    NOSQL --> DOC["Document<br/>MongoDB, CouchDB"]
    NOSQL --> COL["Column-family / wide-column<br/>Cassandra, HBase"]
    NOSQL --> GR["Graph<br/>Neo4j"]
```

### Relational databases

Data lives in **tables with rows and columns**, related by keys, queried with **SQL**, and combined with **joins**.

```sql
CREATE TABLE users (
    id          BIGINT PRIMARY KEY,
    first_name  VARCHAR(100),
    last_name   VARCHAR(100),
    city        VARCHAR(100)
);

CREATE TABLE orders (
    id       BIGINT PRIMARY KEY,
    user_id  BIGINT REFERENCES users(id),
    total    NUMERIC(10, 2)
);

-- Join across tables: a key strength of SQL databases
SELECT u.first_name, SUM(o.total) AS spent
FROM users u JOIN orders o ON o.user_id = u.id
GROUP BY u.first_name;
```

### Non-relational (NoSQL) databases

| Category | Data model | Example store | Good for |
| --- | --- | --- | --- |
| Key-value | `key → value` | Redis, DynamoDB | Sessions, caches, simple lookups |
| Document | JSON-like documents | MongoDB, CouchDB | Flexible, nested data |
| Column-family | Rows with dynamic columns, partitioned | Cassandra, HBase | Huge write volumes, time series |
| Graph | Nodes and edges | Neo4j | Relationships: social graphs, recommendations |

```json
// Document store: the user and their phones in one document, no join needed
{ "_id": 12, "name": "John Smith", "city": "New York", "phones": ["212 555-1234", "646 555-4567"] }
```

Joins are generally **not supported** (or limited) in NoSQL stores; data is often duplicated (denormalized) instead.

## 2.3 Decision guide

```mermaid
flowchart TD
    Q0["Choosing a database"] --> Q1{"Is your data relational,<br/>with joins and transactions?"}
    Q1 -->|yes| SQL["Start with a relational DB<br/>(MySQL, PostgreSQL)"]
    Q1 -->|no / unsure| Q2{"Need super-low latency?"}
    Q2 -->|yes| NOSQL["Consider NoSQL"]
    Q2 -->|no| Q3{"Unstructured data or<br/>no relationships?"}
    Q3 -->|yes| NOSQL
    Q3 -->|no| Q4{"Only serialize/deserialize<br/>data (JSON, XML, YAML)?"}
    Q4 -->|yes| NOSQL
    Q4 -->|no| Q5{"Massive amounts of data?"}
    Q5 -->|yes| NOSQL
    Q5 -->|no| SQL
```

| | Relational | NoSQL |
| --- | --- | --- |
| Schema | Fixed, enforced | Flexible |
| Joins | Yes | Usually no |
| Transactions | Strong ACID | Varies (often limited) |
| Scaling | Mostly vertical, sharding is manual work | Often built for horizontal scaling |
| Maturity | 40+ years, huge ecosystem | Younger, specialized |
| Default choice | **Yes, for most apps** | When a specific need justifies it |

### Key takeaways

- Splitting web and data tiers lets each scale on its own.
- Relational databases are the safe default: mature, with joins and transactions.
- Pick NoSQL for very low latency, unstructured data, pure serialization or massive scale.

---

# 3. Vertical Scaling vs. Horizontal Scaling

```mermaid
flowchart LR
    subgraph vertical["Vertical scaling (scale up)"]
        V1["Server<br/>4 CPU, 16 GB"] -->|"upgrade"| V2["Bigger server<br/>64 CPU, 512 GB"]
    end
    subgraph horizontal["Horizontal scaling (scale out)"]
        H1["Server"] -->|"add more"| H2["Server"]
        H2 --> H3["Server"]
        H3 --> H4["Server"]
    end
```

| | Vertical (scale up) | Horizontal (scale out) |
| --- | --- | --- |
| How | Add CPU, RAM, disk to one machine | Add more machines |
| Simplicity | Very simple, no code changes | Needs load balancing, stateless design |
| Upper limit | **Hard limit**: biggest machine available | Practically unlimited |
| Failover / redundancy | **None**: one machine down = site down | Other machines keep serving |
| Cost curve | Gets very expensive at the high end | Commodity machines, linear cost |
| Downtime to scale | Often requires restart | Add machines live |
| Best for | Low traffic, early stage, databases (initially) | Large-scale applications |

```mermaid
flowchart LR
    subgraph cost["Cost vs capacity (conceptual)"]
        A["Small server: cheap"] --> B["Medium: moderate"] --> C["Huge server:<br/>price rises much faster<br/>than capacity"]
    end
```

**The problem with the current design:** users connect **directly** to one web server.

```mermaid
flowchart LR
    U["Users"] -->|"direct connection"| W["Single web server"]
    W -.-x|"server offline"| X["Site unreachable"]
    U2["Traffic spike"] -->|"too many requests"| W
    W -.->|"overloaded"| SLOW["Slow responses,<br/>connection failures"]
```

Both problems (no failover, no capacity growth) are solved by a **load balancer**.

### Key takeaways

- Vertical scaling is simple but has a hard ceiling and no redundancy.
- Horizontal scaling adds machines and is preferred for large systems.
- Direct client-to-server connections leave the site fragile.

---

# 4. Load Balancer

## 4.1 What it does

A **load balancer** distributes incoming traffic evenly across a pool (load-balanced set) of web servers.

```mermaid
flowchart TB
    U["Users"] --> DNS["DNS"]
    DNS -->|"public IP of load balancer<br/>88.88.88.1"| U
    U -->|"HTTPS"| LB["Load balancer<br/>public IP 88.88.88.1"]
    LB -->|"private IP 10.0.0.1"| S1["Web server 1"]
    LB -->|"private IP 10.0.0.2"| S2["Web server 2"]
```

| Detail | Why |
| --- | --- |
| Users connect to the load balancer's **public IP** | One stable entry point |
| Web servers have only **private IPs** | Not reachable from the internet: better security |
| Load balancer ↔ servers over private network | Fast, secure internal traffic |

## 4.2 Failover and capacity

```mermaid
sequenceDiagram
    participant U as Users
    participant LB as Load balancer
    participant S1 as Server 1
    participant S2 as Server 2
    participant S3 as Server 3 (new)
    U->>LB: requests
    LB->>S1: half the traffic
    LB->>S2: half the traffic
    Note over S1: Server 1 crashes
    LB->>S1: health check
    S1--xLB: no response
    LB->>S2: 100% of traffic (site stays up)
    Note over LB,S3: ops/autoscaler adds a healthy server
    LB->>S3: health check OK, start sending traffic
```

| Scenario | What the load balancer does |
| --- | --- |
| Server 1 goes offline | Health checks fail, all traffic goes to remaining servers |
| Traffic grows | Add servers to the pool, the load balancer starts using them automatically |
| Server removed for deploy | Drain connections, then remove |

## 4.3 Load-balancing algorithms

```mermaid
flowchart TB
    LB["Load balancer"] --> RR["Round robin<br/>1, 2, 3, 1, 2, 3..."]
    LB --> WRR["Weighted round robin<br/>bigger servers get more"]
    LB --> LC["Least connections<br/>server with fewest active connections"]
    LB --> LRT["Least response time"]
    LB --> IPH["IP hash<br/>same client IP → same server"]
    LB --> RND["Random / power of two choices"]
```

| Algorithm | How | Best when |
| --- | --- | --- |
| Round robin | Rotate through servers | Identical servers, similar requests |
| Weighted round robin | Rotate proportional to weights | Servers of different sizes |
| Least connections | Pick server with fewest open connections | Long or uneven requests |
| Least response time | Pick fastest-responding server | Latency-sensitive |
| IP hash | Hash client IP to a server | Simple stickiness (but see Stage 8) |
| Power of two choices | Pick 2 at random, send to less loaded | Large pools, low overhead |

## 4.4 Layer 4 vs Layer 7 load balancing

```mermaid
flowchart LR
    subgraph l4["Layer 4 (transport)"]
        C1["Client"] -->|"TCP/UDP packets"| L4["L4 LB<br/>sees IP + port only"] --> B1["Server"]
    end
    subgraph l7["Layer 7 (application)"]
        C2["Client"] -->|"HTTP"| L7["L7 LB<br/>sees URL, headers, cookies"]
        L7 -->|"/api/*"| API["API servers"]
        L7 -->|"/images/*"| IMG["Image servers"]
    end
```

| | Layer 4 | Layer 7 |
| --- | --- | --- |
| Sees | IP addresses, ports | HTTP method, path, headers, cookies |
| Routing | By connection | By content (path-based, host-based) |
| TLS termination | Usually passes through | Terminates TLS, inspects requests |
| Speed | Very fast | Slightly more overhead |
| Examples | AWS NLB, LVS | AWS ALB, NGINX, HAProxy, Envoy |

## 4.5 Health checks

```mermaid
flowchart LR
    LB["Load balancer"] -->|"GET /health every 5 s"| S1["Server 1: 200 OK ✓"]
    LB -->|"GET /health every 5 s"| S2["Server 2: timeout ✗"]
    LB -->|"traffic"| S1
    LB -.->|"removed from pool<br/>after 3 failures"| S2
```

```java
// Spring Boot Actuator exposes a health endpoint automatically:
// GET /actuator/health  →  {"status":"UP"}
// Custom check, e.g. for a downstream dependency:
@Component
class StorageHealthIndicator implements HealthIndicator {
    @Override
    public Health health() {
        return storageReachable() ? Health.up().build() : Health.down().withDetail("storage", "unreachable").build();
    }
}
```

### Example: NGINX as a load balancer

```nginx
upstream web_servers {
    least_conn;                                   # algorithm
    server 10.0.0.1:8080 max_fails=3 fail_timeout=30s;
    server 10.0.0.2:8080 max_fails=3 fail_timeout=30s;
    server 10.0.0.3:8080 weight=2;                # bigger machine gets more traffic
}

server {
    listen 443 ssl;
    server_name api.mysite.com;
    ssl_certificate     /etc/ssl/mysite.crt;
    ssl_certificate_key /etc/ssl/mysite.key;

    location / {
        proxy_pass http://web_servers;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 4.6 Isn't the load balancer a single point of failure?

Yes, unless it's redundant too.

```mermaid
flowchart TB
    U["Users"] --> VIP["Virtual / floating IP<br/>or DNS with several IPs"]
    VIP --> LB1["Load balancer 1<br/>(active)"]
    VIP -.->|"takes over on failure"| LB2["Load balancer 2<br/>(standby)"]
    LB1 --> S1["Server 1"]
    LB1 --> S2["Server 2"]
    LB2 -.-> S1
    LB2 -.-> S2
    LB1 <-.->|"heartbeat"| LB2
```

Managed cloud load balancers (AWS ELB, GCP Cloud Load Balancing, Azure Load Balancer) are redundant across zones by design.

### Where we are now

```mermaid
flowchart TB
    U["Users"] --> DNS["DNS"]
    U --> LB["Load balancer"]
    LB --> S1["Web server 1"]
    LB --> S2["Web server 2"]
    S1 --> DB[("Database<br/>still only one!")]
    S2 --> DB
```

The web tier now has failover and can grow. **The data tier still has one database:** no failover, no redundancy. Next: replication.

### Key takeaways

- A load balancer spreads traffic and removes unhealthy servers using health checks.
- Public IP on the load balancer, private IPs on servers.
- Choose an algorithm (round robin, least connections...) and make the load balancer itself redundant.

---

# 5. Database Replication

## 5.1 Primary and replicas

Database replication keeps **copies** of the data on several servers. The book uses the classic **master/slave** terms; modern docs usually say **primary/replica** (or leader/follower). This guide uses primary/replica.

```mermaid
flowchart TB
    WEB["Web servers"] -->|"writes: INSERT, UPDATE, DELETE"| P[("Primary (master)")]
    WEB -->|"reads: SELECT"| R1[("Replica 1")]
    WEB -->|"reads"| R2[("Replica 2")]
    WEB -->|"reads"| R3[("Replica 3")]
    P -->|"replicate changes"| R1
    P -->|"replicate changes"| R2
    P -->|"replicate changes"| R3
```

| Role | Handles | Count |
| --- | --- | --- |
| Primary | All **writes** (and can serve reads) | Usually 1 |
| Replica | **Reads only**, receives copies from primary | Several (most apps read far more than they write) |

## 5.2 Advantages

```mermaid
flowchart LR
    REP["Database replication"] --> PERF["Better performance<br/>reads spread over replicas,<br/>processed in parallel"]
    REP --> REL["Reliability<br/>data survives a destroyed server<br/>(fire, flood, earthquake)"]
    REP --> HA["High availability<br/>site keeps working<br/>if one DB goes offline"]
```

## 5.3 How replication works

```mermaid
sequenceDiagram
    participant App as Web server
    participant P as Primary
    participant Log as Replication log (binlog / WAL)
    participant R as Replica
    App->>P: UPDATE users SET city = 'Boston' WHERE id = 12
    P->>P: apply change
    P->>Log: append change record
    P-->>App: OK (committed)
    R->>Log: fetch new records
    Log-->>R: change record
    R->>R: apply change (now has Boston)
    App->>R: SELECT city FROM users WHERE id = 12
    R-->>App: Boston
```

### Synchronous vs asynchronous replication

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Primary
    participant R as Replica
    Note over C,R: Synchronous: commit waits for the replica
    C->>P: write
    P->>R: replicate
    R-->>P: acknowledged
    P-->>C: OK
    Note over C,R: Asynchronous: commit returns immediately
    C->>P: write
    P-->>C: OK
    P->>R: replicate (shortly after)
```

| | Synchronous | Asynchronous |
| --- | --- | --- |
| Write latency | Higher | Lower |
| Data loss if primary dies | None for committed writes | Recent writes may be lost |
| Replica freshness | Up to date | May lag behind (**replication lag**) |
| Common default | Rare (or "semi-sync" with one replica) | Most setups |

### Replication lag pitfall

```mermaid
sequenceDiagram
    participant U as User
    participant P as Primary
    participant R as Replica (lagging 2 s)
    U->>P: change profile name to "Jo"
    P-->>U: saved
    U->>R: reload profile page
    R-->>U: still shows old name
    Note over U: "My change was lost!"
```

**Fixes:** read your own recent writes from the primary, route a user's reads to the primary for a few seconds after they write, or wait until the replica has caught up.

## 5.4 Failure handling

```mermaid
flowchart TD
    F{"Which database failed?"} -->|"a replica"| R1{"Other replicas available?"}
    R1 -->|yes| R2["Send reads to the healthy replicas<br/>replace the failed one"]
    R1 -->|"no (it was the only one)"| R3["Send reads to the primary temporarily<br/>add a new replica"]
    F -->|"the primary"| P1["Promote a replica to primary"]
    P1 --> P2["Point all writes to the new primary"]
    P2 --> P3["Add a new replica to replace the old one"]
    P3 --> P4["Caveat: the promoted replica may be missing<br/>the latest writes: run data recovery"]
```

```mermaid
sequenceDiagram
    participant App as Web servers
    participant P as Primary
    participant R1 as Replica 1
    participant R2 as Replica 2
    App->>P: writes
    Note over P: primary crashes
    App->>P: write
    P--xApp: no response
    Note over R1: failover: promote Replica 1
    App->>R1: writes now go here (new primary)
    R1->>R2: replicate to remaining replica
    Note over App,R2: provision a fresh replica to restore capacity
```

In production, promotion is tricky: with asynchronous replication, the promoted replica may lack the last few writes, which need **data recovery scripts**. More complex setups (**multi-primary**, **circular replication**) exist but add conflict-resolution complexity.

### Example: read/write splitting in Spring

```java
// Route read-only transactions to a replica, everything else to the primary
public class ReadWriteRoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        return TransactionSynchronizationManager.isCurrentTransactionReadOnly() ? "replica" : "primary";
    }
}

@Service
class UserService {
    @Transactional(readOnly = true)            // → replica
    public UserDto getUser(long id) { /* ... */ return null; }

    @Transactional                             // → primary
    public void updateCity(long id, String city) { /* ... */ }
}
```

### Where we are now

```mermaid
flowchart TB
    U["Users"] -->|"1 get LB IP"| DNS["DNS"]
    U -->|"2 connect"| LB["Load balancer"]
    LB -->|"3"| S1["Web server 1"]
    LB -->|"3"| S2["Web server 2"]
    S1 -->|"5 writes"| P[("Primary DB")]
    S2 -->|"5 writes"| P
    S1 -->|"4 reads"| R[("Replica DBs")]
    S2 -->|"4 reads"| R
    P -->|"replication"| R
```

1. The user gets the load balancer's IP from DNS.
2. The user connects to the load balancer.
3. The request goes to server 1 or server 2.
4. Reads go to a replica.
5. Writes, updates and deletes go to the primary.

Both tiers now have redundancy. Next: make it **faster** with a cache and a CDN.

### Key takeaways

- The primary takes writes; replicas copy its data and serve reads.
- Replication improves read performance, reliability and availability.
- Failover promotes a replica; asynchronous replication can lose recent writes and causes replication lag.

---

# 6. Cache

## 6.1 What is a cache?

A **cache** is temporary storage, usually **in memory**, that keeps the results of expensive operations or frequently accessed data so later requests are served much faster.

```mermaid
flowchart LR
    subgraph speed["Typical access times (orders of magnitude)"]
        M["Memory (cache)<br/>~100 ns local,<br/>~0.5 ms over network"] --- SSD["SSD read<br/>~0.1 ms"] --- DBQ["Database query<br/>~1–100 ms"]
    end
```

Every page load may run several database queries. Repeating the same queries over and over wastes database capacity. A cache absorbs those repeated reads.

## 6.2 The cache tier

```mermaid
flowchart LR
    WEB["Web server"] -->|"1 check cache"| C["Cache tier<br/>Redis / Memcached"]
    C -->|"2a hit: return data"| WEB
    WEB -->|"2b miss: query DB"| DB[("Database")]
    DB -->|"3 data"| WEB
    WEB -->|"4 store in cache"| C
```

| Benefit of a separate cache tier | Why |
| --- | --- |
| Better performance | Memory is far faster than disk-based databases |
| Reduced database load | Fewer repeated queries |
| Independent scaling | Add cache nodes without touching the DB |

## 6.3 Read flow (the book's "read-through" strategy)

```mermaid
sequenceDiagram
    participant C as Client
    participant W as Web server
    participant Ca as Cache
    participant D as Database
    C->>W: GET /products/42
    W->>Ca: get("product:42")
    alt cache hit
        Ca-->>W: product data
    else cache miss
        Ca-->>W: null
        W->>D: SELECT * FROM products WHERE id = 42
        D-->>W: product row
        W->>Ca: set("product:42", data, TTL 3600 s)
    end
    W-->>C: product JSON
```

> **Terminology note:** the book calls this flow "read-through". Many engineers call it **cache-aside** (or lazy loading) because the **application** checks the cache and loads from the database. In strict "read-through", the **cache library itself** loads missing data. Interviewers accept either if you explain the flow.

### Cache API example (Memcached-style)

```text
SECONDS = 1
cache.set('myKey', 'hi there', 3600 * SECONDS)   # store for one hour
cache.get('myKey')                               # → 'hi there'
```

### Java example: Spring Cache with Redis

```java
@Service
public class ProductService {
    private final ProductRepository repo;
    public ProductService(ProductRepository repo) { this.repo = repo; }

    @Cacheable(cacheNames = "products", key = "#id")          // check cache first, load on miss
    public ProductDto get(long id) {
        return repo.findById(id).map(ProductDto::from).orElseThrow();
    }

    @CacheEvict(cacheNames = "products", key = "#id")         // remove stale entry on update
    @Transactional
    public void updatePrice(long id, BigDecimal price) {
        repo.findById(id).orElseThrow().setPrice(price);
    }
}
```

```yaml
spring:
  cache:
    type: redis
    redis:
      time-to-live: 1h        # expiration policy
  data:
    redis:
      host: cache.internal
      port: 6379
```

## 6.4 Caching strategies overview

```mermaid
flowchart TB
    subgraph aside["Cache-aside (lazy loading)"]
        A1["App"] -->|"get"| A2["Cache"]
        A1 -->|"on miss: read DB, then set cache"| A3[("DB")]
    end
    subgraph wt["Write-through"]
        B1["App"] -->|"write"| B2["Cache"] -->|"synchronously"| B3[("DB")]
    end
    subgraph wb["Write-behind (write-back)"]
        C1["App"] -->|"write"| C2["Cache"] -.->|"later, in batches"| C3[("DB")]
    end
    subgraph wa["Write-around"]
        D1["App"] -->|"write directly"| D3[("DB")]
        D1 -->|"reads via cache"| D2["Cache"]
    end
```

| Strategy | Reads | Writes | Trade-off |
| --- | --- | --- | --- |
| Cache-aside | App loads on miss | App writes DB, deletes cache entry | Simple; first read is slow |
| Read-through | Cache loads on miss | — | Cleaner code; cache needs a loader |
| Write-through | — | Write cache + DB together | Fresh cache; slower writes |
| Write-behind | — | Write cache, DB updated later | Fast writes; risk of data loss |
| Write-around | — | Write DB only | Cache not polluted by rarely-read writes |

## 6.5 Considerations for using a cache

```mermaid
mindmap
  root((Cache considerations))
    When to use
      read often
      change rarely
      not the only copy
    Expiration
      not too short
      not too long
    Consistency
      DB and cache not in one transaction
      multi-region is harder
    Mitigating failures
      avoid single point of failure
      multiple cache servers
      overprovision memory
    Eviction
      LRU
      LFU
      FIFO
```

### 1. Decide when to use a cache

Cache data that is **read frequently but modified infrequently**. Cache memory is **volatile**: a restart loses everything, so the cache must never be the only copy of important data.

| Good to cache | Bad to cache |
| --- | --- |
| Product details, user profiles | Account balances needing exact freshness |
| Home page feed, configuration | Data written far more often than read |
| Results of expensive computations | Data that must survive restarts (only copy) |

### 2. Expiration policy (TTL)

```mermaid
flowchart LR
    SHORT["TTL too short<br/>e.g. 1 s"] -->|"frequent reloads"| DBLOAD["High database load"]
    LONG["TTL too long<br/>e.g. 7 days"] -->|"data rarely refreshed"| STALE["Stale data shown"]
    GOOD["Balanced TTL<br/>based on how fast data changes"] --> OK["Fresh enough + low DB load"]
```

Without any expiration, entries stay in memory forever (until evicted).

### 3. Consistency

The database and the cache are updated by **separate operations**, not one transaction, so they can disagree.

```mermaid
sequenceDiagram
    participant A as Request A (update)
    participant B as Request B (read)
    participant C as Cache
    participant D as Database
    B->>C: get price
    C-->>B: miss
    B->>D: read price = 10
    A->>D: update price = 12
    A->>C: delete cached price
    B->>C: set price = 10 (stale!)
    Note over C,D: cache 10, database 12 until TTL expires
```

Mitigations: short TTLs, delete (not update) cache entries on writes, delete after the database commit, versioned keys. Across multiple regions this becomes much harder (Facebook's paper "Scaling Memcache at Facebook" is the classic reference).

### 4. Mitigating failures: avoid a single point of failure

A **single point of failure (SPOF)** is a component whose failure stops the whole system.

```mermaid
flowchart TB
    subgraph bad["SPOF"]
        W1["Web servers"] --> C1["One cache server"]
    end
    subgraph good["Redundant"]
        W2["Web servers"] --> CA["Cache node A"]
        W2 --> CB["Cache node B"]
        W2 --> CC["Cache node C"]
        CA -.->|"replica"| CA2["Replica A'"]
    end
```

- Use **multiple cache servers across data centers**.
- **Overprovision memory** by some percentage as a buffer for growth.

### 5. Eviction policy

When the cache is full, adding an item evicts an existing one.

```mermaid
flowchart LR
    subgraph lru["LRU: evict least recently used"]
        direction LR
        L1["D (newest use)"] --- L2["A"] --- L3["C"] --- L4["B (oldest use) ← evict"]
    end
```

| Policy | Evicts | Good for |
| --- | --- | --- |
| **LRU** (most popular) | Item not used for the longest time | General workloads |
| LFU | Item used least often | Stable popularity (some items always hot) |
| FIFO | Oldest inserted item | Simple, time-ordered data |
| TTL-based | Expired items first | Time-sensitive data |

```java
// LRU cache in plain Java (interview favorite)
class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    LruCache(int capacity) {
        super(16, 0.75f, true);               // accessOrder = true: get() moves entry to the end
        this.capacity = capacity;
    }
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;             // evict least recently used
    }
}
```

### Key takeaways

- A cache keeps hot data in memory to cut latency and database load.
- Check cache → on miss read DB → store in cache.
- Plan when to cache, TTLs, consistency, redundancy and eviction (LRU most common).

---

# 7. Content Delivery Network (CDN)

## 7.1 What is a CDN?

A **CDN** is a network of geographically distributed servers (edge servers, points of presence) that cache **static content**: images, videos, CSS, JavaScript, fonts.

```mermaid
flowchart TB
    ORIGIN["Origin<br/>web server or object storage (S3)<br/>in US-West"] --> E1["Edge: San Francisco"]
    ORIGIN --> E2["Edge: New York"]
    ORIGIN --> E3["Edge: Frankfurt"]
    ORIGIN --> E4["Edge: Singapore"]
    U1["User in Los Angeles"] --> E1
    U2["User in Boston"] --> E2
    U3["User in Berlin"] --> E3
    U4["User in Jakarta"] --> E4
```

**The closer the edge server, the faster the page loads.** A user in Berlin fetching images from Frankfurt is much faster than fetching them from California.

> Dynamic content caching (caching HTML based on path, query strings, cookies, headers) exists too, but the chapter focuses on static content.

## 7.2 CDN workflow

```mermaid
sequenceDiagram
    autonumber
    participant A as User A
    participant CDN as CDN edge server
    participant O as Origin (web server / S3)
    participant B as User B
    A->>CDN: GET https://mysite.cloudfront.net/image.png
    CDN->>CDN: not in cache (miss)
    CDN->>O: fetch image.png
    O-->>CDN: image.png + Cache-Control max-age=86400 (TTL)
    CDN->>CDN: store until TTL expires
    CDN-->>A: image.png
    B->>CDN: GET same image.png
    CDN-->>B: served from cache (hit), origin not contacted
```

Example CDN URLs:

```text
https://mysite.cloudfront.net/logo.jpg                      (Amazon CloudFront)
https://mysite.akamai.com/image-manager/img/logo.jpg        (Akamai)
```

### Setting the TTL from the origin

```http
HTTP/1.1 200 OK
Content-Type: image/png
Cache-Control: public, max-age=86400
ETag: "a1b2c3"
```

```java
// Spring: long cache headers for fingerprinted static assets
@Configuration
class StaticResourceConfig implements WebMvcConfigurer {
    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        registry.addResourceHandler("/static/**")
                .addResourceLocations("classpath:/static/")
                .setCacheControl(CacheControl.maxAge(Duration.ofDays(365)).cachePublic())
                .resourceChain(true)
                .addResolver(new VersionResourceResolver().addContentVersionStrategy("/**"));  // app-3f2a1c.js
    }
}
```

## 7.3 Considerations

```mermaid
flowchart TB
    CDN["CDN considerations"] --> COST["Cost<br/>pay per data transfer:<br/>don't cache rarely used assets"]
    CDN --> EXP["Cache expiry<br/>not too long (stale),<br/>not too short (origin reloads)"]
    CDN --> FB["CDN fallback<br/>if the CDN fails,<br/>clients fetch from origin"]
    CDN --> INV["Invalidating files<br/>vendor API, or<br/>versioned URLs"]
```

### Invalidation: two approaches

```mermaid
flowchart LR
    subgraph api["1 Invalidate via vendor API"]
        DEV["Deploy"] -->|"invalidate /img/logo.png"| CDNA["CDN purges object"]
    end
    subgraph ver["2 Object versioning"]
        V1["image.png?v=1 (cached)"] --> V2["image.png?v=2 (new URL → new object)"]
    end
```

```bash
# AWS CloudFront invalidation example
aws cloudfront create-invalidation --distribution-id E1ABCDEF --paths "/img/logo.png"
```

```html
<!-- Versioning: change the URL when the file changes -->
<img src="https://cdn.mysite.com/img/logo.png?v=2">
<script src="https://cdn.mysite.com/js/app.3f2a1c.js"></script>
```

Versioning is usually preferred: it's instant, free and avoids stale copies in browser caches too.

### Where we are now

```mermaid
flowchart TB
    U["Users"] --> DNS["DNS"]
    U -->|"static assets: JS, CSS, images"| CDN["CDN"]
    U -->|"dynamic requests"| LB["Load balancer"]
    LB --> S1["Web server 1"]
    LB --> S2["Web server 2"]
    S1 --> CACHE["Cache"]
    S2 --> CACHE
    S1 --> P[("Primary DB")]
    S2 --> P
    S1 --> R[("Replica DBs")]
    S2 --> R
    P --> R
```

1. Static assets come from the CDN, not the web servers.
2. Database load drops thanks to the cache.

### Key takeaways

- A CDN serves static files from edge servers near users.
- On a miss the edge fetches from the origin and caches it for the TTL.
- Watch cost, expiry, fallback and invalidation; prefer versioned URLs.

---

# 8. Stateless Web Tier

## 8.1 The problem: state on web servers

To scale the web tier horizontally, any server must be able to handle any request. That's impossible if servers keep **state** (like login sessions) in their own memory.

| | Stateful server | Stateless server |
| --- | --- | --- |
| Remembers client data between requests | Yes (in its memory) | No |
| Where state lives | On that server | In a shared data store |
| Any server can handle any request | No | Yes |

## 8.2 Stateful architecture

```mermaid
flowchart TB
    UA["User A"] -->|"must always go to"| S1["Server 1<br/>session + profile of A"]
    UB["User B"] -->|"must always go to"| S2["Server 2<br/>session + profile of B"]
    UC["User C"] -->|"must always go to"| S3["Server 3<br/>session + profile of C"]
    UA -.->|"request sent to Server 2"| S2
    S2 -.->|"no session for A: authentication fails"| FAIL["401 / logged out"]
```

Every request from a client must reach the **same** server. Load balancers can do this with **sticky sessions**, but:

| Problem with sticky sessions | Effect |
| --- | --- |
| Extra overhead in the load balancer | More complex routing |
| Adding servers | New servers don't get existing users |
| Removing servers | Users on that server lose their sessions |
| Server failure | Its users are logged out |
| Uneven load | Heavy users pin one server |

## 8.3 Stateless architecture

```mermaid
flowchart TB
    UA["User A"] --> LB["Load balancer"]
    UB["User B"] --> LB
    UC["User C"] --> LB
    LB --> S1["Web server 1"]
    LB --> S2["Web server 2"]
    LB --> S3["Web server 3"]
    S1 -->|"fetch state"| SS[("Shared data store<br/>Redis / NoSQL / RDBMS<br/>sessions, profiles")]
    S2 -->|"fetch state"| SS
    S3 -->|"fetch state"| SS
```

Any server can serve any user, because state lives in a **shared data store** (relational DB, Memcached/Redis, NoSQL). A NoSQL/key-value store is a popular choice because it scales easily. The result is **simpler, more robust and more scalable**.

## 8.4 Autoscaling becomes easy

```mermaid
flowchart LR
    MET["Metrics: CPU 85%,<br/>requests/s up"] --> AS["Autoscaler"]
    AS -->|"add servers"| POOL["Web server pool<br/>4 → 8 servers"]
    LOW["Night: CPU 20%"] --> AS2["Autoscaler"]
    AS2 -->|"remove servers"| POOL2["8 → 3 servers"]
```

Because servers hold no state, the autoscaler can add or remove them at any time without logging anyone out.

### Example: Spring Session with Redis

```xml
<dependency>
  <groupId>org.springframework.session</groupId>
  <artifactId>spring-session-data-redis</artifactId>
</dependency>
```

```yaml
spring:
  session:
    redis:
      namespace: mysite:sessions
    timeout: 30m
  data:
    redis:
      host: session-store.internal
```

With this configuration, `HttpSession` data is stored in Redis instead of server memory; every web server sees the same sessions.

### Alternative: stateless tokens

```mermaid
sequenceDiagram
    participant U as User
    participant S1 as Web server 1
    participant S2 as Web server 2
    U->>S1: login
    S1-->>U: signed JWT (user id, roles, expiry)
    U->>S2: request + Authorization: Bearer JWT
    S2->>S2: verify signature locally (no session lookup)
    S2-->>U: response
```

| Shared session store | Signed tokens (JWT) |
| --- | --- |
| Easy to revoke sessions | Revocation needs extra work (short expiry, deny-list) |
| One lookup per request | No lookup; verify signature |
| Session data can be large | Keep tokens small |

### Where we are now

```mermaid
flowchart TB
    U["Users"] --> DNS["DNS"]
    U --> CDN["CDN"]
    U --> LB["Load balancer"]
    subgraph web["Auto-scaled stateless web tier"]
        S1["Server 1"]
        S2["Server 2"]
        S3["Server N"]
    end
    LB --> S1
    LB --> S2
    LB --> S3
    S1 --> CACHE["Cache"]
    S1 --> NOSQL[("NoSQL session store")]
    S1 --> P[("Primary DB")]
    S1 --> R[("Replicas")]
    S2 --> NOSQL
    S3 --> NOSQL
    P --> R
```

### Key takeaways

- Stateful servers force sticky sessions and make scaling and failures painful.
- Move state to a shared store so any server can handle any request.
- Stateless web tiers enable effortless autoscaling.

---

# 9. Data Centers

## 9.1 Multi-data center setup

As the site attracts users worldwide, one location means high latency for distant users and total downtime if that location fails.

```mermaid
flowchart TB
    U["Users"] --> GEO["GeoDNS<br/>resolves to the nearest data center"]
    GEO -->|"x% of traffic"| LB1["DC1 US-East<br/>load balancer"]
    GEO -->|"(100 − x)% of traffic"| LB2["DC2 US-West<br/>load balancer"]
    subgraph dc1["Data center 1: US-East"]
        LB1 --> W1["Web servers"] --> D1[("Databases")]
        W1 --> C1["Cache"]
    end
    subgraph dc2["Data center 2: US-West"]
        LB2 --> W2["Web servers"] --> D2[("Databases")]
        W2 --> C2["Cache"]
    end
    D1 <-.->|"replication"| D2
```

**GeoDNS** (geo-routing) is a DNS service that returns different IP addresses depending on the user's location, so each user reaches the closest data center.

## 9.2 Data center failover

```mermaid
flowchart TB
    U["Users"] --> GEO["GeoDNS"]
    GEO -->|"100% of traffic"| LB1["DC1 US-East"]
    GEO -.->|"0%: outage"| LB2["DC2 US-West ✗ offline"]
    LB1 --> W1["Web servers"] --> D1[("Databases")]
```

```mermaid
sequenceDiagram
    participant U as Users (West coast)
    participant G as GeoDNS
    participant W as DC2 US-West
    participant E as DC1 US-East
    U->>G: resolve api.mysite.com
    G-->>U: US-West IP
    U->>W: requests
    Note over W: data center outage
    G->>W: health check fails
    G->>G: remove US-West from answers
    U->>G: resolve again (after DNS TTL)
    G-->>U: US-East IP
    U->>E: requests served from US-East
```

The DNS **TTL** determines how fast clients move: a low TTL (e.g. 60 s) gives faster failover.

## 9.3 Technical challenges

```mermaid
flowchart LR
    MDC["Multi-data center challenges"] --> TR["Traffic redirection<br/>GeoDNS, global load balancers"]
    MDC --> DS["Data synchronization<br/>replicate data across DCs<br/>(often asynchronously)"]
    MDC --> TD["Test and deployment<br/>test from many locations,<br/>automated consistent deploys"]
```

| Challenge | Detail | Solution |
| --- | --- | --- |
| Traffic redirection | Send users to the right DC | GeoDNS, anycast, global load balancers |
| Data synchronization | After failover, users may hit a DC without their latest data | Replicate data across DCs (Netflix uses asynchronous multi-DC replication) |
| Conflicts | Same data written in two DCs | Home-region per user, conflict resolution |
| Test and deployment | DCs drift apart | Automated deployment, identical configuration, testing from multiple regions |

### Active-active vs active-passive

```mermaid
flowchart LR
    subgraph aa["Active-active"]
        AA1["DC1 serves traffic"] <-->|"sync"| AA2["DC2 serves traffic"]
    end
    subgraph ap["Active-passive"]
        AP1["DC1 serves all traffic"] -->|"replicate"| AP2["DC2 on standby"]
    end
```

| | Active-active | Active-passive |
| --- | --- | --- |
| Both DCs serve users | Yes | Only primary |
| Latency for global users | Lower | Higher for distant users |
| Resource utilization | Full | Standby mostly idle |
| Complexity | High (write conflicts) | Lower |
| Failover | Shift traffic share | Promote standby |

### Key takeaways

- Multiple data centers improve availability and latency for global users.
- GeoDNS routes users to the nearest healthy data center.
- The hard parts are traffic redirection, data synchronization and consistent deployments.

---

# 10. Message Queue

## 10.1 What is a message queue?

A **message queue** is a durable component (stored in memory, often persisted to disk) that supports **asynchronous communication**. It buffers messages and distributes work.

```mermaid
flowchart LR
    P["Producer / publisher"] -->|"publish"| Q[("Message queue")]
    Q -->|"consume"| C["Consumer / subscriber"]
```

| Role | Responsibility |
| --- | --- |
| Producer (publisher) | Creates messages and publishes them to the queue |
| Queue | Stores messages durably until consumed |
| Consumer (subscriber) | Connects to the queue, performs the work each message describes |

## 10.2 Why decoupling matters

```mermaid
sequenceDiagram
    participant P as Producer (web server)
    participant Q as Queue
    participant C as Consumer (worker)
    Note over C: consumer is down
    P->>Q: publish job 1
    P->>Q: publish job 2
    Note over Q: jobs wait safely in the queue
    Note over C: consumer restarts
    C->>Q: fetch job 1
    C->>Q: fetch job 2
    Note over P: producer can be down now, consumer still works
```

- The producer can publish even when the consumer is unavailable.
- The consumer can process even when the producer is unavailable.
- They **scale independently**.

## 10.3 Example: photo processing

Users upload photos and request cropping, sharpening and blurring. These tasks are slow; doing them inside the HTTP request would make users wait and tie up web servers.

```mermaid
flowchart LR
    U["User"] -->|"upload + request edits"| WEB["Web servers<br/>(producers)"]
    WEB -->|"202 Accepted"| U
    WEB -->|"photo processing jobs"| Q[("Message queue")]
    Q --> W1["Photo worker 1"]
    Q --> W2["Photo worker 2"]
    Q --> W3["Photo worker 3"]
    W1 --> ST[("Object storage")]
    W2 --> ST
    W3 --> ST
```

### Scaling workers with queue length

```mermaid
flowchart TD
    M["Monitor queue size"] --> Q{"Queue size?"}
    Q -->|"growing / large"| ADD["Add workers<br/>→ shorter processing time"]
    Q -->|"mostly empty"| REMOVE["Remove workers<br/>→ save cost"]
    ADD --> M
    REMOVE --> M
```

### Example: Spring with RabbitMQ

```java
public record PhotoJob(String photoId, List<String> operations) { }

@RestController
class PhotoController {
    private final RabbitTemplate rabbit;
    PhotoController(RabbitTemplate rabbit) { this.rabbit = rabbit; }

    @PostMapping("/photos/{id}/edits")
    ResponseEntity<Void> requestEdits(@PathVariable String id, @RequestBody List<String> operations) {
        rabbit.convertAndSend("photo.jobs", new PhotoJob(id, operations));   // producer
        return ResponseEntity.accepted().build();                           // respond immediately
    }
}

@Component
class PhotoWorker {
    @RabbitListener(queues = "photo.jobs", concurrency = "4-16")             // consumer: scales threads
    void process(PhotoJob job) {
        job.operations().forEach(op -> imageProcessor.apply(job.photoId(), op));   // crop, sharpen, blur
    }
}
```

### Popular message queues

| System | Model | Notes |
| --- | --- | --- |
| RabbitMQ | Queues, exchanges, routing | Classic message broker, flexible routing |
| Apache Kafka | Distributed, replayable log | High throughput, event streaming |
| Amazon SQS | Managed queue | No servers to run |
| Google Pub/Sub, Azure Service Bus | Managed pub/sub | Cloud-native |

| Concept | Meaning |
| --- | --- |
| Point-to-point (work queue) | Each message processed by one consumer |
| Publish/subscribe | Each subscriber gets every message |
| Acknowledgment | Consumer confirms success; otherwise message is redelivered |
| Dead-letter queue | Messages that keep failing are moved aside |
| At-least-once delivery | Messages may be delivered twice: consumers should be idempotent |

### Key takeaways

- A message queue decouples producers and consumers through asynchronous messages.
- Slow tasks move to background workers; users get fast responses.
- Producers and consumers scale independently, workers scale with queue length.

---

# 11. Logging, Metrics, Automation

For a small site these are nice to have; for a large business they're **essential**.

```mermaid
flowchart LR
    subgraph servers["All servers"]
        APP1["Web servers"]
        APP2["Workers"]
        APP3["Databases / caches"]
    end
    APP1 -->|"logs"| LOGS["Central logging<br/>ELK / Loki / Cloud Logging"]
    APP2 -->|"logs"| LOGS
    APP1 -->|"metrics"| MET["Metrics<br/>Prometheus + Grafana"]
    APP2 -->|"metrics"| MET
    APP3 -->|"metrics"| MET
    MET --> ALERT["Alerts → on-call"]
    GIT["Code repository"] --> CI["CI/CD pipeline<br/>build, test, deploy"] --> servers
```

## 11.1 Logging

Monitor **error logs** to find problems. Logs can be checked per server, but at scale they should be **aggregated into a central service** where they can be searched.

```java
private static final Logger log = LoggerFactory.getLogger(PhotoWorker.class);

log.info("Processing photo job photoId={} ops={}", job.photoId(), job.operations());
log.error("Failed to process photo photoId={}", job.photoId(), exception);   // stack trace included
```

## 11.2 Metrics

```mermaid
flowchart TB
    M["Metrics"] --> H["Host level<br/>CPU, memory, disk I/O"]
    M --> A["Aggregated level<br/>performance of the whole<br/>DB tier, cache tier"]
    M --> B["Key business metrics<br/>daily active users,<br/>retention, revenue"]
```

| Level | Examples | Answers |
| --- | --- | --- |
| Host | CPU %, memory, disk I/O, network | Is this machine healthy? |
| Aggregated | DB tier p99 latency, cache hit ratio, error rate | Is this tier healthy? |
| Business | DAU, sign-ups, orders/min, revenue | Is the business healthy? |

## 11.3 Automation

| Practice | Benefit |
| --- | --- |
| Continuous integration | Every commit is built and tested automatically: problems found early |
| Automated build, test, deploy | Faster, repeatable releases |
| Infrastructure as code | Identical environments, easy recreation |
| Autoscaling | Capacity follows traffic |

### Where we are now

```mermaid
flowchart TB
    U["Users"] --> DNS["DNS"]
    U --> CDN["CDN"]
    U --> LB["Load balancer"]
    subgraph dc["Data center (one shown)"]
        LB --> WEB["Stateless web servers"]
        WEB --> CACHE["Cache"]
        WEB --> P[("Primary DB")]
        WEB --> R[("Replicas")]
        WEB --> NOSQL[("NoSQL")]
        WEB --> MQ[("Message queue")]
        MQ --> WK["Workers"]
        P --> R
    end
    subgraph tools["Tools"]
        LOG["Logging"]
        MON["Metrics / monitoring"]
        AUTO["Automation / CI-CD"]
    end
    dc --> tools
```

### Key takeaways

- Centralized logs, multi-level metrics and automation become essential at scale.
- Track host, tier and business metrics.
- CI/CD and automation keep a large system productive and reliable.

---

# 12. Database Scaling

As data grows every day, the database becomes overloaded. Two broad approaches:

```mermaid
flowchart LR
    DBS["Database scaling"] --> V["Vertical scaling<br/>bigger machine"]
    DBS --> H["Horizontal scaling<br/>sharding: more machines"]
```

## 12.1 Vertical scaling of the database

Add more CPU, RAM and disk to the existing database server. Very large cloud machines exist (with terabytes of memory), and a single powerful database can go surprisingly far: the book cites Stack Overflow, which in 2013 served over 10 million monthly unique visitors with **one** primary database.

| Drawback | Why |
| --- | --- |
| Hardware limits | Eventually no bigger machine exists |
| Single point of failure risk | One huge server holds everything |
| High cost | Top-end servers are disproportionately expensive |

## 12.2 Horizontal scaling: sharding

**Sharding** splits a large database into smaller parts called **shards**. Every shard has the **same schema**, but holds **different data**.

```mermaid
flowchart TB
    subgraph before["Before: one big table"]
        BIG[("users<br/>ids 0 .. 1,000,000,000")]
    end
    subgraph after["After: 4 shards, same schema"]
        SH0[("Shard 0<br/>user_id % 4 = 0")]
        SH1[("Shard 1<br/>user_id % 4 = 1")]
        SH2[("Shard 2<br/>user_id % 4 = 2")]
        SH3[("Shard 3<br/>user_id % 4 = 3")]
    end
    before -->|"split by hash of user_id"| after
```

### Routing with a hash function

```mermaid
flowchart LR
    REQ["Request for user_id = 7"] --> HF["Hash function<br/>user_id % 4"]
    HF -->|"7 % 4 = 3"| SH3[("Shard 3")]
    REQ2["user_id = 12"] --> HF2["user_id % 4"]
    HF2 -->|"12 % 4 = 0"| SH0[("Shard 0")]
```

| user_id | user_id % 4 | Shard |
| --- | --- | --- |
| 0, 4, 8, 12 | 0 | Shard 0 |
| 1, 5, 9, 13 | 1 | Shard 1 |
| 2, 6, 10, 14 | 2 | Shard 2 |
| 3, 7, 11, 15 | 3 | Shard 3 |

```java
// Simple shard router
public class ShardRouter {
    private final List<DataSource> shards;          // shard 0..N-1
    public ShardRouter(List<DataSource> shards) { this.shards = shards; }

    public DataSource shardFor(long userId) {
        int index = (int) Math.floorMod(userId, (long) shards.size());   // user_id % N
        return shards.get(index);
    }
}

// Usage
DataSource ds = router.shardFor(userId);
User user = JdbcClient.create(ds)
        .sql("SELECT * FROM users WHERE user_id = :id").param("id", userId)
        .query(User.class).single();
```

## 12.3 Choosing the sharding key

The **sharding key** (partition key) is one or more columns that decide which shard stores a row. It's the **most important** sharding decision.

| Good sharding key | Why |
| --- | --- |
| Distributes data **evenly** | No shard fills up first |
| Distributes **traffic** evenly | No shard is overloaded |
| Used in most queries | Queries go to one shard instead of all |
| Rarely changes | Changing it means moving data |

```mermaid
flowchart TB
    subgraph good["Good key: user_id (hashed)"]
        G0["Shard 0: 25%"]
        G1["Shard 1: 25%"]
        G2["Shard 2: 25%"]
        G3["Shard 3: 25%"]
    end
    subgraph bad["Bad key: country"]
        B0["Shard US: 60%"]
        B1["Shard DE: 25%"]
        B2["Shard FR: 10%"]
        B3["Shard IS: 5%"]
    end
```

### Sharding strategies

| Strategy | How | Pros | Cons |
| --- | --- | --- | --- |
| Hash-based | `hash(key) % N` | Even distribution | Resharding moves most keys (fix: consistent hashing) |
| Range-based | ids 1–1M on shard A, 1M–2M on B | Range queries easy | Hotspots on newest range |
| Directory/lookup-based | Lookup table key → shard | Flexible moves | Lookup service is extra dependency |
| Geo-based | By region | Data near users | Uneven regions |

## 12.4 Sharding challenges

```mermaid
flowchart TB
    CH["Sharding challenges"] --> RS["Resharding data"]
    CH --> CEL["Celebrity / hotspot problem"]
    CH --> JOIN["Joins and de-normalization"]
```

### Challenge 1: Resharding

Needed when a shard can't hold more data, or uneven distribution makes some shards **exhausted** sooner than others. With `user_id % N`, changing N from 4 to 5 moves most keys.

```mermaid
flowchart LR
    subgraph n4["N = 4"]
        K["user_id 12"] -->|"12 % 4 = 0"| A0["Shard 0"]
    end
    subgraph n5["N = 5 (added a shard)"]
        K2["user_id 12"] -->|"12 % 5 = 2"| B2["Shard 2: data must move!"]
    end
```

```java
// How many keys move when going from 4 to 5 shards with modulo hashing?
long moved = LongStream.range(0, 1_000_000).filter(id -> id % 4 != id % 5).count();
System.out.println(moved * 100 / 1_000_000 + "% of keys move");   // ≈ 80%
```

**Consistent hashing** (Chapter 5 of the book) reduces this so only about `1/N` of keys move when a shard is added.

```mermaid
flowchart LR
    subgraph ring["Consistent hashing ring (preview of Chapter 5)"]
        direction LR
        S0["Server 0"] --> S1["Server 1"] --> S2["Server 2"] --> S3["Server 3"] --> S0
    end
    KEY["key hashes onto the ring"] -->|"walk clockwise to first server"| S2
    NEW["Add server 4 between 1 and 2"] -.->|"only keys between 1 and 4 move"| S2
```

### Challenge 2: Celebrity problem (hotspot key)

Excessive traffic to one shard overloads it. Imagine several global celebrities whose data all land on the same shard: millions of reads hit one server.

```mermaid
flowchart TB
    FANS["Millions of fans"] --> SH2[("Shard 2<br/>Celebrity A, B, C<br/>OVERLOADED")]
    OTHERS["Normal users"] --> SH0[("Shard 0: normal")]
    OTHERS --> SH1[("Shard 1: normal")]
    OTHERS --> SH3[("Shard 3: normal")]
```

| Fix | How |
| --- | --- |
| Dedicated shard per celebrity | Isolate the hot keys |
| Further partition hot data | Split one celebrity's data across several shards |
| Cache hot keys aggressively | Most reads never reach the DB |
| Read replicas per hot shard | More read capacity where needed |

### Challenge 3: Joins and de-normalization

After sharding, data that used to be joined may live on **different servers**, so SQL joins no longer work across shards.

```mermaid
flowchart LR
    subgraph s0["Shard 0"]
        U12["user 12"]
    end
    subgraph s3["Shard 3"]
        O7["orders of user 7"]
    end
    Q["SELECT ... JOIN across shards"] -.->|"not possible in one query"| s0
    Q -.-> s3
```

**Common workaround: de-normalize** so a query can be answered from a single table on a single shard.

```sql
-- Normalized (needs a join):
--   users(user_id, name)  +  orders(order_id, user_id, total)
-- De-normalized, sharded by user_id (no join, one shard):
CREATE TABLE user_orders (
    user_id     BIGINT,
    order_id    BIGINT,
    user_name   VARCHAR(100),     -- duplicated from users
    total       NUMERIC(10, 2),
    PRIMARY KEY (user_id, order_id)
);
```

Other techniques: shard related tables by the **same key** (users and their orders both by `user_id`), application-level joins, or a separate search/analytics store.

## 12.5 Sharding plus NoSQL offloading

The chapter's final data-tier step: shard the relational database for growing traffic, and **move some non-relational functionality to a NoSQL store** to reduce load.

```mermaid
flowchart TB
    WEB["Web servers"] --> SH0[("Shard 0")]
    WEB --> SH1[("Shard 1")]
    WEB --> SH2[("Shard 2")]
    WEB --> SH3[("Shard 3")]
    WEB --> NOSQL[("NoSQL store<br/>sessions, activity feeds,<br/>counters, key-value data")]
```

### Key takeaways

- Vertical database scaling is simple but limited, risky and expensive.
- Sharding splits data across servers by a sharding key; choose a key that distributes evenly.
- Watch for resharding (use consistent hashing), hotspots and lost joins (de-normalize).

---

# 13. Millions of Users and Beyond

Scaling is **iterative**. Beyond millions of users you keep tuning and split the system into even smaller services (microservices), but the techniques in this chapter are the foundation.

## 13.1 The complete architecture

```mermaid
flowchart TB
    U["Users: web + mobile"] --> GEO["GeoDNS"]
    U -->|"static assets"| CDN["CDN"]
    GEO --> DC1LB
    GEO --> DC2LB
    subgraph dc1["Data center 1"]
        DC1LB["Load balancer"] --> WEB1["Stateless web servers<br/>(auto-scaled)"]
        WEB1 --> C1["Cache cluster"]
        WEB1 --> DB1[("Sharded databases<br/>each with replicas")]
        WEB1 --> N1[("NoSQL")]
        WEB1 --> Q1[("Message queue")]
        Q1 --> WK1["Workers"]
    end
    subgraph dc2["Data center 2"]
        DC2LB["Load balancer"] --> WEB2["Stateless web servers"]
        WEB2 --> C2["Cache cluster"]
        WEB2 --> DB2[("Sharded databases")]
        WEB2 --> N2[("NoSQL")]
        WEB2 --> Q2[("Message queue")]
        Q2 --> WK2["Workers"]
    end
    DB1 <-.->|"replication"| DB2
    subgraph ops["Shared tooling"]
        LOGS["Logging"]
        METRICS["Metrics + alerts"]
        CICD["Automation / CI-CD"]
    end
```

## 13.2 The summary checklist

```mermaid
flowchart LR
    A["Keep web tier stateless"] --> B["Build redundancy at every tier"]
    B --> C["Cache data as much as you can"]
    C --> D["Support multiple data centers"]
    D --> E["Host static assets in a CDN"]
    E --> F["Scale the data tier by sharding"]
    F --> G["Split tiers into individual services"]
    G --> H["Monitor the system and use automation"]
```

| Principle | Stage | Solves |
| --- | --- | --- |
| Keep the web tier stateless | 8 | Free horizontal scaling and autoscaling |
| Build redundancy at every tier | 4, 5, 6, 9 | No single points of failure |
| Cache data as much as you can | 6 | Latency and database load |
| Support multiple data centers | 9 | Regional outages, global latency |
| Host static assets in a CDN | 7 | Fast static content worldwide |
| Scale the data tier by sharding | 12 | Database size and write load |
| Split tiers into individual services | 10, 13 | Independent scaling and deployment |
| Monitor and automate | 11 | Visibility and productivity |

## 13.3 Single points of failure: before and after

| Component | Single server design | Final design |
| --- | --- | --- |
| Web server | One | Many behind a load balancer, auto-scaled |
| Load balancer | — | Redundant pair or managed service |
| Database | One | Primary + replicas, sharded |
| Cache | Same machine | Cluster across data centers |
| Static content | Web server | CDN with origin fallback |
| Data center | One | Two or more with GeoDNS failover |
| Background work | Inline in requests | Queue + worker pool |

### Key takeaways

- Scaling is an iterative cycle of finding and removing bottlenecks.
- The final design has redundancy, caching, statelessness, geo-distribution, sharding and monitoring.
- Memorize the eight-point checklist: it frames nearly every system design answer.

---

# 14. Interview Question Bank

Questions grouped by topic, from basic to advanced. Answers are concise, the way you'd say them in an interview.

## 14.1 Fundamentals

**Q1. Walk me through what happens when a user types `api.mysite.com` and gets a response.**
A: The browser asks DNS for the domain's IP (checking local caches, then a resolver, which walks root → TLD → authoritative servers). DNS returns the IP (in a scaled system, the load balancer's or nearest data center's IP). The client opens a TCP (and TLS) connection and sends an HTTP request. The load balancer forwards it to a healthy web server, which runs business logic, reads from cache or database, and returns HTML or JSON.

**Q2. What's the difference between the web tier and the data tier, and why separate them?**
A: The web tier handles requests and business logic; the data tier stores data. They have different resource profiles (CPU vs memory/disk/IO) and different scaling methods (stateless web servers scale out easily; databases need replication/sharding). Separating them lets each be sized and scaled independently.

**Q3. SQL or NoSQL: how do you choose?**
A: Default to a relational database: mature, transactions, joins, strong consistency. Choose NoSQL when you need very low latency at scale, have unstructured or non-relational data, only need to serialize/deserialize objects, or must store massive amounts of data with horizontal scaling built in. Many systems use both.

**Q4. Vertical vs horizontal scaling?**
A: Vertical adds resources to one machine: simple but has a hard ceiling, no redundancy and rising cost. Horizontal adds machines: requires load balancing and stateless design, but scales much further and gives redundancy. Large systems scale horizontally.

## 14.2 Load balancing

**Q5. How does a load balancer improve availability?**
A: It health-checks servers and only routes traffic to healthy ones. If one server fails, traffic shifts to the others, and new servers can be added to the pool without client changes.

**Q6. Why do web servers use private IPs behind the load balancer?**
A: So they aren't reachable from the internet. Only the load balancer has a public IP; this reduces attack surface and centralizes TLS, rate limiting and routing.

**Q7. Name some load-balancing algorithms and when to use them.**
A: Round robin for uniform servers and requests; weighted round robin for mixed server sizes; least connections for uneven or long requests; IP hash for simple stickiness; least response time for latency-sensitive traffic.

**Q8. What's the difference between L4 and L7 load balancers?**
A: L4 works at the transport layer (IP/port) and is very fast but can't see HTTP content. L7 understands HTTP, so it can route by path/host/header, terminate TLS and do smarter health checks, with slightly more overhead.

**Q9. Isn't the load balancer itself a single point of failure?**
A: It can be. Run it redundantly: active-passive pairs with a floating IP, multiple load balancers behind DNS, or a managed cloud load balancer that is redundant across zones.

## 14.3 Database replication

**Q10. Explain primary-replica replication.**
A: The primary handles writes and streams changes to replicas, which serve reads. Because most apps are read-heavy, adding replicas scales reads, improves reliability (copies in several places) and availability (failover).

**Q11. What happens when a replica fails? When the primary fails?**
A: Replica failure: reads go to other replicas (or temporarily to the primary) and a new replica is provisioned. Primary failure: a replica is promoted to primary, writes are redirected, and a new replica replaces it. With asynchronous replication, the promoted replica may miss recent writes, requiring recovery.

**Q12. What is replication lag and how do you handle it?**
A: The delay before a write on the primary appears on replicas. It can make users not see their own updates. Handle it with read-your-writes (read from the primary right after a write), sticky routing, monitoring lag and excluding lagging replicas, or synchronous replication for critical data.

**Q13. Synchronous vs asynchronous replication?**
A: Synchronous waits for replicas before confirming commits: no data loss, higher latency, writes can block if replicas are down. Asynchronous confirms immediately: low latency, but recent writes can be lost on failover and replicas lag.

## 14.4 Caching

**Q14. When should you use a cache?**
A: For data read frequently and modified rarely, or expensive to compute. Never as the only copy of important data, because cache memory is volatile.

**Q15. Explain cache-aside / read-through.**
A: On a read, check the cache; on a hit return it; on a miss read the database, store the result in the cache with a TTL and return it. On writes, update the database and invalidate the cache entry.

**Q16. How do you pick a TTL?**
A: Based on how quickly data changes and how much staleness is acceptable. Too short causes frequent reloads and database load; too long serves stale data. Add random jitter so many keys don't expire simultaneously.

**Q17. How can cache and database become inconsistent? How do you mitigate it?**
A: They're updated separately, not in one transaction, so races (a reader re-caching an old value after a writer's invalidation) and failures cause divergence. Mitigate with delete-on-write after commit, short TTLs, versioned keys, and accepting bounded staleness where possible.

**Q18. What eviction policies do you know?**
A: LRU (evict least recently used, the most common), LFU (least frequently used), FIFO (oldest inserted), and TTL-based expiry. Choose based on access patterns.

**Q19. Implement an LRU cache.**
A: Use a hash map for O(1) lookup plus a doubly linked list ordered by recency; on access move the node to the front; on insert beyond capacity remove the tail. In Java, `LinkedHashMap` with `accessOrder = true` and `removeEldestEntry` does this (see section 6.5).

**Q20. How do you avoid the cache being a single point of failure?**
A: Use multiple cache nodes (clustered or replicated) across zones/data centers, overprovision memory, and make the application tolerate cache failures by falling back to the database with protection (rate limiting, circuit breakers).

**Q21. What are cache stampede, penetration and avalanche?**
A: Stampede: a hot key expires and many requests hit the database at once (fix: request coalescing, locks, early refresh). Penetration: requests for keys that don't exist always miss (fix: cache "not found" briefly, Bloom filters). Avalanche: many keys expire together or the cache fails (fix: TTL jitter, redundant cache, fallbacks).

## 14.5 CDN

**Q22. How does a CDN work?**
A: Static files are served from edge servers near users. On the first request, the edge fetches the file from the origin and caches it for the TTL; later requests are served from the edge, cutting latency and origin load.

**Q23. How do you update a file that's already cached on the CDN?**
A: Invalidate it via the CDN vendor's API, or (preferred) use versioned URLs such as `image.png?v=2` or content-hashed filenames, so the new file has a new URL.

**Q24. What happens if the CDN goes down?**
A: Clients should detect the failure and fall back to fetching assets from the origin. Design the origin to handle that load, or use multiple CDN providers.

**Q25. What should not go on a CDN?**
A: Rarely accessed assets (you pay for transfer without benefit), personalized or private content (unless carefully configured), and data that changes faster than you can invalidate.

## 14.6 Stateless web tier

**Q26. Why should the web tier be stateless?**
A: So any server can handle any request. Then you can add or remove servers freely (autoscaling), failures don't lose user sessions, and the load balancer needs no stickiness.

**Q27. What are sticky sessions and why avoid them?**
A: The load balancer routes a client to the same server every time so in-memory session data works. They complicate scaling and failover: removing or losing a server drops its users' sessions, and load can become uneven.

**Q28. Where do you store session data in a stateless design?**
A: In a shared store such as Redis/Memcached, a NoSQL database or a relational database; or avoid server-side sessions with signed tokens (JWT), at the cost of harder revocation.

## 14.7 Data centers

**Q29. How do you route users to the nearest data center?**
A: GeoDNS returns different IPs based on the user's location (or anycast/global load balancers). Health checks remove failed data centers from DNS answers.

**Q30. What are the challenges of multi-data center setups?**
A: Traffic redirection, data synchronization (replicating data across regions, handling lag and conflicts), and consistent testing/deployment across locations.

**Q31. Active-active vs active-passive?**
A: Active-active: all data centers serve traffic; better latency and utilization, but harder data consistency. Active-passive: one serves, the other is standby; simpler but wastes capacity and adds latency for distant users.

## 14.8 Message queues

**Q32. Why use a message queue?**
A: To decouple components and process work asynchronously. Producers and consumers can fail or scale independently, slow tasks don't block user requests, and the queue buffers traffic spikes.

**Q33. Design photo processing for an upload service.**
A: The web server stores the upload, publishes a job (photo ID, operations) to a queue and returns 202. Workers consume jobs, process images and store results in object storage, then update status. Scale workers by queue length. Make jobs idempotent and use a dead-letter queue for failures.

**Q34. What delivery guarantees do queues provide and what do they imply?**
A: Usually at-least-once: messages may be redelivered, so consumers must be idempotent. At-most-once may lose messages. Exactly-once processing is limited to specific systems and scopes.

## 14.9 Logging, metrics, automation

**Q35. What metrics would you monitor for this system?**
A: Host-level (CPU, memory, disk I/O), tier-level (request rate, error rate, p99 latency, cache hit ratio, replication lag, queue length) and business metrics (DAU, retention, revenue, conversions), with alerts on user-facing symptoms.

**Q36. Why centralize logs?**
A: With many servers, checking logs per machine is impractical. Centralized logging allows searching across all servers, correlating events and building alerts.

## 14.10 Database scaling and sharding

**Q37. What is sharding?**
A: Splitting a database horizontally into shards with the same schema but different rows, distributed across servers by a sharding key.

**Q38. How do you choose a sharding key?**
A: Pick a key that spreads data and traffic evenly, is present in most queries (so they hit one shard) and rarely changes. User ID is common for user-centric apps.

**Q39. What problems does sharding introduce?**
A: Resharding as data grows or distributes unevenly, hotspots (celebrity problem), cross-shard joins and transactions, more operational complexity and harder analytics.

**Q40. How does consistent hashing help with resharding?**
A: With modulo hashing, changing the number of shards remaps most keys. Consistent hashing places servers and keys on a ring so adding or removing a server only moves the keys in one segment, about 1/N of them.

**Q41. How would you handle a celebrity hotspot?**
A: Give hot keys dedicated shards, further partition their data, add replicas for the hot shard, and cache their data aggressively (even in local caches).

**Q42. How do you do joins after sharding?**
A: Avoid them: de-normalize so queries use one table, co-locate related data by the same shard key, perform joins in the application, or use a separate analytics/search store for cross-shard queries.

**Q43. Should you shard early?**
A: No. Sharding adds lots of complexity. First use vertical scaling, query optimization, indexing, caching and read replicas. Shard when the dataset or write volume truly exceeds a single primary.

## 14.11 Scenario questions

**Q44. Your site's response time doubled after a marketing campaign. How do you investigate and fix it?**
A: Check metrics per tier: load balancer and web server CPU and saturation, database CPU, slow queries, connection pool usage, cache hit ratio, replication lag and queue lengths. Typical fixes are adding web servers (autoscaling), caching hot reads, adding read replicas, moving slow work to queues and serving static files from a CDN.

**Q45. Users report being logged out randomly after you added servers. Why?**
A: Sessions are stored in web server memory (stateful). Requests now land on servers without the session. Move sessions to a shared store or use tokens; don't rely on sticky sessions.

**Q46. The database primary crashed. What happens in your design, and what could go wrong?**
A: A replica is promoted (automatically by an HA manager or manually), and writes move to it. Risks: lost recent writes (async replication), split brain if the old primary comes back still accepting writes, and clients pointing at the old address. Mitigate with fencing, stable endpoints and reconciliation.

**Q47. Your cache cluster restarted and the database melted down. What happened and how do you prevent it?**
A: The cache was cold, so all reads hit the database at once (cache avalanche). Prevent with redundant cache clusters, gradual warm-up, request coalescing, rate limits or bulkheads on database access, and serving degraded responses.

**Q48. Design the system for an image-heavy social app scaling to 10 million users (using only this chapter's techniques).**
A: GeoDNS → CDN for images and static assets, load balancer → stateless auto-scaled web servers, Redis for sessions and hot data, a sharded relational database by user ID with replicas, NoSQL for feeds and counters, message queues with workers for image processing and notifications, two data centers with replication and centralized logging, metrics and CI/CD.

---

# 15. Mock Interview Walkthrough

**Prompt:** "Design a system that supports a photo-sharing web and mobile app, and explain how it evolves from launch to 10 million users."

```mermaid
flowchart LR
    S1["1 Clarify requirements<br/>and scale"] --> S2["2 Start simple:<br/>single server"]
    S2 --> S3["3 Identify bottlenecks<br/>stage by stage"]
    S3 --> S4["4 Apply techniques<br/>with trade-offs"]
    S4 --> S5["5 Final design<br/>+ failure scenarios"]
    S5 --> S6["6 Wrap-up:<br/>monitoring, next steps"]
```

### Step 1: Clarify

| Question to ask | Example answer |
| --- | --- |
| Main features? | Upload photos, view feed, like, comment |
| Clients? | Web and mobile |
| Expected users? | 10M registered, 2M daily active |
| Read/write ratio? | Read-heavy (≈ 100:1) |
| Global or regional? | Mostly US, growing in Europe |
| Availability target? | 99.9%+ |

### Step 2: Start simple

"At launch, one server runs the app, database and file storage. DNS points to it. That's fine for a prototype but it's a single point of failure."

### Step 3–4: Evolve with reasons

```mermaid
sequenceDiagram
    participant I as Interviewer
    participant C as Candidate
    I->>C: Traffic grows 10x. What breaks?
    C->>I: Web and DB compete for resources: split tiers
    I->>C: One web server goes down?
    C->>I: Load balancer + several web servers with health checks
    I->>C: The database is the bottleneck for reads?
    C->>I: Read replicas + Redis cache for feeds and profiles
    I->>C: Photos load slowly in Europe?
    C->>I: CDN for images, versioned URLs, origin in S3
    I->>C: Users get logged out when we scale?
    C->>I: Stateless web tier, sessions in Redis
    I->>C: Uploads time out while resizing images?
    C->>I: Queue resize jobs, worker pool scaled by queue length
    I->>C: The users table is 5 TB and writes are slow?
    C->>I: Shard by user_id with consistent hashing, de-normalize feeds
```

### Step 5: Final design and failure scenarios

```mermaid
flowchart TB
    U["Users"] --> GEO["GeoDNS"]
    U --> CDN["CDN (images, JS, CSS)"]
    CDN -.->|"origin"| S3[("Object storage")]
    GEO --> LB["Load balancer (redundant)"]
    LB --> WEB["Stateless web servers (autoscaled)"]
    WEB --> REDIS["Redis: sessions + feed cache"]
    WEB --> SHARDS[("Users/photos DB<br/>sharded by user_id<br/>primary + replicas per shard")]
    WEB --> MQ[("Queue")]
    MQ --> WORK["Image workers"] --> S3
    WEB --> NOSQL[("NoSQL: likes counters, activity")]
    WEB -.-> OBS["Logs, metrics, alerts, CI/CD"]
```

| Failure | Behavior |
| --- | --- |
| Web server dies | Load balancer removes it; autoscaler replaces it |
| Cache node dies | Other nodes serve; misses fall back to DB with rate limits |
| Shard primary dies | Replica promoted; brief write unavailability for that shard only |
| CDN outage | Clients fall back to origin |
| Data center outage | GeoDNS routes all users to the other data center |
| Worker backlog | Autoscale workers by queue length |

### Step 6: Wrap-up

"Next I'd monitor p99 latency, error rates, cache hit ratio, replication lag and queue length, set alerts on user-facing symptoms, and consider splitting the monolith into services (upload, feed, social graph) as teams grow."

---

# 16. Cheat Sheet

## One-line definitions

| Concept | One line |
| --- | --- |
| DNS | Turns domain names into IP addresses |
| Load balancer | Spreads traffic across healthy servers |
| Vertical scaling | Bigger machine |
| Horizontal scaling | More machines |
| Replication | Copies of the database; primary writes, replicas read |
| Failover | Switching to a standby when something fails |
| Cache | Fast in-memory copy of hot data |
| TTL | How long cached data stays valid |
| LRU | Evict what was used least recently |
| CDN | Edge servers caching static files near users |
| Stateless | Servers keep no client state between requests |
| Sticky session | Pinning a client to one server (avoid) |
| GeoDNS | DNS answers based on user location |
| Message queue | Buffer for asynchronous work between producers and consumers |
| Sharding | Splitting data across databases by a key |
| Sharding key | Column(s) deciding which shard holds a row |
| Hotspot / celebrity problem | One shard gets disproportionate traffic |
| De-normalization | Duplicating data to avoid joins |
| SPOF | A component whose failure stops everything |

## Problem → technique map

```mermaid
flowchart LR
    P1["Single server dies"] --> T1["Load balancer + more servers"]
    P2["DB is single point of failure"] --> T2["Replication + failover"]
    P3["Repeated slow reads"] --> T3["Cache"]
    P4["Static files slow far away"] --> T4["CDN"]
    P5["Can't add/remove servers freely"] --> T5["Stateless web tier"]
    P6["Region outage / global latency"] --> T6["Multiple data centers + GeoDNS"]
    P7["Slow tasks block requests"] --> T7["Message queue + workers"]
    P8["Blind to problems"] --> T8["Logging, metrics, automation"]
    P9["DB too large / too many writes"] --> T9["Sharding"]
```

## The 8 rules to remember

1. Keep the web tier **stateless**.
2. Build **redundancy** at every tier.
3. **Cache** data as much as you can.
4. Support **multiple data centers**.
5. Host static assets in a **CDN**.
6. Scale the data tier by **sharding**.
7. Split tiers into **individual services**.
8. **Monitor** your system and use **automation**.

## Common interview mistakes

| Mistake | Better |
| --- | --- |
| Jumping straight to a huge microservices design | Start simple, evolve with reasons |
| Adding components without saying why | Name the bottleneck each solves |
| Forgetting that the load balancer, cache or DB can be a SPOF | Make every tier redundant |
| Sharding too early | Replicas, caching and indexing first |
| Ignoring cache consistency and TTLs | Discuss invalidation and staleness |
| Ignoring replication lag | Mention read-your-writes |
| Keeping sessions on web servers | Shared session store or tokens |
| No monitoring in the final design | Always add logs, metrics, alerts |

---

## Practice exercises

1. Draw the architecture after each stage from memory, then compare with the "Where we are now" diagrams.
2. For each stage, write one sentence: "We added X because Y broke."
3. Implement the LRU cache and the `user_id % N` shard router; calculate how many keys move when going from 4 to 5 shards.
4. Explain the CDN workflow and replica promotion out loud in under two minutes each.
5. Answer Q44–Q48 without looking at the answers, then compare.

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 1 (source chapter) and Chapter 5 (consistent hashing)
- Rajesh Nishtala et al., "Scaling Memcache at Facebook", USENIX NSDI 2013
- Netflix Tech Blog, "Active-Active for Multi-Regional Resiliency"
- Martin Kleppmann, *Designing Data-Intensive Applications* (replication and partitioning chapters)

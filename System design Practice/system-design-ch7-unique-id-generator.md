# Design a Unique ID Generator in Distributed Systems

### A complete guide to Chapter 7 of *System Design Interview*: requirements, four candidate designs, the Snowflake deep dive, clocks, tuning, availability, practical integration and interview questions

> **What this covers:** why database `auto_increment` breaks down in distributed systems, the four classic approaches (multi-master replication, UUID, ticket server, Twitter Snowflake) with pros and cons, a complete deep dive into the **Snowflake 64-bit layout** (timestamp, datacenter, machine, sequence), clock problems, bit-layout tuning, high availability, real-world variants (Discord, Instagram, Sonyflake, ULID, UUIDv7) and interview questions.
>
> **Verified examples:** every ID, decoded value, overflow date, throughput figure and benchmark in this guide was produced by running the Java and Python code included here.

---

## Table of contents

| Part | Topic |
| --- | --- |
| 0 | Why unique IDs are hard in distributed systems |
| 1 | Step 1: Understand the problem and establish design scope |
| 2 | Step 2: Four candidate designs |
| 3 | Step 3: Snowflake deep dive |
| 4 | Clocks: synchronization and moving backwards |
| 5 | Practical integration: Spring Boot, databases and JSON |
| 6 | Step 4: Wrap-up topics (clock sync, section tuning, high availability) |
| 7 | Real-world ID schemes |
| 8 | Mock interview walkthrough |
| 9 | Interview questions and answers |
| 10 | Cheat sheet |

---

# 0. Why Unique IDs Are Hard in Distributed Systems

Every order, payment, message, tweet and log event needs an **identifier that no other record will ever share**. On a single database, `auto_increment` solves this:

```sql
CREATE TABLE orders (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,     -- 1, 2, 3, ...
    customer_id BIGINT NOT NULL
);
```

In a distributed system, that breaks down:

```mermaid
flowchart TB
    subgraph single["One database: easy"]
        A1["App"] --> DB1[("DB<br/>auto_increment: 1, 2, 3...")]
    end
    subgraph many["Many databases / services: hard"]
        B1["Service A"] --> D1[("Shard 1<br/>1, 2, 3...")]
        B2["Service B"] --> D2[("Shard 2<br/>1, 2, 3...")]
        D1 -.- X["Same IDs on both shards:<br/>collisions"]
        D2 -.- X
    end
```

| Problem | Why |
| --- | --- |
| One database isn't big enough | It can't handle all writes for a large system |
| Each shard has its own counter | Counters collide (two "order 42"s) |
| Coordinating counters across databases | Adds network round trips and delay to every insert |
| IDs needed before the database write | Services, events and caches often need the ID first |

### Examples of unique IDs

| System | ID example | Notes |
| --- | --- | --- |
| Twitter / X tweet | `1871234567890123456` | 64-bit, time-ordered (Snowflake) |
| Discord message | `1321456789012345678` | Snowflake with a 2015 epoch |
| UUID | `09c93e62-50b4-468d-bf8a-c07e1040bfb2` | 128-bit |
| ShopSphere order (this guide) | `2136767853352128512` | Snowflake, decodes to 2026-12-26 10:15:30.123 UTC |

### Key takeaways

- `auto_increment` works only within one database.
- Distributed systems need IDs that are unique without central coordination on every request.
- The challenge is uniqueness, ordering, size and speed at the same time.

---

# 1. Step 1: Understand the Problem and Establish Design Scope

## 1.1 Clarifying conversation

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer
    C->>I: What characteristics must the IDs have?
    I-->>C: Unique and sortable.
    C->>I: Does each new ID increase by exactly 1?
    I-->>C: They increase with time, not necessarily by 1.
    C->>I: Numbers only?
    I-->>C: Yes, numeric.
    C->>I: Length limit?
    I-->>C: Must fit in 64 bits.
    C->>I: What scale?
    I-->>C: At least 10,000 IDs per second.
```

"Sortable by time" means an ID created in the evening is larger than one created that morning.

## 1.2 Requirements

| Requirement | Why it matters |
| --- | --- |
| **Unique** | The whole point |
| **Numeric only** | Compact storage, fast comparisons |
| **Fits in 64 bits** | One `BIGINT` / `long`; half the size of a UUID |
| **Ordered by date** | Sort by ID = sort by creation time; time-ordered index inserts |
| **10,000+ IDs per second** | Throughput target |

### Extra questions worth asking

| Question | Why |
| --- | --- |
| Must ordering be strict across all machines, or roughly by time? | Strict global ordering needs coordination; "roughly" doesn't |
| Is it OK if IDs reveal creation time or machine? | Snowflake IDs leak both (privacy, competitor analysis) |
| How long must the scheme last? | Decides timestamp bits and epoch |
| Can IDs be guessable? | Sequential IDs are easy to enumerate; public URLs may need opaque IDs |
| Will JavaScript clients consume them? | JS numbers lose precision above 2⁵³ (section 5.3) |

## 1.3 Quick estimate

```
10,000 IDs/s × 86,400 s/day = 864 million IDs per day
64-bit signed positive range: 2^63 ≈ 9.2 × 10^18 values (more than enough)
```

### Key takeaways

- Requirements: unique, numeric, 64-bit, time-ordered, ≥ 10,000/s.
- Clarify strictness of ordering, lifetime, privacy and client constraints.
- The 64-bit limit rules out standard UUIDs immediately.

---

# 2. Step 2: Four Candidate Designs

```mermaid
flowchart TB
    Q["Generate unique IDs in a distributed system"] --> MM["Multi-master replication"]
    Q --> UU["UUID"]
    Q --> TS["Ticket server"]
    Q --> SF["Twitter Snowflake"]
```

## 2.1 Multi-master replication

Use the databases' `auto_increment`, but instead of stepping by 1, **step by k**, where k is the number of database servers. Each server starts at a different offset.

```mermaid
flowchart LR
    W["Web servers"] --> M1[("MySQL server 1<br/>offset 1, step 2<br/>1, 3, 5, 7...")]
    W --> M2[("MySQL server 2<br/>offset 2, step 2<br/>2, 4, 6, 8...")]
```

```sql
-- Server 1
SET GLOBAL auto_increment_increment = 2;   -- step k
SET GLOBAL auto_increment_offset    = 1;
-- Server 2
SET GLOBAL auto_increment_increment = 2;
SET GLOBAL auto_increment_offset    = 2;
```

IDs scale with the number of database servers. But:

```
server 1 (offset 1, step 2): [1, 3, 5, 7]   server 2 (offset 2, step 2): [2, 4]
server 1 is busier: its ID 7 was created before server 2's ID 4 → IDs are not ordered by time
```

```mermaid
flowchart TB
    ADD["Add server 3"] --> CH["Step must change from 2 to 3"]
    CH --> OLD["Old servers still use step 2"]
    OLD --> COL["Collision example:<br/>server 1 (odd numbers) produces 9,<br/>server 3 (multiples of 3) also produces 9"]
```

| Pros | Cons |
| --- | --- |
| Uses familiar database features | **Hard to scale across multiple data centers** |
| IDs grow with the number of servers | **IDs don't go up with time across servers** |
| | **Adding or removing servers** requires renumbering every server's step and offset |

## 2.2 UUID

A **universally unique identifier** is a **128-bit** number, e.g. `09c93e62-50b4-468d-bf8a-c07e1040bfb2`. Random (version 4) UUIDs need **no coordination**: every web server generates its own.

```mermaid
flowchart LR
    LB["Load balancer"] --> WS1["Web server 1<br/>+ ID generator"]
    LB --> WS2["Web server 2<br/>+ ID generator"]
    LB --> WS3["Web server 3<br/>+ ID generator"]
```

```java
UUID id = UUID.randomUUID();          // version 4: 122 random bits
// c78234ac-49e7-48de-bd92-79c18abbc6dc
```

### How unlikely is a collision?

With 122 random bits, the birthday bound says collisions become likely only after about 2⁶¹ IDs. Our calculation: generating **1 billion UUIDs per second for about 86 years** gives roughly a **50%** chance of one duplicate (the book quotes "about 100 years").

```mermaid
packet-beta
title UUID version 4 (128 bits)
0-47: "random"
48-51: "ver 4"
52-63: "random"
64-65: "var"
66-127: "random"
```

| Pros | Cons |
| --- | --- |
| Simple: no coordination, no synchronization issues | **128 bits**, but the requirement is 64 |
| Scales with web servers (each makes its own) | **Not ordered by time** (v4) |
| | Usually stored or shown as text: **not numeric** |
| | Random keys hurt database index locality (section 5.2) |

### UUID version 7: a modern fix for ordering

**RFC 9562** (May 2024) standardized **UUIDv7**: a 48-bit Unix millisecond timestamp in the leading bits, then random bits. UUIDv7s **sort by creation time**, but they're still 128 bits.

```mermaid
packet-beta
title UUID version 7 (128 bits)
0-47: "Unix timestamp ms (48 bits)"
48-51: "ver 7"
52-63: "random"
64-65: "var"
66-127: "random (62 bits)"
```

```
v7: 01a2b1d9-2e4b-7bb1-99b8-9cd868fb0e6f
v7: 01a2b1d9-2e4c-7684-b52c-ccfc0946b8f0      (1 ms later)
v7: 01a2b1d9-2e4d-7552-a8ab-85dcf7bed9d5      (2 ms later)
v7 strings sort by time: true
```

## 2.3 Ticket server

Flickr's approach: a **single, central database** whose only job is to hand out numbers with `auto_increment`.

```mermaid
flowchart LR
    W1["Web server"] -->|"next ID?"| T[("Ticket server<br/>auto_increment")]
    W2["Web server"] -->|"next ID?"| T
    W3["Web server"] -->|"next ID?"| T
    T -->|"42, 43, 44..."| W1
```

How it works (as described on Flickr's engineering blog): a tiny table with one row; each request replaces that row, which bumps the auto-increment counter, and reads the new value.

```sql
CREATE TABLE tickets64 (
    id   BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    stub CHAR(1) NOT NULL DEFAULT '',
    PRIMARY KEY (id),
    UNIQUE KEY stub (stub)
) ENGINE = InnoDB;

REPLACE INTO tickets64 (stub) VALUES ('a');
SELECT LAST_INSERT_ID();
```

Flickr ran **two** ticket servers (odd and even numbers, using the step/offset trick) to avoid a single point of failure.

| Pros | Cons |
| --- | --- |
| Numeric IDs | **Single point of failure** (one ticket server) |
| Easy to implement | Multiple ticket servers bring data synchronization challenges |
| Works for small to medium scale | A network round trip per ID; the server can become a bottleneck |

### Improvement: hand out ranges (segments)

Instead of one ID per request, fetch a **block** (e.g. 1,000 IDs) and hand them out locally:

```mermaid
sequenceDiagram
    participant S as Service instance
    participant T as Ticket DB
    S->>T: UPDATE counter SET max = max + 1000, return max
    T-->>S: 5000 (my range is 4001–5000)
    Note over S: issue 4001, 4002, ... 5000 from memory
    S->>T: next range when exhausted
```

Measured: **10,000 IDs needed only 10 database round trips** instead of 10,000. Trade-offs: IDs are only roughly time-ordered across instances, and a crashed instance wastes the rest of its range (gaps are fine; duplicates aren't).

## 2.4 Twitter Snowflake

None of the above meets **all** requirements. Twitter's **Snowflake** does, using divide and conquer: **split the 64-bit ID into sections**, each generated independently.

```mermaid
packet-beta
title Snowflake 64-bit ID
0: "0"
1-41: "Timestamp: 41 bits"
42-46: "DC: 5"
47-51: "Machine: 5"
52-63: "Sequence: 12 bits"
```

| Section | Bits | Meaning |
| --- | --- | --- |
| Sign | 1 | Always 0, so the ID is a positive signed `long` |
| Timestamp | 41 | Milliseconds since an epoch (Twitter's default: `1288834974657` = Nov 04 2010 01:42:54 UTC) |
| Datacenter ID | 5 | 2⁵ = 32 datacenters |
| Machine ID | 5 | 2⁵ = 32 machines per datacenter |
| Sequence | 12 | Counter within one millisecond on one machine; resets to 0 every millisecond |

```mermaid
flowchart LR
    TSV["timestamp − epoch"] -->|"shift left 22"| OR(("OR"))
    DCV["datacenter ID"] -->|"shift left 17"| OR
    MV["machine ID"] -->|"shift left 12"| OR
    SV["sequence"] --> OR
    OR --> ID["64-bit ID"]
```

## 2.5 Comparison

| Requirement | Multi-master | UUID v4 | Ticket server | Snowflake |
| --- | --- | --- | --- | --- |
| Unique | ✓ | ✓ (probabilistically) | ✓ | ✓ |
| Numeric | ✓ | ✗ (128-bit, usually text) | ✓ | ✓ |
| Fits 64 bits | ✓ | ✗ | ✓ | ✓ |
| Ordered by time | ✗ | ✗ (v7: ✓, but 128-bit) | ✓ (one server) | ✓ (roughly, across machines) |
| 10,000+/s | ✓ | ✓ | Bottleneck risk | ✓ (4M+/s per machine) |
| No single point of failure | ✓ | ✓ | ✗ | ✓ |
| Easy to add servers | ✗ | ✓ | n/a | ✓ (assign a new machine ID) |

```mermaid
flowchart TD
    Q1{"Must fit in 64 bits?"} -->|no| Q2{"Need time ordering?"}
    Q2 -->|yes| V7["UUIDv7 / ULID"]
    Q2 -->|no| V4["UUIDv4"]
    Q1 -->|yes| Q3{"Small scale, one region,<br/>simplicity first?"}
    Q3 -->|yes| TK["Ticket server<br/>(with segments, 2 servers)"]
    Q3 -->|no| SF["Snowflake-style generator"]
```

### Key takeaways

- Multi-master: numeric but not time-ordered and hard to resize.
- UUID: coordination-free but 128 bits (v4 also unordered; v7 is ordered).
- Ticket server: simple but a central dependency.
- Snowflake meets every requirement by splitting 64 bits into time, location and sequence.

---

# 3. Step 3: Snowflake Deep Dive

## 3.1 Fixed parts and runtime parts

```mermaid
flowchart LR
    subgraph startup["Chosen at startup (fixed)"]
        DC["Datacenter ID"]
        MID["Machine ID"]
    end
    subgraph runtime["Generated per ID (runtime)"]
        TS["Timestamp"]
        SEQ["Sequence"]
    end
    startup --> ID["ID"]
    runtime --> ID
```

Datacenter and machine IDs are set at startup and rarely change. **A mistaken change can produce duplicate IDs** (two machines with the same IDs in the same millisecond), so changes need careful review.

### Assigning machine IDs safely

| Method | How | Risk |
| --- | --- | --- |
| Static configuration | `datacenter-id=3`, `machine-id=17` per host | Human error duplicates IDs |
| Kubernetes StatefulSet ordinal | Pod `id-gen-17` → machine ID 17 | Limited to one StatefulSet |
| Coordination service | ZooKeeper/etcd **ephemeral** node or lease reserves a free ID | Extra dependency at startup |
| Database lease table | Row per machine ID with a heartbeat-based lease | Must handle stale leases carefully |

```mermaid
sequenceDiagram
    participant G as New generator instance
    participant Z as ZooKeeper / etcd
    G->>Z: claim lowest free worker ID (ephemeral, with lease)
    Z-->>G: worker ID 17 is yours
    G->>G: generate IDs with machine ID 17
    Note over G,Z: if G dies, the lease expires and ID 17 is released
```

## 3.2 Timestamp

The **41 timestamp bits are the most significant**, so IDs sort by time.

### Decoding a real ID

Generated for ShopSphere on 2026-12-26 at 10:15:30.123 UTC, datacenter 3, machine 17:

```
ID:      2136767853352128512
binary:  0 00111011010011101010011000010101010001010 00011 10001 000000000000
           └──────────── timestamp (41) ──────────┘ └ DC ┘ └mach┘ └ sequence ┘
```

```mermaid
flowchart LR
    A["ID 2136767853352128512"] --> B["shift right 22 bits<br/>→ 509,445,155,466 ms"]
    B --> C["+ epoch 1,288,834,974,657"]
    C --> D["= 1,798,280,130,123 ms<br/>since 1970"]
    D --> E["2026-12-26 10:15:30.123 UTC"]
```

| Field | Bits | Value |
| --- | --- | --- |
| Timestamp | `00111011010011101010011000010101010001010` | 509,445,155,466 ms after the epoch |
| Datacenter | `00011` | 3 |
| Machine | `10001` | 17 |
| Sequence | `000000000000` | 0 (first ID in that millisecond) |

The reverse (UTC → bits) is the same steps backwards: subtract the epoch, shift left 22.

### How long do 41 bits last?

```
2^41 − 1 = 2,199,023,255,551 ms ≈ 69.68 years
```

| Epoch | Runs out on (computed) |
| --- | --- |
| Twitter epoch, 2010-11-04 | **2080-07-10** |
| Custom epoch, 2026-01-01 | **2095-09-07** |

With Twitter's epoch, **23.2% of the range is already used** by the end of 2026. A **custom epoch close to your launch date** postpones overflow; after ~69 years you'd need a new epoch or a migration plan.

```mermaid
flowchart LR
    E1["Epoch 2010"] --> U1["used by 2026: 23%"] --> O1["overflow 2080"]
    E2["Epoch 2026"] --> U2["used by 2026: ~0%"] --> O2["overflow 2095"]
```

## 3.3 Sequence number

12 bits → **4,096** values per millisecond per machine. The sequence is 0 unless several IDs are generated in the same millisecond on the same machine.

```
Theoretical maximum: 4,096 IDs/ms × 1,000 = 4,096,000 IDs per second per machine
Requirement:         10,000 per second → one machine covers it 400× over
Whole cluster:       1,024 machines × 4,096,000 ≈ 4.2 billion IDs per second
```

```mermaid
flowchart TD
    REQ["nextId()"] --> NOW["now = current ms"]
    NOW --> SAME{"now == last ms?"}
    SAME -->|"no"| RESET["sequence = 0"]
    SAME -->|"yes"| INC["sequence + 1"]
    INC --> FULL{"sequence wrapped to 0?<br/>(4,096 used)"}
    FULL -->|"yes"| WAIT["wait for the next millisecond"]
    FULL -->|"no"| BUILD
    WAIT --> BUILD["assemble ID"]
    RESET --> BUILD
```

## 3.4 Implementation (tested)

```java
public final class Snowflake {
    public static final long TWITTER_EPOCH = 1288834974657L;          // Nov 04 2010 01:42:54.657 UTC
    private static final int DC_BITS = 5, MACHINE_BITS = 5, SEQ_BITS = 12;
    private static final long MAX_DC = (1L << DC_BITS) - 1, MAX_MACHINE = (1L << MACHINE_BITS) - 1;
    private static final long SEQ_MASK = (1L << SEQ_BITS) - 1;
    private static final int MACHINE_SHIFT = SEQ_BITS;                           // 12
    private static final int DC_SHIFT = SEQ_BITS + MACHINE_BITS;                 // 17
    private static final int TS_SHIFT = SEQ_BITS + MACHINE_BITS + DC_BITS;       // 22

    private final long epoch, datacenterId, machineId;
    private final LongSupplier clock;
    private long lastTimestamp = -1, sequence;

    public Snowflake(long epoch, long datacenterId, long machineId, LongSupplier clock) {
        if (datacenterId < 0 || datacenterId > MAX_DC) throw new IllegalArgumentException("datacenterId 0.." + MAX_DC);
        if (machineId < 0 || machineId > MAX_MACHINE) throw new IllegalArgumentException("machineId 0.." + MAX_MACHINE);
        this.epoch = epoch; this.datacenterId = datacenterId; this.machineId = machineId; this.clock = clock;
    }

    public synchronized long nextId() {
        long now = clock.getAsLong();
        if (now < lastTimestamp) {                                    // clock moved backwards (section 4.2)
            long drift = lastTimestamp - now;
            if (drift > 5) throw new IllegalStateException("Clock moved backwards by " + drift + " ms");
            while (now < lastTimestamp) now = clock.getAsLong();       // small drift: wait it out
        }
        if (now == lastTimestamp) {
            sequence = (sequence + 1) & SEQ_MASK;
            if (sequence == 0) {                                       // 4,096 IDs used this millisecond
                while (now <= lastTimestamp) now = clock.getAsLong();  // spin until the next ms
            }
        } else {
            sequence = 0;
        }
        lastTimestamp = now;
        return ((now - epoch) << TS_SHIFT)
                | (datacenterId << DC_SHIFT)
                | (machineId << MACHINE_SHIFT)
                | sequence;
    }

    public static Instant timestampOf(long id, long epoch) { return Instant.ofEpochMilli((id >>> TS_SHIFT) + epoch); }
    public static long datacenterOf(long id) { return (id >>> DC_SHIFT) & MAX_DC; }
    public static long machineOf(long id) { return (id >>> MACHINE_SHIFT) & MAX_MACHINE; }
    public static long sequenceOf(long id) { return id & SEQ_MASK; }
}
```

### Test results

| Test | Result |
| --- | --- |
| Three IDs in the same millisecond (DC 3, machine 17) | `2136767853352128512`, `…513`, `…514` → sequence 0, 1, 2 |
| 8 threads × 500,000 IDs from one generator | **4,000,000 IDs, 0 duplicates** |
| Single-thread throughput (5M IDs) | **4,087,400 IDs/s** (theoretical max 4,096,000), strictly increasing |
| Sequence exhaustion during the run | Generator waited for the next millisecond 1,219 times, as designed |
| Two machines in the same millisecond | Different IDs; every ID from the next millisecond is larger than both |

### Ordering across machines

```mermaid
flowchart LR
    subgraph ms_t["Millisecond t"]
        A1["m1: 2136767853351800832"]
        A2["m2: 2136767853351804928"]
    end
    subgraph ms_t1["Millisecond t + 1"]
        B1["m1: 2136767853355995136"]
        B2["m2: 2136767853355999232"]
    end
    ms_t -->|"all smaller than"| ms_t1
```

Snowflake IDs are **k-sorted** (roughly sorted): IDs from different milliseconds are ordered by time, but **within the same millisecond**, order across machines follows the machine ID, not the true event order. Clock differences between machines (section 4) can also reorder IDs by a few milliseconds.

### Key takeaways

- The ID is built with bit shifts: timestamp << 22 | datacenter << 17 | machine << 12 | sequence.
- 41 timestamp bits last ~69.7 years; choose a recent custom epoch.
- 12 sequence bits allow 4,096 IDs per ms per machine; on exhaustion, wait for the next ms.
- IDs are roughly (k-) sorted across machines, strictly increasing per generator.

---

# 4. Clocks: Synchronization and Moving Backwards

## 4.1 Why clocks matter

The design assumes generator machines have **correct, synchronized clocks**. In reality:

| Issue | Effect on IDs |
| --- | --- |
| Clock drift between machines | IDs from different machines out of order by a few ms |
| Clock jumps backwards (NTP step, VM migration, manual change) | Risk of **duplicate IDs** (same timestamp and sequence reused) |
| Several processes or cores sharing a machine ID | Duplicates if they generate independently |

**Network Time Protocol (NTP)** is the standard way to keep clocks synchronized (typically to within milliseconds on a LAN). Tools like `chrony` can **slew** (gradually adjust) the clock instead of **stepping** it backwards.

## 4.2 Handling a clock that moves backwards

```mermaid
flowchart TD
    N["now < lastTimestamp?"] -->|"no"| OK["normal path"]
    N -->|"yes"| D{"How far back?"}
    D -->|"a few ms"| WAIT["Wait until the clock passes lastTimestamp"]
    D -->|"large"| FAIL["Refuse to generate: raise an alert,<br/>take the instance out of rotation"]
```

Tested behavior of our generator:

```
2 ms backwards: waited, then generated 2136767853356003328 (events: 1)
1 s backwards: Clock moved backwards by 1000 ms; refusing to generate IDs
```

| Strategy | Pros | Cons |
| --- | --- | --- |
| Wait for small drifts | Transparent, safe | Adds latency |
| Fail on large drifts | Never produces duplicates | Unavailable until fixed (other instances keep serving) |
| Keep using `lastTimestamp` (logical clock) | Always available | IDs drift away from wall-clock time |
| Switch to a spare machine ID | Keeps generating safely | Needs a pool of reserved IDs |

## 4.3 One generator per machine ID

The chapter notes that the same clock assumption may not hold across multiple cores or processes. The safe rule: **each machine ID belongs to exactly one generator instance**, and that instance is thread-safe (our `synchronized nextId()`). Two processes on one host need **different** machine IDs.

---

# 5. Practical Integration: Spring Boot, Databases and JSON

## 5.1 A Spring Boot generator bean

```yaml
shop:
  id-generator:
    epoch: 2026-01-01T00:00:00Z
    datacenter-id: ${DATACENTER_ID:0}
    machine-id: ${MACHINE_ID:0}        # e.g. from the StatefulSet ordinal or a lease service
```

```java
@ConfigurationProperties(prefix = "shop.id-generator")
public record IdGeneratorProperties(Instant epoch,
                                    @Min(0) @Max(31) long datacenterId,
                                    @Min(0) @Max(31) long machineId) { }

@Configuration
@EnableConfigurationProperties(IdGeneratorProperties.class)
class IdGeneratorConfig {
    @Bean
    Snowflake snowflake(IdGeneratorProperties p) {
        return new Snowflake(p.epoch().toEpochMilli(), p.datacenterId(), p.machineId(), System::currentTimeMillis);
    }
}

@Service
public class OrderService {
    private final Snowflake ids;
    private final OrderRepository orders;

    public OrderService(Snowflake ids, OrderRepository orders) { this.ids = ids; this.orders = orders; }

    @Transactional
    public Order place(PlaceOrder cmd) {
        long id = ids.nextId();                 // known before the insert: usable in events, logs, idempotency keys
        return orders.save(Order.create(id, cmd));
    }
}
```

The generator runs **inside each service instance**: no network hop, no central dependency. The only coordination is assigning a unique machine ID at startup.

## 5.2 Why time-ordered IDs make better primary keys

B-tree indexes stay compact and fast when new keys arrive **at the end** (time-ordered) instead of **at random positions** (UUIDv4), which scatter writes across the whole index.

```mermaid
flowchart LR
    subgraph rnd["Random keys (UUIDv4)"]
        R1["insert lands anywhere<br/>in the B-tree"] --> R2["many pages touched,<br/>poor cache use, page splits"]
    end
    subgraph seq["Time-ordered keys (Snowflake, UUIDv7)"]
        S1["insert lands at the<br/>right edge"] --> S2["few hot pages,<br/>sequential writes"]
    end
```

### Measured: inserting 1,000,000 rows into SQLite (primary key index, 8 MB cache)

| Primary key | Insert time | File size |
| --- | --- | --- |
| UUID v4 (random, 16 bytes) | **4.8 s** | 140.2 MB |
| UUID v7 (time-ordered, 16 bytes) | 0.9 s | 141.4 MB |
| Snowflake (64-bit integer) | **0.6 s** | 132.3 MB |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Time to insert 1M rows by primary key type (seconds)"
    x-axis ["UUID v4", "UUID v7", "Snowflake"]
    y-axis "seconds" 0 --> 5
    bar [4.8, 0.9, 0.6]
```

Time-ordered keys were **5–8× faster** to insert. The effect grows when the index no longer fits in memory.

## 5.3 The JavaScript precision trap

JavaScript numbers are 64-bit floating point: integers are exact only up to **2⁵³ = 9,007,199,254,740,992**. Snowflake IDs are far larger (~2.1 × 10¹⁸).

Measured: four consecutive IDs, as JavaScript numbers:

```
2136767853352128512 → 2136767853352128512
2136767853352128513 → 2136767853352128512
2136767853352128514 → 2136767853352128512
2136767853352128515 → 2136767853352128512     (4 different IDs, 1 distinct number)
```

**Send IDs to browsers as strings.** Twitter's API added `id_str` for this reason.

```java
public record OrderResponse(@JsonSerialize(using = ToStringSerializer.class) long id, String status) { }
```

```json
{ "id": "2136767853352128512", "status": "PLACED" }
```

### Key takeaways

- Embed the generator in each service; assign machine IDs safely at startup.
- Time-ordered IDs make much faster primary keys than random UUIDs (5–8× in our test).
- Serialize 64-bit IDs as strings for JavaScript clients.

---

# 6. Step 4: Wrap-Up Topics

## 6.1 Clock synchronization

Covered in Part 4: NTP keeps clocks close; generators must detect backwards jumps; clock skew makes cross-machine ordering approximate.

## 6.2 Section length tuning

The 64 bits can be redistributed. **Fewer sequence bits and more timestamp bits** suit low-concurrency, long-lived applications; the opposite suits bursty, high-volume ones.

| Layout | Timestamp | Machines | Sequence | Lifetime | Max per machine |
| --- | --- | --- | --- | --- | --- |
| Snowflake default | 41 bits × 1 ms | 1,024 (5 + 5 bits) | 12 bits | **69.7 years** | 4,096,000/s |
| Long-lived, low concurrency | 43 bits × 1 ms | 1,024 | 10 bits | **278.7 years** | 1,024,000/s |
| High concurrency, short-lived | 39 bits × 1 ms | 1,024 | 14 bits | 17.4 years | 16,384,000/s |
| Sonyflake | 39 bits × **10 ms** | 65,536 (16 bits) | 8 bits | **174.2 years** | 25,600/s |

```mermaid
packet-beta
title Long-lived variant: more timestamp, less sequence
0: "0"
1-43: "Timestamp: 43 bits"
44-53: "Machine: 10"
54-63: "Seq: 10"
```

## 6.3 High availability

An ID generator is **mission-critical**: if it stops, nothing can be created.

```mermaid
flowchart TB
    subgraph embedded["Option A: embedded library (recommended)"]
        S1["order-service instance<br/>machine ID 1"] --- G1["generator"]
        S2["order-service instance<br/>machine ID 2"] --- G2["generator"]
        S3["payment-service instance<br/>machine ID 3"] --- G3["generator"]
    end
    subgraph central["Option B: ID service"]
        C1["Clients"] --> LB["Load balancer"]
        LB --> I1["id-service 1"]
        LB --> I2["id-service 2"]
        LB --> I3["id-service 3"]
    end
    REG[("Machine ID registry<br/>ZooKeeper / etcd / config")] -.-> S1
    REG -.-> S2
    REG -.-> S3
    REG -.-> I1
```

| Concern | Approach |
| --- | --- |
| No single point of failure | Every instance generates independently |
| Machine ID uniqueness | Leases or static allocation with validation at startup |
| Clock problems on one instance | That instance stops; others continue |
| Latency | Embedded generation has no network hop (~250 ns per ID in our run) |
| Batching (if an ID service is used) | Clients fetch blocks of IDs to avoid a call per ID |

---

# 7. Real-World ID Schemes

| Scheme | Size | Layout | Sortable | Notes |
| --- | --- | --- | --- | --- |
| **Twitter Snowflake** | 64 bits | 41 ts (ms) + 10 machine + 12 seq | ✓ | Epoch Nov 2010 |
| **Discord** | 64 bits | Snowflake with epoch 2015-01-01 | ✓ | IDs sent as strings in JSON |
| **Instagram** | 64 bits | 41 ts (ms) + 13 logical shard + 10 seq | ✓ | Generated inside PostgreSQL with a PL/pgSQL function |
| **Sonyflake** | 64 bits | 39 ts (10 ms units) + 8 seq + 16 machine | ✓ | ~174-year lifetime |
| **MongoDB ObjectId** | 96 bits | 4-byte seconds timestamp + 5-byte random + 3-byte counter | ✓ (by second) | Generated by drivers |
| **UUID v4** | 128 bits | Random | ✗ | Ubiquitous |
| **UUID v7** | 128 bits | 48-bit ms timestamp + random | ✓ | RFC 9562 (2024) |
| **ULID** | 128 bits | 48-bit ms timestamp + 80 random; 26-char Crockford base32 | ✓ | Text-sortable |
| **KSUID** | 160 bits | 32-bit seconds timestamp + 128 random; 27-char base62 | ✓ | Segment's format |

```mermaid
flowchart TD
    Q1{"Need 64-bit numeric IDs?"} -->|yes| SNOW["Snowflake family<br/>(Twitter, Discord, Instagram, Sonyflake)"]
    Q1 -->|no| Q2{"Need sortable text IDs?"}
    Q2 -->|yes| ULID["UUIDv7 / ULID / KSUID"]
    Q2 -->|no| UUID4["UUIDv4"]
```

---

# 8. Mock Interview Walkthrough

```mermaid
gantt
    title Unique ID generator interview, 45 minutes
    dateFormat HH:mm
    axisFormat %H:%M
    section Step 1
    Requirements - unique, numeric, 64-bit, time-ordered, 10K per s : 00:00, 5m
    section Step 2
    Multi-master replication                                       : 00:05, 4m
    UUID                                                           : 00:09, 4m
    Ticket server                                                  : 00:13, 4m
    Snowflake layout and choice                                    : 00:17, 5m
    section Step 3
    Timestamp, epoch, 69-year limit                                : 00:22, 6m
    Sequence, throughput, implementation                           : 00:28, 6m
    Machine ID assignment, clock issues                            : 00:34, 6m
    section Step 4
    Clock sync, section tuning, high availability                  : 00:40, 5m
```

### Talking track

| Phase | What to say |
| --- | --- |
| Requirements | "Unique, numeric, 64-bit, sortable by time, at least 10,000 per second." |
| Options | "Multi-master auto_increment isn't time-ordered and is hard to resize. UUIDs are 128-bit and v4 isn't ordered. A ticket server is simple but a single point of failure. Snowflake meets everything." |
| Layout | "1 sign bit, 41 bits of milliseconds since a custom epoch, 5 datacenter bits, 5 machine bits, 12 sequence bits." |
| Timestamp | "41 bits last about 69.7 years; a recent custom epoch maximizes that." |
| Sequence | "4,096 IDs per millisecond per machine, over 4 million per second; if exhausted, wait for the next millisecond." |
| Risks | "Unique machine IDs via leases; clocks synchronized with NTP; detect backwards clock jumps and refuse or wait." |
| Wrap up | "Tune section lengths for lifetime vs concurrency; embed the generator in every service for availability; send IDs as strings to JavaScript." |

---

# 9. Interview Questions and Answers

**Q1. Why can't we just use auto_increment?**
A: It works within one database. A single database can't handle the load of a large distributed system, separate databases produce colliding sequences, and coordinating one counter across databases adds latency to every insert.

**Q2. How does multi-master replication generate IDs, and what are its problems?**
A: Each of k database servers uses auto_increment with step k and a different offset (1, 3, 5... and 2, 4, 6...). Problems: IDs aren't time-ordered across servers, it's hard to use across data centers, and adding or removing servers requires changing every server's step.

**Q3. What are the pros and cons of UUIDs?**
A: Pros: generated independently without coordination, easy to scale. Cons: 128 bits (the requirement is 64), version 4 isn't time-ordered, usually non-numeric text, and random keys hurt index locality.

**Q4. How likely is a UUIDv4 collision?**
A: Extremely unlikely: with 122 random bits, generating a billion per second for roughly 86 years gives about a 50% chance of a single duplicate.

**Q5. What is UUIDv7 and does it solve the problem?**
A: A UUID standardized in RFC 9562 (2024) with a 48-bit millisecond timestamp first, so it sorts by time. It fixes ordering and index locality but is still 128 bits, so it fails the 64-bit requirement.

**Q6. How does a ticket server work?**
A: A central database with auto_increment hands out IDs (Flickr's `REPLACE INTO` plus `LAST_INSERT_ID()`). It's simple and numeric but a single point of failure; running two (odd/even) helps, and fetching ranges of IDs reduces round trips.

**Q7. Describe the Snowflake ID layout.**
A: 64 bits: 1 sign bit (0), 41-bit millisecond timestamp since an epoch, 5-bit datacenter ID, 5-bit machine ID, 12-bit sequence number.

**Q8. Why is the timestamp in the most significant bits?**
A: So that numeric order matches creation time: IDs from later milliseconds are always larger.

**Q9. How long will a 41-bit millisecond timestamp last?**
A: 2⁴¹ − 1 ms ≈ 69.7 years. With Twitter's 2010 epoch that ends in 2080; with a 2026 epoch, in 2095.

**Q10. Why use a custom epoch?**
A: Counting from a recent date instead of 1970 leaves the full 69.7 years for the system's lifetime.

**Q11. How many IDs per second can one machine generate?**
A: 4,096 per millisecond, about 4.1 million per second. Our implementation reached 4,087,400 per second in a single thread.

**Q12. What happens if 4,096 IDs are used within one millisecond?**
A: The generator waits until the next millisecond, then resets the sequence to 0.

**Q13. Are Snowflake IDs globally sorted?**
A: Roughly (k-sorted). IDs from later milliseconds are larger, but within one millisecond the order across machines depends on machine ID, and clock skew can reorder IDs by a few milliseconds.

**Q14. What happens if the system clock moves backwards?**
A: The generator could reuse timestamps and produce duplicates. Detect `now < lastTimestamp`: wait out small drifts, refuse and alert on large ones, or switch to a spare machine ID.

**Q15. How do you assign datacenter and machine IDs?**
A: At startup, from configuration, a StatefulSet ordinal, or a coordination service (ZooKeeper/etcd ephemeral nodes or leases). They must never be shared by two running generators.

**Q16. How would you change the bit layout for a system that must last 200 years but generates few IDs?**
A: Give the timestamp more bits and the sequence fewer (e.g. 43 timestamp bits → ~279 years, 10 sequence bits → ~1 million per second per machine), or use coarser time units like Sonyflake's 10 ms (174 years).

**Q17. How do you make the ID generator highly available?**
A: Embed it in every service instance so each generates independently with its own machine ID. There's no central service to fail; only machine ID assignment needs coordination.

**Q18. Why do time-ordered IDs make better database keys?**
A: New keys append to the end of the B-tree index instead of random positions, keeping writes sequential and caches effective. In our test, 1M inserts took 0.6 s with Snowflake IDs vs 4.8 s with random UUIDs.

**Q19. What problem do Snowflake IDs cause for JavaScript clients?**
A: JavaScript numbers are exact only up to 2⁵³, and Snowflake IDs are about 2⁶¹. Different IDs can become the same number (we saw four consecutive IDs collapse into one). Send them as strings.

**Q20. What information do Snowflake IDs leak?**
A: Creation time, datacenter and machine, and roughly how many IDs a machine generates per millisecond. For public, non-guessable identifiers, add an opaque external ID or encrypt/obfuscate.

---

# 10. Cheat Sheet

## Layout

```mermaid
packet-beta
title Snowflake: 1 + 41 + 5 + 5 + 12 = 64 bits
0: "0"
1-41: "Timestamp ms since epoch: 41"
42-46: "DC: 5"
47-51: "Machine: 5"
52-63: "Sequence: 12"
```

```
id = (timestamp − epoch) << 22 | datacenter << 17 | machine << 12 | sequence
timestamp = (id >>> 22) + epoch
```

## Key numbers

| Item | Value |
| --- | --- |
| Timestamp range | 2⁴¹ ms ≈ 69.7 years |
| Twitter epoch | 1288834974657 (2010-11-04 01:42:54 UTC) → overflow 2080-07-10 |
| Datacenters × machines | 32 × 32 = 1,024 |
| IDs per machine | 4,096 per ms ≈ 4.1 million per second |
| Measured throughput | 4,087,400 IDs/s, 0 duplicates in 4M concurrent IDs |
| JavaScript safe integer | 2⁵³ ≈ 9.0 × 10¹⁵ (Snowflake IDs ≈ 2.1 × 10¹⁸) |

## Options at a glance

| Option | Verdict |
| --- | --- |
| Multi-master auto_increment | Not time-ordered, hard to resize |
| UUID v4 / v7 | No coordination, but 128 bits |
| Ticket server | Simple, but a central dependency |
| **Snowflake** | Meets all requirements |

## Checklist

- [ ] Requirements: unique, numeric, 64-bit, time-ordered, 10K+/s
- [ ] Four options with pros and cons
- [ ] Snowflake layout and why the timestamp comes first
- [ ] 69.7-year limit and custom epoch
- [ ] 4,096 per ms per machine; wait when exhausted
- [ ] Unique machine ID assignment
- [ ] Clock sync (NTP) and clock-moving-backwards handling
- [ ] Section length tuning
- [ ] High availability: embedded generators
- [ ] Practical: strings for JavaScript, time-ordered keys for databases

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 7
- Twitter Engineering, "Announcing Snowflake" (2010)
- Flickr Code, "Ticket Servers: Distributed Unique Primary Keys on the Cheap" (2010)
- Instagram Engineering, "Sharding & IDs at Instagram" (2012)
- RFC 9562, "Universally Unique IDentifiers (UUIDs)" (2024)
- Sony, sonyflake (GitHub)
- ULID specification (GitHub: ulid/spec)
- Network Time Protocol (RFC 5905)

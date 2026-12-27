# Write-Intensive Systems — Complete System Design Guide

> **Scope:** Fundamentals, concurrency, durability and crash recovery, storage engines, ACID, locking, scaling writes, performance techniques, streaming, distributed-systems trade-offs and operations, each with theory, diagrams, worked examples and interview-style reasoning.
> **How to read:** Diagrams are given in **Mermaid** (renders in most Markdown viewers) and **ASCII** (renders everywhere). Topics marked **★** are the ones interviewers ask about most. Numbers are typical, order-of-magnitude figures; real values depend on hardware and configuration.

---

## Table of Contents

1. [Fundamentals](#1-fundamentals)
2. [Concurrency and Race Conditions](#2-concurrency-and-race-conditions)
3. [Durability and Crash Recovery](#3-durability-and-crash-recovery)
4. [Storage Engines and Data Structures](#4-storage-engines-and-data-structures)
5. [ACID in Write-Intensive Systems](#5-acid-in-write-intensive-systems)
6. [Locking and Concurrency Control](#6-locking-and-concurrency-control)
7. [Scaling Writes](#7-scaling-writes)
8. [Performance Optimization Techniques](#8-performance-optimization-techniques)
9. [Streaming and Real-Time Data Writing](#9-streaming-and-real-time-data-writing)
10. [Distributed Systems Trade-offs](#10-distributed-systems-trade-offs)
11. [Reliability and Operations](#11-reliability-and-operations)
12. [Likely Interview Questions (Full Answers)](#12-likely-interview-questions-full-answers)
13. [Cheat Sheet](#13-cheat-sheet)
14. [Glossary](#14-glossary)

---

# 1. Fundamentals

## 1.1 ★ What is a write-intensive system?

A **write-intensive (write-heavy) system** is one where the rate, volume or cost of **writes** dominates the design. Reads may still happen, but the hard problems are: *How do we accept every write quickly, never lose it, and keep the data correct when many writers compete?*

| Example | What gets written | Why it's write-heavy | Typical scale |
|---|---|---|---|
| **Logging / observability** | Log lines, traces, metrics | Every request on every server emits several records | 100 K – millions of lines/s |
| **IoT** | Sensor readings | Millions of devices report every few seconds | 1 M devices × 1 msg / 10 s = 100 K writes/s |
| **Payments** | Transactions, ledger entries | Every write is money; must be durable, exactly once, correct | 1 K – 50 K TPS, peaks on sale days |
| **Chat / messaging** | Messages, receipts, presence | Each message → stored + fan-out + delivery/read receipts | WhatsApp-scale: ~1 M+ msgs/s |
| **Analytics ingestion** | Clickstream, events | Every click, scroll and view is an event | Millions of events/s |
| **Social feeds** | Posts, likes, comments, feed fan-out | A post by a user with 10 M followers can create 10 M feed writes | Bursty, huge fan-out |

```
          Typical write-intensive pipeline
 ┌─────────┐    ┌──────────┐    ┌─────────────┐    ┌──────────────┐
 │Producers│───►│ Ingest   │───►│ Durable log │───►│ Storage /    │
 │(devices,│    │ API / LB │    │ (Kafka)     │    │ processing   │
 │ apps)   │    └──────────┘    └─────────────┘    └──────────────┘
 └─────────┘      accept fast     never lose it      organise for reads
```

## 1.2 Read-heavy vs write-heavy workloads

```
 Read-heavy  (e.g. product catalogue, 100:1 reads:writes)
   writes ─► [ DB ] ─► replicas ─► cache ─► CDN ─► many readers

 Write-heavy (e.g. IoT, 1:10 reads:writes)
   many writers ─► [ queue / log ] ─► partitioned, append-optimised store
```

| Aspect | Read-heavy design | Write-heavy design |
|---|---|---|
| Main goal | Serve reads fast | Absorb writes fast without loss |
| Key tools | Caches, CDNs, read replicas, denormalised views, many indexes | Partitioning, append-only logs, LSM engines, batching, queues |
| Indexes | Many (speed up reads) | **Few** (every index is an extra write) |
| Normalisation | Denormalise for read speed | Keep writes small; build read views asynchronously |
| Replication | Followers scale reads | Replication *adds* write cost; followers don't help write throughput |
| Consistency | Stale cache is often OK | Correctness of writes (no lost/duplicate writes) is critical |
| Storage engine | B-tree (fast point reads) | LSM / log-structured (fast sequential writes) |
| Bottleneck | CPU, cache misses | Disk I/O, fsync, locks, replication |

> **Key insight:** you scale **reads** by making **copies** (replicas, caches). You scale **writes** by **splitting** (sharding/partitioning), because every copy must also receive every write.

## 1.3 Metrics

| Metric | Definition | Why it matters |
|---|---|---|
| **Write throughput (TPS / writes/s)** | Committed transactions or records per second | Capacity of the system |
| **IOPS** | Disk I/O operations per second | Random writes are limited by IOPS; sequential writes by bandwidth (MB/s) |
| **Write latency** | Time from request to "committed" acknowledgement | User-facing speed; includes fsync and replication |
| **p50 / p99 / p99.9** | Latency percentiles. p99 = 99 % of requests are faster than this | Tail latency hurts most at scale |
| **Durability** | Probability that an acknowledged write survives failures | Payments need "never lose"; metrics can tolerate small loss |
| **Write amplification (WA)** | Bytes physically written to storage ÷ bytes the application wrote | WA of 10 means 1 GB of user data costs 10 GB of disk writes (and SSD wear) |
| **Replication lag** | How far a follower is behind the leader (seconds or bytes) | Stale reads, data loss on failover |

**Reading percentiles:**

```
 1,000 requests sorted by latency:
 p50  = request #500  →   4 ms   "typical"
 p99  = request #990  →  45 ms   "1 in 100 users waits this long"
 p99.9= request #999  → 300 ms   "the tail"
```

**Worked example — write amplification:**

```
App writes a 100-byte row.
 + WAL record            ~150 B
 + data page rewrite     8 KB page eventually flushed
 + 2 secondary indexes   2 × 8 KB index pages
 = roughly 24 KB written for 100 B of data
WA ≈ 24,000 / 100 ≈ 240 (worst case, no batching)
With many rows per page sharing the flush, WA drops sharply — this is why batching matters.
```

## 1.4 Bottlenecks

```mermaid
flowchart LR
    W["Write request"] --> N["Network<br/>(client → server,<br/>leader → followers)"]
    N --> L["Locks<br/>(contention on hot rows)"]
    L --> D["Disk I/O<br/>(fsync, random writes)"]
    D --> R["Replication<br/>(lag, sync waits)"]
```

| Bottleneck | Symptom | Typical fixes |
|---|---|---|
| **Disk I/O** | High `iowait`, fsync latency spikes | Sequential/append writes, group commit, batching, NVMe SSDs, LSM engines |
| **Lock contention** | Throughput flattens as you add clients; lock waits in DB stats | Shorter transactions, row-level locks, optimistic concurrency, avoid hot rows (counters) |
| **Network** | Bandwidth saturated; high RTT for sync replication | Compression, batching, keep replicas in the same region for sync |
| **Replication lag** | Followers seconds behind; stale reads | Faster followers, parallel apply, fewer indexes on followers, async + monitoring |
| **CPU** (secondary) | Serialisation, compression, index maintenance | Efficient formats (Protobuf/Avro), fewer indexes |

**Rough hardware numbers (order of magnitude):**

| Device | Random write IOPS | Sequential write | fsync latency |
|---|---|---|---|
| HDD (7,200 rpm) | ~100–200 | ~150 MB/s | ~5–10 ms |
| SATA SSD | ~20 K–80 K | ~500 MB/s | ~0.1–1 ms |
| NVMe SSD | ~100 K–1 M | 2–7 GB/s | ~20–100 µs (more without power-loss protection) |
| Network RTT same DC | — | — | ~0.5 ms |
| Network RTT cross-region | — | — | 30–150 ms |

> **Why sequential wins:** on an HDD a random write needs a seek (~5–10 ms); a sequential write doesn't. Even on SSDs, sequential writes reduce internal garbage collection. **Almost every write-optimised design turns random writes into sequential appends.**

---

# 2. Concurrency and Race Conditions

## 2.1 What is a race condition?

A **race condition** happens when the result depends on the **timing** of concurrent operations. Two correct operations interleave in a way that produces a wrong result.

## 2.2 ★ The classic anomalies

### (a) Lost update

Two transactions read the same value, both modify it, and the second write **overwrites** the first.

```
 Balance = 100
 T1: read balance (100)
                         T2: read balance (100)
 T1: write 100 + 50 = 150
                         T2: write 100 − 30 = 70
 Final = 70   ✗  (should be 120 — T1's +50 was lost)
```

```mermaid
sequenceDiagram
    participant T1
    participant DB
    participant T2
    T1->>DB: SELECT balance → 100
    T2->>DB: SELECT balance → 100
    T1->>DB: UPDATE balance = 150
    T2->>DB: UPDATE balance = 70
    Note over DB: T1's update is lost
```

**Fixes:** atomic update (`UPDATE ... SET balance = balance + 50`), `SELECT ... FOR UPDATE`, optimistic version check, or an isolation level that detects it.

### (b) Dirty read

T2 reads data written by T1 **before T1 commits**. If T1 rolls back, T2 used data that never existed.

```
 T1: UPDATE price = 0   (not committed)
                         T2: SELECT price → 0  ✗ (dirty)
 T1: ROLLBACK (price is 100 again)
                         T2 already sold the item for 0
```

**Prevented by:** Read Committed and above.

### (c) Non-repeatable read

T1 reads the same row twice and gets **different values**, because T2 committed an update in between.

```
 T1: SELECT balance → 100
                         T2: UPDATE balance = 50; COMMIT
 T1: SELECT balance → 50   ✗ (changed under me)
```

**Prevented by:** Repeatable Read and above.

### (d) Phantom read

T1 runs the same **range query** twice and gets **different rows**, because T2 inserted or deleted rows matching the condition.

```
 T1: SELECT COUNT(*) FROM bookings WHERE room = 7 AND date = '2026-12-01' → 0
                         T2: INSERT booking (room 7, 2026-12-01); COMMIT
 T1: SELECT COUNT(*) ... → 1   ✗ (a phantom row appeared)
```

**Prevented by:** Serializable (and by some Repeatable Read implementations; see §5.3).

### (e) Write skew

Two transactions read an **overlapping set** of rows, make a decision based on it, and write to **different** rows. Each write is fine alone; together they break an invariant.

```
 Rule: at least 1 doctor must be on call.  Alice and Bob are both on call.

 T1 (Alice): SELECT COUNT(*) WHERE on_call → 2  → "OK, I can leave"
                         T2 (Bob): SELECT COUNT(*) WHERE on_call → 2 → "OK, I can leave"
 T1: UPDATE doctors SET on_call = false WHERE name = 'Alice'
                         T2: UPDATE doctors SET on_call = false WHERE name = 'Bob'
 Both commit → 0 doctors on call  ✗
```

- No row is written by both transactions, so row locks on the written rows don't conflict.
- **Snapshot isolation does not prevent write skew.**
- **Prevented by:** Serializable, or explicitly locking the rows you read (`SELECT ... FOR UPDATE`), or materialising the conflict (e.g. a row per shift that both must lock).

### Summary

| Anomaly | What goes wrong | Read or write problem |
|---|---|---|
| Dirty read | See uncommitted data | Read |
| Non-repeatable read | Same row, different value | Read |
| Phantom read | Same query, different rows | Read |
| Lost update | Concurrent read-modify-write overwrites | Write |
| Write skew | Decisions on stale reads break an invariant across rows | Write |

## 2.3 Critical sections and atomic operations

A **critical section** is a piece of code that must not be executed by more than one thread/process at a time because it accesses shared state.

```
   Thread A ──┐                       ┌── only one at a time
   Thread B ──┼──► [ lock ] ─► critical section ─► [ unlock ]
   Thread C ──┘
```

An **atomic operation** happens **all at once** from the point of view of other threads — no one can observe a half-done state.

| Level | Atomic primitive | Example |
|---|---|---|
| CPU | Compare-and-swap (CAS), fetch-and-add | `AtomicInteger.incrementAndGet()` |
| Database | Single SQL statement, transaction | `UPDATE stock SET qty = qty - 1 WHERE id = 7 AND qty > 0` |
| Redis | Single commands, `INCR`, `SET NX`, Lua scripts, `MULTI/EXEC` | `INCR page:views` |
| Filesystem | `rename()` is atomic | Write to temp file, then rename over the old one |

```python
# Not atomic: read-modify-write in application code
count = redis.get("views")          # A and B both read 10
redis.set("views", int(count) + 1)  # both write 11 → one increment lost

# Atomic: let the server do it
redis.incr("views")                 # 10 → 11 → 12, always correct
```

## 2.4 Check-then-act bugs (TOCTOU)

**Check-then-act** (time-of-check to time-of-use) bugs happen when you **check** a condition and then **act** on it, but the condition changes in between.

```
 if seats_available > 0:        ← CHECK   (two users both see 1)
     book_seat()                ← ACT     (both book → overbooked)
```

```mermaid
sequenceDiagram
    participant U1 as User 1
    participant DB
    participant U2 as User 2
    U1->>DB: SELECT available → 1
    U2->>DB: SELECT available → 1
    U1->>DB: INSERT booking
    U2->>DB: INSERT booking
    Note over DB: 2 bookings for 1 seat ✗
```

**Fixes — merge the check and the act into one atomic step:**

```sql
-- 1) Conditional update: the check is inside the write
UPDATE events SET available = available - 1
WHERE id = 42 AND available > 0;
-- rows affected = 1 → booked; 0 → sold out

-- 2) Unique constraint: let the DB reject the second insert
ALTER TABLE bookings ADD CONSTRAINT one_booking UNIQUE (seat_id, event_id);

-- 3) Lock the row before checking
BEGIN;
SELECT available FROM events WHERE id = 42 FOR UPDATE;
-- ...check and update...
COMMIT;
```

Other common check-then-act bugs: "create user if username not taken", "create file if not exists", "send email if not already sent".

## 2.5 Idempotency (so retries don't double-write)

**Idempotent** = doing an operation twice has the same effect as doing it once.

| Operation | Idempotent? |
|---|---|
| `SET balance = 100` | ✓ |
| `balance = balance + 10` | ✗ |
| `DELETE WHERE id = 7` | ✓ (second time deletes nothing) |
| `INSERT order` | ✗ (creates two orders) |
| `INSERT ... ON CONFLICT (order_id) DO NOTHING` | ✓ |
| HTTP `PUT /users/7` | ✓ by definition |
| HTTP `POST /payments` | ✗ unless you add an idempotency key |

**Why it matters:** networks fail *after* the server did the work but *before* the client saw the response. The client retries. Without idempotency, you charge twice, send two emails, or insert duplicate events.

```
 Client ──POST /pay──► Server ──charge ✓──►
 Client ◄──── ✗ timeout (response lost)
 Client ──POST /pay──► Server ──charge again ✗ (double charge)
```

**Pattern: idempotency key**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant K as Key store (DB / Redis)
    C->>S: POST /pay  Idempotency-Key: 9f1c...
    S->>K: INSERT key 9f1c (status=PENDING) — unique
    K-->>S: OK (first time)
    S->>S: charge card
    S->>K: UPDATE key → COMPLETE + saved response
    S--xC: response lost
    C->>S: retry with same key 9f1c
    S->>K: INSERT key 9f1c
    K-->>S: duplicate!
    S->>K: read saved response
    S-->>C: same response, no second charge
```

```sql
CREATE TABLE idempotency_keys (
    key         TEXT PRIMARY KEY,
    status      TEXT NOT NULL,     -- PENDING | COMPLETE | FAILED
    response    JSONB,
    created_at  TIMESTAMPTZ DEFAULT now()
);
```

**Rules:**
- The **client** generates the key once per user intent (UUID) and reuses it on every retry.
- **Claim** the key atomically (unique insert / `SET key NX`) — a "check if exists, then insert" is itself a check-then-act bug.
- Store the **response** so retries return the same result.
- Expire keys after a sensible window (e.g. 24 h).
- Even better: put the key and the business write in the **same transaction**.

Other ways to make writes idempotent: natural unique keys (`event_id`), upserts, version numbers, and consumers that record processed message IDs (see §9.5).

---

# 3. Durability and Crash Recovery

## 3.1 ★ Interview Q: "You're writing to the database and it crashes. What happens?"

**Short answer:** If the transaction **committed**, its changes survive, because the commit record was written and fsynced to the **write-ahead log** before the client got "OK". If it **hadn't committed**, it's rolled back. On restart, the database **replays the log** (redo) to restore committed changes that hadn't reached the data files, and **undoes** changes from uncommitted transactions. Torn pages are repaired from full-page images or a doublewrite buffer.

The rest of this section explains why.

## 3.2 The problem

```
 RAM (buffer pool)                        Disk
 ┌─────────────────────┐                 ┌─────────────────────┐
 │ page 17 (modified)  │  flushed later  │ page 17 (old)       │
 │ page 42 (modified)  │ ──────────────► │ page 42 (old)       │
 └─────────────────────┘                 └─────────────────────┘
         ▲ power cut here = changes in RAM are gone
```

- Databases modify pages **in memory** and write them to disk later (writing every page immediately would be far too slow — random I/O).
- A transaction can touch **many pages**. A crash can leave some written, others not.
- We need: committed = survives; uncommitted = disappears; never half-applied.

## 3.3 ★ Write-Ahead Log (WAL): log first, then data pages

**Rule:** *Before a modified data page is written to disk, the log records describing that change must be on disk. A transaction is committed only when its commit record is on disk.*

```
                  ① append change record
 Transaction ──────────────────────────────► WAL (sequential, append-only)
      │                                         │ ② fsync on COMMIT
      │ ③ modify page in RAM                    ▼
      ▼                                     "COMMIT OK" to client
 Buffer pool ──── ④ later (checkpoint / eviction) ───► data files
```

```mermaid
sequenceDiagram
    participant C as Client
    participant DB as DB engine
    participant BP as Buffer pool (RAM)
    participant WAL as WAL on disk
    participant DF as Data files
    C->>DB: UPDATE accounts SET bal=bal-100 WHERE id=1
    DB->>BP: modify page in memory
    DB->>WAL: append log record (LSN 1001)
    C->>DB: COMMIT
    DB->>WAL: append COMMIT record + fsync
    WAL-->>DB: durable
    DB-->>C: OK
    Note over BP,DF: much later (checkpoint)
    BP->>DF: write dirty page
```

**Why it's fast:** the log is written **sequentially** (cheap), while the expensive **random** page writes are deferred and batched.

**What a log record looks like:**

```
 LSN   | TxID | Type    | Page | Offset | Before (undo) | After (redo)
 1001  | T7   | UPDATE  | 17   | 120    | bal=500       | bal=400
 1002  | T7   | UPDATE  | 42   | 64     | bal=200       | bal=300
 1003  | T7   | COMMIT  |      |        |               |
```

- **LSN** (Log Sequence Number): monotonically increasing position in the log.
- Each data page stores the **pageLSN** of the last change applied to it, so recovery knows whether a change is already on the page.

| Database | WAL name |
|---|---|
| PostgreSQL | WAL (`pg_wal/`) |
| MySQL InnoDB | Redo log (+ undo log in the tablespace) |
| SQLite | WAL mode / rollback journal |
| Cassandra | Commit log |
| Kafka | The log *is* the data |

## 3.4 Redo and undo

| | Redo | Undo |
|---|---|---|
| Purpose | Re-apply changes of **committed** transactions that didn't reach the data files | Remove changes of **uncommitted** transactions that did reach the data files |
| Needs | The **after** image | The **before** image |
| Why it happens | **No-force** policy: commit doesn't force data pages to disk | **Steal** policy: dirty pages of uncommitted transactions may be written to disk (e.g. evicted from a full buffer pool) |

**Steal / no-force** is the fastest combination (no forced page writes at commit, free buffer management), and it's exactly why both redo and undo are needed.

| Policy | Commit forces pages? | Uncommitted pages may hit disk? | Needs |
|---|---|---|---|
| No-steal / force | Yes | No | Neither (but very slow) |
| **Steal / no-force** | **No** | **Yes** | **Redo + undo** (most real DBs) |

## 3.5 Checkpoints

Without checkpoints, recovery would replay the log from the beginning of time.

```
 WAL: ──────────────[CHECKPOINT]─────────────────────────────✗ crash
       old, can be   "all changes before here      replay only
       recycled       are in the data files"       from here
```

- A **checkpoint** flushes dirty pages and records "everything up to LSN X is on disk".
- Recovery starts from the last checkpoint → **shorter recovery time**.
- Log segments before the checkpoint can be recycled (or archived for point-in-time recovery, §11.1).
- Trade-off: frequent checkpoints = shorter recovery but more I/O bursts during normal operation. **Fuzzy checkpoints** (PostgreSQL, InnoDB) spread the flushing out instead of stopping the world.

## 3.6 ARIES-style recovery

**ARIES** (Algorithms for Recovery and Isolation Exploiting Semantics, IBM, 1992) is the model most databases follow. Recovery has three passes:

```mermaid
flowchart LR
    A["① Analysis<br/>scan log from last checkpoint:<br/>which txns were active?<br/>which pages were dirty?"] --> R["② Redo<br/>repeat history: re-apply ALL<br/>logged changes (committed or not)<br/>if pageLSN is older than the record"]
    R --> U["③ Undo<br/>roll back txns that never committed,<br/>newest first, writing<br/>Compensation Log Records (CLRs)"]
```

**Worked example:**

```
 LSN  Log record
 100  CHECKPOINT
 101  T1 UPDATE page 5
 102  T2 UPDATE page 9
 103  T1 COMMIT
 104  T2 UPDATE page 5
      ✗ CRASH

 ① Analysis: T1 committed; T2 active (loser). Dirty pages: 5, 9.
 ② Redo:     re-apply 101, 102, 104 if the page doesn't already have them
             (database is now exactly as it was at the crash).
 ③ Undo:     roll back T2: undo 104, then 102 (write CLRs so undo is
             itself crash-safe if we crash again during recovery).
 Result: T1's change present, T2's changes gone. ✓
```

Key ARIES ideas:
- **Repeat history** during redo, even for losers — simpler and correct.
- **CLRs** make undo idempotent: if recovery crashes, it doesn't undo the same thing twice.
- Works with **steal / no-force** and **fine-grained (row-level) locking**.

## 3.7 fsync, group commit, and the durability vs speed trade-off

### fsync

`write()` only copies data into the **OS page cache**. A power cut can still lose it. `fsync()` forces it to stable storage.

```
 app ──write()──► OS page cache ──fsync()──► disk controller ──► media
                  (RAM, volatile)                (needs power-loss
                                                  protection to be safe)
```

- fsync costs ~0.1–10 ms depending on the device.
- If every commit fsyncs alone: **max TPS ≈ 1 ÷ fsync latency** per log device. At 1 ms → ~1,000 commits/s.

### Group commit

Batch the commit records of **many concurrent transactions** into **one fsync**.

```
 T1 COMMIT ─┐
 T2 COMMIT ─┼──► [ one WAL write + one fsync ] ──► all three acknowledged
 T3 COMMIT ─┘
 1 fsync for 3 commits → throughput ×3 with the same disk
```

### Durability knobs

| Setting | Behaviour | Risk on crash |
|---|---|---|
| PostgreSQL `synchronous_commit = on` (default) | fsync WAL before acknowledging | None |
| PostgreSQL `synchronous_commit = off` | Acknowledge before WAL flush (flushed within ~3 × `wal_writer_delay`) | Lose the last fraction of a second of commits; **no corruption** |
| MySQL `innodb_flush_log_at_trx_commit = 1` (default) | Write + fsync redo log at every commit | None |
| `= 2` | Write at commit, fsync about once per second | Lose ~1 s if the **OS/host** crashes |
| `= 0` | Write and fsync about once per second | Lose ~1 s even if only **mysqld** crashes |
| Kafka `acks=all` + `min.insync.replicas=2` | Acknowledge after replicas have it (durability via replication, not per-message fsync) | Survives a broker failure |

> **Trade-off:** durability costs latency. Payments → full fsync + synchronous replication. Metrics/logs → relaxed commits, batching, accept losing a second of data.

## 3.8 Torn writes and partial writes

A database page (8 KB in PostgreSQL, 16 KB in InnoDB) is bigger than the unit the disk writes **atomically** (typically 512 B or 4 KB sectors). A crash during a page write can leave **half new, half old** data — a **torn page**.

```
 16 KB InnoDB page = 4 × 4 KB sectors
 ┌────────┬────────┬────────┬────────┐
 │ NEW    │ NEW    │ OLD    │ OLD    │  ← power lost mid-write
 └────────┴────────┴────────┴────────┘
   checksum fails → page is corrupt; WAL alone can't fix it
   (redo records assume a consistent starting page)
```

| Defence | How it works | Used by |
|---|---|---|
| **Full-page writes** | First change to a page after a checkpoint logs the **entire page** in the WAL; recovery restores it, then applies redo | PostgreSQL (`full_page_writes = on`) |
| **Doublewrite buffer** | Write pages to a separate area first (sequentially), fsync, then write to their real location. If the real write tears, copy from the doublewrite area | MySQL InnoDB |
| **Checksums** | Detect corruption on read | Both (+ most modern engines) |
| **Atomic-write hardware / CoW filesystems** | Guarantee page-sized atomic writes, or never overwrite in place (ZFS, Btrfs) | Allows disabling the above |

**Partial writes at the record level:** a log record half-written at the tail of the WAL is detected with a **checksum/length** and simply discarded — it belonged to a transaction that never got its commit acknowledged.

## 3.9 Journaling filesystems

Filesystems face the same problem for their own metadata (directories, inodes, free-space maps). A **journaling filesystem** writes intended metadata changes to a **journal** first — the same idea as a WAL.

| ext4 mode | What's journaled | Safety | Speed |
|---|---|---|---|
| `data=journal` | Metadata **and** file data | Highest | Slowest (data written twice) |
| `data=ordered` (default) | Metadata only; data written **before** its metadata commits | Good: no garbage in files after a crash | Good |
| `data=writeback` | Metadata only, no ordering | File may contain stale/garbage blocks after a crash | Fastest |

Others: XFS (metadata journaling, popular for databases), NTFS; copy-on-write filesystems (ZFS, Btrfs) avoid in-place overwrites altogether.

> **Databases don't rely on the filesystem journal for data safety.** They use their own WAL plus fsync. The FS journal keeps the *filesystem* consistent; the WAL keeps the *database* consistent.

---

# 4. Storage Engines and Data Structures

A **storage engine** decides how rows are laid out on disk and how they're found again. The two dominant families are **B-trees** (update in place) and **LSM trees** (log-structured, append and merge).

## 4.1 ★ B-Trees and B+ Trees

### Structure

A **B+ tree** is a balanced tree of fixed-size **pages** (PostgreSQL 8 KB, InnoDB 16 KB). Internal pages hold keys and child pointers; **leaf pages hold the data (or pointers to it)** and are linked for range scans.

```
                     ┌───────────────┐
                     │   [30 | 60]   │            root (internal)
                     └──┬─────┬────┬─┘
            ┌───────────┘     │    └────────────┐
     ┌──────┴──────┐  ┌───────┴─────┐  ┌────────┴──────┐
     │ [10 | 20]   │  │ [40 | 50]   │  │ [70 | 80]     │   internal
     └─┬────┬────┬─┘  └─┬────┬────┬─┘  └─┬────┬────┬───┘
       ▼    ▼    ▼      ▼    ▼    ▼      ▼    ▼    ▼
     [1-9][10-19][20-29][30-39]…                 [80-99]  leaves
       ◄──────────── linked list for range scans ──────►
```

| Property | Value |
|---|---|
| Fan-out | Hundreds of keys per page |
| Height for 1 billion rows | ~3–4 levels |
| Point lookup | O(log N) — a few page reads, top levels usually cached |
| Range scan | Find the start leaf, follow the leaf links |

**B-tree vs B+ tree:** in a classic B-tree, internal nodes also store values; in a B+ tree only leaves do, so internal nodes fit more keys (higher fan-out) and range scans just walk the leaves. Databases use B+ trees.

### How a write works

```mermaid
flowchart TB
    W["INSERT key=35"] --> F["Walk root → leaf<br/>(find the page for 35)"]
    F --> L["Append WAL record"]
    L --> Q{"Leaf page has space?"}
    Q -->|"Yes"| U["Modify page in place<br/>(in buffer pool, mark dirty)"]
    Q -->|"No"| S["Page split:<br/>allocate new page, move half the keys,<br/>add separator key to parent<br/>(may split parent too)"]
    U --> D["Later: write dirty page to disk<br/>(random I/O)"]
    S --> D
```

**Page split example:**

```
 Before (page full, max 4 keys):    Insert 35:
 ┌─────────────────────┐            ┌───────────┐   ┌───────────┐
 │ 30 │ 32 │ 37 │ 39   │   ───►     │ 30 │ 32   │   │ 35 │ 37 │ 39 │
 └─────────────────────┘            └───────────┘   └───────────┘
                                    parent gets new separator key "35"
 Cost: 2 leaf pages + 1 parent page rewritten, all logged in the WAL
```

### Why B-tree writes are expensive

| Cost | Explanation |
|---|---|
| **Random I/O** | Keys land in different pages scattered across the disk |
| **Whole-page writes** | Changing 100 bytes eventually rewrites an 8–16 KB page |
| **Double write** | Once to the WAL, once to the page (plus doublewrite/full-page images) |
| **Page splits** | Extra pages, half-empty pages (fragmentation) |
| **Every index** | Each secondary index is another B-tree to update |
| **Random keys** | UUIDv4 primary keys insert all over the tree → many splits, poor cache use. Prefer sequential keys (auto-increment, UUIDv7, Snowflake IDs) |

> **Nuance:** InnoDB updates rows in place and keeps old versions in an undo log. PostgreSQL's MVCC writes a **new row version** on every update (the B-tree index may also need a new entry unless it's a HOT update), and VACUUM cleans up old versions later. Both still use B-tree indexes with the costs above.

## 4.2 LSM Trees

A **Log-Structured Merge tree** turns all writes into **sequential appends** and sorts/merges data in the background.

### Write path

```mermaid
flowchart LR
    W["Write (key, value)"] --> CL["① Commit log / WAL<br/>(append, for durability)"]
    W --> MT["② Memtable<br/>(sorted in RAM: skip list / red-black tree)"]
    MT -->|"③ full (e.g. 64 MB)<br/>→ becomes immutable"| FL["④ Flush to disk<br/>as an SSTable (sorted, immutable)"]
    FL --> L0["Level 0 SSTables"]
    L0 -->|"⑤ Compaction<br/>(merge-sort, drop old versions)"| L1["Level 1 … Level N"]
```

```
 RAM:   [ memtable: a=5, c=9, k=2 ]   ← writes land here (sorted)
           │ flush when full
 Disk:  L0: [SST a..k] [SST b..z]           (may overlap)
        L1: [a..f][g..m][n..t][u..z]        (non-overlapping, 10× L0)
        L2: [  10× bigger, non-overlapping ranges  ]
```

- **SSTable** (Sorted String Table): an immutable file of key-value pairs sorted by key, with an index block and a Bloom filter.
- **Updates and deletes** are just new entries. A delete writes a **tombstone**. Old versions disappear during compaction.

### Read path

```
 GET k:
  ① memtable          → found? return
  ② immutable memtables
  ③ L0 SSTables (newest first) — check Bloom filter first
  ④ L1, L2, … one SSTable per level (ranges don't overlap)
  First match wins (newest version)
```

### Bloom filters

A **Bloom filter** is a small bit array that answers **"definitely not here"** or **"maybe here"**.

```
 add("k1"): hash1→3, hash2→7, hash3→12 → set bits 3, 7, 12
 bits: 0 0 0 1 0 0 0 1 0 0 0 0 1 0 0 0

 query("k9"): bits 2, 7, 14 → bit 2 is 0 → DEFINITELY NOT in this SSTable → skip it
 query("k1"): bits 3, 7, 12 → all 1 → MAYBE → read the SSTable
```

- No false negatives; tunable false-positive rate. **~10 bits per key ≈ 1 % false positives.**
- Lets point reads skip almost every SSTable that doesn't contain the key.
- Doesn't help range scans (those use the sorted key ranges instead).

### Compaction strategies

| | **Size-tiered (STCS)** | **Leveled (LCS)** |
|---|---|---|
| Idea | Merge SSTables of **similar size** into a bigger one | Each level has **non-overlapping** SSTables; each level ~10× the previous; merge into the next level |
| Write amplification | **Lower** (data rewritten fewer times) | **Higher** (~10–30×) |
| Read amplification | Higher (a key may be in many SSTables) | **Lower** (≤ 1 SSTable per level) |
| Space amplification | **High** (needs up to ~2× space during compaction; duplicates linger) | **Low** (~10 % overhead) |
| Best for | Write-heavy, insert-mostly (logs, time series) | Read-heavy or update-heavy |
| Used by | Cassandra default (STCS), ScyllaDB | LevelDB, RocksDB default, Cassandra LCS |

```
 Size-tiered:                         Leveled:
 [s][s][s][s] → [ M ]                 L1: [a-f][g-m][n-z]
 [M][M][M][M] → [   L   ]             L2: [a-c][d-f][g-i]…[x-z]  (10× bigger)
 merge similar sizes                  merge an L1 file into overlapping L2 files
```

Cassandra also offers **TWCS** (Time-Window Compaction Strategy) for time-series data: SSTables are grouped by time window and whole windows expire at once — very cheap TTL deletes.

## 4.3 B-Tree vs LSM Tree: the three amplifications

| Amplification | Definition | B-tree | LSM tree |
|---|---|---|---|
| **Write (WA)** | Disk bytes written ÷ app bytes written | High per random write (whole page + WAL), but no background rewriting | Sequential, but data is **rewritten by compaction** several times (leveled: 10–30×) |
| **Read (RA)** | Disk reads per logical read | **Low**: one root-to-leaf path | Higher: memtable + several SSTables (mitigated by Bloom filters, caching) |
| **Space (SA)** | Disk bytes used ÷ live data bytes | Fragmentation from half-empty pages (~1.3–1.5×) | Obsolete versions and tombstones until compaction (size-tiered up to ~2×; leveled ~1.1×) |

> **The RUM conjecture:** you can optimise for at most two of **R**ead, **U**pdate (write) and **M**emory (space) overhead at the cost of the third.

| Workload | Better choice | Why |
|---|---|---|
| Heavy inserts, logs, time series, IoT | **LSM** | Sequential writes, high ingest rate, cheap TTL |
| Point reads and range scans, OLTP with moderate writes | **B-tree** | Predictable low read latency, mature transactions |
| Many updates to the same keys | LSM (leveled) or B-tree | LSM absorbs updates; compaction cleans up |
| Latency-critical reads with strict p99 | B-tree | LSM reads can spike during compaction |

## 4.4 Examples

| Engine family | Databases |
|---|---|
| **B-tree** | PostgreSQL, MySQL InnoDB, Oracle, SQL Server, SQLite, MongoDB WiredTiger (default, B-tree based) |
| **LSM** | Cassandra, ScyllaDB, HBase, RocksDB, LevelDB, Bigtable, InfluxDB (TSM, LSM-like), CockroachDB (Pebble), TiDB (TiKV/RocksDB), MyRocks |

## 4.5 Append-only logs and log-structured storage

The simplest write-optimised structure: **only ever append to the end of a file**.

```
 offset:  0        1        2        3        4
        ┌────────┬────────┬────────┬────────┬────────┐
        │ k1=A   │ k2=B   │ k1=C   │ k3=D   │ k2=del │ ──► append here
        └────────┴────────┴────────┴────────┴────────┘
 In-memory hash index: k1→2, k2→4 (tombstone), k3→3
```

| Benefit | Why |
|---|---|
| Fast writes | Pure sequential I/O |
| Simple crash recovery | Only the tail can be incomplete; truncate the last bad record |
| Immutable history | Easy replication (ship the log), auditing, replay |
| Concurrency | One writer appends; readers never see a half-overwritten record |

| Challenge | Solution |
|---|---|
| File grows forever | Split into **segments**; **compact** old segments (keep latest value per key) or delete by retention time |
| Finding a key | In-memory **hash index** (Bitcask), or sorted segments (SSTables → LSM) |
| Range queries | Need sorted segments (LSM) |

**Where you see it:** Kafka topics (segments + retention / log compaction), database WALs, Bitcask (Riak), event sourcing (§9.4), blockchain ledgers.

---

# 5. ACID in Write-Intensive Systems

## 5.1 ★ The four properties and what each costs

| Property | Promise | How it's implemented | Cost under heavy writes |
|---|---|---|---|
| **Atomicity** | All of a transaction happens, or none of it | Undo log / WAL, rollback | Logging every change; long transactions hold resources |
| **Consistency** | Each transaction moves the DB from one valid state to another (constraints hold) | Constraints, triggers, application logic, locks | Constraint checks on every write; FK lookups; unique index probes |
| **Isolation** | Concurrent transactions don't see each other's partial work | Locks and/or MVCC | Lock contention, blocking, aborts/retries at higher levels |
| **Durability** | Committed data survives crashes | WAL + fsync, replication | fsync latency; synchronous replication adds network RTT |

```
 Throughput ▲
            │ ■ no fsync, Read Uncommitted, no constraints  (fast, unsafe)
            │    ■ group commit, Read Committed
            │        ■ Repeatable Read / Snapshot
            │            ■ Serializable + sync replication  (safe, slower)
            └──────────────────────────────────────────► Safety
```

## 5.2 ★ The "C" in ACID: transactions, constraints, and locks

The **C** is the odd one out: atomicity, isolation and durability are things the **database** guarantees; consistency is about **your rules** (invariants), which the database helps enforce.

**1. Transactions** group writes so invariants hold before and after:

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;   -- Alice
UPDATE accounts SET balance = balance + 100 WHERE id = 2;   -- Bob
COMMIT;   -- invariant "total money unchanged" holds; never half-transferred
```

**2. Constraints** let the database reject invalid states, no matter which code path writes:

```sql
CREATE TABLE accounts (
    id       BIGINT PRIMARY KEY,
    owner_id BIGINT NOT NULL REFERENCES users(id),   -- foreign key
    email    TEXT UNIQUE,                            -- unique
    balance  NUMERIC NOT NULL CHECK (balance >= 0)   -- check
);
```

| Constraint | Enforces | Write cost |
|---|---|---|
| `PRIMARY KEY` / `UNIQUE` | No duplicates | Index probe on each insert/update |
| `FOREIGN KEY` | Referenced row exists | Lookup in parent table (+ lock on parent row) |
| `CHECK` | Row-level rule (`balance >= 0`) | Cheap CPU check |
| `NOT NULL` | Value present | Negligible |
| Exclusion (PostgreSQL) | No overlapping ranges (e.g. bookings) | GiST index probe |

**3. Locks** protect invariants that span rows or depend on reads (e.g. "at least one doctor on call", "room not already booked"). Constraints can't express everything; locks or Serializable isolation fill the gap (§6).

> **Heavy-write tip:** constraints are your **safety net** — keep the critical ones (unique, NOT NULL, CHECK). Some very high-volume systems drop foreign keys and check references asynchronously, but that's a deliberate trade-off, not a default.

## 5.3 Isolation levels

| Level | Dirty read | Non-repeatable read | Phantom read | Lost update | Write skew |
|---|---|---|---|---|---|
| **Read Uncommitted** | Possible | Possible | Possible | Possible | Possible |
| **Read Committed** | **Prevented** | Possible | Possible | Possible | Possible |
| **Repeatable Read** | Prevented | **Prevented** | Possible (ANSI) * | Depends * | Possible |
| **Snapshot Isolation** | Prevented | Prevented | Prevented (for reads) | Prevented (first-committer-wins) | **Possible** |
| **Serializable** | Prevented | Prevented | **Prevented** | Prevented | **Prevented** |

\* Implementations differ from the ANSI definitions:

| Database | Default | Notes |
|---|---|---|
| PostgreSQL | **Read Committed** | Its Repeatable Read is snapshot isolation (no phantoms; detects lost updates by aborting); Serializable = **SSI** (Serializable Snapshot Isolation) |
| MySQL InnoDB | **Repeatable Read** | Consistent snapshot for plain reads; next-key/gap locks for locking reads prevent phantoms |
| Oracle | Read Committed | Its "Serializable" is actually snapshot isolation |
| SQL Server | Read Committed | Optional snapshot isolation (RCSI) |

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
BEGIN;
-- ... reads and writes ...
COMMIT;   -- may fail with "could not serialize access"; the app must RETRY
```

> **Rule:** higher isolation = fewer anomalies but more blocking or more aborts. Under heavy writes, use **Read Committed + targeted locks/atomic updates** for most paths, and **Serializable** (with retries) only where invariants require it.

## 5.4 Snapshot isolation and MVCC

**MVCC (Multi-Version Concurrency Control):** instead of overwriting a row, keep **multiple versions** stamped with transaction IDs. Each transaction reads from a **snapshot** — the versions that were committed when it started.

```
 Row: account 1
 ┌──────────────┬──────────────┬───────────┐
 │ created_by   │ deleted_by   │ balance   │
 ├──────────────┼──────────────┼───────────┤
 │ tx 100       │ tx 205       │ 500       │  old version
 │ tx 205       │ —            │ 400       │  current version
 └──────────────┴──────────────┴───────────┘

 Transaction started at tx 150 → sees 500 (205 hadn't committed yet)
 Transaction started at tx 300 → sees 400
```

```mermaid
sequenceDiagram
    participant R as Reader (snapshot @ t1)
    participant DB
    participant W as Writer
    R->>DB: SELECT balance → 500 (version @ t1)
    W->>DB: UPDATE balance = 400 (creates new version)
    W->>DB: COMMIT
    R->>DB: SELECT balance → still 500 (same snapshot)
    Note over R,W: Readers never block writers, and writers never block readers
```

| Benefit | Cost |
|---|---|
| **Readers don't block writers and vice versa** | Old versions accumulate → garbage collection (PostgreSQL VACUUM, InnoDB purge) |
| Consistent snapshots for reports and backups | Long-running transactions keep old versions alive → bloat |
| Great for mixed read/write workloads | Write-write conflicts still need handling (first-committer-wins abort, or locks) |

**Snapshot isolation (SI)** prevents dirty reads, non-repeatable reads and lost updates (a second concurrent writer to the same row is aborted), but **not write skew** — the two transactions write *different* rows, so there's no conflict to detect. **SSI** (PostgreSQL Serializable) adds tracking of read/write dependencies to catch that case.

## 5.5 Two-phase commit (2PC) for distributed transactions

When one transaction spans **multiple databases/services**, 2PC makes them all commit or all abort.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as Participant A (Orders DB)
    participant B as Participant B (Payments DB)
    Note over C,B: Phase 1 — Prepare (voting)
    C->>A: PREPARE
    C->>B: PREPARE
    A->>A: write changes + "prepared" to WAL, hold locks
    B->>B: write changes + "prepared" to WAL, hold locks
    A-->>C: YES
    B-->>C: YES
    Note over C,B: Phase 2 — Commit
    C->>C: log COMMIT decision
    C->>A: COMMIT
    C->>B: COMMIT
    A-->>C: ACK
    B-->>C: ACK
```

- If **any** participant votes NO (or times out) → coordinator sends **ABORT** to all.
- Once a participant votes YES, it **must** be able to commit later, even after a crash (it's in its WAL).

| Problem | Why it hurts write-intensive systems |
|---|---|
| **Blocking** | If the coordinator dies after PREPARE, participants hold locks **until it comes back** ("in-doubt" transactions) |
| **Latency** | Two network round trips + several fsyncs per transaction |
| **Availability** | Every participant must be up; one slow node slows everyone |
| **Coupling** | Services share a transaction protocol (XA) |

**Where it's used:** inside distributed databases (Spanner, CockroachDB use 2PC over consensus-replicated groups so the coordinator isn't a single point of failure), XA transactions, Kafka transactions. Across microservices, prefer **Sagas** and the **Outbox pattern** (§10.4, §10.5).

> **3PC** adds a pre-commit phase to reduce blocking, but it assumes bounded network delays and is rarely used in practice.

---

# 6. Locking and Concurrency Control

## 6.1 ★ Interview Q: "How do you prevent double-booking of a single available room?"

**Short answer:** make the **check and the booking a single atomic operation** in the database. Options, from simplest to most flexible:

1. **Unique constraint** on `(room_id, date)` — the database rejects the second booking. Always add this as a **safety net**.
2. **Conditional (atomic) update** on an inventory row: `UPDATE ... SET available = available - 1 WHERE ... AND available > 0`.
3. **Pessimistic lock**: `SELECT ... FOR UPDATE` on the room/date row, then check and insert inside the transaction.
4. **Optimistic lock**: version column + compare-and-swap; retry on conflict.
5. For high contention (flash sales): a **queue or reservation hold** with a TTL, so users wait in line instead of fighting over locks.

The details follow.

### The bug

```mermaid
sequenceDiagram
    participant A as User A
    participant DB
    participant B as User B
    A->>DB: SELECT … WHERE room=7 AND date='12-01' → free
    B->>DB: SELECT … WHERE room=7 AND date='12-01' → free
    A->>DB: INSERT booking (room 7, 12-01)
    B->>DB: INSERT booking (room 7, 12-01)
    Note over DB: Double booking ✗ (check-then-act race)
```

### Solution 1 — Unique constraint (safety net)

```sql
CREATE TABLE bookings (
    id         BIGSERIAL PRIMARY KEY,
    room_id    BIGINT NOT NULL,
    stay_date  DATE   NOT NULL,
    guest_id   BIGINT NOT NULL,
    CONSTRAINT one_booking_per_room_night UNIQUE (room_id, stay_date)
);

INSERT INTO bookings (room_id, stay_date, guest_id) VALUES (7, '2026-12-01', 42);
-- The second concurrent insert fails with a unique-violation error
-- → tell the user "Sorry, just booked".
```

For **date ranges**, PostgreSQL can prevent overlaps directly:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
CREATE TABLE bookings (
    room_id  BIGINT,
    stay     DATERANGE,
    EXCLUDE USING gist (room_id WITH =, stay WITH &&)   -- no overlapping stays
);
```

### Solution 2 — Atomic conditional update (inventory counter)

Good when a hotel has **N identical rooms** of a type:

```sql
-- room_inventory(room_type_id, stay_date, available)
UPDATE room_inventory
SET    available = available - 1
WHERE  room_type_id = 3 AND stay_date = '2026-12-01' AND available > 0;
-- 1 row updated → success, then insert the booking in the same transaction
-- 0 rows updated → sold out
```

The row lock taken by the `UPDATE` serialises concurrent bookers on that row; the `available > 0` condition is re-checked after the lock is acquired.

### Solution 3 — Pessimistic lock with `SELECT ... FOR UPDATE`

```sql
BEGIN;
SELECT available
FROM   room_inventory
WHERE  room_type_id = 3 AND stay_date = '2026-12-01'
FOR UPDATE;                         -- X lock: other bookers WAIT here

-- application checks available > 0
UPDATE room_inventory SET available = available - 1
WHERE  room_type_id = 3 AND stay_date = '2026-12-01';
INSERT INTO bookings (...) VALUES (...);
COMMIT;                             -- lock released
```

Variants:
- `FOR UPDATE NOWAIT` — fail immediately instead of waiting.
- `FOR UPDATE SKIP LOCKED` — skip rows others hold; great for **job queues** ("give me any free seat/job").

### Solution 4 — Optimistic locking

```sql
SELECT available, version FROM room_inventory WHERE id = 99;   -- available=1, version=17

UPDATE room_inventory
SET    available = available - 1, version = version + 1
WHERE  id = 99 AND version = 17;    -- compare-and-swap
-- 0 rows → someone else changed it → re-read and retry (or report sold out)
```

### Solution 5 — Holds and queues for extreme contention

```
 Flash sale: 100,000 users, 500 rooms
 user ─► [ queue / waiting room ] ─► booking worker (one at a time per room type)
            or
 user ─► "hold" row with expires_at = now() + 10 min ─► pay ─► confirm
                                    └─ expired holds released by a job
```

| Approach | Best when | Watch out for |
|---|---|---|
| Unique constraint | Always (safety net) | Only enforces what you can express as uniqueness |
| Atomic conditional update | Counters / inventory | Hot row under extreme load |
| `SELECT FOR UPDATE` | Multi-step check + write in one transaction | Lock waits, deadlocks, keep transactions short |
| Optimistic version | Low contention | Many retries under high contention |
| Queue / hold | Flash sales, ticketing | More moving parts; hold expiry |

## 6.2 ★ The lock manager: shared vs exclusive locks

The **lock manager** is the database component that grants, queues and releases locks.

| Lock | Also called | Allows holder to | Blocks others from |
|---|---|---|---|
| **S** (shared) | Read lock | Read | Writing |
| **X** (exclusive) | Write lock | Read and write | Reading (with locks) and writing |

**Compatibility matrix:**

| Held ↓ / Requested → | S | X |
|---|---|---|
| **S** | ✓ compatible | ✗ wait |
| **X** | ✗ wait | ✗ wait |

```
 T1 holds S on row 7 ─┐
 T2 requests S        ├─► granted (readers share)
 T3 requests X        └─► waits until T1 and T2 release
```

> With MVCC, **plain reads don't take S locks** at all (they read a snapshot). Locks matter for writes and for explicit locking reads (`FOR SHARE`, `FOR UPDATE`).

### Lock granularity

| Granularity | Concurrency | Overhead | Typical use |
|---|---|---|---|
| **Row** | Highest | Many locks to track | OLTP (InnoDB, PostgreSQL) |
| **Page** | Medium | Medium | Some engines (SQL Server can escalate) |
| **Table** | Lowest | Tiny | DDL, bulk loads, MyISAM |

**Intention locks** (IS, IX) are placed on the **table** when you lock rows inside it, so a request for a full-table lock can see "someone holds row locks here" without scanning every row.

```
 Table accounts: [IX held by T1]
     └── row 7: [X held by T1]
 T2 wants a TABLE X lock → sees IX → waits (no row scan needed)
```

**Lock escalation:** some databases (SQL Server) turn thousands of row locks into one table lock to save memory — which can suddenly block everyone. PostgreSQL and InnoDB don't escalate row locks.

## 6.3 Pessimistic vs optimistic locking

```
 Pessimistic: "Conflicts are likely — lock first, then work."
   lock ─► read ─► modify ─► write ─► unlock

 Optimistic:  "Conflicts are rare — work freely, check at the end."
   read (version v) ─► modify ─► write IF version still v ─► else retry
```

| | Pessimistic | Optimistic |
|---|---|---|
| Mechanism | Locks (`FOR UPDATE`, mutexes) | Version numbers, timestamps, CAS |
| Conflicts | Others **wait** | Loser **retries** |
| Best for | High contention, expensive retries | Low contention, read-mostly, long user "think time" |
| Risks | Deadlocks, lock waits, reduced throughput | Retry storms under contention |
| Example | Bank transfer between two hot accounts | Editing a wiki page, updating a user profile |

**Compare-and-swap (CAS) beyond SQL:**

```python
# Redis: optimistic transaction with WATCH
pipe = r.pipeline()
while True:
    try:
        pipe.watch("stock:42")
        stock = int(pipe.get("stock:42"))
        if stock <= 0:
            break
        pipe.multi()
        pipe.set("stock:42", stock - 1)
        pipe.execute()          # fails if stock:42 changed since WATCH
        break
    except redis.WatchError:
        continue                # retry
```

Also: DynamoDB `ConditionExpression`, etcd transactions on `mod_revision`, HTTP `If-Match` with ETags.

## 6.4 Deadlocks

A **deadlock** is a cycle of transactions each waiting for a lock the next one holds.

```
 T1: lock account A ──► wants account B ─┐
                                          │  waits forever
 T2: lock account B ──► wants account A ─┘
```

```mermaid
flowchart LR
    T1["T1<br/>holds A"] -->|"waits for B"| T2["T2<br/>holds B"]
    T2 -->|"waits for A"| T1
```

| Strategy | How | Notes |
|---|---|---|
| **Detection** | Build a **wait-for graph**, find cycles, abort one victim | PostgreSQL (`deadlock_timeout` then check), InnoDB (immediate detection). App must **retry** the victim |
| **Prevention: lock ordering** | Always acquire locks in a global order (e.g. by ascending account ID) | Simplest, most effective app-level fix |
| **Prevention: wait-die / wound-wait** | Use transaction age to decide who waits and who aborts | Used in some distributed DBs |
| **Timeouts** | Give up after waiting X ms (`lock_timeout`, `innodb_lock_wait_timeout`) | Simple; may abort non-deadlocked slow transactions |
| **Short transactions** | Fewer locks held for less time | Reduces probability |

```python
# Lock ordering for transfers
def transfer(a, b, amount):
    first, second = sorted([a, b])        # always lock lower ID first
    with db.transaction():
        db.execute("SELECT * FROM accounts WHERE id = %s FOR UPDATE", [first])
        db.execute("SELECT * FROM accounts WHERE id = %s FOR UPDATE", [second])
        ...
```

## 6.5 Two-phase locking (2PL)

**2PL** guarantees serializability using locks. Each transaction has two phases:

```
 # locks held
   ▲        ┌────────┐
   │       ╱  lock    ╲  shrinking phase:
   │      ╱   point    ╲ release only, never acquire
   │     ╱              ╲
   │ growing phase:      ╲
   │ acquire only         ╲
   └─────────────────────────────► time
```

- **Growing phase:** acquire locks, never release.
- **Shrinking phase:** release locks, never acquire.
- **Strict 2PL** (what databases actually do): hold all **X** locks until commit/abort → no other transaction can read uncommitted data (no cascading aborts). **Strong strict 2PL / rigorous** holds S locks until commit too.
- To prevent phantoms, 2PL also needs **predicate or range locks** (InnoDB's next-key / gap locks).

> **2PL ≠ 2PC.** 2PL is a **locking** protocol inside one database (serializability). 2PC is a **commit** protocol across databases (atomicity).

| | 2PL | MVCC + SSI |
|---|---|---|
| Readers block writers? | Yes (S vs X) | No |
| Conflict handling | Wait (and deadlocks) | Abort and retry |
| Throughput under contention | Can collapse from waiting | Can collapse from retries |

## 6.6 Distributed locks (Redis / Redlock, ZooKeeper) and their pitfalls

When multiple **services/machines** must coordinate (e.g. "only one worker processes this invoice"), you need a lock outside a single database.

### Redis single-instance lock

```bash
SET lock:invoice:42 <random_token> NX PX 30000   # acquire: only if not exists, 30 s TTL
```

```lua
-- release: only if we still own it (atomic Lua script)
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

- `NX` = only one client gets it; `PX` = auto-expire if the holder dies.
- The random token prevents deleting **someone else's** lock after yours expired.

### Redlock

Acquire the lock on a **majority of N independent Redis masters** (e.g. 3 of 5) within a time limit; the lock is valid for `TTL − elapsed time − clock drift`.

### ZooKeeper / etcd

- Create an **ephemeral sequential** znode under `/locks/invoice-42`. The lowest sequence number holds the lock; others **watch** the node just before theirs.
- Ephemeral nodes disappear when the client's **session** dies → automatic release.
- Built on consensus (ZAB / Raft) → linearizable, survives node failures.

### ★ Pitfalls

```mermaid
sequenceDiagram
    participant C1 as Client 1
    participant L as Lock service
    participant S as Storage
    participant C2 as Client 2
    C1->>L: acquire lock (TTL 10 s)
    L-->>C1: OK
    Note over C1: long GC pause (15 s)
    Note over L: lock expires
    C2->>L: acquire lock
    L-->>C2: OK
    C2->>S: write
    C1->>S: write (thinks it still holds the lock) ✗
```

| Pitfall | Explanation | Mitigation |
|---|---|---|
| **Process pauses** | GC pauses, VM freezes or swapping can outlast the TTL; the client doesn't know its lock expired | **Fencing tokens** |
| **Clock drift** | Redlock's safety depends on clocks progressing at similar rates | Use consensus-based systems for correctness-critical locks |
| **Network delays** | A write can arrive at storage long after the lock expired | Fencing tokens |
| **Failover** | Redis replication is async; a new master may not know about the lock | Redlock (majority) or ZooKeeper/etcd |
| **Lock held forever** | Holder crashes without a TTL | Always set a TTL / use ephemeral sessions |

**Fencing tokens:**

```
 Lock service hands out a monotonically increasing token with each lock grant.
 C1 gets token 33 → pauses
 C2 gets token 34 → writes to storage with token 34 (storage remembers 34)
 C1 wakes up → writes with token 33 → storage REJECTS (33 < 34) ✓
```

ZooKeeper's `zxid` or znode version, and etcd's revision, work as fencing tokens. Redis locks don't provide one natively.

> **Rule of thumb:** use Redis locks for **efficiency** (avoid duplicate work; occasional double execution is harmless). For **correctness** (money, inventory), use a consensus-based lock **with fencing tokens**, or better, rely on the **database's own constraints and transactions**.

---

# 7. Scaling Writes

## 7.1 Vertical vs horizontal scaling

```
 Vertical (scale up)                 Horizontal (scale out)
 ┌──────────────┐                    ┌────┐ ┌────┐ ┌────┐ ┌────┐
 │  BIGGER BOX  │                    │ S1 │ │ S2 │ │ S3 │ │ S4 │
 │ 128 cores    │                    └────┘ └────┘ └────┘ └────┘
 │ 2 TB RAM     │                     each holds a slice of the data
 │ fast NVMe    │
 └──────────────┘
```

| | Vertical | Horizontal |
|---|---|---|
| How | Faster CPU, more RAM, NVMe, more IOPS | More machines, each with part of the data |
| Pros | No code changes; transactions and joins stay simple | Near-unlimited write capacity; fault isolation |
| Cons | Hardware ceiling; expensive at the top end; single point of failure | Cross-shard queries/transactions; rebalancing; operational complexity |
| When | **First** — a tuned single PostgreSQL on NVMe can do tens of thousands of writes/s | When one machine's write capacity, storage or blast radius is exceeded |

> **Read replicas don't scale writes.** Every replica must apply every write. Only **partitioning** spreads writes.

## 7.2 Sharding / partitioning

**Sharding** splits data across machines by a **shard key**; each shard owns a subset of keys and handles their writes.

### Hash vs range partitioning

```
 Hash partitioning: shard = hash(user_id) mod 4
   user 17 → hash → shard 1      user 18 → hash → shard 3
   ✓ even spread   ✗ range queries hit every shard

 Range partitioning: shard by key ranges
   [A–F] → S1   [G–M] → S2   [N–S] → S3   [T–Z] → S4
   ✓ efficient range scans   ✗ hot spots (e.g. timestamps → all writes hit the newest range)
```

| | Hash | Range |
|---|---|---|
| Distribution | Even (if the key has high cardinality) | Depends on data; can be skewed |
| Range queries | Scatter to all shards | Efficient (one or few shards) |
| Hot spots | Only from hot **keys** | Sequential keys (time, auto-increment) create a hot **tail** |
| Examples | Cassandra, DynamoDB, Redis Cluster | HBase, Bigtable, MongoDB ranged, CockroachDB, Spanner (split automatically) |

**Directory-based** sharding keeps a lookup table `key → shard`; most flexible, but the directory must be highly available.

### Choosing a shard key

| Good shard key | Why |
|---|---|
| High cardinality | Many distinct values to spread across shards |
| Even write distribution | No single value receives most writes |
| Matches the main access pattern | Common queries hit one shard |
| Rarely changes | Moving a row between shards is expensive |

| Example | Good key | Bad key |
|---|---|---|
| Chat messages | `conversation_id` | `created_at` (all writes go to "now") |
| IoT readings | `device_id` (+ time bucket) | `country` (few values, very skewed) |
| Orders | `customer_id` or `order_id` | `status` (3 values) |
| Multi-tenant SaaS | `tenant_id` (beware giant tenants) | `plan_type` |

### Hot spots

```
 hash(celebrity_id) → shard 3
 shard 1: ▁▁  shard 2: ▁▁  shard 3: ███████████  shard 4: ▁▁
```

Causes: a celebrity account, a viral post, a single giant tenant, time-ordered keys. Fixes are covered in §12, Q7.

## 7.3 Replication: leader-follower, multi-leader, leaderless

### Leader-follower (single leader)

```mermaid
flowchart LR
    C["Writes"] --> L["Leader"]
    L -->|"replication log"| F1["Follower 1"]
    L --> F2["Follower 2"]
    R["Reads"] --> F1 & F2 & L
```

| Mode | Leader waits for | Trade-off |
|---|---|---|
| **Synchronous** | Follower confirms before acknowledging the client | No data loss on failover, but higher latency; a slow follower stalls writes |
| **Asynchronous** | Nobody | Fast, but committed writes can be lost if the leader dies before shipping them |
| **Semi-synchronous** | At least 1 follower | Common compromise (MySQL semi-sync, PostgreSQL `synchronous_standby_names` with ANY 1) |

- All writes go through **one** node → no write conflicts, but the leader's capacity is the write ceiling (per shard).
- **Failover** risks: lost async writes, **split brain** (two leaders) — needs fencing / consensus.
- Used by: PostgreSQL, MySQL, MongoDB replica sets, Kafka partitions (one leader per partition).

### Multi-leader

```
 Region EU: Leader A ◄────── async ──────► Leader B :Region US
   ▲ local writes                             ▲ local writes
```

- Each region accepts writes locally → low write latency, survives region outages.
- **Write conflicts** are inevitable (same row changed in two regions) → need conflict resolution (§7.6).
- Used by: multi-region active-active setups, CouchDB, collaborative/offline apps (each device is a "leader").

### Leaderless (Dynamo-style)

```mermaid
flowchart LR
    C["Client / coordinator"] -->|"write"| N1["Node 1 ✓"]
    C -->|"write"| N2["Node 2 ✓"]
    C -->|"write"| N3["Node 3 ✗ (down)"]
    N1 -. "hinted handoff / read repair / anti-entropy" .-> N3
```

- The client (or any coordinator node) writes to **several replicas** and waits for **W** acknowledgements.
- Repair mechanisms: **read repair** (fix stale replicas during reads), **hinted handoff** (another node stores the write for a down node and forwards it later), **anti-entropy** (background Merkle-tree comparison).
- Used by: Cassandra, ScyllaDB, Riak, DynamoDB (internally).

| | Single leader | Multi-leader | Leaderless |
|---|---|---|---|
| Write scaling | One node per shard | One per region | Any replica |
| Conflicts | None | Yes | Yes (concurrent writes) |
| Failover | Needed | Partial | Not needed |
| Consistency | Strong possible | Eventual | Tunable (quorums) |

## 7.4 Quorum writes (W + R > N)

- **N** = number of replicas per key
- **W** = replicas that must acknowledge a write
- **R** = replicas that must answer a read

**If W + R > N, every read set overlaps every write set**, so at least one replica in any read has the latest write.

```
 N = 3 replicas: [A] [B] [C]

 Write with W = 2:  [A ✓] [B ✓] [C  ]      latest value on A, B
 Read  with R = 2:  [A  ] [B ✓] [C ✓]      overlaps at B → sees latest ✓
 W + R = 4 > 3
```

| Config (N=3) | W | R | Behaviour |
|---|---|---|---|
| Balanced | 2 | 2 | Overlap; tolerates 1 node down for reads and writes |
| Fast writes | 1 | 3 | Writes fast; reads must hit all replicas |
| Fast reads | 3 | 1 | Writes need all replicas (any down node blocks writes) |
| Eventual | 1 | 1 | W + R = 2 ≤ 3 → may read stale data; fastest |

**Cassandra example:** RF = 3, writes at `QUORUM` (2) + reads at `QUORUM` (2) → 2 + 2 > 3.

> **Caveats:** quorums don't give full linearizability on their own. Sloppy quorums (writing to non-home nodes during failures), concurrent writes resolved by last-write-wins, and partially failed writes can still produce surprising reads.

## 7.5 Consistent hashing

**Problem with `hash(key) mod N`:** change N from 4 to 5 and almost **every key moves** to a different server.

```
 hash(k) mod 4 = 1  →  hash(k) mod 5 = 3     (~80 % of keys move ✗)
```

**Consistent hashing:** place servers and keys on a **ring** of hash values; each key belongs to the **next server clockwise**.

```
                    0 / 2³²
                  ●  Node A
            k1 •           • k2
         Node D ●             ● Node B
            k4 •           • k3
                  ●  Node C

 k1 → Node A (next clockwise)     Add Node E between A and B:
 k2 → Node B                      only keys between A and E move to E
```

- Adding/removing a node moves only **~1/N** of the keys (its neighbour's range).
- **Virtual nodes (vnodes):** each physical server owns many small points on the ring (e.g. 100–256) → smoother distribution and faster rebuilds when a node dies (many nodes share the recovery load).
- Used by: Cassandra, DynamoDB, Riak, memcached clients, CDNs, load balancers. (Redis Cluster uses a related idea: 16,384 fixed **hash slots** assigned to nodes.)

## 7.6 Write conflicts and conflict resolution

Conflicts happen when two writes to the same key are **concurrent** (neither saw the other) in multi-leader or leaderless systems.

```
 User edits title on phone (offline):  title = "Trip to Rome"
 User edits title on laptop:           title = "Rome 2026"
 Both sync → which one wins?
```

### Last-write-wins (LWW)

Attach a timestamp; the highest timestamp wins.

- ✓ Simple, always converges.
- ✗ **Silently drops** the other write. Clock skew can make an older write "win".
- Fine for caches, sensor readings, "last known location". Bad for counters, carts, money.

### Vector clocks (version vectors)

Each replica keeps a counter; a write carries a vector of counters. Comparing vectors tells you whether one write **happened before** another or they're **concurrent**.

```
 Start:        {A:0, B:0}
 A writes:     {A:1, B:0}  "Trip to Rome"
 B writes (without seeing A's write):
               {A:0, B:1}  "Rome 2026"

 Compare {A:1,B:0} vs {A:0,B:1}: neither ≥ the other → CONCURRENT
 → keep both as "siblings" and let the app/user merge
 Merged write: {A:1, B:1}  "Rome 2026 trip" (dominates both)
```

| Comparison | Meaning |
|---|---|
| V1 ≤ V2 for every entry | V1 happened before V2 → V2 wins |
| Some entries bigger, some smaller | Concurrent → conflict |

### CRDTs (Conflict-free Replicated Data Types)

Data types designed so that **merging in any order gives the same result** (commutative, associative, idempotent merges). No coordination needed.

| CRDT | How it works | Use case |
|---|---|---|
| **G-Counter** | Each replica counts its own increments; value = sum | Likes, views |
| **PN-Counter** | Two G-counters: increments and decrements | Stock levels (approx.), votes |
| **G-Set / OR-Set** | Add-only set / add-and-remove set with unique tags | Shopping carts, tags |
| **LWW-Register** | Value + timestamp | Profile fields |
| **RGA / sequence CRDTs** | Ordered lists with unique IDs per element | Collaborative text editing |

```
 G-Counter for "likes", 3 replicas:
 A: {A:5, B:0, C:0}   B: {A:0, B:3, C:0}   C: {A:0, B:0, C:2}
 Merge = element-wise max → {A:5, B:3, C:2} → value = 10 (same on every replica)
```

Used by: Riak data types, Redis Enterprise (active-active), Automerge/Yjs (collaborative editors), Figma-style multiplayer.

### Other strategies

- **Application-level merge** (e.g. union of shopping-cart items).
- **Avoid conflicts:** route all writes for a given key to one "home" leader/region.
- **Operational transformation** (Google Docs) for text.

---

# 8. Performance Optimization Techniques

## 8.1 Batching and bulk inserts

Each write has a fixed overhead (network round trip, parsing, transaction, fsync). **Batching** spreads that overhead across many rows.

```
 Row by row:   [RTT+parse+fsync] row1  [RTT+parse+fsync] row2  … × 10,000
 Batched:      [RTT+parse+fsync] rows 1–10,000
```

**Worked example:**

```
 Per-insert overhead ≈ 1 ms (RTT 0.5 ms + commit/fsync 0.5 ms)
 10,000 single inserts, each its own transaction   ≈ 10,000 ms = 10 s
 1 transaction with 10 batches of 1,000-row inserts ≈ 10 × ~5 ms ≈ 50 ms
 → ~200× faster
```

```sql
-- Multi-row insert
INSERT INTO events (id, type, ts) VALUES
  (1, 'click', now()), (2, 'view', now()), (3, 'click', now());

-- PostgreSQL bulk load (fastest)
COPY events (id, type, ts) FROM '/data/events.csv' WITH (FORMAT csv);
```

| Tip | Why |
|---|---|
| Batch 100–10,000 rows | Diminishing returns beyond; huge batches hold locks longer |
| One transaction per batch | One fsync per batch |
| Drop/disable non-critical indexes during huge loads, rebuild after | Index maintenance is often the main cost |
| Kafka producer `linger.ms` + `batch.size` | Collects messages into batches before sending |
| Trade-off | Batching adds a little **latency** (waiting to fill a batch) for much higher **throughput** |

## 8.2 Write buffering and write-behind (write-back) caching

Accept writes into a fast buffer (memory/cache) and flush them to the database **asynchronously** in batches.

```mermaid
flowchart LR
    A["App"] -->|"write (fast ack)"| C["Cache / buffer<br/>(Redis, in-memory)"]
    C -->|"async batch flush<br/>every N ms or N items"| DB[("Database")]
```

```
 1,000 "page view" increments/s for the same page
 Write-back: Redis INCR in memory → flush total to DB every 10 s
 DB writes: 1,000/s → 0.1/s
```

| ✓ | ✗ |
|---|---|
| Very low write latency | **Data loss** if the buffer dies before flushing |
| Absorbs bursts | DB is temporarily behind (stale for other readers) |
| Coalesces repeated updates to the same key | More complex failure handling and ordering |

Use for: counters, view tracking, metrics, leaderboards, session activity. Avoid for: payments, orders.

## 8.3 Write-through vs write-around vs write-back

| Strategy | Write goes to | Read after write | Pros | Cons |
|---|---|---|---|---|
| **Write-through** | Cache **and** DB synchronously | Cache hit | Cache always fresh; no loss | Higher write latency; caches data that may never be read |
| **Write-around** | DB only (cache skipped/invalidated) | Cache miss first | Avoids filling the cache with write-once data | First read is slow |
| **Write-back (write-behind)** | Cache only; DB later | Cache hit | Fastest writes; coalescing | Risk of loss; complexity |

```
 Write-through:  App ─► Cache ─► DB   (both, then ack)
 Write-around:   App ─────────► DB    (cache invalidated / untouched)
 Write-back:     App ─► Cache  ··(later)··► DB
```

> **For write-intensive systems:** write-around is common for write-once data (logs, events — rarely re-read soon). Write-back is common for hot counters. Write-through suits read-after-write-heavy data (user profiles).

## 8.4 Async writes and queues

Put a **queue/log** between the request and the slow work.

```mermaid
flowchart LR
    U["API request"] --> API["API server<br/>validate + enqueue"]
    API -->|"202 Accepted"| U
    API --> Q["Queue / Kafka"]
    Q --> W1["Worker 1"] & W2["Worker 2"] & W3["Worker 3"]
    W1 & W2 & W3 --> DB[("Database")]
```

| Benefit | Explanation |
|---|---|
| **Load levelling** | A spike of 50 K writes/s is absorbed by the queue; workers drain at a steady 10 K/s |
| **Decoupling** | The API stays up even if the DB is slow or down |
| **Batching** | Workers write in bulk |
| **Retries** | Failed messages are retried; poison messages go to a DLQ (§11.4) |

| Cost | Explanation |
|---|---|
| Eventual consistency | The write isn't visible immediately ("your order is being processed") |
| Duplicates | At-least-once delivery → consumers must be **idempotent** |
| Ordering | Only guaranteed per partition/queue |

## 8.5 Denormalization and index trade-offs

**Every index is another data structure to update on every insert/update/delete.**

```
 INSERT INTO orders …  with 6 indexes
   = 1 heap/clustered write + 6 index writes (+ WAL for each)
```

| Indexes on a table | Relative insert throughput (illustrative) |
|---|---|
| 0 (heap only) | 100 % |
| 1 (primary key) | ~80 % |
| 3 | ~50 % |
| 6 | ~30 % |

**Guidelines for write-heavy tables:**
- Keep only indexes that serve **real, frequent** queries; drop unused ones (check `pg_stat_user_indexes`).
- Use **sequential primary keys** to append at the right edge of the B-tree.
- Consider **partial indexes** (`WHERE status = 'PENDING'`) to index only the hot subset.
- Move heavy querying to a **separate read store** (search index, warehouse) fed asynchronously (CDC, §9.8).

**Denormalization:**

| | Normalised | Denormalised |
|---|---|---|
| Writes | One place per fact → small, simple writes | One fact copied to many places → **fan-out writes** |
| Reads | Joins | Fast single-table reads |
| Consistency | Easy | Copies can drift; need async updates |

> In write-heavy systems, **normalise the write path** and **build denormalised read views asynchronously** (this is the core idea of CQRS, §9.4).

## 8.6 Connection pooling

Opening a DB connection is expensive (TCP + TLS + authentication + server-side process/thread). PostgreSQL forks a **process per connection** (several MB of memory each).

```
 Without pooling:  2,000 app threads ─► 2,000 DB connections ─► DB thrashes
 With pooling:     2,000 app threads ─► pool (50) ─► 50 DB connections ✓
```

```mermaid
flowchart LR
    A1["App instance 1"] & A2["App instance 2"] & A3["App instance N"] --> P["Pooler<br/>(PgBouncer / HikariCP / RDS Proxy)"]
    P --> DB[("PostgreSQL<br/>~50–200 connections")]
```

| Tip | Detail |
|---|---|
| Size the pool small | A useful starting point: connections ≈ (CPU cores × 2) + effective disk spindles. More connections ≠ more throughput; they fight for locks and CPU |
| Use a server-side pooler | PgBouncer in **transaction mode** multiplexes thousands of clients onto few connections |
| Keep transactions short | A connection held during slow network calls blocks others |
| Set timeouts | Acquisition timeout, idle timeout, statement timeout |

---

# 9. Streaming and Real-Time Data Writing

## 9.1 ★ Streaming ingestion: Kafka, Kinesis, Pulsar

A streaming platform is a **distributed, durable, partitioned, append-only log**. Producers append; consumers read at their own pace and keep track of their position (offset).

### Kafka architecture

```mermaid
flowchart LR
    P1["Producer"] & P2["Producer"] --> T
    subgraph T["Topic: events (3 partitions, RF=3)"]
        direction TB
        PA["Partition 0: leader on Broker 1"]
        PB["Partition 1: leader on Broker 2"]
        PC["Partition 2: leader on Broker 3"]
    end
    T --> CG1["Consumer group A<br/>(analytics)"]
    T --> CG2["Consumer group B<br/>(storage writer)"]
```

```
 Partition 0:  [0][1][2][3][4][5][6][7] ◄── producers append
                         ▲           ▲
             group A offset=3   group B offset=7
 Each partition = ordered, immutable log. Consumers track their own offsets.
```

| Concept | Meaning |
|---|---|
| **Topic** | Named stream of records |
| **Partition** | Unit of parallelism and ordering. Order is guaranteed **only within a partition** |
| **Key** | `hash(key) mod #partitions` picks the partition → all events for a key stay in order |
| **Offset** | Position of a record in a partition |
| **Consumer group** | Partitions are divided among the group's consumers; max useful consumers = #partitions |
| **Replication** | Each partition has a leader + followers; the **ISR** (in-sync replicas) set can take over |
| **Retention** | Keep data for X days / X GB, or **log compaction** (keep latest value per key) |

**Why Kafka handles massive write rates:**
- **Sequential appends** to segment files, no random I/O.
- Relies on the **OS page cache**; serves consumers with **zero-copy** (`sendfile`).
- **Batching + compression** at the producer (lz4, zstd).
- **Partitioning** spreads load over many brokers and disks.

**Durable producer settings:**

```properties
acks=all                     # wait for all in-sync replicas
min.insync.replicas=2        # (topic/broker) at least 2 replicas must have it
enable.idempotence=true      # no duplicates from producer retries
linger.ms=5                  # wait up to 5 ms to fill a batch
batch.size=65536
compression.type=lz4
```

### Kinesis and Pulsar

| | **Kafka** | **AWS Kinesis Data Streams** | **Apache Pulsar** |
|---|---|---|---|
| Model | Brokers store partitions | Managed shards | Stateless brokers + **BookKeeper** storage (segments) |
| Unit of scale | Partition | Shard (≈ 1 MB/s or 1,000 records/s write; 2 MB/s read) | Partition (segments spread across bookies) |
| Operations | Self-managed or MSK / Confluent | Fully managed | Self-managed or managed |
| Retention | Configurable, unlimited with tiered storage | 24 h default, up to 365 days | Tiered storage built in |
| Strengths | Ecosystem (Connect, Streams), throughput | No ops, AWS integration | Multi-tenancy, geo-replication, queue + stream in one |

## 9.2 Message queues vs event logs

```
 Message queue (RabbitMQ, SQS):          Event log (Kafka, Kinesis, Pulsar):
 [m1][m2][m3] ─► consumer takes m1        [e1][e2][e3][e4] … kept for days
                 m1 DELETED after ack     consumer A at e2, consumer B at e4
                                          any consumer can re-read from e1
```

| | Message queue | Event log |
|---|---|---|
| After consumption | Message removed | Record stays (retention) |
| Consumers | Compete for messages (work distribution) | Each group reads **all** records independently |
| Replay | No | **Yes** (rewind offsets) |
| Ordering | Usually per queue, weaker with competing consumers | Strict per partition |
| Per-message features | Routing, priorities, delays, per-message ack | Mostly offset-based |
| Best for | Task/job queues, RPC-style work | Event streaming, multiple downstream systems, audit, rebuilding state |

## 9.3 Event sourcing

Store **every change as an immutable event** instead of only the current state. Current state = replay (fold) of events.

```
 Traditional:  accounts: { id: 1, balance: 70 }        (history lost)

 Event sourced: account-1 events
   1. AccountOpened   { balance: 0 }
   2. MoneyDeposited  { amount: 100 }
   3. MoneyWithdrawn  { amount: 30 }
   → replay → balance = 70
```

| ✓ Benefits | ✗ Costs |
|---|---|
| Full audit trail (finance, compliance) | Querying current state needs projections |
| Append-only → great write performance | Event schema evolution (versioning) |
| Rebuild state or new views by replaying | Replaying long histories is slow → **snapshots** |
| Time travel / debugging ("what was the state at 3 pm?") | Eventual consistency of read views |

## 9.4 CQRS (Command Query Responsibility Segregation)

Use **different models (and often different stores) for writes and reads**.

```mermaid
flowchart LR
    U["User"] -->|"commands (writes)"| CM["Command side<br/>validate, append"]
    CM --> WS[("Write store<br/>(normalised DB or event store)")]
    WS -->|"events / CDC"| PR["Projector"]
    PR --> RS1[("Read view: search index")]
    PR --> RS2[("Read view: dashboard table")]
    U -->|"queries (reads)"| RS1 & RS2
```

- The **write side** stays small, normalised and fast.
- **Read sides** are denormalised for each query pattern (Elasticsearch, Redis, column store).
- Each side scales independently.
- Read views are **eventually consistent** with the write side.
- CQRS pairs naturally with event sourcing but doesn't require it.

## 9.5 Delivery semantics

| Semantics | Producer/consumer behaviour | Outcome | Example use |
|---|---|---|---|
| **At-most-once** | Send once, don't retry; consumer commits offset **before** processing | May **lose** messages, never duplicates | Metrics where a gap is OK |
| **At-least-once** | Retry until acknowledged; consumer commits offset **after** processing | **Never loses**, may duplicate | Default for most pipelines |
| **Exactly-once** | Effect happens once | No loss, no duplicate effects | Payments, billing, counts |

```
 At-least-once consumer:
   read msg ─► process (write DB) ─► ✗ crash before committing offset
   restart  ─► read SAME msg again ─► process again (duplicate!)
```

**How "exactly-once" is achieved in practice:**

1. **At-least-once delivery + idempotent consumer** (most common):

```sql
-- Consumer records processed message IDs in the same transaction as the effect
BEGIN;
INSERT INTO processed_messages (message_id) VALUES ('evt-981');  -- unique
UPDATE accounts SET balance = balance + 50 WHERE id = 7;
COMMIT;
-- A redelivered evt-981 fails the unique insert → skip
```

2. **Kafka exactly-once semantics (EOS):** idempotent producer (sequence numbers per partition) + **transactions** that atomically write output records **and** commit consumer offsets; downstream consumers use `isolation.level=read_committed`. This covers **Kafka → Kafka** pipelines (Kafka Streams, Flink).

3. **Transactional sinks:** store the consumer offset in the **same database transaction** as the result.

> **Interview phrase:** "Exactly-once *delivery* is impossible over an unreliable network; exactly-once *processing* is achieved with at-least-once delivery plus idempotence or transactions."

## 9.6 Backpressure and rate limiting

**Backpressure:** a slow consumer signals upstream to slow down, instead of being overwhelmed.

```
 Producer 50K/s ─► [ buffer ████████████ FULL ] ─► Consumer 10K/s
                    options: block producer · drop · buffer to disk · scale consumers
```

| Strategy | How | Trade-off |
|---|---|---|
| **Block / slow producer** | Bounded queue; `put()` blocks when full; TCP flow control; reactive streams `request(n)` | Latency increases upstream |
| **Buffer** | Durable log (Kafka) absorbs bursts; consumer lag grows | Needs disk; data arrives late |
| **Drop / sample** | Drop low-priority data (debug logs, extra metrics) | Data loss (deliberate) |
| **Scale out** | Add consumers/partitions (autoscale on lag) | Cost; limited by #partitions |
| **Load shedding** | Return `503` / `429` at the edge | Some requests fail fast instead of everyone failing slowly |

**Rate limiting algorithms:**

| Algorithm | Idea | Allows bursts? |
|---|---|---|
| **Token bucket** | Tokens refill at rate r up to capacity b; each request takes a token | Yes (up to b) |
| **Leaky bucket** | Requests leave the queue at a constant rate | No — smooths output |
| **Fixed window** | Count per minute | Burst at window edges |
| **Sliding window log / counter** | Count over a rolling window | Accurate, a bit more memory |

```
 Token bucket: capacity 100, refill 10 tokens/s
 ┌──────────────┐  +10/s
 │ ●●●●●●●●●●   │ ◄──────  request takes 1 token; empty → 429 Too Many Requests
 └──────────────┘
```

## 9.7 Stream processing (Flink, Spark Streaming)

Process events **continuously as they arrive** (filter, enrich, aggregate, join) instead of in nightly batches.

```mermaid
flowchart LR
    K["Kafka: clicks"] --> F["Flink job<br/>• filter bots<br/>• enrich with user data<br/>• 1-min windowed counts"]
    F --> O1[("ClickHouse / TSDB")]
    F --> O2["Kafka: alerts"]
```

| Concept | Meaning |
|---|---|
| **Event time vs processing time** | When it happened vs when we saw it (late/out-of-order events) |
| **Windows** | Tumbling (fixed, non-overlapping), sliding (overlapping), session (gap-based) |
| **Watermarks** | "We've probably seen all events up to time T" → windows can close |
| **State** | Counts, joins kept in local state (RocksDB in Flink) |
| **Checkpoints** | Periodic consistent snapshots of state + source offsets → exactly-once state after failure |

```
 Tumbling 1-minute windows:
 |── 12:00–12:01 ──|── 12:01–12:02 ──|── 12:02–12:03 ──|
    count = 4,120     count = 3,987      count = 4,410
```

| | **Apache Flink** | **Spark Structured Streaming** | **Kafka Streams** |
|---|---|---|---|
| Model | True record-at-a-time streaming | Micro-batches (plus a continuous mode) | Library inside your app |
| Latency | Milliseconds | ~100 ms – seconds | Milliseconds |
| Strength | Event-time, large state, exactly-once | Unified batch + streaming, ecosystem | No separate cluster; Kafka-native |

## 9.8 Time-series databases (InfluxDB, TimescaleDB)

Time-series data = **append-mostly** measurements with timestamps: metrics, IoT, stock ticks.

```
 measurement: cpu   tags: host=web-1, region=eu   fields: usage=73.2   time: 12:00:01
 measurement: cpu   tags: host=web-1, region=eu   fields: usage=74.0   time: 12:00:11
```

| Optimisation | Why it suits heavy writes |
|---|---|
| Append-optimised storage (LSM-like TSM in InfluxDB; time-partitioned chunks in TimescaleDB) | Writes always go to the newest time range |
| **Columnar compression** (delta-of-delta timestamps, Gorilla/XOR floats) | 10–20× smaller storage |
| **Time partitioning** | Old chunks are immutable; queries prune by time range |
| **Retention policies** | Drop whole old partitions (cheap) instead of row-by-row deletes |
| **Downsampling / continuous aggregates** | Keep raw data 7 days, 1-minute averages 90 days, hourly forever |

| | **InfluxDB** | **TimescaleDB** |
|---|---|---|
| Built on | Purpose-built engine | PostgreSQL extension (**hypertables** auto-partitioned into chunks) |
| Query | InfluxQL / Flux / SQL (v3) | Full SQL + joins with relational tables |
| Pick when | Pure metrics, simple ops | You want SQL, joins, PostgreSQL tooling |

Others: Prometheus (metrics, pull-based), ClickHouse (columnar analytics), QuestDB, Amazon Timestream.

**Watch out for high cardinality:** a tag like `user_id` with millions of values explodes the number of series and the index size.

## 9.9 Change Data Capture (CDC)

**CDC** streams every committed change (insert/update/delete) from a database's **transaction log** to other systems.

```mermaid
flowchart LR
    APP["App"] -->|"normal writes"| DB[("PostgreSQL / MySQL")]
    DB -->|"WAL / binlog"| DBZ["Debezium<br/>(Kafka Connect)"]
    DBZ --> K["Kafka topic<br/>db.orders"]
    K --> ES[("Elasticsearch")]
    K --> DW[("Data warehouse")]
    K --> C["Cache invalidation"]
```

```json
{ "op": "u", "before": {"id": 7, "status": "PENDING"},
  "after":  {"id": 7, "status": "PAID"}, "ts_ms": 1764000000000 }
```

| ✓ Why use CDC | ✗ Watch out |
|---|---|
| No **dual writes** from the app (writing to DB and Kafka separately can diverge) | Schema changes must be handled |
| Captures **every** change, in commit order | Replication slots retain WAL if the consumer stops → disk fills |
| Low overhead (reads the log, not the tables) | Initial snapshot of large tables |
| Feeds search, caches, warehouses, microservices | Exposes internal schema unless you use the outbox pattern (§10.5) |

Tools: **Debezium**, AWS DMS, Maxwell (MySQL), PostgreSQL logical replication.

---

# 10. Distributed Systems Trade-offs

## 10.1 CAP theorem and PACELC

**CAP:** during a **network partition**, a distributed system must choose between **Consistency** (every read sees the latest write, or errors) and **Availability** (every request gets a non-error response, possibly stale).

```
 ┌──────────┐   network partition   ┌──────────┐
 │ Node A   │ ───────── ✗ ───────── │ Node B   │
 │ bal=100  │                       │ bal=50   │ (latest)
 └──────────┘                       └──────────┘
 Client reads from A:
   CP → "error, can't confirm latest"     (banks, inventory, locks)
   AP → "balance = 100" (stale)           (feeds, carts, likes)
```

- Partitions happen in real networks, so **P isn't optional** — the real choice is **CP vs AP during a partition**.

**PACELC** extends CAP: **if Partition → A or C; Else (normal operation) → Latency or Consistency.**

| System | During partition (PAC) | Normally (ELC) |
|---|---|---|
| Cassandra, DynamoDB (default) | **PA** — stay available | **EL** — low latency, eventual consistency |
| Spanner, CockroachDB | **PC** — refuse rather than be inconsistent | **EC** — pay latency for consistency |
| MongoDB (majority writes/reads) | PC | EC |
| Single-leader PostgreSQL + async replicas | Failover may lose writes | EL for replica reads |

## 10.2 Strong vs eventual consistency

| Model | Guarantee | Example |
|---|---|---|
| **Linearizable (strong)** | Behaves like one copy; once a write is acknowledged, every later read sees it | Spanner, etcd, ZooKeeper, single-leader reads |
| **Sequential** | Everyone sees operations in the same order | — |
| **Causal** | Causally related ops are seen in order (a reply never appears before its question) | MongoDB causal sessions |
| **Read-your-writes** | You always see your own writes | Route a user's reads to the leader after they write |
| **Monotonic reads** | You never see time go backwards | Pin a user to one replica |
| **Eventual** | If writes stop, all replicas converge eventually | DNS, Cassandra at `ONE`, S3 replication across regions |

```
 Eventual consistency timeline:
 t0: write X=2 to node A
 t1: read from B → X=1 (stale)     ◄── "inconsistency window"
 t2: replication arrives at B
 t3: read from B → X=2 ✓
```

> **Write-intensive tip:** eventual consistency lets you accept writes anywhere, fast. Use **strong** consistency only for data where staleness causes real harm (balances, inventory, uniqueness).

## 10.3 BASE vs ACID

| | **ACID** | **BASE** |
|---|---|---|
| Stands for | Atomicity, Consistency, Isolation, Durability | **B**asically **A**vailable, **S**oft state, **E**ventually consistent |
| Priority | Correctness | Availability and scale |
| Consistency | Strong, immediate | Eventual |
| Typical systems | PostgreSQL, MySQL, Oracle, Spanner | Cassandra, DynamoDB, Riak, many NoSQL stores |
| Good for | Payments, orders, inventory | Feeds, likes, analytics, logs, sessions |

> Real systems mix both: an **ACID core** (money, orders) with **BASE** around it (feeds, search, analytics), connected by events.

## 10.4 Saga pattern (alternative to distributed transactions)

A **saga** is a sequence of **local transactions**, one per service. If a step fails, earlier steps are undone with **compensating transactions**.

```
 Book a trip:
  T1 Reserve hotel ─► T2 Reserve flight ─► T3 Charge card ✗ fails
                                               │
  C1 Cancel hotel ◄─ C2 Cancel flight ◄────────┘ compensations run in reverse
```

### Orchestration

```mermaid
sequenceDiagram
    participant O as Saga orchestrator
    participant H as Hotel svc
    participant F as Flight svc
    participant P as Payment svc
    O->>H: Reserve hotel
    H-->>O: OK
    O->>F: Reserve flight
    F-->>O: OK
    O->>P: Charge card
    P-->>O: FAILED
    O->>F: Cancel flight (compensate)
    O->>H: Cancel hotel (compensate)
```

### Choreography

```
 OrderCreated ─► Payment svc ─► PaymentCompleted ─► Inventory svc ─► StockReserved ─► Shipping svc
                      │
                      └─► PaymentFailed ─► Order svc marks order CANCELLED
```

| | Orchestration | Choreography |
|---|---|---|
| Control | Central coordinator | Services react to each other's events |
| Visibility | Easy to see the whole flow | Flow is spread across services |
| Coupling | Orchestrator knows every step | Looser, but harder to change safely |
| Good for | Complex flows with many steps | Simple flows with few services |

**Saga vs 2PC:**

| | 2PC | Saga |
|---|---|---|
| Isolation | Full (locks held) | **None** between steps — others may see intermediate states |
| Blocking | Yes (coordinator failure) | No |
| Availability / scale | Low | High |
| Undo | Automatic rollback | You write **compensating actions** (which must be idempotent and retryable) |

Some actions can't be truly undone (an email was sent) → compensate semantically ("send a correction"), or put irreversible steps **last**.

## 10.5 Outbox pattern

**The dual-write problem:** a service must update its database **and** publish an event. If it does them separately, one can succeed and the other fail.

```
 ✗ Dual write:
   UPDATE orders SET status='PAID'   ✓
   kafka.send(OrderPaid)             ✗ crash → other services never hear about it
```

**Solution:** write the event into an **outbox table** in the **same local transaction** as the business change; a separate relay publishes it.

```mermaid
flowchart LR
    S["Order service"] -->|"single transaction"| DB[("DB<br/>orders + outbox")]
    DB -->|"CDC (Debezium) or poller"| R["Relay"]
    R --> K["Kafka: order-events"]
    K --> C1["Payment svc"] & C2["Email svc"]
```

```sql
BEGIN;
UPDATE orders SET status = 'PAID' WHERE id = 42;
INSERT INTO outbox (id, aggregate_id, type, payload)
VALUES (gen_random_uuid(), 42, 'OrderPaid', '{"orderId":42,"amount":99.0}');
COMMIT;   -- both or neither
```

- The relay reads the outbox (polling or **CDC**) and publishes to Kafka, then marks/deletes rows.
- Delivery is **at-least-once** → consumers must be idempotent (dedupe on the event `id`).
- The mirror image is the **inbox pattern**: consumers store processed event IDs to dedupe.

---

# 11. Reliability and Operations

## 11.1 Backups and point-in-time recovery (PITR)

| Backup type | What | Pros | Cons |
|---|---|---|---|
| **Full** | Entire database | Simple restore | Slow, large |
| **Incremental** | Changes since the last backup (any type) | Small, fast | Restore needs the whole chain |
| **Differential** | Changes since the last **full** | Restore = full + one diff | Grows over the week |
| **Logical** (`pg_dump`, `mysqldump`) | SQL/data export | Portable, selective | Slow for large DBs |
| **Physical** (`pg_basebackup`, snapshots, XtraBackup) | Data files | Fast for large DBs | Same version/engine |

**Point-in-time recovery** = base backup + **replay archived WAL** up to a chosen moment.

```
 Sun 00:00 base backup ──► WAL archive (continuous) ──────────► now
                                          ▲
                Tue 14:32 someone ran "DELETE FROM orders" by mistake
 Restore: base backup + replay WAL until Tue 14:31:59 → data recovered
```

```
# PostgreSQL recovery target (in postgresql.conf / recovery settings)
restore_command = 'cp /archive/%f %p'
recovery_target_time = '2026-11-24 14:31:59'
```

**Key terms:**

| Term | Meaning | Example target |
|---|---|---|
| **RPO** (Recovery Point Objective) | How much data you can afford to lose | Payments: 0 s; analytics: 1 h |
| **RTO** (Recovery Time Objective) | How long you can be down | 15 min |

**Rules:**
- **Replicas are not backups.** A `DROP TABLE` replicates instantly.
- Follow **3-2-1**: 3 copies, 2 different media, 1 off-site (another region/account).
- **Test restores regularly.** An untested backup is a hope, not a backup.
- Encrypt backups; protect them from deletion (object lock / immutable storage).

## 11.2 Data loss vs availability trade-offs

```
 More durable / consistent ◄───────────────────────► More available / faster
 sync replication to 2 regions                       async replication
 fsync every commit                                  fsync every second
 refuse writes if a quorum is missing                accept writes anywhere
```

| Decision | Choose durability when… | Choose availability when… |
|---|---|---|
| Sync vs async replication | Losing any acknowledged write is unacceptable (payments) | Brief loss is tolerable; latency matters (metrics, logs) |
| Failover policy | Wait for a fully caught-up replica | Promote the most up-to-date replica quickly |
| Quorum | Reject writes without a majority | Sloppy quorum / hinted handoff |
| Kafka | `acks=all`, `min.insync.replicas=2`, `unclean.leader.election.enable=false` | `acks=1`, allow unclean election |

**Worked example:**

```
 Async replication, replica lag = 2 s, leader handles 5,000 writes/s
 Leader dies → up to 2 s × 5,000 = 10,000 acknowledged writes lost on failover
 → acceptable for clickstream? yes. For a payment ledger? no → semi-sync.
```

## 11.3 Monitoring write latency and replication lag

| Metric | Why | Alert example |
|---|---|---|
| Write latency p50 / p99 / p99.9 | User experience; tail problems | p99 > 50 ms for 5 min |
| Write throughput (TPS) | Capacity planning, anomalies | Sudden drop > 50 % |
| fsync / WAL write time | Disk health | WAL fsync p99 > 10 ms |
| **Replication lag** (seconds and bytes) | Stale reads; data loss on failover | Lag > 10 s |
| Lock waits, deadlocks | Contention | Deadlocks/min > threshold |
| Connection pool usage | Saturation | > 90 % in use |
| Disk usage, IOPS, queue depth | Storage limits | Disk > 80 % |
| LSM: pending compaction bytes, L0 file count, write stalls | Compaction falling behind | Write stall events > 0 |
| **Kafka consumer lag** | Consumers falling behind producers | Lag growing for 10 min |
| DLQ size | Failing messages | DLQ > 0 (or growing) |

```sql
-- PostgreSQL: replication lag per standby
SELECT client_addr, state,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes,
       replay_lag
FROM pg_stat_replication;
```

Use **USE** (Utilisation, Saturation, Errors) for resources and **RED** (Rate, Errors, Duration) for services.

## 11.4 Failure handling: retries and dead-letter queues

### Retries with exponential backoff and jitter

```
 attempt 1 → fail → wait ~100 ms
 attempt 2 → fail → wait ~200 ms
 attempt 3 → fail → wait ~400 ms   (+ random jitter so clients don't retry in sync)
 attempt 4 → fail → wait ~800 ms
 attempt 5 → give up → DLQ / error
```

```python
import random, time

def with_retries(op, max_attempts=5, base=0.1, cap=5.0):
    for attempt in range(max_attempts):
        try:
            return op()
        except TransientError:
            if attempt == max_attempts - 1:
                raise
            sleep = random.uniform(0, min(cap, base * 2 ** attempt))  # "full jitter"
            time.sleep(sleep)
```

| Rule | Why |
|---|---|
| Retry only **transient** errors (timeouts, 503, deadlock victim, serialization failure) | Retrying a validation error never helps |
| Make the operation **idempotent** first | Retries otherwise create duplicates |
| Cap attempts and total time | Avoid infinite loops |
| Add **jitter** | Prevents a **thundering herd** of synchronized retries |
| Use **circuit breakers** | Stop hammering a dependency that's down; fail fast, probe later |
| Use retry budgets | Limit retries to, say, 10 % of traffic so retries can't overload a struggling service |

### Dead-letter queues (DLQ)

Messages that keep failing (bad format, missing reference, bug) are moved aside so they don't block the queue.

```mermaid
flowchart LR
    Q["Main queue / topic"] --> C["Consumer"]
    C -->|"success"| DB[("DB")]
    C -->|"fail → retry n times"| RQ["Retry topic<br/>(delayed)"]
    RQ --> C
    C -->|"still failing"| DLQ["Dead-letter queue"]
    DLQ --> OPS["Alert + inspect + fix + replay"]
```

- Without a DLQ, one **poison message** can block a whole partition (ordered consumers retry it forever).
- Store the **error reason**, attempt count and original metadata with the message.
- Have a tool to **replay** DLQ messages after the fix.
- Alert on DLQ growth.

---

# 12. Likely Interview Questions (Full Answers)

## Q1 ★ What happens if the DB crashes mid-write?

**Answer structure: WAL → commit point → recovery → torn pages → durability settings.**

1. **Every change is written to the WAL first**, sequentially, before data pages are modified on disk. Data pages are updated in memory and flushed later.
2. **The commit point** is the moment the transaction's COMMIT record is fsynced to the WAL. The client gets "OK" only after that.
3. **If the crash happens before the commit record is durable**, the transaction is treated as never having happened.
4. **On restart, recovery (ARIES-style) runs:**
   - **Analysis:** read the log from the last checkpoint; find active transactions and dirty pages.
   - **Redo:** re-apply logged changes that didn't reach the data files (committed work survives).
   - **Undo:** roll back changes from transactions without a commit record (atomicity), logging CLRs.
5. **Torn pages** (a page half-written during the crash) are repaired from full-page images in the WAL (PostgreSQL) or the doublewrite buffer (InnoDB); checksums detect corruption.
6. **Durability depends on configuration:** with `synchronous_commit=off` or `innodb_flush_log_at_trx_commit=2`, the last ~second of acknowledged commits can be lost (but the database is never corrupted). With replication, a committed transaction survives the loss of the whole machine only if it was replicated **synchronously**.
7. **On the client side,** a connection dropped during COMMIT leaves the outcome **unknown** → the client should retry with an **idempotency key**, or check whether the transaction applied.

```
 BEGIN ─ write WAL records ─ COMMIT record fsynced ─ "OK" ─ pages flushed later
   crash here → rolled back │ crash here → redone on restart ✓
```

## Q2 ★ How do you prevent double-booking?

1. **Unique constraint** (or PostgreSQL exclusion constraint for date ranges) as the **safety net** — the database rejects the duplicate no matter what the code does.
2. **Atomic conditional update** for inventory: `UPDATE ... SET available = available - 1 WHERE ... AND available > 0`; check rows affected.
3. **Pessimistic locking:** `SELECT ... FOR UPDATE` on the room/date row inside a short transaction; others wait.
4. **Optimistic locking:** version column; `UPDATE ... WHERE version = ?`; retry or report "sold out" on conflict. Best when contention is low.
5. **High contention (flash sale):** temporary **holds** with expiry, or a **queue** that serialises bookings per room type.
6. **Distributed system:** keep the booking authority for a hotel on **one shard/database** so it can use local transactions; avoid distributed locks for correctness, or use them with **fencing tokens**.
7. **Idempotency key** on the booking API so a retried request doesn't create a second booking for the same user.

## Q3 B-Tree vs LSM Tree: which suits heavy writes, and why?

**LSM trees** usually suit heavy writes:

| Reason | Explanation |
|---|---|
| Sequential writes | Writes go to the memtable + commit log; flushes write whole sorted files sequentially |
| No in-place updates | No read-modify-write of pages, no page splits on the write path |
| Batching built in | Thousands of writes are flushed together |
| Cheap deletes/TTL | Tombstones; with time-window compaction, whole files are dropped |

**But:**
- Reads can be slower (several SSTables per lookup) → Bloom filters, block cache, leveled compaction help.
- Compaction consumes disk bandwidth and can cause latency spikes or **write stalls** if it falls behind.
- Leveled compaction has high write amplification (10–30×) in exchange for better reads; size-tiered has lower WA but more space and read amplification.

**B-trees** are better when reads dominate, latency must be predictable, and you need rich transactions and range scans — they handle **moderate** write rates very well, especially with sequential keys.

> **One-liner:** "LSM converts random writes into sequential writes and pays later in compaction; B-trees pay up front with random in-place page writes but give cheaper, predictable reads."

## Q4 ★ How would you design a system that ingests millions of events per second?

### Requirements and estimates

```
 Throughput:      2 M events/s (peak), average 1 M/s
 Event size:      ~1 KB (JSON) → ~250 B after compression (~4×)
 Ingress:         2 M × 1 KB = 2 GB/s peak raw  (~500 MB/s compressed)
 Daily volume:    1 M/s × 86,400 s × 1 KB ≈ 86 TB/day raw ≈ ~22 TB/day compressed
 With 3× replication in Kafka: ~65 TB/day of Kafka disk
 Retention:       Kafka 3 days hot (~200 TB); long-term in object storage
```

### Architecture

```mermaid
flowchart LR
    D["Clients / devices / services"] --> LB["Load balancers<br/>(GeoDNS, regional)"]
    LB --> GW["Stateless ingest gateways<br/>auth, validate, rate-limit,<br/>batch + compress"]
    GW --> K["Kafka cluster<br/>(hundreds of partitions,<br/>RF=3, acks=all)"]
    K --> SP["Stream processing (Flink)<br/>dedupe, enrich, aggregate"]
    K --> RAW["Sink: object storage<br/>(S3, Parquet, partitioned by hour)"]
    SP --> OLAP[("OLAP / TSDB<br/>ClickHouse / Druid / Pinot")]
    SP --> ALERT["Real-time alerts"]
    RAW --> DW["Batch analytics<br/>(Spark, warehouse)"]
    OLAP --> DASH["Dashboards"]
```

### Key design decisions

| Layer | Decision | Why |
|---|---|---|
| **Clients** | Batch events client-side (e.g. every 1 s or 500 events), compress, retry with backoff | Fewer requests; tolerate network blips |
| **Gateways** | Stateless, horizontally scaled; return `202 Accepted` once Kafka acknowledges | Can add instances freely |
| **Rate limiting / backpressure** | Token buckets per tenant/device; `429` on overload | Protect the pipeline from bad actors and spikes |
| **Kafka partitions** | If one partition comfortably sustains ~10 MB/s (conservative), 500 MB/s compressed → ≥ 50 partitions; plan **200–500** for headroom and consumer parallelism | Throughput and parallelism scale with partitions |
| **Partition key** | `device_id` / `user_id` (ordering per entity); **not** event type or timestamp | Even distribution; per-key order |
| **Durability** | `acks=all`, `min.insync.replicas=2`, RF=3, rack-aware replicas | Survive broker/rack failure |
| **Idempotency** | Event ID generated at the source (UUIDv7); idempotent producer; dedupe in Flink (keyed state with TTL) | At-least-once delivery without double counting |
| **Processing** | Flink with event-time windows, watermarks, checkpoints | Correct aggregates despite late events |
| **Storage** | Raw → S3 in Parquet (cheap, replayable); aggregates → columnar OLAP store | Cheap long-term + fast queries |
| **Hot keys** | Detect and salt (see Q7) | One noisy device shouldn't overload a partition |
| **Monitoring** | Ingest rate, gateway p99, Kafka consumer lag, ISR shrink, DLQ size | Catch problems early |
| **Multi-region** | Regional ingestion clusters, replicate to a central cluster (MirrorMaker 2) or process regionally | Lower latency; survive region loss |

### Write path walk-through

1. A device batches 500 events, compresses them, and POSTs to the nearest gateway.
2. The gateway authenticates, validates the schema, applies the rate limit, and produces to Kafka keyed by `device_id`.
3. Kafka acknowledges once 2 in-sync replicas have it → gateway returns `202`.
4. A sink connector writes raw events to S3 every few minutes as Parquet files (big files, sequential writes).
5. Flink consumes, dedupes by event ID, enriches, computes per-minute aggregates, and writes them to ClickHouse in batches.
6. If a downstream store is slow, Kafka absorbs the backlog (consumer lag grows), and nothing is lost.

## Q5 What's the difference between isolation levels, and which anomalies does each prevent?

| Level | Prevents | Still allows | Typical mechanism |
|---|---|---|---|
| Read Uncommitted | (nothing guaranteed) | Dirty reads and everything else | Minimal locking |
| **Read Committed** | Dirty reads | Non-repeatable reads, phantoms, lost updates, write skew | Each statement sees a fresh snapshot (MVCC) or short S locks |
| **Repeatable Read** | + Non-repeatable reads | Phantoms (ANSI), write skew; lost updates depend on implementation | Transaction-wide snapshot or long S locks |
| **Snapshot Isolation** | + Phantoms for reads, lost updates | **Write skew** | MVCC + first-committer-wins |
| **Serializable** | All of the above, incl. write skew | Nothing (equivalent to some serial order) | Strict 2PL with range locks, or SSI |

Add: defaults differ (PostgreSQL RC, MySQL RR), PostgreSQL's RR is snapshot isolation, and Serializable requires the app to **retry** serialization failures.

## Q6 How do you make a write operation idempotent?

1. **Idempotency key** from the client per user intent; store `key → status + response` with a **unique constraint**; return the stored response on retry.
2. **Natural unique keys**: `INSERT ... ON CONFLICT (event_id) DO NOTHING`.
3. **Absolute instead of relative updates**: `SET status = 'PAID'` rather than `balance = balance + 10` (or guard the relative update with a processed-IDs table).
4. **Conditional updates / versions**: `UPDATE ... WHERE id = ? AND version = ?` or `WHERE status = 'PENDING'` (state-machine transitions only happen once).
5. **Consumers**: record processed message IDs in the **same transaction** as the side effect (inbox pattern).
6. **Upserts / PUT semantics**: "set resource to this state".
7. **Side effects outside the DB** (emails, card charges): pass the idempotency key to the external provider (Stripe supports `Idempotency-Key`), or use the outbox pattern.

## Q7 How do you handle hot partitions?

**First, identify the cause:** a hot **key** (celebrity, viral post, giant tenant) or a hot **range** (time-ordered keys all landing on "now").

| Technique | How | Trade-off |
|---|---|---|
| **Better shard key** | Use a high-cardinality key; avoid timestamps/auto-increment as range keys; hash them | Requires migration |
| **Key salting / write sharding** | Append a suffix: `post_123#0 … post_123#9`; writes spread over 10 partitions | Reads must query all suffixes and merge |
| **Split the partition** | Range-split a hot range (Bigtable, HBase, CockroachDB, DynamoDB do this automatically) | Only helps if load is spread *within* the range |
| **Aggregate before writing** | Buffer counts in memory/Redis and flush every few seconds (write-back) | Short delay; small loss risk |
| **CRDT / sharded counters** | Each shard keeps a partial count; sum on read | Reads cost more |
| **Isolate big tenants** | Give the whale tenant its own shard/cluster | Operational overhead |
| **Cache reads** | Hot reads served from cache/CDN | Doesn't help writes |
| **Rate-limit / queue** | Per-key limits; queue writes for the hot key | Latency for that key |
| **Adaptive capacity** | Managed services (DynamoDB) shift throughput to hot partitions | Limited; don't rely on it |

**Example — likes on a viral post:**

```
 Naive:   UPDATE posts SET likes = likes + 1 WHERE id = 123   ← one hot row, lock contention
 Better:  INCR likes:123:shard{rand(0..15)}   (16 counter shards)
          likes = SUM(likes:123:shard0..15)   (cached, refreshed every few seconds)
 Even better: append LikeEvent to Kafka keyed by user_id; a stream job aggregates per post
```

**Example — time-series range hot spot:**

```
 Key = timestamp  → all writes hit the newest range ✗
 Key = (device_id, time_bucket) or hash(device_id) prefix → writes spread ✓
```

---

# 13. Cheat Sheet

## 13.1 One-line answers

| Topic | Remember |
|---|---|
| Scale reads vs writes | Reads → copies (replicas, caches). Writes → split (sharding) |
| WAL | Log first (sequential), pages later; commit = commit record fsynced |
| Recovery | Analysis → Redo (repeat history) → Undo (losers) |
| Group commit | Many commits, one fsync |
| Torn pages | Full-page writes (PostgreSQL), doublewrite buffer (InnoDB) |
| B-tree | In-place, random I/O, page splits, fast reads |
| LSM | Memtable → SSTables → compaction; fast writes; Bloom filters for reads |
| Amplifications | Write / read / space — pick two (RUM) |
| Snapshot isolation | Prevents most anomalies, **not write skew** |
| Double booking | Unique constraint + atomic update / FOR UPDATE / optimistic version |
| Deadlocks | Lock in a consistent order; detection aborts a victim → retry |
| 2PL vs 2PC | Locking for serializability vs commit protocol across nodes |
| Distributed locks | Use fencing tokens; prefer DB constraints for correctness |
| Quorum | W + R > N |
| Consistent hashing | Adding a node moves ~1/N of keys; use vnodes |
| Conflicts | LWW (lossy), vector clocks (detect), CRDTs (auto-merge) |
| Exactly-once | At-least-once + idempotence / transactions |
| Dual writes | Outbox pattern (+ CDC) |
| Distributed transactions | Prefer sagas with compensations over 2PC |
| Backups | Replicas ≠ backups; PITR = base backup + WAL replay; test restores |

## 13.2 Formula sheet

```
Max commits/s (no group commit)  ≈ 1 / fsync latency
Write amplification              = bytes written to disk / bytes written by app
Quorum (strong reads)            : W + R > N
Majority                         = ⌊N / 2⌋ + 1
Kafka partitions needed          ≥ target throughput / per-partition throughput
                                   (and ≥ desired consumer parallelism)
Daily volume                     = events/s × 86,400 × event size
Data at risk on async failover   ≈ replication lag × write rate
P(no straggler) over N shards    = (1 − p)^N
Retry backoff (full jitter)      = random(0, min(cap, base × 2^attempt))
Pool size (starting point)       ≈ cores × 2 + disks
```

## 13.3 Technology picker

| Need | Reach for |
|---|---|
| ACID transactions, moderate writes | PostgreSQL / MySQL |
| Massive write throughput, multi-region, always on | Cassandra / ScyllaDB / DynamoDB |
| Embedded write-optimised KV | RocksDB |
| Event streaming / ingestion buffer | Kafka / Kinesis / Pulsar |
| Task queue | RabbitMQ / SQS |
| Stream processing | Flink / Kafka Streams / Spark Structured Streaming |
| Metrics / IoT | TimescaleDB / InfluxDB / Prometheus |
| Analytics on events | ClickHouse / Druid / Pinot / BigQuery |
| CDC | Debezium |
| Distributed coordination / locks | etcd / ZooKeeper (with fencing tokens) |

---

# 14. Glossary

| Term | Definition |
|---|---|
| **ACID** | Atomicity, Consistency, Isolation, Durability |
| **ARIES** | Classic recovery algorithm: analysis, redo (repeat history), undo with CLRs |
| **At-least-once** | Messages are never lost but may be delivered more than once |
| **At-most-once** | Messages are never duplicated but may be lost |
| **Backpressure** | A slow consumer signalling producers to slow down |
| **BASE** | Basically Available, Soft state, Eventually consistent |
| **Bloom filter** | Compact probabilistic set: "definitely not" or "maybe" present |
| **CAP** | During a partition, choose consistency or availability |
| **CDC** | Change Data Capture: streaming changes from a DB's transaction log |
| **Checkpoint** | Point where all earlier changes are on disk; recovery starts here |
| **CLR** | Compensation Log Record: logs an undo action so recovery is idempotent |
| **Compaction** | Merging LSM SSTables, removing obsolete versions and tombstones |
| **Consistent hashing** | Ring-based placement so adding/removing nodes moves few keys |
| **CQRS** | Separate models/stores for writes (commands) and reads (queries) |
| **CRDT** | Data type whose replicas merge automatically without conflicts |
| **Deadlock** | Cycle of transactions each waiting for a lock held by the next |
| **Dead-letter queue (DLQ)** | Holding area for messages that repeatedly fail processing |
| **Dirty read** | Reading another transaction's uncommitted data |
| **Doublewrite buffer** | InnoDB area where pages are written first to survive torn writes |
| **Event sourcing** | Storing state as an append-only sequence of events |
| **Exactly-once** | Each message's effect applied once (at-least-once + idempotence) |
| **Fencing token** | Increasing number issued with a lock; storage rejects stale tokens |
| **fsync** | System call forcing buffered data to stable storage |
| **Group commit** | Flushing many transactions' commit records with one fsync |
| **Hot partition** | A shard receiving disproportionate traffic |
| **Idempotent** | Repeating the operation has the same effect as doing it once |
| **IOPS** | Input/output operations per second |
| **ISR** | Kafka's in-sync replica set for a partition |
| **Linearizability** | Strongest single-object consistency: behaves like one copy in real time |
| **Lost update** | Concurrent read-modify-write where one write overwrites another |
| **LSM tree** | Log-Structured Merge tree: memtable + immutable sorted files + compaction |
| **LSN** | Log Sequence Number: position in the WAL |
| **LWW** | Last-write-wins conflict resolution by timestamp |
| **Memtable** | In-memory sorted buffer of recent LSM writes |
| **MVCC** | Multi-Version Concurrency Control: readers see snapshots of row versions |
| **Outbox pattern** | Writing events to a table in the same transaction as business data |
| **PACELC** | If Partition: A vs C; Else: Latency vs Consistency |
| **Page split** | Splitting a full B-tree page into two when inserting |
| **Phantom read** | A repeated range query returns new/missing rows |
| **PITR** | Point-in-time recovery: base backup + log replay to a timestamp |
| **Quorum** | Minimum replicas that must respond (W, R) |
| **Replication lag** | How far a follower is behind its leader |
| **RPO / RTO** | Max acceptable data loss / downtime |
| **Saga** | Sequence of local transactions with compensating actions |
| **Shard key** | Attribute that decides which partition stores a record |
| **Snapshot isolation** | Each transaction reads a consistent snapshot; allows write skew |
| **SSI** | Serializable Snapshot Isolation (PostgreSQL's Serializable) |
| **SSTable** | Immutable, sorted key-value file in an LSM engine |
| **Steal / no-force** | Buffer policies that require both undo and redo logging |
| **Tombstone** | Marker recording a delete in an append-only/LSM store |
| **Torn write** | A page only partially written when a crash occurs |
| **Two-phase commit (2PC)** | Prepare + commit protocol for atomic distributed transactions |
| **Two-phase locking (2PL)** | Growing then shrinking lock phases for serializability |
| **Vector clock** | Per-replica counters used to detect concurrent writes |
| **WAL** | Write-Ahead Log: changes logged before data pages are written |
| **Write amplification** | Physical bytes written per logical byte written |
| **Write skew** | Two transactions read overlapping data, write different rows, and break an invariant |

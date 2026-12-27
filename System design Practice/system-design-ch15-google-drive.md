# Design Google Drive

### A complete guide to Chapter 15 of *System Design Interview*: requirements and estimation, from a single server to the cloud, the APIs and resumable uploads, sync conflicts, block servers (chunking, compression, encryption, delta sync), strong consistency, the metadata schema, upload/download flows, the notification service, saving storage, failure handling and interview questions

> **What this covers:** how a file storage and sync service (Google Drive, Dropbox, OneDrive, iCloud) stores files reliably, keeps every device in sync, and uses as little bandwidth and storage as possible. It follows the book's four steps:
> - the clarifying questions and estimate
> - growing a single server into a cloud design (sharding, S3 with cross-region replication)
> - the three APIs (including **resumable upload**) and **sync conflicts**
> - the high-level components (block servers, cloud and cold storage, metadata DB and cache, notification service, offline backup queue)
> - the deep dive: **block servers** (split → compress → encrypt, **delta sync**), **strong consistency**, the **metadata schema**, the **upload and download flows**, **long polling**, **saving storage** (dedup, version limits, cold storage) and **failure handling**
>
> **Verified examples:** every mechanism was implemented and measured on real files: a 20 MB text/log document, a JPEG, a 144 MB H.264 video and random bytes.
> - compression with zlib, bz2, lzma and zstd, plus AES-256-GCM encryption and tamper detection
> - delta sync with fixed 4 MB blocks vs content-defined chunking vs **real rsync**
> - block dedup across 10 versions
> - the book's metadata schema in SQLite: rebuilding files from blocks, read-only history, rollback on a crash
> - **first-write-wins conflicts** under real concurrency
> - cache invalidation races on real Redis
> - a Google-style **resumable upload** protocol with an interruption
> - a **long-poll notification service** with an offline replay queue and a reconnect storm
> - version thinning and cold-storage costs

---

## Table of contents

| Part | Topic |
| --- | --- |
| 0 | What Google Drive does |
| 1 | Step 1: Understand the problem and establish design scope |
| 2 | Step 2: Start with a single server |
| 3 | Step 2: The APIs (upload, download, revisions) |
| 4 | Step 2: Move away from a single server |
| 5 | Step 2: Sync conflicts |
| 6 | Step 2: The high-level design |
| 7 | Step 3: Block servers (chunking, compression, encryption, delta sync) |
| 8 | Step 3: Strong consistency |
| 9 | Step 3: The metadata database |
| 10 | Step 3: Upload and download flows |
| 11 | Step 3: Notification service |
| 12 | Step 3: Save storage space |
| 13 | Step 3: Failure handling |
| 14 | Step 4: Wrap-up |
| 15 | Mock interview walkthrough |
| 16 | Interview questions and answers |
| 17 | Cheat sheet |

---

# 0. What Google Drive Does

Google Drive is a **file storage and synchronization service**: store documents, photos and videos in the cloud, reach them from any computer, phone or tablet, and share them with friends, family and coworkers.

```mermaid
flowchart LR
    L["Laptop"] <-->|"sync"| D[("Drive<br/>cloud storage")]
    P["Phone"] <-->|"sync"| D
    W["Web browser"] <-->|"upload / download"| D
    D -->|"share"| F["Friends and coworkers"]
```

What makes it interesting: **reliability** (never lose a file), **sync speed**, **bandwidth** (don't re-upload a 20 MB file because one line changed) and **consistency** (every device sees the same file).

---

# 1. Step 1: Understand the Problem and Establish Design Scope

## 1.1 Clarifying conversation

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer
    C->>I: Most important features?
    I-->>C: Upload and download files, file sync, notifications.
    C->>I: Mobile app, web app, or both?
    I-->>C: Both.
    C->>I: Supported file formats?
    I-->>C: Any file type.
    C->>I: Do files need to be encrypted?
    I-->>C: Yes, files in storage must be encrypted.
    C->>I: File size limit?
    I-->>C: 10 GB or smaller.
    C->>I: How many users?
    I-->>C: 10M DAU.
```

## 1.2 Functional scope

| In scope | Out of scope |
| --- | --- |
| **Add files** (drag and drop) | Google Docs real-time collaborative editing |
| **Download files** | |
| **Sync files across devices** | |
| **See file revisions** | |
| **Share files** | |
| **Notifications** when a file is edited, deleted or shared with you | |

## 1.3 Non-functional requirements

| Requirement | Why |
| --- | --- |
| **Reliability** | Extremely important for storage: **data loss is unacceptable** |
| **Fast sync speed** | Slow sync makes users impatient and they leave |
| **Bandwidth usage** | Unnecessary bandwidth upsets users, especially on mobile data plans |
| **Scalability** | High traffic volumes |
| **High availability** | Usable even when servers are offline, slow or failing |

## 1.4 Back-of-the-envelope estimation

| Assumption / step | Value |
| --- | --- |
| Signed-up users | 50 million |
| DAU | 10 million |
| Free space per user | 10 GB |
| Uploads per user per day | 2 files, 500 KB average |
| Read:write | 1:1 |
| **Total space allocated** | 50M × 10 GB = **500 PB** |
| **Upload QPS** | 10M × 2 ÷ 86,400 ≈ 231, rounded to **~240** |
| **Peak QPS** | × 2 = **480** |

**Our addition:** the 500 PB is **allocated quota**, not data actually written. Real new data is 10M × 2 × 500 KB = **10 TB/day** (~3.65 PB/year) before replication, versions and dedup. The quota sets the ceiling; the daily writes drive the storage bill.

```mermaid
flowchart LR
    U["10M DAU"] -->|"× 2 uploads"| Q["≈240 upload QPS<br/>peak 480"]
    U -->|"× 2 × 500 KB"| W["10 TB/day written"]
    S["50M users × 10 GB"] --> A["500 PB allocated"]
```

### Key takeaways

- Upload, download, sync, revisions, sharing, notifications; any file up to 10 GB; encrypted at rest; 10M DAU.
- Reliability first, then sync speed and bandwidth.
- ~240 upload QPS (480 peak); 500 PB allocated, ~10 TB/day actually written.

---

# 2. Step 2: Start with a Single Server

The book starts simple and scales up:
- an **Apache web server** to upload and download files
- a **MySQL** database for metadata (users, login info, files...)
- a directory **`drive/`** with **1 TB** of storage

Under `drive/` each user has a **namespace** (a directory with all their files). File names are kept as uploaded; **namespace + relative path** identifies any file or folder.

```mermaid
flowchart TB
    DR["drive/"] --> U1["user1/ (namespace)"]
    DR --> U2["user2/"]
    DR --> U3["user3/"]
    U1 --> R["recipes/"]
    R --> S["soup/"]
    S --> F["best_soup.txt"]
    U1 --> PH["photos/"]
```

---

# 3. Step 2: The APIs

All APIs **require authentication and use HTTPS** (TLS protects data between clients and servers).

## 3.1 Upload a file

| Upload type | When |
| --- | --- |
| **Simple upload** | Small files |
| **Resumable upload** | Large files, or a high chance of network interruption |

`https://api.example.com/files/upload?uploadType=resumable`, params: `uploadType=resumable`, `data` (the local file).

The resumable upload takes **three steps**:
1. Send the initial request to get the **resumable URL**.
2. Upload the data and monitor the upload state.
3. If the upload is interrupted, **resume** it.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Upload server
    C->>S: POST /files/upload?uploadType=resumable (size)
    S-->>C: 200, Location = session URI
    C->>S: PUT session URI, Content-Range: bytes 0-4194303/20001666
    S-->>C: 308 Resume Incomplete, Range: bytes=0-4194303
    C-xS: PUT next chunk, connection drops mid-way
    C->>S: PUT session URI, Content-Range: bytes */20001666 (status?)
    S-->>C: 308, Range: bytes=0-10498104
    C->>S: PUT bytes 10498105-.../20001666
    S-->>C: 200 OK, file created
```

Google's real protocol works this way:
- The client sends chunks to the session URI with a `Content-Range` header.
- An accepted chunk gets back `308 Resume Incomplete` plus a `Range` header.
- Chunks must be multiples of 256 KiB, except the final chunk that completes the upload.

**Measured: our implementation of that protocol** (20 MB file, 4 MiB chunks):

```
1. POST ?uploadType=resumable -> 200, Location: .../upload/files?uploadType=resumable&upload_id=69f7ee15...
   a 1,000-byte non-final chunk -> 400 chunk must be a multiple of 256 KiB
   PUT bytes 0-4194303/20001666 -> 308 Range: bytes=0-4194303
   PUT bytes 4194304-8388607/20001666 -> 308 Range: bytes=0-8388607
2. chunk 3 (8388608-12582911) interrupted after 2,109,497 bytes
3. status query 'bytes */20001666' -> 308 Range: bytes=0-10498104 -> resume at byte 10,498,105
   PUT bytes 10498105-14692408/20001666 -> 308 Range: bytes=0-14692408
4. final chunk -> 200 file-69f7ee15, size 20,001,666, sha256 matches: True
bytes sent 20,001,666 for a 20,001,666-byte file (1.000x)
```

The server **kept the 2.1 MB that arrived before the drop**, so not one byte was sent twice.

```python
async def put(req):                                       # upload server, simplified
    s = sessions[req.query["upload_id"]]
    cr = req.headers["Content-Range"]
    if re.fullmatch(r"bytes \*/(\d+)", cr): return status(s)          # "what do you have?"
    first, last, total = map(int, re.fullmatch(r"bytes (\d+)-(\d+)/(\d+)", cr).groups())
    if first != len(s["data"]): return status(s)                      # out of order: report the real position
    if last + 1 != total and (last - first + 1) % (256 * 1024): return web.Response(status=400)
    async for piece in req.content.iter_chunked(65536): s["data"] += piece   # keep partial data on disconnect
    return web.json_response({...}, status=200) if len(s["data"]) == total else status(s)

def status(s):
    return web.Response(status=308, headers={"Range": f"bytes=0-{len(s['data']) - 1}"} if s["data"] else {})
```

## 3.2 Download a file

`https://api.example.com/files/download`

```json
{ "path": "/recipes/soup/best_soup.txt" }
```

## 3.3 Get file revisions

`https://api.example.com/files/list_revisions`

```json
{ "path": "/recipes/soup/best_soup.txt", "limit": 20 }
```

Our implementation returned, newest first (version, device, size, checksum):

```
[(3, 'alice-laptop', 20001636, '73a725014a5a'), (2, 'alice-phone', 20001836, 'a8e6e69793a4'), (1, 'alice-laptop', 20001666, '7989515fe9b2')]
```

---

# 4. Step 2: Move Away from a Single Server

The storage fills up ("only 10 MB left"), so users can't upload: an emergency.

**First fix: shard by `user_id`** across storage servers.

```mermaid
flowchart LR
    W["Web server"] --> H{"user_id mod 4"}
    H --> S1[("Server 1")]
    H --> S2[("Server 2")]
    H --> S3[("Server 3")]
    H --> S4[("Server 4")]
```

That stops the fire, but a storage server outage could still **lose data**. Many companies (Netflix, Airbnb) use **Amazon S3**, an object storage service known for scalability, availability, security and performance. S3 supports:
- **Same-region replication**: copies in multiple data centers within one region
- **Cross-region replication**: copies in another geographic region

```mermaid
flowchart LR
    subgraph same["Same-region replication"]
        B1[("bucket")] --> B2[("replica, same region")]
    end
    subgraph cross["Cross-region replication"]
        R1[("bucket, region A")] --> R2[("replica, region B")]
    end
```

(A **bucket** is like a top-level folder in a file system.)

Further improvements:

| Area | Change |
| --- | --- |
| **Load balancer** | Distributes traffic evenly; redirects around a failed web server |
| **Web servers** | Added or removed easily behind the load balancer |
| **Metadata database** | Moved off the server (no single point of failure); replicated and sharded |
| **File storage** | Amazon S3, replicated in **two geographic regions** |

```mermaid
flowchart LR
    U["User"] --> LB["Load balancer"]
    LB --> WS["Web servers"]
    WS --> MDB[("Metadata DB<br/>replicated, sharded")]
    WS --> S3A[("File storage, region A")]
    S3A -->|"replicate"| S3B[("File storage, region B")]
```

---

# 5. Step 2: Sync Conflicts

When two users (or two devices) modify the same file at the same time, a conflict happens. The strategy: **the first version processed wins; the later one gets a conflict.**

```mermaid
sequenceDiagram
    participant U1 as User 1
    participant S as Sync server
    participant U2 as User 2
    U1->>S: update best_soup.txt (based on v3)
    U2->>S: update best_soup.txt (based on v3)
    S-->>U1: OK, now v4
    S-->>U2: CONFLICT: server is at v4
    Note over U2: both copies kept: local and the latest from the server. User 2 merges or picks one
```

User 2 sees **both copies**: their local version and the server's latest. They can **merge** them or **override** one with the other. (Simultaneous editing of one document is a different problem: see differential synchronization or operational transforms.)

**Implementation: optimistic concurrency on the version number**, inside a transaction:

```sql
-- inside BEGIN IMMEDIATE ... COMMIT
SELECT file_id, latest_version FROM file WHERE namespace_id = ? AND relative_path = ?;
-- if latest_version != the client's base_version  ->  CONFLICT
UPDATE file SET latest_version = :base + 1, checksum = ?, last_modified = ?
WHERE file_id = ? AND latest_version = :base;            -- the guard
```

**Measured:** two devices edited the same version **at the same instant** (threads released by a barrier), **50 rounds**:

| Result | Count |
| --- | --- |
| Accepted | **50** (exactly one per round) |
| Conflicts | **50** |

Round 1's loser got: `client edited v3, server is at v4`. The loser's copy was then saved as `best_soup (alice-phone's conflicted copy).txt`, the way Dropbox names conflicted copies, so nothing is lost.

---

# 6. Step 2: The High-Level Design

```mermaid
flowchart TB
    U["User<br/>(browser, mobile app)"] --> BS["Block servers"]
    U --> LB["Load balancer"]
    U <-->|"long polling"| NS["Notification service"]
    BS --> CS[("Cloud storage")]
    CS --> COLD[("Cold storage")]
    LB --> API["API servers"]
    API --> MC[("Metadata cache")]
    API --> MDB[("Metadata DB")]
    API --> NS
    NS --> OBQ[["Offline backup queue"]]
```

| Component | Role |
| --- | --- |
| **User** | Uses the browser or mobile app |
| **Block servers** | Upload blocks to cloud storage. A file is split into blocks, each with a **unique hash** stored in the metadata DB; each block is an independent object in S3; joining the blocks **in order** rebuilds the file. Maximum block size **4 MB** (Dropbox's choice) |
| **Cloud storage** | Stores the blocks |
| **Cold storage** | For inactive data not accessed for a long time |
| **Load balancer** | Spreads requests across API servers |
| **API servers** | Everything except the upload data path: authentication, user profiles, file metadata... |
| **Metadata database** | Metadata about users, files, blocks and versions (files themselves are in the cloud) |
| **Metadata cache** | Hot metadata for fast access |
| **Notification service** | A pub/sub system that tells clients when a file is added, edited or removed elsewhere, so they pull the changes |
| **Offline backup queue** | Holds changes for offline clients so they sync when they come back online |

---

# 7. Step 3: Block Servers

Sending a whole large file on every edit wastes bandwidth. Two optimizations:
- **Delta sync**: only **modified blocks** are synced (using a sync algorithm such as rsync).
- **Compression**: compress blocks with an algorithm suited to the file type (gzip/bzip2 for text; images and video need different methods).

The block server does the heavy lifting:

```mermaid
flowchart LR
    F["File"] --> SPLIT["Split into blocks"]
    SPLIT --> B1["block 1"]
    SPLIT --> B2["block 2"]
    SPLIT --> BN["block n"]
    B1 --> COMP["Compress"]
    B2 --> COMP
    BN --> COMP
    COMP --> ENC["Encrypt"]
    ENC --> CS[("Cloud storage")]
```

```python
class BlockServer:
    def __init__(self, store, file_key, compressor="zstd-3"):
        self.store, self.aes = store, AESGCM(file_key)                 # AES-256-GCM
        self.compress, self.decompress = COMPRESSORS[compressor]

    def put_block(self, plain):
        h = hashlib.sha256(plain).hexdigest()                          # block hash = identity, used for dedup
        if h in self.store: return h, 0                                # already in cloud storage: upload nothing
        nonce = os.urandom(12)
        self.store[h] = nonce + self.aes.encrypt(nonce, self.compress(plain), h.encode())   # compress, THEN encrypt
        return h, len(self.store[h])

    def get_block(self, h):
        blob = self.store[h]
        return self.decompress(self.aes.decrypt(blob[:12], blob[12:], h.encode()))        # fails loudly if tampered
```

## 7.1 Compression: measured by file type

Compressed size as a share of the original, and throughput:

| File | zlib-6 (gzip) | bz2-9 | lzma-1 | zstd-3 |
| --- | --- | --- | --- | --- |
| Text/logs, 20 MB | 36.4% @ 53 MB/s | **23.2%** @ 15 MB/s | 32.6% @ 15 MB/s | 34.0% @ **197 MB/s** |
| JPEG photo | 95.6% | 93.6% | 94.5% | 98.1% @ 435 MB/s |
| H.264 video, 40 MB | 99.3% | 99.8% | 99.7% | 99.9% @ 404 MB/s |
| Random bytes, 8 MB | 100.0% | 100.4% | 100.0% | 100.0% @ 2,686 MB/s |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Compressed size with zstd-3 (% of original)"
    x-axis ["Text/logs", "JPEG", "H.264 video", "Random"]
    y-axis "% of original size" 0 --> 110
    bar [34.0, 98.1, 99.9, 100.0]
```

- Text shrinks **3–4×**; photos, videos and encrypted data barely shrink at all. That's why the book says to pick algorithms **by file type**. A block server should **skip compression** for already-compressed formats; zstd detects incompressible data fast (2.7 GB/s on random bytes).
- bz2 compresses text best, but zstd is **~13× faster** for slightly larger output. Speed matters at 480 uploads per second.

### Order matters: compress, then encrypt

| 4 MB text block | Size |
| --- | --- |
| Compress → encrypt | **34.0%** of the original |
| Encrypt → compress | **100.0%** (ciphertext looks random) |

Full pipeline on the 20 MB text file: 5 blocks, **6.81 MB stored (34.1%)**, split + compress + encrypt in 0.12 s, download + decrypt + decompress in 0.02 s, rebuilt file identical. **Flipping one bit** in a stored block was rejected by AES-GCM (`InvalidTag`), so storage corruption or tampering is detected, not silently served.

## 7.2 Delta sync: measured

The book's figure: a file with blocks 1–5 where blocks 2 and 5 changed, so only those two are uploaded.

```mermaid
flowchart TB
    subgraph v1["Before (already in cloud storage)"]
        direction LR
        A1["block 1"] ~~~ A2["block 2"] ~~~ A3["block 3"] ~~~ A4["block 4"] ~~~ A5["block 5"]
    end
    subgraph v2["After the edit"]
        direction LR
        C1["block 1"] ~~~ C2["block 2 (changed)"] ~~~ C3["block 3"] ~~~ C4["block 4"] ~~~ C5["block 5 (changed)"]
    end
    v1 ~~~ v2
    C2 -->|"upload"| CS[("Cloud storage")]
    C5 -->|"upload"| CS
    classDef changed fill:#fde68a,stroke:#b45309
    class C2,C5 changed
```

That works when edits **overwrite** bytes. With **fixed-size blocks**, an **insertion or deletion** shifts every following byte, so every later block "changes". We measured four edits to the 20 MB document:

| Edit | Fixed 4 MB blocks | Fixed 1 MB blocks | **Content-defined chunks** (avg ~1.5 MB) | **rsync** (rolling checksum) |
| --- | --- | --- | --- | --- |
| Overwrite 100 bytes in the middle | 4.19 MB (1/5 blocks) | 1.05 MB (1/20) | 1.71 MB (1/13) | 4.5 KB literal, 22 KB sent |
| **Insert 100 bytes at 1 MB** | **20.00 MB (5/5)** | **20.00 MB (20/20)** | **1.62 MB (1/13)** | 4.6 KB literal, 22 KB sent |
| **Delete 50 bytes at 300 KB** | **20.00 MB (5/5)** | **20.00 MB (20/20)** | **1.62 MB (1/13)** | 4.4 KB literal, 22 KB sent |
| Append 1 KB at the end | 3.23 MB (1/5) | 0.08 MB (1/20) | 0.08 MB (1/13) | 3.9 KB literal, 22 KB sent |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Data to upload after inserting 100 bytes into a 20 MB file (MB)"
    x-axis ["Fixed 4 MB", "Fixed 1 MB", "Content-defined", "rsync"]
    y-axis "MB to upload" 0 --> 21
    bar [20.0, 20.0, 1.62, 0.02]
```

**Two ways to survive insertions:**

```mermaid
flowchart TB
    subgraph fixed["Fixed-size blocks"]
        F1["cut every 4 MB"] --> F2["insert 100 bytes near the start"]
        F2 --> F3["every later boundary shifts:<br/>all blocks look new"]
    end
    subgraph cdc["Content-defined chunking"]
        C1["cut where a rolling hash<br/>of the content hits a pattern"] --> C2["insert 100 bytes"]
        C2 --> C3["boundaries move with the content:<br/>only the chunk containing the edit changes"]
    end
```

- **Content-defined chunking (CDC):** a rolling hash over the bytes decides where blocks end, so boundaries follow the content and re-align right after an edit. Used by many backup and dedup systems.
- **rsync's algorithm** (Tridgell and Mackerras): the receiver sends per-block checksums; the sender slides a cheap rolling checksum over its file to find matching blocks **at any offset** and sends only the bytes that don't match. Real rsync sent **~22 KB** (mostly the block checksums) for every edit type.

```python
_G = [int.from_bytes(hashlib.sha256(bytes([i])).digest()[:8], "big") for i in range(256)]   # gear table

def cdc_chunks(data, avg=1 << 20, min_size=1 << 18, max_size=1 << 22):
    mask = (1 << (avg.bit_length() - 1)) - 1
    out, start, n = [], 0, len(data)
    while start < n:
        h, end, i = 0, min(n, start + max_size), min(n, start + min_size)
        while i < end:
            h = ((h << 1) + _G[data[i]]) & 0xFFFFFFFFFFFFFFFF      # rolling "gear" hash
            if (h & mask) == 0: break                              # content says: cut here
            i += 1
        cut = i + 1 if i < end else end
        out.append(data[start:cut]); start = cut
    return out
```

### Key takeaways

- Block servers split (≤ 4 MB), compress (by file type), encrypt (AES-GCM, after compressing) and upload only new blocks.
- Measured: text compresses to 34% (zstd); media doesn't compress; encrypting first ruins compression.
- Fixed blocks re-upload everything after an insert (20 MB for 100 bytes); content-defined chunks upload 1.6 MB; rsync sends 22 KB.

---

# 8. Step 3: Strong Consistency

**A file must never look different to different clients at the same time**, so strong consistency is the default for the metadata cache and database.

- Memory caches are **eventually consistent** by default (replicas can differ).
- To be strongly consistent: keep cache replicas consistent with the master, and **invalidate caches on database writes** so cache and DB hold the same value.
- **Relational databases** give ACID natively; NoSQL stores don't by default (you'd have to build it into the sync logic). So the book **chooses a relational DB**.

## 8.1 Measured: three cache strategies (real Redis + SQLite)

300 metadata keys; 4 writers bump file versions in the DB while 8 readers use cache-aside with a deliberately slow cache fill (to open race windows), for 6 s:

| Strategy | Stale reads | Keys still stale after writes stop (until TTL) |
| --- | --- | --- |
| No invalidation (TTL only) | **93.84%** | **300 / 300** |
| Delete the cache entry on every DB write | 0.06% | **1 / 300** |
| **Versioned write-through** (compare-and-set: the cache only accepts a newer version) | 0.01% | **0 / 300** |

```mermaid
sequenceDiagram
    participant R as Reader
    participant C as Cache
    participant D as Metadata DB
    participant W as Writer
    R->>C: get (miss)
    R->>D: read v7
    W->>D: write v8
    W->>C: delete key
    R->>C: set v7 (stale, and it stays until TTL)
```

Plain "delete on write" still lost a race: a slow reader filled the cache with the old value **after** the writer's delete. The fix is to make the cache **version-aware**: writers push the new version, and stale fills are refused.

```lua
-- runs atomically in Redis: accept a value only if it is newer than what the cache holds
local cur = redis.call('HGET', KEYS[1], 'v')
if (not cur) or tonumber(cur) < tonumber(ARGV[1]) then
  redis.call('HSET', KEYS[1], 'v', ARGV[1]); redis.call('EXPIRE', KEYS[1], 3600); return 1
end
return 0
```

(The small remaining stale-read rate comes from reads that overlap a write still in progress. The cache never stays wrong.)

---

# 9. Step 3: The Metadata Database

```mermaid
erDiagram
    USER ||--o{ DEVICE : has
    USER ||--|| NAMESPACE : owns
    NAMESPACE ||--o{ FILE : contains
    FILE ||--o{ FILE_VERSION : "history of"
    FILE_VERSION ||--o{ BLOCK : "made of"
    DEVICE ||--o{ FILE_VERSION : "created by"
    USER {
        bigint user_id PK
        varchar user_name
        timestamp created_at
    }
    DEVICE {
        uuid device_id PK
        bigint user_id FK
        varchar push_id
        timestamp last_logged_in_at
    }
    NAMESPACE {
        bigint namespace_id PK
        bigint user_id FK
        varchar root_path
    }
    FILE {
        bigint file_id PK
        bigint namespace_id FK
        varchar relative_path
        boolean is_directory
        bigint latest_version
        varchar checksum
        timestamp last_modified
    }
    FILE_VERSION {
        bigint file_version_id PK
        bigint file_id FK
        uuid device_id FK
        bigint version_number
        timestamp last_modified
    }
    BLOCK {
        bigint file_version_id FK
        int block_order
        varchar block_hash
    }
```

| Table | Content |
| --- | --- |
| **User** | Username, email, profile photo... |
| **Device** | Device info; **push_id** for mobile push; a user can have **many devices** |
| **Namespace** | A user's root directory |
| **File** | Everything about the **latest** file |
| **File_version** | Version history; **existing rows are read-only** to protect the revision history |
| **Block** | Everything about a block; any version is rebuilt by joining its blocks **in order** |

Our SQLite version enforces the read-only history with triggers:

```sql
CREATE TRIGGER file_version_read_only BEFORE UPDATE ON file_version
BEGIN SELECT RAISE(ABORT, 'file_version rows are read-only'); END;
```

```sql
-- rebuild any version: blocks in order
SELECT b.block_hash
FROM file f JOIN file_version v ON v.file_id = f.file_id
            JOIN block b        ON b.file_version_id = v.file_version_id
WHERE f.namespace_id = ? AND f.relative_path = ? AND v.version_number = COALESCE(?, f.latest_version)
ORDER BY b.block_order;
```

**Measured:**

| Test | Result |
| --- | --- |
| Upload v1 (20 MB), v2 (+170 bytes inserted), v3 (200 bytes deleted) | Cloud storage received **6.85 MB, 0.54 MB, 1.19 MB** (only new blocks, compressed and encrypted) |
| Rebuild v1, v2, v3 from blocks | All **identical** (SHA-256) |
| `UPDATE file_version ...` | Rejected: `file_version rows are read-only` |
| Server crashes after inserting block rows but **before COMMIT** | Rolled back: latest_version still 3, still 3 versions, **0 orphan block rows** |

The crash test shows why ACID matters: a new version appears **completely or not at all**. (The blocks already uploaded to cloud storage are harmless orphans that a periodic garbage collector removes.)

---

# 10. Step 3: Upload and Download Flows

## 10.1 Upload flow

Two requests go out **in parallel** from client 1: **add file metadata** and **upload the file to cloud storage**.

```mermaid
sequenceDiagram
    participant C1 as Client 1
    participant BS as Block servers
    participant CS as Cloud storage
    participant API as API servers
    participant DB as Metadata DB
    participant N as Notification service
    participant C2 as Client 2
    par Add file metadata
        C1->>API: 1. add file metadata
        API->>DB: 2. store metadata, status = pending
        API->>N: 3. a new file is being added
        N-->>C2: 4. file is being uploaded
    and Upload file to cloud storage
        C1->>BS: 2.1 upload file content
        BS->>CS: 2.2 chunk, compress, encrypt, upload blocks
        CS->>API: 2.3 upload-completion callback
        API->>DB: 2.4 status = uploaded
        API->>N: 2.5 status changed to uploaded
        N-->>C2: 2.6 file fully uploaded
    end
```

Editing a file follows the same flow.

## 10.2 Download flow

A download is triggered when a file is added or edited **elsewhere**. A client learns about it in one of two ways:
- **Online:** the notification service tells it to pull the latest data.
- **Offline:** changes are saved (the offline backup queue); when it comes back online, it pulls them.

```mermaid
sequenceDiagram
    participant N as Notification service
    participant C2 as Client 2
    participant API as API servers
    participant DB as Metadata DB
    participant BS as Block servers
    participant CS as Cloud storage
    N-->>C2: 1. a file changed somewhere else
    C2->>API: 2. fetch metadata of the changes
    API->>DB: 3. query
    DB-->>API: 4. metadata (block list)
    API-->>C2: 5. metadata
    C2->>BS: 6. download blocks it does not have
    BS->>CS: 7. fetch blocks
    CS-->>BS: 8. blocks
    BS-->>C2: 9. blocks, then rebuild the file
```

The client only needs blocks **it doesn't already have**: the block hashes in the metadata tell it which ones. Delta sync works in both directions.

---

# 11. Step 3: Notification Service

Every local change must reach other clients quickly to **reduce conflicts**. Options:

| Option | Notes |
| --- | --- |
| **Long polling** | Dropbox uses it |
| **WebSocket** | Persistent, bidirectional |

The book chooses **long polling** because:
1. Notifications are **not bidirectional**: the server tells clients about changes, not the reverse.
2. WebSocket suits real-time bidirectional traffic like chat; Drive notifications are **infrequent with no bursts**.

Each client holds a long-poll connection. When a change is detected, the response returns, and the client fetches the latest metadata. After a response or a timeout, the client immediately opens a new request.

```mermaid
sequenceDiagram
    participant C as Client
    participant N as Notification service
    C->>N: GET /poll?cursor=1700-0 (held open)
    Note over N: no changes, waits
    N-->>C: timeout, empty
    C->>N: GET /poll?cursor=1700-0
    Note over N: another device edits a file
    N-->>C: event id 1712-0, path changed
    C->>C: fetch metadata and blocks
    C->>N: GET /poll?cursor=1712-0
```

### Our implementation and measurements

Each user's events go into a **per-user log** (a Redis Stream) that doubles as the **offline backup queue**. Clients poll with a **cursor** (the last event ID they saw), so nothing is missed between polls or while offline.

```python
async def poll(req):
    user, cursor = req.query["user"], req.query.get("cursor", "0-0")
    events = await R.xrange(f"ev:{user}", f"({cursor}", "+", count=100)    # anything newer than the cursor?
    if not events:
        fut = loop.create_future(); waiters[user].add(fut)
        try: await asyncio.wait_for(fut, TIMEOUT)                           # park until a change or the timeout
        except asyncio.TimeoutError: pass
        finally: waiters[user].discard(fut)
        events = await R.xrange(f"ev:{user}", f"({cursor}", "+", count=100)
    return web.json_response([{"id": i, **f} for i, f in events])
```

1,000 users × 2 devices = **2,000 long-poll clients** (5 s timeout, scaled down from the usual ~60 s):

| Test | Result |
| --- | --- |
| 300 file changes made on laptops | **300 / 300** phone notifications; latency p50 **1.0 ms**, p99 25.5 ms |
| 50 phones offline while their laptops made 100 changes | On reconnecting with their cursor: **100 / 100** received |
| Share of all poll responses that were empty timeouts | **93.5%** (11,421 of 12,219): long polling's idle cost, one request per timeout per device |

The idle cost is why the timeout is long in production: with a 60-second timeout, each idle device makes 60 requests an hour.

---

# 12. Step 3: Save Storage Space

Version history and multi-data-center copies fill storage fast. Three techniques:

## 12.1 De-duplicate data blocks

Remove redundant blocks **at the account level**: two blocks are identical if their **hashes** are equal.

**Measured:** 10 versions of the 20 MB document, 3 small random edits per save (overwrites, inserts, deletes):

| Storage approach | Stored | vs full copies |
| --- | --- | --- |
| Full copy of every version | 200 MB | 100% |
| Dedup, fixed 4 MB blocks | 170.7 MB | 85% |
| Dedup, fixed 1 MB blocks | 137.0 MB | 69% |
| **Dedup, content-defined chunks** | **67.4 MB** | **34%** |
| Same file uploaded again (copy to another folder) | +0 bytes | |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Storage for 10 versions of a 20 MB document (MB)"
    x-axis ["Full copies", "Fixed 4 MB", "Fixed 1 MB", "Content-defined"]
    y-axis "MB stored" 0 --> 210
    bar [200, 170.7, 137.0, 67.4]
```

The chunking choice that makes delta sync efficient also makes dedup efficient: inserts and deletes no longer turn every later block into a "new" one.

## 12.2 Intelligent backup strategy

| Strategy | How |
| --- | --- |
| **Set a limit** | Cap the number of versions; when the limit is reached, the oldest is replaced |
| **Keep valuable versions only** | A heavily edited file might be saved 1,000+ times in a short period. Keep fewer, **weighting recent versions** |

**Measured:** a document autosaved **1,256 times over 30 days**:

| Policy | Versions kept | Can restore back to |
| --- | --- | --- |
| Keep everything | 1,256 | 29.4 days |
| Keep the last 100 | 100 | **1.3 days** |
| **Time-based thinning** (all from the last hour, 1 per hour for a day, 1 per day for a month) | **31** | **29.4 days** |

A plain "last N" limit throws away history quickly for busy files. **Thinning by age** keeps the same reach with 40× fewer versions. "Experimentation helps find the optimal number."

```python
def thinned(saves, now):
    keep = {}
    for s in saves:
        age = now - s
        if age <= 3600:    key = ("all", s)                    # last hour: keep every version
        elif age <= 86400: key = ("hour", int(s // 3600))      # last day: newest per hour
        else:              key = ("day", int(s // 86400))      # older: newest per day
        keep[key] = max(keep.get(key, 0), s)
    return sorted(keep.values())
```

## 12.3 Move cold data to cold storage

Cold data hasn't been touched for months or years; cold storage like **Amazon S3 Glacier** is much cheaper than S3. Current list prices (us-east-1):
- **S3 Glacier Flexible Retrieval: $0.0036 per GB-month.** Glacier Instant and Flexible Retrieval objects are billed for at least **90 days**.
- **S3 Glacier Deep Archive: about $0.00099 per GB-month** (roughly $1 per TB), with retrievals that can take 12–48 hours. Deep Archive objects are billed for at least **180 days**.

**Cost model:** one year of new data (10 TB/day = 3.65 PB), 80% of it untouched for 90+ days, S3 Standard at $0.023/GB-month:

| Placement | Monthly cost |
| --- | --- |
| Everything in S3 Standard | $83,950 |
| Cold 80% in Glacier Flexible Retrieval | $27,302 (−67%) |
| Cold 80% in Glacier Deep Archive | $19,681 (−77%) |

```mermaid
flowchart LR
    HOT[("S3 Standard<br/>recently used")] -->|"lifecycle rule:<br/>no access for 90 days"| WARM[("Glacier Flexible Retrieval")]
    WARM -->|"no access for 1 year"| COLD[("Glacier Deep Archive")]
    COLD -.->|"restore on demand<br/>(hours)"| HOT
```

The catch: restoring from Deep Archive takes hours, so keep anything users might open soon in a faster tier, and tell the client when a restore is in progress.

---

# 13. Step 3: Failure Handling

| Component | Failure | Handling |
| --- | --- | --- |
| **Load balancer** | Primary fails | A secondary becomes active. LBs watch each other with **heartbeats**; one that stops sending them for a while is considered failed |
| **Block server** | Server fails | Other servers pick up unfinished or pending jobs |
| **Cloud storage** | Region unavailable | S3 buckets are replicated across regions; fetch from another region |
| **API server** | Server fails | Stateless: the LB redirects traffic to other API servers |
| **Metadata cache** | Node fails | Replicated; read from other nodes; bring up a replacement |
| **Metadata DB** | Master fails | Promote a slave to master; add a new slave |
| **Metadata DB** | Slave fails | Read from another slave; replace the failed one |
| **Notification service** | Server fails | Every online user holds a long-poll connection; Dropbox reported **over 1 million open connections per machine** (2012). Lost clients must reconnect elsewhere, and **reconnecting them all is slow** |
| **Offline backup queue** | Queue fails | Queues are replicated; consumers may need to re-subscribe to the backup queue |

### Measured: notification server failure

We dropped all **2,000** long-poll connections and restarted the server:

| Client reconnect strategy | Peak reconnects in one 100 ms window |
| --- | --- |
| Retry immediately | **959** |
| Random 0–3 s jitter | **166** (5.8× lower) |

Even with jitter, all 2,000 clients were back within 4 seconds. At a million connections per machine the burst is 500× larger, which is why **jittered, backed-off reconnects** and capacity headroom on the remaining servers matter. Because events live in the per-user log, **no notifications were lost** while clients were disconnected: they resume from their cursor.

```mermaid
flowchart TD
    DOWN["Notification server dies"] --> LOST["All its long polls drop"]
    LOST --> JIT["Clients wait random jitter + backoff"]
    JIT --> NEW["Reconnect to another server"]
    NEW --> CUR["Poll with saved cursor"]
    CUR --> REPLAY["Server replays missed events<br/>from the per-user log"]
```

---

# 14. Step 4: Wrap-Up

The design combines **strong consistency, low bandwidth and fast sync** across two flows: **managing file metadata** and **file sync**, plus a **notification service** using long polling.

## 14.1 Alternative: upload directly to cloud storage

| | Through block servers (our design) | Directly from the client to cloud storage |
| --- | --- | --- |
| Transfers | Client → block server → cloud (twice) | Client → cloud (once): **faster** |
| Chunking/compression/encryption logic | **One place** (block servers) | Re-implemented on iOS, Android and web: **error-prone, more effort** |
| Encryption trust | Server-side | On the client, which **can be hacked or manipulated** |

```mermaid
flowchart LR
    subgraph ours["Our design"]
        C1["Client"] --> BS["Block servers<br/>chunk, compress, encrypt"] --> S1[("Cloud storage")]
    end
    subgraph direct["Alternative"]
        C2["Client<br/>chunk, compress, encrypt"] --> S2[("Cloud storage")]
    end
```

(Real products often mix the two: clients do chunking and hashing so they can skip blocks the server already has, while uploads go through pre-signed URLs. That's a trade-off worth discussing in the interview.)

## 14.2 Alternative: a separate presence service

Moving online/offline logic out of the notification servers into a **presence service** lets other services reuse it.

## The complete architecture

```mermaid
flowchart TB
    subgraph clients["Clients (web, desktop, mobile)"]
        CL["Sync client<br/>local block index, cursor"]
    end
    CL -->|"resumable upload / download"| BS["Block servers<br/>CDC chunk, compress, AES-GCM, dedup"]
    CL -->|"metadata, revisions, sharing"| LB["Load balancer (active + standby)"]
    CL <-->|"long poll with cursor"| NS["Notification service"]
    LB --> API["API servers (stateless)"]
    API --> MC[("Metadata cache<br/>versioned, invalidated on write")]
    API --> MDB[("Metadata DB (relational, ACID)<br/>sharded by namespace, replicated")]
    API --> NS
    NS --> OBQ[["Per-user event log /<br/>offline backup queue"]]
    BS --> S3A[("Cloud storage, region A")]
    S3A -->|"cross-region replication"| S3B[("Cloud storage, region B")]
    S3A -->|"lifecycle rules"| COLD[("Cold storage<br/>Glacier tiers")]
    S3A -->|"upload-completion callback"| API
```

---

# 15. Mock Interview Walkthrough

```mermaid
gantt
    title Google Drive interview, 45 minutes
    dateFormat HH:mm
    axisFormat %H:%M
    section Step 1
    Features, clients, encryption, 10 GB, DAU    : 00:00, 3m
    Non-functional requirements and estimate     : 00:03, 3m
    section Step 2
    Single server, APIs, resumable upload        : 00:06, 5m
    Sharding, S3 replication, improved design    : 00:11, 4m
    Sync conflicts                               : 00:15, 3m
    High-level components                        : 00:18, 4m
    section Step 3
    Block servers - chunk, compress, encrypt, delta : 00:22, 6m
    Consistency and metadata schema              : 00:28, 4m
    Upload and download flows                    : 00:32, 3m
    Notification service, long polling           : 00:35, 2m
    Save storage, failure handling               : 00:37, 4m
    section Step 4
    Wrap-up and alternatives                     : 00:41, 4m
```

### Talking track

| Phase | What to say |
| --- | --- |
| Scope | "Upload, download, sync, revisions, sharing and notifications on web and mobile; any file up to 10 GB; encrypted at rest; 10M DAU. Reliability first, then sync speed and bandwidth." |
| Estimate | "500 PB allocated (50M × 10 GB) but ~10 TB/day actually written; ~240 upload QPS, 480 peak." |
| Evolution | "Start with one server; shard by user when it fills; move files to S3 with cross-region replication; add a load balancer, more web servers and a replicated, sharded metadata DB." |
| APIs | "Simple and resumable upload (session URI, Content-Range, resume after interruption), download, list_revisions; all authenticated over HTTPS." |
| Conflicts | "First processed version wins (a version check in a transaction); the loser keeps both copies to merge." |
| Block servers | "Split into ≤ 4 MB blocks, compress by file type, encrypt, upload only changed blocks. Content-defined chunking or rsync-style rolling checksums handle inserts." |
| Consistency | "Strong consistency: relational DB for ACID; invalidate or version cache entries on write." |
| Flows | "Upload: metadata (pending) and blocks in parallel, completion callback, status uploaded, notify others. Download: notified, fetch metadata, fetch missing blocks." |
| Notifications | "Long polling (one-way, infrequent), with an offline backup queue; cursors make replay easy." |
| Storage | "Dedup blocks by hash, limit or thin versions, move cold data to Glacier." |
| Failures | "Standby LB via heartbeats, stateless API servers, replicated cache/DB/S3, and jittered reconnects for notification servers." |

---

# 16. Interview Questions and Answers

**Q1. What are the key requirements?**
A: Upload, download, sync across devices, revisions, sharing and notifications; any file type up to 10 GB; encryption at rest; 10M DAU. Non-functional: reliability (no data loss), fast sync, low bandwidth, scalability, high availability.

**Q2. Walk through the estimate.**
A: 50M users × 10 GB = 500 PB allocated. Uploads: 10M × 2 per day ÷ 86,400 ≈ 240 QPS, 480 at peak. Actual new data: 10M × 2 × 500 KB = 10 TB/day.

**Q3. Why support resumable uploads, and how do they work?**
A: Large files on flaky networks shouldn't restart from zero. The client gets a session URI, sends chunks with `Content-Range`, and after an interruption asks the server what it has (`bytes */total` → `308` with `Range`), then continues from there. Our interrupted 20 MB upload sent exactly 1.000× the file size.

**Q4. How did the design evolve from a single server?**
A: Shard storage by user_id when space ran out; move files to S3 with same-region and cross-region replication; add a load balancer and more web servers; move the metadata DB off the server with replication and sharding.

**Q5. How do you resolve sync conflicts?**
A: The first version processed wins; the later one gets a conflict, implemented with a version check in a transaction (`UPDATE ... WHERE latest_version = base`). The losing user sees both copies and merges or picks one. In 50 simultaneous-edit rounds we got exactly one winner each time.

**Q6. What do block servers do?**
A: Split files into blocks (≤ 4 MB), compress each block (by file type), encrypt it, and upload only blocks that are new or changed to cloud storage, recording block hashes in the metadata DB.

**Q7. What is delta sync, and what's its weakness with fixed-size blocks?**
A: Uploading only changed blocks. With fixed-size blocks, inserting or deleting bytes shifts all later block boundaries, so everything after the edit looks changed: inserting 100 bytes into our 20 MB file re-uploaded all 20 MB.

**Q8. How do you make delta sync robust to insertions?**
A: Content-defined chunking (boundaries chosen by a rolling hash of the content) or rsync's rolling-checksum matching at any offset. For a 100-byte insert, CDC uploaded 1.6 MB and rsync sent 22 KB.

**Q9. Should you compress before or after encrypting?**
A: Before. Ciphertext looks random and doesn't compress: compress → encrypt left 34% of the size, encrypt → compress left 100%.

**Q10. Which compression algorithm would you use?**
A: It depends on the file type: text compresses well (zstd to 34%, bz2 to 23%), while JPEG, video and encrypted data don't compress, so skip them. zstd is a good default (197 MB/s on text vs 15 MB/s for bz2).

**Q11. Why does the system need strong consistency, and how do you get it?**
A: A file must never look different on different clients at the same time. Use a relational DB (ACID) for metadata, and keep the cache consistent by invalidating or versioning entries on every write.

**Q12. Isn't deleting the cache entry on write enough?**
A: Not quite: a slow reader can repopulate the cache with an old value after the delete. In our test that left 1 of 300 keys stale until its TTL. Versioned write-through (the cache only accepts newer versions) left 0.

**Q13. Describe the metadata schema.**
A: User, Device (with push_id; many per user), Namespace (a user's root), File (latest state), File_version (read-only history) and Block (block hash and order per version). Any version is rebuilt by joining its blocks in order.

**Q14. Why make file_version rows read-only?**
A: To guarantee the integrity of revision history: new versions are appended, never modified. We enforced it with a trigger.

**Q15. Walk through the upload flow.**
A: In parallel: (1) the client adds metadata, the DB stores it with status pending, and the notification service tells other clients a file is coming; (2) the client uploads to block servers, which chunk, compress, encrypt and store blocks; cloud storage sends a completion callback, status becomes uploaded, and other clients are notified.

**Q16. Walk through the download flow.**
A: The notification service (or the offline queue, on reconnect) tells the client something changed; the client fetches the metadata from the API servers, then downloads the blocks it doesn't have from block servers (which read cloud storage) and rebuilds the file.

**Q17. Why long polling rather than WebSocket for notifications?**
A: The traffic is one-way (server to client) and infrequent, without bursts. Dropbox uses long polling. WebSocket shines for real-time bidirectional traffic like chat.

**Q18. How do offline clients catch up?**
A: Changes are kept in an offline backup queue. In our design, a per-user event log is read with a cursor, so a reconnecting client asks for "everything after event X". 50 offline phones got all 100 missed changes.

**Q19. How do you save storage?**
A: Deduplicate blocks by hash (CDC dedup stored 10 versions in 34% of the space of full copies), limit or thin versions (time-based thinning kept 31 of 1,256 versions while still reaching back 29 days), and move cold data to Glacier (about 67–77% cheaper for 80% cold data).

**Q20. Why isn't "keep the last 100 versions" ideal?**
A: For heavily edited files it covers only a short time (1.3 days in our simulation). Age-based thinning keeps recent versions densely and older ones sparsely.

**Q21. What happens when a notification server fails?**
A: All its long-poll clients lose their connections and must reconnect elsewhere. That's slow at a million connections per machine, and a thundering herd without jitter: our 2,000 clients hit 959 reconnects in 100 ms when retrying immediately vs 166 with 0–3 s jitter. Cursors ensure no events are lost.

**Q22. How do you handle a metadata DB master failure?**
A: Promote a replica to master and add a new replica; if a replica fails, read from others and replace it.

**Q23. Why not upload directly from clients to cloud storage?**
A: It is faster (one transfer instead of two), but chunking, compression and encryption would have to be implemented on every platform, and clients can be tampered with, so encryption logic is better centralized in block servers.

**Q24. How is data encrypted, and how is tampering detected?**
A: Each block is encrypted with AES-256-GCM (in practice with per-file keys wrapped by a key-management service). GCM authenticates the ciphertext: flipping a single bit made decryption fail (`InvalidTag`).

**Q25. How would you design sharing?**
A: An ACL table (file or folder, grantee, role) checked by API servers on every metadata and download request, with share events sent through the notification service to the recipient's devices.

---

# 17. Cheat Sheet

```mermaid
flowchart LR
    C["Client"] -->|"1. metadata"| API["API servers"] --> DB[("Relational metadata DB<br/>file, file_version, block")]
    C -->|"2. blocks"| BS["Block servers<br/>CDC, compress, encrypt, dedup"] --> S3[("S3, 2 regions")] --> GL[("Glacier")]
    S3 -->|"3. callback"| API
    API -->|"4. notify"| NS["Notification service<br/>long poll + cursor"] --> C2["Other devices"]
```

## Key numbers

| Item | Value |
| --- | --- |
| Users | 50M signed up, 10M DAU |
| Allocated storage | 50M × 10 GB = 500 PB |
| Data written | ~10 TB/day |
| Upload QPS | ~240 (peak 480) |
| File size limit | 10 GB |
| Block size | ≤ 4 MB (Dropbox) |
| Resumable chunk size | multiple of 256 KiB (except the last chunk) |
| Notification connections | > 1M per machine (Dropbox, 2012) |

## Measured in this guide

| Experiment | Result |
| --- | --- |
| Text compression (zstd / bz2) | 34% / 23%; media ~99–100% |
| Encrypt then compress | 100% (no gain) vs 34% compress then encrypt |
| Insert 100 bytes into 20 MB | Fixed blocks 20 MB, CDC 1.6 MB, rsync 22 KB |
| 10 versions with dedup | Full 200 MB → CDC 67 MB |
| Interrupted resumable upload | 1.000× bytes sent, SHA-256 verified |
| Concurrent edits | 50/50 rounds with exactly one winner |
| Cache strategies | Stale keys left: 300 / 1 / 0 of 300 |
| Notifications | p50 1 ms; offline replay 100/100; 93.5% of polls empty |
| Reconnect storm | Peak 959 → 166 per 100 ms with jitter |
| Version thinning | 1,256 → 31 versions, same 29-day reach |
| Cold storage, 80% cold | −67% (Flexible) / −77% (Deep Archive) |

## Checklist

- [ ] Clarify features, clients, file types, encryption, size limit, DAU
- [ ] Non-functional requirements and estimate
- [ ] Single server, APIs (resumable upload), scale out (sharding, S3 replication)
- [ ] Sync conflicts: first write wins, keep both copies
- [ ] High-level components including notification service and offline backup queue
- [ ] Block servers: chunk, compress, encrypt, delta sync
- [ ] Strong consistency: ACID DB, cache invalidation
- [ ] Metadata schema; upload and download flows
- [ ] Long polling; save storage (dedup, versions, cold storage); failure handling
- [ ] Wrap-up: direct upload vs block servers; presence service

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 15
- Google Drive API, "Upload file data" (resumable uploads); Google Cloud Storage, "Perform resumable uploads"
- Tridgell and Mackerras, "The rsync algorithm" (1996); librsync
- Xia et al., "FastCDC: a Fast and Efficient Content-Defined Chunking Approach for Data Deduplication" (USENIX ATC 2016)
- Neil Fraser, "Differential Synchronization"
- "How We've Scaled Dropbox" (talk, 2012); Dropbox security white paper
- Amazon S3 pricing and S3 Glacier storage classes

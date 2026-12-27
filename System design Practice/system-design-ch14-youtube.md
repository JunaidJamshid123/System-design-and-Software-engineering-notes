# Design YouTube

### A complete guide to Chapter 14 of *System Design Interview*: scope and estimation, CDN and blob storage, the upload and streaming flows, streaming protocols, transcoding (containers, codecs, the DAG model and its architecture), speed, safety and cost optimizations, error handling and interview questions

> **What this covers:** how a video platform (YouTube, Netflix, Hulu) lets creators upload videos and viewers stream them smoothly on any device. It follows the book's four steps:
> - the clarifying questions and the estimate (150 TB/day of uploads; $150,000/day of CDN)
> - the three-part design (client, CDN, API servers)
> - the **upload flow** (blob storage → transcoding → transcoded storage → CDN, with a completion queue) and the **streaming flow** (DASH/HLS from the nearest CDN edge)
> - the deep dive: **transcoding** with a **DAG** (preprocessor, DAG scheduler, resource manager, task workers, temporary storage)
> - **optimizations**: parallel GOP-chunked uploads, upload centers, message queues, pre-signed URLs, DRM/AES/watermarks, and long-tail CDN cost savings
> - the **error-handling playbook**
>
> **Verified examples:** this guide is built from real video processing with ffmpeg on a 60-second 1080p phone-style video (19.2 Mbps, 144 MB):
> - a 5-rung bitrate ladder
> - H.264 vs HEVC vs VP9 vs AV1 at the same bitrate
> - GOP splitting with every chunk independently decodable
> - chunked parallel transcoding re-joined frame-exact
> - encrypted HLS with a master playlist
> - a working DAG scheduler with worker crashes and malformed uploads
> - pre-signed URLs (real S3 SigV4 plus a verified local implementation)
> - resumable parallel uploads
> - an adaptive bitrate simulation and the long-tail CDN cost model

---

## Table of contents

| Part | Topic |
| --- | --- |
| 0 | Why "just upload and play" is hard |
| 1 | Step 1: Understand the problem and establish design scope |
| 2 | Step 2: High-level design (client, CDN, API servers) |
| 3 | Step 2: Video uploading flow |
| 4 | Step 2: Video streaming flow and streaming protocols |
| 5 | Step 3: Video transcoding (why, containers, codecs, bitrate ladder) |
| 6 | Step 3: The DAG model and transcoding architecture |
| 7 | Step 3: Speed optimizations |
| 8 | Step 3: Safety optimizations |
| 9 | Step 3: Cost-saving optimizations |
| 10 | Step 3: Error handling |
| 11 | Step 4: Wrap-up (scaling, live streaming, takedowns) |
| 12 | Mock interview walkthrough |
| 13 | Interview questions and answers |
| 14 | Cheat sheet |

---

# 0. Why "Just Upload and Play" Is Hard

Creators upload, viewers press play. Underneath:

```mermaid
mindmap
  root((Video platform))
    Upload
      Large files
      Flaky mobile networks
      Security
    Processing
      Transcoding
      Many resolutions and codecs
      Thumbnails and watermarks
    Delivery
      Global CDN
      Adaptive bitrate
      Phones, browsers, TVs
    Cost
      CDN bandwidth
      Storage of every version
    Safety
      Copyright protection
      Takedowns
```

YouTube in 2020, as quoted in the book: 2 billion monthly users, 5 billion videos watched a day, 50 million creators, $15.1 billion in ad revenue in 2019, 37% of mobile internet traffic, and 80 languages. **Enormous, global and expensive to run.** The same design applies to Netflix and Hulu.

---

# 1. Step 1: Understand the Problem and Establish Design Scope

## 1.1 Clarifying conversation

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer
    C->>I: What features are important?
    I-->>C: Upload a video and watch a video.
    C->>I: Which clients?
    I-->>C: Mobile apps, web browsers, smart TVs.
    C->>I: Daily active users?
    I-->>C: 5 million.
    C->>I: Average daily time on the product?
    I-->>C: 30 minutes.
    C->>I: International users?
    I-->>C: Yes, a large percentage.
    C->>I: Supported resolutions?
    I-->>C: Most video resolutions and formats.
    C->>I: Encryption?
    I-->>C: Yes.
    C->>I: File size limit?
    I-->>C: Small and medium videos, max 1 GB.
    C->>I: Can we use existing cloud infrastructure?
    I-->>C: Yes, it is recommended.
```

## 1.2 What we design

| Feature | |
| --- | --- |
| Fast video uploads | |
| Smooth video streaming | |
| Change video quality | Manually or automatically |
| Low infrastructure cost | |
| High availability, scalability, reliability | |
| Clients | Mobile apps, web browsers, smart TVs |

## 1.3 Back-of-the-envelope estimation

| Assumption / step | Value |
| --- | --- |
| DAU | 5 million |
| Videos watched per user per day | 5 |
| Users who upload one video a day | 10% |
| Average video size | 300 MB |
| **Daily storage** | 5M × 10% × 300 MB = **150 TB/day** |
| CDN price (CloudFront, US traffic) | ~$0.02 per GB |
| **Daily CDN cost** | 5M × 5 × 0.3 GB × $0.02 = **$150,000/day** |

```mermaid
flowchart LR
    U["5M DAU"] -->|"× 10% × 300 MB"| ST["150 TB of uploads/day"]
    U -->|"× 5 videos × 0.3 GB"| BW["7.5 PB streamed/day"]
    BW -->|"× $0.02/GB"| COST["$150,000/day CDN"]
```

**Checking the price today:** CloudFront's list price for the US and Europe starts at $0.085/GB for the first 10 TB a month and falls step by step to **$0.020/GB above 5 PB a month**. Our scale is about **225 PB/month** (7.5 PB × 30), so the effective list rate works out to **$0.0202/GB**: the book's $0.02 is right at this volume. At 100 TB/month it would be $0.0705/GB.

**Our own additions:**
- Transcoded versions add storage too. Our 5-rung ladder came to **55% of the source size**, so +82.6 TB/day on top of 150 TB of originals.
- Uncompressed video is huge: 1 hour of 1080p60 is **672 GB** (1920 × 1080 × 1.5 bytes × 60 fps × 3,600 s). Our 60-second 1080p30 clip would be 5.6 GB raw versus 144 MB as a phone-style H.264 file.

### Key takeaways

- Scope: upload and watch; phones, browsers and TVs; 5M DAU; international; 1 GB max; use the cloud.
- 150 TB/day of new storage (more with transcoded copies); $150K/day of CDN, which makes CDN cost the main thing to optimize.

---

# 2. Step 2: High-Level Design

Use **existing cloud services** (CDN and blob storage) instead of building them:
- Interviews are about choosing the right technology, not reinventing it. "Blob storage for source videos" is enough detail.
- Scalable blob storage and CDNs are extremely complex and costly to build. **Netflix uses AWS**; **Facebook uses Akamai's CDN**.

```mermaid
flowchart LR
    C["Client<br/>computer, phone, smart TV"] -->|"streaming video"| CDN["CDN"]
    C -->|"everything else"| API["API servers"]
```

| Component | Role |
| --- | --- |
| **Client** | Computer, mobile phone, smart TV |
| **CDN** | Stores and streams videos; pressing play streams from the CDN |
| **API servers** | Everything else: feed recommendations, generating upload URLs, updating the metadata DB and cache, sign-up, etc. |

The two flows to design: **video uploading** and **video streaming**.

---

# 3. Step 2: Video Uploading Flow

```mermaid
flowchart LR
    U["User"] --> LB["Load balancer"]
    LB --> API["API servers"]
    API --> MDB[("Metadata DB")]
    API --> MC[("Metadata cache")]
    U --> OS[("Original storage<br/>blob")]
    OS --> TS["Transcoding servers"]
    TS --> TST[("Transcoded storage<br/>blob")]
    TST --> CDN["CDN"]
    TS --> CQ[["Completion queue"]]
    CQ --> CH["Completion handler"]
    CH --> MDB
    CH --> MC
```

| Component | Role |
| --- | --- |
| User | Uploads from a computer, phone or smart TV |
| Load balancer | Spreads requests across API servers |
| API servers | Handle all requests except streaming |
| **Metadata DB** | Video metadata; **sharded and replicated** |
| **Metadata cache** | Video metadata and user objects, for performance |
| **Original storage** | Blob storage for original uploads (a BLOB is binary data stored as a single entity) |
| **Transcoding servers** | Video transcoding (encoding): convert to formats such as MPEG and HLS for each device and bandwidth |
| **Transcoded storage** | Blob storage for transcoded files |
| **CDN** | Caches videos; plays them when the user clicks play |
| **Completion queue** | Message queue of "transcoding finished" events |
| **Completion handler** | Workers that pull completion events and update the metadata cache and DB |

The upload runs as **two processes in parallel**: (a) upload the actual video and (b) update the metadata.

## 3.1 Flow a: upload the actual video

```mermaid
sequenceDiagram
    participant U as User
    participant OS as Original storage
    participant T as Transcoding servers
    participant TS as Transcoded storage
    participant CDN as CDN
    participant Q as Completion queue
    participant H as Completion handler
    participant M as Metadata DB and cache
    participant A as API servers
    U->>OS: 1. upload video
    T->>OS: 2. fetch and transcode
    par 3a
        T->>TS: transcoded videos
        TS->>CDN: 3a.1 distribute to CDN
    and 3b
        T->>Q: completion event
        H->>Q: 3b.1 pull events
        H->>M: 3b.1.a/b update metadata DB and cache
    end
    A-->>U: 4. video uploaded and ready to stream
```

## 3.2 Flow b: update the metadata

While the file uploads, the client **in parallel** sends the metadata (file name, size, format...). API servers update the metadata cache and DB.

```mermaid
sequenceDiagram
    participant U as User
    participant LB as Load balancer
    participant A as API servers
    participant C as Metadata cache
    participant D as Metadata DB
    U->>LB: update metadata (name, size, format)
    LB->>A: forward
    A->>C: write
    A->>D: write
```

```sql
CREATE TABLE video (
    video_id      BIGINT PRIMARY KEY,
    owner_id      BIGINT NOT NULL,
    title         VARCHAR(200),
    size_bytes    BIGINT,
    status        VARCHAR(16),     -- UPLOADING, PROCESSING, READY, FAILED, TAKEN_DOWN
    original_url  TEXT,            -- blob location of the source
    manifest_url  TEXT,            -- e.g. https://cdn.example.com/v/{id}/master.m3u8
    duration_s    REAL,
    created_at    TIMESTAMP
);
CREATE TABLE video_rendition (video_id BIGINT, name VARCHAR(16), codec VARCHAR(16), bitrate_kbps INT, url TEXT,
                              PRIMARY KEY (video_id, name));
```

### Key takeaways

- Two parallel processes: upload the bytes to blob storage, and write metadata through the API.
- Transcoding output goes to transcoded storage and the CDN; a completion queue and handler update the metadata.

---

# 4. Step 2: Video Streaming Flow

**Downloading** copies the whole video to the device first. **Streaming** continuously receives small pieces, so playback starts immediately.

A **streaming protocol** standardizes how video data is transferred:

| Protocol | Notes |
| --- | --- |
| **MPEG-DASH** | Dynamic Adaptive Streaming over HTTP (MPEG standard) |
| **Apple HLS** | HTTP Live Streaming |
| Microsoft Smooth Streaming | |
| Adobe HTTP Dynamic Streaming (HDS) | |

You don't need to memorize them. What matters: **different protocols support different encodings and players**, so choose one that fits your clients.

Videos are streamed **directly from the CDN**: the nearest edge server delivers them with little latency.

```mermaid
flowchart LR
    D1["Phone"] --> E1["CDN edge, nearby"]
    D2["Laptop"] --> E2["CDN edge, nearby"]
    D3["Smart TV"] --> E3["CDN edge, nearby"]
    E1 -.-> O[("Transcoded storage<br/>origin")]
    E2 -.-> O
    E3 -.-> O
```

## 4.1 What HLS actually looks like (generated by our pipeline)

The **master playlist** lists each rendition (the bitrate ladder); the player picks one and can switch at any segment boundary:

```
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-MEDIA:TYPE=AUDIO,GROUP-ID="group_aud",NAME="audio_4",DEFAULT=YES,URI="audio/index.m3u8"
#EXT-X-STREAM-INF:BANDWIDTH=5658790,RESOLUTION=1920x1080,CODECS="avc1.640028,mp4a.40.2",AUDIO="group_aud"
1080p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=3231033,RESOLUTION=1280x720,CODECS="avc1.64001f,mp4a.40.2",AUDIO="group_aud"
720p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1686004,RESOLUTION=854x480,CODECS="avc1.64001f,mp4a.40.2",AUDIO="group_aud"
480p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1022873,RESOLUTION=640x360,CODECS="avc1.64001e,mp4a.40.2",AUDIO="group_aud"
360p/index.m3u8
```

Each **media playlist** lists 4-second segments (15 per rendition for our 60-second video):

```
#EXTM3U
#EXT-X-TARGETDURATION:4
#EXT-X-PLAYLIST-TYPE:VOD
#EXT-X-KEY:METHOD=AES-128,URI="https://keys.example.com/v/abc123/key",IV=0x6f5092ecdf2188eb675e34bee9f7b227
#EXTINF:4.000000,
seg_000.ts
#EXTINF:4.000000,
seg_001.ts
...
#EXT-X-ENDLIST
```

```mermaid
sequenceDiagram
    participant P as Player
    participant CDN as CDN edge
    P->>CDN: GET master.m3u8
    CDN-->>P: list of renditions
    P->>CDN: GET 720p/index.m3u8
    CDN-->>P: list of segments
    P->>CDN: GET 720p/seg_000.ts
    P->>CDN: GET 720p/seg_001.ts
    Note over P: bandwidth drops
    P->>CDN: GET 480p/seg_002.ts
    Note over P: bandwidth recovers
    P->>CDN: GET 1080p/seg_003.ts
```

## 4.2 Adaptive bitrate (ABR): measured

The point of a ladder is switching quality as the network changes. We simulated 100 ten-minute viewings over mobile bandwidth traces (median 2.7 Mbps, below 1 Mbps 9% of the time, short tunnels), using our measured rendition bitrates and 4-second segments:

| Player strategy | Startup | Rebuffering per 10 min | Average bitrate | Quality switches |
| --- | --- | --- | --- | --- |
| Always 1080p | 4.7 s | **335.8 s** | 5,147 kbps | 0 |
| Always 360p | 0.8 s | 0.2 s | 932 kbps | 0 |
| **Throughput-based ABR** | 0.8 s | **0.3 s** | **2,481 kbps** | 18.8 |
| Buffer-based ABR | 0.5 s | 1.7 s | 3,310 kbps | 59.0 |
| Throughput + buffer guard | 0.5 s | 0.3 s | 2,462 kbps | 19.5 |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#dc2626"
---
xychart-beta
    title "Rebuffering per 10-minute video (seconds)"
    x-axis ["Always 1080p", "Always 360p", "Throughput ABR", "Buffer ABR", "Hybrid ABR"]
    y-axis "seconds stalled" 0 --> 350
    bar [335.8, 0.2, 0.3, 1.7, 0.3]
```

Fixed 1080p stalled for more than half the video; fixed 360p never stalled but looked poor. ABR got **2.7× the bitrate of 360p with almost no stalls**. This is why the requirements say "change video quality" and why transcoding into a ladder is mandatory.

```python
def throughput_abr(history, buffer_s, ladder):
    """Pick the highest rendition below 80% of the recent measured throughput."""
    if not history: return 1                                               # start low for a fast start
    recent = [kbps for kbps, *_ in history[-3:]]
    estimate = len(recent) / sum(1 / x for x in recent) * 0.8              # harmonic mean, 20% safety margin
    return max([i for i, (_, kbps) in enumerate(ladder) if kbps <= estimate] or [0])
```

### Key takeaways

- Streaming = small segments over HTTP (DASH/HLS) from the nearest CDN edge.
- A master playlist lists renditions; players switch per segment (ABR).
- Measured: ABR avoided 336 s of stalls per 10 minutes compared with fixed 1080p.

---

# 5. Step 3: Video Transcoding

Recorded videos come in device-specific formats. To play smoothly everywhere, they must be encoded into compatible **bitrates** and formats. (Bitrate is the rate bits are processed over time: higher usually means better quality, more processing power and faster internet needed.)

## 5.1 Why transcode

| Reason | |
| --- | --- |
| **Raw video is huge** | An hour of HD at 60 fps can take hundreds of GB (672 GB uncompressed at 1080p60) |
| **Compatibility** | Many devices and browsers only support certain formats |
| **Quality vs bandwidth** | High resolution for fast networks, low resolution for slow ones |
| **Changing networks** | Especially on mobile, switching quality automatically or manually keeps playback continuous |

## 5.2 Container vs codec

```mermaid
flowchart TB
    subgraph container["Container (.mp4, .mov, .avi, .webm, .ts)"]
        V["Video stream<br/>codec: H.264 / HEVC / VP9 / AV1"]
        A["Audio stream<br/>codec: AAC / Opus"]
        M["Metadata<br/>duration, resolution, timestamps"]
    end
```

| Part | What it is | Examples |
| --- | --- | --- |
| **Container** | The "basket" holding video, audio and metadata; you can tell it from the file extension | .avi, .mov, .mp4 |
| **Codec** | Compression/decompression algorithm that shrinks video while keeping quality | H.264, VP9, HEVC (and the newer AV1) |

Our 720p output, inspected with `ffprobe`: container `mov,mp4,m4a,3gp,3g2,mj2` (MP4), video stream `h264` at 1280×720 and 2,809 kbps, audio `aac` at 128 kbps.

## 5.3 The bitrate ladder (measured)

Source: 60 s, 1080p30, H.264, 19.2 Mbps, **144 MB**. Encoded with x264 (`veryfast`, capped bitrate, 2-second keyframe interval) on 2 CPU cores:

| Rendition | Target | Actual | Size | Encode time | Speed |
| --- | --- | --- | --- | --- | --- |
| 1080p | 5,000 kbps | 5,019 kbps | 37.6 MB | 28.7 s | 2.1× realtime |
| 720p | 2,800 kbps | 2,812 kbps | 21.1 MB | 18.6 s | 3.2× |
| 480p | 1,400 kbps | 1,407 kbps | 10.6 MB | 11.9 s | 5.1× |
| 360p | 800 kbps | 804 kbps | 6.0 MB | 8.9 s | 6.7× |
| 240p | 400 kbps | 405 kbps | 3.0 MB | 6.8 s | 8.8× |
| Audio AAC | 128 kbps | 128 kbps | 0.97 MB | 0.7 s | |
| **Total** | | | **79.3 MB (55% of the source)** | **75.6 s** | |

Encoding the full ladder took **1.26 seconds of compute per second of video** on 2 cores. That's why transcoding is "computationally expensive and time-consuming", and why parallelism matters (Parts 6–7).

```bash
ffmpeg -i src.mp4 -an -vf scale=-2:720 -c:v libx264 -preset veryfast \
       -b:v 2800k -maxrate 2996k -bufsize 5600k \
       -g 60 -keyint_min 60 -sc_threshold 0 \
       v_720p.mp4            # fixed 2 s GOP: keyframes align across renditions, so players can switch cleanly
```

## 5.4 Codecs compared at the same bitrate (measured)

10 s of 720p (a zooming Mandelbrot, so detail changes constantly), all at a 600 kbps target, compared with the lossless source:

| Codec (encoder, preset) | Actual bitrate | Encode time | SSIM | PSNR |
| --- | --- | --- | --- | --- |
| H.264 (x264 veryfast) | 663 kbps | **3.0 s** | 0.929 | 29.6 dB |
| H.264 (x264 medium) | 617 kbps | 6.5 s | 0.941 | 30.0 dB |
| HEVC (x265 fast) | 649 kbps | 11.0 s | 0.947 | 30.4 dB |
| VP9 (libvpx, good, cpu-used 4) | 659 kbps | 15.6 s | **0.953** | **31.7 dB** |
| AV1 (SVT-AV1 preset 8) | **471 kbps** | 19.0 s | 0.949 | 30.5 dB |

Newer codecs give **better quality per bit**: AV1 used **29% fewer bits** than H.264 veryfast and still scored higher. The cost is **3–6× more encoding time**. H.264 remains the compatibility baseline every device plays.

That's the trade-off behind the cost optimizations in Part 9: spend extra encoding effort on popular videos (bandwidth savings multiply with every view), and keep the long tail cheap.

> A pitfall we hit: our first test clip used ffmpeg's `noise` filter, which repeats a shifted noise pattern. VP9's motion search predicted it almost perfectly (42 dB versus about 30 dB for every other codec), which made the comparison meaningless. Synthetic test content can mislead, so check that the source behaves like real footage.

### Key takeaways

- Transcode for size, compatibility and adaptive quality.
- Container = wrapper (.mp4); codec = compression (H.264, VP9, HEVC, AV1).
- Measured: a 5-rung ladder is 55% of the source size and costs ~1.3 s of compute per second of video on 2 cores; newer codecs save bits but cost 3–6× more encoding time.

---

# 6. Step 3: The DAG Model and Transcoding Architecture

Transcoding is expensive, and **creators have different needs**: watermarks, their own thumbnails, HD uploads or not. To support different pipelines with **high parallelism**, let client programmers define the tasks. Facebook's streaming video engine (SVE) uses a **directed acyclic graph (DAG)** programming model: tasks in stages that run sequentially or in parallel.

```mermaid
flowchart LR
    O["Original video"] --> V["Video"]
    O --> AU["Audio"]
    O --> MD["Metadata"]
    V --> I["Inspection"]
    V --> VE["Video encodings"]
    V --> TH["Thumbnail"]
    V --> WM["Watermark"]
    AU --> AE["Audio encoding"]
    I --> AS["Assemble"]
    VE --> AS
    TH --> AS
    WM --> AS
    AE --> AS
    MD --> AS
    AS --> EV["Encoded video"]
```

| Task | Purpose |
| --- | --- |
| **Inspection** | Make sure the video has good quality and isn't malformed |
| **Video encodings** | Convert to different resolutions, codecs and bitrates |
| **Thumbnail** | Uploaded by the user or generated automatically |
| **Watermark** | Image overlay with identifying information |

Examples of encoded files (from our run): `1080p.mp4`, `720p.mp4`, `480p.mp4`, `360p.mp4`, `720p_watermarked.mp4`, `audio_128k.m4a`, `thumb.jpg`, `hls/master.m3u8`.

## 6.1 The architecture

```mermaid
flowchart LR
    OV["Original video"] --> PRE["Preprocessor"]
    PRE --> DAG["DAG scheduler"]
    DAG --> RM["Resource manager"]
    RM --> TW["Task workers"]
    TW --> EV["Encoded video"]
    PRE <--> TMP[("Temporary storage")]
    TW <--> TMP
```

### Preprocessor

1. **Video splitting** into **GOP** (Group of Pictures) chunks: a group of frames in a specific order, where each chunk is **independently playable**, usually a few seconds long.
2. **Splitting for old clients**: some old devices or browsers can't split videos, so the preprocessor does it for them.
3. **DAG generation** from **configuration files** written by client programmers.
4. **Caching data**: GOPs and metadata go to temporary storage so failed encodings can be **retried from persisted data**.

```mermaid
flowchart LR
    DL["download"] --> TR["transcode"]
```

A DAG with 2 nodes and 1 edge, generated from two config files. Our pipeline's configuration (abbreviated, Python):

```python
CONFIG = {
    "split_video":  {"after": [],              "cmd": lambda d: ["ffmpeg", "-i", d["src"], "-an", "-c", "copy", f"{d['tmp']}/video.mp4"]},
    "split_audio":  {"after": [],              "cmd": lambda d: ["ffmpeg", "-i", d["src"], "-vn", "-c", "copy", f"{d['tmp']}/audio.m4a"]},
    "metadata":     {"after": [],              "cmd": lambda d: ["ffprobe", "-show_format", "-show_streams", "-of", "json", d["src"]]},
    "inspect":      {"after": ["split_video"], "fn":  lambda d: inspect(d)},
    "thumbnail":    {"after": ["split_video"], "cmd": lambda d: ["ffmpeg", "-ss", "5", "-i", f"{d['tmp']}/video.mp4", "-frames:v", "1", f"{d['out']}/thumb.jpg"]},
    "audio_encode": {"after": ["split_audio"], "cmd": ...},
    "watermark":    {"after": ["inspect"],     "cmd": ...},
    "encode_1080p": {"after": ["inspect"],     "cmd": ...},   # also 720p, 480p, 360p
    "package_hls":  {"after": ["encode_1080p", "encode_720p", "encode_480p", "encode_360p", "audio_encode"], "cmd": ...},
}
```

### GOP splitting (measured)

```bash
ffmpeg -i src.mp4 -an -c:v copy -f segment -segment_time 2 -reset_timestamps 1 c_%03d.mp4
```

| Check | Result |
| --- | --- |
| Chunks from a 60 s video with a 2 s GOP | **30** chunks of 60 frames |
| First frame of every chunk | Keyframe (I-frame) |
| Chunks that failed to decode on their own | **0 / 30** |
| A file with a **10-second** GOP, asked for 2 s chunks | Only **3 chunks of 10 s**: cuts can only happen at keyframes |

```mermaid
flowchart LR
    subgraph gop1["GOP 1 (2 s)"]
        I1["I"] --> P1["P"] --> B1["B ... 60 frames"]
    end
    subgraph gop2["GOP 2 (2 s)"]
        I2["I"] --> P2["P"] --> B2["B ..."]
    end
    subgraph gop3["GOP 3 (2 s)"]
        I3["I"] --> P3["P"] --> B3["B ..."]
    end
    gop1 --> gop2 --> gop3
```

The **GOP length limits how finely you can split**, so encode uploads (or the client-side split) with short, fixed keyframe intervals.

### DAG scheduler

Splits the DAG into **stages** and puts tasks into the resource manager's task queue. The book's example: stage 1 splits the original into video, audio and metadata; stage 2 runs video encoding and thumbnail on the video and audio encoding on the audio.

Our scheduler computed these stages from the config:

```
Stage 1: metadata, split_audio, split_video
Stage 2: audio_encode, inspect, thumbnail
Stage 3: encode_1080p, encode_360p, encode_480p, encode_720p, watermark
Stage 4: package_hls
```

### Resource manager

```mermaid
flowchart LR
    TQ[["Task queue<br/>priority queue of tasks"]] --> TS["Task scheduler"]
    WQ[["Worker queue<br/>priority queue of worker utilization"]] --> TS
    TS --> RQ[["Running queue<br/>task + worker pairs"]]
    TS --> W["Task workers"]
```

1. Get the **highest-priority task** from the task queue.
2. Get the **optimal worker** from the worker queue.
3. Tell that worker to run the task.
4. Put the task/worker pair into the **running queue**.
5. Remove it from the running queue when the job is done.

Our scheduler's core loop:

```python
def schedule(self):
    with self.lock:
        while len(self.done) < len(self.cfg) and not self.failed:
            if self.task_queue and self.worker_queue:
                _, task = heapq.heappop(self.task_queue)        # 1. highest priority (longest remaining path first)
                _, worker = heapq.heappop(self.worker_queue)    # 2. least-loaded worker
                self.running[task] = worker                     # 4. running queue
                threading.Thread(target=self.run_task, args=(task, worker)).start()   # 3. run it
            else:
                self.lock.wait(timeout=0.2)                     # 5. a finished task frees a worker and its dependents
```

Priority = the **longest remaining path** through the DAG, so long encodes (1080p) start first and don't hold up the finish.

### Task workers and temporary storage

Workers run the DAG's tasks (encoders, thumbnail generators, watermarkers...). Temporary storage depends on the data: **metadata** is small and read often, so keep it in memory; **video and audio** go to blob storage. Everything is freed when processing completes.

## 6.2 Measured: the DAG on 2 workers

The full 12-task pipeline ran on the 60 s 1080p source. We made the worker running `encode_480p` **crash** on its first attempt:

| Task | Worker | Start (s) | End (s) | Result |
| --- | --- | --- | --- | --- |
| split_audio | worker-2 | 0.0 | 0.4 | ok |
| split_video | worker-1 | 0.0 | 0.4 | ok |
| audio_encode | worker-2 | 0.4 | 1.9 | ok |
| inspect | worker-1 | 0.4 | 5.2 | ok |
| metadata | worker-2 | 1.9 | 1.9 | ok |
| thumbnail | worker-2 | 1.9 | 2.2 | ok |
| encode_720p | worker-2 | 5.2 | 42.4 | ok |
| encode_1080p | worker-1 | 5.2 | 76.6 | ok |
| watermark | worker-2 | 42.4 | 80.7 | ok |
| encode_480p | worker-1 | 76.6 | 77.1 | **worker crashed** |
| encode_480p | **worker-3** (replacement) | 77.1 | 100.5 | ok |
| encode_360p | worker-2 | 80.7 | 98.1 | ok |
| package_hls | worker-2 | 100.5 | 100.8 | ok |

```mermaid
gantt
    title DAG execution on two workers (seconds as mm:ss)
    dateFormat mm:ss
    axisFormat %M:%S
    section worker-1
    split_video   : 00:00, 1s
    inspect       : 00:00, 5s
    encode_1080p  : 00:05, 71s
    encode_480p crash : crit, 01:16, 1s
    section worker-2
    split_audio   : 00:00, 1s
    audio_encode  : 00:01, 2s
    thumbnail     : 00:02, 1s
    encode_720p   : 00:05, 37s
    watermark     : 00:42, 38s
    encode_360p   : 01:20, 18s
    package_hls   : 01:40, 1s
    section worker-3
    encode_480p retry : 01:17, 23s
```

- Wall time **100.8 s** versus **195.4 s** of total task time: **1.94× faster** on 2 workers.
- The crashed task was retried on a new worker; all 12 tasks completed.

**Malformed uploads are non-recoverable**: stop the video's tasks and return an error to the client.

| Upload | What happened |
| --- | --- |
| Cut off at 20 MB of 144 MB (the header still claimed 60 s) | `inspect` returned "truncated upload: header says 60.0 s but only 8.2 s of video present" after **1.1 s**; the encodes never started |
| First 4 KB overwritten (corrupt header) | `split_video` returned "Invalid data found when processing input" after **0.1 s** |

The truncated file **decoded without a single error**; it just ended early. A decode check alone isn't enough: inspection must also compare the real length with what the header claims.

### Key takeaways

- The DAG model lets each creator's pipeline be configured, and independent tasks run in parallel.
- Preprocessor (GOP split, DAG generation, cache) → DAG scheduler (stages) → resource manager (task, worker and running queues) → workers, with temporary storage throughout.
- Measured: 1.94× on 2 workers; crashed workers are replaced and the task retried; malformed uploads stop fast.

---

# 7. Step 3: Speed Optimizations

## 7.1 Parallelize video uploading

Uploading the whole video as one unit is inefficient. **Split it into GOP-aligned chunks** (on the client, if it can) and upload them **in parallel**, which also makes uploads **resumable**.

```mermaid
flowchart LR
    V["Video file"] --> SPLIT["Client splits by GOP"]
    SPLIT --> G1["GOP 1"]
    SPLIT --> G2["GOP 2"]
    SPLIT --> G3["GOP 3"]
    SPLIT --> GN["GOP n"]
    G1 --> OS[("Original storage")]
    G2 --> OS
    G3 --> OS
    GN --> OS
```

**Measured:** a 144 MB video in **18 parts of 8 MB**, 4 parts in flight, with 25% of part attempts dropped mid-transfer and the app **killed halfway**:

| Step | Result |
| --- | --- |
| After the restart, the status call showed | 9/18 parts already stored, so only the missing 9 were uploaded |
| Dropped part attempts | 6, each retried individually |
| Bytes sent | **169 MB for a 144 MB file (1.17×)** |
| Reassembled file | SHA-256 **matches** the original |

Monte Carlo, flaky link (0.5% chance per MB that the connection drops):

| Strategy | Bytes sent for a 144 MB video |
| --- | --- |
| Whole file, restart on failure (each attempt succeeds 48.6% of the time) | **210 MB (1.46×)** |
| 8 MB parts, retry only the failed part | **147 MB (1.02×)** |

(In S3 this is **multipart upload**: each part gets its own pre-signed URL and is assembled at the end.)

## 7.2 Place upload centers close to users

Set up upload centers around the world, **using the CDN as upload centers**: people in the US upload to North America, people in China to Asia.

```mermaid
flowchart TB
    US["Users in the US"] --> NA["North America upload center"]
    EU["Users in Europe"] --> EUC["Europe upload center"]
    CN["Users in China"] --> AS["Asia upload center"]
    NA --> OS[("Original storage")]
    EUC --> OS
    AS --> OS
```

## 7.3 Parallelism everywhere

The path from original storage to the CDN is a chain where each step waits for the previous one's output:

```mermaid
flowchart LR
    OS[("Original storage")] --> DM["Download module"] --> EM["Encoding module"] --> UM["Upload module"] --> ES[("Encoded storage")] --> CDN["CDN"]
```

**Message queues** decouple the steps. The encoding module no longer waits for the download module; it processes whatever events are in its queue, in parallel.

```mermaid
flowchart LR
    OS[("Original storage")] --> Q1[["MQ"]] --> DM["Download module"] --> Q2[["MQ"]] --> EM["Encoding module"] --> Q3[["MQ"]] --> UM["Upload module"] --> Q4[["MQ"]] --> ES[("Encoded storage")] --> CDN["CDN"]
```

### Measured: GOP-chunk parallel transcoding

The same 720p encode of the 60 s source, done several ways:

| Approach | Time |
| --- | --- |
| Whole file, 1 thread | 24.5 s |
| Whole file, 2 threads | 20.6 s |
| 30 GOP chunks, 1 worker | 28.8 s (per-chunk overhead) |
| 30 GOP chunks, 2 single-thread workers | **20.0 s** |
| **One** 2 s chunk alone | **1.15 s**, so 30 machines could finish in about **1–2 s** |

The chunks were joined with a stream copy (no re-encode): **1,800 frames and exactly 60.000 s**, identical to the whole-file encode, and the result decoded cleanly.

On one 2-core machine, chunking only matches ordinary multi-threading. Its real value is **scaling out**: chunks spread across many machines, so a long upload finishes in roughly the time of one chunk.

### Key takeaways

- GOP-chunked, parallel, resumable uploads: 1.02× bytes vs 1.46× for whole-file retries on a flaky link.
- Upload centers near users (via the CDN).
- Message queues between stages; chunk-level parallelism across many machines.

---

# 8. Step 3: Safety Optimizations

## 8.1 Pre-signed upload URLs

Only authorized users should upload, and only to the right location.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API servers
    participant S as Cloud storage
    C->>A: 1. request an upload URL (authenticated)
    A-->>C: 2. pre-signed URL
    C->>S: 3. upload the video with the pre-signed URL
```

The term comes from **Amazon S3**; Azure Blob Storage calls the same thing a **Shared Access Signature**. A real S3 SigV4 pre-signed `PUT` URL (generated offline with boto3 and example credentials) looks like this:

```
https://original-videos.s3.amazonaws.com/uploads/u42/7f3c9a.mp4
   X-Amz-Algorithm     = AWS4-HMAC-SHA256
   X-Amz-Credential    = AKIAEXAMPLEEXAMPLE00/20261227/us-east-1/s3/aws4_request
   X-Amz-Date          = 20261227T172128Z
   X-Amz-Expires       = 900                       (valid for 15 minutes)
   X-Amz-SignedHeaders = content-type;host
   X-Amz-Signature     = fdfe64ebe083aff9c17b3d1a7ab64b4c7114fc34...
```

For multipart uploads each part gets its own URL, which adds `uploadId` and `partNumber`.

The idea, implemented and tested locally: an HMAC over method + object key + part + expiry, checked by the storage server:

```python
def sign(method, key, part, expires):
    return hmac.new(SECRET, f"{method}\n{key}\n{part}\n{expires}".encode(), hashlib.sha256).hexdigest()

def presign(method, key, part, ttl=900):
    exp = int(time.time()) + ttl
    return f"https://blob.example.com/{key}?" + urlencode({"part": part, "expires": exp, "sig": sign(method, key, part, exp)})

def check(req, method):                         # storage side
    key, q = req.match_info["key"], req.query
    if time.time() > int(q["expires"]): raise HTTPForbidden(text="URL expired")
    if not hmac.compare_digest(sign(method, key, q.get("part", ""), int(q["expires"])), q.get("sig", "")):
        raise HTTPForbidden(text="bad signature")
    return key
```

| Attempt | Result |
| --- | --- |
| Valid URL | **200** |
| Object path changed to another user's folder | **403** bad signature |
| Expired URL | **403** URL expired |
| Part number changed | **403** bad signature |
| PUT URL used for GET | **403** bad signature |

The video bytes never pass through the API servers: clients upload straight to storage, which keeps the API tier small.

## 8.2 Protect your videos

Creators fear having their originals stolen. Three options:

| Option | How |
| --- | --- |
| **DRM** | Apple FairPlay, Google Widevine, Microsoft PlayReady |
| **AES encryption** | Encrypt the video and configure an authorization policy; it's decrypted on playback, so only authorized users can watch |
| **Visual watermarking** | An image overlay (logo or company name) with identifying information |

**Measured (AES-128 HLS):** our packager encrypted every segment and put `#EXT-X-KEY:METHOD=AES-128,URI="https://keys.example.com/..."` in the playlist.
- Opening a segment directly: `Invalid data found when processing input`.
- Playing through the playlist with access to the key: decrypts and decodes fine.

The key server, which checks the viewer's authorization, becomes the gatekeeper. Our watermark task overlaid a semi-transparent box in the top-right corner of the 720p rendition.

```mermaid
sequenceDiagram
    participant P as Player
    participant CDN as CDN
    participant K as Key server
    P->>CDN: GET index.m3u8
    CDN-->>P: playlist with EXT-X-KEY URI
    P->>K: GET key (with auth token)
    K-->>P: 16-byte key if authorized
    P->>CDN: GET encrypted segments
    P->>P: decrypt, then decode
```

---

# 9. Step 3: Cost-Saving Optimizations

The CDN is crucial and **expensive**. YouTube views follow a **long-tail distribution**: a few videos are watched constantly, most barely at all.

**Our model:** a catalog of 100 million videos (about 200 days of uploads at 500K a day), 25M views a day, Zipf popularity:

| Most popular videos | Share of all views |
| --- | --- |
| Top 0.01% (10,000 videos) | **51.5%** |
| Top 0.1% (100,000) | 63.6% |
| Top 1% (1,000,000) | 75.8% |
| Top 10% | 87.9% |
| Videos expected to get **less than 1 view a day** | **98.7% of the catalog** |

```mermaid
pie title Share of daily views
    "Top 0.01% of videos" : 51.5
    "Next 0.99%" : 24.3
    "Next 9%" : 12.1
    "Remaining 90%" : 12.1
```

The book's four optimizations:

| # | Optimization | Why it works |
| --- | --- | --- |
| 1 | **Serve only popular videos from the CDN**; serve the rest from our own high-capacity video servers | The head is a tiny fraction of the catalog |
| 2 | **Fewer encoded versions for unpopular videos**; encode short videos on demand | 98.7% of videos get under 1 view a day, and a full ladder adds 55% storage per video |
| 3 | **Distribute regionally popular videos only to that region** | No need to push them to every edge |
| 4 | **Build your own CDN and partner with ISPs** (like Netflix) | Servers inside ISPs (Comcast, AT&T, Verizon...) sit close to users and cut bandwidth charges |

```mermaid
flowchart LR
    REQ["Play request"] --> POP{"Popular video?"}
    POP -->|"yes"| CDN["CDN edge"]
    POP -->|"no"| VS["Own high-capacity<br/>video servers"]
```

**Cost model** (CDN $0.02/GB as in the book; own video servers assumed at $0.005/GB):

| Strategy | Daily cost | Saved |
| --- | --- | --- |
| Everything on CDN | $150,000 | |
| Top 10% on CDN | $136,365 | 9% |
| Top 1% on CDN | $122,730 | 18% |
| Top 0.1% on CDN | $109,094 | **27%** |

Pushing more to your own servers saves money but puts long-tail viewers farther away. Analyze **historical viewing patterns** before optimizing. Netflix's Open Connect, its own CDN with appliances inside ISPs, is built on exactly this kind of content-popularity analysis.

---

# 10. Step 3: Error Handling

| Error type | Example | Handling |
| --- | --- | --- |
| **Recoverable** | A video segment fails to transcode | Retry a few times; if it keeps failing, return a proper error code to the client |
| **Non-recoverable** | Malformed video format | Stop the video's running tasks and return a proper error code |

## The playbook

| Component | Error | Response |
| --- | --- | --- |
| Upload | Upload error | Retry a few times (per part, with resumable uploads) |
| Split | Older clients can't split by GOP | Send the whole video; split on the server |
| Transcoding | Transcoding error | Retry |
| Preprocessor | Preprocessor error | Regenerate the DAG |
| DAG scheduler | Scheduler error | Reschedule the task |
| Resource manager | Queue down | Use a replica |
| Task worker | Worker down | Retry the task on a new worker |
| API server | Server down | Stateless, so requests go to another server |
| Metadata cache | Cache server down | Data is replicated; read another node; bring up a replacement |
| Metadata DB | Master down | Promote a slave to master |
| Metadata DB | Slave down | Read from another slave; replace the dead one |

```mermaid
flowchart TD
    E["Error during processing"] --> T{"Recoverable?"}
    T -->|"yes: transient, worker crash"| R["Retry, on a new worker if needed"]
    R --> C{"Retries exhausted?"}
    C -->|"no"| OK["Continue the DAG"]
    C -->|"yes"| FAIL["Mark FAILED, return error code"]
    T -->|"no: malformed video"| STOP["Stop all of the video's tasks"] --> FAIL
```

**Measured in our DAG:** a worker crash was retried on a replacement worker (worker-3) and the video finished. A truncated upload was rejected by inspection in 1.1 s, and a corrupt header in 0.1 s, before any expensive encoding started.

---

# 11. Step 4: Wrap-Up

| Topic | Notes |
| --- | --- |
| **Scale the API tier** | Stateless, so scale horizontally |
| **Scale the database** | Replication and sharding of the metadata DB |
| **Live streaming** | Shares upload, encoding and streaming, but: **stricter latency** (may need a different protocol, e.g. low-latency HLS, WebRTC or SRT for ingest); **less need for parallelism** (small chunks are processed in real time); **different error handling** (anything slow is unacceptable) |
| **Video takedowns** | Remove copyright violations, pornography and illegal content: detect during upload (e.g. fingerprint matching) or via user flagging |

```mermaid
flowchart LR
    subgraph vod["Video on demand (this design)"]
        U1["Upload whole file"] --> T1["Transcode in parallel<br/>minutes are OK"] --> S1["Stream any time"]
    end
    subgraph live["Live streaming"]
        U2["Continuous ingest<br/>RTMP / SRT"] --> T2["Transcode in real time<br/>seconds of budget"] --> S2["Low-latency HLS / DASH<br/>viewers a few seconds behind"]
    end
```

## The complete architecture

```mermaid
flowchart TB
    C["Clients: phone, browser, smart TV"]
    C -->|"1. get pre-signed URL, metadata"| LB["Load balancer"] --> API["API servers (stateless)"]
    API --> MC[("Metadata cache")]
    API --> MDB[("Metadata DB<br/>sharded, replicated")]
    C -->|"2. parallel GOP-chunk upload"| UC["Upload centers (CDN edges)"] --> OS[("Original storage")]
    OS --> MQ1[["Queue"]] --> PRE["Preprocessor<br/>GOP split, DAG generation"]
    PRE --> DAGS["DAG scheduler"] --> RM["Resource manager<br/>task, worker, running queues"]
    RM --> TW["Task workers<br/>inspect, encode ladder, thumbnail,<br/>watermark, audio, package HLS/DASH"]
    TW <--> TMP[("Temporary storage")]
    TW --> TS[("Transcoded storage")]
    TW --> CQ[["Completion queue"]] --> CH["Completion handler"] --> MDB
    TS --> CDN["CDN (popular videos)"]
    TS --> VS["Own video servers (long tail)"]
    C -->|"3. stream with ABR"| CDN
    C --> VS
    C -.->|"decryption key"| KS["Key / DRM license server"]
```

---

# 12. Mock Interview Walkthrough

```mermaid
gantt
    title YouTube interview, 45 minutes
    dateFormat HH:mm
    axisFormat %H:%M
    section Step 1
    Scope and estimation - 150 TB per day, CDN cost : 00:00, 6m
    section Step 2
    Client, CDN, API servers                     : 00:06, 2m
    Upload flow - storage, transcode, queue       : 00:08, 6m
    Streaming flow and protocols                  : 00:14, 3m
    section Step 3
    Transcoding, containers, codecs               : 00:17, 4m
    DAG model and architecture                    : 00:21, 7m
    Speed optimizations                           : 00:28, 4m
    Safety - pre-signed URLs, DRM                 : 00:32, 3m
    Cost - long tail                              : 00:35, 3m
    Error handling                                : 00:38, 2m
    section Step 4
    Scaling, live streaming, takedowns            : 00:40, 5m
```

### Talking track

| Phase | What to say |
| --- | --- |
| Scope | "Upload and watch, on phones, browsers and TVs, 5M DAU, international, videos up to 1 GB, encryption, and we use cloud services." |
| Estimate | "500K uploads × 300 MB = 150 TB/day; 25M views × 0.3 GB × $0.02 = $150K/day of CDN, so cost is a first-class concern." |
| High level | "Clients stream from the CDN; everything else goes through stateless API servers. Uploads go to blob storage, get transcoded, then go to transcoded storage and the CDN, with a completion queue updating metadata." |
| Streaming | "DASH/HLS: a master playlist of renditions and short segments from the nearest edge; the player adapts bitrate." |
| Transcoding | "Container vs codec, a ladder of resolutions and bitrates; a DAG of tasks (inspect, encode, thumbnail, watermark, audio) run by a preprocessor, DAG scheduler, resource manager and workers." |
| Optimizations | "GOP-chunked, resumable, parallel uploads to nearby upload centers; queues between stages; pre-signed URLs; DRM/AES/watermarks; long-tail CDN savings." |
| Errors | "Recoverable: retry, possibly on a new worker. Non-recoverable: stop and return an error. Plus the per-component playbook." |
| Wrap-up | "Scale the stateless API tier, shard and replicate metadata, differences for live streaming, and takedowns." |

---

# 13. Interview Questions and Answers

**Q1. Why use cloud services instead of building blob storage and a CDN?**
A: Interviews value choosing the right technology over re-implementing it, and building scalable blob storage or a CDN is extremely complex and costly. Even Netflix (AWS) and Facebook (Akamai) rely on others.

**Q2. Estimate storage and CDN cost.**
A: 5M DAU × 10% uploading × 300 MB = 150 TB/day (plus ~55% more for transcoded renditions, as we measured). 5M × 5 views × 0.3 GB × $0.02/GB = $150,000/day of CDN.

**Q3. Describe the upload flow.**
A: Two processes in parallel. The video goes to original blob storage; transcoding servers convert it; outputs go to transcoded storage and then the CDN, while a completion event goes to a queue whose handler updates the metadata DB and cache; then the client is told the video is ready. Separately, the client sends metadata to the API servers.

**Q4. What's the difference between downloading and streaming?**
A: Downloading copies the whole file before playing; streaming fetches small pieces continuously, so playback starts immediately.

**Q5. What are streaming protocols, and why does the choice matter?**
A: Standards for transferring video data (MPEG-DASH, Apple HLS, Smooth Streaming, HDS). They support different encodings and players, so the choice depends on the clients you must support.

**Q6. Why transcode videos?**
A: Raw video is huge (672 GB for an hour of 1080p60), devices support only certain formats, users have different bandwidths, and networks change, so multiple versions are needed for adaptive playback.

**Q7. Container vs codec?**
A: A container (.mp4, .mov, .avi) packages video, audio and metadata; a codec (H.264, VP9, HEVC, AV1) is the compression algorithm used for the streams inside.

**Q8. How do newer codecs compare?**
A: At the same target bitrate, HEVC, VP9 and AV1 gave better quality than H.264 in our test (AV1 used 29% fewer bits and still scored higher), but took 3–6× longer to encode. H.264 remains the universally supported baseline.

**Q9. What is a bitrate ladder?**
A: The set of renditions (e.g. 1080p at 5 Mbps down to 240p at 400 kbps) a video is encoded into, so players can choose and switch. Ours totaled 55% of the source size.

**Q10. Why a DAG for video processing?**
A: Creators need different pipelines (watermarks, custom thumbnails, HD or not), and independent tasks can run in parallel. A configurable DAG (as in Facebook's SVE) gives both flexibility and parallelism.

**Q11. Walk through the transcoding architecture.**
A: The preprocessor splits video by GOP, generates the DAG from config files and caches segments in temporary storage. The DAG scheduler splits the DAG into stages. The resource manager's task scheduler matches the highest-priority task with the best worker and tracks it in the running queue. Task workers execute; outputs are the encoded videos.

**Q12. What is a GOP, and why does it matter?**
A: A Group of Pictures: frames starting with a keyframe that can be decoded independently. Videos can only be cut at keyframes, so splitting for parallel upload and transcoding happens at GOP boundaries. A 10-second GOP couldn't be cut into 2-second chunks in our test.

**Q13. Describe the resource manager's queues.**
A: A task queue (priority queue of runnable tasks), a worker queue (priority queue of worker utilization), and a running queue (current task/worker pairs). The task scheduler pops the best task and worker, starts the job, records it, and removes it when done.

**Q14. How do you make uploads fast and resilient?**
A: Split the file by GOP on the client, upload parts in parallel to an upload center near the user, and resume by uploading only missing parts. On a flaky link we measured 1.02× bytes sent for chunked uploads vs 1.46× for whole-file retries.

**Q15. How do message queues improve parallelism?**
A: Without them, each stage waits for the previous one's output. With queues between download, encoding and upload modules, each stage processes whatever events are available, independently and in parallel.

**Q16. What is a pre-signed URL?**
A: A URL issued by the API server that grants time-limited permission to upload one specific object (an S3 term; Azure calls it a Shared Access Signature). It carries an expiry and a signature over the method and object. In our tests, changing the path, the part number or the method, or waiting past expiry, all gave 403.

**Q17. How do you protect copyrighted videos?**
A: DRM (FairPlay, Widevine, PlayReady), AES encryption with an authorization policy (we verified AES-128 HLS segments are unreadable without the key), and visual watermarks.

**Q18. How do you reduce CDN cost?**
A: Views are long-tailed (in our model, 0.01% of videos got 51.5% of views and 98.7% got under 1 view a day). Serve only popular videos from the CDN and the rest from your own servers, store fewer renditions or encode on demand for unpopular videos, distribute regionally, and at large scale build your own CDN with ISP partners.

**Q19. How does adaptive bitrate streaming help?**
A: The player measures throughput (and buffer level) and picks a rendition per segment. In our simulation, fixed 1080p stalled 336 s per 10 minutes, while throughput-based ABR stalled 0.3 s at 2.7× the bitrate of fixed 360p.

**Q20. Recoverable vs non-recoverable errors?**
A: Recoverable (a failed segment transcode, a crashed worker): retry, possibly on a new worker, then fail with an error code. Non-recoverable (a malformed video): stop all of that video's tasks and return an error immediately.

**Q21. How would you detect a malformed or truncated upload?**
A: Inspect before encoding: decode with errors treated as fatal, and compare the decodable duration with the header's duration. Our truncated file decoded without errors and was only caught by the duration check (8.2 s present vs 60 s declared).

**Q22. What changes for live streaming?**
A: Much stricter latency (different protocols), less parallelism (process small chunks in real time), and error handling that can't take long.

**Q23. How would you handle video takedowns?**
A: Detect violations during upload (e.g. content fingerprinting against known copyrighted works) and through user flagging; then mark the video taken down in metadata, stop serving it and purge CDN caches.

**Q24. Where does metadata live, and how does it scale?**
A: A sharded, replicated metadata DB with a cache in front. API servers are stateless; on a master failure, promote a replica.

---

# 14. Cheat Sheet

```mermaid
flowchart LR
    subgraph up["Upload"]
        P["pre-signed URLs"] --> CH["GOP chunks, parallel,<br/>resumable, nearby center"]
        CH --> OS[("Original blob")]
    end
    subgraph proc["Process"]
        OS --> PRE["Preprocess + DAG"] --> RM["Resource manager"] --> W["Workers:<br/>inspect, ladder, thumb,<br/>watermark, audio, HLS"]
        W --> TS[("Transcoded blob")]
        W --> Q[["Completion queue"]] --> MD[("Metadata")]
    end
    subgraph play["Play"]
        TS --> CDN["CDN (head) /<br/>own servers (tail)"] --> ABR["Player with ABR"]
    end
```

## Key numbers

| Item | Value |
| --- | --- |
| Uploads | 5M × 10% × 300 MB = 150 TB/day |
| CDN | 25M views × 0.3 GB × $0.02 = $150K/day (225 PB/month → ~$0.0202/GB list) |
| Max video | 1 GB |
| Raw 1080p60, 1 hour | ~672 GB |

## Measured in this guide

| Experiment | Result |
| --- | --- |
| 5-rung ladder | 79 MB from a 144 MB source (55%); 75.6 s of encoding for 60 s of video on 2 cores |
| AV1 vs H.264 at a 600k target | 29% fewer bits, higher SSIM, ~6× slower encode |
| GOP split | 30 independent chunks; 10 s GOP → only 10 s chunks |
| Chunked transcode | Frame-exact rejoin (1,800 frames); one chunk takes 1.15 s |
| DAG on 2 workers | 100.8 s vs 195.4 s sequential; crash retried on a new worker |
| Truncated / corrupt upload | Rejected in 1.1 s / 0.1 s |
| Pre-signed URLs | Tampered, expired, wrong part, wrong method → 403 |
| Resumable upload | 1.17× bytes with drops and an app restart; SHA-256 matches |
| ABR | Stalls: 336 s (fixed 1080p) vs 0.3 s (ABR) per 10 min |
| Long tail | 0.01% of videos = 51.5% of views; 27% CDN saving possible |

## Checklist

- [ ] Clarify features, clients, DAU, watch time, international, formats, encryption, size limit, cloud
- [ ] Estimate storage and CDN cost
- [ ] Client / CDN / API servers
- [ ] Upload flow (two parallel processes) and the completion queue
- [ ] Streaming flow, protocols, edge delivery
- [ ] Transcoding: why, container vs codec, ladder
- [ ] DAG model; preprocessor, DAG scheduler, resource manager, workers, temporary storage
- [ ] Speed: GOP-parallel uploads, upload centers, message queues
- [ ] Safety: pre-signed URLs, DRM / AES / watermark
- [ ] Cost: long tail, CDN for popular only, on-demand encoding, regional, own CDN with ISPs
- [ ] Error handling: recoverable vs non-recoverable, the playbook
- [ ] Wrap-up: API and DB scaling, live streaming, takedowns

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 14
- Huang et al., "SVE: Distributed Video Processing at Facebook Scale" (SOSP 2017)
- Apple, "HTTP Live Streaming" (RFC 8216) and the MPEG-DASH standard
- Amazon S3 documentation: presigned URLs and multipart upload; Azure "Shared Access Signatures"
- Netflix Tech Blog, "Content Popularity for Open Connect"
- Cha et al., "I Tube, You Tube, Everybody Tubes" and Cheng et al., "Understanding the Characteristics of Internet Short Video Sharing: A YouTube-based Measurement Study"
- AWS, "Amazon CloudFront pricing"
- FFmpeg documentation: segment muxer, HLS muxer, libx264/libx265/libvpx-vp9/libsvtav1

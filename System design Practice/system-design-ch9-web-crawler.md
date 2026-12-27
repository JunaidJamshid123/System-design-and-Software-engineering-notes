# Design a Web Crawler

### A complete guide to Chapter 9 of *System Design Interview*: requirements, estimation, the crawler's components and workflow, BFS vs DFS, the URL frontier (politeness, priority, freshness), the HTML downloader, robots.txt, robustness, extensibility, problematic content and interview questions

> **What this covers:** how a search-engine crawler discovers and downloads a billion pages a month without hurting the websites it visits. The guide follows the book's four steps. It explains every component (seed URLs, URL frontier, HTML downloader, DNS resolver, content parser, "Content Seen?", URL extractor, URL filter, "URL Seen?", storage), the 11-step workflow, and the deep dive on the **URL frontier** (front queues for priority, back queues for politeness). It also covers robots.txt, performance, robustness, extensibility, duplicates and spider traps, and the wrap-up topics.
>
> **Verified examples:** I built a working crawler and a **synthetic test web** of 22 virtual hosts on one machine. The test web includes a wiki, small sites, an exact mirror, AMP near-duplicates, a shop with robots.txt, a spider trap, a 10-second slow host and broken pages. Every result in this guide comes from crawling it:
> - a naive BFS crawler vs the book's design, measured from the server side
> - a tested Java URL frontier
> - DNS cache, Bloom filter, SimHash and robots.txt experiments
> - a recrawl-policy (freshness) simulation

---

## Table of contents

| Part | Topic |
| --- | --- |
| 0 | What a web crawler is and what it's used for |
| 1 | Step 1: Understand the problem and establish design scope |
| 2 | Step 2: High-level design: the components |
| 3 | Step 2: The crawler workflow, step by step |
| 4 | Step 3: DFS vs BFS |
| 5 | Step 3: The URL frontier (politeness, priority, freshness, storage) |
| 6 | Step 3: The HTML downloader (robots.txt, performance) |
| 7 | Step 3: Robustness and extensibility |
| 8 | Step 3: Detecting and avoiding problematic content |
| 9 | Experiment: naive BFS vs the designed crawler |
| 10 | Step 4: Wrap-up topics |
| 11 | Mock interview walkthrough |
| 12 | Interview questions and answers |
| 13 | Cheat sheet |

---

# 0. What a Web Crawler Is

A **web crawler** (also called a robot or spider) discovers new and updated content on the web: web pages, images, videos, PDFs. It starts from a few pages, follows their links to find more pages, and keeps going.

```mermaid
flowchart LR
    S(("Seed page")) --> A(("Page A"))
    S --> B(("Page B"))
    A --> C(("Page C"))
    A --> D(("Page D"))
    B --> D
    B --> E(("Page E"))
    D --> F(("Page F"))
    E --> S
```

### What crawlers are used for

| Use | Example |
| --- | --- |
| **Search engine indexing** (most common) | Googlebot collects pages so Google Search can build its index |
| **Web archiving** | National libraries (such as the US Library of Congress) and the EU web archive preserve websites |
| **Web mining** | Financial firms download shareholder reports and annual filings to analyze companies |
| **Web monitoring** | Services that scan the web for pirated content or trademark misuse |

### Why it's hard

The basic algorithm fits on three lines:

```
1. Download all pages for a set of URLs
2. Extract the URLs found in those pages
3. Add the new URLs to the set and repeat
```

At web scale, every line hides a problem:

```mermaid
mindmap
  root((Web crawler))
    Scale
      Billions of pages
      Thousands of downloads per second
    Politeness
      Don't overload one site
      Obey robots.txt
    Quality
      Duplicates
      Spam
      Priority
    Robustness
      Bad HTML
      Slow servers
      Crashes
      Spider traps
    Freshness
      Pages change
      Recrawl strategy
    Extensibility
      New content types
```

### Key takeaways

- A crawler is a graph traversal of the web: pages are nodes, links are edges.
- Search indexing is the classic use; archiving, mining and monitoring are others.
- A simple algorithm becomes a hard system at scale because of politeness, duplicates, traps and freshness.

---

# 1. Step 1: Understand the Problem and Establish Design Scope

## 1.1 Clarifying conversation

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer
    C->>I: What is the crawler for? Search indexing, data mining, something else?
    I-->>C: Search engine indexing.
    C->>I: How many pages per month?
    I-->>C: 1 billion.
    C->>I: Which content types? HTML only, or PDFs and images too?
    I-->>C: HTML only.
    C->>I: Should we handle new and edited pages?
    I-->>C: Yes.
    C->>I: Do we store the HTML?
    I-->>C: Yes, for up to 5 years.
    C->>I: What about pages with duplicate content?
    I-->>C: Ignore them.
```

## 1.2 Characteristics of a good crawler

| Property | Meaning |
| --- | --- |
| **Scalability** | Billions of pages: crawl in parallel across many machines |
| **Robustness** | The web is full of traps: bad HTML, unresponsive servers, crashes, malicious links. Handle them all without falling over |
| **Politeness** | Don't send too many requests to one website in a short time |
| **Extensibility** | Supporting a new content type (e.g. images) should need a new module, not a redesign |

## 1.3 Back-of-the-envelope estimation

| Quantity | Calculation | Result |
| --- | --- | --- |
| Pages per second | 1,000,000,000 ÷ 30 days ÷ 24 h ÷ 3,600 s | **≈ 400/s** (385.8) |
| Peak | 2 × average | **≈ 800/s** |
| Average page size | assumption | 500 KB |
| Storage per month | 1 billion × 500 KB | **500 TB** |
| Storage for 5 years | 500 TB × 12 × 5 | **30 PB** |
| Download bandwidth (our addition) | 400 pages/s × 500 KB | ≈ 193 MB/s ≈ **1.5 Gbit/s** |

```mermaid
flowchart LR
    M["1 billion pages per month"] --> Q["≈ 400 pages/s<br/>peak ≈ 800/s"]
    M -->|"× 500 KB"| S1["500 TB per month"]
    S1 -->|"× 60 months"| S5["30 PB for 5 years"]
    Q -->|"× 500 KB"| BW["≈ 1.5 Gbit/s download"]
```

> The 500 KB average is generous: a page's HTML alone is usually tens of KB. A generous figure is fine in an interview as long as you say it's an assumption. Compression (HTML compresses roughly 5–10×) would cut the 30 PB a lot.

### Key takeaways

- Scope: search indexing, 1 billion HTML pages a month, new and edited pages, store for 5 years, skip duplicates.
- Design goals: scalability, robustness, politeness, extensibility.
- ~400 pages/s (800 peak), 500 TB/month, 30 PB over 5 years.

---

# 2. Step 2: High-Level Design: The Components

This design follows classic crawler research (Mercator, and the Olston and Najork survey).

```mermaid
flowchart LR
    SEED["Seed URLs"] --> FR["URL Frontier"]
    FR --> DL["HTML Downloader"]
    DNS["DNS Resolver"] <--> DL
    INET(("Internet")) <--> DL
    DL --> CP["Content Parser"]
    CP --> CS{"Content Seen?"}
    CS <--> CST[("Content Storage")]
    CS --> LE["Link Extractor"]
    LE --> UF["URL Filter"]
    UF --> US{"URL Seen?"}
    US <--> UST[("URL Storage")]
    US --> FR
```

## 2.1 Component by component

| Component | Job |
| --- | --- |
| **Seed URLs** | Where the crawl starts |
| **URL Frontier** | The URLs still to be downloaded (think "queue", but smarter; see Part 5) |
| **HTML Downloader** | Fetches pages over HTTP |
| **DNS Resolver** | Turns a host name into an IP address |
| **Content Parser** | Parses and validates the HTML; malformed pages are rejected |
| **Content Seen?** | Detects content already stored under another URL |
| **Content Storage** | Stores the HTML (mostly on disk, popular content in memory) |
| **URL Extractor** | Pulls links out of pages and makes them absolute |
| **URL Filter** | Drops unwanted content types, file extensions, error links, blocklisted sites |
| **URL Seen?** | Remembers URLs already visited or queued, so nothing is added twice |
| **URL Storage** | Stores visited URLs |

## 2.2 Seed URLs

A crawl needs starting points that lead to as much of the web as possible.

| Strategy | Example |
| --- | --- |
| One site | To crawl a university, start from its domain |
| **By locality** | Different countries have different popular sites, so pick seeds per country |
| **By topic** | Shopping, sports, healthcare... a few good portals for each |

There's no perfect answer; the interviewer wants to hear you reason about it out loud.

## 2.3 URL frontier

The crawl state has two parts: **to be downloaded** and **already downloaded**. The frontier holds the first. To begin with, think of it as a FIFO queue. Part 5 shows why a plain FIFO isn't enough.

## 2.4 HTML downloader and DNS resolver

The downloader gets URLs from the frontier, asks the DNS resolver for each host's IP address, and downloads the page.

## 2.5 Content parser

Malformed pages cause problems and waste storage, so pages are parsed and validated. Parsing is slow, so it runs as a **separate component** rather than inside the download threads.

## 2.6 Content Seen?

Studies report that around 29% of web pages are duplicate content. Comparing pages character by character is far too slow for billions of pages. Instead, **compare hashes (fingerprints) of the pages**.

```mermaid
flowchart LR
    P["Downloaded page"] --> H["hash of the content"]
    H --> Q{"hash already stored?"}
    Q -->|"yes"| D["discard: same content seen under another URL"]
    Q -->|"no"| K["keep: store content, extract links"]
```

## 2.7 Content storage

| Data | Where |
| --- | --- |
| Most content | Disk (the dataset is far too big for memory) |
| Popular content | Memory, for low latency |

## 2.8 URL extractor

Finds the links in a page and turns relative paths into absolute URLs.

```mermaid
flowchart LR
    H["Page at https://en.wikipedia.org/wiki/Cong_Weixi"] --> R1["href = /wiki/Chinese_surname"]
    H --> R2["href = /wiki/Xiqiao_Township"]
    R1 --> A1["https://en.wikipedia.org/wiki/Chinese_surname"]
    R2 --> A2["https://en.wikipedia.org/wiki/Xiqiao_Township"]
```

```python
from urllib.parse import urljoin
urljoin("http://wiki.test/page/12", "../page/14?utm_source=sidebar#top")
# 'http://wiki.test/page/14?utm_source=sidebar#top'   then normalized (Part 8.4)
```

## 2.9 URL filter

Drops URLs we don't want: certain content types and file extensions, error links, and blocklisted sites. Our filter's rejections during the test crawl:

| Rejected because | Count | Examples |
| --- | --- | --- |
| Scheme | 3 | `mailto:`, `javascript:`, `ftp:` |
| File type | 3 | `.pdf`, `.JPG`, `.zip` |
| Path too deep (trap guard) | 64 | `trap.test/foo/bar/foo/bar/...` |
| Host budget (trap guard) | 1 | the 351st URL on `trap.test` |

## 2.10 URL Seen?

Tracks URLs that were already visited **or** are already waiting in the frontier. Without it, the same URL gets added again and again: extra load on servers, and possibly infinite loops. Typical implementations are a **Bloom filter** or a **hash table** (Part 8.3 has the numbers).

### Key takeaways

- Eleven components: seeds, frontier, downloader, DNS, parser, Content Seen?, content storage, extractor, filter, URL Seen?, URL storage.
- Duplicate content is detected by hashing pages; duplicate URLs by a seen-set (Bloom filter or hash table).
- Parsing is separate from downloading so slow parsing doesn't stall the downloads.

---

# 3. Step 2: The Crawler Workflow, Step by Step

```mermaid
flowchart TB
    SEED["Seed URLs"] -->|"1"| FR["URL Frontier"]
    FR -->|"2"| DL["HTML Downloader"]
    DL <-->|"3"| DNS["DNS Resolver"]
    DL -->|"4"| CP["Content Parser"]
    CP -->|"5"| CS{"Content Seen?"}
    CS <-->|"6"| CST[("Content Storage")]
    CS -->|"7 new content"| LE["Link Extractor"]
    LE -->|"8"| UF["URL Filter"]
    UF -->|"9"| US{"URL Seen?"}
    US <-->|"10"| UST[("URL Storage")]
    US -->|"11 new URL"| FR
```

| Step | What happens |
| --- | --- |
| 1 | Seed URLs are added to the frontier |
| 2 | The downloader fetches a batch of URLs from the frontier |
| 3 | The downloader gets IP addresses from the DNS resolver and downloads the pages |
| 4 | The content parser parses each page and checks whether it's malformed |
| 5 | Parsed, valid content goes to "Content Seen?" |
| 6 | If the same content is already stored (under a different URL), discard the page. Otherwise pass it on |
| 7 | The link extractor pulls the links out of the page |
| 8 | Links go through the URL filter |
| 9 | Surviving links go to "URL Seen?" |
| 10 | If the URL was processed before, do nothing |
| 11 | Otherwise, add the URL to the frontier |

```mermaid
sequenceDiagram
    participant F as Frontier
    participant D as Downloader
    participant N as DNS
    participant W as Web server
    participant P as Parser
    participant C as Content Seen
    participant X as Extractor and Filter
    participant U as URL Seen
    F->>D: next URL
    D->>N: resolve host
    N-->>D: IP address
    D->>W: GET page
    W-->>D: HTML
    D->>P: parse and validate
    P->>C: fingerprint
    alt new content
        C->>X: page
        X->>U: filtered links
        U->>F: only never-seen URLs
    else duplicate
        C-->>C: discard
    end
```

---

# 4. Step 3: DFS vs BFS

The web is a **directed graph**: pages are nodes, hyperlinks are edges. Crawling is graph traversal.

| | **DFS** (depth-first) | **BFS** (breadth-first) |
| --- | --- | --- |
| Data structure | Stack | FIFO queue |
| Behavior | Follows one path as deep as it goes | Visits all neighbors first, level by level |
| On the web | The depth can be enormous (or endless in a trap) | Reaches many sites and important pages early |
| Used by crawlers? | Rarely | **Usually** |

```mermaid
flowchart TB
    subgraph bfs["BFS order: level by level"]
        B1["1 home"] --> B2["2 about"]
        B1 --> B3["3 blog"]
        B1 --> B4["4 shop"]
        B2 --> B5["5 team"]
        B3 --> B6["6 post"]
    end
    subgraph dfs["DFS order: one branch to the bottom"]
        D1["1 home"] --> D2["2 blog"]
        D2 --> D3["3 page 2"]
        D3 --> D4["4 page 3"]
        D4 --> D5["5 page 4 ... page 10,000"]
    end
```

## The two problems with plain BFS

**1. It's impolite.** Most links on a page point back to the same host. A FIFO queue fills up with that host's URLs, and parallel downloaders all hit it at once.

```mermaid
flowchart LR
    W["wikipedia.org page"] --> L1["wikipedia.org link"]
    W --> L2["wikipedia.org link"]
    W --> L3["wikipedia.org link"]
    W --> L4["wikipedia.org link"]
    L1 --> Q[["FIFO: wiki, wiki, wiki, wiki..."]]
    L2 --> Q
    L3 --> Q
    L4 --> Q
    Q --> T1["thread 1"] --> H(("wikipedia.org<br/>flooded"))
    Q --> T2["thread 2"] --> H
    Q --> T3["thread 3"] --> H
```

We measured this. A naive FIFO crawler with 8 threads hit our wiki host with **8 requests at once** and **315 requests in a single second** (Part 9).

**2. It ignores priority.** A random forum post and a site's home page are treated equally, though the home page matters far more. URLs should be ranked by usefulness: PageRank, traffic, update frequency.

The URL frontier fixes both.

---

# 5. Step 3: The URL Frontier

The frontier stores URLs to be downloaded, and it's where **politeness, prioritization and freshness** are enforced. The design comes from the Mercator crawler and later crawling research.

## 5.1 Politeness: back queues

**Idea: download one page at a time from each host, with a delay between downloads.** Keep a mapping from host to queue, so each queue holds only one host's URLs, and each worker drains one queue at a time.

```mermaid
flowchart TB
    IN["URLs to download"] --> QR["Queue router"]
    MT[("Mapping table<br/>wikipedia.com → b1<br/>apple.com → b2<br/>nike.com → bn")] -.-> QR
    QR --> B1[["b1: wikipedia.com URLs"]]
    QR --> B2[["b2: apple.com URLs"]]
    QR --> BN[["bn: nike.com URLs"]]
    B1 --> QS["Queue selector"]
    B2 --> QS
    BN --> QS
    QS --> W1["Worker thread 1"]
    QS --> W2["Worker thread 2"]
    QS --> WN["Worker thread N"]
```

| Part | Role |
| --- | --- |
| Queue router | Sends each URL to the queue for its host |
| Mapping table | Host → queue |
| FIFO queues b1..bn | Each holds URLs from exactly one host |
| Queue selector | Gives workers queues to work on |
| Worker threads | Download one page at a time from a host, with a delay in between |

## 5.2 Priority: front queues

A **prioritizer** scores each URL (PageRank, traffic, update frequency, depth) and puts it in one of several priority queues. The selector picks queues **randomly, biased toward higher priority**, so low-priority URLs still get crawled eventually and don't starve.

```mermaid
flowchart TB
    IN["URLs"] --> PR["Prioritizer<br/>computes a score"]
    PR --> F1[["f1: high priority"]]
    PR --> F2[["f2: medium"]]
    PR --> FN[["fn: low"]]
    F1 -->|"chosen 60% of the time"| QS["Queue selector<br/>biased random choice"]
    F2 -->|"30%"| QS
    FN -->|"10%"| QS
    QS --> OUT["to the back queues"]
```

## 5.3 The full frontier: front queues + back queues

```mermaid
flowchart TB
    IN["New URLs"] --> PR["Prioritizer"]
    subgraph frontq["Front queues: prioritization"]
        F1[["f1 high"]]
        F2[["f2 medium"]]
        F3[["fn low"]]
    end
    PR --> F1
    PR --> F2
    PR --> F3
    F1 --> FS["Front queue selector<br/>(biased)"]
    F2 --> FS
    F3 --> FS
    FS --> BR["Back queue router<br/>+ mapping table"]
    subgraph backq["Back queues: politeness"]
        B1[["b1 host A"]]
        B2[["b2 host B"]]
        B3[["bn host N"]]
    end
    BR --> B1
    BR --> B2
    BR --> B3
    B1 --> BS["Back queue selector<br/>heap ordered by<br/>next allowed time"]
    B2 --> BS
    B3 --> BS
    BS --> W["Worker threads"]
```

The back queue selector keeps a **heap of hosts ordered by the earliest time each may be contacted again**. When a worker finishes a page from host A, host A goes back on the heap with "now + delay". When a back queue empties, the router refills it from the front queues with a new host.

## 5.4 Implementation (Java, tested)

```java
/** Mercator-style URL frontier: front queues = priority, back queues = politeness (one host per queue). */
public final class UrlFrontier {
    private final List<ArrayDeque<String>> front = new ArrayList<>();
    private final int[] weights;                                       // e.g. {6, 3, 1}
    private final Map<String, ArrayDeque<String>> back = new HashMap<>();  // mapping table: host -> its queue
    private final int maxBackQueues;
    private final PriorityQueue<Map.Entry<Long, String>> ready =      // (time host may be contacted, host)
            new PriorityQueue<>(Map.Entry.comparingByKey());
    private final Map<String, Long> nextAllowed = new HashMap<>();     // survives queue removal
    private final long delayNanos;
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition changed = lock.newCondition();
    private final Random random = new Random(42);
    private int inFlight;

    public UrlFrontier(int[] weights, int maxBackQueues, long delayMillis) {
        this.weights = weights.clone();
        for (int i = 0; i < weights.length; i++) front.add(new ArrayDeque<>());
        this.maxBackQueues = maxBackQueues;
        this.delayNanos = TimeUnit.MILLISECONDS.toNanos(delayMillis);
    }

    /** Prioritizer output goes in: priority 0 = highest. */
    public void add(String url, int priority) {
        lock.lock();
        try { front.get(priority).add(url); refill(); changed.signalAll(); }
        finally { lock.unlock(); }
    }

    /** Front queue selector: random choice biased toward higher-priority queues. */
    private int pickFrontQueue() {
        int total = 0;
        for (int i = 0; i < front.size(); i++) if (!front.get(i).isEmpty()) total += weights[i];
        if (total == 0) return -1;
        int r = random.nextInt(total);
        for (int i = 0; i < front.size(); i++) {
            if (front.get(i).isEmpty()) continue;
            if ((r -= weights[i]) < 0) return i;
        }
        throw new IllegalStateException();
    }

    /** Queue router: move URLs from front to back queues while a back queue is free. */
    private void refill() {
        while (back.size() < maxBackQueues) {
            int q = pickFrontQueue();
            if (q < 0) return;
            String url = front.get(q).poll();
            String host = URI.create(url).getHost();
            ArrayDeque<String> hostQueue = back.get(host);
            if (hostQueue != null) { hostQueue.add(url); continue; }
            back.put(host, new ArrayDeque<>(List.of(url)));
            long when = Math.max(System.nanoTime(), nextAllowed.getOrDefault(host, 0L));
            ready.add(Map.entry(when, host));
        }
    }

    /** Back queue selector: blocks until some host may be contacted; returns {host, url}, or null when done. */
    public String[] take() throws InterruptedException {
        lock.lock();
        try {
            while (true) {
                Map.Entry<Long, String> head = ready.peek();
                if (head != null) {
                    long wait = head.getKey() - System.nanoTime();
                    if (wait <= 0) {
                        ready.poll(); inFlight++;
                        return new String[] { head.getValue(), back.get(head.getValue()).poll() };
                    }
                    changed.awaitNanos(wait);
                } else if (inFlight == 0 && front.stream().allMatch(ArrayDeque::isEmpty)) {
                    return null;
                } else {
                    changed.await(50, TimeUnit.MILLISECONDS);
                }
            }
        } finally { lock.unlock(); }
    }

    /** After the download: schedule the host's next request after the politeness delay. */
    public void done(String host) {
        lock.lock();
        try {
            inFlight--;
            long next = System.nanoTime() + delayNanos;
            nextAllowed.put(host, next);
            ArrayDeque<String> q = back.get(host);
            if (q != null && !q.isEmpty()) ready.add(Map.entry(next, host));
            else { back.remove(host); refill(); }
            changed.signalAll();
        } finally { lock.unlock(); }
    }
}
```

### Test results

Setup: 4,000 URLs across 400 hosts (~20% high priority), 16 virtual-thread workers, a 50 ms politeness delay, 48 back queues and a simulated 5 ms download.

| Check | Result |
| --- | --- |
| Overlapping requests to the same host | **0** |
| Smallest gap between two requests to one host | **50.0 ms** (delay 50 ms) |
| High-priority share of all URLs | 19.1% |
| High-priority share of the **first quarter** downloaded | **56.1%** |

Two lessons from building it:

- **Priority only works when back queues are the bottleneck.** With 40 hosts and 48 back queues, every URL flowed straight into a back queue, and the high-priority share in the first quarter fell to 16.7%, no better than chance. Real crawlers have millions of hosts and a limited number of back queues, so the front queues do matter.
- **Remember a host's next allowed time even after its queue is removed.** Our first Python version forgot it: when a host's queue emptied and a new URL for that host arrived, the new queue was scheduled for "now", skipping the delay. The `nextAllowed` map fixes this.

## 5.5 Freshness

Pages are constantly added, edited and deleted, so the crawler must **recrawl**. Recrawling everything is too expensive. The book's strategies:

- Recrawl based on each page's **update history**.
- Recrawl **important pages first and more often**.

### Simulation: which recrawl policy keeps the copy freshest?

We set up 10,000 pages whose change rates vary widely (median 0.19 changes a day; 15% change more than once a day). The budget is 2,000 recrawls a day. "Freshness" is the share of pages whose stored copy matches the live page.

| Policy | Freshness |
| --- | --- |
| Uniform: every page every 5 days | **58.3%** |
| Proportional: recrawl rate proportional to change rate | **27.3%** |
| Optimal for this budget (computed from each page's change history) | **61.2%** |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Average freshness by recrawl policy (%)"
    x-axis ["Uniform", "Proportional to change rate", "Optimal from history"]
    y-axis "fresh pages (%)" 0 --> 100
    bar [58.3, 27.3, 61.2]
```

The surprising result (it matches crawling research by Cho and Garcia-Molina): **recrawling in proportion to change rate is worse than recrawling uniformly**. It spends the budget on pages that change so often they're stale again almost immediately. The optimal policy uses each page's update history but **never recrawls the 13.1% of pages that change more than ~1.2 times a day**, because no affordable rate keeps them fresh.

In practice, freshness is weighted by **importance**: a news site's home page changes constantly but matters a lot, so it does get recrawled often. Signals for change detection: HTTP `Last-Modified`/`ETag` with conditional requests (`304 Not Modified` saves bandwidth), sitemaps with `lastmod`, and RSS feeds.

## 5.6 Storage for the frontier

A search-engine frontier can hold **hundreds of millions of URLs**.

| Option | Problem |
| --- | --- |
| All in memory | Not durable, doesn't scale |
| All on disk | Too slow; disk becomes the bottleneck |
| **Hybrid (chosen)** | Most URLs on disk; **in-memory buffers** for enqueue and dequeue, flushed to disk periodically |

```mermaid
flowchart LR
    ADD["enqueue"] --> WB["in-memory write buffer"]
    WB -->|"periodic flush, sequential write"| DISK[("disk segments<br/>hundreds of millions of URLs")]
    DISK -->|"bulk read ahead"| RB["in-memory read buffer"]
    RB --> TAKE["dequeue"]
```

### Key takeaways

- Back queues (one host each, plus a heap of next-allowed times) give politeness; front queues with biased random selection give priority.
- Remember per-host timing even after a queue is removed.
- Freshness: use update history and importance. Recrawling purely in proportion to change rate backfires.
- The frontier lives mostly on disk with in-memory buffers.

---

# 6. Step 3: The HTML Downloader

## 6.1 robots.txt

The **Robots Exclusion Protocol** (standardized as RFC 9309 in 2022) lets a site tell crawlers which paths they may fetch. Before crawling a site, fetch its `robots.txt` and follow it. **Cache** the parsed file and refresh it periodically, rather than downloading it before every page.

Our test shop's robots.txt:

```
User-agent: *
Disallow: /cart/
Disallow: /admin
Disallow: /*?sessionid=
Crawl-delay: 1

User-agent: BadBot
Disallow: /
```

The book's real-world example is Amazon's file, where paths such as `/creatorhub/*` are disallowed for Googlebot.

### Matching rules

- Use the group for your **user agent**; if there's none, use `*`.
- The **most specific (longest) matching rule wins**; on a tie, `Allow` wins.
- `*` matches any characters; `$` anchors the end of the URL.
- `Crawl-delay` isn't part of RFC 9309 (Google ignores it), but many crawlers honor it.

```python
class RobotsRules:
    def allowed(self, path_and_query):
        best = None
        for allow, pattern in self.rules:                 # rules from our user-agent group, or *
            if self._rx(pattern).match(path_and_query):
                if best is None or len(pattern) > len(best[1]) or (len(pattern) == len(best[1]) and allow):
                    best = (allow, pattern)
        return True if best is None else best[0]
```

### Test results (our parser vs Python's `urllib.robotparser`)

| File | Agent | Path | Result |
| --- | --- | --- | --- |
| shop | ShopSphereBot | `/product/1` | allow |
| shop | ShopSphereBot | `/cart/checkout` | **block** |
| shop | ShopSphereBot | `/administration` | **block** (prefix of `/admin`) |
| shop | ShopSphereBot | `/product/1?sessionid=abc123` | **block** (wildcard) |
| shop | BadBot | `/product/1` | **block** |
| Amazon-style | Googlebot | `/rss/people/42/reviews` | **block** (wildcard in the middle) |
| Amazon-style | Googlebot | `/rss/people/42/wishlist` | allow |
| `Disallow: /private`, `Allow: /private/press` | any | `/private/press/2026` | allow (longer rule wins) |
| `Disallow: /*.pdf$` | any | `/docs/report.pdf.html` | allow (`$` anchors the end) |

Both parsers agreed on all 18 test cases. In the live crawl, the designed crawler made **0** disallowed requests (2 blocked). The naive crawler made **3** (`/cart/checkout`, `/admin/login`, a `sessionid` URL). It also ignored `Crawl-delay: 1`, while the designed crawler kept a minimum gap of **1,021 ms** on that host.

## 6.2 Performance optimizations

### 1. Distributed crawl

Spread crawl jobs over many servers, each running many threads. Partition the URL space so each downloader owns a subset. **Partition by host** (e.g. consistent hashing of the host name, Chapter 5) so that one server owns all of a host's politeness state.

```mermaid
flowchart TB
    FR["URL Frontier"] --> P{"partition by<br/>hash of host"}
    P --> S1["Crawl server 1<br/>hosts A..F<br/>threads 1..N"]
    P --> S2["Crawl server 2<br/>hosts G..M<br/>threads 1..N"]
    P --> S3["Crawl server 3<br/>hosts N..Z<br/>threads 1..N"]
    S1 --> WEB(("Web"))
    S2 --> WEB
    S3 --> WEB
```

### 2. Cache the DNS resolver

DNS lookups take 10–200 ms, and many DNS interfaces are synchronous, so a thread waits (and may block others) during each lookup. Keep a **local DNS cache** of host → IP, refreshed periodically by a background job.

Measured on our test web, with politeness turned off to isolate DNS cost and a simulated 50 ms DNS latency:

| | DNS lookups | Pages per second |
| --- | --- | --- |
| No DNS cache | 1,008 | 108 |
| **DNS cache** | **19** | **324** (3× faster) |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Crawl throughput, pages per second"
    x-axis ["No DNS cache", "DNS cache"]
    y-axis "pages/s" 0 --> 350
    bar [108, 324]
```

### 3. Locality

Put crawl servers (and their caches, queues and storage) **geographically close** to the sites they crawl, so downloads are faster.

### 4. Short timeouts

Some servers respond slowly or never. Set a maximum wait time and move on. In our test, `slow.test` takes 10 seconds; with a **2-second timeout** the crawler recorded one `TimeoutError` and carried on with other hosts.

```python
conn = http.client.HTTPConnection(ip, port, timeout=2.0)     # connect + read timeout
conn.request("GET", path, headers={"Host": host, "User-Agent": "ShopSphereBot"})
body = conn.getresponse().read(2_000_000)                    # also cap the page size
```

### Key takeaways

- Fetch, cache and obey robots.txt: longest match wins, with `*` and `$` wildcards.
- Distribute by host; cache DNS (3× throughput in our test); crawl from nearby servers; use short timeouts and size limits.

---

# 7. Step 3: Robustness and Extensibility

## 7.1 Robustness

| Technique | Why |
| --- | --- |
| **Consistent hashing** | Spread load across downloaders; add or remove servers with little reshuffling (Chapter 5) |
| **Save crawl state and data** | Persist the frontier, seen-sets and progress, so a crashed crawl restarts from where it left off |
| **Exception handling** | Errors are normal at scale; one bad page must never crash a worker |
| **Data validation** | Check content type, size, encoding and HTML structure before processing |

What our crawler met and survived in one run: HTTP 404s, a 500, a timeout, a non-HTML response, malformed HTML (parsed anyway), `mailto:`/`javascript:`/`ftp:` links, and binary files.

```python
def worker():
    while (item := frontier.get(stop)) is not None:
        host, url = item
        try:
            process(host, url)            # download, parse, dedup, extract
        except Exception as e:
            stats[f"error: {type(e).__name__}"] += 1      # log and move on, never crash the worker
        finally:
            frontier.done(host)           # always release the host's politeness slot
```

## 7.2 Extensibility

New content types and features plug in as modules, without redesigning the pipeline.

```mermaid
flowchart LR
    FR["URL Frontier"] --> DL["HTML Downloader"]
    DL --> CP["Content Parser"]
    CP --> CS{"Content Seen?"}
    CS --> EXT["Extension modules"]
    EXT --> LE["Link Extractor"]
    EXT --> PNG["PNG Downloader<br/>(new module)"]
    EXT --> MON["Web Monitor<br/>(new module: copyright<br/>and trademark checks)"]
```

```java
public interface ContentModule {
    boolean accepts(String contentType);          // e.g. "image/png"
    void process(FetchedDocument doc);            // store, analyze, extract...
}

// registered at startup; the pipeline calls every module that accepts the document
List<ContentModule> modules = List.of(new HtmlLinkExtractor(), new PngDownloader(), new WebMonitor());
```

---

# 8. Step 3: Detecting and Avoiding Problematic Content

## 8.1 Redundant content

Roughly 30% of pages are duplicates. **Hashes or checksums** detect exact duplicates.

```mermaid
flowchart TB
    P["page"] --> E["exact fingerprint<br/>SHA-256 of the bytes"]
    E --> Q1{"seen before?"}
    Q1 -->|"yes"| X1["exact duplicate: drop"]
    Q1 -->|"no"| N["near-duplicate fingerprint<br/>SimHash of the text"]
    N --> Q2{"within a few bits<br/>of a stored SimHash?"}
    Q2 -->|"yes"| X2["near-duplicate: drop"]
    Q2 -->|"no"| KEEP["store, extract links"]
```

### Exact hash vs near-duplicate detection (measured)

| Pair of pages | SHA-256 equal? | SimHash distance (of 64 bits) |
| --- | --- | --- |
| `wiki.test/page/3` vs `mirror.test/copy/3` (exact copy) | **yes** | 0 |
| Same news article fetched twice (only an ad and a timestamp differ) | no | **3** |
| Article vs its AMP version | no | **5** |
| Two different articles | no | **26** |

An exact hash catches mirrors but misses pages that differ only in ads, timestamps or layout. **SimHash** (used by Google for near-duplicate detection) gives similar documents similar fingerprints, so a small Hamming distance (we used ≤ 6) means "near-duplicate".

In the full crawl: **116 exact duplicates** and **30 near-duplicates** (AMP copies) were detected and not stored.

**Pitfall we hit:** at first, the news home page was wrongly dropped as a "near-duplicate" of the mirror's index page. Both pages were mostly lists of links with the same anchor text ("link"). Two fixes worked: fingerprint only text **outside** `<a>` tags, and skip near-duplicate checks for pages with fewer than 50 words.

## 8.2 Spider traps

A **spider trap** is a page (or set of pages) that makes a crawler loop forever, e.g. `www.spidertrapexample.com/foo/bar/foo/bar/foo/bar/...`, or a calendar with an endless "next month" link.

```mermaid
flowchart LR
    T0["/"] --> T1["/foo/"]
    T1 --> T2["/foo/foo/"]
    T2 --> T3["/foo/foo/foo/"]
    T3 --> T4["... forever"]
    C0["/calendar?month=0"] --> C1["/calendar?month=1"]
    C1 --> C2["/calendar?month=2"]
    C2 --> C3["... forever"]
```

There's no one-size-fits-all fix. Common guards:

| Guard | What it stops |
| --- | --- |
| **Maximum URL length** (the book's suggestion) | Ever-growing paths |
| Maximum path depth | `/foo/bar/foo/bar/...` |
| **Per-host page budget** | Anything that produces unlimited pages on one host (calendars, session IDs) |
| Anomaly alerts | Hosts with an unusually large number of discovered pages, which then get manual review and custom filters or exclusion |

Measured on `trap.test`:

| Crawler | Trap pages fetched |
| --- | --- |
| Naive BFS | **426** of its 1,500-page budget (28%), and still growing |
| Designed | **350**: the depth filter rejected 64 deep paths, and the per-host budget (350) stopped the calendar |

## 8.3 URL Seen?: Bloom filter vs hash set

| Approach | Memory for 1 billion URLs | Notes |
| --- | --- | --- |
| Hash set of full URLs (~80 bytes each) | ~80 GB + overhead | Exact |
| Hash set of 8-byte URL fingerprints | ~8 GB + overhead | Tiny chance of a false match |
| **Bloom filter, 1% false positives** | **~1.2 GB** | 9.6 bits per URL; never says "new" for a seen URL |

Measured: 1,000,000 URLs in a **1.20 MB** Bloom filter (7 hash functions) gave a **1.00%** false-positive rate on URLs never added.

A false positive means a new URL is wrongly treated as seen and **skipped**, so ~1% of URLs are never crawled. Crawlers accept that, or use a lower rate.

## 8.4 URL normalization

Different strings often name the same page. Normalize **before** the URL Seen? check:

| Input | Normalized |
| --- | --- |
| `HTTP://Wiki.TEST:80/page/7#history` | `http://wiki.test/page/7` |
| `http://wiki.test/a/b/../../page/7?utm_source=x&id=3` | `http://wiki.test/page/7?id=3` |
| `https://shop.test:443/product/1?sessionid=abc&color=red` | `https://shop.test/product/1?color=red` |
| `http://wiki.test` | `http://wiki.test/` |

Rules: lowercase the scheme and host, drop default ports, drop fragments, resolve `.`/`..`, and remove tracking and session parameters.

Without normalization, the naive crawler fetched **all 300 wiki pages twice** (once plain, once as `?utm_source=sidebar#top` variants).

## 8.5 Data noise

Advertisements, code snippets, spam URLs and other low-value content should be excluded where possible: boilerplate removal, spam classifiers and blocklists.

### Key takeaways

- Exact duplicates: hash the content. Near-duplicates: SimHash with a small Hamming distance, computed over real content (not link text).
- Spider traps: URL length and depth limits, per-host budgets, anomaly alerts and manual review.
- URL Seen?: a Bloom filter takes ~1.2 GB per billion URLs at 1% false positives.
- Normalize URLs, or the same page gets crawled many times.

---

# 9. Experiment: Naive BFS vs the Designed Crawler

Both crawlers ran with 8 worker threads, the same seeds and the same synthetic web of 22 virtual hosts. Every page takes 20 ms to serve; the designed crawler uses a 100 ms politeness delay. The measurements come from the **server's** request log.

```mermaid
flowchart LR
    subgraph web["Synthetic test web (one machine)"]
        WK["wiki.test<br/>300 pages"]
        SM["site0..14.test<br/>20 pages each"]
        MR["mirror.test<br/>exact copies"]
        NW["news.test<br/>article + AMP"]
        SH["shop.test<br/>robots.txt"]
        TR["trap.test<br/>endless paths"]
        SL["slow.test<br/>10 s responses"]
        BR["broken.test<br/>404, 500, pdf, bad HTML"]
    end
    CR["Crawler<br/>8 workers"] --> web
```

| Measure | Naive BFS (FIFO) | Designed crawler |
| --- | --- | --- |
| Peak simultaneous requests to `wiki.test` | **8** | **1** |
| Most requests to `wiki.test` in any 1 second | **315** | 9 |
| Smallest gap between requests to one host | 0 ms | 121 ms (100 ms delay + 20 ms page) |
| `shop.test` with `Crawl-delay: 1` | 14 requests, 0 ms gaps | 1,021 ms minimum gap |
| robots.txt violations | **3** | **0** |
| Wiki pages fetched twice (tracking parameters) | **300** | 0 |
| Exact duplicates detected | 0 (all stored) | 116 |
| Near-duplicates detected | 0 | 30 |
| Spider-trap pages | 426 and growing | 350, then stopped |
| Slow host | 1 timeout, crawl continued | same |
| Result | Hit its 1,500-page budget in 4.4 s | Finished the whole test web: 1,142 downloads, 993 pages stored, in 42.6 s |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#dc2626, #2563eb"
---
xychart-beta
    title "Most requests to one host in any second"
    x-axis ["wiki.test", "trap.test", "mirror.test", "news.test"]
    y-axis "requests in 1 s" 0 --> 330
    bar [315, 293, 106, 61]
    bar [9, 9, 9, 9]
```

*Red: naive BFS. Blue: designed crawler (bars overlap; the blue bars are the short ones at 9).*

**Why the designed crawler is "slower":** politeness caps each host at about 8 requests a second, so one big host takes time. At web scale that's fine, because throughput comes from crawling **millions of hosts in parallel**, not from hammering one.

---

# 10. Step 4: Wrap-Up Topics

| Topic | Key point |
| --- | --- |
| **Server-side rendering** | Many sites build links with JavaScript/AJAX. Plain downloading and parsing misses them, so render pages first (dynamic rendering, e.g. a headless browser) |
| **Filter out unwanted pages** | Storage and crawl capacity are finite, so an anti-spam component drops low-quality and spam pages |
| **Database replication and sharding** | Improve availability, scalability and reliability of the data layer (URL storage, content storage) |
| **Horizontal scaling** | Hundreds or thousands of download servers; keep them stateless (state lives in the frontier and storage) |
| **Availability, consistency, reliability** | The fundamentals from Chapter 1 |
| **Analytics** | Collect crawl metrics (pages/s, error rates, duplicates, per-host stats) to tune the system |

```mermaid
flowchart LR
    URL["URL"] --> D["Downloader"]
    D --> JSQ{"needs JavaScript?"}
    JSQ -->|"no"| P["Parser"]
    JSQ -->|"yes"| R["Rendering service<br/>(headless browser pool)"]
    R --> P
    P --> SPAM{"Spam / low quality?"}
    SPAM -->|"yes"| DROP["drop"]
    SPAM -->|"no"| NEXT["Content Seen?"]
```

## The complete architecture

```mermaid
flowchart TB
    SEEDS["Seed URLs"] --> PRIO["Prioritizer"]
    subgraph frontier["URL Frontier (disk + memory buffers)"]
        FQ[["Front queues<br/>priority"]]
        BQ[["Back queues<br/>one host each"]]
        FQ --> BQ
    end
    PRIO --> FQ
    BQ --> CRAWL["Crawl servers (stateless)<br/>partitioned by host via consistent hashing"]
    CRAWL <--> DNSC["DNS cache"]
    CRAWL <--> ROB["robots.txt cache"]
    CRAWL <--> WEB(("Web"))
    CRAWL --> REND["Rendering service<br/>(JavaScript pages)"]
    CRAWL --> PARSE["Content parser + validation"]
    REND --> PARSE
    PARSE --> DUP{"Content Seen?<br/>SHA-256 + SimHash"}
    DUP --> STORE[("Content storage<br/>30 PB, sharded, replicated")]
    DUP --> EXTRACT["URL extractor + normalizer"]
    EXTRACT --> FILT["URL filter<br/>type, blocklist, trap guards"]
    FILT --> SEEN{"URL Seen?<br/>Bloom filter + URL storage"}
    SEEN --> PRIO
    CRAWL --> MET["Metrics and analytics"]
```

---

# 11. Mock Interview Walkthrough

```mermaid
gantt
    title Web crawler interview, 45 minutes
    dateFormat HH:mm
    axisFormat %H:%M
    section Step 1
    Scope - purpose, volume, content, storage, duplicates : 00:00, 4m
    Goals and estimation                                  : 00:04, 4m
    section Step 2
    Components                                            : 00:08, 7m
    Workflow - 11 steps                                   : 00:15, 4m
    section Step 3
    BFS vs DFS and the problems of FIFO                   : 00:19, 3m
    URL frontier - politeness, priority, freshness        : 00:22, 8m
    Downloader - robots.txt, DNS cache, timeouts          : 00:30, 5m
    Robustness, extensibility, traps, duplicates          : 00:35, 5m
    section Step 4
    Wrap-up - rendering, spam, scaling                    : 00:40, 5m
```

### Talking track

| Phase | What to say |
| --- | --- |
| Scope | "Search indexing, 1 billion HTML pages a month, handle new and edited pages, keep 5 years, ignore duplicates." |
| Estimate | "About 400 pages/s, 800 at peak; 500 KB per page gives 500 TB a month and 30 PB over 5 years." |
| Design | "Seeds feed a URL frontier. Downloaders use a DNS cache, then the parser, a content-seen check, link extraction, a URL filter, and a URL-seen check that feeds new URLs back into the frontier." |
| Traversal | "BFS, but a plain FIFO floods single hosts and ignores importance." |
| Frontier | "Front queues by priority with biased selection; back queues with one host each and a heap of next-allowed times for politeness; recrawl based on update history and importance; disk-backed with memory buffers." |
| Downloader | "Cache and obey robots.txt, cache DNS, partition hosts across servers, crawl from nearby, use short timeouts." |
| Problems | "Content hashes for duplicates (SimHash for near-duplicates), URL normalization, trap guards like URL length, depth and per-host budgets." |
| Wrap-up | "Render JavaScript pages, filter spam, keep crawl servers stateless and scale horizontally, shard and replicate storage." |

---

# 12. Interview Questions and Answers

**Q1. What is the basic crawling algorithm?**
A: Download the pages for a set of URLs, extract new URLs from them, add those to the set, and repeat.

**Q2. What properties must a good crawler have?**
A: Scalability (parallel crawling of billions of pages), robustness (survive bad HTML, slow servers, traps), politeness (don't overload sites), and extensibility (add content types as modules).

**Q3. Estimate the load for 1 billion pages a month.**
A: About 400 pages per second (800 at peak). At 500 KB per page, that's 500 TB a month and 30 PB over 5 years; download bandwidth is about 1.5 Gbit/s.

**Q4. How do you choose seed URLs?**
A: Pick starting points that reach as much of the web as possible. Split the URL space by locality (popular sites per country) or by topic (shopping, sports, health), and pick strong portals for each.

**Q5. Why BFS rather than DFS?**
A: DFS can go extremely deep (or endlessly, in a trap). BFS spreads across many pages and sites and reaches important pages early.

**Q6. What's wrong with a plain FIFO queue for BFS?**
A: Most links point to the same host, so parallel threads flood that host (impolite), and every URL is treated as equally important. In our test, naive BFS sent 315 requests in one second to a single host.

**Q7. How does the frontier enforce politeness?**
A: Back queues each hold URLs from only one host (a mapping table routes URLs). A selector hands a host to one worker at a time, and the host can't be contacted again until a delay has passed (tracked in a heap of next-allowed times).

**Q8. How does the frontier handle priority?**
A: A prioritizer scores URLs (PageRank, traffic, update frequency) into front queues. A selector picks queues at random with a bias toward high priority, so important URLs go first but nothing starves.

**Q9. Why have both front queues and back queues?**
A: Front queues decide what is important; back queues decide when each host may be contacted. Together they give a prioritized, polite order.

**Q10. How do you keep crawled content fresh?**
A: Recrawl based on each page's update history and importance, and use conditional requests (`ETag`/`Last-Modified`), sitemaps and feeds. Naively recrawling in proportion to change rate wastes effort: in our simulation it scored 27% freshness vs 58% for uniform recrawling and 61% for the optimal policy.

**Q11. Where does the frontier live?**
A: Mostly on disk (it can hold hundreds of millions of URLs), with in-memory buffers for enqueue and dequeue that are flushed periodically.

**Q12. What is robots.txt, and how should a crawler use it?**
A: The Robots Exclusion Protocol (RFC 9309): a site's rules on which paths crawlers may fetch. Fetch it before crawling a site, cache it and refresh it periodically, match your user agent's group (or `*`), and let the longest matching rule win, with `*` and `$` wildcards.

**Q13. Why cache DNS?**
A: Lookups take 10–200 ms and are often synchronous, blocking threads. A local cache refreshed periodically removes most lookups; in our test it cut lookups from 1,008 to 19 and tripled throughput.

**Q14. How do you distribute the crawl across many servers?**
A: Partition the URL space by host (e.g. consistent hashing of the host name) so each server owns some hosts and enforces their politeness locally. Servers stay stateless; state lives in the frontier and storage.

**Q15. How do you make the crawler robust?**
A: Consistent hashing for load distribution, persisting crawl state so a crash resumes cleanly, catching exceptions per page so workers never die, validating data, short timeouts and size limits.

**Q16. How do you make it extensible?**
A: A pluggable pipeline: new modules (a PNG downloader, a web monitor for copyright) register for content types without changing the core flow.

**Q17. How do you detect duplicate content?**
A: Hash each page (e.g. SHA-256) and check a store of hashes. For near-duplicates that differ only in ads or timestamps, use SimHash and treat a small Hamming distance as a duplicate, computed over real content rather than navigation text.

**Q18. How do you implement "URL Seen?" for billions of URLs?**
A: A Bloom filter (~1.2 GB per billion URLs at 1% false positives) or a hash set of URL fingerprints, backed by URL storage. Normalize URLs first.

**Q19. What does a Bloom filter false positive mean here?**
A: A new URL is wrongly considered seen and skipped. About 1% of URLs are never crawled at a 1% rate; pick the rate (and memory) to match how much loss is acceptable.

**Q20. What is a spider trap, and how do you avoid it?**
A: A structure that generates endless URLs, such as infinitely deep paths or endless calendars. Use maximum URL length and depth, per-host page budgets, and alerts for hosts with abnormal page counts, followed by manual review and custom filters.

**Q21. Why normalize URLs?**
A: Different strings name the same page (case, default ports, fragments, `..` segments, tracking parameters). Without normalization our naive crawler fetched every wiki page twice.

**Q22. How do you crawl pages that build their links with JavaScript?**
A: Render them first with a headless browser (dynamic rendering), then parse the rendered HTML. It's expensive, so only do it for pages that need it.

**Q23. How do you avoid wasting resources on spam and low-value content?**
A: An anti-spam/quality component (classifiers, blocklists, link-farm detection) filters pages and URLs, and boilerplate removal strips ads and navigation.

**Q24. The designed crawler took 42 s vs 4 s for the naive one. Is that a problem?**
A: No. Politeness limits each host to a few requests a second. At web scale, throughput comes from crawling millions of hosts in parallel; the naive crawler is only "fast" because it overloads individual sites.

---

# 13. Cheat Sheet

```mermaid
flowchart LR
    S["Seeds"] --> F["Frontier<br/>front: priority<br/>back: politeness"]
    F --> D["Downloader<br/>robots, DNS cache,<br/>timeout"]
    D --> P["Parser"]
    P --> C{"Content<br/>Seen?"}
    C --> E["Extract +<br/>normalize"]
    E --> FI["Filter +<br/>trap guards"]
    FI --> U{"URL<br/>Seen?"}
    U --> F
```

## Key numbers

| Item | Value |
| --- | --- |
| Pages | 1 billion/month ≈ 400/s, peak 800/s |
| Storage | 500 KB × 1B = 500 TB/month; 30 PB for 5 years |
| Duplicate content on the web | ~29–30% |
| DNS latency | 10–200 ms (cache it) |
| Bloom filter for URL Seen? | ~1.2 GB per billion URLs at 1% false positives |
| SimHash near-duplicate threshold | ≤ ~3–6 differing bits of 64 |

## Measured in this guide

| Experiment | Result |
| --- | --- |
| Naive BFS vs frontier: peak load on one host | 315 requests/s vs 9; 8 concurrent vs 1 |
| robots.txt violations | 3 vs 0 |
| DNS cache | 108 → 324 pages/s |
| Java frontier | 0 overlapping requests, minimum gap = delay, high priority 19% → 56% of early downloads |
| Recrawl policy | uniform 58%, proportional 27%, optimal 61% fresh |

## Checklist

- [ ] Scope: purpose, volume, content types, new/edited pages, retention, duplicates
- [ ] Goals: scalability, robustness, politeness, extensibility
- [ ] Estimate: 400 pages/s, 30 PB
- [ ] Components and the 11-step workflow
- [ ] BFS and its two problems
- [ ] Frontier: front queues (priority) + back queues (politeness), freshness, disk + memory storage
- [ ] Downloader: robots.txt, distributed crawl, DNS cache, locality, short timeouts
- [ ] Robustness: consistent hashing, saved state, exception handling, validation
- [ ] Extensibility: plug-in modules
- [ ] Problem content: duplicates (hash, SimHash), spider traps, data noise, URL normalization
- [ ] Wrap-up: server-side rendering, spam filtering, sharding and replication, horizontal scaling, analytics

---

## Further reading

- Alex Xu, *System Design Interview: An Insider's Guide*, Chapter 9
- Heydon and Najork, "Mercator: A Scalable, Extensible Web Crawler" (1999)
- Olston and Najork, "Web Crawling" (Foundations and Trends in Information Retrieval, 2010)
- Lee, Leonard, Wang and Loguinov, "IRLbot: Scaling to 6 Billion Pages and Beyond" (WWW 2008)
- Cho and Garcia-Molina, "Effective Page Refresh Policies for Web Crawlers" (2003)
- Manku, Jain and Das Sarma, "Detecting Near-Duplicates for Web Crawling" (SimHash, WWW 2007)
- RFC 9309, "Robots Exclusion Protocol" (2022)
- Bloom, "Space/Time Trade-offs in Hash Coding with Allowable Errors" (1970)

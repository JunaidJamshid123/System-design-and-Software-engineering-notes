# Data Engineering: Complete Study Notes

> Theory, diagrams and worked examples for all 14 topics of the course outline.
> Diagrams are written in **Mermaid**, which renders as visual diagrams in GitHub, GitLab, VS Code (Markdown Preview Mermaid Support extension), Obsidian, Typora and Notion. Code examples use Python, SQL, PySpark and YAML.

---

## Table of Contents

1. [Introduction to Data Engineering](#1-introduction-to-data-engineering)
2. [Understanding Data and Big Data](#2-understanding-data-and-big-data)
3. [Data Engineering Architecture](#3-data-engineering-architecture)
4. [OLTP vs. OLAP](#4-oltp-vs-olap)
5. [Data Storage Systems](#5-data-storage-systems)
6. [Data Pipelines and ETL/ELT](#6-data-pipelines-and-etlelt)
7. [Batch and Stream Processing](#7-batch-and-stream-processing)
8. [Data Orchestration and Workflow Management](#8-data-orchestration-and-workflow-management)
9. [Data Transformation and Data Modeling](#9-data-transformation-and-data-modeling)
10. [Data Engineering Tools and Ecosystem](#10-data-engineering-tools-and-ecosystem)
11. [Data Quality, Security and Monitoring](#11-data-quality-security-and-monitoring)
12. [Analytics Systems on Large-Scale Data](#12-analytics-systems-on-large-scale-data)
13. [IoT-Based Data Engineering Use Case: Smart Home Analytics](#13-iot-based-data-engineering-use-case-smart-home-analytics)
14. [Cloud Data Engineering](#14-cloud-data-engineering)
15. [Quick Revision Sheet and Glossary](#15-quick-revision-sheet-and-glossary)

---

## 1. Introduction to Data Engineering

### 1.1 What is Data Engineering?

**Data engineering** is the discipline of designing, building and operating the systems that **collect, move, store, transform and serve data** so that it is reliable, timely and usable for analytics, machine learning and applications.

A common definition (Reis and Housley, *Fundamentals of Data Engineering*, 2022): data engineering is the development, implementation and maintenance of systems and processes that take in raw data and produce high-quality, consistent information that supports downstream use cases such as analysis and machine learning.

In simple words: **data scientists and analysts can only be as good as the data they receive. Data engineers build the "plumbing" that delivers that data.**

```mermaid
flowchart LR
    S["Raw data sources<br/>apps, databases, APIs,<br/>logs, IoT devices"] --> DE["Data engineering<br/>ingest, store, clean,<br/>transform, model"]
    DE --> A["Analysts<br/>dashboards, reports"]
    DE --> DS["Data scientists<br/>ML models"]
    DE --> APP["Applications<br/>recommendations,<br/>fraud alerts"]
    style DE fill:#E6EEF8,stroke:#2F6DB5,stroke-width:2px
```

**Why it matters**

- Organizations generate data in dozens of systems that do not talk to each other.
- Raw data is messy: duplicates, missing values, different formats and time zones.
- Analytics and AI need data that is **integrated, trustworthy, documented and fresh**.
- Studies regularly report that data scientists spend a large share of their time finding and cleaning data; good data engineering reduces that time.

### 1.2 Data Engineer vs. Software Engineer vs. Data Scientist vs. Data Analyst

| Aspect | Data Engineer | Software Engineer | Data Scientist | Data Analyst |
|---|---|---|---|---|
| **Main goal** | Build reliable data infrastructure and pipelines | Build software products and features | Build predictive models and find insights | Answer business questions with data |
| **Key question** | "How do we get clean data to the right place on time?" | "How do we build this feature correctly?" | "What will happen, and why?" | "What happened?" |
| **Typical outputs** | Pipelines, data warehouses, data lakes, data models | Applications, APIs, services | ML models, experiments, forecasts | Dashboards, reports, ad hoc analyses |
| **Core skills** | SQL, Python, distributed systems, data modeling, cloud | Programming, algorithms, system design | Statistics, ML, Python/R | SQL, Excel, BI tools, statistics |
| **Tools** | Spark, Kafka, Airflow, dbt, Snowflake | Java, Go, React, Git, CI/CD | scikit-learn, PyTorch, Jupyter | Power BI, Tableau, SQL |
| **Works with data at** | Large scale, all stages | Application level | Prepared data sets | Curated, modeled data |

```mermaid
flowchart LR
    SE["Software Engineer<br/>builds the apps that<br/>GENERATE data"] --> DE["Data Engineer<br/>MOVES and PREPARES data"]
    DE --> DA["Data Analyst<br/>DESCRIBES the past"]
    DE --> DS["Data Scientist<br/>PREDICTS the future"]
    DS --> MLE["ML Engineer<br/>DEPLOYS models"]
```

> **Analogy:** If data were water, the software engineer builds the houses that use and produce it, the data engineer builds the pipes, treatment plant and reservoir, the analyst measures how much water was used last month, and the data scientist forecasts next summer's demand.

### 1.3 Role and Responsibilities of a Data Engineer

1. **Data ingestion:** pull or receive data from databases, APIs, files, event streams and IoT devices.
2. **Pipeline development:** build batch and streaming ETL/ELT pipelines.
3. **Storage design:** choose and design data lakes, warehouses and lakehouses; partitioning and file formats.
4. **Data modeling:** design fact and dimension tables, star schemas and analytical models.
5. **Data quality:** validation rules, tests, deduplication and anomaly checks.
6. **Orchestration:** schedule and monitor workflows (Airflow, Prefect, Dagster).
7. **Performance and cost optimization:** tune queries, Spark jobs and cloud spending.
8. **Security and governance:** access control, encryption, PII handling, lineage and cataloging.
9. **Reliability (DataOps):** monitoring, alerting, CI/CD for pipelines, documentation and on-call support.
10. **Collaboration:** work with analysts, scientists and business teams to understand data needs.

### 1.4 The Data Engineering Lifecycle

Reis and Housley describe the lifecycle as five stages supported by six "undercurrents".

```mermaid
flowchart LR
    G["1. Generation<br/>source systems"] --> I["2. Ingestion"]
    I --> ST[("3. Storage")]
    ST --> T["4. Transformation"]
    T --> SV["5. Serving<br/>analytics, ML,<br/>reverse ETL"]
    ST -.-> SV
    subgraph U["Undercurrents (apply to every stage)"]
        direction LR
        U1["Security"] --- U2["Data management"] --- U3["DataOps"] --- U4["Data architecture"] --- U5["Orchestration"] --- U6["Software engineering"]
    end
```

| Stage | Description | Example |
|---|---|---|
| **Generation** | Data is created in source systems the data engineer usually does not own | A booking is saved in the app's PostgreSQL database |
| **Ingestion** | Moving data from sources into the data platform (batch or streaming) | A nightly job copies new bookings; clicks stream through Kafka |
| **Storage** | Persisting data durably and cost-effectively | Raw files in Amazon S3; curated tables in Snowflake |
| **Transformation** | Cleaning, joining, aggregating and modeling data into useful shapes | dbt builds a `fact_bookings` table |
| **Serving** | Making data available to consumers | Power BI dashboard, ML feature table, API, reverse ETL to a CRM |

**Undercurrents:** security (least privilege, encryption), data management (governance, quality, lineage, metadata), DataOps (automation, monitoring, incident response), data architecture (design decisions and trade-offs), orchestration (scheduling and dependencies), and software engineering (version control, testing, code quality).

### 1.5 Data-Driven Applications

A **data-driven application** uses data as a core input to its behaviour, not just as a by-product.

| Application | Data used | Data engineering behind it |
|---|---|---|
| Recommendation engine (Netflix, YouTube, Daraz) | Viewing/purchase history, clicks | Clickstream pipelines, feature tables, batch model training |
| Ride-hailing surge pricing (Uber, Careem) | Real-time demand and driver location | Streaming with Kafka and Flink, geospatial aggregation |
| Fraud detection (banks, JazzCash, Easypaisa) | Transactions, device and location data | Low-latency streaming, rule engines, ML scoring |
| Dynamic pricing (Airbnb, airlines) | Bookings, seasonality, competitor prices | Historical warehouse, daily batch model refresh |
| Smart home energy app | Sensor readings | IoT ingestion (MQTT), time-series storage, alerts |
| University analytics | Enrolments, results, attendance | Warehouse with star schema, dashboards for management |

### 1.6 Real-World Data Engineering Use Cases

1. **E-commerce:** combine orders, inventory, web clicks and marketing data to compute daily sales, conversion funnels and stock forecasts.
2. **Banking and fintech:** real-time fraud scoring, regulatory reporting, customer 360 views.
3. **Telecom:** process billions of call detail records (CDRs) for billing, churn prediction and network planning.
4. **Healthcare:** integrate patient records, lab results and device data while protecting privacy.
5. **Logistics:** track parcels and vehicles in real time; optimize routes.
6. **Media and gaming:** player events for engagement metrics, A/B testing and personalization.
7. **Government:** tax analytics, census and land records integration, open data portals.
8. **IoT / smart cities:** sensors for traffic, energy and air quality.

### 1.7 Introduction to Big Data

**Big data** refers to data sets so large, fast or varied that traditional single-server databases and tools cannot store or process them efficiently. Big data systems therefore use **distributed storage** and **parallel processing** across clusters of machines.

Milestones:

- 2003-2004: Google publishes the Google File System (GFS) and MapReduce papers.
- 2006: Apache Hadoop (HDFS + MapReduce), started by Doug Cutting and Mike Cafarella.
- 2009-2014: Apache Spark (UC Berkeley AMPLab) brings fast in-memory processing.
- 2011: Apache Kafka (LinkedIn) for event streaming.
- 2010s-2020s: cloud data warehouses (BigQuery, Redshift, Snowflake), data lakes on object storage, and lakehouses (Delta Lake, Apache Iceberg, Apache Hudi).

### 1.8 The 3 Vs (and 5 Vs) of Big Data

The **3 Vs** were described by analyst **Doug Laney (META Group, 2001)**.

```mermaid
flowchart TB
    BD(("Big Data"))
    BD --> V1["VOLUME<br/>how much data<br/>TB, PB, EB"]
    BD --> V2["VELOCITY<br/>how fast data<br/>arrives and must<br/>be processed"]
    BD --> V3["VARIETY<br/>how many forms<br/>structured, semi-,<br/>unstructured"]
    BD --> V4["VERACITY<br/>how trustworthy<br/>accuracy, noise,<br/>bias"]
    BD --> V5["VALUE<br/>how useful<br/>business benefit"]
    style V1 fill:#E6EEF8,stroke:#2F6DB5
    style V2 fill:#E3F2EA,stroke:#2E8B57
    style V3 fill:#FCEBD9,stroke:#D9822B
    style V4 fill:#EEE8F7,stroke:#6B4FA0
    style V5 fill:#FFF6D6,stroke:#B8901A
```

| V | Meaning | Example | Engineering response |
|---|---|---|---|
| **Volume** | Scale of data | Facebook stores many petabytes of photos; a telecom generates billions of call records per day | Distributed storage (HDFS, S3), columnar compression, partitioning |
| **Velocity** | Speed of generation and required processing | Stock ticks, clickstreams, sensor readings every second | Streaming platforms (Kafka), stream processors (Flink, Spark Structured Streaming) |
| **Variety** | Different types and formats | Tables, JSON events, images, videos, PDFs, logs | Data lakes, schema-on-read, flexible formats |
| **Veracity** | Quality and trustworthiness | Faulty sensors, duplicate events, fake reviews | Validation, data quality checks, lineage |
| **Value** | Usefulness for decisions | Turning clickstreams into higher conversion | Clear business use cases, good modeling and serving |

> **Exam tip:** Volume, Velocity and Variety are the original three (Laney, 2001). Veracity (IBM) and Value were added later; some authors list up to 7 or 10 Vs (variability, visualization, validity, volatility).

**Units of data volume**

| Unit | Bytes | Intuition |
|---|---|---|
| Kilobyte (KB) | 10^3 | A short email |
| Megabyte (MB) | 10^6 | A photo |
| Gigabyte (GB) | 10^9 | A movie |
| Terabyte (TB) | 10^12 | A large company's daily logs |
| Petabyte (PB) | 10^15 | A big data lake |
| Exabyte (EB) | 10^18 | Global internet traffic in a short period |
| Zettabyte (ZB) | 10^21 | Total data created worldwide per year is measured in tens to hundreds of ZB |

---

## 2. Understanding Data and Big Data

### 2.1 Structured, Semi-Structured and Unstructured Data

| Type | Definition | Schema | Examples | Typical storage |
|---|---|---|---|---|
| **Structured** | Organized in rows and columns with a fixed schema | Fixed, defined before storing (schema-on-write) | Bank transactions, student records, bookings table | Relational databases, data warehouses |
| **Semi-structured** | Has tags or keys giving some structure, but flexible and nested | Self-describing, flexible | JSON API responses, XML, YAML, log lines, emails (headers + body) | Document databases, data lakes, VARIANT/JSON columns |
| **Unstructured** | No predefined data model | None | Images, videos, audio, PDFs, free text, social media posts | Object storage / data lakes |

```mermaid
flowchart LR
    subgraph S["Structured"]
        S1["booking_id, guest, price<br/>1001, Ali, 120<br/>1002, Sara, 95"]
    end
    subgraph SS["Semi-structured"]
        SS1["{ id: 1001,<br/>guest: {name: Ali},<br/>tags: [wifi, pool] }"]
    end
    subgraph U["Unstructured"]
        U1["photos of rooms,<br/>guest reviews text,<br/>support call audio"]
    end
    S --> |"easy to query,<br/>rigid"| X(("analysis<br/>effort"))
    SS --> X
    U --> |"rich but hard<br/>to query"| X
```

> Estimates often quoted in industry say that most enterprise data (around 80%) is unstructured, although most analytics today still runs on structured data.

### 2.2 Data Formats

The same booking record in different formats:

**CSV** (comma-separated values)
```csv
booking_id,guest_name,city,nights,price_per_night,checkin
1001,Ali Khan,Lahore,3,120.00,2026-12-20
1002,Sara Ahmed,Islamabad,2,95.50,2026-12-22
```

**JSON** (JavaScript Object Notation)
```json
{
  "booking_id": 1001,
  "guest": { "name": "Ali Khan", "email": "ali@example.com" },
  "listing": { "city": "Lahore", "amenities": ["wifi", "parking"] },
  "nights": 3,
  "price_per_night": 120.00,
  "checkin": "2026-12-20"
}
```

**XML** (eXtensible Markup Language)
```xml
<booking id="1001">
  <guest><name>Ali Khan</name></guest>
  <listing city="Lahore"><amenity>wifi</amenity><amenity>parking</amenity></listing>
  <nights>3</nights>
  <pricePerNight currency="USD">120.00</pricePerNight>
</booking>
```

**Avro** (row-based binary with a JSON schema)
```json
{
  "type": "record", "name": "Booking", "namespace": "com.example",
  "fields": [
    {"name": "booking_id", "type": "long"},
    {"name": "guest_name", "type": "string"},
    {"name": "nights", "type": "int"},
    {"name": "price_per_night", "type": "double"},
    {"name": "coupon", "type": ["null", "string"], "default": null}
  ]
}
```

**Parquet** (columnar binary) — not human-readable; written with code:
```python
import pandas as pd
df = pd.read_csv("bookings.csv")
df.to_parquet("bookings.parquet", compression="snappy")   # needs pyarrow
print(pd.read_parquet("bookings.parquet", columns=["city", "price_per_night"]))  # reads only 2 columns
```

| Format | Type | Schema | Human readable | Compression | Splittable for parallel reads | Best for |
|---|---|---|---|---|---|---|
| **CSV** | Text, row | None (header only) | Yes | Poor (gzip whole file) | Yes if uncompressed | Simple exchange, small exports |
| **JSON** | Text, nested | Self-describing | Yes | Poor | JSON Lines: yes | APIs, events, semi-structured data |
| **XML** | Text, nested | XSD optional | Yes (verbose) | Poor | Hard | Legacy enterprise, SOAP, documents |
| **Avro** | Binary, row | Embedded schema, supports **schema evolution** | No | Good | Yes | Kafka messages, write-heavy ingestion |
| **Parquet** | Binary, **columnar** | Embedded | No | Excellent (per column) | Yes (row groups) | Analytics, data lakes, warehouses |
| **ORC** | Binary, columnar | Embedded | No | Excellent | Yes (stripes) | Hive/Hadoop analytics |
| **Binary (protobuf, raw)** | Binary | External (.proto) | No | Good | Depends | Service-to-service messages, images, audio |

> **Rule of thumb:** Use **Avro** for streaming and row-by-row writes, **Parquet** for analytics where queries read a few columns of many rows, **JSON** for APIs, and **CSV** only for simple data exchange.

### 2.3 Data Sources

| Source | How data is obtained | Example |
|---|---|---|
| **Operational databases** | SQL queries, database exports, Change Data Capture (CDC) | PostgreSQL bookings table, MySQL orders |
| **APIs** | HTTP REST/GraphQL requests, webhooks | Payment gateway API, weather API, Google Ads API |
| **Applications** | Event tracking SDKs, application events | "search", "view_listing", "book" events from a mobile app |
| **Logs** | Log shippers (Fluent Bit, Filebeat), syslog | Web server access logs, application error logs |
| **IoT devices** | MQTT, HTTP, gateways | Temperature, motion and energy sensors |
| **Files** | SFTP, email attachments, shared drives | Daily CSV from a partner bank |
| **Third-party / SaaS** | Connectors (Fivetran, Airbyte) | Salesforce, Google Analytics, Shopify |

### 2.4 High-Volume Data: Airbnb-Style Booking Example

Imagine a booking platform like Airbnb.

```mermaid
flowchart LR
    U["Guests and hosts<br/>web and mobile"] --> APP["Booking app"]
    APP --> DB[("Operational DB<br/>bookings, listings,<br/>users, payments")]
    APP --> EV["Event tracking<br/>search, view, click"]
    DB --> |"nightly batch / CDC"| LAKE[("Data lake")]
    EV --> |"stream"| LAKE
    LAKE --> WH[("Warehouse<br/>fact_bookings")]
    WH --> BI["Revenue, occupancy,<br/>pricing dashboards"]
```

**Estimating volume (illustrative numbers):**

| Data | Rate | Size per record | Daily volume | Yearly volume |
|---|---|---|---|---|
| Bookings | 1,000,000 per day | 2 KB | 2 GB | ≈ 730 GB |
| Search events | 500,000,000 per day | 1 KB | 500 GB | ≈ 182 TB |
| Listing photos | 200,000 new per day | 3 MB | 600 GB | ≈ 219 TB |

Calculation for searches: 500,000,000 × 1 KB = 500,000,000 KB = 500 GB/day; × 365 ≈ 182.5 TB/year.

**Lesson:** the transactional data (bookings) is small; behavioural events and media are where the volume is. A single PostgreSQL server cannot store and scan 180 TB of events efficiently, so events go to a **data lake** in columnar format, partitioned by date.

### 2.5 High-Velocity Data: Real-Time User Activity

**Velocity** is about how fast data arrives and how quickly it must be acted on.

Example: the same platform at peak time receives **50,000 events per second** (searches, clicks, map moves).

- Events per minute = 50,000 × 60 = 3,000,000.
- At 1 KB per event: 50 MB per second of incoming data.

Use cases needing low latency:

- Show "3 people are looking at this listing right now" (seconds).
- Detect a stolen card making many bookings in a few minutes (sub-second to seconds).
- Update surge pricing every minute.

```mermaid
sequenceDiagram
    participant App as Mobile app
    participant K as Kafka topic "user_activity"
    participant F as Stream processor (Flink)
    participant R as Redis / dashboard
    App->>K: event view (user 42, listing 7)
    App->>K: event book (user 42, listing 7)
    K->>F: consume events continuously
    F->>F: count views per listing<br/>in 1-minute windows
    F->>R: listing 7 has 3 viewers now
```

### 2.6 High-Variety Data: Text, Images, Videos, Logs and Documents

| Variety | Example in a booking platform | Processing technique |
|---|---|---|
| **Text** | Guest reviews, messages | NLP: sentiment analysis, language detection, keyword extraction |
| **Images** | Listing photos | Computer vision: room-type classification, quality checks, duplicate detection |
| **Videos** | Virtual tours | Thumbnail extraction, transcoding, content moderation |
| **Logs** | Server and app logs | Parsing with regex/grok, error-rate metrics |
| **Documents** | ID cards, invoices (PDF) | OCR, entity extraction |
| **Tables** | Bookings, payments | SQL, aggregation |

Variety means the platform cannot rely on one fixed schema: raw data lands in a **data lake** and is given structure later (**schema-on-read**). Unstructured data is often converted into structured features (e.g., review → sentiment score) or vector embeddings for search and AI.

### 2.7 Data Generation and Collection

| Method | Description | Example |
|---|---|---|
| **Pull (polling)** | The pipeline periodically requests data | Call a REST API every hour; query new DB rows |
| **Push** | The source sends data when it is created | Webhooks, app SDK sends events, IoT device publishes MQTT messages |
| **Log shipping** | Agents tail log files and forward lines | Fluent Bit → Kafka |
| **Change Data Capture (CDC)** | Read the database's transaction log to capture inserts, updates and deletes | Debezium reads PostgreSQL WAL → Kafka |
| **Batch file drops** | Files delivered on a schedule | Partner uploads `sales_2026-12-13.csv` to SFTP |
| **Web scraping** | Extract data from web pages (respecting terms of use) | Competitor price monitoring |
| **Manual entry / forms** | Humans enter data | Survey forms |

### 2.8 Data Ingestion Challenges

1. **Schema changes (schema drift):** the source adds, renames or changes a column and the pipeline breaks.
2. **Data quality:** missing values, wrong types, duplicates, inconsistent formats (dates like `13/12/2026` vs `2026-12-13`).
3. **Late and out-of-order data:** mobile events arrive hours later when the phone reconnects.
4. **Duplicates:** retries and "at-least-once" delivery send the same event twice.
5. **Scale and spikes:** traffic during sales or holidays can be 10× normal.
6. **API limits:** rate limits, pagination, authentication tokens that expire.
7. **Source system impact:** heavy extraction queries can slow down the production database.
8. **Security and compliance:** PII must be encrypted or masked; data residency rules.
9. **Many heterogeneous sources:** each with different protocols and formats.
10. **Network failures and partial loads:** pipelines must retry safely (idempotency).
11. **Time zones and clocks:** devices with wrong clocks; mixing local time with UTC.

---

## 3. Data Engineering Architecture

### 3.1 Overview of Modern Data Architecture

A **modern data architecture** is a layered set of systems that moves data from sources to consumers.

```mermaid
flowchart LR
    subgraph SRC["Data sources"]
        A1["Databases"]
        A2["APIs / SaaS"]
        A3["App events"]
        A4["Logs"]
        A5["IoT devices"]
    end
    subgraph ING["Ingestion layer"]
        B1["Batch: Airbyte,<br/>Fivetran, AWS Glue"]
        B2["Streaming: Kafka,<br/>Kinesis, Pub/Sub"]
    end
    subgraph STO["Storage layer"]
        C1[("Data lake<br/>S3 / ADLS / GCS")]
        C2[("Warehouse /<br/>lakehouse")]
    end
    subgraph PRO["Processing and<br/>transformation layer"]
        D1["Spark / Flink"]
        D2["dbt / SQL"]
    end
    subgraph SRV["Serving layer"]
        E1["BI dashboards"]
        E2["ML / AI"]
        E3["Apps, APIs,<br/>reverse ETL"]
    end
    SRC --> ING --> STO --> PRO --> STO
    STO --> SRV
    ORC["Orchestration: Airflow / Dagster / Prefect"] -.-> ING
    ORC -.-> PRO
    GOV["Governance, quality, security, monitoring"] -.-> STO
```

### 3.2 Data Lifecycle: Store → Query → Analyze

```mermaid
flowchart LR
    ST["STORE<br/>land raw data durably<br/>(lake, warehouse)"] --> Q["QUERY<br/>retrieve, filter, join,<br/>aggregate (SQL, Spark)"]
    Q --> AN["ANALYZE<br/>dashboards, statistics,<br/>ML, decisions"]
    AN --> |"new questions,<br/>new data needs"| ST
```

- **Store:** choose the right storage (object storage for raw files, warehouse for structured tables), format (Parquet) and layout (partitions).
- **Query:** use engines that scale (Spark SQL, Trino, BigQuery, Snowflake); optimize with partitions, clustering and columnar formats.
- **Analyze:** BI dashboards, statistical analysis, machine learning; results drive actions and new data requirements.

### 3.3 Data Sources and Destinations

| Sources (where data comes from) | Destinations (where data goes) |
|---|---|
| OLTP databases (PostgreSQL, MySQL, Oracle) | Data lakes (S3, ADLS, GCS) |
| SaaS apps (Salesforce, HubSpot, Shopify) | Data warehouses (Snowflake, BigQuery, Redshift) |
| Event streams (app clicks, IoT) | Lakehouses (Databricks, Iceberg tables) |
| Files (CSV, Excel, PDFs) | BI tools (Power BI, Tableau) |
| Logs and metrics | Feature stores and ML platforms |
| Public data and APIs | Operational systems via **reverse ETL** (e.g., sync customer scores back into a CRM) |

### 3.4 The Layers in Detail

| Layer | Purpose | Key concerns | Tools |
|---|---|---|---|
| **Ingestion** | Bring data in from sources | Batch vs streaming, CDC, connectors, schema drift, retries | Airbyte, Fivetran, Kafka Connect, Debezium, AWS Glue, Azure Data Factory, Kinesis, Pub/Sub |
| **Storage** | Keep data durably and cheaply | Format, partitioning, compression, retention, cost | S3, ADLS, GCS, HDFS, Snowflake, BigQuery, Delta/Iceberg |
| **Processing** | Compute on data at scale | Batch vs stream, distributed execution, performance | Spark, Flink, Beam/Dataflow, Kafka Streams |
| **Transformation** | Clean, join, aggregate and model | Business logic, tests, documentation, lineage | dbt, SQL, Spark SQL |
| **Analytics and visualization** | Deliver insight | Semantic layer, metric consistency, performance | Power BI, Tableau, Looker, Superset, Grafana |

### 3.5 Medallion (Bronze / Silver / Gold) Architecture

A widely used way to organize a lake or lakehouse into quality layers (popularized by Databricks).

```mermaid
flowchart LR
    SRC["Sources"] --> B[("BRONZE<br/>raw, as ingested,<br/>append-only")]
    B --> S[("SILVER<br/>cleaned, deduplicated,<br/>typed, conformed")]
    S --> G[("GOLD<br/>business-level<br/>aggregates, star schemas")]
    G --> BI["BI and ML"]
    style B fill:#F3E2D3,stroke:#8C5A2B
    style S fill:#EEF0F2,stroke:#7A7F85
    style G fill:#FFF3C4,stroke:#B8901A
```

| Layer | Contents | Example |
|---|---|---|
| Bronze | Raw copies of source data, including bad records | `bronze.booking_events` JSON exactly as received |
| Silver | Validated, deduplicated, standardized data | `silver.bookings` with correct types, UTC timestamps, no duplicates |
| Gold | Business-ready models | `gold.daily_revenue_by_city`, `gold.fact_bookings` |

### 3.6 Batch vs. Real-Time Architecture

| Aspect | Batch architecture | Real-time (streaming) architecture |
|---|---|---|
| Data processed | Bounded chunks (e.g., yesterday's data) | Unbounded, continuous events |
| Latency | Minutes to hours | Milliseconds to seconds |
| Typical tools | Airflow + Spark/dbt + warehouse | Kafka + Flink/Spark Streaming + fast store |
| Complexity | Lower | Higher (state, ordering, late data, exactly-once) |
| Cost | Usually cheaper | Always-on resources |
| Example | Daily sales report | Fraud alert within 1 second |

### 3.7 End-to-End Data Flow Example

**Scenario:** an online booking company wants a daily revenue dashboard and real-time fraud alerts.

```mermaid
flowchart TB
    APP["Booking app"] --> PG[("PostgreSQL<br/>OLTP")]
    APP --> |"click events"| KAF["Kafka"]
    PG --> |"CDC via Debezium"| KAF
    KAF --> FL["Flink<br/>fraud rules"]
    FL --> AL["Alerts to<br/>risk team"]
    KAF --> |"Kafka Connect<br/>S3 sink"| S3[("S3 data lake<br/>bronze Parquet")]
    S3 --> SP["Spark job<br/>clean + dedupe"]
    SP --> SIL[("silver tables")]
    SIL --> DBT["dbt models"]
    DBT --> WH[("Snowflake<br/>gold: fact_bookings")]
    WH --> PBI["Power BI<br/>revenue dashboard"]
    AF["Airflow DAG<br/>daily 02:00"] -.-> SP
    AF -.-> DBT
```

### 3.8 Lambda and Kappa Architectures (Overview)

**Lambda architecture** (Nathan Marz, around 2011) runs a **batch layer** and a **speed (streaming) layer** in parallel and merges their results in a **serving layer**.

```mermaid
flowchart LR
    D["Incoming data"] --> BL["Batch layer<br/>master dataset,<br/>recompute all views<br/>(Hadoop / Spark)"]
    D --> SL["Speed layer<br/>real-time views for<br/>recent data<br/>(Storm / Flink)"]
    BL --> SV["Serving layer<br/>merge batch +<br/>real-time views"]
    SL --> SV
    SV --> Q["Queries"]
```

**Kappa architecture** (Jay Kreps, 2014) removes the batch layer: **everything is a stream**. Historical reprocessing is done by replaying the event log (e.g., Kafka with long retention) through the same streaming code.

```mermaid
flowchart LR
    D["Incoming data"] --> LOG[("Immutable event log<br/>Kafka, long retention")]
    LOG --> SP["Single stream<br/>processing layer<br/>(Flink / Kafka Streams)"]
    SP --> SV[("Serving store")]
    SV --> Q["Queries"]
    LOG -. "replay to reprocess" .-> SP
```

| Aspect | Lambda | Kappa |
|---|---|---|
| Layers | Batch + speed + serving | Stream + serving |
| Codebases | Two (batch and streaming logic) | One |
| Reprocessing | Batch layer recomputes | Replay the log |
| Accuracy | Batch layer corrects approximate real-time results | Depends on stream processor's exactness |
| Complexity | Higher (keep two pipelines consistent) | Lower, but needs a strong stream processor |
| Best for | Mixed workloads, heavy historical analytics | Event-driven systems where all data is a stream |

---

## 4. OLTP vs. OLAP

### 4.1 Introduction to OLTP

**OLTP (Online Transaction Processing)** systems run the day-to-day operations of a business: many short, concurrent transactions that read or write a few rows, with strong consistency (ACID).

```sql
-- OLTP: a guest books a listing (touches a few rows, must be atomic)
BEGIN;
INSERT INTO bookings (booking_id, guest_id, listing_id, checkin, nights, amount)
VALUES (1003, 42, 7, '2026-12-24', 2, 190.00);
UPDATE listings SET available = FALSE WHERE listing_id = 7 AND date = '2026-12-24';
COMMIT;
```

### 4.2 Introduction to OLAP

**OLAP (Online Analytical Processing)** systems support analysis and decision-making: complex, read-heavy queries that scan and aggregate millions or billions of historical rows.

```sql
-- OLAP: revenue by city and month for the last two years (scans many rows)
SELECT l.city,
       DATE_TRUNC('month', b.checkin) AS month,
       COUNT(*)                        AS bookings,
       SUM(b.amount)                   AS revenue,
       AVG(b.nights)                   AS avg_nights
FROM   fact_bookings b
JOIN   dim_listing   l ON l.listing_key = b.listing_key
WHERE  b.checkin >= DATE '2025-01-01'
GROUP BY l.city, DATE_TRUNC('month', b.checkin)
ORDER BY month, revenue DESC;
```

### 4.3 OLTP vs. OLAP Comparison

| Basis | OLTP | OLAP |
|---|---|---|
| Purpose | Run the business | Analyze the business |
| Users | Customers, clerks, applications (thousands) | Analysts, managers, data scientists (fewer) |
| Operations | INSERT, UPDATE, DELETE, point SELECT | Large SELECTs with joins and aggregations |
| Rows per query | Few | Millions to billions |
| Data | Current, detailed | Historical, integrated, often summarized |
| Schema design | Normalized (3NF) | Denormalized (star/snowflake) |
| Storage layout | Row-oriented | Column-oriented |
| Response time | Milliseconds | Seconds to minutes |
| Consistency | Strict ACID | Eventual / batch refresh is often acceptable |
| Examples | PostgreSQL, MySQL, Oracle, SQL Server | Snowflake, BigQuery, Redshift, ClickHouse, Synapse |

```mermaid
flowchart LR
    subgraph OLTP["OLTP world"]
        U["Users / apps"] --> DB[("Operational DBs<br/>normalized, row store")]
    end
    DB --> |"ETL / ELT / CDC"| DW
    subgraph OLAP["OLAP world"]
        DW[("Data warehouse<br/>star schema, column store")] --> AN["Analysts, BI, ML"]
    end
```

### 4.4 Operational Databases vs. Analytical Databases

- **Operational databases** store the current state of the business (the booking exists now, the account balance now). They are optimized for many small concurrent writes and must protect transactional integrity.
- **Analytical databases** store history and integrated data from many operational systems, optimized for scanning and aggregating. They are usually refreshed by pipelines and are kept separate so that heavy analytical queries do not slow down the production system.

### 4.5 Transactional vs. Analytical Workloads

| Characteristic | Transactional workload | Analytical workload |
|---|---|---|
| Access pattern | Random reads/writes of single rows by key | Sequential scans of a few columns over many rows |
| Concurrency | Very high (thousands of users) | Moderate |
| Bottleneck | Locking, latency, IOPS | Disk/network bandwidth, CPU for aggregation |
| Indexes | B-tree indexes on keys | Columnar storage, partitioning, zone maps, clustering |
| Example question | "What is booking 1003's status?" | "What was average occupancy per city per month in 2025?" |

### 4.6 Row-Oriented vs. Column-Oriented Storage

Consider this table:

| booking_id | city | nights | amount |
|---|---|---|---|
| 1001 | Lahore | 3 | 360 |
| 1002 | Islamabad | 2 | 191 |
| 1003 | Lahore | 2 | 190 |

**Row-oriented storage** writes complete rows one after another:
```
[1001, Lahore, 3, 360] [1002, Islamabad, 2, 191] [1003, Lahore, 2, 190]
```

**Column-oriented storage** writes each column's values together:
```
booking_id: [1001, 1002, 1003]
city:       [Lahore, Islamabad, Lahore]
nights:     [3, 2, 2]
amount:     [360, 191, 190]
```

```mermaid
flowchart TB
    subgraph R["Row store: SUM(amount) must read EVERY column of every row"]
        r1["1001, Lahore, 3, 360"] --- r2["1002, Islamabad, 2, 191"] --- r3["1003, Lahore, 2, 190"]
    end
    subgraph C["Column store: SUM(amount) reads ONLY the amount column"]
        c1["booking_id<br/>1001 1002 1003"]
        c2["city<br/>Lahore Islamabad Lahore"]
        c3["nights<br/>3 2 2"]
        c4["amount<br/>360 191 190"]
    end
    style c4 fill:#E3F2EA,stroke:#2E8B57,stroke-width:2px
```

| Aspect | Row-oriented | Column-oriented |
|---|---|---|
| Best for | OLTP: read/write whole rows | OLAP: aggregate few columns over many rows |
| Insert a single row | Fast (one place) | Slower (touch every column file) |
| Read a few columns of many rows | Wasteful (reads all columns) | Fast (reads only needed columns) |
| Compression | Moderate | Excellent (similar values together; run-length and dictionary encoding) |
| Examples | PostgreSQL, MySQL, Oracle (default) | Parquet, ORC, Redshift, BigQuery, Snowflake, ClickHouse, Vertica |

**Worked example:** a table has 100 columns and 1 billion rows, each value about 8 bytes (800 GB total). A query sums one column.

- Row store: reads about 800 GB.
- Column store: reads about 1/100 of the data = 8 GB, and after compression perhaps 2 GB. That is why analytical databases are columnar.

### 4.7 Data Warehouses

A **data warehouse** is a central repository of **integrated, structured, historical data** optimized for analytics. Bill Inmon's classic definition: *subject-oriented, integrated, time-variant and non-volatile*.

- Schema-on-write: data is cleaned and modeled before loading.
- Columnar, massively parallel processing (MPP) engines.
- Examples: Snowflake, Google BigQuery, Amazon Redshift, Azure Synapse Analytics, Teradata, Oracle Autonomous Data Warehouse.

### 4.8 Data Lakes

A **data lake** stores **all kinds of raw data** (structured, semi-structured and unstructured) at low cost, usually on **object storage**, in open file formats.

- Schema-on-read: structure is applied when data is read.
- Cheap and scalable; supports ML on raw data.
- Risk: without governance it becomes a **data swamp** (nobody knows what data exists or whether it is correct).
- Examples: Amazon S3, Azure Data Lake Storage Gen2, Google Cloud Storage, HDFS.

### 4.9 Data Lakehouses

A **lakehouse** combines the low-cost, open storage of a data lake with warehouse features: **ACID transactions, schema enforcement, time travel, updates/deletes, and fast SQL**. This is achieved with **open table formats** (Delta Lake, Apache Iceberg, Apache Hudi) that add a metadata/transaction layer on top of Parquet files.

```mermaid
flowchart TB
    subgraph G1["1990s-2000s: Data warehouse"]
        W[("Structured data only<br/>proprietary storage<br/>BI and SQL")]
    end
    subgraph G2["2010s: Data lake + warehouse (two-tier)"]
        L[("Lake: all raw data<br/>cheap, open files")] --> W2[("Warehouse copy<br/>for BI")]
    end
    subgraph G3["2020s: Lakehouse"]
        F[("Open files on object storage<br/>Parquet")] --- TF["Table format layer<br/>Delta / Iceberg / Hudi<br/>ACID, schema, time travel"]
        TF --- E["Engines: Spark, Trino,<br/>Snowflake, Databricks SQL<br/>BI + ML on same data"]
    end
    G1 --> G2 --> G3
```

| Feature | Data warehouse | Data lake | Data lakehouse |
|---|---|---|---|
| Data types | Structured | All | All |
| Schema | On write | On read | Enforced on write, evolvable |
| Storage cost | Higher | Lowest | Low |
| ACID transactions | Yes | No (plain files) | Yes |
| Performance for BI | Excellent | Poor without extra engines | Good to excellent |
| ML on raw data | Limited | Excellent | Excellent |
| Open formats | Usually proprietary | Yes | Yes |
| Examples | Snowflake, Redshift, BigQuery | S3 + Parquet, HDFS | Databricks (Delta), Iceberg on S3 with Trino/Snowflake, Microsoft Fabric OneLake |

### 4.10 Real-World Examples and Use Cases

| Organization type | OLTP | OLAP / analytics |
|---|---|---|
| Booking platform | Bookings, payments, listing calendars in PostgreSQL | Occupancy and revenue analysis in Snowflake |
| Bank | Core banking (account debits/credits) in Oracle | Risk reporting, customer segmentation in a warehouse |
| University | Enrolment and fee systems | Pass-rate trends, dropout analysis |
| E-commerce | Orders, carts, inventory | Sales trends, basket analysis, demand forecasting |
| Telecom | Real-time billing, SIM activation | Churn analytics on years of call records in a lake |

---

## 5. Data Storage Systems

### 5.1 Relational Databases in Data Engineering

Relational databases (PostgreSQL, MySQL, SQL Server, Oracle) are central to data engineering in three ways:

1. **As sources:** most business data starts in OLTP databases; data engineers extract from them (queries or CDC).
2. **As small warehouses / serving stores:** PostgreSQL can serve modest analytics, metadata, or aggregated results for apps.
3. **As metadata stores:** Airflow, Hive Metastore and many tools keep their state in PostgreSQL or MySQL.

Key concepts used daily: SQL, primary/foreign keys, indexes, transactions (ACID), normalization, views, and query plans (`EXPLAIN`).

```sql
-- Extracting only new rows from a source table using a watermark (incremental load)
SELECT booking_id, guest_id, listing_id, amount, updated_at
FROM   bookings
WHERE  updated_at >  '2026-12-12 02:00:00'   -- last successful load time
  AND  updated_at <= '2026-12-13 02:00:00'   -- current run time
ORDER BY updated_at;
```

### 5.2 NoSQL Databases

| Type | Data model | Examples | Data engineering use |
|---|---|---|---|
| **Key-value** | key → value | Redis, DynamoDB | Caches, real-time counters, session stores, feature serving |
| **Document** | JSON-like documents | MongoDB, Couchbase, Firestore | App backends; source of semi-structured data |
| **Wide-column** | Rows with flexible column families | Cassandra, HBase, Bigtable | High-volume writes: IoT, time series, event logs |
| **Graph** | Nodes and edges | Neo4j, Amazon Neptune | Fraud rings, recommendations, knowledge graphs |
| **Time-series** | Timestamped measurements | InfluxDB, TimescaleDB, Prometheus | Sensor data, metrics, monitoring |
| **Search** | Inverted indexes | Elasticsearch, OpenSearch | Log analytics, full-text search |

NoSQL systems typically scale horizontally and offer flexible schemas, often trading strict consistency for availability (BASE, eventual consistency).

### 5.3 Data Warehouses, Data Lakes and Lakehouses (Storage View)

These were introduced in Section 4. From a storage perspective:

| | Warehouse | Lake | Lakehouse |
|---|---|---|---|
| Where data physically lives | Managed, proprietary columnar storage | Object storage (S3/ADLS/GCS) as files | Object storage files + table-format metadata |
| Unit of storage | Tables (micro-partitions in Snowflake, columnar blocks in Redshift) | Files and folders | Tables backed by Parquet files and a transaction log |
| Who manages layout | The warehouse | You (folders, partitions, file sizes) | The table format (with your partitioning choices) |
| Typical data | Curated, modeled | Raw and curated, any format | Raw to gold layers |

**Open table formats**

| Format | Origin | Key features |
|---|---|---|
| **Delta Lake** | Databricks (2019, now Linux Foundation) | Transaction log (`_delta_log`), ACID, time travel, MERGE, schema enforcement |
| **Apache Iceberg** | Netflix (2017, Apache) | Hidden partitioning, partition evolution, snapshots, engine-neutral (Spark, Trino, Flink, Snowflake, BigQuery) |
| **Apache Hudi** | Uber (2016, Apache) | Upserts and incremental processing, copy-on-write and merge-on-read tables |

```sql
-- Delta Lake / Iceberg style operations (Spark SQL)
MERGE INTO silver.bookings AS t
USING bronze.booking_updates AS s
ON t.booking_id = s.booking_id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;

SELECT * FROM silver.bookings VERSION AS OF 42;            -- time travel (Delta)
SELECT * FROM silver.bookings TIMESTAMP AS OF '2026-12-01'; -- time travel by time
```

### 5.4 Object Storage (Amazon S3, Azure Blob, Google Cloud Storage)

**Object storage** stores data as **objects** (file content + metadata) in flat **buckets/containers**, addressed by a **key**. There are no real directories; "folders" are just key prefixes.

```mermaid
flowchart LR
    subgraph B["Bucket: company-datalake"]
        O1["key: bronze/bookings/dt=2026-12-12/part-0001.parquet"]
        O2["key: bronze/bookings/dt=2026-12-13/part-0001.parquet"]
        O3["key: raw/photos/listing_7/room1.jpg"]
    end
    APP["Spark / Athena /<br/>Snowflake / Python"] --> |"HTTPS API<br/>GET / PUT / LIST"| B
```

| Feature | Description |
|---|---|
| Scalability | Virtually unlimited objects; you pay for what you store |
| Durability | Designed for very high durability by replicating across devices and facilities (Amazon S3 is designed for 99.999999999%, "eleven nines") |
| Access | HTTP(S) REST API, SDKs, CLI (`aws s3 cp`, `az storage blob`, `gsutil`/`gcloud storage`) |
| Storage classes / tiers | Hot (frequent access) → cool/infrequent → archive (e.g., S3 Standard, S3 Standard-IA, S3 Glacier; Azure Hot/Cool/Cold/Archive; GCS Standard/Nearline/Coldline/Archive) |
| Lifecycle policies | Automatically move old data to cheaper tiers or delete it |
| Versioning | Keep previous versions of objects (protection against accidental deletes) |
| Security | IAM policies, bucket policies, encryption at rest (SSE), private endpoints |

| Service | Container name | Notes |
|---|---|---|
| **Amazon S3** | Bucket | De facto standard API; many tools speak "S3 API" |
| **Azure Blob Storage / ADLS Gen2** | Storage account → container | ADLS Gen2 adds a **hierarchical namespace** (real directories, POSIX-like ACLs) for analytics |
| **Google Cloud Storage** | Bucket | Integrated with BigQuery and Dataproc |

```python
# Upload a local Parquet file to S3 with boto3
import boto3
s3 = boto3.client("s3")
s3.upload_file("bookings.parquet", "company-datalake",
               "bronze/bookings/dt=2026-12-13/bookings.parquet")
```

### 5.5 Columnar Storage Formats: Parquet and ORC

**Apache Parquet** (Twitter and Cloudera, 2013) is the most common analytics file format.

```mermaid
flowchart TB
    subgraph PF["Parquet file"]
        M["Magic number PAR1"]
        subgraph RG1["Row group 1 (e.g., 128 MB of rows)"]
            CC1["Column chunk: booking_id<br/>pages"]
            CC2["Column chunk: city<br/>dictionary + pages"]
            CC3["Column chunk: amount<br/>pages"]
        end
        subgraph RG2["Row group 2"]
            CC4["Column chunks ..."]
        end
        FT["Footer: schema + per-column min/max<br/>statistics for every row group"]
    end
    M --> RG1 --> RG2 --> FT
```

| Concept | Meaning |
|---|---|
| **Row group** | Horizontal slice of rows (typically 64 MB to 1 GB); the unit of parallel reading |
| **Column chunk** | All values of one column within a row group |
| **Page** | Unit of encoding/compression inside a column chunk |
| **Footer metadata** | Schema and statistics (min, max, null count) for each column chunk |
| **Encoding** | Dictionary encoding, run-length encoding (RLE), bit-packing, delta encoding |

**Why Parquet is fast:**

1. **Column pruning (projection pushdown):** read only the columns the query needs.
2. **Predicate pushdown:** skip whole row groups whose min/max statistics cannot match the filter (e.g., `WHERE amount > 1000` skips row groups with max amount 800).
3. **Compression:** similar values stored together compress very well.

**Apache ORC** (Optimized Row Columnar, Hortonworks/Facebook, 2013) is similar: data is split into **stripes** with column streams, indexes and statistics; it is popular in the Hive ecosystem and supports ACID tables in Hive.

| | Parquet | ORC |
|---|---|---|
| Unit | Row group | Stripe |
| Ecosystem | Spark, Trino, BigQuery, Snowflake, pandas, Delta/Iceberg (default) | Hive, Presto/Trino, Spark |
| Nested data | Strong (Dremel-style encoding) | Supported |
| Built-in indexes | Statistics, optional bloom filters, page index | Statistics, bloom filters, row index |

### 5.6 Data Partitioning

**Partitioning** splits a large data set into smaller parts based on the value of one or more columns (often date), so queries can **skip partitions** that do not match the filter (**partition pruning**).

**Hive-style partition layout on object storage:**
```
s3://company-datalake/silver/bookings/
    year=2026/month=12/day=12/part-0000.parquet
    year=2026/month=12/day=12/part-0001.parquet
    year=2026/month=12/day=13/part-0000.parquet
```

```python
# PySpark: write partitioned Parquet
(df.withColumn("dt", F.to_date("checkin"))
   .write.mode("overwrite")
   .partitionBy("dt")
   .parquet("s3://company-datalake/silver/bookings/"))

# A query with a partition filter reads only one folder
spark.read.parquet("s3://company-datalake/silver/bookings/") \
     .where("dt = '2026-12-13'") \
     .groupBy("city").sum("amount")
```

```mermaid
flowchart LR
    Q["Query:<br/>WHERE dt = '2026-12-13'"] --> P1["dt=2026-12-11<br/>SKIPPED"]
    Q --> P2["dt=2026-12-12<br/>SKIPPED"]
    Q --> P3["dt=2026-12-13<br/>READ"]
    style P3 fill:#E3F2EA,stroke:#2E8B57,stroke-width:2px
    style P1 fill:#F2F4F7,stroke:#9AA0A6
    style P2 fill:#F2F4F7,stroke:#9AA0A6
```

**Choosing a partition key**

| Good partition key | Bad partition key |
|---|---|
| Frequently used in filters (date, region) | Rarely filtered |
| Low to moderate cardinality (days, countries) | Very high cardinality (user_id, booking_id) → millions of tiny folders |
| Gives partitions of a healthy size (hundreds of MB to a few GB) | Causes the **small files problem** (thousands of KB-sized files slow every query) |

Related techniques: **bucketing/clustering** (hash rows into a fixed number of files by a key such as `user_id`), **Z-ordering / clustering keys** (co-locate related values inside files), and warehouse partitioning (BigQuery partitioned and clustered tables, Snowflake micro-partitions with clustering keys).

### 5.7 Data Compression

| Codec | Speed | Compression ratio | Splittable | Typical use |
|---|---|---|---|---|
| **Snappy** | Very fast | Moderate | Inside Parquet/ORC blocks | Default for Parquet in Spark; good balance |
| **Gzip (deflate)** | Slow | High | No (for plain files) | Archives, CSV/JSON exchange |
| **Zstandard (zstd)** | Fast | High | Inside Parquet/ORC | Increasingly the preferred modern default |
| **LZ4** | Fastest | Lower | Inside containers | Low-latency systems, Kafka |
| **Bzip2** | Very slow | High | Yes | Rare today |

**Trade-off:** higher compression saves storage and network I/O but costs CPU. In analytics, I/O is usually the bottleneck, so compression usually makes queries faster.

**Worked example:** 1 TB of daily CSV logs converted to Parquet with Snappy might become about 150 to 250 GB (ratios of 4 to 7× are common for log-like data, depending on content). At an object-storage price of, say, 2 cents per GB-month (illustrative), storing a year of data drops from about 365 TB to about 70 TB, and engines that charge per byte scanned become several times cheaper per query.

### 5.8 Schema-on-Read vs. Schema-on-Write

| Aspect | Schema-on-write | Schema-on-read |
|---|---|---|
| When the schema is applied | Before/while storing (validated on load) | When the data is queried |
| Typical system | Relational databases, data warehouses | Data lakes, NoSQL, Hive/Athena external tables |
| Load speed | Slower (validation, transformation first) | Fast (store raw as is) |
| Query reliability | High: data is already clean and typed | Lower: bad records discovered at query time |
| Flexibility | Low: schema changes need migrations | High: different readers can apply different schemas |
| Example | `CREATE TABLE` then `INSERT`; rejects a string in an INT column | Store JSON files in S3; define an Athena table over them later |

```sql
-- Schema-on-read: an external table defined over raw JSON files already in S3 (Athena / Hive)
CREATE EXTERNAL TABLE raw_bookings (
    booking_id BIGINT,
    guest      STRUCT<name: STRING, email: STRING>,
    amount     DOUBLE,
    checkin    STRING
)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
LOCATION 's3://company-datalake/raw/bookings/';
```

---

## 6. Data Pipelines and ETL/ELT

### 6.1 What Are Data Pipelines?

A **data pipeline** is an automated series of steps that moves data from one or more sources to one or more destinations, transforming it along the way. Pipelines can run in **batch** (on a schedule) or **streaming** (continuously).

### 6.2 Pipeline Architecture and Components

```mermaid
flowchart LR
    SRC["Source(s)"] --> EX["Extract /<br/>ingest"]
    EX --> STG[("Staging /<br/>raw zone")]
    STG --> VAL["Validate<br/>and clean"]
    VAL --> TR["Transform<br/>join, aggregate,<br/>model"]
    TR --> LD["Load"]
    LD --> DST[("Destination<br/>warehouse / lake")]
    VAL -- "bad records" --> DLQ[("Quarantine /<br/>dead-letter")]
    ORC["Orchestrator<br/>schedule, retries,<br/>dependencies"] -.-> EX
    ORC -.-> TR
    MON["Monitoring, logging,<br/>alerting, lineage"] -.-> LD
```

| Component | Role |
|---|---|
| Sources | Databases, APIs, files, streams |
| Ingestion / extraction | Connectors, queries, API clients, CDC |
| Staging (landing) zone | Raw copy of extracted data, for replay and audit |
| Validation and cleaning | Schema checks, null checks, deduplication |
| Transformation | Business logic: joins, aggregations, derived fields |
| Loading | Write to target with append, overwrite or merge |
| Orchestration | Scheduling, dependencies, retries |
| Monitoring and alerting | Run status, data quality metrics, latency |
| Metadata and lineage | What data came from where, schemas, owners |

### 6.3 ETL (Extract, Transform, Load)

Data is **transformed before loading** into the target, typically on a separate processing server or engine.

```mermaid
flowchart LR
    S[("Sources")] --> E["Extract"] --> T["Transform<br/>on ETL server<br/>(Informatica, SSIS,<br/>Spark, Python)"] --> L["Load"] --> W[("Warehouse<br/>clean data only")]
```

### 6.4 ELT (Extract, Load, Transform)

Raw data is **loaded first** into a powerful target (cloud warehouse or lakehouse) and **transformed inside it** using SQL (often with dbt).

```mermaid
flowchart LR
    S[("Sources")] --> E["Extract"] --> L["Load raw"] --> W[("Cloud warehouse /<br/>lakehouse<br/>raw schema")]
    W --> T["Transform IN the warehouse<br/>SQL / dbt"] --> W2[("Modeled tables<br/>same warehouse")]
```

### 6.5 ETL vs. ELT

| Aspect | ETL | ELT |
|---|---|---|
| Where transformation happens | External engine before loading | Inside the target warehouse/lakehouse |
| Raw data kept in target | Usually no | Yes (can re-transform anytime) |
| Best suited to | On-premises warehouses with limited compute; strict cleansing or PII removal before loading | Cloud warehouses with elastic compute (Snowflake, BigQuery, Databricks) |
| Speed to load | Slower (transform first) | Fast (load raw immediately) |
| Flexibility | Changes require re-extraction | Re-run SQL transformations on stored raw data |
| Typical tools | Informatica, SSIS, Talend, custom Spark | Fivetran/Airbyte + dbt + Snowflake/BigQuery |
| Data privacy | Sensitive fields can be removed before they ever reach the warehouse | Raw sensitive data lands in the warehouse; needs masking and access control |

### 6.6 Data Extraction from APIs and Databases

**From an API (with pagination, retries and rate limits):**

```python
import time
import requests

BASE_URL = "https://api.example.com/v1/bookings"
HEADERS = {"Authorization": "Bearer <TOKEN>"}

def fetch_all_bookings(updated_since: str) -> list[dict]:
    """Fetch every page of bookings updated since a timestamp."""
    results, page = [], 1
    while True:
        resp = requests.get(BASE_URL, headers=HEADERS,
                            params={"updated_since": updated_since, "page": page, "page_size": 500},
                            timeout=30)
        if resp.status_code == 429:                      # rate limited
            wait = int(resp.headers.get("Retry-After", 10))
            time.sleep(wait)
            continue
        resp.raise_for_status()                         # raise on 4xx/5xx
        data = resp.json()
        results.extend(data["items"])
        if not data.get("next_page"):
            break
        page += 1
    return results

bookings = fetch_all_bookings("2026-12-12T02:00:00Z")
```

API extraction concerns: authentication (API keys, OAuth tokens), pagination (page number, offset, cursor), rate limits (HTTP 429), timeouts, schema changes in JSON, and incremental parameters (`updated_since`).

**From a database:**

```python
import pandas as pd
from sqlalchemy import create_engine

engine = create_engine("postgresql+psycopg2://reader:***@prod-replica:5432/bookings")
query = """
    SELECT booking_id, guest_id, listing_id, amount, status, updated_at
    FROM bookings
    WHERE updated_at > %(since)s AND updated_at <= %(until)s
"""
df = pd.read_sql(query, engine, params={"since": "2026-12-12 02:00", "until": "2026-12-13 02:00"})
df.to_parquet("s3://company-datalake/bronze/bookings/dt=2026-12-13/part.parquet")
```

> Best practice: extract from a **read replica**, not the primary production database, to avoid slowing down customer transactions.

### 6.7 Data Transformation and Loading

```python
import pandas as pd

df = pd.read_parquet("bronze_bookings.parquet")

# Transform
df["checkin"] = pd.to_datetime(df["checkin"], utc=True)              # standardize types / time zone
df["city"] = df["city"].str.strip().str.title()                      # standardize text
df["revenue"] = df["nights"] * df["price_per_night"]                 # derived column
df = df[df["status"] != "test"]                                      # filter test data
daily = (df.groupby([df["checkin"].dt.date, "city"])
           .agg(bookings=("booking_id", "count"), revenue=("revenue", "sum"))
           .reset_index())

# Load (append into a warehouse table)
daily.to_sql("daily_city_revenue", engine, if_exists="append", index=False)
```

**Load strategies**

| Strategy | Description | Use |
|---|---|---|
| Full refresh (truncate + load) | Replace the whole table each run | Small dimension tables |
| Append | Add new rows only | Immutable events/logs |
| Upsert / MERGE | Update existing rows, insert new ones by key | Tables where records change (bookings with status updates) |
| Partition overwrite | Replace only the affected partitions (e.g., one day) | Daily fact tables; naturally idempotent |
| SCD Type 2 | Insert new versions and close old ones | Dimension history (Section 9.9) |

### 6.8 Data Validation and Cleaning

```python
def validate(df):
    errors = []
    if df["booking_id"].isnull().any():
        errors.append("booking_id has nulls")
    if df["booking_id"].duplicated().any():
        errors.append("duplicate booking_id values")
    if (df["nights"] <= 0).any():
        errors.append("nights must be positive")
    if not df["currency"].isin(["USD", "PKR", "EUR"]).all():
        errors.append("unexpected currency code")
    if len(df) == 0:
        errors.append("no rows extracted (possible upstream failure)")
    return errors

problems = validate(df)
if problems:
    raise ValueError(f"Validation failed: {problems}")   # stop the pipeline before loading bad data
```

| Cleaning task | Example |
|---|---|
| Handle missing values | Fill `country` from `city` lookup; drop rows with null keys; flag unknowns |
| Remove duplicates | Keep latest record per `booking_id` |
| Fix data types | `"120.00"` → 120.00; parse dates |
| Standardize formats | `"lahore "`, `"LAHORE"` → `"Lahore"`; all timestamps in UTC |
| Validate ranges and rules | `nights > 0`; `checkout > checkin` |
| Resolve inconsistencies | Map `"M"/"Male"/"1"` to one code |
| Quarantine bad records | Write rejected rows to an errors table for review instead of silently dropping them |

### 6.9 Full vs. Incremental Extraction

| Aspect | Full extraction | Incremental extraction |
|---|---|---|
| What is read | Entire source table every run | Only new or changed rows since the last run |
| Simplicity | Very simple | Needs a watermark or CDC |
| Load on source | High | Low |
| Run time | Grows with table size | Proportional to changes |
| Detects deletes | Yes (compare snapshots) | Not with timestamp watermarks; yes with log-based CDC or soft-delete flags |
| Use | Small tables, initial load, periodic reconciliation | Large, frequently changing tables |

### 6.10 Incremental Data Loading (Watermarks)

A **high-water mark** (watermark) remembers how far the last successful run got (e.g., the maximum `updated_at` loaded).

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant M as Metadata table
    participant S as Source DB
    participant T as Target
    O->>M: read last_watermark (2026-12-12 02:00)
    O->>S: SELECT rows with updated_at after last_watermark, up to now
    S-->>O: 12,430 changed rows
    O->>T: MERGE rows by booking_id
    O->>M: set last_watermark = 2026-12-13 02:00 (only after success)
```

```sql
-- Metadata table that stores watermarks
CREATE TABLE etl_watermarks (pipeline_name VARCHAR PRIMARY KEY, last_value TIMESTAMP);

-- After a successful load:
UPDATE etl_watermarks SET last_value = '2026-12-13 02:00:00' WHERE pipeline_name = 'bookings';
```

Pitfalls: rows updated without changing `updated_at`, clock skew, long-running transactions committing older timestamps (use a small overlap window plus MERGE to be safe), and hard deletes (not visible to a timestamp query).

### 6.11 Change Data Capture (CDC)

**CDC** captures row-level changes (INSERT, UPDATE, DELETE) from a database and delivers them downstream, usually in near real time.

| Method | How it works | Pros | Cons |
|---|---|---|---|
| **Timestamp / query-based** | Poll `WHERE updated_at > watermark` | Simple, no special access | Misses hard deletes; adds query load; not real time |
| **Trigger-based** | Database triggers write changes into an audit table | Captures deletes | Slows writes; triggers to maintain |
| **Log-based** | Read the database transaction log (PostgreSQL WAL, MySQL binlog, Oracle redo, SQL Server CDC) | Captures everything including deletes; low impact; real time | Needs log access and tooling |

```mermaid
flowchart LR
    APP["Application"] --> PG[("PostgreSQL")]
    PG --> WAL["Write-ahead log<br/>(WAL)"]
    WAL --> DBZ["Debezium<br/>(Kafka Connect source)"]
    DBZ --> K["Kafka topic<br/>db.public.bookings"]
    K --> SINK["Sink: S3 / Snowflake /<br/>Elasticsearch / Flink"]
```

A Debezium change event (simplified):

```json
{
  "op": "u",
  "ts_ms": 1765593600000,
  "before": { "booking_id": 1003, "status": "pending", "amount": 190.00 },
  "after":  { "booking_id": 1003, "status": "confirmed", "amount": 190.00 },
  "source": { "db": "bookings", "table": "bookings", "lsn": 23849120 }
}
```

`op` values: `c` = create (insert), `u` = update, `d` = delete, `r` = read (initial snapshot).

### 6.12 Pipeline Failures and Retries

Common failure causes: network timeouts, API rate limits, source unavailable, schema changes, bad data, out-of-memory errors, expired credentials, and dependency (upstream) failures.

**Retry with exponential backoff and jitter:**

```python
import random
import time

def with_retries(func, max_attempts=5, base_delay=2):
    for attempt in range(1, max_attempts + 1):
        try:
            return func()
        except (ConnectionError, TimeoutError) as e:          # retry only transient errors
            if attempt == max_attempts:
                raise
            delay = base_delay * 2 ** (attempt - 1) + random.uniform(0, 1)   # 2, 4, 8, 16 s + jitter
            print(f"Attempt {attempt} failed ({e}); retrying in {delay:.1f}s")
            time.sleep(delay)
```

| Practice | Why |
|---|---|
| Retry only **transient** errors (timeouts, 429, 503) | Retrying a bad-data error just fails again |
| Exponential backoff + jitter | Avoids hammering a struggling service and synchronized retry storms |
| Maximum attempts and alerting | Do not retry forever; notify a human |
| Dead-letter queue (DLQ) | Park unprocessable messages for later inspection without blocking the pipeline |
| Checkpointing | Resume from the last successful point instead of restarting from scratch |
| Idempotent writes | Retries must not create duplicates (next section) |

### 6.13 Idempotency in Data Pipelines

An operation is **idempotent** if running it once or many times gives the **same result**. Because pipelines are retried and backfilled, idempotency is essential.

```mermaid
flowchart LR
    R1["Run for 2026-12-13<br/>(attempt 1 fails halfway)"] --> R2["Retry for 2026-12-13"]
    R2 --> OK["Target contains each<br/>booking for that day<br/>EXACTLY ONCE"]
    style OK fill:#E3F2EA,stroke:#2E8B57
```

| Non-idempotent (dangerous) | Idempotent alternative |
|---|---|
| `INSERT INTO fact_bookings SELECT ... FROM staging` (each retry appends again) | `MERGE` on `booking_id`, or delete-then-insert the same partition in one transaction |
| Append files to `dt=2026-12-13/` on every run | Overwrite the `dt=2026-12-13` partition |
| Use `CURRENT_DATE` inside the job | Pass the logical run date as a parameter (Airflow's logical date), so reruns of past dates behave the same |
| Generate random surrogate keys on each run | Deterministic keys (hash of natural key) |
| Increment a counter per message | Store events with unique IDs and count distinct |

```sql
-- Idempotent daily load: replace exactly one day's data atomically
BEGIN;
DELETE FROM fact_bookings WHERE booking_date = DATE '2026-12-13';
INSERT INTO fact_bookings
SELECT * FROM staging_bookings WHERE booking_date = DATE '2026-12-13';
COMMIT;
```

> **Exam tip:** Idempotency + retries gives **effectively-once** results even when delivery is at-least-once.

---

## 7. Batch and Stream Processing

### 7.1 Introduction to Batch Processing

**Batch processing** processes a **bounded** collection of data (a file, a day of records) in one job, usually on a schedule. It favours **throughput** over latency.

Examples: nightly payroll, daily sales reports, monthly billing, training ML models on last month's data, rebuilding a warehouse table.

### 7.2 Introduction to Stream Processing

**Stream processing** processes **unbounded** data continuously, event by event (or in tiny batches), as it arrives. It favours **low latency**.

Examples: fraud detection, live dashboards, IoT alerts, real-time recommendations, monitoring.

```mermaid
flowchart TB
    subgraph BATCH["Batch: bounded data, run then stop"]
        F[("Yesterday's file<br/>10 million rows")] --> J["Job runs at 02:00<br/>takes 20 minutes"] --> O[("Report ready<br/>at 02:20")]
    end
    subgraph STREAM["Stream: unbounded data, always running"]
        E1["event"] --> P["Stream processor<br/>(always on)"]
        E2["event"] --> P
        E3["event ..."] --> P
        P --> R["Result updated<br/>within seconds"]
    end
```

### 7.3 Batch vs. Stream Processing

| Aspect | Batch | Stream |
|---|---|---|
| Data | Bounded (finite) | Unbounded (infinite) |
| Latency | Minutes to hours | Milliseconds to seconds |
| Processing trigger | Schedule or event (file arrived) | Each event / continuous |
| Throughput | Very high | High, but per-event overhead |
| State | Usually recomputed each run | Maintained continuously (windows, counts) |
| Complexity | Lower | Higher: late data, ordering, exactly-once, state recovery |
| Error recovery | Rerun the job | Checkpoints, replay from offsets |
| Tools | Spark, Hive, dbt, warehouse SQL | Kafka Streams, Flink, Spark Structured Streaming, Beam/Dataflow |

### 7.4 Real-Time vs. Near-Real-Time Processing

| Term | Typical latency | Example |
|---|---|---|
| **Hard real-time** | Microseconds to milliseconds, guaranteed deadlines | Industrial control systems, airbags (not usually data engineering) |
| **Real-time (soft)** | Milliseconds to about 1 second | Card fraud check during payment |
| **Near-real-time** | Seconds to a few minutes | Dashboard refreshed every 30 seconds; micro-batch every minute |
| **Batch** | Hours to a day | Nightly reports |

> In business conversations "real-time" often means "near-real-time". Always ask: **what latency does the use case actually need, and what is it worth paying for?**

### 7.5 Micro-Batch Processing

**Micro-batching** collects incoming events for a short interval (e.g., 1 to 10 seconds) and processes each small batch with batch-style code. Spark Structured Streaming's default mode works this way.

```mermaid
flowchart LR
    S["Event stream"] --> B1["batch 1<br/>0-5 s"] --> P["Spark engine"]
    S --> B2["batch 2<br/>5-10 s"] --> P
    S --> B3["batch 3<br/>10-15 s"] --> P
    P --> OUT["Results every 5 s"]
```

| Micro-batch | True streaming (record-at-a-time) |
|---|---|
| Latency ≈ batch interval (seconds) | Milliseconds |
| Simple, high throughput, reuses batch APIs | Lower latency, finer control over time and state |
| Spark Structured Streaming (default trigger) | Apache Flink, Kafka Streams |

Note: Spark has also added lower-latency streaming options; Spark 4.1 introduced a Structured Streaming real-time mode for sub-second processing.

### 7.6 Event-Driven Data Processing

In an **event-driven architecture**, components react to **events** (facts that something happened: "BookingCreated", "PaymentFailed", "FileUploaded") instead of being called directly or polled.

```mermaid
flowchart LR
    BS["Booking service"] -- "BookingCreated" --> BUS["Event broker<br/>(Kafka / EventBridge /<br/>Pub/Sub)"]
    BUS --> EM["Email service<br/>send confirmation"]
    BUS --> AN["Analytics pipeline<br/>update metrics"]
    BUS --> FR["Fraud service<br/>score booking"]
    S3E["File lands in S3"] -- "ObjectCreated" --> LAM["Serverless function<br/>starts ingestion job"]
```

Benefits: loose coupling (producers do not know consumers), scalability, real-time reactions, easy to add new consumers. Challenges: eventual consistency, debugging distributed flows, event schema management.

### 7.7 Message Queues and Event Streaming

| Aspect | Message queue | Event streaming platform |
|---|---|---|
| Examples | RabbitMQ, Amazon SQS, ActiveMQ, Azure Service Bus | Apache Kafka, Amazon Kinesis, Azure Event Hubs, Google Pub/Sub, Redpanda, Apache Pulsar |
| Model | Message delivered to one consumer, then removed | Durable, ordered **log**; many consumer groups read independently |
| Retention | Until consumed/acknowledged | Time- or size-based (days, weeks, forever) |
| Replay | Not possible after acknowledgement | Yes: rewind offsets and reprocess |
| Ordering | Per queue (often best-effort) | Guaranteed within a partition |
| Typical use | Task distribution, decoupling microservices, job queues | Event pipelines, CDC, analytics, stream processing |

### 7.8 Apache Kafka Fundamentals

**Apache Kafka** (created at LinkedIn, open-sourced 2011) is a distributed, durable, high-throughput **event streaming platform** built around a partitioned, replicated **commit log**.

```mermaid
flowchart LR
    P1["Producer<br/>booking app"] --> T
    P2["Producer<br/>web clicks"] --> T
    subgraph T["Topic: user_activity (3 partitions, replication factor 3)"]
        direction TB
        PA["Partition 0: offsets 0 1 2 3 4 ..."]
        PB["Partition 1: offsets 0 1 2 3 ..."]
        PC["Partition 2: offsets 0 1 2 ..."]
    end
    subgraph CG1["Consumer group A: analytics"]
        C1["consumer 1"]
        C2["consumer 2"]
    end
    subgraph CG2["Consumer group B: fraud"]
        C3["consumer 1"]
    end
    PA --> C1
    PB --> C2
    PC --> C2
    PA --> C3
    PB --> C3
    PC --> C3
```

| Concept | Meaning |
|---|---|
| **Event / record** | Key, value, timestamp, headers |
| **Topic** | Named stream of events (like a table name or folder) |
| **Partition** | Ordered, append-only log; unit of parallelism; order is guaranteed only within a partition |
| **Offset** | Position of a record within a partition |
| **Broker** | Kafka server storing partitions; a **cluster** has several brokers |
| **Replication** | Each partition has a leader and follower replicas on different brokers (replication factor, e.g., 3) |
| **Producer** | Writes records; the **key** decides the partition (same key → same partition → per-key ordering) |
| **Consumer** | Reads records and tracks its offsets |
| **Consumer group** | Consumers sharing work; each partition is read by exactly one consumer in the group; different groups read independently |
| **Retention** | How long data is kept (e.g., 7 days) or **log compaction** (keep the latest value per key) |
| **KRaft** | Kafka's built-in Raft-based metadata quorum; since Kafka 4.0 Kafka runs without ZooKeeper |
| **Kafka Connect** | Framework of source/sink connectors (Debezium, S3 sink, JDBC) |
| **Kafka Streams / ksqlDB** | Libraries for stream processing on Kafka |
| **Schema Registry** | Stores Avro/Protobuf/JSON schemas and enforces compatibility (Confluent and others) |

**Delivery semantics**

| Semantics | Meaning | How |
|---|---|---|
| At-most-once | Messages may be lost, never duplicated | Commit offsets before processing |
| At-least-once | Never lost, may be duplicated (most common) | Commit offsets after processing; idempotent consumers |
| Exactly-once | Each message affects results once | Idempotent producer + transactions (Kafka EOS), or idempotent sinks |

**Python producer and consumer** (using the `confluent-kafka` library):

```python
# producer.py
import json
from confluent_kafka import Producer

producer = Producer({"bootstrap.servers": "localhost:9092", "enable.idempotence": True})
event = {"user_id": 42, "event": "view_listing", "listing_id": 7, "ts": "2026-12-13T10:15:00Z"}
producer.produce("user_activity", key=str(event["user_id"]), value=json.dumps(event))
producer.flush()
```

```python
# consumer.py
import json
from confluent_kafka import Consumer

consumer = Consumer({"bootstrap.servers": "localhost:9092",
                     "group.id": "analytics",
                     "auto.offset.reset": "earliest",
                     "enable.auto.commit": False})
consumer.subscribe(["user_activity"])
while True:
    msg = consumer.poll(1.0)
    if msg is None or msg.error():
        continue
    event = json.loads(msg.value())
    print(event["event"], event["listing_id"])
    consumer.commit(msg)          # commit AFTER processing -> at-least-once
```

**Worked sizing example:** 50,000 events/s at 1 KB each = 50 MB/s. With 7 days retention and replication factor 3: 50 MB/s × 86,400 s × 7 × 3 ≈ 90.7 TB of broker storage (50 × 86,400 = 4,320,000 MB = 4.32 TB per day; × 7 = 30.24 TB; × 3 = 90.72 TB). If one consumer handles 10,000 events/s, you need at least 5 consumers, so the topic needs **at least 5 partitions** (more for headroom).

### 7.9 Apache Spark Fundamentals

**Apache Spark** (UC Berkeley AMPLab, 2009; Apache top-level project 2014) is a unified, distributed engine for large-scale data processing: batch, SQL, streaming, machine learning and graph processing. It keeps intermediate data **in memory** where possible, making it much faster than Hadoop MapReduce for iterative work.

```mermaid
flowchart TB
    D["Driver program<br/>SparkSession, builds DAG,<br/>schedules tasks"] --> CM["Cluster manager<br/>YARN / Kubernetes /<br/>Standalone"]
    CM --> E1["Executor 1<br/>tasks + cache"]
    CM --> E2["Executor 2<br/>tasks + cache"]
    CM --> E3["Executor 3<br/>tasks + cache"]
    D -. "tasks" .-> E1
    D -. "tasks" .-> E2
    D -. "tasks" .-> E3
```

| Concept | Meaning |
|---|---|
| **Driver** | Runs your `main` program; creates the plan; coordinates executors |
| **Executor** | JVM process on a worker node that runs tasks and caches data |
| **RDD** | Resilient Distributed Dataset: low-level immutable distributed collection with lineage for fault tolerance |
| **DataFrame / Dataset** | Distributed table with a schema; optimized by the **Catalyst** optimizer and **Tungsten** execution engine |
| **Partition** | Chunk of data processed by one task |
| **Transformation** | Lazy operation that defines a new DataFrame (`select`, `filter`, `join`, `groupBy`) |
| **Action** | Triggers execution (`count`, `collect`, `show`, `write`) |
| **Lazy evaluation** | Spark builds a plan (DAG) and only executes when an action is called, allowing optimization |
| **Narrow vs. wide transformation** | Narrow: each output partition depends on one input partition (`filter`, `map`); wide: requires a **shuffle** across the network (`groupBy`, `join`, `distinct`) |
| **Job → stages → tasks** | An action creates a job; shuffles split it into stages; each stage has one task per partition |
| **Spark SQL** | Run SQL on DataFrames and tables |
| **Structured Streaming** | Streaming with the same DataFrame API |
| **MLlib** | Distributed machine learning library |

```python
# PySpark batch example: daily revenue per city from Parquet in a data lake
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder.appName("daily_revenue").getOrCreate()

bookings = spark.read.parquet("s3://company-datalake/silver/bookings/")      # transformation (lazy)
listings = spark.read.parquet("s3://company-datalake/silver/listings/")

daily = (bookings
         .filter(F.col("status") == "confirmed")                               # narrow
         .join(listings, "listing_id")                                         # wide (shuffle)
         .groupBy(F.to_date("checkin").alias("day"), "city")                   # wide (shuffle)
         .agg(F.count("*").alias("bookings"),
              F.sum("amount").alias("revenue")))

daily.write.mode("overwrite").partitionBy("day").parquet("s3://company-datalake/gold/daily_revenue/")  # action
```

```python
# Structured Streaming: count views per listing in 1-minute windows from Kafka
events = (spark.readStream.format("kafka")
          .option("kafka.bootstrap.servers", "broker:9092")
          .option("subscribe", "user_activity").load()
          .selectExpr("CAST(value AS STRING) AS json")
          .select(F.from_json("json", "user_id INT, event STRING, listing_id INT, ts TIMESTAMP").alias("e"))
          .select("e.*"))

views = (events.filter("event = 'view_listing'")
         .withWatermark("ts", "5 minutes")                                     # tolerate 5 min late data
         .groupBy(F.window("ts", "1 minute"), "listing_id")
         .count())

query = (views.writeStream.outputMode("update").format("console")
         .option("checkpointLocation", "s3://company-datalake/checkpoints/views/").start())
```

Recent versions: Spark 4.0 was released in May 2025 (Spark Connect improvements, ANSI SQL mode by default, Python enhancements); later 4.x releases added features such as Spark Declarative Pipelines and real-time mode for Structured Streaming.

### 7.10 Apache Flink Overview

**Apache Flink** is a distributed engine for **stateful computations over unbounded and bounded data streams**. It processes events one at a time with very low latency and treats batch as a special case of streaming.

| Feature | Meaning |
|---|---|
| True streaming | Record-at-a-time processing (milliseconds) |
| **Event time vs. processing time** | Event time = when the event happened (in the data); processing time = when the system sees it |
| **Watermarks** | Markers that tell the system "events older than time T have probably all arrived", so windows can close while tolerating some lateness |
| **Windows** | Tumbling (fixed, non-overlapping), sliding (overlapping), session (gap-based), global |
| **State** | Keyed state (e.g., running totals per user) stored in memory or RocksDB |
| **Checkpoints and savepoints** | Periodic consistent snapshots of state (Chandy-Lamport style) for fault tolerance and upgrades |
| **Exactly-once state consistency** | With checkpoints and transactional sinks |
| APIs | DataStream API (Java/Python), Table API, Flink SQL |

```mermaid
flowchart LR
    subgraph TW["Tumbling windows (1 min)"]
        T1["10:00-10:01"] --> T2["10:01-10:02"] --> T3["10:02-10:03"]
    end
    subgraph SW["Sliding windows (size 2 min, slide 1 min)"]
        S1["10:00-10:02"]
        S2["10:01-10:03"]
        S3["10:02-10:04"]
    end
    subgraph SE["Session windows (gap 30 min)"]
        X1["user activity burst"] -. "30 min inactivity closes session" .-> X2["next session"]
    end
```

```sql
-- Flink SQL: count bookings per city in 5-minute tumbling windows (event time)
SELECT city,
       TUMBLE_START(booking_time, INTERVAL '5' MINUTE) AS window_start,
       COUNT(*) AS bookings
FROM   bookings_stream
GROUP BY city, TUMBLE(booking_time, INTERVAL '5' MINUTE);
```

### 7.11 Practical Use Cases of Each Technology

| Technology | Category | Best at | Example use cases |
|---|---|---|---|
| **Apache Kafka** | Event streaming / storage of streams | Durable, high-throughput event transport; decoupling; replay | Clickstream collection, CDC pipelines, microservice events, log aggregation |
| **Apache Spark** | Distributed processing (batch + micro-batch streaming) | Large batch ETL, SQL analytics, ML on big data | Nightly lake transformations, feature engineering, joining TB-scale tables |
| **Apache Flink** | Stateful stream processing | Low-latency, event-time, exactly-once streaming | Fraud detection, real-time alerts, IoT anomaly detection, live leaderboards |

> They are complementary: **Kafka moves the events, Flink (or Spark Streaming) processes them in real time, and Spark processes historical data in batch.**

---

## 8. Data Orchestration and Workflow Management

### 8.1 What Is Workflow Orchestration?

**Workflow orchestration** is the automated coordination of tasks in a data pipeline: deciding **what runs, in which order, when, on which resources, and what happens when something fails**. An orchestrator is the "conductor"; it usually does not process the data itself but triggers the systems that do.

### 8.2 Why Do Data Pipelines Need Orchestration?

Without an orchestrator, teams rely on cron jobs and scripts, which leads to:

- No dependency management (the report runs before the data load finished).
- Silent failures (no alerts, no visibility).
- Manual reruns and backfills.
- No central history of runs, durations and logs.

An orchestrator provides: dependency management, scheduling, retries, alerting, logging, backfills, parameterized runs, visibility (UI), and integration with many systems.

### 8.3 DAG (Directed Acyclic Graph)

A pipeline is modeled as a **DAG**: tasks are **nodes**, dependencies are **directed edges**, and there are **no cycles** (a task cannot depend on itself, directly or indirectly), so there is always a valid execution order.

```mermaid
flowchart LR
    A["extract_bookings"] --> C["validate"]
    B["extract_listings"] --> C
    C --> D["transform<br/>(dbt run)"]
    D --> E["test<br/>(dbt test)"]
    E --> F["refresh_dashboard"]
    E --> G["export_to_crm"]
```

- `extract_bookings` and `extract_listings` can run **in parallel**.
- `validate` waits for both (fan-in).
- After tests, two tasks run in parallel (fan-out).
- A cycle such as `transform → validate → transform` is not allowed.

### 8.4 Tasks, Dependencies and Scheduling

| Concept | Meaning | Example |
|---|---|---|
| **Task** | A unit of work | Run a SQL query, call an API, start a Spark job |
| **Dependency** | Task B starts only after task A succeeds (or by another trigger rule) | `extract >> transform` |
| **Schedule** | When the workflow runs | Cron `0 2 * * *` (every day at 02:00), `@hourly`, event/data-driven triggers |
| **Run / DAG run** | One execution of the workflow for a logical date/interval | Run for 2026-12-13 |
| **Backfill** | Running the workflow for past dates | Reprocess all of November after fixing a bug |
| **Trigger rules** | Conditions for starting a task | all_success (default), one_failed, all_done |

**Cron syntax:** `minute hour day-of-month month day-of-week`

| Cron | Meaning |
|---|---|
| `0 2 * * *` | Every day at 02:00 |
| `*/15 * * * *` | Every 15 minutes |
| `0 6 * * 1` | Every Monday at 06:00 |
| `0 0 1 * *` | First day of every month at midnight |

### 8.5 Pipeline Monitoring and Failure Handling

| Mechanism | Description |
|---|---|
| Task status tracking | queued, running, success, failed, up_for_retry, skipped |
| Logs | Per-task logs stored centrally |
| Retries | Automatic retry with delay for transient failures |
| Timeouts | Kill tasks that run too long |
| SLAs / deadlines | Alert if data is not ready by a time (e.g., 07:00) |
| Alerts | Email, Slack, Microsoft Teams, PagerDuty on failure |
| Sensors | Wait for a condition (file arrives, partition exists, upstream DAG finished) |
| Data-aware scheduling | Run a DAG when an upstream dataset/asset is updated |

### 8.6 Retries and Notifications

```python
default_args = {
    "retries": 3,                                   # retry 3 times
    "retry_delay": timedelta(minutes=5),
    "retry_exponential_backoff": True,              # 5, 10, 20 minutes
    "execution_timeout": timedelta(hours=1),
    "email": ["data-team@example.com"],
    "email_on_failure": True,
}

def notify_slack(context):
    task = context["task_instance"]
    send_slack_message(f"Task {task.task_id} failed in DAG {task.dag_id}: {task.log_url}")
# attach with on_failure_callback=notify_slack
```

### 8.7 Apache Airflow Fundamentals

**Apache Airflow** was created at **Airbnb in 2014**, open-sourced in 2015 and became an Apache top-level project. Workflows are defined **as Python code** ("configuration as code"). **Airflow 3.0** (April 2025) was the largest release since 2.0, adding DAG versioning, a new React-based UI, a service-oriented architecture with remote task execution (Task SDK), and asset-aware / event-driven scheduling.

```mermaid
flowchart TB
    DEV["DAG files<br/>(Python, in Git)"] --> DP["DAG processor<br/>parses DAG files"]
    DP --> MDB[("Metadata database<br/>PostgreSQL / MySQL")]
    SCH["Scheduler<br/>decides what runs"] <--> MDB
    SCH --> EX["Executor<br/>Local / Celery /<br/>Kubernetes"]
    EX --> W1["Worker"]
    EX --> W2["Worker"]
    API["API server + web UI"] <--> MDB
    W1 <--> API
    W2 <--> API
    U["Users"] --> API
```

| Component | Role |
|---|---|
| **DAG files** | Python files defining DAGs and tasks |
| **Scheduler** | Monitors DAGs and triggers task instances when their dependencies and schedule are met |
| **DAG processor** | Parses DAG files into the metadata database |
| **Executor** | Decides how/where tasks run: LocalExecutor, CeleryExecutor (worker pool), KubernetesExecutor (pod per task) |
| **Workers** | Run the task code |
| **Metadata database** | Stores DAG runs, task states, variables, connections |
| **Web UI / API server** | Visualize DAGs, logs, trigger runs; in Airflow 3 tasks talk to the API server instead of the database directly |

### 8.8 DAGs and Operators in Airflow

| Term | Meaning | Examples |
|---|---|---|
| **Operator** | Template for a type of task | `BashOperator`, `PythonOperator`, `SQLExecuteQueryOperator`, `SparkSubmitOperator`, `KubernetesPodOperator`, cloud operators (S3, BigQuery, Glue, Snowflake) |
| **Sensor** | Operator that waits for a condition | `S3KeySensor`, `ExternalTaskSensor`, `FileSensor` |
| **Hook** | Reusable connection interface to external systems | `S3Hook`, `PostgresHook` |
| **Connection** | Stored credentials/endpoints | `postgres_default`, `aws_default` |
| **XCom** | Small messages passed between tasks | Return value of a task |
| **TaskFlow API** | `@dag` and `@task` decorators to write DAGs as Python functions | See below |
| **Asset (dataset)** | A logical piece of data; DAGs can be scheduled when assets update | `Asset("s3://lake/silver/bookings")` |

```python
# dags/daily_bookings.py  (TaskFlow style; imports shown for Airflow 3 with the Task SDK)
from datetime import datetime, timedelta
from airflow.sdk import dag, task
from airflow.providers.standard.operators.bash import BashOperator

@dag(
    schedule="0 2 * * *",                     # daily at 02:00 UTC
    start_date=datetime(2026, 1, 1),
    catchup=False,
    default_args={"retries": 3, "retry_delay": timedelta(minutes=5)},
    tags=["bookings"],
)
def daily_bookings():

    @task
    def extract(ds=None) -> str:              # ds = logical date, e.g. "2026-12-13"
        path = f"s3://company-datalake/bronze/bookings/dt={ds}/"
        # ... call API / DB and write files to path ...
        return path

    @task
    def validate(path: str) -> str:
        # ... row counts, null checks; raise an exception to fail the task ...
        return path

    transform = BashOperator(task_id="dbt_run", bash_command="cd /dbt && dbt run --select bookings+")
    test = BashOperator(task_id="dbt_test", bash_command="cd /dbt && dbt test --select bookings+")

    validate(extract()) >> transform >> test

daily_bookings()
```

> In Airflow 2.x the same code imports `from airflow.decorators import dag, task` and `from airflow.operators.bash import BashOperator`. Concepts are the same.

**Logical date:** each DAG run represents a data interval. A daily run with logical date 2026-12-13 typically processes data for that day; using `ds` instead of "today" makes reruns and backfills idempotent.

### 8.9 Introduction to Prefect and Dagster

| Aspect | Apache Airflow | Prefect | Dagster |
|---|---|---|---|
| Philosophy | Task-centric DAGs defined in Python | Pythonic flows: turn functions into flows/tasks with decorators; dynamic workflows | **Asset-centric**: define the data assets you want; Dagster derives dependencies |
| Defining work | `@dag`, `@task`, operators | `@flow`, `@task` | `@asset`, ops, jobs |
| Strengths | Mature, huge ecosystem of providers, widely adopted | Simple local development, dynamic branching, hybrid cloud execution | Lineage, data-aware orchestration, type checks, testing, strong dbt integration |
| Hosted options | Astronomer, Amazon MWAA, Google Cloud Composer, Azure | Prefect Cloud | Dagster+ (Dagster Cloud) |

```python
# Prefect
from prefect import flow, task

@task(retries=3, retry_delay_seconds=10)
def extract():
    return [1, 2, 3]

@task
def load(rows):
    print(f"loaded {len(rows)} rows")

@flow(log_prints=True)
def etl():
    load(extract())

if __name__ == "__main__":
    etl()
```

```python
# Dagster: assets declare what data exists; dependencies come from function arguments
import pandas as pd
from dagster import asset

@asset
def raw_bookings() -> pd.DataFrame:
    return pd.read_csv("bookings.csv")

@asset
def daily_revenue(raw_bookings: pd.DataFrame) -> pd.DataFrame:   # depends on raw_bookings
    return raw_bookings.groupby("checkin")["amount"].sum().reset_index()
```

### 8.10 Orchestration vs. Data Processing

| Orchestration | Data processing |
|---|---|
| Decides **when** and **in what order** work runs | Does the **actual computation** on data |
| Handles retries, dependencies, alerts, scheduling | Handles joins, aggregations, transformations at scale |
| Airflow, Prefect, Dagster, Azure Data Factory, AWS Step Functions | Spark, Flink, dbt (SQL in the warehouse), pandas, BigQuery |
| Light-weight workers | Heavy compute clusters |

> **Anti-pattern:** processing gigabytes of data inside an Airflow worker with pandas. Better: Airflow **triggers** a Spark job, a dbt run or a warehouse query, and waits for it to finish.

---

## 9. Data Transformation and Data Modeling

### 9.1 Data Cleaning and Transformation

Common transformations:

| Transformation | Example (SQL) |
|---|---|
| Type casting | `CAST(amount AS DECIMAL(10,2))` |
| Standardization | `INITCAP(TRIM(city))`; convert timestamps to UTC |
| Handling nulls | `COALESCE(country, 'Unknown')` |
| Filtering | `WHERE status <> 'test'` |
| Derivation | `nights * price_per_night AS revenue` |
| Splitting / parsing | Extract domain from email: `SPLIT_PART(email, '@', 2)` |
| Joining / enrichment | Join bookings with listings and exchange rates |
| Flattening nested data | Explode a JSON array of amenities into rows |
| Pivoting | Turn rows into columns for reporting |

```sql
-- Cleaning a raw bookings table into a silver table
CREATE TABLE silver_bookings AS
SELECT
    CAST(booking_id AS BIGINT)                         AS booking_id,
    INITCAP(TRIM(city))                                AS city,
    CAST(checkin AS DATE)                              AS checkin_date,
    CAST(nights AS INT)                                AS nights,
    CAST(price_per_night AS DECIMAL(10,2))             AS price_per_night,
    CAST(nights AS INT) * CAST(price_per_night AS DECIMAL(10,2)) AS revenue,
    COALESCE(NULLIF(TRIM(coupon_code), ''), 'NONE')    AS coupon_code,
    LOWER(status)                                      AS status
FROM raw_bookings
WHERE booking_id IS NOT NULL
  AND LOWER(status) <> 'test';
```

### 9.2 Data Aggregation

Aggregation summarizes detailed data: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `COUNT(DISTINCT ...)`, percentiles, with `GROUP BY`, `ROLLUP`, `CUBE` and window functions.

```sql
-- Monthly KPIs per city, with a running total using a window function
SELECT city,
       DATE_TRUNC('month', checkin_date)             AS month,
       COUNT(*)                                      AS bookings,
       SUM(revenue)                                  AS revenue,
       ROUND(AVG(nights), 2)                         AS avg_nights,
       SUM(SUM(revenue)) OVER (PARTITION BY city
                               ORDER BY DATE_TRUNC('month', checkin_date)) AS running_revenue
FROM silver_bookings
GROUP BY city, DATE_TRUNC('month', checkin_date);
```

**Worked example:**

| booking_id | city | nights | revenue |
|---|---|---|---|
| 1 | Lahore | 3 | 360 |
| 2 | Lahore | 2 | 190 |
| 3 | Islamabad | 2 | 191 |

Aggregated by city: Lahore → 2 bookings, revenue 550, average nights 2.5; Islamabad → 1 booking, revenue 191, average nights 2.

### 9.3 Data Deduplication

Duplicates come from retries, at-least-once delivery, multiple sources and user double-clicks.

```sql
-- Keep only the latest version of each booking (classic ROW_NUMBER pattern)
WITH ranked AS (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY booking_id
                              ORDER BY updated_at DESC, ingested_at DESC) AS rn
    FROM bronze_bookings
)
SELECT * FROM ranked WHERE rn = 1;
```

```python
# pandas equivalent
latest = (df.sort_values(["booking_id", "updated_at"])
            .drop_duplicates(subset="booking_id", keep="last"))

# PySpark streaming deduplication within a watermark
deduped = events.withWatermark("ts", "10 minutes").dropDuplicates(["event_id", "ts"])
```

| Duplicate type | Detection |
|---|---|
| Exact duplicates | All columns equal → `SELECT DISTINCT` |
| Key duplicates (versions) | Same business key, different timestamps → keep latest |
| Fuzzy duplicates | "Ali Khan" vs "Ali  Khan" vs "A. Khan" → normalization, similarity matching |

### 9.4 Data Normalization vs. Denormalization

| Aspect | Normalization | Denormalization |
|---|---|---|
| Goal | Remove redundancy, protect integrity | Speed up reads, simplify queries |
| Structure | Many narrow tables linked by keys (3NF) | Fewer wide tables with repeated attributes |
| Writes | Fast and consistent (update in one place) | Slower; redundant copies must be updated |
| Reads | Need joins | Fewer joins → faster analytics |
| Used in | OLTP systems | Data warehouses, star schemas, "one big table" for BI |

**Example:**

Normalized (OLTP):
- `bookings(booking_id, guest_id, listing_id, amount)`
- `guests(guest_id, name, country)`
- `listings(listing_id, host_id, city)`

Denormalized (analytics):
- `bookings_wide(booking_id, amount, guest_name, guest_country, listing_city, host_name)`

### 9.5 Data Modeling Fundamentals

**Data modeling** is designing how data is structured, related and stored.

| Level | Purpose | Audience | Example |
|---|---|---|---|
| **Conceptual** | Business entities and relationships, no technical detail | Business stakeholders | Guest books Listing; Host owns Listing |
| **Logical** | Attributes, keys, relationships, normalization; technology-independent | Data architects | Booking(booking_id PK, guest_id FK, listing_id FK, checkin, nights) |
| **Physical** | Actual tables, data types, partitions, indexes for a specific database | Engineers, DBAs | `fact_bookings` partitioned by `booking_date`, clustered by `city` in BigQuery |

**Dimensional modeling** (Ralph Kimball) is the standard for analytics. Process: (1) choose the business process (bookings), (2) declare the **grain** (one row per booking), (3) identify the **dimensions** (date, guest, listing, host), (4) identify the **facts** (amount, nights).

### 9.6 Fact and Dimension Tables

| | Fact table | Dimension table |
|---|---|---|
| Contains | Measurements / metrics of a business process | Descriptive context ("who, what, where, when") |
| Examples of columns | amount, nights, quantity, fees + foreign keys | city, guest country, listing type, month name |
| Size | Very large (millions to billions of rows), narrow | Smaller, wide |
| Changes | Mostly append | Slowly changing |
| Keys | Foreign keys to dimensions (+ degenerate keys like booking_id) | Surrogate primary key (e.g., `listing_key`) + natural key |

| Fact type | Meaning | Example |
|---|---|---|
| Transaction fact | One row per event | One row per booking |
| Periodic snapshot | State at regular intervals | Occupancy per listing per day |
| Accumulating snapshot | Lifecycle of a process with milestone dates | Booking requested → confirmed → checked in → reviewed |
| Factless fact | Records events with no numeric measures | Listing viewed by guest |

| Measure type | Meaning | Example |
|---|---|---|
| Additive | Can be summed across all dimensions | Revenue, nights |
| Semi-additive | Sum across some dimensions, not time | Account balance, available listings |
| Non-additive | Cannot be summed | Average price, occupancy rate (compute from additive parts) |

### 9.7 Star Schema

A **star schema** has one central fact table joined directly to denormalized dimension tables.

```mermaid
erDiagram
    FACT_BOOKINGS }o--|| DIM_DATE : "checkin_date_key"
    FACT_BOOKINGS }o--|| DIM_GUEST : "guest_key"
    FACT_BOOKINGS }o--|| DIM_LISTING : "listing_key"
    FACT_BOOKINGS }o--|| DIM_HOST : "host_key"
    FACT_BOOKINGS {
        bigint booking_id "degenerate dimension"
        int checkin_date_key FK
        int guest_key FK
        int listing_key FK
        int host_key FK
        int nights
        decimal amount
        decimal service_fee
    }
    DIM_DATE {
        int date_key PK
        date full_date
        int year
        int month
        string month_name
        string day_of_week
        boolean is_weekend
    }
    DIM_GUEST {
        int guest_key PK
        bigint guest_id
        string name
        string country
        string age_group
    }
    DIM_LISTING {
        int listing_key PK
        bigint listing_id
        string city
        string property_type
        int bedrooms
    }
    DIM_HOST {
        int host_key PK
        bigint host_id
        string host_name
        boolean is_superhost
    }
```

```sql
-- Typical star-schema query: weekend revenue by city and property type in 2026
SELECT l.city, l.property_type, SUM(f.amount) AS revenue, SUM(f.nights) AS nights
FROM   fact_bookings f
JOIN   dim_date    d ON d.date_key    = f.checkin_date_key
JOIN   dim_listing l ON l.listing_key = f.listing_key
WHERE  d.year = 2026 AND d.is_weekend
GROUP BY l.city, l.property_type
ORDER BY revenue DESC;
```

### 9.8 Snowflake Schema

A **snowflake schema** normalizes dimensions into sub-dimensions (e.g., listing → city → country).

```mermaid
erDiagram
    FACT_BOOKINGS }o--|| DIM_LISTING : "listing_key"
    DIM_LISTING }o--|| DIM_CITY : "city_key"
    DIM_CITY }o--|| DIM_COUNTRY : "country_key"
    FACT_BOOKINGS }o--|| DIM_DATE : "date_key"
    FACT_BOOKINGS {
        int listing_key FK
        int date_key FK
        decimal amount
    }
    DIM_LISTING {
        int listing_key PK
        int city_key FK
        string property_type
    }
    DIM_CITY {
        int city_key PK
        int country_key FK
        string city_name
    }
    DIM_COUNTRY {
        int country_key PK
        string country_name
        string region
    }
    DIM_DATE {
        int date_key PK
        date full_date
    }
```

| | Star schema | Snowflake schema |
|---|---|---|
| Dimensions | Denormalized (one table each) | Normalized into multiple tables |
| Joins per query | Fewer | More |
| Query performance | Usually faster | Usually slower |
| Storage / redundancy | More redundancy | Less redundancy |
| Ease of use for BI | Simpler | More complex |
| Recommended | Most analytics use cases (Kimball) | Very large or deeply hierarchical dimensions |

### 9.9 Slowly Changing Dimensions (SCD) Overview

Dimension attributes change over time (a host becomes a superhost, a guest moves country). **SCD** techniques decide how to handle history.

| Type | Strategy | History kept | Example |
|---|---|---|---|
| **Type 0** | Retain original; never change | Original only | Date of birth, original signup channel |
| **Type 1** | Overwrite the old value | None | Fix a misspelt name |
| **Type 2** | Add a new row with a new surrogate key and validity dates / current flag | Full history | Host's superhost status over time |
| **Type 3** | Add a column for the previous value | One previous value | `current_city`, `previous_city` |
| **Type 4** | Keep current values in the dimension and history in a separate history table | Full (separate table) | Rapidly changing attributes |
| **Type 6** | Combination of 1 + 2 + 3 | Full + current value on every row | Advanced reporting |

**SCD Type 2 example:** host 501 became a superhost on 2026-06-01.

| host_key | host_id | host_name | is_superhost | valid_from | valid_to | is_current |
|---|---|---|---|---|---|---|
| 11 | 501 | Ayesha | FALSE | 2024-03-10 | 2026-05-31 | FALSE |
| 87 | 501 | Ayesha | TRUE | 2026-06-01 | 9999-12-31 | TRUE |

Bookings made in April 2026 point to `host_key = 11`, so reports correctly show they were made with a non-superhost.

```sql
-- SCD Type 2 with MERGE (simplified two-step pattern)
-- 1) close the current row when a tracked attribute changed
UPDATE dim_host d
SET    valid_to = CURRENT_DATE - 1, is_current = FALSE
FROM   staging_hosts s
WHERE  d.host_id = s.host_id AND d.is_current
  AND  d.is_superhost <> s.is_superhost;

-- 2) insert new current rows for new or changed hosts
INSERT INTO dim_host (host_id, host_name, is_superhost, valid_from, valid_to, is_current)
SELECT s.host_id, s.host_name, s.is_superhost, CURRENT_DATE, DATE '9999-12-31', TRUE
FROM   staging_hosts s
LEFT JOIN dim_host d ON d.host_id = s.host_id AND d.is_current
WHERE  d.host_id IS NULL;
```

### 9.10 Introduction to dbt (Data Build Tool)

**dbt** (created by Fishtown Analytics, now dbt Labs, 2016) is the standard tool for the **T in ELT**. You write **SELECT statements** as models; dbt compiles them, works out the dependency order, and creates tables or views in the warehouse. It brings software engineering practices to SQL: version control, modularity, testing, documentation and lineage.

```mermaid
flowchart LR
    SRC1[("source: raw.bookings")] --> STG1["stg_bookings"]
    SRC2[("source: raw.listings")] --> STG2["stg_listings"]
    STG1 --> INT["int_bookings_enriched"]
    STG2 --> INT
    INT --> F["fct_bookings"]
    STG2 --> D["dim_listing"]
    F --> M["mart_daily_revenue"]
    D --> M
```

**Project structure**
```
my_dbt_project/
├── dbt_project.yml
├── models/
│   ├── staging/
│   │   ├── sources.yml
│   │   ├── stg_bookings.sql
│   │   └── schema.yml          # tests and docs
│   └── marts/
│       ├── fct_bookings.sql
│       └── mart_daily_revenue.sql
├── snapshots/                  # SCD Type 2 snapshots
├── seeds/                      # small CSV reference data
├── macros/                     # reusable Jinja SQL
└── tests/                      # custom data tests
```

```sql
-- models/staging/stg_bookings.sql
with source as (
    select * from {{ source('raw', 'bookings') }}
)
select
    booking_id,
    guest_id,
    listing_id,
    cast(checkin as date)            as checkin_date,
    nights,
    nights * price_per_night         as revenue,
    lower(status)                    as status
from source
where status <> 'test'
```

```sql
-- models/marts/fct_bookings.sql
{{ config(materialized='incremental', unique_key='booking_id') }}

select b.booking_id, b.checkin_date, l.city, b.nights, b.revenue
from {{ ref('stg_bookings') }} b
join {{ ref('stg_listings') }} l on l.listing_id = b.listing_id
where b.status = 'confirmed'
{% if is_incremental() %}
  and b.checkin_date >= (select max(checkin_date) - 3 from {{ this }})   -- reprocess last 3 days
{% endif %}
```

```yaml
# models/staging/schema.yml
version: 2
models:
  - name: stg_bookings
    description: "Cleaned bookings, one row per booking"
    columns:
      - name: booking_id
        tests: [unique, not_null]
      - name: status
        tests:
          - accepted_values:
              values: ['pending', 'confirmed', 'cancelled']
      - name: listing_id
        tests:
          - relationships:
              to: ref('stg_listings')
              field: listing_id
```

| dbt concept | Meaning |
|---|---|
| **Model** | A `.sql` file containing one SELECT; becomes a table/view |
| `ref()` | Reference another model; builds the dependency DAG automatically |
| `source()` | Reference raw tables loaded by ingestion tools |
| **Materializations** | `view`, `table`, `incremental`, `ephemeral` (CTE), materialized views |
| **Tests** | Generic (`unique`, `not_null`, `accepted_values`, `relationships`) and custom SQL tests |
| **Snapshots** | Implement SCD Type 2 automatically |
| **Seeds** | Load small CSV files (country codes) |
| **Macros / Jinja** | Reusable templated SQL |
| **Docs** | `dbt docs generate` builds a website with lineage graphs |
| Commands | `dbt run`, `dbt test`, `dbt build` (run + test), `dbt seed`, `dbt snapshot`, `dbt docs serve` |

### 9.11 Analytical Data Models

| Model | Description | When to use |
|---|---|---|
| **Star schema (Kimball)** | Facts + denormalized dimensions | Most BI and reporting |
| **Snowflake schema** | Normalized dimensions | Large hierarchical dimensions |
| **One Big Table (OBT)** | Fully denormalized wide table | Simple dashboards; columnar warehouses handle wide tables well |
| **Data Vault 2.0** (Dan Linstedt) | Hubs (business keys), Links (relationships), Satellites (descriptive history) | Enterprise integration layer with full auditability and many changing sources |
| **Inmon 3NF enterprise warehouse** | Normalized central warehouse feeding data marts | Large enterprises wanting one integrated model first |
| **Medallion layers** | Bronze → silver → gold | Lakehouse organization (complements the models above) |
| **Semantic / metrics layer** | Central definitions of metrics (e.g., "revenue", "active guest") used by all BI tools | Consistent KPIs across teams (dbt Semantic Layer, LookML, Power BI semantic models) |

---

## 10. Data Engineering Tools and Ecosystem

> The goal is to understand **what each tool is for and how it basically works**, not to master all of them.

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        PG[("PostgreSQL /<br/>MySQL")]
        API["APIs"]
        IOT["IoT"]
    end
    subgraph ING["Ingest / stream"]
        K["Apache Kafka"]
    end
    subgraph STO["Store"]
        S3[("Amazon S3 /<br/>Azure Blob")]
        WH[("Snowflake / BigQuery /<br/>Redshift")]
    end
    subgraph PRO["Process / transform"]
        SP["Apache Spark"]
        FL["Apache Flink"]
        DBT["dbt"]
    end
    subgraph VIS["Visualize"]
        BI["Power BI / Tableau"]
    end
    ORC["Airflow / Prefect<br/>(orchestration)"]
    PY["Python + SQL<br/>(everywhere)"]
    DOCK["Docker<br/>(packaging)"]
    CL["AWS / Azure / GCP<br/>(infrastructure)"]
    SRC --> K --> FL
    SRC --> S3
    K --> S3 --> SP --> WH
    WH --> DBT --> WH
    WH --> BI
    ORC -.-> SP
    ORC -.-> DBT
```

### 10.1 Tool-by-Tool Summary

| Category | Technology | What it is | How it works (basic idea) | Typical use |
|---|---|---|---|---|
| Programming | **Python** | General-purpose language with a huge data ecosystem | Libraries: pandas, PyArrow, requests, SQLAlchemy, PySpark, boto3 | Extraction scripts, transformations, Airflow DAGs, data quality checks |
| Programming | **SQL** | Declarative language for relational data | You describe the result; the engine plans and executes the query | Transformations, analytics, dbt models, warehouse queries |
| Databases | **PostgreSQL** | Open-source object-relational database | Row-store, MVCC concurrency, rich SQL, extensions (PostGIS, TimescaleDB) | OLTP sources, metadata stores, small warehouses |
| Databases | **MySQL** | Popular open-source relational database | InnoDB storage engine, replication with binlog | Web application backends; CDC source via binlog |
| Streaming | **Apache Kafka** | Distributed event streaming platform | Producers append events to partitioned, replicated logs; consumers read by offset | Real-time pipelines, CDC, decoupling services |
| Processing | **Apache Spark** | Distributed compute engine | Driver splits work into tasks run in parallel by executors; in-memory processing | Large batch ETL, SQL on lakes, ML, micro-batch streaming |
| Processing | **Apache Flink** | Stateful stream processor | Continuous dataflow operators with managed state, event time and checkpoints | Low-latency streaming analytics and alerts |
| Orchestration | **Apache Airflow** | Workflow orchestrator | Python DAGs; scheduler triggers tasks on executors; UI for monitoring | Scheduling and monitoring batch pipelines |
| Orchestration | **Prefect** | Python-native orchestrator | Decorate functions as flows/tasks; agents/workers execute them | Dynamic Python workflows |
| Transformation | **dbt** | SQL transformation framework | Compiles templated SELECT models into tables/views in the warehouse, in dependency order; runs tests | The "T" in ELT; analytics engineering |
| Storage | **Amazon S3** | Object storage | Objects in buckets accessed via HTTP API; virtually unlimited and durable | Data lake storage, backups, file exchange |
| Storage | **Azure Blob Storage** | Object storage | Containers in storage accounts; ADLS Gen2 adds hierarchical namespace | Azure data lakes |
| Warehousing | **Snowflake** | Cloud data warehouse (multi-cloud) | Separate storage (micro-partitions) and compute ("virtual warehouses" that scale independently) | Enterprise analytics, data sharing |
| Warehousing | **Google BigQuery** | Serverless data warehouse | Columnar storage (Capacitor) + Dremel execution; you pay for data scanned or reserved slots | Ad hoc analytics at scale without managing servers |
| Warehousing | **Amazon Redshift** | AWS cloud data warehouse | Columnar MPP cluster (leader + compute nodes) or Redshift Serverless; Spectrum queries S3 | Analytics in AWS ecosystems |
| Visualization | **Power BI** | Microsoft BI platform | Import or DirectQuery data into semantic models; DAX measures; reports and dashboards | Business dashboards, especially in Microsoft environments |
| Visualization | **Tableau** | BI and visual analytics tool | Drag-and-drop visual exploration over live or extracted data | Interactive analysis and dashboards |
| Containers | **Docker** | Container platform | Packages an application with its dependencies into an image that runs the same everywhere | Reproducible pipeline environments, local stacks, Kubernetes deployments |
| Cloud | **AWS, Azure, GCP** | Cloud providers | On-demand compute, storage, managed data services, pay-as-you-go | Hosting the whole data platform |

### 10.2 Python and SQL Together: A Mini Pipeline

```python
import duckdb   # in-process analytical database; great for learning and small pipelines

con = duckdb.connect()
con.sql("""
    CREATE TABLE daily AS
    SELECT CAST(checkin AS DATE) AS day, city,
           COUNT(*) AS bookings, SUM(nights * price_per_night) AS revenue
    FROM read_csv_auto('bookings.csv')
    WHERE status = 'confirmed'
    GROUP BY 1, 2
""")
con.sql("COPY daily TO 'daily_revenue.parquet' (FORMAT PARQUET)")
print(con.sql("SELECT * FROM daily ORDER BY revenue DESC LIMIT 5"))
```

### 10.3 Docker for Data Engineering

```dockerfile
# Dockerfile: package an extraction job
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY extract_bookings.py .
CMD ["python", "extract_bookings.py"]
```

```yaml
# docker-compose.yml: a local data stack (PostgreSQL + single-node Kafka in KRaft mode)
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: de
      POSTGRES_PASSWORD: de_password
      POSTGRES_DB: bookings
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]

  kafka:
    image: apache/kafka:latest      # official image; runs a single KRaft broker by default
    ports: ["9092:9092"]

volumes:
  pgdata:
```

```bash
docker compose up -d            # start the stack
docker compose ps               # check containers
docker build -t extract-job .   # build the job image
docker run --rm extract-job     # run it once
```

| Docker term | Meaning |
|---|---|
| Image | Read-only template with OS libraries, runtime and code |
| Container | A running instance of an image |
| Dockerfile | Recipe to build an image |
| Registry | Stores images (Docker Hub, Amazon ECR, Azure ACR, Google Artifact Registry) |
| Volume | Persistent storage for containers |
| Docker Compose | Define and run multi-container stacks |
| Kubernetes | Orchestrates containers across a cluster (used by Spark on K8s, Airflow KubernetesExecutor) |

---

## 11. Data Quality, Security and Monitoring

### 11.1 Data Quality Fundamentals

**Data quality** is the degree to which data is fit for its intended use. Poor quality leads to wrong decisions, lost trust and compliance risks ("garbage in, garbage out").

| Dimension | Question | Example check |
|---|---|---|
| **Accuracy** | Does the data reflect reality? | Booking amount equals payment gateway amount |
| **Completeness** | Is required data present? | `guest_id` is never null; all 24 hourly files arrived |
| **Consistency** | Does data agree across systems and over time? | Revenue in the warehouse matches the finance system |
| **Validity** | Does data follow rules and formats? | Email matches a pattern; `nights > 0`; country code in ISO list |
| **Uniqueness** | Are there duplicates? | One row per `booking_id` |
| **Timeliness / freshness** | Is data available when needed? | Yesterday's data loaded by 06:00 |
| **Integrity** | Are relationships intact? | Every booking's `listing_id` exists in listings |

### 11.2 Data Validation

Validation happens at several points:

```mermaid
flowchart LR
    S["Source"] --> V1{"Ingestion checks<br/>schema, row count,<br/>file arrived"}
    V1 -- pass --> B[("Bronze")]
    V1 -- fail --> Q1[("Quarantine")]
    B --> V2{"Transformation checks<br/>nulls, ranges,<br/>uniqueness"}
    V2 -- pass --> SL[("Silver / Gold")]
    V2 -- fail --> Q2[("Quarantine +<br/>alert")]
    SL --> V3{"Business checks<br/>reconciliation,<br/>anomaly on KPIs"}
    V3 --> BI["Dashboards"]
```

Tools: dbt tests, Great Expectations, Soda, Deequ (Spark), pandera (pandas), and custom SQL checks.

```python
# Great Expectations style checks (conceptual; API details differ between versions)
expectations = [
    ("expect_column_values_to_not_be_null", {"column": "booking_id"}),
    ("expect_column_values_to_be_unique", {"column": "booking_id"}),
    ("expect_column_values_to_be_between", {"column": "nights", "min_value": 1, "max_value": 365}),
    ("expect_table_row_count_to_be_between", {"min_value": 1000, "max_value": 5_000_000}),
]
```

```sql
-- SQL reconciliation check: warehouse revenue vs source revenue for yesterday
SELECT
    (SELECT SUM(amount) FROM source_db.bookings  WHERE booking_date = CURRENT_DATE - 1) AS source_total,
    (SELECT SUM(amount) FROM dw.fact_bookings    WHERE booking_date = CURRENT_DATE - 1) AS warehouse_total;
-- Alert if the difference is more than 0.1%
```

### 11.3 Data Consistency and Completeness

- **Consistency** across systems: same customer ID format, same currency, same definition of "active user". Use conformed dimensions and a semantic layer.
- **Consistency** over time: totals should not jump unexpectedly; use anomaly detection on row counts and KPIs.
- **Completeness**: compare expected vs. received (24 hourly partitions, all 50 branches reported, row counts within normal range).

### 11.4 Missing and Duplicate Data

| Missing-data strategy | When to use |
|---|---|
| Reject / quarantine the record | Missing primary keys or critical fields |
| Drop the row | Few rows, not critical, random missingness |
| Fill with a default (`'Unknown'`, 0) | Categorical fields for reporting (be careful with 0 for numbers) |
| Impute (mean, median, last known value, model) | Analytics/ML where missing values would bias results; IoT gaps (forward fill) |
| Look up from another source | Fill city from postal code |
| Flag and keep NULL | When "unknown" is meaningful; add `is_missing` flags |

| Duplicate strategy | Technique |
|---|---|
| Prevent | Idempotent writes, unique keys, MERGE |
| Detect | `GROUP BY key HAVING COUNT(*) > 1` |
| Resolve | Keep latest by timestamp (`ROW_NUMBER`), merge records, survivorship rules |

### 11.5 Data Lineage

**Data lineage** shows where data comes from, how it is transformed and where it goes. It answers "If this source column changes, which dashboards break?" (impact analysis) and "Where did this number come from?" (root-cause analysis).

```mermaid
flowchart LR
    A[("postgres.bookings")] --> B["bronze.bookings"]
    C[("api.exchange_rates")] --> D["bronze.fx_rates"]
    B --> E["silver.bookings"]
    D --> F["silver.fx_rates"]
    E --> G["gold.fct_bookings_usd"]
    F --> G
    G --> H["Power BI: Revenue dashboard"]
    G --> I["ML: demand forecast"]
```

Tools: dbt docs lineage graphs, OpenLineage/Marquez, DataHub, Amundsen, Unity Catalog, Microsoft Purview, AWS Glue Data Catalog, Google Dataplex.

### 11.6 Data Observability

**Data observability** is the ability to understand the health of data in your systems, by analogy with software observability. Commonly described as **five pillars** (popularized by Monte Carlo):

| Pillar | What is monitored | Example alert |
|---|---|---|
| **Freshness** | Is data up to date? | `fct_bookings` not updated for 26 hours |
| **Volume** | Are row counts normal? | Only 120 rows loaded today vs. usual 1.2 million |
| **Schema** | Did the structure change? | Column `price` renamed to `price_per_night` upstream |
| **Distribution** | Are values within normal ranges? | 30% of `city` values are NULL (usually 0.5%) |
| **Lineage** | What is affected upstream/downstream? | Shows which dashboards depend on the broken table |

### 11.7 Pipeline Monitoring and Logging

| Signal | Examples |
|---|---|
| **Metrics** | Run duration, rows processed, records/second, consumer lag (Kafka), error counts, cost per run |
| **Logs** | Structured logs (JSON) with run ID, task, timestamps, error stack traces |
| **Traces** | End-to-end tracing of an event through services (OpenTelemetry) |
| **Alerts** | Failure, SLA miss, data quality failure, lag above threshold |
| **Dashboards** | Grafana, Datadog, CloudWatch, Azure Monitor, Airflow UI |

```python
import json, logging, time
logger = logging.getLogger("pipeline")

def log_event(stage, **fields):
    logger.info(json.dumps({"stage": stage, "ts": time.time(), **fields}))

log_event("extract", run_id="2026-12-13", rows=12430, duration_s=41.2)
log_event("load", run_id="2026-12-13", rows=12430, target="fact_bookings", status="success")
```

**Key Kafka metric:** **consumer lag** = latest offset in a partition minus the consumer group's committed offset. Growing lag means consumers cannot keep up.

### 11.8 Data Governance

**Data governance** is the framework of people, policies and processes that ensures data is managed as an asset: available, usable, consistent, secure and compliant.

| Element | Description |
|---|---|
| Data ownership | Each data set has a named owner accountable for it |
| Data stewardship | Stewards maintain definitions, quality rules and documentation |
| Data catalog | Searchable inventory of data assets with descriptions, owners, tags (DataHub, Collibra, Unity Catalog, Purview) |
| Business glossary | Agreed definitions ("active customer", "net revenue") |
| Policies | Classification (public, internal, confidential, restricted), retention, access rules |
| Metadata management | Technical (schemas), business (definitions) and operational (runs) metadata |
| Compliance | GDPR, HIPAA, PCI DSS, and national laws (e.g., Pakistan's PECA 2016 and data-protection regulations) |

### 11.9 Data Privacy and Security

| Concept | Meaning |
|---|---|
| **PII** | Personally Identifiable Information: name, CNIC/national ID, phone, email, address, IP address |
| **Sensitive data** | PII plus financial, health, biometric, location data |
| **Privacy principles** | Data minimization, purpose limitation, consent, right to access and to be forgotten (GDPR) |
| **Security goals (CIA)** | Confidentiality, integrity, availability |

### 11.10 Access Control and Encryption

| Control | Description | Example |
|---|---|---|
| **Authentication** | Verify identity | SSO, MFA, service accounts, IAM roles |
| **Authorization (RBAC)** | Permissions granted to roles, roles granted to users | `analyst` role can SELECT on gold schema only |
| **ABAC / tag-based** | Policies based on attributes/tags | Columns tagged `PII` hidden from non-privileged roles |
| **Least privilege** | Give only the minimum access needed | Pipeline account can write only to its own bucket prefix |
| **Row-level security** | Users see only allowed rows | Regional managers see only their region |
| **Column-level security / dynamic masking** | Hide or mask columns per role | Show `***-****-1234` for phone numbers |
| **Encryption at rest** | Data encrypted on disk | S3 SSE-KMS, Azure Storage encryption, warehouse encryption |
| **Encryption in transit** | TLS/HTTPS between systems | TLS for Kafka, HTTPS APIs, JDBC with SSL |
| **Key management** | Central management and rotation of keys | AWS KMS, Azure Key Vault, Google Cloud KMS |
| **Secrets management** | Never hard-code passwords | AWS Secrets Manager, Azure Key Vault, HashiCorp Vault, Airflow connections backend |
| **Audit logging** | Record who accessed what | CloudTrail, warehouse access history |

```sql
-- Snowflake-style dynamic masking policy for emails
CREATE MASKING POLICY email_mask AS (val STRING) RETURNS STRING ->
  CASE WHEN CURRENT_ROLE() IN ('PII_ADMIN') THEN val
       ELSE REGEXP_REPLACE(val, '.+@', '*****@') END;
ALTER TABLE dim_guest MODIFY COLUMN email SET MASKING POLICY email_mask;
```

### 11.11 Handling Sensitive Data

| Technique | How it works | Reversible? | Example |
|---|---|---|---|
| **Masking** | Hide part of the value | No (for the viewer) | `0300-*******` |
| **Hashing** (with salt) | One-way function | No | `SHA-256(salt + email)` lets you join on email without seeing it |
| **Tokenization** | Replace with a random token; mapping stored in a secure vault | Yes (with vault access) | Card number → `tok_8f3a...` |
| **Encryption** | Cipher with a key | Yes (with key) | Encrypt CNIC column |
| **Pseudonymization** | Replace identifiers with pseudonyms | Yes with mapping | `guest_id` → `G-10293` |
| **Anonymization / aggregation** | Remove ability to identify individuals | No | Publish only city-level counts; k-anonymity |
| **Data minimization** | Do not collect or keep what you do not need | — | Drop full card numbers after payment |

```python
import hashlib, os
SALT = os.environ["PII_SALT"]                     # stored in a secrets manager
def pseudonymize(email: str) -> str:
    return hashlib.sha256((SALT + email.strip().lower()).encode()).hexdigest()
```

### 11.12 Data Backup and Recovery

| Concept | Meaning |
|---|---|
| **RPO** (Recovery Point Objective) | Maximum acceptable data loss (e.g., 15 minutes of data) |
| **RTO** (Recovery Time Objective) | Maximum acceptable downtime (e.g., 2 hours to restore) |
| Backups | Full, incremental, differential; database snapshots |
| Object versioning | Keep old versions of files in S3/Blob/GCS |
| Time travel | Query or restore a table as of an earlier time (Snowflake, BigQuery, Delta Lake, Iceberg) |
| Cross-region replication | Copy data to another region for disaster recovery |
| Immutable / WORM backups | Protection against ransomware and accidental deletion |
| Raw data retention | Keeping the bronze layer lets you **rebuild** downstream tables by replaying pipelines |
| Test restores | A backup that has never been restored is not proven |

```sql
-- Snowflake: restore a table dropped by mistake, or query it as of 1 hour ago
UNDROP TABLE fact_bookings;
SELECT * FROM fact_bookings AT (OFFSET => -3600);
```

---

## 12. Analytics Systems on Large-Scale Data

### 12.1 Introduction to Large-Scale Analytics

**Large-scale analytics** means running analytical queries and computations on data too big for a single machine (terabytes to petabytes) with acceptable speed and cost. The key ideas are **distribute the data, move computation to the data, and process in parallel**.

### 12.2 Analytical Workloads

| Workload | Description | Example |
|---|---|---|
| Reporting / BI | Scheduled or interactive aggregations | Monthly revenue by city |
| Ad hoc exploration | Unpredictable queries by analysts | "Why did bookings drop in Karachi last week?" |
| Large batch transformations | Rebuilding big tables | Daily rebuild of a 5 TB fact table |
| Machine learning | Feature engineering and training on big data | Price prediction model |
| Real-time analytics | Low-latency aggregation on fresh data | Live dashboard of bookings per minute |
| Search and log analytics | Text search, filtering of logs | Error investigation |

### 12.3 Distributed Data Processing

Data is split into **partitions** spread across many machines; each machine processes its partitions in parallel; results are combined.

```mermaid
flowchart TB
    BIG[("1 TB data set")] --> P1["Partition 1<br/>node A"]
    BIG --> P2["Partition 2<br/>node B"]
    BIG --> P3["Partition 3<br/>node C"]
    BIG --> P4["Partition ... <br/>node N"]
    P1 --> AGG["Combine partial<br/>results"]
    P2 --> AGG
    P3 --> AGG
    P4 --> AGG
    AGG --> R["Final answer"]
```

Challenges: network shuffles, data skew (one partition much bigger than others), stragglers, node failures, coordination.

### 12.4 Horizontal vs. Vertical Scaling

```mermaid
flowchart LR
    subgraph V["Vertical scaling (scale UP)"]
        S1["8 CPU, 32 GB"] --> S2["64 CPU, 512 GB<br/>bigger single server"]
    end
    subgraph H["Horizontal scaling (scale OUT)"]
        N1["node"] --- N2["node"] --- N3["node"] --- N4["+ more nodes"]
    end
```

| Aspect | Vertical scaling | Horizontal scaling |
|---|---|---|
| How | Bigger machine (more CPU, RAM, disk) | More machines in a cluster |
| Limit | Hardware ceiling | Practically unlimited |
| Complexity | Simple (no code changes) | Needs distributed software |
| Fault tolerance | Single point of failure | Survives node failures (replication) |
| Cost curve | Expensive at the high end | Commodity hardware; pay as you grow |
| Examples | Upgrading a PostgreSQL server | Spark, Kafka, Cassandra, BigQuery clusters |

### 12.5 Distributed Storage

| System | How it works |
|---|---|
| **HDFS** (Hadoop Distributed File System) | Files split into large **blocks** (128 MB default), each **replicated 3 times** on different DataNodes; a NameNode keeps metadata. Designed for write-once, read-many workloads and data locality |
| **Object storage** (S3, ADLS, GCS) | Objects replicated across devices/zones by the cloud provider; accessed over HTTP; separates storage from compute |
| **Distributed databases** | Data partitioned (sharded) and replicated across nodes (Cassandra, CockroachDB, Spanner) |

**HDFS worked example:** a 1 GB file with 128 MB blocks → 1024 / 128 = **8 blocks**; with replication factor 3 → **24 block replicas**, using about **3 GB** of raw disk.

### 12.6 Data Partitioning and Sharding

| Term | Meaning | Example |
|---|---|---|
| **Partitioning** (in files/tables) | Splitting a table into parts by a column, usually within one system, to prune reads | `bookings` partitioned by `booking_date` |
| **Sharding** | Splitting data across **different servers/nodes**, each holding a subset | Users with IDs 1-1M on shard A, 1M-2M on shard B |
| Range partitioning | By value ranges | Dates by month |
| Hash partitioning | `hash(key) mod N` | Kafka partitions by key; even distribution |
| List partitioning | By explicit lists | Region IN ('Punjab', 'Sindh') |

**Data skew:** if 40% of bookings are in one city and you partition by city, one task gets 40% of the work. Fixes: choose a better key, salting (add a random suffix to hot keys), adaptive query execution (Spark AQE).

### 12.7 Parallel Processing

| Type | Description | Example |
|---|---|---|
| **Data parallelism** | Same operation on different chunks of data simultaneously | Each Spark task filters one partition |
| **Task parallelism** | Different operations run at the same time | Extract bookings and listings in parallel in an Airflow DAG |
| **Pipeline parallelism** | Stages process different data at the same time like an assembly line | Stream processing operators |
| **MPP (massively parallel processing)** | Shared-nothing nodes each process their slice of data | Redshift, Snowflake, BigQuery, Teradata |

**Amdahl's law** reminds us that speed-up is limited by the part of the job that cannot be parallelized: if 10% is serial, the maximum speed-up is 10× no matter how many machines are added.

### 12.8 MapReduce Fundamentals

**MapReduce** (Dean and Ghemawat, Google, 2004) is a programming model for processing large data sets in parallel on clusters. Hadoop MapReduce is the open-source implementation.

Phases:

1. **Input split:** data divided into splits (blocks).
2. **Map:** each mapper processes records and emits intermediate **(key, value)** pairs.
3. **Shuffle and sort:** pairs are grouped by key and sent to reducers (all values for one key go to the same reducer).
4. **Reduce:** each reducer aggregates values for its keys and writes output.
5. (Optional) **Combiner:** a mini-reducer on the map side to reduce network traffic.

**Word count example** for the input lines: "big data is big" and "data is useful".

```mermaid
flowchart LR
    subgraph IN["Input splits"]
        I1["big data is big"]
        I2["data is useful"]
    end
    subgraph MAP["Map: emit (word, 1)"]
        M1["(big,1) (data,1)<br/>(is,1) (big,1)"]
        M2["(data,1) (is,1)<br/>(useful,1)"]
    end
    subgraph SH["Shuffle and sort: group by key"]
        S1["big: [1,1]"]
        S2["data: [1,1]"]
        S3["is: [1,1]"]
        S4["useful: [1]"]
    end
    subgraph RED["Reduce: sum"]
        R1["(big, 2)"]
        R2["(data, 2)"]
        R3["(is, 2)"]
        R4["(useful, 1)"]
    end
    I1 --> M1
    I2 --> M2
    M1 --> S1
    M1 --> S2
    M1 --> S3
    M2 --> S2
    M2 --> S3
    M2 --> S4
    S1 --> R1
    S2 --> R2
    S3 --> R3
    S4 --> R4
```

```python
# MapReduce word count in plain Python (conceptual)
from collections import defaultdict

lines = ["big data is big", "data is useful"]

# Map
mapped = [(word, 1) for line in lines for word in line.split()]

# Shuffle and sort
groups = defaultdict(list)
for word, one in mapped:
    groups[word].append(one)

# Reduce
counts = {word: sum(ones) for word, ones in sorted(groups.items())}
print(counts)   # {'big': 2, 'data': 2, 'is': 2, 'useful': 1}
```

| MapReduce limitation | Spark improvement |
|---|---|
| Writes intermediate results to disk between every stage | Keeps data in memory where possible |
| Only map and reduce primitives; complex jobs need chains of jobs | Rich operators (join, groupBy, window), SQL, DataFrames |
| Slow for iterative algorithms (ML) and interactive queries | Much faster for iterative and interactive workloads |
| Batch only | Batch, streaming, ML and graph in one engine |

### 12.9 Apache Spark Architecture Overview

```mermaid
flowchart TB
    APP["Your Spark application<br/>(PySpark / Scala / SQL)"] --> DRV
    subgraph DRV["Driver"]
        SS["SparkSession"]
        CAT["Catalyst optimizer:<br/>logical plan -> optimized<br/>plan -> physical plan"]
        DAGS["DAG scheduler:<br/>splits job into stages<br/>at shuffle boundaries"]
        TS["Task scheduler"]
        SS --> CAT --> DAGS --> TS
    end
    TS --> CM["Cluster manager<br/>(YARN / Kubernetes / Standalone)"]
    CM --> W1
    CM --> W2
    subgraph W1["Worker node 1"]
        EX1["Executor: tasks, cache"]
    end
    subgraph W2["Worker node 2"]
        EX2["Executor: tasks, cache"]
    end
    EX1 <-. "shuffle" .-> EX2
```

Execution of an action:

1. Your code builds a **logical plan** of transformations (lazy).
2. **Catalyst** optimizes it (predicate pushdown, column pruning, join reordering) and chooses a **physical plan**.
3. The **DAG scheduler** splits the job into **stages** at shuffle boundaries.
4. Each stage has **tasks** (one per partition) sent to **executors**.
5. Executors read data, compute, shuffle intermediate data between stages and write results.
6. **Fault tolerance:** lost partitions are recomputed from lineage.

**Worked example:** reading a 10 GB Parquet data set with 128 MB partitions gives about 10,240 / 128 = **80 tasks** in the first stage. With 10 executors × 4 cores = 40 parallel task slots, the stage runs in about 2 "waves" of tasks.

### 12.10 Query Engines and Analytical Databases

| Engine | Type | Key idea | Typical use |
|---|---|---|---|
| **Trino / Presto** | Distributed SQL query engine (no storage) | Query data where it lives (S3, Hive, Iceberg, databases) with MPP | Interactive SQL on data lakes, federated queries |
| **Amazon Athena** | Serverless Trino/Presto-based | Pay per data scanned on S3 | Ad hoc lake queries |
| **Spark SQL** | SQL on Spark | Same engine for SQL and code | Large transformations, lakehouse SQL |
| **Apache Hive** | SQL on Hadoop | Translates SQL to MapReduce/Tez/Spark; Hive Metastore widely reused as a catalog | Legacy Hadoop warehouses |
| **BigQuery, Snowflake, Redshift, Synapse** | Cloud data warehouses | Columnar MPP with managed storage | Enterprise analytics |
| **ClickHouse** | Open-source columnar OLAP database | Very fast aggregations on large event tables | Real-time analytics, observability |
| **Apache Druid / Apache Pinot** | Real-time OLAP | Low-latency queries on streaming data | User-facing analytics dashboards |
| **DuckDB** | In-process columnar database | "SQLite for analytics" on a laptop | Local analysis of Parquet/CSV, testing pipelines |

```mermaid
flowchart TB
    U["Analyst SQL query"] --> CO["Coordinator<br/>parse, plan, optimize"]
    CO --> W1["Worker 1<br/>scan + partial aggregate"]
    CO --> W2["Worker 2<br/>scan + partial aggregate"]
    CO --> W3["Worker 3<br/>scan + partial aggregate"]
    W1 --> CO
    W2 --> CO
    W3 --> CO
    W1 --- S[("Object storage<br/>Parquet / Iceberg")]
    W2 --- S
    W3 --- S
    CO --> R["Result"]
```

### 12.11 Introduction to BI and Reporting Systems

**Business Intelligence (BI)** turns data into dashboards, reports and visual analyses for decision-makers.

| Concept | Description |
|---|---|
| **Dashboard** | Visual overview of KPIs, usually interactive (filters, drill-down) |
| **Report** | Detailed, often paginated output (invoices, monthly statements) |
| **KPI** | Key performance indicator, e.g., occupancy rate, average booking value |
| **Semantic model** | Business-friendly layer of tables, relationships and measures |
| **Import vs. live/DirectQuery** | Copy data into the BI tool (fast) vs. query the warehouse live (fresh) |
| **Self-service BI** | Business users build their own reports on governed data |
| Tools | Power BI, Tableau, Looker, Qlik, Apache Superset, Metabase, Grafana (operational/time-series) |

```
DAX (Power BI) measure examples:
Total Revenue      = SUM(fact_bookings[amount])
Avg Booking Value  = DIVIDE([Total Revenue], COUNTROWS(fact_bookings))
Revenue YoY %      = DIVIDE([Total Revenue] - CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(dim_date[full_date])),
                            CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(dim_date[full_date])))
```

---

## 13. IoT-Based Data Engineering Use Case: Smart Home Analytics

> **Goal:** understand how data engineering works in an actual IoT application by designing a **Smart Home Data Analytics System** end to end.

### 13.1 System Overview

```mermaid
flowchart LR
    subgraph HOME["Smart home"]
        T["Temperature<br/>sensor"]
        M["Motion<br/>sensor"]
        E["Energy<br/>meter / smart plugs"]
        H["Humidity<br/>sensor"]
        GW["Home gateway /<br/>hub"]
        T --> GW
        M --> GW
        E --> GW
        H --> GW
    end
    GW -- "MQTT over TLS" --> BR["MQTT broker<br/>(e.g., Mosquitto, EMQX,<br/>AWS IoT Core)"]
    BR -- "bridge / connector" --> K["Kafka topics<br/>sensor.readings"]
    K --> SP["Stream processing<br/>(Flink / Spark Streaming)"]
    SP --> AL["Real-time alerts<br/>push / SMS"]
    SP --> TS[("Time-series DB<br/>recent data<br/>TimescaleDB / InfluxDB")]
    K --> LK[("Data lake<br/>raw Parquet on S3,<br/>partitioned by date")]
    LK --> BT["Batch processing<br/>(Spark, daily)"]
    BT --> WH[("Warehouse<br/>daily energy facts")]
    TS --> DB1["Live dashboard<br/>(Grafana)"]
    WH --> DB2["Analytics dashboard<br/>(Power BI)"]
    AF["Airflow"] -.-> BT
```

### 13.2 Smart Home Devices and Sensors

| Sensor | Measures | Typical frequency | Example value |
|---|---|---|---|
| Temperature | °C | Every 30-60 s | 24.6 |
| Humidity | Relative humidity % | Every 60 s | 55 |
| Motion (PIR) | Motion detected yes/no | On event | `true` at 22:14:05 |
| Energy meter / smart plug | Power (W) and cumulative energy (kWh) | Every 10 s | 1480 W, 3,254.12 kWh |
| Door/window contact | Open/closed | On event | `open` |
| Smoke / CO | Alarm state, ppm | On event + heartbeat | `alarm=false` |

### 13.3 Data Generated by the Sensors

Each reading is a small JSON event:

```json
{
  "event_id": "c1f2a7e4-1b9d-4c55-9d1e-7a2f9e0b1234",
  "home_id": "H-1042",
  "device_id": "temp-livingroom-01",
  "sensor_type": "temperature",
  "value": 24.6,
  "unit": "C",
  "battery_pct": 87,
  "event_time": "2026-12-13T10:15:00Z",
  "firmware": "2.3.1"
}
```

```json
{
  "event_id": "9b0e...",
  "home_id": "H-1042",
  "device_id": "plug-ac-bedroom",
  "sensor_type": "energy",
  "power_w": 1480,
  "energy_kwh_total": 3254.12,
  "event_time": "2026-12-13T10:15:10Z"
}
```

**Volume and velocity estimate:**

| Item | Value |
|---|---|
| Homes | 10,000 |
| Sensors per home | 20 |
| Total sensors | 200,000 |
| Average reading interval | 10 seconds |
| Events per second | 200,000 / 10 = **20,000 events/s** |
| Event size | ≈ 200 bytes |
| Ingest rate | 20,000 × 200 B = 4 MB/s |
| Raw data per day | 4 MB/s × 86,400 s ≈ **346 GB/day** (JSON) |
| As compressed Parquet (≈ 10× smaller for repetitive sensor data, illustrative) | ≈ 35 GB/day |

This is clearly big data in **volume** (hundreds of GB per day), **velocity** (20,000 events/s) and **variety** (numeric readings, binary events, device metadata, possibly camera images).

### 13.4 Collecting Data from IoT Devices

Challenges specific to IoT:

- Devices have limited CPU, memory and battery; networks are unreliable.
- Devices go offline and send buffered readings later (**late, out-of-order data**).
- Clocks drift; some devices have wrong time.
- Security: devices must authenticate (certificates) and encrypt traffic (TLS).
- Firmware versions produce different payload formats (**schema evolution**).

The **home gateway** aggregates local sensors (Zigbee, Z-Wave, Bluetooth, Wi-Fi), buffers data when offline, and forwards it to the cloud using MQTT.

### 13.5 Sending Events Through MQTT or Kafka

**MQTT** (Message Queuing Telemetry Transport) is a lightweight publish/subscribe protocol designed for constrained devices and unreliable networks (an OASIS standard; versions 3.1.1 and 5.0).

```mermaid
sequenceDiagram
    participant S as Sensor / gateway
    participant B as MQTT broker
    participant C as Ingestion service
    C->>B: SUBSCRIBE home/+/temperature/+ (QoS 1)
    S->>B: CONNECT (client id, TLS certificate)
    S->>B: PUBLISH home/H-1042/temperature/livingroom (value 24.6)
    B->>C: deliver message
    C-->>B: PUBACK (QoS 1 acknowledgement)
    C->>C: forward to Kafka topic sensor.readings
```

| MQTT concept | Meaning |
|---|---|
| **Broker** | Server that receives and routes messages (Mosquitto, EMQX, HiveMQ, AWS IoT Core, Azure IoT Hub) |
| **Topic** | Hierarchical string, e.g., `home/H-1042/temperature/livingroom`; wildcards `+` (one level) and `#` (many levels) |
| **QoS 0** | At most once (fire and forget) |
| **QoS 1** | At least once (acknowledged; duplicates possible) |
| **QoS 2** | Exactly once (four-step handshake; highest overhead) |
| **Retained message** | Broker keeps the last value for new subscribers |
| **Last Will and Testament** | Message published if a device disconnects unexpectedly ("device offline") |
| **Keep-alive** | Heartbeat to detect dead connections |

| | MQTT | Kafka |
|---|---|---|
| Designed for | Many small, constrained devices over unreliable networks | High-throughput, durable event streaming between servers |
| Client footprint | Very small | Heavier clients |
| Storage / replay | Not a long-term log | Durable, replayable log with retention |
| Typical role in IoT | **Device → cloud** edge protocol | **Backbone** inside the data platform |

**Common pattern:** devices publish to an **MQTT broker**, and a bridge/connector (e.g., Kafka Connect MQTT source, EMQX Kafka bridge, AWS IoT rule) forwards messages into **Kafka**, keyed by `device_id` so each device's readings stay ordered within one partition.

```python
# Simulated device publishing with paho-mqtt
import json, random, time, uuid
from datetime import datetime, timezone
import paho.mqtt.client as mqtt

client = mqtt.Client(client_id="temp-livingroom-01")
client.tls_set()                                   # use TLS in production
client.connect("broker.example.com", 8883)
while True:
    reading = {"event_id": str(uuid.uuid4()), "home_id": "H-1042",
               "device_id": "temp-livingroom-01", "sensor_type": "temperature",
               "value": round(random.gauss(24, 0.5), 1), "unit": "C",
               "event_time": datetime.now(timezone.utc).isoformat()}
    client.publish("home/H-1042/temperature/livingroom", json.dumps(reading), qos=1)
    time.sleep(30)
```

### 13.6 Real-Time Stream Processing

Real-time tasks:

1. Parse and validate events (drop malformed JSON, out-of-range values such as 300 °C).
2. Deduplicate by `event_id` (QoS 1 can deliver duplicates).
3. Compute rolling metrics (5-minute average temperature per room).
4. Detect anomalies and send alerts within seconds.
5. Write clean events to the time-series database and the lake.

```python
# PySpark Structured Streaming: 5-minute average temperature per device + high-temperature alerts
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder.appName("smart_home_stream").getOrCreate()
schema = ("event_id STRING, home_id STRING, device_id STRING, sensor_type STRING, "
          "value DOUBLE, unit STRING, event_time TIMESTAMP")

readings = (spark.readStream.format("kafka")
            .option("kafka.bootstrap.servers", "broker:9092")
            .option("subscribe", "sensor.readings").load()
            .select(F.from_json(F.col("value").cast("string"), schema).alias("r")).select("r.*")
            .filter("sensor_type = 'temperature' AND value BETWEEN -40 AND 85")    # validation
            .withWatermark("event_time", "10 minutes")                             # allow late data
            .dropDuplicates(["event_id", "event_time"]))                           # dedupe

avg_temp = (readings
            .groupBy(F.window("event_time", "5 minutes"), "home_id", "device_id")
            .agg(F.avg("value").alias("avg_c"), F.max("value").alias("max_c")))

alerts = avg_temp.filter("max_c > 40")          # possible fire or faulty sensor

(alerts.writeStream.outputMode("update").format("console")      # in production: Kafka topic "alerts"
       .option("checkpointLocation", "s3://iot-lake/checkpoints/alerts/").start())
```

### 13.7 Storing Sensor Data

| Storage | What goes there | Why |
|---|---|---|
| **Kafka** (retention: e.g., 7 days) | All raw events | Buffer, replay, decouple producers and consumers |
| **Time-series database** (TimescaleDB, InfluxDB, Amazon Timestream) | Recent clean readings (e.g., 30-90 days), downsampled history | Fast time-range queries for live dashboards |
| **Data lake** (S3/ADLS/GCS, Parquet/Iceberg) | Complete raw and clean history | Cheap long-term storage; batch analytics and ML |
| **Warehouse** (BigQuery, Snowflake, Redshift) | Aggregated facts (daily energy per home, alerts) | BI dashboards and reporting |
| **Device registry** (PostgreSQL) | Homes, devices, rooms, owners, firmware | Dimension data for enrichment |

**Lake layout (partitioned by date and sensor type):**
```
s3://iot-lake/silver/readings/sensor_type=energy/dt=2026-12-13/part-0000.parquet
s3://iot-lake/silver/readings/sensor_type=temperature/dt=2026-12-13/part-0000.parquet
```

```sql
-- TimescaleDB: hypertable for readings, automatically partitioned by time
CREATE TABLE readings (
    event_time  TIMESTAMPTZ NOT NULL,
    home_id     TEXT,
    device_id   TEXT,
    sensor_type TEXT,
    value       DOUBLE PRECISION
);
SELECT create_hypertable('readings', 'event_time');

-- Hourly average temperature for one home over the last day
SELECT time_bucket('1 hour', event_time) AS hour, device_id, AVG(value) AS avg_c
FROM readings
WHERE home_id = 'H-1042' AND sensor_type = 'temperature' AND event_time > NOW() - INTERVAL '1 day'
GROUP BY hour, device_id ORDER BY hour;
```

### 13.8 Batch Processing Historical Data

A nightly Airflow DAG runs Spark over yesterday's partition in the lake:

```mermaid
flowchart LR
    A["wait_for_partition<br/>dt = yesterday"] --> B["compact_small_files"]
    B --> C["compute_daily_energy"]
    C --> D["detect_daily_anomalies"]
    D --> E["load_to_warehouse"]
    E --> F["refresh_dashboard"]
```

Tasks: compact small files, compute daily/weekly/monthly aggregates, recompute metrics including late-arriving data, train or refresh anomaly models, and load facts into the warehouse.

### 13.9 Calculating Daily Energy Consumption

Two methods:

**Method 1: cumulative meter reading (preferred when available)**

Daily energy = last cumulative reading of the day − first cumulative reading of the day.

| Reading time | energy_kwh_total |
|---|---|
| 2026-12-13 00:00:05 | 3,240.50 |
| ... | ... |
| 2026-12-13 23:59:55 | 3,254.10 |

Daily consumption = 3,254.10 − 3,240.50 = **13.60 kWh**.

**Method 2: integrate power readings**

Energy (kWh) = Σ (power in W × interval in hours) / 1000.

Example appliance-level estimate for one day:

| Appliance | Average power | Hours on | Energy |
|---|---|---|---|
| Air conditioner | 1,500 W | 6 h | 1.5 kW × 6 h = 9.0 kWh |
| Refrigerator | 150 W | 24 h | 0.15 × 24 = 3.6 kWh |
| Lights | 200 W | 5 h | 0.2 × 5 = 1.0 kWh |
| **Total** | | | **13.6 kWh** |

At an illustrative tariff of Rs. 50 per kWh, the day's cost is 13.6 × 50 = **Rs. 680**.

```python
# PySpark batch: daily energy per home from cumulative meter readings
from pyspark.sql import functions as F

energy = (spark.read.parquet("s3://iot-lake/silver/readings/sensor_type=energy/")
          .where(F.col("dt") == "2026-12-13"))

daily = (energy.groupBy("home_id", "dt")
         .agg((F.max("energy_kwh_total") - F.min("energy_kwh_total")).alias("kwh"),
              F.max("power_w").alias("peak_w"))
         .withColumn("cost_pkr", F.round(F.col("kwh") * 50, 2)))

daily.write.mode("overwrite").partitionBy("dt").parquet("s3://iot-lake/gold/daily_energy/")
```

```sql
-- SQL version (warehouse)
SELECT home_id,
       DATE(event_time)                                   AS day,
       MAX(energy_kwh_total) - MIN(energy_kwh_total)      AS kwh,
       MAX(power_w)                                       AS peak_w
FROM   energy_readings
WHERE  DATE(event_time) = DATE '2026-12-13'
GROUP BY home_id, DATE(event_time);
```

Edge cases: meter resets (cumulative value drops → handle by summing positive differences between consecutive readings), missing readings (gap detection, interpolation), time zones (a "day" should be the home's **local** day, not UTC).

### 13.10 Detecting Unusual Temperature or Energy Patterns

| Technique | Rule | Example |
|---|---|---|
| **Static threshold** | Value above/below a fixed limit | Indoor temperature > 40 °C → possible fire; < 5 °C → heating failure |
| **Rate of change** | Large change in a short time | Temperature rises 8 °C in 5 minutes |
| **Statistical (z-score)** | z = (x − mean) / standard deviation; flag if \|z\| > 3 | Today's energy vs. last 7 days |
| **Rolling baseline / seasonal** | Compare to the same hour on previous days | 3 a.m. consumption 4× higher than usual 3 a.m. |
| **Rule combinations** | Context-aware | High energy use + no motion for 6 hours → appliance left on |
| **ML models** | Isolation Forest, autoencoders, forecasting residuals | Learn each home's normal pattern |
| **Sensor health** | Flatline, impossible values, battery low, no heartbeat | Value constant for 24 h → sensor stuck |

**Worked z-score example:** daily consumption of a home over the last 7 days (kWh): 12, 13, 12.5, 14, 13, 12.5, 13.

- Mean = 90 / 7 ≈ **12.86 kWh**.
- Sample standard deviation ≈ **0.63 kWh**.
- Today's consumption = 21 kWh → z = (21 − 12.86) / 0.63 ≈ **13.0**.
- Since 13.0 > 3, today is an **anomaly** → alert: "Energy use is unusually high today; check the air conditioner or water heater."

```sql
-- Daily energy anomalies with a 7-day rolling baseline (warehouse SQL)
WITH stats AS (
    SELECT home_id, day, kwh,
           AVG(kwh)    OVER (PARTITION BY home_id ORDER BY day ROWS BETWEEN 7 PRECEDING AND 1 PRECEDING) AS mean_7d,
           STDDEV(kwh) OVER (PARTITION BY home_id ORDER BY day ROWS BETWEEN 7 PRECEDING AND 1 PRECEDING) AS sd_7d
    FROM daily_energy
)
SELECT home_id, day, kwh, ROUND(mean_7d, 2) AS mean_7d,
       ROUND((kwh - mean_7d) / NULLIF(sd_7d, 0), 1) AS z_score
FROM stats
WHERE ABS((kwh - mean_7d) / NULLIF(sd_7d, 0)) > 3;
```

### 13.11 Building Analytics Dashboards

| Dashboard | Audience | Tool | Key visuals |
|---|---|---|---|
| **Live home monitor** | Home owner (mobile app) | Grafana / app UI on time-series DB | Current temperature per room, live power, open doors, active alerts |
| **Energy insights** | Home owner | App / Power BI embedded | Daily and monthly kWh, cost, comparison with last month and similar homes, top-consuming devices |
| **Operations** | Company support team | Grafana | Devices offline, battery levels, ingestion lag, alert counts |
| **Business analytics** | Management | Power BI / Tableau on warehouse | Active homes, average consumption by city, feature adoption, peak-hour load |

KPIs: average daily kWh per home, peak demand (kW), cost per day, percentage of homes with anomalies, device uptime, alert response time, ingestion latency (event time → dashboard).

### 13.12 Designing the End-to-End IoT Data Pipeline

```mermaid
flowchart TB
    subgraph EDGE["1. Edge"]
        D["Sensors"] --> G["Gateway<br/>buffer when offline"]
    end
    subgraph INGEST["2. Ingestion"]
        MQ["MQTT broker<br/>TLS + device certificates"] --> BRG["MQTT to Kafka bridge"] --> KT["Kafka: sensor.readings<br/>key = device_id"]
    end
    subgraph SPEED["3. Speed layer (real time)"]
        FL["Flink / Spark Streaming<br/>validate, dedupe,<br/>windows, alerts"]
        FL --> ALR["Kafka: alerts -><br/>push notification service"]
        FL --> TSDB[("TimescaleDB<br/>last 90 days")]
    end
    subgraph BATCH["4. Batch layer"]
        RAW[("S3 bronze<br/>raw JSON")] --> CLEAN["Spark nightly<br/>clean + compact"] --> SIL[("S3 silver<br/>Parquet, dt partitions")]
        SIL --> AGG["daily energy,<br/>anomaly models"] --> GOLD[("Warehouse gold<br/>fact_daily_energy")]
    end
    subgraph SERVE["5. Serving"]
        GRA["Grafana live dashboards"]
        PBI["Power BI analytics"]
        APP["Mobile app API"]
    end
    G --> MQ
    KT --> FL
    KT --> RAW
    TSDB --> GRA
    TSDB --> APP
    GOLD --> PBI
    GOLD --> APP
    REG[("Device registry<br/>PostgreSQL")] -.-> FL
    REG -.-> AGG
    AIR["Airflow orchestration"] -.-> CLEAN
    AIR -.-> AGG
    MON["Monitoring: consumer lag,<br/>device offline rate,<br/>data quality checks"] -.-> KT
```

**Design decisions and why**

| Decision | Reason |
|---|---|
| MQTT at the edge, Kafka in the core | MQTT suits constrained devices; Kafka provides durable, scalable, replayable streaming |
| Key Kafka messages by `device_id` | Preserves per-device ordering; spreads load across partitions |
| Event-time processing with watermarks | Devices send late data after reconnecting |
| Deduplicate by `event_id` | MQTT QoS 1 and retries can create duplicates |
| Raw data kept in the bronze layer | Allows reprocessing when logic changes or bugs are found (Kappa-style replay or batch backfill) |
| Time-series DB for recent data, lake for history | Fast dashboards + cheap long-term storage |
| Parquet partitioned by date and sensor type | Efficient daily batch jobs and queries |
| Lambda-style (speed + batch) | Real-time alerts plus accurate daily reports including late data |
| Security: TLS, per-device certificates, PII separation | Smart home data reveals when people are home; it is sensitive |
| Monitoring of lag and device health | Detect pipeline delays and dead sensors early |

---

## 14. Cloud Data Engineering

### 14.1 Introduction to Cloud-Based Data Engineering

**Cloud data engineering** builds data platforms on managed services from cloud providers (AWS, Microsoft Azure, Google Cloud) instead of on servers the organization buys and maintains. The provider handles hardware, scaling, patching and much of the operations.

### 14.2 Why Data Engineering Uses Cloud Platforms

| Benefit | Explanation |
|---|---|
| **Elastic scalability** | Scale compute up for a big job and down afterwards; storage grows automatically |
| **Pay-as-you-go** | No large upfront hardware purchase (CapEx → OpEx) |
| **Managed services** | Kafka, Spark, warehouses, orchestration offered as services; less operations work |
| **Separation of storage and compute** | Store data cheaply once; run many independent engines on it |
| **Speed of delivery** | Provision a warehouse in minutes |
| **Global reach and reliability** | Multiple regions and availability zones; built-in replication |
| **Security and compliance features** | IAM, encryption, audit logs, certifications |
| **Integrated ecosystem** | Ingestion, storage, processing, ML and BI services that work together |

Considerations: cost control, vendor lock-in, data residency/sovereignty laws, network egress fees, and the need for cloud skills.

### 14.3 AWS Data Engineering Ecosystem

```mermaid
flowchart LR
    SRC["Apps, DBs,<br/>IoT, logs"] --> KIN["Amazon Kinesis<br/>Data Streams /<br/>Data Firehose"]
    SRC --> DMS["AWS DMS<br/>(DB migration / CDC)"]
    KIN --> S3[("Amazon S3<br/>data lake")]
    DMS --> S3
    S3 --> GLUE["AWS Glue<br/>crawlers, Data Catalog,<br/>Spark ETL jobs"]
    GLUE --> S3
    GLUE --> CAT[("Glue Data Catalog")]
    CAT --> ATH["Amazon Athena<br/>serverless SQL"]
    S3 --> RS[("Amazon Redshift<br/>warehouse")]
    CAT --> RS
    RS --> QS["Amazon QuickSight /<br/>Power BI / Tableau"]
    ATH --> QS
    MWAA["Amazon MWAA<br/>(managed Airflow)"] -.-> GLUE
```

| Service | Purpose | Key points |
|---|---|---|
| **Amazon S3** | Object storage / data lake | Buckets and keys; storage classes (Standard, Intelligent-Tiering, Standard-IA, Glacier tiers); lifecycle rules; versioning; event notifications |
| **AWS Glue** | Serverless data integration | **Data Catalog** (central metadata store, Hive-compatible), **crawlers** (infer schemas from data in S3), **ETL jobs** (Apache Spark or Python shell), Glue Studio (visual), Glue Data Quality, DataBrew (no-code preparation) |
| **Amazon Redshift** | Cloud data warehouse | Columnar MPP; provisioned clusters (RA3 nodes with managed storage) or **Redshift Serverless**; **Redshift Spectrum** queries data in S3; distribution and sort keys; zero-ETL integrations |
| **Amazon Kinesis** | Real-time streaming | **Kinesis Data Streams** (shards, retention, replay; similar role to Kafka), **Amazon Data Firehose** (formerly Kinesis Data Firehose: managed delivery to S3, Redshift, OpenSearch), Kinesis Video Streams |
| Others | | Amazon MSK (managed Kafka), Amazon EMR (managed Spark/Hadoop), Athena (serverless SQL on S3), Lake Formation (lake permissions), MWAA (managed Airflow), Step Functions, Lambda, QuickSight |

```python
# Glue PySpark job (simplified)
import sys
from awsglue.context import GlueContext
from pyspark.context import SparkContext

glue = GlueContext(SparkContext.getOrCreate())
dyf = glue.create_dynamic_frame.from_catalog(database="raw", table_name="bookings")
df = dyf.toDF().filter("status = 'confirmed'")
df.write.mode("overwrite").partitionBy("dt").parquet("s3://company-datalake/silver/bookings/")
```

### 14.4 Azure Data Engineering Ecosystem

```mermaid
flowchart LR
    SRC["Apps, DBs,<br/>IoT, logs"] --> EH["Azure Event Hubs<br/>(Kafka-compatible)"]
    SRC --> ADF["Azure Data Factory<br/>pipelines, copy activity,<br/>data flows"]
    EH --> ADLS[("Azure Data Lake<br/>Storage Gen2")]
    ADF --> ADLS
    ADLS --> SYN["Azure Synapse Analytics<br/>SQL pools + Spark pools"]
    ADLS --> DBX["Azure Databricks"]
    SYN --> PBI["Power BI"]
    DBX --> PBI
    PUR["Microsoft Purview<br/>governance, catalog"] -.-> ADLS
```

| Service | Purpose | Key points |
|---|---|---|
| **Azure Data Lake Storage Gen2 (ADLS)** | Data lake storage | Built on Blob Storage with a **hierarchical namespace** (true directories, atomic renames, POSIX ACLs) for analytics performance; hot/cool/cold/archive tiers |
| **Azure Data Factory (ADF)** | Cloud ETL/ELT and orchestration | **Pipelines** of **activities** (Copy, Data Flow, Databricks notebook, stored procedure); **linked services** (connections); **datasets**; **triggers** (schedule, tumbling window, storage event); **integration runtime** (Azure, self-hosted for on-premises sources); 90+ connectors |
| **Azure Synapse Analytics** | Unified analytics | Dedicated SQL pools (MPP warehouse, formerly SQL Data Warehouse), serverless SQL pools (query files in the lake), Apache Spark pools, Synapse pipelines (ADF engine) |
| **Azure Event Hubs** | Big data streaming ingestion | Partitions, consumer groups, retention, Capture (auto-save to ADLS); **supports the Kafka protocol**, so Kafka clients can connect directly |
| Others | | Azure Databricks, Azure Stream Analytics, Azure IoT Hub, Microsoft Purview, Power BI |

> **Note:** Microsoft now promotes **Microsoft Fabric** (with OneLake, a lake-centric SaaS analytics platform) as its unified analytics offering, and many Synapse capabilities are available there. Synapse remains widely used and frequently appears in syllabi and exams.

### 14.5 Google Cloud Ecosystem

```mermaid
flowchart LR
    SRC["Apps, DBs,<br/>IoT, logs"] --> PS["Pub/Sub<br/>global messaging"]
    PS --> DF["Dataflow<br/>(Apache Beam:<br/>batch + streaming)"]
    SRC --> GCS[("Cloud Storage<br/>data lake")]
    DF --> BQ[("BigQuery<br/>serverless warehouse")]
    DF --> GCS
    GCS --> BQ
    BQ --> LK["Looker / Looker Studio"]
    COMP["Cloud Composer<br/>(managed Airflow)"] -.-> DF
```

| Service | Purpose | Key points |
|---|---|---|
| **Cloud Storage (GCS)** | Object storage / data lake | Buckets; Standard, Nearline, Coldline, Archive classes; strong global consistency |
| **BigQuery** | Serverless, columnar data warehouse | No servers to manage; separates storage and compute; Dremel-based execution with "slots"; on-demand (pay per data scanned) or capacity pricing; partitioned and clustered tables; BigQuery ML; external/BigLake tables over GCS |
| **Dataflow** | Managed batch and stream processing | Runs **Apache Beam** pipelines (one programming model for batch and streaming); autoscaling; windows, watermarks, triggers |
| **Pub/Sub** | Global, serverless messaging / event ingestion | Topics and subscriptions (push or pull); at-least-once delivery (exactly-once option); auto-scaling |
| Others | | Dataproc (managed Spark/Hadoop), Cloud Composer (managed Airflow), Datastream (CDC), Dataplex (governance), Looker |

```sql
-- BigQuery: partitioned and clustered table; queries filtered by date scan only matching partitions
CREATE TABLE analytics.fact_bookings
PARTITION BY DATE(checkin_ts)
CLUSTER BY city
AS SELECT * FROM staging.bookings;

SELECT city, SUM(amount) AS revenue
FROM analytics.fact_bookings
WHERE DATE(checkin_ts) BETWEEN '2026-12-01' AND '2026-12-13'
GROUP BY city;
```

### 14.6 Cross-Cloud Service Mapping

| Capability | AWS | Azure | Google Cloud |
|---|---|---|---|
| Object storage / lake | S3 | Blob Storage / ADLS Gen2 | Cloud Storage |
| Data warehouse | Redshift | Synapse dedicated SQL pool / Fabric Warehouse | BigQuery |
| Serverless SQL on lake | Athena | Synapse serverless SQL | BigQuery external / BigLake tables |
| ETL / data integration | Glue | Data Factory | Dataflow, Data Fusion |
| Streaming ingestion | Kinesis Data Streams, MSK | Event Hubs | Pub/Sub |
| Stream processing | Managed Service for Apache Flink, Kinesis | Stream Analytics | Dataflow |
| Managed Spark | EMR, Glue | Databricks, Synapse Spark | Dataproc |
| Managed Airflow | MWAA | Data Factory managed Airflow | Cloud Composer |
| Catalog / governance | Glue Data Catalog, Lake Formation | Microsoft Purview | Dataplex |
| CDC | DMS | Data Factory CDC | Datastream |
| BI | QuickSight | Power BI | Looker |
| Serverless functions | Lambda | Azure Functions | Cloud Run functions |

### 14.7 Serverless Data Processing

**Serverless** means you run code or queries without provisioning or managing servers; the platform scales automatically and you pay per use.

| Serverless option | Example |
|---|---|
| Functions (event-driven) | AWS Lambda triggered when a file lands in S3 to start ingestion |
| Serverless SQL | Athena, BigQuery, Synapse serverless SQL |
| Serverless ETL | AWS Glue jobs, Dataflow, Azure Data Factory |
| Serverless streaming | Pub/Sub, Data Firehose |
| Serverless warehouses | Redshift Serverless, Snowflake (auto-suspend/resume) |

| Advantages | Limitations |
|---|---|
| No servers to manage; automatic scaling | Cold-start latency |
| Pay only for usage; ideal for spiky workloads | Time and memory limits (e.g., function timeouts) |
| Fast to build | Costs can surprise at very high, steady volumes |
| Built-in high availability | Less control; harder local testing; vendor lock-in |

```python
# AWS Lambda: triggered by an S3 "ObjectCreated" event; starts a Glue job for the new file
import boto3
glue = boto3.client("glue")

def handler(event, context):
    for record in event["Records"]:
        key = record["s3"]["object"]["key"]
        glue.start_job_run(JobName="clean_bookings", Arguments={"--input_key": key})
    return {"status": "started"}
```

### 14.8 Cloud Storage and Compute Separation

In traditional Hadoop and early warehouses, storage and compute lived on the same nodes: to get more storage you had to buy more compute and vice versa. Cloud platforms **separate** them.

```mermaid
flowchart TB
    subgraph C["Compute (independent, elastic, pay while running)"]
        C1["ETL cluster<br/>large, runs 1 h nightly"]
        C2["BI warehouse<br/>medium, business hours"]
        C3["Data science<br/>notebooks, on demand"]
    end
    subgraph S["Shared storage (cheap, durable, pay per GB)"]
        ST[("Object storage / managed storage<br/>single copy of the data")]
    end
    C1 --> ST
    C2 --> ST
    C3 --> ST
```

| Benefit | Example |
|---|---|
| Scale each independently | Store 500 TB but use a small cluster most of the day |
| Workload isolation | ETL and BI run on separate compute without slowing each other |
| Pay for compute only when used | Auto-suspend a Snowflake warehouse after 5 idle minutes |
| Many engines on one copy of data | Spark, Trino and Snowflake all read the same Iceberg tables |

Trade-off: data travels over the network from storage to compute, so engines rely on caching, columnar formats and pruning to stay fast.

### 14.9 Basic Cloud Cost Considerations

| Cost driver | Tips to control it |
|---|---|
| **Storage** (per GB-month) | Lifecycle policies to cooler/archive tiers; delete temporary data; compress (Parquet + zstd/snappy); avoid many copies |
| **Compute** (per second/hour, DPUs, slots, credits) | Right-size clusters; autoscaling; auto-suspend; spot/preemptible instances for fault-tolerant batch jobs; reserved/committed-use discounts for steady loads |
| **Query scanning** (per TB scanned in Athena/BigQuery on-demand) | Partition and cluster tables; select only needed columns (never `SELECT *` on big tables); use columnar formats; materialize common aggregates |
| **Data transfer / egress** | Keep compute in the same region as storage; minimize cross-region and internet egress; compress transfers |
| **Streaming** (shards, throughput units, partitions) | Size to actual throughput; tune retention |
| **Requests / API calls** | Avoid millions of tiny files (also slows queries); batch small writes |
| **Idle resources** | Shut down development clusters; tag resources and review bills; budgets and alerts |

**Worked example (illustrative prices — always check the current price list):**

A table holds 10 TB of booking events. An analyst runs a query 20 times a day on an engine that charges an illustrative **$6 per TB scanned**.

| Design | Data scanned per query | Daily cost | Monthly cost (30 days) |
|---|---|---|---|
| CSV, no partitions, `SELECT *` | 10 TB | 20 × 10 × $6 = $1,200 | $36,000 |
| Parquet (only 3 of 50 columns read, compression) | ≈ 0.3 TB | 20 × 0.3 × $6 = $36 | $1,080 |
| Parquet + partitioned by date, query filters 1 month of 24 | ≈ 0.0125 TB | 20 × 0.0125 × $6 = $1.50 | $45 |

The same question costs about **800 times less** with good file formats and partitioning. Good data engineering is directly visible on the cloud bill.

Practices sometimes grouped as **FinOps**: cost visibility (tagging, dashboards), accountability per team, budgets and alerts, and continuous optimization.

---

## 15. Quick Revision Sheet and Glossary

### 15.1 Key Comparisons at a Glance

| Pair | First | Second |
|---|---|---|
| Data engineer vs. data scientist | Builds pipelines and platforms | Builds models and insights |
| Structured vs. semi-structured vs. unstructured | Tables with fixed schema / JSON, XML, logs / images, video, text | |
| Row vs. column storage | OLTP: whole rows, fast writes | OLAP: few columns, fast scans, better compression |
| OLTP vs. OLAP | Transactions, normalized, current | Analysis, denormalized, historical |
| Warehouse vs. lake vs. lakehouse | Structured, schema-on-write / raw, any format, schema-on-read / lake + ACID tables | |
| Schema-on-write vs. schema-on-read | Validate before storing | Apply structure when querying |
| ETL vs. ELT | Transform before loading | Load raw, transform in the warehouse |
| Full vs. incremental extraction | Whole table each run | Only changes (watermark or CDC) |
| Batch vs. stream | Bounded, high latency, simpler | Unbounded, low latency, stateful |
| Micro-batch vs. true streaming | Small batches (seconds), Spark | Record at a time (ms), Flink |
| Message queue vs. event stream | Consume and delete | Durable, replayable log |
| Lambda vs. Kappa | Batch + speed layers | Stream only, replay for reprocessing |
| Orchestration vs. processing | When and in what order | The actual computation |
| Star vs. snowflake schema | Denormalized dimensions | Normalized dimensions |
| SCD Type 1 vs. Type 2 | Overwrite | New row per change, full history |
| Normalization vs. denormalization | Integrity, OLTP | Read speed, analytics |
| Vertical vs. horizontal scaling | Bigger machine | More machines |
| Partitioning vs. sharding | Split a table within a system | Split data across servers |
| MQTT vs. Kafka | Lightweight device protocol | Durable streaming backbone |
| Masking vs. hashing vs. tokenization vs. encryption | Hide / one-way / reversible via vault / reversible via key | |

### 15.2 Glossary

| Term | Definition |
|---|---|
| **ACID** | Atomicity, Consistency, Isolation, Durability: guarantees of reliable transactions |
| **Backfill** | Running a pipeline for past periods |
| **Bronze / silver / gold** | Raw / cleaned / business-ready layers (medallion architecture) |
| **CDC** | Change Data Capture: capturing inserts, updates and deletes from a database |
| **Checkpoint** | Saved progress/state allowing a job to resume after failure |
| **Consumer lag** | How far a Kafka consumer is behind the latest messages |
| **DAG** | Directed Acyclic Graph: tasks and dependencies without cycles |
| **Data contract** | Agreement between data producers and consumers on schema, semantics and quality |
| **Data lineage** | The path data takes from source to consumption |
| **Data mart** | Subject-specific subset of a warehouse (e.g., finance mart) |
| **Data observability** | Monitoring freshness, volume, schema, distribution and lineage of data |
| **Data swamp** | An ungoverned data lake that nobody trusts |
| **Dead-letter queue** | Where unprocessable messages are sent for later inspection |
| **Dimension table** | Descriptive attributes (who, what, where, when) |
| **Event time** | When an event actually happened (vs. processing time) |
| **Exactly-once** | Each event affects the result once, despite retries |
| **Fact table** | Numeric measures of a business process with keys to dimensions |
| **Grain** | What one row of a fact table represents |
| **Idempotency** | Running an operation multiple times gives the same result |
| **Late data** | Events arriving after their time window was expected to be complete |
| **MPP** | Massively Parallel Processing (shared-nothing nodes working in parallel) |
| **Offset** | Position of a message within a Kafka partition |
| **Partition pruning** | Skipping partitions that cannot match a query filter |
| **Predicate pushdown** | Applying filters at the storage level to read less data |
| **Reverse ETL** | Sending modeled warehouse data back into operational tools (CRM, ads) |
| **Schema drift / evolution** | Changes in the structure of incoming data |
| **Shuffle** | Redistributing data across the network by key (Spark, MapReduce) |
| **Small files problem** | Too many tiny files slow down storage listing and queries |
| **Surrogate key** | System-generated key in a dimension (independent of business keys) |
| **Watermark (streaming)** | Threshold on event time telling the engine when a window can be closed |
| **Watermark (incremental load)** | Last loaded value (e.g., max `updated_at`) used to extract only new data |
| **Window** | Grouping of streaming events by time: tumbling, sliding, session |

### 15.3 Quick Revision Points (25)

1. Data engineering builds the systems that collect, store, transform and serve data reliably.
2. Lifecycle (Reis and Housley): generation → ingestion → storage → transformation → serving, with undercurrents of security, data management, DataOps, architecture, orchestration and software engineering.
3. The 3 Vs (Laney, 2001): volume, velocity, variety; plus veracity and value.
4. Structured data has a fixed schema; JSON/XML/logs are semi-structured; images, audio, video and free text are unstructured.
5. Avro is a row-based binary format with schema evolution (good for Kafka); Parquet and ORC are columnar (good for analytics).
6. Modern architecture layers: ingestion → storage → processing/transformation → serving, with orchestration and governance across them.
7. Medallion architecture: bronze (raw), silver (clean), gold (business-ready).
8. Lambda = batch + speed layers; Kappa = streaming only with replay.
9. OLTP = many small transactions on normalized row stores; OLAP = large scans on denormalized columnar stores.
10. A lakehouse adds ACID tables (Delta, Iceberg, Hudi) on top of a data lake's open files.
11. Object storage (S3, ADLS, GCS) is the foundation of cloud data lakes.
12. Parquet speed comes from column pruning, predicate pushdown (row-group statistics) and compression.
13. Partition by frequently filtered, low-cardinality columns (usually date); avoid the small files problem.
14. ETL transforms before loading; ELT loads raw data and transforms inside the warehouse (dbt).
15. Incremental loads use watermarks or CDC; log-based CDC (Debezium) also captures deletes.
16. Pipelines must be idempotent so retries and backfills do not create duplicates (MERGE, partition overwrite).
17. Retry transient errors with exponential backoff and jitter; send bad records to a dead-letter queue.
18. Kafka: topics split into partitions; ordering only within a partition; consumer groups share partitions; Kafka 4.0 removed ZooKeeper (KRaft only).
19. Spark: driver + executors; lazy transformations, actions trigger jobs; wide transformations cause shuffles.
20. Flink: true streaming with event time, watermarks, windows, state and exactly-once checkpoints.
21. Airflow (Airbnb, 2014) defines DAGs in Python; scheduler, executor, workers and metadata DB; Airflow 3 (2025) added DAG versioning and asset-aware scheduling.
22. Star schema: one fact table with denormalized dimensions; SCD Type 2 keeps full history with new rows.
23. Data quality dimensions: accuracy, completeness, consistency, validity, uniqueness, timeliness.
24. MapReduce: map → shuffle/sort → reduce; Spark improves on it with in-memory processing.
25. Cloud platforms separate storage and compute; partitioning and columnar formats reduce both query time and cost.

---

*End of notes.*

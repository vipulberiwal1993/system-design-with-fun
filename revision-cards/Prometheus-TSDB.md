# Prometheus TSDB (3.x): Series-Grouped Time-Series Storage

**Category:** Database | **Type:** Time-Series DB (TSDB) | **Best For:** High-ingest metric scraping, label-filtered time-range queries, and aggregations

## 0. The Story (read this first)

> **Problem:** Metrics from thousands of servers arrive interleaved by time. Storing them in arrival order scatters each series across many disk pages, making time-range queries waste I/O.
> **Core idea:** Log raw arrivals sequentially to a WAL, regroup samples in RAM by **series** (unique label set) inside a **Head** buffer, and flush immutable **~2h blocks** where each series' compressed chunks sit together behind an inverted index.
> **So it's great at:** Fast sequential writes, skipping whole blocks and chunks by time range, and reading only a matching series' neighboring chunks with tight XOR/delta-of-delta compression.
> **But it struggles with:** **High cardinality** and **series churn** — every unique series consumes RAM, index entries, WAL replay time, and yields shorter, poorly compressed chunks.
> **So it copes by:** Memory-mapping full head chunks to `chunks_head/`, compacting small blocks into larger immutable blocks, monitoring `prometheus_tsdb_head_series`, and blocking bad labels with `metric_relabel_configs` and `sample_limit`.

**Memory chain:** Interleaved scrape → WAL + Head (by series) → `chunks_head/` → ~2h immutable block → Postings intersect → Neighboring XOR chunks

**Analogy:** Sorting mixed incoming mail into per-recipient cubbies before bundling two-hour archives — stops being true because PromQL queries also read live RAM cubbies and merge them with archived blocks on the fly.

## 1. Identity & Mental Model

| Dimension | Detail |
| :--- | :--- |
| **Core Function** | Embedded local TSDB storing numeric time-series samples for fast time-range filtering and PromQL aggregation. |
| **Data / Execution Model** | **Series-oriented** (not columnar): unique label set (with `__name__`) → time-ordered `(timestamp_ms, float64)` chunks. General TSDBs often separate measurements, tags, and fields ⚠️. |
| **Access / Trigger Pattern** | Pull-based metric scrapes on write ➕; time-window + label-matcher PromQL queries and aggregations on read. |
| **Sweet-Spot Workload** | Append-only, roughly time-ordered metrics requiring both **time locality** (colocated by time) and **series locality** (related points stored together). |

## 2. Internal Architecture & Data Path

### 2.1 Data Model & Key Design

A time-series data model must satisfy two access principles: **time locality** (colocate data by time) and **series locality** (store points for the same series together), because queries ask for a subset of series over a time range.

**General TSDB terminology (line-protocol style ⚠️):**
- **Measurements / metrics:** logical table-like names (e.g., `"cpu_usage"`, `"memory"`).
- **Tags:** indexed metadata for filtering (e.g., `host="server-1"`, `region="us-west"`). Tags are crucial because they are indexed.
- **Fields:** actual measured values (e.g., `value=45.2`).
- **Timestamps:** when the measurement was taken.

```text
cpu_usage,host=server-1,region=us-west value=45.2 1699999200000000000
└─────────────────────────────────────┘ └────────┘ └─────────────────┘
        measurement + tags               field          timestamp
```

**Prometheus TSDB (3.x) model:** A time series is one unique set of labels, and the metric name is itself a label (`__name__`). Sample dataset (all at `1699999200000` ms; IDs are on-disk block series IDs):

| ID | Series | Value |
| :--- | :--- | ---: |
| 6 | `cpu_usage{host="server-1",region="us-east"}` | 38.5 |
| 8 | `cpu_usage{host="server-1",region="us-west"}` | 45.2 |
| 10 | `cpu_usage{host="server-2",region="us-west"}` | 67.3 |
| 12 | `memory_usage{host="server-1",region="us-west"}` | 72.5 |
| 14 | `memory_usage{host="server-2",region="us-east"}` | 84.1 |

### 2.2 Components & Paths

| Component | Mechanism | Why It Matters |
| :--- | :--- | :--- |
| **Time Partitioning** | Time-based immutable **~2h blocks** (`meta.json`, `index`, `chunks/000001`, `tombstones`). | Queries prune entire blocks outside the requested time range without touching them. |
| **Storage Engine** | WAL + RAM **Head** + `chunks_head/` + immutable blocks with postings lists (no SSTable Bloom filters; contrasts with general LSM-based TSDB note ⚠️). | Groups interleaved arrivals by series before disk persistence, keeping reads sequential per series. |
| **Write / Ingress Path** | Scrape → append **WAL** (arrival order) → **Head appender** routes by label set into per-series RAM chunk → mmap full chunks to `chunks_head/`. | Sequential WAL gives durability; in-memory grouping avoids scattered disk writes. |
| **Read / Egress Path** | Parse matchers → pick Head + overlapping blocks → intersect **postings** → read series entry → skip out-of-range chunks → decode & merge → PromQL. | Inverted index avoids full scans; time bounds skip chunks; `mmap` loads only touched OS pages. |
| **Background Work** | Head compaction (~2h) writes immutable block ordered by series then time; later compaction merges blocks; `tombstones` mark deletes. | Places each series' chunks adjacent on disk, trading extra write amplification for cheap reads. |

### 2.3 Picture

```mermaid
flowchart LR
    Scrape["Scrape Target"] -->|"1. append sample"| Appender["Head Appender"]
    Appender -->|"2a. arrival-order log"| WAL["WAL"]
    Appender -->|"2b. route by label set"| Head["Head (RAM memSeries)"]
    Head -->|"3. mmap full chunks"| ChunksHead["chunks_head/"]
    ChunksHead -->|"4. compact (~2h) by series"| Block["Immutable Block"]
    Block -->|"5. merge into larger blocks"| Compactor["Compactor"]

    PromQL["PromQL Query"] -->|"6. matchers + time range"| Head
    PromQL -->|"7. intersect postings"| Index["Block Index (symbols, postings, series)"]
    Index -->|"8. chunk ref (mint/maxt)"| Chunks["chunks/000001 (XOR chunks)"]
    Chunks -->|"9. decode + merge with Head"| PromQL
```

### 2.4 Deep Dives

#### On-Disk Block Layout & Index Internals
- **Why:** A block is a **directory for a time range** holding many series (not a single disk page). Keeping metadata, index, compressed samples, and delete markers separate lets queries prune fast and map files directly with `mmap`.
- **How (`<block>/` layout):**
  ```text
  <block>/
  ├── meta.json       time range, stats
  ├── index           symbols, series, postings
  ├── chunks/000001   compressed samples
  └── tombstones      deletion markers
  ```
- **Symbol table:** Stores each unique string (`host`, `server-1`, ...) once per block index; series entries reference strings by integer ID to shrink index size.
- **Inverted index (postings):** Maps each `label=value` pair to a sorted list of series IDs. For the sample dataset:
  ```text
  __name__=cpu_usage     → [6, 8, 10]
  __name__=memory_usage  → [12, 14]
  host=server-1          → [6, 8, 12]
  host=server-2          → [10, 14]
  region=us-east         → [6, 14]
  region=us-west         → [8, 10, 12]
  ```
- **Series entry:** Stores the series' labels plus each chunk's `mint`, `maxt`, and `ref`. Series IDs map directly to byte offsets (`byte offset = ID × 16`, e.g., `8 × 16 = 128` because entries are 16-byte aligned ➕). The **Head** works the same way using an in-memory postings map and its own series refs.
- **Cost:** Every new series adds a series entry plus one postings entry per label, so index size grows directly with cardinality.

#### Chunk Storage & XOR / Delta-of-Delta Compression
- **Why:** Storing raw 64-bit timestamps and 64-bit floats wastes memory and disk I/O. Grouping ~120 consecutive samples of **one series** into a single chunk makes timestamps and values highly predictable.
- **How (chunk layout):** Each chunk holds samples for one series (typically ~120 samples) in `[length][encoding][sample count + data][CRC32]` format. A chunk reference encodes `segment number << 32 | byte offset`.
  ```text
  chunks/000001
  offset  8   series 6   38.5
  offset 30   series 8   45.2   ◄── chunk ref = 30
  offset 52   series 10  67.3
  offset 74   series 12  72.5
  offset 96   series 14  84.1
  ```
- **Compression (XOR encoding, default):** Timestamps use **delta-of-delta** — with a steady 15s scrape, the change in gap is `0` and costs **1 bit**. Values are **XORed** with the previous value — an unchanged value costs **1 bit**; otherwise mostly the changed bits are stored. Illustrative timestamps:

  | Time | Delta | Delta-of-delta | Stored |
  | :--- | :--- | :--- | :--- |
  | T | – | – | full timestamp |
  | T+15s | 15s | – | the delta |
  | T+30s | 15s | 0 | 1 bit |
  | T+45s | 15s | 0 | 1 bit |

- **Cost:** Many short-lived series produce under-filled chunks, losing the amortization of the first sample and degrading compression ratio.

#### End-to-End Read Flow & Aggregation Walkthrough
- **Why:** Combining inverted-index intersection with time-range pruning lets PromQL read only the exact chunks needed.
- **How — point/series query (`cpu_usage{host="server-1",region="us-west"}`):**
  ```text
  1. Parse into matchers
       __name__="cpu_usage", host="server-1", region="us-west"
  2. Pick the Head and blocks that overlap the time range
  3. Fetch postings (per block)
       name   [6, 8, 10]
       host   [6, 8, 12]
       region [8, 10, 12]
  4. Intersect → [8]
  5. Read series entry (byte offset = 8 × 16 = 128)
       → labels + chunk {mint, maxt, ref=30}
  6. Skip chunks outside the time range
  7. Read chunk at offset 30 and decode → (1699999200000, 45.2)
  8. Merge results from Head and blocks, then run PromQL
  ```
- **Why it is fast:** Index jumps straight to matching series (no full scan), time bounds skip whole blocks and chunks, and `mmap` loads only touched pages.
- **Aggregation examples:**
  - `sum by (region) (cpu_usage)` selects series `6, 8, 10` → `us-east = 38.5`, `us-west = 45.2 + 67.3 = 112.5`.
  - Average CPU for `region=us-west, env=prod`: `region=us-west` → `[S1, S2]`, `env=prod` → `[S1, S2, S3]` → intersect `[S1, S2]` → keep overlapping blocks/chunks → read & decode those chunks (plus Head for recent data) → average.
- **Cost:** If a query matches almost every series, grouping saves far less I/O, and decoding many chunks increases CPU time.

#### Why a TSDB Reads Less Than Postgres
- **Why:** **Arrival order is good for writing but bad for reading.** When thousands of servers emit interleaved metrics (`S1 S2 S3 | S1 S2 S3 | S1 S2 S3`), a plain Postgres table keeps rows roughly in arrival order while a TSDB regroups them by series before persisting blocks.
- **How Postgres stores data:** The table (**heap**) is a file of **8 KB pages** holding many rows. Append-only rows fill pages roughly in arrival order (not guaranteed — Postgres can place a row in any page with free space). A B-tree **index** is a separate sorted structure whose entries point to `(page, slot)`. Creating an index **does not move rows** — it orders pointers, making rows quick to find but not necessarily cheap to fetch:
  ```text
  INDEX (logical: sorted by series, time)     HEAP (physical: as written)

  S1 t1 ──► (page 1, slot 1)                  page 1: [S1 t1][S2 t1][S3 t1]
  S1 t2 ──► (page 2, slot 1)                  page 2: [S1 t2][S2 t2][S3 t2]
  S1 t3 ──► (page 3, slot 1)                  page 3: [S1 t3][S2 t3][S3 t3]
  S2 t1 ──► (page 1, slot 2)
  ```
  Querying `S1` reads pages 1, 2, and 3 (scattered reads). *Exceptions:* an **index-only scan** can avoid much of the heap, and `CLUSTER` rewrites the heap in index order once without maintaining that order afterwards.
- **How the Prometheus Head appender fixes it:** The appender logs to the WAL in arrival order and routes samples by label set into per-series RAM chunks (**grouping, not sorting** — time order is already there because samples normally arrive in time order). Full chunks flush to `chunks_head/` (one series per chunk, chunks still mixed). Head compaction (~2h) writes a block with each series' chunks placed next to each other, ordered by series then time:
  ```text
  arrives:  S1 S2 S3 | S1 S2 S3 | S1 S2 S3
                     │
            ┌────────▼────────┐
            │  HEAD APPENDER  │ ── logs to WAL (arrival order, for recovery)
            └────────┬────────┘
                     │ route by series (label set)
       ┌─────────────┼─────────────┐
       ▼             ▼             ▼
    S1 buffer     S2 buffer     S3 buffer        RAM, one open chunk each
    t1 t2 t3      t1 t2 t3      t1 t2 t3
       │             │             │
       └─────── full chunks ───────┘
                     ▼
    chunks_head/   [S2][S1][S3][S1]...           one series per chunk,
                     │                            chunks still mixed
                     │ head compaction (~2h)
                     ▼
    block          [S1 S1][S2 S2][S3 S3]         ordered by series, then time
  ```
- **Cost:** Holding an open chunk and `memSeries` in RAM for every active series makes memory scale with cardinality, and compaction rewrites data.

#### Cardinality & Series Churn
- **Why:** **Cardinality** is the number of unique series (5 in our dataset). Its upper bound is the product of label value counts, so adding a single unbounded label multiplies series count explosively:
  ```text
  cpu_usage:   2 hosts × 2 regions              =           4 possible (3 exist)
  real world:  1,000 hosts × 5 regions*         =       1,000 series (*1 region per host)
  + user_id (100,000 users)                     = up to 100,000,000 series

  1,000 hosts × 50 metrics                      =      50,000 series
  + user_id (10,000,000 users)                  = up to 500,000,000,000 (500B) series
  ```
- **Every series costs:** (1) **RAM** — its own `memSeries`, labels, and open chunk; (2) **Index size** — a series entry plus a postings entry per label; (3) **Query time** — longer postings lists and more chunks to decode; (4) **Restart time** — more WAL data to replay; (5) **Compression** — many short, poorly filled chunks compress worse than a few long series.
- **Series churn:** Ephemeral labels (such as pod names) keep changing, so new series continually appear even when the active count looks flat.
- **Mitigation:** Never use **user IDs, request IDs, emails, or raw URLs** as labels. Inspect with `prometheus_tsdb_head_series` or the UI **TSDB Status** page (cheaper on large servers than `topk(10, count by (__name__) ({__name__=~".+"}))`). Cap intake with `sample_limit` in scrape configs and drop bad labels with `metric_relabel_configs`.

## 3. Distributed Systems Guarantees

*Prometheus TSDB is a single-node local storage engine ➕; multi-node HA and horizontal scale sit above it ➕.*

| Dimension | Mechanism / Behavior |
| :--- | :--- |
| **Consistency Model** | Single-node reads merge the in-memory **Head** with immutable blocks; no distributed transactions or cross-node consensus ➕. |
| **Replication & Durability** | Samples append sequentially to the local **WAL** in arrival order for crash recovery; HA is achieved externally via redundant scrape pairs ➕. |
| **Ordering & Delivery** | Assumes samples normally arrive in **time order** per series (appender groups without sorting); Prometheus 3.x supports configurable out-of-order ingestion ➕. |
| **Scaling Profile** | Scales vertically per instance ➕; high cardinality is the primary bottleneck (RAM + WAL replay). Horizontal scale uses sharded scrapes or `remote_write` ➕. |

**When a node dies:**
1. Crash drops the in-memory **Head**; an HA peer (if running a redundant Prometheus pair) continues serving queries ➕.
2. Crashed node restarts, replays the **WAL** to rebuild uncompacted Head state, and reloads `chunks_head/` plus immutable blocks.
3. Restart duration scales with active series and uncompacted WAL size.

## 4. Failure Modes & Sharp Edges

| Failure / Anti-Pattern | What Happens | Mitigation / Tuning |
| :--- | :--- | :--- |
| **High cardinality explosion** | RAM OOMs (`memSeries`/open chunks), index bloats, queries slow, WAL replay stalls, compression drops. | Never put `user_id`, `request_id`, emails, or raw URLs in labels; enforce `sample_limit` and `metric_relabel_configs`. |
| **Series churn** | Ephemeral labels (e.g., pod names) constantly mint new series even if active count looks stable. | Drop or aggregate volatile labels via `metric_relabel_configs`; watch `prometheus_tsdb_head_series`. |
| **Expensive cardinality query** | `topk(10, count by (__name__) ({__name__=~".+"}))` scans all series and overloads large servers. | Use the **TSDB Status** page in the UI instead for cheap cardinality inspection. |
| **Compaction write amplification** | Samples are written to WAL, `chunks_head/`, ~2h blocks, and larger compacted blocks. | Provision disk IOPS and free disk headroom for block rewrites ➕. |
| **Full-series scan queries** | Query needing every series gains little from per-series chunk grouping and decodes everything. | Narrow label matchers or pre-compute hot aggregations with recording rules ➕. |

## 5. Real-World Proof & Benchmarks

| Reference / Context | Hard Numbers | Limits / Caveats |
| :--- | :--- | :--- |
| **Chunk density & compression** | ~**120 samples** per chunk; **1 bit** per steady timestamp (DoD = 0) and **1 bit** per unchanged value (XOR = 0). | Holds for steady scrape intervals (e.g., 15s) and long-lived series; degrades with short/churny series. |
| **Block compaction cadence** | Immutable block flushed from Head every **~2h**. | Later compacted into larger blocks; balances RAM/WAL size against read fan-out ➕. |
| **Postgres comparison baseline** | **8 KB** heap pages; scattered reads hit 1 page per interleaved time slice (e.g., 3 pages for 3 points of `S1`). | Naive heap layout; covering index `(region, env, ts) INCLUDE (value)` mitigates at moderate scale. |
| **Cardinality explosion math** | `1,000 hosts × 5 regions` = **1,000** → +100K `user_id` = up to **100M**; `1,000 × 50` = **50K** → +10M `user_id` = up to **500B**. | Upper bound is product of label value counts; actual count depends on label correlation (e.g., 1 host → 1 region). |

## 6. Core Tradeoff

| Gained (+) | Gave Up (−) | Because |
| :--- | :--- | :--- |
| **Far fewer pages read** | **RAM per active series** (`memSeries`, labels, open chunk) | Head appender buffers interleaved arrivals by series in memory before flushing. |
| **Sequential WAL writes** | **Write amplification** during compaction | Arrival-order WAL is rewritten into `chunks_head/`, ~2h blocks, and larger merged blocks. |
| **High XOR/DoD compression** | **Vulnerability to high cardinality & churn** | Per-series metadata and short, under-filled chunks destroy compression and inflate indexes. |

- **Use when:** You ingest high-rate, time-ordered numeric metrics and run label-filtered time-window queries or aggregations across many hosts.
- **Do NOT use when:** You need unbounded per-entity dimensions (`user_id`, `request_id`, emails, raw URLs) — use a log store, analytics DB, or relational DB instead ➕. At moderate scale, Postgres with a covering index on `(region, env, ts) INCLUDE (value)` can be enough.
- **Interview One-Liner:** *"Arrival order is good for writing but bad for reading: Postgres keeps rows near arrival order, while Prometheus buffers them by series in RAM and compacts them into indexed, compressed ~2h blocks."*
- **30-Second Answer:** *"Samples arrive interleaved. If stored that way, one series is spread over many pages, so reading it wastes I/O. Prometheus logs each sample to a WAL, then the Head appender collects it into a per-series chunk in memory. Compaction writes blocks with each series' chunks together. Queries use the inverted index to find series and read only their chunks. The cost is memory per series, which is why cardinality matters."*

## 7. In a Design Interview

| Aspect | What to Say |
| :--- | :--- |
| **Typical role** | Infrastructure & service metrics store powering real-time dashboards and alerting across thousands of servers. |
| **Pairs with** | Metric exporters upstream; Alertmanager/Grafana for alerts/UI; Thanos, Mimir, or Cortex via `remote_write` for long-term global queries ➕. |
| **Alternatives** | **Postgres** (covering index `(region, env, ts) INCLUDE (value)`) → wins at moderate scale or with relational joins; **LSM-based TSDBs** (InfluxDB/TSM) → different storage/query tradeoff ➕; **Columnar OLAP** (ClickHouse) → wins on high-cardinality event analytics ➕. |
| **Operations & cost** | RAM is the main cost driver (scales with active series). Monitor `prometheus_tsdb_head_series`, TSDB Status UI, and WAL replay time; guard with `sample_limit` and `metric_relabel_configs`. |
| **At 10x / multi-region** | Shard scrape targets across multiple Prometheus instances, run HA pairs per shard, and federate or ship blocks/samples to object-storage-backed Thanos/Mimir ➕. |

**Interview Traps to Avoid:**
- **"Postgres can't index this."** It can — a covering index on `(region, env, ts) INCLUDE (value)` works well at moderate scale.
- **"TSDBs are columnar."** Prometheus is **series-oriented**: timestamp and value sit together in a chunk.
- **"All TSDBs use LSM trees and Bloom filters."** Some designs do, but Prometheus uses a WAL, a Head, immutable blocks, and postings lists — with **no SSTable Bloom filters**.
- **"A block is a disk page."** A Prometheus block is a **directory for a time range** holding many series.
- **"A TSDB always reads less."** If a query needs every series, series-based grouping saves much less I/O.

## 8. Recall Triggers

| Question | Short Answer |
| :--- | :--- |
| Why not use a plain Postgres table? | Postgres stores rows in arrival order across 8 KB heap pages; a B-tree index orders pointers, not rows, causing scattered page reads. |
| Walk me through one write. | Scrape → append WAL (arrival order) → Head appender routes by label set into per-series RAM chunk → full chunks mmap to `chunks_head/` → ~2h compaction to immutable block. |
| Walk me through one read. | Parse matchers → pick Head + overlapping blocks → intersect postings → read series entry (`ID × 16`) → skip out-of-range chunks → decode XOR chunks → merge & evaluate PromQL. |
| What happens when a node dies? | RAM Head is lost; HA peer serves traffic ➕; node restarts, replays WAL, and reloads `chunks_head/` + immutable blocks (slow if cardinality is high). |
| What breaks first at 10x scale? | **Cardinality & series churn** exhaust RAM (`memSeries`/open chunks), bloat the index, slow queries, and stretch WAL replay time. |
| How can data be lost or duplicated? | Local disk loss without `remote_write`/HA peer loses unbacked blocks ➕; scrape retries or unaligned HA pairs can leave small gaps or duplicates ➕. |
| How does postings intersection reach raw bytes? | Intersected series ID gives series entry at `ID × 16`; entry lists chunks with `{mint, maxt, ref}`; `ref` (`segment << 32 \| offset`) points straight into `chunks/000001`. |
| When would you remove Prometheus or stick with Postgres? | Keep Postgres (with covering index `(region, env, ts) INCLUDE (value)`) at moderate metric scale; avoid Prometheus for unbounded user/request-level cardinality. |

## 9. Verify, Gaps & Parked Notes

- **Verify These:**
  - ⚠️ **LSM-based storage engine vs. Prometheus architecture:** Your top note lists `Storage Engine: LSM based`, while your bottom interview trap notes Prometheus uses a WAL, a Head, immutable blocks, and postings lists with no SSTable Bloom filters. *Clarification:* Several TSDBs (e.g., InfluxDB's TSM or Cassandra-backed stores) are LSM-based, and Prometheus shares LSM-inspired ideas (WAL, in-memory buffer, immutable on-disk files, compaction), but Prometheus TSDB is **not** a classic key-sorted LSM-tree with SSTables and Bloom filters.
  - ⚠️ **Data model terminology (general/InfluxDB vs. Prometheus 3.x):** Your top note uses InfluxDB-style line protocol (`measurement`, `tags`, `fields`, nanosecond timestamp `1699999200000000000`), whereas Prometheus 3.x models the metric name as a label (`__name__`), has no multi-field concept per series (each sample is a single float64, or native histogram in 3.x ➕), and uses millisecond timestamps (`1699999200000`).
- **Gaps to Study:** Retention policies (time/size) and tombstone compaction; Prometheus 3.x out-of-order ingestion (Write-Behind Log / WBL); native histograms; multi-level compaction tiers (2h → 6h → 18h...); downsampling and recording rules; `remote_write` and long-term stores (Thanos / Mimir / Cortex).
- **Parked Notes:** None — every fact, example, diagram, query, config, and trap from your notes is integrated above.

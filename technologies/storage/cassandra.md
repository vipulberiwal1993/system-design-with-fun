# Apache Cassandra: Leaderless Write-Heavy Wide-Column Store

**Category:** `Database` | **Type:** `Wide-Column / Distributed NoSQL` | **Best For:** `High-throughput writes, time-series, and horizontally scalable key/range lookups`

---

## 1. Identity & Mental Model

| Dimension | Detail |
| :--- | :--- |
| **Core Function** | Leaderless, horizontally scalable wide-column database built for high availability and fast writes |
| **Data / Execution Model** | Wide-column store; Primary Key = **Partition Key** (node placement) + **Clustering Key** (sort order within partition); conflicts resolved via **Last-Write-Wins (LWW)** |
| **Access / Trigger Pattern** | **Query-driven modeling** — tables are designed per application query rather than normalized (no joins) |
| **Sweet-Spot Workload** | Write-heavy, append-heavy, predictable partition-scoped reads requiring linear horizontal scale |

## 2. Internal Architecture & Data Path

| Component | Mechanism | Why It Matters |
| :--- | :--- | :--- |
| **Storage Engine** | **Log-Structured Merge-Tree (LSM-Tree)** | Converts random writes into sequential appends, enabling sub-millisecond writes |
| **Write Path** | **WAL (CommitLog)** → **Memtable** → flushed periodically to immutable **SSTables** | Fast sequential disk append + in-memory write; no in-place disk seeks |
| **Read Path** | **Memtable** → **Bloom Filters** & **SSTable Sparse Indexes** → read all relevant SSTables → merge by timestamp & tombstones | Newer SSTables may hold partial updates while older ones hold unchanged columns; merging reconstructs the full, latest partition |
| **Partitioning & Routing** | **Consistent Hashing** ring; any node acts as **Coordinator** and routes to owning replica nodes | No single master bottleneck; client can talk to any node |

```mermaid
flowchart LR
    Client["Client"] --> Coord["Any Node (Coordinator)"]
    Coord -->|"Route by Partition Key"| Replicas["Owning Replicas (Clockwise Ring)"]
    Replicas --> WAL["WAL (CommitLog)"]
    WAL --> Mem["Memtable"]
    Mem -->|"Periodic Flush"| SST["Immutable SSTables"]
    SST -->|"Background"| Compact["Compaction (Reduces Read Amp)"]
```

## 3. Distributed Systems Guarantees

| Dimension | Mechanism / Behavior |
| :--- | :--- |
| **Consistency Model** | **Eventual consistency** by default, **tunable per query via Quorum** (`R + W > RF` for strong consistency); LWW resolves concurrent write conflicts |
| **Replication & Durability** | Data replicated to **clockwise neighbor nodes** on the consistent hashing ring (Replication Factor `RF`); WAL ensures crash durability |
| **Coordination & Membership** | **Gossip protocol** — leaderless peer-to-peer; every node tracks cluster health, keyspaces, and token/partition ownership |
| **Scaling Profile** | Linear horizontal scaling by adding nodes to the hash ring (~1 TB/node typical baseline, can go higher) |

## 4. Failure Modes & Sharp Edges

| Failure / Anti-Pattern | What Happens | Mitigation / Tuning |
| :--- | :--- | :--- |
| **Read amplification** | Partition scattered across many SSTables causes slow reads | **Bloom filters** skip irrelevant SSTables; **compaction** merges SSTables periodically |
| **Tombstone buildup** | Heavy deletes/updates leave tombstones that must be scanned during read merge | Avoid queue-like delete patterns; tune compaction and `gc_grace_seconds` |
| **Bad partition key / Hot shard** | Traffic or unbounded data piles onto one partition/node | Bucket partition keys (e.g., `(channel_id, time_bucket)`) to keep partitions bounded |

## 5. Real-World Proof & Benchmarks

| Reference / Context | Hard Numbers / Schema | Operational Limits / Caveats |
| :--- | :--- | :--- |
| **Discord POC** | **Write latency:** `< 1 ms` (sub-millisecond); **Read latency:** single-digit ms; **Storage:** `~1 TB/node` (can scale higher); **Scale:** horizontally scalable | Compaction and JVM GC pauses can hurt tail latency at extreme scale (why Discord later moved to ScyllaDB). |
| **Slack / Chat Data Modeling (Channel Messages)** | **Table:** `messages_by_channel`<br>**Primary Key:** `((channel_id, bucket), message_id)` — `channel_id` (+ time bucket) as Partition Key; **Snowflake ID** as Clustering Key (`DESC`). | All messages for a channel live in one partition for fast range scans. Must add a time `bucket` (e.g., 10 days) to the partition key so active channels don't exceed the `~100 MB` partition limit. |
| **Slack / Chat Data Modeling (`@mentions` Feed)** | **Table:** `mentions_by_user`<br>**Primary Key:** `((user_id, bucket), ts)` (or Snowflake `message_id`) — `user_id` as Partition Key; `ts` as Clustering Key. | **Query-driven modeling:** `@mentions` span multiple channels, so a separate table is required to avoid cross-partition scans. Write synchronously to the channel table first, then fan out asynchronously (e.g., via Kafka) to `mentions_by_user` — eventual consistency tradeoff. |


## 6. Core Tradeoff

| Gained (+) | Gave Up (-) |
| :--- | :--- |
| Sub-millisecond writes and linear horizontal scalability | Ad-hoc queries, joins, and multi-row ACID transactions |
| Leaderless high availability (no single point of failure) | Read simplicity (must merge across Memtable + SSTables) and strict global ordering (LWW clock-skew risk) |

* **Do NOT use when:** You need ad-hoc queries, complex joins, frequent in-place deletes (queue workloads), or strict multi-row ACID transactions.
* **Interview One-Liner:** *"Pick Cassandra when you have massive write throughput and known query patterns that fit a partition + clustering key, and you want leaderless horizontal scale with tunable quorum consistency."*

## 7. Recall Triggers

| Question | Short Answer |
| :--- | :--- |
| Why not use PostgreSQL / MySQL? | Single-leader B-Tree storage hits write I/O and vertical-scaling ceilings far earlier than an LSM-based leaderless ring. |
| Why does a read check *all* relevant SSTables instead of just the newest? | Newer SSTables may contain only partial column/row updates; older SSTables hold unchanged data, so Cassandra merges them via timestamps and tombstones to rebuild the full partition. |
| How does a node serve a query if it doesn't own the data? | Any node acts as a Coordinator, uses Gossip ring metadata to forward the request to the clockwise replica nodes owning that partition key, waits for Quorum, and returns the merged result. |

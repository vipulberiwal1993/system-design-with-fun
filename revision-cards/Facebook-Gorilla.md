# Facebook Gorilla: In-Memory Time Series Database (TSDB)
**Source:** [Pelkonen et al., VLDB 2015](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf) | **Domain:** Monitoring / TSDB / Caching | **Patterns:** Write-Through Cache, Delta-of-Delta & XOR Compression, Multi-Region Replication

### 1. Problem & Scale
| Dimension | Details |
| :--- | :--- |
| **System** | In-memory TSDB acting as a write-through cache for the last 26 hours of monitoring data in front of HBase (ODS). |
| **Read/Write Profile** | Write-heavy ingestion; read latency critical for real-time dashboards & alerting (85%+ of queries hit the last 26 hrs). |
| **Scale Metrics** | **2B** unique time series · **700M** data points/min (~12M/sec) · **40K** peak QPS · **<1 ms** read latency · 2x YoY growth. |
| **Bottleneck / Trigger** | On-disk HBase queries were too slow during live outages/firefighting; existing disk-based TSDBs couldn't serve tens of millions of writes/sec with sub-ms reads. |

### 2. Design & Why
| Component | Design Choice | Why Chosen Over Alternative |
| :--- | :--- | :--- |
| **Timestamp Compression** | **Delta-of-delta encoding** (2-hour blocks) | Monitoring ticks arrive at regular intervals; ~96% of timestamps compress to a **single bit (`0`)**. |
| **Value Compression** | **XOR floating-point encoding** | Consecutive metrics change slightly; XORing yields leading/trailing zeros, saving space while staying lossless. |
| **In-Memory Structure** | **`TSmap`** (`std::unordered_map` + `std::vector` of shared ptrs) | $O(1)$ lookup per series *and* fast linear scans over all active series via RW locks. |
| **On-Disk Persistence** | **GlusterFS** (key list, complete 2-hr blocks, append-only logs) | Enables crash recovery & cold-start reloads without waiting on slow HBase scans. |

```mermaid
flowchart LR
    Hosts[Monitoring Agents] --> ODS[ODS Write Service]
    ODS --> G1[(Gorilla Region A)]
    ODS --> G2[(Gorilla Region B)]
    ODS --> HBase[(HBase - Long Term)]
    G1 --> GFS[(GlusterFS - Snapshots/Logs)]
```

### 3. Failure & Recovery
| Failure Mode | Detection | Recovery / Mitigation | Blast Radius Control |
| :--- | :--- | :--- | :--- |
| **Single-Host Crash** | Health check / routing layer | Reads fail over to healthy replica in another region; crashed host reloads state from **GlusterFS** logs/blocks. | **ShardMap** maps series keys to hosts; only owned shards are affected. |
| **Entire Region Outage** | Multi-region monitoring / DNS | Writes buffer or drop for dead region; reads shift to surviving region (2 non-colocated in-memory replicas). | Dual-region replication; no cross-region synchronous consensus blocking writes. |
| **Network Partition / Lag** | Heartbeat / write drop | Clients read from the **closest healthy Gorilla instance**; missing points in a gap are tolerated. | Recent writes are prioritized over consistency of older historical data. |

### 4. Claim & Evidence
| Metric | Before (HBase / On-Disk) | After (Gorilla In-Memory) | Unstated / Caveat |
| :--- | :--- | :--- | :--- |
| **Storage Size** | 16 bytes / data point | **1.37 bytes / point (12x reduction)** | Only holds 26 hrs in RAM; requires HBase for >26 hrs. |
| **Query Latency** | High (disk-bound) | **70x reduction** (<1 ms in-memory reads) | Decompression is offloaded to the client. |
| **Timestamp Size** | 64 bits raw | **1 bit** for ~96% of timestamps | Assumes mostly regular reporting intervals (e.g., 15–60s). |

### 5. Core Tradeoff *(Interview Gold)*
| Dimension | What They Gained | What They Gave Up (The Cost) |
| :--- | :--- | :--- |
| **Primary Tradeoff** | Sub-millisecond reads & 12x compression in RAM | **No ACID guarantees**; eventual/best-effort consistency across replicas. |
| **Data Model** | Minimal memory overhead & fast scans | Single string key + double float only (no tags, no SQL, no vector types). |
| **Availability vs. History** | Accepts writes & serves live outages | **Drops older data** on severe failures; not suitable as a source of truth. |

* **When NOT to use:** Billing/financial ledgers (needs ACID), ad-hoc analytical SQL queries, or rich multi-tag filtering at ingestion time.
* **Interview One-Liner:** *"Gorilla proves that for real-time observability, you can trade ACID guarantees and rich tag schemas for 12x in-memory compression (delta-of-delta + XOR) and AP-style dual-region availability."*

---

### Quick-Fire Recall (Flashcard Back)
| Prompt | Answer |
| :--- | :--- |
| **Why XOR instead of delta encoding for values?** | For IEEE-754 floats, close numbers share identical sign, exponent, and leading mantissa bits—XOR turns them into zeros. |
| **Why 2-hour block size?** | Balances compression ratio against data loss/recovery time; larger blocks yield diminishing compression gains. |
| **What happens if a host dies mid-write?** | Replicas serve live traffic; the host restarts, loads the last complete block + append-only log from GlusterFS, and catches up. |

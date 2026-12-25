# Facebook Gorilla: In-Memory Time Series Database (TSDB)
**Source:** [Pelkonen et al., VLDB 2015](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf) | **Domain:** Monitoring / TSDB / Caching | **Patterns:** Write-Through Cache, Delta-of-Delta & XOR Compression, Multi-Region Replication

## 1. Problem & Scale
| Dimension | Details |
| :--- | :--- |
| **System** | In-memory TSDB acting as a write-through cache for the last 26 hours of monitoring data in front of HBase (ODS). |
| **Read/Write Profile** | Write-heavy ingestion; read latency critical for real-time dashboards & alerting (85%+ of queries hit the last 26 hrs). |
| **Scale Metrics** | **2B** unique time series · **700M** data points/min (~12M/sec) · **40K** peak QPS · **<1 ms** read latency · 2x YoY growth. |
| **Bottleneck / Trigger** | On-disk HBase queries were too slow during live outages/firefighting; existing disk-based TSDBs couldn't serve tens of millions of writes/sec with sub-ms reads. |

## 2. Design & Why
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

## 3. Compression & Block Layout (Deep Dive)
Gorilla shrinks each `(timestamp, value)` data point by storing only **what changed**.

### 3.1 Timestamps: Delta-of-Delta
Metrics arrive at almost regular intervals, so the gap barely changes. The block starts at header time **10:00:00**.

**Step 1:** find each gap. **Step 2:** subtract the previous gap.

| Time | Gap (seconds) | DoD = gap − previous gap | Stored as | Bits |
| :--- | :--- | :--- | :--- | ---: |
| 10:01:02 | 62 (from header) | none | 62 | 14 |
| 10:02:02 | 60 | 60 − 62 = **−2** | `10` + (−2) | 9 |
| 10:03:02 | 60 | 60 − 60 = **0** | `0` | 1 |
| 10:04:04 | 62 | 62 − 60 = **+2** | `10` + (+2) | 9 |
| 10:05:02 | 58 | 58 − 62 = **−4** | `10` + (−4) | 9 |

**Total: 42 bits** instead of 320 (5 × 64).

The tag at the front tells the decoder how many bits follow:

| DoD | Tag + value bits | Total bits |
| :--- | :--- | ---: |
| 0 | `0` | 1 |
| −63 to 64 | `10` + 7 | 9 |
| −255 to 256 | `110` + 9 | 12 |
| −2047 to 2048 | `1110` + 12 | 16 |
| anything else | `1111` + 32 | 36 |

**Decode:** `new gap = old gap + DoD`, then `new time = old time + new gap`.

### 3.2 Values: XOR
XOR compares two numbers bit by bit: **same → 0, different → 1**. Similar values produce mostly zeros.

Values are 64-bit doubles. For these numbers only the first 16 bits matter; the other 48 are all zero.

```text
            positions 1-16
12        = 0100 0000 0010 1000
24        = 0100 0000 0011 1000
XOR       = 0000 0000 0001 0000   one 1, at position 12

24        = 0100 0000 0011 1000
15        = 0100 0000 0010 1110
XOR       = 0000 0000 0001 0110   1s span positions 12-15

15        = 0100 0000 0010 1110
12        = 0100 0000 0010 1000
XOR       = 0000 0000 0000 0110   1s span positions 14-15
```

The **window** is the stretch from the first `1` to the last `1`. Store only that:
* **Leading** = zeros before the window.
* **Length** = size of the window. It tells the decoder where this value ends.
* **Trailing** = `64 − leading − length`, so it is never stored.

| XOR result | Write |
| :--- | :--- |
| all zeros | `0` |
| fits inside the previous window | `10` + window bits |
| does not fit | `11` + leading (5 bits) + length (6 bits) + window bits |

Stream of values **12, 12, 24, 15, 12**:

| Value | Situation | Written | Bits |
| :--- | :--- | :--- | ---: |
| 12 | first value | raw double | 64 |
| 12 | XOR is zero | `0` | 1 |
| 24 | new window: leading 11, length 1 | `11 01011 000001 1` | 14 |
| 15 | does not fit: leading 11, length 4 | `11 01011 000100 1011` | 17 |
| 12 | fits previous window (12–15) | `10 0011` | 6 |

**Total: 102 bits** instead of 320.

**Decode:** rebuild the XOR (leading zeros, window bits, trailing zeros), then XOR it with the previous value.

### 3.3 Block Data Structure
Each series (for example `cpu.host1`) has one open block and several closed ones:

```text
hash map
 "cpu.host1" ──► [closed 08-10] [closed 10-12] [OPEN 12-14 ◄ append]
```

Inside a block, timestamps and values alternate in one bit stream:

```text
| header | gap1 | v1  | DoD2 | xor2 | DoD3 | xor3 | ...
|  64b   | 14b  | 64b |  9b  |  1b  |  1b  | 14b  |
```

For our 5 points:

```text
header 64 + timestamps 42 + values 102 = 208 bits
raw: 5 × (64 + 64)                     = 640 bits   (about 3x smaller)
```

On Facebook's production data the average was about **1.37 bytes per point**, down from 16.

### 3.4 Why 2-Hour Blocks?

```text
 time ──►
 [08-10]        [10-12]        [12-14]
 immutable      immutable      open, being written
```

* **Longer blocks compress better**, because the large first entry is shared by more points. Gains flatten after about 2 hours.
* **Longer blocks cost more to read**, because you must decode from the block's start to reach a point.
* **Closed blocks never change**, so they are simple to read, copy, and expire.

## 4. Read Path (Decoding a Query)

### 4.1 Find the Blocks
Query: `cpu.host1` from **10:02** to **10:04:30** (header time **10:00**).

```text
 QUERY
   │
   ▼
 hash map ──► "cpu.host1"
                   │
                   ▼
      [08-10]   [10-12]   [12-14 open]
         ✗         ✓           ✗
                   │
                   ▼
      send COMPRESSED bytes to client
                   │
                   ▼
      client decodes from block START
```

### 4.2 Decode One Point

```text
        read next bits
              │
   ┌──────────┴───────────┐
   ▼                      ▼
 TIME part             VALUE part
   │                      │
 read DoD              read control bits
   │                      │
 gap = old gap + DoD      ├─ 0  ─► same as previous value
   │                      ├─ 10 ─► read bits using OLD window ─┐
 time = old time + gap    └─ 11 ─► read leading, length,       │
                                   then window bits ───────────┤
                                                               ▼
                                              new value = old value XOR
```

### 4.3 Reading the Time Tag

```text
 0     ─► DoD = 0
 10    ─► read 7 bits
 110   ─► read 9 bits
 1110  ─► read 12 bits
 1111  ─► read 32 bits
```

### 4.4 Walk Through the Block

```text
 STORED BITS                                 DECODED              IN RANGE?

 header=10:00:00, gap=62, raw 12        ─►   10:01:02 → 12        no
        │
        ▼
 [10 1111110] [0]                       ─►   10:02:02 → 12        yes
   DoD −2, gap 60
        │
        ▼
 [0] [11 01011 000001 1]                ─►   10:03:02 → 24        yes
   DoD 0, gap 60
        │
        ▼
 [10 0000010] [11 01011 000100 1011]    ─►   10:04:04 → 15        yes
   DoD +2, gap 62
        │
        ▼
 [10 1111100] [10 0011]                 ─►   10:05:02 → 12        no, STOP
   DoD −4, gap 58
```

**Result:** `(10:02:02, 12)`, `(10:03:02, 24)`, `(10:04:04, 15)`

### 4.5 Remember

```text
 [p1] ─► [p2] ─► [p3] ─► [p4] ─► [p5]
 each point needs the one before it, so no jumping to the middle
```

## 5. Failure & Recovery
| Failure Mode | Detection | Recovery / Mitigation | Blast Radius Control |
| :--- | :--- | :--- | :--- |
| **Single-Host Crash** | Health check / routing layer | Reads fail over to healthy replica in another region; crashed host reloads state from **GlusterFS** logs/blocks. | **ShardMap** maps series keys to hosts; only owned shards are affected. |
| **Entire Region Outage** | Multi-region monitoring / DNS | Writes buffer or drop for dead region; reads shift to surviving region (2 non-colocated in-memory replicas). | Dual-region replication; no cross-region synchronous consensus blocking writes. |
| **Network Partition / Lag** | Heartbeat / write drop | Clients read from the **closest healthy Gorilla instance**; missing points in a gap are tolerated. | Recent writes are prioritized over consistency of older historical data. |

## 6. Claim & Evidence
| Metric | Before (HBase / On-Disk) | After (Gorilla In-Memory) | Unstated / Caveat |
| :--- | :--- | :--- | :--- |
| **Storage Size** | 16 bytes / data point | **1.37 bytes / point (12x reduction)** | Only holds 26 hrs in RAM; requires HBase for >26 hrs. |
| **Query Latency** | High (disk-bound) | **70x reduction** (<1 ms in-memory reads) | Decompression is offloaded to the client. |
| **Timestamp Size** | 64 bits raw | **1 bit** for ~96% of timestamps | Assumes mostly regular reporting intervals (e.g., 15–60s). |

## 7. Core Tradeoff *(Interview Gold)*
| Dimension | What They Gained | What They Gave Up (The Cost) |
| :--- | :--- | :--- |
| **Primary Tradeoff** | Sub-millisecond reads & 12x compression in RAM | **No ACID guarantees**; eventual/best-effort consistency across replicas. |
| **Data Model** | Minimal memory overhead & fast scans | Single string key + double float only (no tags, no SQL, no vector types). |
| **Availability vs. History** | Accepts writes & serves live outages | **Drops older data** on severe failures; not suitable as a source of truth. |

* **When NOT to use:** Billing/financial ledgers (needs ACID), ad-hoc analytical SQL queries, or rich multi-tag filtering at ingestion time.
* **Interview One-Liner (Compression):** *"Gorilla stores timestamps as delta-of-delta and values as XOR with the previous value, packed into 2-hour blocks per series."*
* **Interview One-Liner (Architecture):** *"Gorilla proves that for real-time observability, you can trade ACID guarantees and rich tag schemas for 12x in-memory compression (delta-of-delta + XOR) and AP-style dual-region availability."*

---

## Quick-Fire Recall (Flashcard Back)
| Prompt | Answer |
| :--- | :--- |
| **Why XOR instead of delta encoding for values?** | For IEEE-754 floats, close numbers share identical sign, exponent, and leading mantissa bits—XOR turns them into zeros. |
| **Why 2-hour block size?** | Balances compression ratio (gains flatten after ~2 hrs) against read decode cost (decoding starts at the block's beginning) and recovery time; closed blocks are immutable. |
| **What happens if a host dies mid-write?** | Replicas serve live traffic; the host restarts, loads the last complete block + append-only log from GlusterFS, and catches up. |

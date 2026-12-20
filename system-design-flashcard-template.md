# \[Company / System\]: \[3–5 Word Summary\]

**Domain:** `[Storage | Streaming | Caching | Search | ML]` | **Patterns:** `[Pattern 1, Pattern 2]` | **Source:** `[Link]`

---

## 1. Problem & Scale

| Dimension | Detail |
| :--- | :--- |
| **System** | `[1-line core function]` |
| **Workload** | `[Read/Write ratio, bursty vs. steady, append-only]` |
| **Scale** | `[QPS \| Storage \| Throughput \| p99 Latency \| SLA]` |
| **Bottleneck** | `[Exact limit hit in the old system]` |

## 2. Design & Why

| Component / Decision | Choice | Alternative Rejected | Why Chosen |
| :--- | :--- | :--- | :--- |
| **Data Flow** | `[Client → A → B → C]` | `[Old flow]` | `[1-line constraint reason]` |
| **Storage / Sharding** | `[Engine / Shard Key]` | `[Alternative]` | `[Avoids hot shard / fits access pattern]` |
| **Core Mechanism** | `[e.g., LSM / WAL / PubSub]` | `[Alternative]` | `[Specific latency or scale win]` |

```mermaid
flowchart LR
    Client --> Gateway --> Core[(Primary)] --> Async[[Queue]] --> Worker
```

## 3. Failure & Recovery

| Failure Mode | Detection | Recovery / Mitigation | Blast Radius Control |
| :--- | :--- | :--- | :--- |
| `[e.g., Node/AZ down]` | `[Heartbeat / Quorum]` | `[Auto-failover / Read repair]` | `[Cell isolation]` |
| `[e.g., Traffic spike]` | `[Queue lag / CPU %]` | `[Backoff + jitter / Load shed]` | `[Per-tenant rate limit]` |
| `[e.g., Bad data / lag]` | `[DLQ count / Checksum]` | `[Quarantine / Replay]` | `[Bulkhead]` |

## 4. Claim & Evidence

| Claim | Hard Evidence (Before → After) | Missing / Unstated Context |
| :--- | :--- | :--- |
| `[Main win]` | `[Metric X: A → B at Scale Z]` | `[e.g., Ops cost, cold start]` |
| `[Cost / Efficiency]` | `[% saved or resource reduction]` | `[e.g., Migration downtime]` |

## 5. Core Tradeoff

| Gained (+) | Gave Up (-) |
| :--- | :--- |
| `[Primary benefit]` | `[Consistency / latency / cost penalty]` |
| `[Operational win]` | `[Complexity / debugging overhead]` |

* **Do NOT use when:** `[1-line anti-pattern scenario]`
* **Interview One-Liner:** *"\[1 crisp sentence justifying this design in a 45-min interview.\]"*

## 6. Recall Triggers

| Question | Short Answer |
| :--- | :--- |
| Why not use `[simpler tool]`? | `[1-line bottleneck]` |
| What breaks first at 10x scale? | `[1-line SPOF / limit]` |
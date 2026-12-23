# [Tool Name]: [3–5 Word Mental Model]

**Category:** `[Database | Storage | Streaming | Compute | Cache | Search]` | **Type:** `[e.g., Wide-Column / Event Log / FaaS]` | **Best For:** `[Core workload]`

## 1. Identity & Mental Model

| Dimension | Detail |
| :--- | :--- |
| **Core Function** | `[1-line role in a system]` |
| **Data / Execution Model** | `[e.g., Wide-column, Key-Value, Append-only Log, Stateless Function, DAG]` |
| **Access / Trigger Pattern** | `[How callers interact: query-driven, partition-key lookup, pub/sub, event trigger]` |
| **Sweet-Spot Workload** | `[Write-heavy vs. read-heavy, throughput vs. latency, stateful vs. stateless]` |

## 2. Internal Architecture & Data Path

| Component | Mechanism | Why It Matters |
| :--- | :--- | :--- |
| **Storage / Compute Engine** | `[e.g., LSM-Tree, B-Tree, Page Cache Log, MicroVM]` | `[Primary performance win]` |
| **Write / Ingress Path** | `[Step 1 → Step 2 → Step 3]` | `[Durability or throughput property]` |
| **Read / Egress Path** | `[Step 1 → Step 2 → Step 3]` | `[Latency or amplification tradeoff]` |
| **Partitioning & Routing** | `[Sharding key, hashing/routing strategy]` | `[How requests reach the right node]` |

```mermaid
flowchart LR
    Client["Client"] --> Entry["Coordinator / Router"]
    Entry --> WritePath["Write Path (Log -> Memory -> Disk)"]
    Entry --> ReadPath["Read Path (Memory + Index -> Merge)"]
```

## 3. Distributed Systems Guarantees

| Dimension | Mechanism / Behavior |
| :--- | :--- |
| **Consistency Model** | `[Strong / Tunable Quorum / Eventual / Exactly-once]` |
| **Replication & Durability** | `[Leader-follower / Leaderless / Multi-AZ / WAL]` |
| **Coordination & Membership** | `[Gossip / Raft / ZooKeeper / Control Plane]` |
| **Scaling Profile** | `[Horizontal linear / Auto-scaling / Bottleneck at scale]` |

## 4. Failure Modes & Sharp Edges

| Failure / Anti-Pattern | What Happens | Mitigation / Tuning |
| :--- | :--- | :--- |
| `[e.g., Hot partition]` | `[Single node saturates]` | `[Better partition key / salting]` |
| `[e.g., Read amplification]` | `[p99 latency spikes]` | `[Compaction / Bloom filters / caching]` |
| `[e.g., Node or AZ loss]` | `[Degraded quorum / rebalance]` | `[Hinted handoff / read repair / failover]` |

## 5. Real-World Proof & Benchmarks

| Reference / Context | Hard Numbers | Operational Limits / Caveats |
| :--- | :--- | :--- |
| `[e.g., Company POC / Official Spec]` | `[Latency, Throughput, Storage per node]` | `[e.g., Compaction overhead, cold starts]` |

## 6. Core Tradeoff

| Gained (+) | Gave Up (-) |
| :--- | :--- |
| `[Primary strength]` | `[Consistency / query flexibility / cost penalty]` |
| `[Operational / scale win]` | `[Complexity / tuning / debugging overhead]` |

* **Do NOT use when:** `[1-line anti-pattern scenario]`
* **Interview One-Liner:** *"[1 crisp sentence justifying when to pick this tool in a 45-min interview.]"*

## 7. Recall Triggers

| Question | Short Answer |
| :--- | :--- |
| Why not use `[simpler/competing tool]`? | `[1-line differentiator]` |
| What breaks first at 10x scale? | `[1-line operational limit]` |
| `[1 deep-dive internals question]` | `[1-line exact mechanism]` |

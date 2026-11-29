
# Database Isolation: Anomaly Prevention Matrix

| Anomaly | Read Committed | Snapshot Isolation (SI) | Locking on Write Only | 2PL | Actual Serial Execution | SSI |
|---|---|---|---|---|---|---|
| Dirty write | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Dirty read | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ |
| Read skew | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ |
| Lost update | ❌ | ✅* | ⚠️ | ✅ | ✅ | ✅ |
| Write skew | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ |
| Phantom read | ❌ | ❌* | ❌ | ⚠️ | ✅ | ✅ |

**Legend:** ✅ Prevents · ❌ Does not prevent · ⚠️ Depends on implementation

## Notes

- **Snapshot Isolation (SI):** Prevents lost updates when the database uses first-committer-wins conflict detection. SI does not necessarily prevent phantom reads; it prevents them only when the conflicting transaction changes data that the current transaction writes.
- **2PL:** Assumes serializable two-phase locking with appropriate predicate/range locking. Ordinary row-level 2PL may allow phantom reads.
- **Locking on Write Only:** Assumes exclusive locks are acquired for writes, but reads do not acquire locks. Lost-update prevention depends on the implementation.
- **SSI:** Provides serializable guarantees and prevents all listed anomalies.
- **Actual Serial Execution:** Runs transactions one at a time, without interleaving. Serializable execution may allow concurrency while guaranteeing an equivalent serial outcome.



# Transactions: History, Anomalies & Isolation

> Study notes from *Designing Data-Intensive Applications (DDIA)* Chapter 7—arranged as a single connected story from why concurrency was invented for performance, to how concurrent transactions break data, to how modern databases stop them.

---

## The Road Map

```mermaid
flowchart LR
    A["1. Why Concurrency<br/>Slow disk & network"] --> B["2. Tx & ACID<br/>Safety guarantees"]
    B --> C["3. The 6 Anomalies<br/>How races break data"]
    C --> D["4. Weak Isolation<br/>RC & Snapshot"]
    D --> E["5. Write Traps & DynamoDB<br/>Why SI + write locks still fail"]
    E --> F["6. True Serializability<br/>Serial, 2PL, and SSI"]
    F --> G["7. PCC vs. OCC<br/>Contention & retry tradeoffs"]
```

---

## 1. Why Concurrency Came First (And Forced Isolation)

Historically, databases ran in an **interactive client-server** pattern. Your application server sent a query over the network, waited for the database to read from disk and reply, processed the result, and sent the next query.

Because networks were slow and disk I/O was orders of magnitude slower than CPU speed, a single-threaded database would have had dreadful throughput—spending most of its time sitting idle waiting for network hops and disk seeks.

To get reasonable performance, databases **had to become multi-threaded** so they could process multiple requests concurrently and overlap I/O wait times.

> **The catch:** Once multiple transactions run concurrently for performance, they can interleave and step on each other's toes. That is the exact problem **Isolation** was invented to solve.

---

## 2. What a Transaction Is & What ACID Promises

A **transaction** lets an application group several reads and writes together as one logical unit: either the entire unit succeeds (**commit**) or it fails and rolls back (**abort**).

**Why we need them:** Transactions simplify the programming model. Applications can ignore many potential crashes and concurrency errors because the database handles them through safety guarantees. Not every system needs transactions—some trade them away for higher availability and raw performance. To decide whether you need them, you need to understand what safety guarantees they provide and what they cost.

### ACID Unpacked

- **Atomicity (Abortability):** All-or-nothing. If a fault occurs midway, the DB discards partial writes. The real benefit for applications is **safe retries**—you can re-run an aborted transaction without leaving half-written state.
- **Consistency (Application Invariants):** This does not actually belong to the database. It refers to the application's notion of valid data invariants (e.g., debits equal credits). If your app writes bad data, the DB cannot stop you.
- **Isolation (Serializability):** Concurrently executing transactions are isolated from each other and cannot step on each other's toes. In its strictest form, the DB ensures committed transactions behave as if they ran serially, even though they ran concurrently. Strict serializability is rarely the default because of its performance penalty.
- **Durability:** A promise that once a transaction commits, its data will not be forgotten after a crash. On a **single node**, data is written to a Write-Ahead Log (WAL). On **multi-node** systems, data is replicated to *N* nodes before reporting commit.

### Single-Object vs. Multi-Object Writes

Storage engines almost universally provide atomicity (via a crash-recovery log) and isolation (via locks) for a **single object on one node**—these aren't usually called transactions. Multi-object transactions are needed when multiple records must stay in sync:

- **Relational data models:** Maintaining foreign-key integrity and keeping normalized references up to date.
- **Document databases:** Updating denormalized data duplicated across several documents.
- **Secondary indexes:** Almost every value update must also update secondary indexes. Without isolation, a record can appear in one index while another index is still stale.

---

## 3. The Six Concurrency Anomalies (Definitions & Examples)

Before looking at isolation levels, here are the exact definitions of the six bugs that happen when concurrent transactions interleave—followed by a step-by-step trace of each bug using one shared **Bank & Loan** example (`Account A`, `Account B`, and a `Loans` table).

| Anomaly | Definition |
| :--- | :--- |
| **Dirty Write** | A later transaction overwrites an *uncommitted* value written by an earlier transaction, leaving mixed or corrupted state. |
| **Dirty Read** | A transaction reads data written by another transaction that has *not yet committed* (and might still abort and roll back). |
| **Read Skew** | A single transaction sees two different points in time across its own queries because another transaction commits in between (also called non-repeatable read). |
| **Lost Update** | Two transactions read the same value, modify it independently, and write back—the second write silently overwrites the first ("last write wins"). |
| **Write Skew** | Two transactions read overlapping rows, make a decision based on what they read, and write to *different* rows, breaking a shared invariant. |
| **Phantom** | One transaction's write (such as an `INSERT`) changes the result of a search query in another concurrent transaction. |

### Case 1: Dirty Write

**Setup:** Alice and Bob both try to update the same bank account's `owner` and `alert_email` at the same time, without write locks.

```mermaid
sequenceDiagram
    participant T1 as T1 (Alice)
    participant DB as DB State (Account A)
    participant T2 as T2 (Bob)

    T1->>DB: 1. Write owner = "Alice"
    Note over DB: owner: Alice
    T2->>DB: 2. Write owner = "Bob"
    Note over DB: owner: Bob
    T2->>DB: 3. Write email = "bob@"
    Note over DB: owner: Bob, email: bob@
    T1->>DB: 4. Write email = "alice@"
    Note over DB: owner: Bob, email: alice@ (Corrupted mix!)
```

*Fix:* Row-level write locks. T2 must wait for T1 to commit before writing to Account A.

### Case 2: Dirty Read

**Setup:** Account A starts at `$1,000` and Account B at `$0`. T1 starts transferring `$200` from A to B, but crashes and aborts before finishing.

```mermaid
sequenceDiagram
    participant T1 as T1 (Transfer $200)
    participant DB as DB State
    participant T2 as T2 (Balance Check)

    Note over DB: A: $1,000, B: $0
    T1->>DB: 1. Write A = $800 (uncommitted)
    Note over DB: A: $800 (dirty), B: $0
    T2->>DB: 2. Read A and B
    DB-->>T2: Returns A = $800, B = $0 (Total = $800!)
    T1->>DB: 3. Crash -> ABORT
    Note over DB: A rolls back to $1,000
```

*Fix:* Read Committed serves the old committed value (`$1,000`) to T2 until T1 commits.

### Case 3: Read Skew (Non-Repeatable Read)

**Setup:** Alice has `$500` in Account A and `$500` in Account B (total `$1,000`). T2 runs an audit under **Read Committed** while T1 transfers `$100` from A to B and commits.

```mermaid
sequenceDiagram
    participant T1 as T1 (Transfer $100)
    participant DB as DB State
    participant T2 as T2 (Audit Query)

    Note over DB: A: $500, B: $500
    T2->>DB: 1. Query 1: Read A
    DB-->>T2: Returns A = $500
    T1->>DB: 2. Write A = $400, B = $600 & COMMIT
    Note over DB: A: $400, B: $600
    T2->>DB: 3. Query 2: Read B
    DB-->>T2: Returns B = $600 (T2 sums $500 + $600 = $1,100!)
```

*Fix:* Snapshot Isolation gives T2 one frozen snapshot from its start, so Query 2 still reads `B = $500`.

### Case 4: Lost Update (Why Snapshot Isolation + Write Locks Still Fail!)

**Setup:** Account A starts at `$1,000`. T1 wants to deduct `$200`, and T2 wants to deduct `$300` (final balance should be `$500`). Notice what happens **even when using Snapshot Isolation AND row-level write locks**: write locks only block concurrent *writes*—they do not block *reads*!

```mermaid
sequenceDiagram
    participant T1 as T1 (Deduct $200)
    participant DB as DB State (Account A)
    participant T2 as T2 (Deduct $300)

    Note over DB: A: $1,000 (v5)
    T1->>DB: 1. Read A (Snapshot)
    DB-->>T1: Returns $1,000 (v5)
    T2->>DB: 2. Read A (Snapshot)
    DB-->>T2: Returns $1,000 (v5)
    T1->>DB: 3. Acquire write lock, write $800, COMMIT
    Note over DB: A: $800 (v6), lock freed
    T2->>DB: 4. Acquire write lock, write $1000 - $300 = $700
    Note over DB: A: $700 (v7) — T1's $200 deduction is LOST!
```

**How to actually prevent Lost Updates:**
- **Pessimistic explicit locking:** Lock the row on *read* as well as write (`SELECT ... FOR UPDATE`), so T2 cannot even read A until T1 commits.
- **Optimistic Concurrency Control (OCC):** Even though Snapshot Isolation gave T2 version `v5` on read, when T2 acquires the write lock to commit, the DB checks the current version, sees it already moved to `v6`, and **aborts T2** with *"could not serialize access due to concurrent update."*
- **Serializable Snapshot Isolation (SSI):** Automatically detects and aborts this read-modify-write conflict.

### Case 5: Write Skew

**Setup:** A joint overdraft rule requires `Account A + Account B >= $100`. Currently `A = $100` and `B = $100` (total `$200`). T1 withdraws `$100` from A; T2 withdraws `$100` from B. (This is the same pattern as two on-call doctors both seeing 2 doctors on duty and each removing themselves.)

```mermaid
sequenceDiagram
    participant T1 as T1 (Withdraw A)
    participant DB as DB State
    participant T2 as T2 (Withdraw B)

    Note over DB: A: $100, B: $100
    T1->>DB: 1. Read A + B
    DB-->>T1: Returns $200 (>= $100 OK)
    T2->>DB: 2. Read A + B
    DB-->>T2: Returns $200 (>= $100 OK)
    T1->>DB: 3. Set A = $0 & COMMIT
    Note over DB: A: $0, B: $100
    T2->>DB: 4. Set B = $0 & COMMIT
    Note over DB: A: $0, B: $0 (Total = $0 < $100!)
```

*Fix:* Explicit pessimistic locks on all read rows (`SELECT ... FOR UPDATE`) or full Serializability.

### Case 6: Phantom

**Setup:** The bank allows at most 1 active loan per customer. Both T1 and T2 search for existing loans for Alice and find **0 rows**—so there is no existing row to lock!

```mermaid
sequenceDiagram
    participant T1 as T1 (Loan Request 1)
    participant DB as DB State (Loans Table)
    participant T2 as T2 (Loan Request 2)

    Note over DB: 0 active loans for Alice
    T1->>DB: 1. SELECT * FROM loans WHERE user='Alice'
    DB-->>T1: Returns 0 rows
    T2->>DB: 2. SELECT * FROM loans WHERE user='Alice'
    DB-->>T2: Returns 0 rows
    T1->>DB: 3. INSERT Loan #1 & COMMIT
    Note over DB: 1 active loan
    T2->>DB: 4. INSERT Loan #2 & COMMIT
    Note over DB: 2 active loans (broken!)
```

*Fix:* Materializing conflicts (creating artificial lockable rows), range/predicate locks, or full Serializability.

---

## 4. Weak Isolation Levels & DynamoDB

Popular databases like PostgreSQL default to weak isolation levels because full serializability has a performance cost:

- **Read Committed:** Prevents Dirty Writes (via write locks) and Dirty Reads (by serving the old committed value instead of blocking readers with read locks). However, it takes a *fresh snapshot for every query*, so it is vulnerable to **Read Skew**.
- **Snapshot Isolation (`REPEATABLE READ`):** Each transaction reads from *one consistent snapshot* taken at the start of the transaction—implemented via **MVCC (Multi-Version Concurrency Control)** so readers never block writers and writers never block readers. Great for long-running read queries, backups, and analytics. Still vulnerable to **Write Skew**, **Phantoms**, and **Lost Updates** (unless paired with locks or OCC).
- **DynamoDB (non-transactional mode):** Serializes concurrent writes to the same row (no dirty writes), has no built-in protection against write skew, and uses **Conditional Expressions** to solve lost updates and simple write skew.

---

## 5. Three Ways to Achieve Serializability

Serializability is the strongest isolation level: even when transactions execute in parallel, the end result is the same as if they ran one at a time.

### 1. Literal Serial Execution (Single-Threaded)

Run one transaction at a time on a single thread—no locking needed. Earlier, this was impossible for interactive multi-statement transactions because waiting on slow networks and disk I/O killed throughput. The workaround was submitting the entire flow at once as a **stored procedure** (e.g., Lua scripts).

- **Fast forward today:** RAM is cheap and networks are fast. If the entire dataset fits in RAM (avoiding disk I/O) and you use stored procedures, single-threaded execution becomes blazingly fast because there is zero thread-management or locking overhead.
- **When multi-threading still wins:** If you send millions of unrelated read requests to a single-threaded in-memory store vs. a cached multi-core (e.g., 8-core) database, the 8-core DB wins because single-threaded throughput is capped at one CPU core. Cross-partition transactions (such as maintaining secondary indexes across partitions) also add heavy overhead compared to single-instance execution.

### 2. Two-Phase Locking (2PL)

A pessimistic approach: readers block writers, and writers block readers. Transactions acquire shared/exclusive locks (plus range/predicate locks for phantoms) and hold them until commit. Safe, but prone to lock waiting and slowdowns under contention.

### 3. Serializable Snapshot Isolation (SSI)

An optimistic approach built on top of Snapshot Isolation and MVCC. It tracks versions instead of blocking readers or writers, checks for serializability conflicts at commit time, and aborts the transaction so the application can retry.

---

## 6. Pessimistic vs. Optimistic Concurrency Control

- **Pessimistic (PCC):** *"If anything might go wrong, wait until it's safe."* Literal Serial Execution is the extreme form (blocks everything); 2PL only blocks when locks conflict.
- **Optimistic (OCC — includes SSI):** *"Let transactions continue, check at commit time, and abort if something bad happened."*

**OCC Advantages:** Does not block readers during write contention, and outperforms PCC when contention is low-to-moderate and there is enough spare capacity for retries.

**OCC Disadvantages:** Under high contention, a large proportion of transactions abort. If the system is already near maximum throughput, those retries can cause a cascading slowdown.

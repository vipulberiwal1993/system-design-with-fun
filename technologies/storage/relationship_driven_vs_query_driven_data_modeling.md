# Relationship-Driven vs. Query-Driven Data Modeling

**Relationship-driven modeling** starts with *what your data is* (entities and how they connect), whereas **query-driven modeling** starts with *how your app will read it* (access patterns first, tables second).

### Core Comparison

| Dimension | Relationship-Driven (RDBMS / SQL) | Query-Driven (Cassandra / DynamoDB) |
| :--- | :--- | :--- |
| **Starting Point** | Entities & relationships (ER diagram, 3NF). | Exact read queries your application must serve. |
| **Data Duplication** | Avoided (**normalized** — single source of truth). | Embraced (**denormalized** — same data copied into multiple tables). |
| **Joins** | Handled by the database at **read time**. | Pre-computed by your application at **write time** (no joins). |
| **Write vs. Read Cost** | Cheap, simple writes; potentially expensive reads (joins, index scans). | Expensive fan-out writes; ultra-fast, predictable single-partition reads. |
| **Ad-Hoc / New Queries** | Easy — write a new `SELECT ... JOIN` or add an index. | Hard — requires creating a new table and backfilling data. |
| **Consistency** | Strong (ACID transactions across tables). | Eventual (dual writes across tables can temporarily drift). |

---

### Concrete Example: Chat System (Users, Channels, Messages)

#### 1. Relationship-Driven (PostgreSQL / MySQL)
You model the **nouns** once and connect them with foreign keys. You don't care yet whether the UI wants messages by channel, by author, or by mention.

* `users (user_id PK, username, avatar)`
* `channels (channel_id PK, name)`
* `messages (message_id PK, channel_id FK, author_id FK, body, created_at)`

**How you query:**
* Load a channel? `SELECT ... FROM messages JOIN users ON ... WHERE channel_id = ?`
* Find all messages by a user? `SELECT ... FROM messages WHERE author_id = ?`
* **Win:** If a user changes their `username`, you update **1 row** in `users`, and every query reflects it immediately.

#### 2. Query-Driven (Cassandra / DynamoDB)
You list every **query** first, then build one table per query so each read hits a single partition with zero joins.

* **Query 1:** *"Get latest messages in a channel"* → `messages_by_channel ((channel_id, bucket), message_id, author_id, author_username, body)`
* **Query 2:** *"Get all messages sent by a user"* → `messages_by_user ((author_id, bucket), message_id, channel_id, body)`
* **Query 3:** *"Get all mentions of a user"* → `mentions_by_user ((mentioned_user_id, bucket), message_id, channel_id, author_username, body)`

**How it behaves:**
* **Win:** Reading a channel or a user's mentions is a single, predictable disk seek that scales horizontally to millions of ops/sec.
* **Cost:** Sending one message writes to 2–3 tables. Worse, if a user changes their `username`, you either have to fan out updates across old rows or accept stale usernames on historical messages.

---

### When to Choose Which

* **Default to Relationship-Driven** when your access patterns evolve frequently, you need complex ad-hoc queries/reporting, or strong transactional integrity matters more than massive horizontal write scale.
* **Choose Query-Driven** when your access patterns are well-known and fixed, and you need predictable low-latency reads and linear horizontal scaling at volumes a single relational primary can't handle.
# PostgreSQL Isolation Levels POC

This POC demonstrates the difference between **Read Committed** and
**Snapshot Isolation** (PostgreSQL `REPEATABLE READ`) using two sessions
and a five-second delay.

## 1. Start PostgreSQL

For a Homebrew installation, check the installed service:

``` bash
brew services list
```

Start the version you have installed, for example:

``` bash
brew services start postgresql@16
```

If you use Postgres.app, open it and start the server.

Connect to PostgreSQL:

``` bash
psql -d postgres
```

If needed, try:

``` bash
psql -U "$(whoami)" -d postgres
```

## 2. Create the database and table

Run these commands inside `psql`:

``` sql
CREATE DATABASE isolation_demo;
```

Connect to it:

``` sql
\c isolation_demo
```

Create and seed the table:

``` sql
CREATE TABLE accounts (
    account_id INT PRIMARY KEY,
    balance INT NOT NULL
);

INSERT INTO accounts (account_id, balance)
VALUES (1, 1000);

SELECT * FROM accounts;
```

Expected initial row:

    account_id   balance
  ------------ ---------
             1      1000

Exit with `\q`.

## 3. Open two sessions

Open two terminal windows/tabs.

**Terminal 1 --- Session A**

``` bash
psql -d isolation_demo
```

**Terminal 2 --- Session B**

``` bash
psql -d isolation_demo
```

Both sessions connect to the same database. Keep them open.

## 4. Test Read Committed

### Session A --- Transaction A

Run this block in Terminal 1:

``` sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- Query 1
SELECT balance
FROM accounts
WHERE account_id = 1;

-- Pause for five seconds
SELECT pg_sleep(5);

-- Query 2
SELECT balance
FROM accounts
WHERE account_id = 1;

COMMIT;
```

### Session B --- Transaction B

Start this in Terminal 2 **while Session A is in the five-second
pause**:

``` sql
BEGIN;

UPDATE accounts
SET balance = 1500
WHERE account_id = 1;

COMMIT;
```

### Expected result

Session A's first query returns `1000`. Session B commits the update to
`1500` during the pause. Session A's second query returns `1500`.

**Why:** Under Read Committed, each statement gets a fresh snapshot of
committed data. Transaction A does not need to commit before its second
statement can see Transaction B's committed update.

## 5. Reset the data

Run in either session after the previous transactions finish:

``` sql
UPDATE accounts
SET balance = 1000
WHERE account_id = 1;
```

Verify:

``` sql
SELECT * FROM accounts;
```

## 6. Test Snapshot Isolation (PostgreSQL REPEATABLE READ)

### Session A --- Transaction A

Run in Terminal 1:

``` sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- Query 1 establishes the transaction's snapshot
SELECT balance
FROM accounts
WHERE account_id = 1;

-- Pause for five seconds
SELECT pg_sleep(5);

-- Query 2 uses the same snapshot
SELECT balance
FROM accounts
WHERE account_id = 1;

COMMIT;
```

### Session B --- Transaction B

Again, run this in Terminal 2 **while Session A is in the five-second
pause**:

``` sql
BEGIN;

UPDATE accounts
SET balance = 1500
WHERE account_id = 1;

COMMIT;
```

### Expected result

Session A's first query returns `1000`. Session B commits the update to
`1500`. Session A's second query still returns `1000`.

**Why:** PostgreSQL `REPEATABLE READ` uses one transaction snapshot. The
commit from Session B happened after that snapshot was established, so
it is not visible to Transaction A.

## 7. Results summary

  Isolation level in Session A     Query 1      Session B commits   Query 2
  ------------------------------ --------- ---------------------- ---------
  Read Committed                      1000   balance becomes 1500      1500
  Repeatable Read                     1000   balance becomes 1500      1000

This demonstrates a **non-repeatable read**: the same row is read twice
in one transaction and returns different values under Read Committed.
Repeatable Read prevents that in this example.

## 8. Troubleshooting and notes

-   Run Session B's update during Session A's five-second pause. If it
    runs too late, reset and repeat.
-   The setup (`CREATE TABLE` and `INSERT`) is run once. To repeat the
    test, reset the balance to `1000`.
-   `pg_sleep(5)` pauses the current session for five seconds; it does
    not lock the row.
-   In PostgreSQL, `REPEATABLE READ` provides Snapshot Isolation
    semantics. Other databases may use different names or behavior.
-   PostgreSQL normally establishes the Repeatable Read snapshot at the
    first statement that needs one, not necessarily at `BEGIN` itself.
-   These commands assume the table is not being modified by other
    unrelated sessions.

## 9. Cleanup (optional)

To remove the table:

``` sql
DROP TABLE accounts;
```

To remove the database, first connect to a different database (such as
`postgres`), then run:

``` sql
DROP DATABASE isolation_demo;
```

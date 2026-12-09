# DBMS Interview Questions

## How do primary and foreign keys differ?

A primary key uniquely identifies a row. A foreign key constrains a referencing value to match a key in the referenced table, subject to the constraint rules for nulls.

## What does transaction atomicity guarantee?

The changes in a transaction commit together or roll back together. A bank transfer can use this to keep its debit and credit together.

## When is a LEFT JOIN useful?

It preserves every row from the left input. For an unmatched row, columns from the right input contain nulls.

## How do WHERE and HAVING differ?

WHERE filters input rows before grouping. HAVING filters the resulting groups, for example customers whose order count exceeds five.

## What trade-off comes with an index?

An index can speed selective lookups and some sort operations. It consumes storage and adds maintenance work when indexed data changes.

## Practice

List customers with zero orders. Start with customers, left join orders by customer ID and explain why counting a non-null order ID differs from counting all joined rows.


## Interview follow-ups

### How many missing values are in a nullable column?

COUNT(*) - COUNT(email) gives the number of rows with a null email. An empty string is a separate value in PostgreSQL.

### What update anomaly can normalization prevent?

If every order repeats the customer's current contact details, one edit can leave conflicting copies. Store the current contact once and reference the customer from orders.

### When should an order keep a separate address snapshot?

When the business needs the delivery address used for that purchase. It records a historical fact even if the customer's current address later changes.

### Can two SELECTs see different balances in one PostgreSQL Read Committed transaction?

Yes. Each ordinary SELECT takes a new snapshot, so the second can see a concurrent commit.

### What makes a schedule serializable?

Its committed effects are consistent with some serial ordering of the transactions, even when their operations overlap.

### What should a client retry after a serialization failure?

Retry the whole transaction, including the reads and decisions that produced its writes. Retrying only the last statement could reuse a stale decision.

### What does EXPLAIN ANALYZE add to EXPLAIN?

It executes the statement and reports observed row counts and timing alongside estimates. A modifying statement therefore performs its writes.

### Why might PostgreSQL scan a table despite an available index?

When a query needs much of the table, reading it sequentially may cost less than many separate row fetches. Compare estimated rows with actual rows when investigating.

## Further reading

[PostgreSQL isolation](https://www.postgresql.org/docs/current/transaction-iso.html) · [Query plans](https://www.postgresql.org/docs/18/using-explain.html) · [Normalization background](https://en.wikipedia.org/wiki/Database_normalization) · [Community COUNT example](https://stackoverflow.com/questions/73454289/counting-the-number-of-nulls-in-a-sql-server-column)

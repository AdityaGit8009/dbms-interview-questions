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


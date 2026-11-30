# DBMS compressed pass — 30 November 2026

## Status

The four-hour DBMS complete pass is in progress.

## Block 1 — Foundations and relational model

**Status:** read/taught and learner-marked done; introduced only.

Covered:

- File processing limitations versus DBMS-managed data.
- DBMS responsibilities: abstraction, integrity, concurrency, security,
  recovery, and querying.
- Physical, logical, and view schemas; data independence.
- Relations, tuples, attributes, domains, schemas, and instances.
- Superkeys, candidate keys, primary keys, and foreign keys.
- Integrity constraints.
- Relational-algebra selection, projection, and join.
- Foreign-key enforcement versus indexing.

The supplied checkpoint answers distinguished schema from instance, logical
from physical data independence, candidate keys from superkeys, and DBMS
services from custom file-processing code. The learner did not submit
independent answers or an implementation, so no assessment or mastery claim is
recorded.

## Active resume point

The learner requested a restart from the beginning after Block 2 was initially
presented, revisited Block 1, and marked the revisit done. Preserve DB01–DB02 as
introduced only; repetition without independent answers is not assessment or
mastery.

## Block 2 — SQL end to end

**Status:** read/taught and learner-marked done; introduced only.

Covered:

- DDL, DML, DQL, DCL, and transaction-control commands.
- Table creation, constraints, referential actions, and
  `DELETE`/`TRUNCATE`/`DROP`.
- Filtering, sorting, pagination, aggregation, grouping, and logical query
  processing order.
- Inner/outer/cross/self joins.
- `NULL`, three-valued logic, and `NOT IN` versus `NOT EXISTS`.
- Uncorrelated and correlated subqueries.
- CTEs, recursive-query purpose, views, and materialized views.
- Window aggregation and ranking.
- Transactions, savepoints, functions, procedures, and triggers.

Checkpoint answers were supplied. The learner did not submit independent SQL
or execute it against a database, so no assessment or practical-completion
claim is recorded.

## Follow-up — Four relational integrity constraints

The learner requested an explicit explanation of domain constraints, key
constraints, entity integrity, and referential integrity. These were clarified
with SQL examples and failure cases; this is additional teaching evidence, not
an independent assessment.

## Active resume point

Continue Block 3, data modeling and normalization.

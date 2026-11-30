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

## Block 3 — Data modeling and normalization

**Status:** read/taught and learner-marked done; introduced only.

Covered:

- Entities, attributes, relationships, cardinality, participation, and weak
  entities.
- ER-to-relational mapping and associative tables for many-to-many
  relationships.
- Functional dependencies, attribute closure, superkeys, candidate keys, prime
  attributes, and non-prime attributes.
- 1NF, 2NF, 3NF, and BCNF with decompositions.
- Partial versus transitive dependencies.
- Lossless decomposition and dependency preservation.
- 4NF/5NF purpose and denormalization trade-offs.

The learner requested several normalization clarifications recorded below.
No independent normalization exercise or assessment was submitted.

## Follow-up — Four relational integrity constraints

The learner requested an explicit explanation of domain constraints, key
constraints, entity integrity, and referential integrity. These were clarified
with SQL examples and failure cases; this is additional teaching evidence, not
an independent assessment.

## Follow-up — 1NF, 2NF, 3NF, and BCNF

The learner requested a worked explanation of the first three normal forms and
BCNF. The response used an evolving enrollment schema to connect atomic values,
partial dependencies, transitive dependencies, and determinants that are not
superkeys. This is teaching evidence only.

The learner then requested clarification of 1NF's “one value per cell” and “no
repeating groups” language. Atomicity was clarified as one value from the
declared domain for the database's intended operations, with multivalued cells
and numbered repeated columns mapped to child rows.

The follow-up then walked the same example through 2NF and 3NF and clarified
that those resulting tables already satisfy BCNF. A separate teaching relation
was used to show a dependency allowed by 3NF because its RHS is prime but
rejected by BCNF because its determinant is not a superkey.

The learner then conflated partial/transitive dependency definitions with the
formal 3NF and BCNF acceptance tests. The correction emphasized that partial
dependency uses a proper subset of a candidate key, transitive dependency is a
dependency chain through a non-superkey, 3NF permits a superkey determinant or
prime RHS, and BCNF requires every nontrivial determinant to be a superkey.

## Active resume point

Continue Block 4, complex data, applications, analytics, and big data.

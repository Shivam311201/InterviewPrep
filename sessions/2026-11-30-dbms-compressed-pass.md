# DBMS compressed pass — 30 November 2026

## Status

The four-hour DBMS complete pass is complete as conceptual exposure.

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

## Block 4 — Complex data, applications, analytics, and big data

**Status:** read/taught and learner-marked done; introduced only.

Covered:

- Structured, semi-structured, unstructured, temporal, spatial, JSON, and XML
  data.
- Relational, document, key-value, wide-column, graph, and time-series model
  selection.
- Parameterized SQL and injection prevention.
- ORM benefits and N+1/generated-query trade-offs.
- Connection pooling and transaction boundaries.
- OLTP versus OLAP.
- Fact/dimension tables and star versus snowflake schemas.
- ETL versus ELT.
- Distributed storage/processing, partitioning, parallel work, shuffles,
  retries, and idempotency.

Checkpoint answers were supplied. No independent application/database exercise
or assessment was submitted.

## Block 5 — Storage and physical layout

**Status:** read/taught and learner-marked done; introduced only.

Covered:

- Storage hierarchy, HDD/SSD behavior, and random versus sequential I/O.
- Database pages, filesystem blocks, device units, and buffer frames.
- Fixed/variable-length records and record metadata.
- Slotted pages and `(page_id, slot_id)` row locations.
- Heap files and free-space tracking.
- Buffer-pool hits/misses, pinned pages, dirty pages, replacement, and
  writeback.
- Row stores, column stores, and compression purpose.
- End-to-end path from a query operator to a buffered record.

Checkpoint answers were supplied. No independent storage trace, implementation,
or assessment was submitted.

## Block 6 — Indexes and access methods

**Status:** read/taught and learner-marked done; introduced only.

Covered:

- Index purpose and read/write/storage trade-offs.
- Ordered versus hash indexes.
- Dense/sparse and clustered/nonclustered indexes.
- B-tree versus B+ tree organization.
- B+ tree search, insertion, splitting, deletion, and range traversal.
- Composite-index left-prefix behavior.
- Covering indexes and index-only scans.
- Bitmap, spatial, full-text/inverted, and vector-index purposes.
- Workload-based index selection and write amplification.

Checkpoint answers were supplied. No independent B+ tree trace, index design
exercise, database plan, or assessment was submitted.

## Block 7 — Query execution and optimization

**Status:** read/taught and learner-marked done; introduced only.

Covered:

- Sequential, index, and index-only scans.
- Selection, projection, sorting, hash/sort aggregation.
- Nested-loop, block nested-loop, index nested-loop, hash, and merge joins.
- Pipelining versus materialization.
- Logical rewriting and predicate/projection pushdown.
- Statistics, selectivity, histograms, cardinality estimation, and skew.
- Rule-based versus cost-based optimization.
- Join-order explosion and optimizer search/pruning.
- Reading estimated versus actual `EXPLAIN` plans and spill/misestimation
  signals.

Checkpoint answers were supplied. No independent plan trace, live
`EXPLAIN ANALYZE`, or assessment was submitted.

## Block 8 — Transactions and concurrency control

**Status:** read/taught and learner-marked done; introduced only.

Covered:

- ACID properties and transaction states.
- Serial/concurrent schedules and conflicting operations.
- Conflict serializability and precedence graphs.
- Recoverable, cascadeless, and strict schedules.
- Shared/exclusive locks, 2PL, and strict 2PL.
- Lock granularity, intention locks, and escalation.
- Deadlock prevention, detection, timeout, and victim selection.
- Timestamp ordering and Thomas write rule.
- Optimistic validation.
- MVCC snapshots, versions, cleanup, and limitations.
- Isolation levels and dirty-read, non-repeatable-read, phantom, lost-update,
  and write-skew anomalies.

Checkpoint answers were supplied. No independent schedule graph, anomaly trace,
database experiment, or assessment was submitted.

## Block 9 — Logging, recovery, and durability

**Status:** read/taught and learner-marked done; introduced only.

Covered:

- Transaction, system, media, and site failures.
- WAL ordering before dirty-page write and before commit acknowledgement.
- Undo versus redo information.
- Steal/no-steal and force/no-force trade-offs.
- Checkpoints and bounded recovery work.
- Analysis, redo, and undo recovery phases.
- Idempotent redo, page log sequence numbers, and compensation records.
- Committed-winner versus uncommitted-loser crash traces.
- Backups, replication, log shipping, point-in-time recovery, RPO, and RTO.

Checkpoint answers were supplied. No independent log/recovery trace, backup
exercise, or assessment was submitted.

## Block 10 — Architecture, parallelism, and distribution

**Status:** read/taught and learner-marked done; introduced only.

Covered:

- Centralized, client-server, three-tier, shared-memory, shared-disk, and
  shared-nothing architectures.
- Partitioning/sharding versus replication.
- Partition-key balance, routing, hot shards, and range/hash trade-offs.
- Parallel scans, filters, joins, sorting, and aggregation.
- Gather, broadcast, and repartition/shuffle exchanges.
- Distributed joins and network-transfer cost.
- Synchronous versus asynchronous replication and replica lag.
- Two-phase commit prepare/decision phases and blocking.
- Two-phase locking versus two-phase commit.
- Node/network/coordinator failures and consistency/availability trade-offs.

Checkpoint answers were supplied. No independent distributed architecture,
partitioning exercise, or assessment was submitted.

## Block 11 — Remaining extensions and PostgreSQL synthesis

**Status:** read/taught and learner-marked done; introduced only.

Covered:

- Blockchain databases and trust/consensus trade-offs.
- Relational algebra operations and tuple/domain relational calculus.
- Safe/domain-independent query purpose.
- Object databases and object-relational impedance mismatch.
- XML structure, schemas, XPath/XQuery, and storage.
- Information retrieval, inverted indexes, precision, and recall.
- PostgreSQL process/background-worker architecture.
- PostgreSQL heap pages, tuple versions, MVCC visibility, autovacuum, WAL,
  recovery, replication, index types, statistics, and planning.
- Workload-based comparison across relational, document, key-value, graph,
  object, XML, search, blockchain, and distributed relational systems.

Checkpoint answers were supplied. No independent model-selection exercise,
PostgreSQL experiment, or assessment was submitted.

## Final 10-minute oral synthesis

**Status:** learner-marked done; supplied-answer oral review only.

Reviewed:

- SQL request path through parsing, planning, execution, MVCC, WAL, commit, and
  later page writeback.
- B+ tree lookup/update and index write costs.
- Join-algorithm selection.
- Serializability, strict 2PL, and deadlock handling.
- WAL analysis/redo/undo recovery.
- Partitioning, replication, distributed query movement, and two-phase commit.
- Normal-form progression.
- PostgreSQL end-to-end synthesis.

All DB01–DB32 units are introduced. No independent oral answers, live SQL
execution, implementation, assessment, or delayed-retention evidence was
produced. Continue with Azure AI Search Block 1.

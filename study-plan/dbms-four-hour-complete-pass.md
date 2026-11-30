# DBMS complete-pass plan — 4 hours

**Purpose:** one compressed interview-preparation pass across every DBMS unit in
the book ledger. No topic is omitted, but this is exposure and consolidation,
not proof of mastery. Independent SQL experiments, implementation, assessment,
and delayed recall remain required afterward.

**Primary reference:** *Database System Concepts*, 7th edition.
**Practice database:** PostgreSQL where available; use paper traces when a live
database is unavailable.

## Rules

- Keep a single running sheet with definitions, examples, and mistakes.
- For each block: learn the mechanism, trace one example, and answer the listed
  checkpoint without notes.
- Do not spend extra time perfecting one topic; record the gap and continue so
  every unit is covered.
- Take one 10-minute break after Block 4.
- Total focused study: 3 hours 50 minutes. Break: 10 minutes.

## Block 1 — Foundations and relational model

**Time:** 00:00–00:10 (10 minutes)  
**Book units:** DB01, DB02

- Why databases exist; abstraction, durability, concurrency, integrity.
- File processing versus a DBMS: redundancy, consistency, sharing, security,
  recovery, and data independence.
- DBMS architecture: users, applications, query processor, storage manager.
- Physical, logical, and view schemas; physical and logical data independence.
- Centralized/client-server environments and DBMS classification by data model,
  users, distribution, and workload.
- Presentation/application/database three-tier architecture.
- Relations, tuples, attributes, domains, schemas, instances.
- Superkeys, candidate keys, primary keys, foreign keys.
- Integrity constraints and relational-algebra purpose.
- Codd's rules as relational-system principles, not a memorized product score.

**Output:** one schema with primary/foreign keys and three relational-algebra
operations.

**Checkpoint:** explain table versus relation, schema versus instance, and why a
foreign key is not merely an index.

## Block 2 — SQL end to end

**Time:** 00:10–00:40 (30 minutes)  
**Book units:** DB03, DB04, DB05

- DDL: tables, constraints, defaults, generated values.
- Constraint violations and `RESTRICT`/`CASCADE`/`SET NULL`-style actions.
- DML: insert, update, delete.
- DQL/DCL/TCL vocabulary; `GRANT`, `REVOKE`, `COMMIT`, `ROLLBACK`, and
  `SAVEPOINT`.
- `DELETE` versus `TRUNCATE` versus `DROP`.
- Selection, projection, joins, grouping, aggregation, `HAVING`.
- `DISTINCT`, ordering, pagination with `LIMIT`/`OFFSET`, and logical SQL query
  processing order.
- `NULL` and three-valued logic.
- Subqueries, correlated subqueries, `EXISTS`, set operations.
- Views, materialized-view concept, CTEs, recursive queries.
- Window functions.
- Transactions from application code.
- Functions, procedures, triggers, and their trade-offs.

**Output:** write one query each for join/grouping, anti-join, correlated
subquery, CTE, and window ranking.

**Checkpoint:** distinguish `WHERE` from `HAVING`, `NOT IN` from `NOT EXISTS`
with `NULL`, and ordinary aggregation from window aggregation.

## Block 3 — Data modeling and normalization

**Time:** 00:40–01:05 (25 minutes)  
**Book units:** DB06, DB07, DB28

- Entities, attributes, relationships, cardinality, participation, weak entities.
- Recursive relationships; EER specialization, generalization, inheritance, and
  aggregation.
- ER-to-relational mapping.
- Functional dependencies, attribute closure, candidate keys, equivalent FD
  sets, and minimal/canonical covers.
- Armstrong-style inference intuition.
- 1NF, 2NF, 3NF, BCNF, 4NF, and 5NF purpose.
- Lossless decomposition and dependency preservation.
- Multivalued and join dependencies.
- Denormalization purpose and consistency/write trade-offs.

**Output:** convert one ER model into tables; normalize one relation to 3NF/BCNF
and state what dependency is lost or preserved.

**Checkpoint:** explain why decomposition can be lossless yet fail to preserve
dependencies.

## Block 4 — Complex data, applications, analytics, and big data

**Time:** 01:05–01:20 (15 minutes)  
**Book units:** DB08, DB09, DB10, DB11, DB25

- Structured, semi-structured, JSON/XML, temporal, and spatial values.
- Hierarchical, network, key-value, document, wide-column, graph, object, and
  relational model purposes and trade-offs.
- Application access, parameterized SQL, injection prevention, ORM trade-offs.
- Connection pooling and transaction boundaries.
- OLTP versus OLAP.
- Warehousing, star/snowflake schemas, cubes, ETL/ELT.
- Distributed-file and large-scale processing concepts.
- Advanced application and transaction patterns.

**Output:** sketch an OLTP order schema and a star schema for order analytics.

**Checkpoint:** explain why an ORM does not remove the need to understand SQL,
indexes, transactions, or query plans.

**Break:** 01:20–01:30 (10 minutes)

## Block 5 — Storage and physical layout

**Time:** 01:30–01:50 (20 minutes)  
**Book units:** DB12, DB13

- Disks/SSDs, pages/blocks, sequential versus random I/O.
- Reliability and storage hierarchy.
- Records, fixed/variable-length layout, slotted pages.
- Heap files, free-space tracking, file organization.
- Buffer pool, pinning, dirty pages, replacement, writeback.
- Row stores versus column stores and compression purpose.

**Output:** draw the path from SQL query to buffer-pool page and record.

**Checkpoint:** distinguish a database page, buffer-pool frame, record, and
filesystem block.

## Block 6 — Indexes and access methods

**Time:** 01:50–02:10 (20 minutes)  
**Book units:** DB14, DB24

- Ordered versus hash indexes.
- Dense/sparse, clustered/nonclustered, primary/secondary indexes.
- B-tree versus B+ tree; search, insertion, splitting, deletion, and range scans.
- Hashing, buckets, overflow, dynamic hashing purpose.
- Composite-index left-prefix behavior.
- Covering indexes and index-only scans.
- Bitmap, spatial, full-text, and other advanced index purposes.
- Write amplification, storage cost, and maintenance trade-offs.

**Output:** choose indexes for equality, range, ordering, and multi-column
queries; draw one B+ tree split.

**Checkpoint:** explain why more indexes can slow writes and why `(a,b)` does
not generally replace an index on `b`.

## Block 7 — Query execution and optimization

**Time:** 02:10–02:35 (25 minutes)  
**Book units:** DB15, DB16

- Scan, selection, projection, sorting, aggregation.
- Nested-loop, block nested-loop, index nested-loop, hash, and merge joins.
- Pipelining versus materialization.
- Logical rewriting and physical-plan selection.
- Heuristic/rule-based versus cost-based optimization.
- Cardinality/selectivity estimates, statistics, histograms.
- Cost models and join-order explosion.
- Reading `EXPLAIN`/`EXPLAIN ANALYZE`.

**Output:** choose join algorithms for three data-size/index/order scenarios and
trace one physical plan.

**Checkpoint:** explain why a logically equivalent query can have a radically
different execution cost.

## Block 8 — Transactions and concurrency control

**Time:** 02:35–03:00 (25 minutes)  
**Book units:** DB17, DB18

- ACID and transaction states.
- Schedules, conflicts, serial and conflict-serializable execution.
- Conflict versus view serializability.
- Precedence graphs.
- Recoverability, cascading aborts, strict schedules.
- Shared/exclusive locks, two-phase and strict two-phase locking.
- Lock granularity, intention locks, escalation.
- Deadlocks: prevention, detection, timeout, victim selection.
- Timestamp ordering, optimistic validation, MVCC.
- Thomas write rule and when an obsolete write may be ignored.
- Isolation levels and dirty/nonrepeatable/phantom anomalies.

**Output:** build one precedence graph and classify one schedule; map each
isolation level to anomalies it may allow.

**Checkpoint:** distinguish serializability from recoverability and 2PL from
strict 2PL.

## Block 9 — Logging, recovery, and durability

**Time:** 03:00–03:15 (15 minutes)  
**Book unit:** DB19

- Failure classes.
- Write-ahead logging.
- Undo versus redo information.
- Steal/no-steal and force/no-force.
- Checkpoints.
- Crash recovery phases and idempotent redo intuition.
- Backups, restore, replication, and recovery-point/recovery-time goals.

**Output:** trace one transaction through log records, commit, crash, redo, and
undo.

**Checkpoint:** explain why WAL must reach durable storage before a dirty data
page and before reporting commit.

## Block 10 — Architecture, parallelism, and distribution

**Time:** 03:15–03:35 (20 minutes)  
**Book units:** DB20, DB21, DB22, DB23

- Centralized, client-server, shared-memory/disk/nothing architectures.
- Partitioning/sharding and replication.
- Parallel scans, joins, aggregation, exchange/data movement.
- Distributed query planning.
- Distributed transactions, two-phase commit, blocking and failure.
- Consistency, availability, and failure assumptions.

**Output:** sketch a partitioned, replicated service and trace one distributed
transaction.

**Checkpoint:** distinguish replication from partitioning and two-phase locking
from two-phase commit.

## Block 11 — Remaining extensions and PostgreSQL synthesis

**Time:** 03:35–03:50 (15 minutes)  
**Book units:** DB26, DB27, DB29, DB30, DB31, DB32

- Blockchain databases and trust/consensus comparison.
- Formal relational query languages: relational algebra/calculus purpose.
- Relational-algebra unary/set/join/division operators; tuple and domain
  relational calculus; safe versus unsafe query intuition.
- Object databases and object-relational impedance mismatch.
- XML structure, querying, and storage.
- Information retrieval: inverted indexes, ranking, precision/recall.
- PostgreSQL case study: process architecture, storage, MVCC, WAL, indexes,
  planner, and `EXPLAIN` as integration points.

**Output:** one comparison table covering relational, document, object, XML,
search, blockchain, and distributed relational systems.

**Checkpoint:** state the workload and trade-off that would justify each model;
do not select a database by popularity alone.

## Final ten-minute oral pass

**Time:** 03:50–04:00 (10 minutes)

Explain without notes:

1. SQL request path from parser to durable commit.
2. B+ tree lookup and update cost.
3. Join algorithm selection.
4. Serializable transaction execution and deadlock handling.
5. WAL crash recovery.
6. Partitioning, replication, and distributed commit.

Record every answer that cannot be explained in two to four precise sentences
as a follow-up gap. This compressed pass does not close those gaps automatically.

## External curriculum reconciliation

The explicit checklist also covers the conceptual topics in the Scaler DBMS
course and TutorialsPoint DBMS tutorial. Scaler's MySQL installation and IMDB
dataset-loading lessons are environment setup rather than DBMS concepts; use
the plan's PostgreSQL practice database or an equivalent supplied dataset.
Product-specific syntax differences should be checked in the selected database,
while the mechanisms above remain the interview focus.

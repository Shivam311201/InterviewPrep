# Day-by-day progress

**Reconciled:** 13 December 2026. **Active SWE unit:** Day 4; generic boxing
exercise unanswered. **Active book unit:** OSTEP Chapter 37, Hard Disk Drives.
Chapter 36 was learner-marked done as conceptual exposure on 13 December.
Chapter 35 was learner-marked done as conceptual exposure on 13 December;
Chapter 34 was learner-marked done as conceptual exposure on
9 December; Chapter 33 was
learner-marked done as conceptual exposure on 8 December. The
programming/runtime pass is paused at Block 5 (Generational GC,
LOH, and managed leaks). Blocks 1–4 were learner-marked done as conceptual
exposure without independent assessment. The complete
[eight-block guide](../study-plan/programming-runtime-fundamentals-interview-guide.md)
exists; Blocks 5–8 remain unreviewed and not assessed.
Azure AI Search is learner-marked complete as conceptual exposure. Foundations
and Block 1B have detailed evidence; the planned Blocks 2–6 artifacts were not
produced.

On 13 December 2026, an off-track LLD revision artifact was added to capture a
learner-reported pattern strategy map with source link:
`notes/system-design/lld-patterns-reference.md`. This records conceptual
revision input only and does not change implementation, assessment, or mastery
status.

Study days are curriculum positions, not calendar dates. All 112 positions are
listed; every seventh day is rest/light recall. Future rows are not started even
when earlier detours introduced related material. Session closure is not full
completion: no day is newly declared fully complete during this migration.

Use [current state](current-state.md), [revision queue](revision-queue.md),
[daily syllabus](../study-plan/16-week-daily-schedule.md), and `daily-state.json`.
Update the matching row and JSON entry after every session; retain evidence and gaps.

## Separate OS-book track

This track does not advance the 112-day schedule by itself. OSTEP Chapters 1–2
and Semaphores Chapters 1–2 were read/taught and marked introduced on
22–23 November 2026. OSTEP Chapter 3 was read/taught on 24 November and marked
introduced; Chapters 4–10 were read/taught and marked introduced. The learner
reported Chapters 11–12 complete without a recorded lesson or assessment.
Chapter 13 was introduced and its detailed revisit was completed; Chapter 14
was taught in detail and marked introduced; Chapters 15–16 were taught in
detail and marked introduced; Chapter 17 was taught in detail and marked
introduced; Chapters 18–19 were taught in detail and marked introduced;
Chapter 20 was taught in detail and marked introduced; Chapter 21 was taught
and marked introduced; Chapter 22 was taught and marked introduced; Chapter 23
was taught and marked introduced; Chapter 24 was taught and marked introduced;
Chapter 25 was taught and marked introduced; Chapter 26 was taught and marked
introduced; Chapter 27 was taught and marked introduced; Chapter 28 was taught
and marked introduced; Chapter 29 was taught and marked introduced; Chapter 30
was taught and marked introduced; Chapter 31 was taught and marked introduced;
Chapter 32 was taught and marked introduced; Chapter 33 was paused for the
4 December programming/runtime pass and restarted from the beginning on
6 December. Additional multilevel page-table
and TLB translation problems with supplied solutions were reviewed; no
independent assessment result was produced.

Chapter 33 follow-ups compared a single-threaded event loop with a shared-queue
multithreaded crawler and a level-synchronous BFS crawler. They also corrected
overcomplicated Singleton synchronization: C++ function-local static
initialization is the preferred thread-safe solution; condition variables are
not needed merely to construct one instance.

On 8 December, the learner clarified that event-driven concurrency does not
remove per-request state. A thread model keeps the continuation in a call stack,
locals, current instruction, and blocked thread; an event-loop model keeps it
explicitly in connection objects, request buffers, phases, and offsets without
a dedicated blocked thread. The benefit is lower per-waiting-connection stack
and scheduler overhead, paid for with manual phase, partial-I/O, cleanup, and
lifetime management. The learner also distinguished the one-thread/one-core
teaching model from real loop-per-core and bounded-worker designs. The learner then marked Chapter 33 done. This closes the
teaching pass as conceptual exposure, not independent implementation,
assessment, mastery, or retained knowledge. Chapter 34 subsequently synthesized
safety, liveness, invariants, ordering, primitive selection, and thread/event
architecture trade-offs. The learner marked it done on 9 December as conceptual
exposure only. Chapter 35 then introduced persistence framing, failure models,
and durability boundaries and was learner-marked done on 13 December as
conceptual exposure only. Chapter 36 covered I/O-device mechanics (drivers,
interrupts, DMA, and control/data-path trade-offs) and was learner-marked done
on 13 December as conceptual exposure only. Chapter 37 is next.

On 1 December, the learner switched from Azure AI Search Block 1B back to the
OSTEP completion track. Chapter 33 was in progress at that point; it was paused
on 4 December for the programming/runtime pass and restarted on 6 December.
The session record identifies
asynchronous I/O and state management as closing work, then records a fair
producer-consumer semaphore detour and the scope of mutex/condition-variable
monitors. The supplied concurrency examples were reviewed, not compiled or
independently implemented. See the updated
[session record](../sessions/2026-11-24-ostep-chapters-3-plus.md).

Later on 1 December, the learner marked the current Azure AI Search interview
pass done. This closes the pass by learner decision without claiming the
unproduced Blocks 2–6 outputs, independent assessment, production experience,
or retention.

Finish all OSTEP
chapters in order before returning to Semaphores Chapter 3, which is paused after
signaling/rendezvous. These units have no independent assessment, implementation,
or delayed-recall evidence yet. See the
[session record](../sessions/2026-11-22-to-23-os-books-chapters-1-2.md).

| Week | Day | Syllabus | Session | Theory / practice / assessment | Mastery | Evidence |
|---:|---:|---|---|---|---|---|
| 1 | 1 | C# execution and language foundations | completed | partial / not verified / completed | developing | [record](../sessions/2026-10-25-csharp-day1-day2-assessment.md) |
| 1 | 2 | Value/reference semantics and parameter passing | completed | partial / partial / completed | developing | [record](../sessions/2026-10-25-csharp-day1-day2-assessment.md) |
| 1 | 3 | C# object model and OOP depth | completed | complete / partial / completed | developing | [record](../sessions/2026-10-29-to-31-csharp-day3.md); [record](../progress/scorecard.md) |
| 1 | 4 | Generics, delegates, events, exceptions, collections, LINQ | in progress | partial (constraints introduced) / not started / not started | not assessed | [record](../sessions/2026-11-01-csharp-day4.md) |
| 1 | 5 | Managed memory, GC, and resource-lifetime consolidation | not started | not started / not started / not started | not assessed | — |
| 1 | 6 | Week 1 assessment and consolidation | not started | not started / not started / not started | not assessed | — |
| 1 | 7 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 2 | 8 | OOP fundamentals and polymorphism | not started | not started / not started / not started | not assessed | — |
| 2 | 9 | Dispatch, construction, equality | not started | not started / not started / not started | not assessed | — |
| 2 | 10 | Interleaved DBMS introduction | not started | not started / not started / not started | not assessed | — |
| 2 | 11 | Iteration, deferred execution, exceptions | not started | not started / not started / not started | not assessed | — |
| 2 | 12 | Interleaved OS: process vs thread | not started | not started / not started / not started | not assessed | — |
| 2 | 13 | Week 2 assessment | not started | not started / not started / not started | not assessed | — |
| 2 | 14 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 3 | 15 | SOLID and dependency boundaries | not started | not started / not started / not started | not assessed | — |
| 3 | 16 | Testing and deterministic behavior | not started | not started / not started / not started | not assessed | — |
| 3 | 17 | Interleaved CN: request path basics | not started | not started / not started / not started | not assessed | — |
| 3 | 18 | Concurrency and synchronization | not started | not started / not started / not started | not assessed | — |
| 3 | 19 | Interleaved DBMS: SQL foundations | not started | not started / not started / not started | not assessed | — |
| 3 | 20 | Week 3 assessment and integration | not started | not started / not started / not started | not assessed | — |
| 3 | 21 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 4 | 22 | Pattern selection and object design | not started | not started / not started / not started | not assessed | — |
| 4 | 23 | Async/await foundations | not started | not started / not started / not started | not assessed | — |
| 4 | 24 | Interleaved OS/DBMS/CN recap | not started | not started / not started / not started | not assessed | — |
| 4 | 25 | LLD assignment: requirements and model | not started | not started / not started / not started | not assessed | — |
| 4 | 26 | LLD implementation and testing | not started | not started / not started / not started | not assessed | — |
| 4 | 27 | LLD mock and Phase I review | not started | not started / not started / not started | not assessed | — |
| 4 | 28 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 5 | 29 | Processes, system calls, and context switches | not started | not started / not started / not started | not assessed | — |
| 5 | 30 | Scheduling algorithms and metrics | not started | not started / not started / not started | not assessed | — |
| 5 | 31 | Virtual memory and address translation | not started | not started / not started / not started | not assessed | — |
| 5 | 32 | Synchronization and deadlocks | not started | not started / not started / not started | not assessed | — |
| 5 | 33 | OS resources, I/O, and C# connections | not started | not started / not started / not started | not assessed | — |
| 5 | 34 | OS oral assessment and weak-area repair | not started | not started / not started / not started | not assessed | — |
| 5 | 35 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 6 | 36 | Relational model, keys, SQL semantics | not started | not started / not started / not started | not assessed | — |
| 6 | 37 | Functional dependencies and normalization | not started | not started / not started / not started | not assessed | — |
| 6 | 38 | Interleaved OS: storage and durability | not started | not started / not started / not started | not assessed | — |
| 6 | 39 | Query execution and plans | not started | not started / not started / not started | not assessed | — |
| 6 | 40 | Transactions, isolation, and concurrency control | not started | not started / not started / not started | not assessed | — |
| 6 | 41 | Recovery and DBMS assessment | not started | not started / not started / not started | not assessed | — |
| 6 | 42 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 7 | 43 | Layering, IP, routing, NAT | not started | not started / not started / not started | not assessed | — |
| 7 | 44 | DNS and TCP lifecycle | not started | not started / not started / not started | not assessed | — |
| 7 | 45 | Interleaved OS/DBMS: connection resources | not started | not started / not started / not started | not assessed | — |
| 7 | 46 | HTTP versions and API behavior | not started | not started / not started / not started | not assessed | — |
| 7 | 47 | TLS, certificates, and secure requests | not started | not started / not started / not started | not assessed | — |
| 7 | 48 | Networking assessment and diagnosis | not started | not started / not started / not started | not assessed | — |
| 7 | 49 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 8 | 50 | Partial failure and communication | not started | not started / not started / not started | not assessed | — |
| 8 | 51 | Retries, timeouts, idempotency | not started | not started / not started / not started | not assessed | — |
| 8 | 52 | Interleaved DBMS: outbox and consistency | not started | not started / not started / not started | not assessed | — |
| 8 | 53 | Reliability patterns and graceful degradation | not started | not started / not started / not started | not assessed | — |
| 8 | 54 | Consistency and observability | not started | not started / not started / not started | not assessed | — |
| 8 | 55 | Reliability assessment | not started | not started / not started / not started | not assessed | — |
| 8 | 56 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 9 | 57 | Scaling and caching foundations | not started | not started / not started / not started | not assessed | — |
| 9 | 58 | Cache invalidation and hot keys | not started | not started / not started / not started | not assessed | — |
| 9 | 59 | Interleaved DBMS: partitioning and query patterns | not started | not started / not started / not started | not assessed | — |
| 9 | 60 | Replication and consistency | not started | not started / not started / not started | not assessed | — |
| 9 | 61 | Data-store choice, pagination, backpressure | not started | not started / not started / not started | not assessed | — |
| 9 | 62 | Scaling assessment | not started | not started / not started / not started | not assessed | — |
| 9 | 63 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 10 | 64 | Queues, pub/sub, event logs | not started | not started / not started / not started | not assessed | — |
| 10 | 65 | Locks, leases, retries, and DLQs | not started | not started / not started / not started | not assessed | — |
| 10 | 66 | Interleaved OS/C# concurrency | not started | not started / not started / not started | not assessed | — |
| 10 | 67 | Outbox, saga, orchestration/choreography | not started | not started / not started / not started | not assessed | — |
| 10 | 68 | Security and operations for messaging | not started | not started / not started / not started | not assessed | — |
| 10 | 69 | Messaging assessment | not started | not started / not started / not started | not assessed | — |
| 10 | 70 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 11 | 71 | Requirements, domain modeling, invariants | not started | not started / not started / not started | not assessed | — |
| 11 | 72 | Interfaces, persistence, and concurrency boundaries | not started | not started / not started / not started | not assessed | — |
| 11 | 73 | Interleaved DBMS/OS: LLD correctness | not started | not started / not started / not started | not assessed | — |
| 11 | 74 | LLD implementation | not started | not started / not started / not started | not assessed | — |
| 11 | 75 | Patterns and design trade-offs drill | not started | not started / not started / not started | not assessed | — |
| 11 | 76 | Timed LLD mock | not started | not started / not started / not started | not assessed | — |
| 11 | 77 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 12 | 78 | Requirements and non-functional goals | not started | not started / not started / not started | not assessed | — |
| 12 | 79 | Capacity estimation | not started | not started / not started / not started | not assessed | — |
| 12 | 80 | Interleaved DBMS/CN: API and data model | not started | not started / not started / not started | not assessed | — |
| 12 | 81 | Core architecture and data flow | not started | not started / not started / not started | not assessed | — |
| 12 | 82 | URL shortener/paste service assignment | not started | not started / not started / not started | not assessed | — |
| 12 | 83 | HLD presentation and critique | not started | not started / not started / not started | not assessed | — |
| 12 | 84 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 13 | 85 | Availability, durability, recovery | not started | not started / not started / not started | not assessed | — |
| 13 | 86 | Multi-region designs | not started | not started / not started / not started | not assessed | — |
| 13 | 87 | Interleaved CN/DBMS: cascading failure | not started | not started / not started / not started | not assessed | — |
| 13 | 88 | Deployment safety and security | not started | not started / not started / not started | not assessed | — |
| 13 | 89 | Observability and operational readiness | not started | not started / not started / not started | not assessed | — |
| 13 | 90 | Reliability mock | not started | not started / not started / not started | not assessed | — |
| 13 | 91 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 14 | 92 | Search and asynchronous indexing | not started | not started / not started / not started | not assessed | — |
| 14 | 93 | Feeds, notifications, fan-out | not started | not started / not started / not started | not assessed | — |
| 14 | 94 | Interleaved DBMS/CN: high-volume ingestion | not started | not started / not started / not started | not assessed | — |
| 14 | 95 | Files and asynchronous processing | not started | not started / not started / not started | not assessed | — |
| 14 | 96 | Two short HLD drills | not started | not started / not started / not started | not assessed | — |
| 14 | 97 | Data-intensive design assessment | not started | not started / not started / not started | not assessed | — |
| 14 | 98 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 15 | 99 | End-to-end request tracing | not started | not started / not started / not started | not assessed | — |
| 15 | 100 | Performance diagnosis | not started | not started / not started / not started | not assessed | — |
| 15 | 101 | Interleaved OS/C#/DBMS: resource bottlenecks | not started | not started / not started / not started | not assessed | — |
| 15 | 102 | Reliability and data correctness | not started | not started / not started / not started | not assessed | — |
| 15 | 103 | Integrated HLD with LLD component | not started | not started / not started / not started | not assessed | — |
| 15 | 104 | Full mock and retrospective | not started | not started / not started / not started | not assessed | — |
| 15 | 105 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |
| 16 | 106 | C#/.NET and OOP revision | not started | not started / not started / not started | not assessed | — |
| 16 | 107 | OS revision | not started | not started / not started / not started | not assessed | — |
| 16 | 108 | Interleaved DBMS/CN revision | not started | not started / not started / not started | not assessed | — |
| 16 | 109 | Distributed systems revision | not started | not started / not started / not started | not assessed | — |
| 16 | 110 | Timed LLD mock | not started | not started / not started / not started | not assessed | — |
| 16 | 111 | Timed HLD mock and plan closeout | not started | not started / not started / not started | not assessed | — |
| 16 | 112 | Rest | not started | not applicable / not applicable / not applicable | not applicable | — |

## Completion rule

Set `fully_complete` only with the scheduled required output and checkpoint
verified. Do not infer it from a score, taught topics, elapsed dates, or
`session: completed`. Days 1–3 retain developing mastery and unverified artifacts.
Keep detailed pending work in JSON/current state and dated mistakes in the recall queue.

## Publication

Standing permission granted on 1 November 2026: validate, commit, and push study
updates in this repository after each session, then verify the remote result.
A local save is not a commit or remote GitHub update.

# Revision queue

**Reconciled:** 30 November 2026. Dates below are recall targets, not proof that a
review happened. Past targets without a linked result are pending verification.
A correct short answer needs a follow-up explanation before closing a gap.

Do short recall blocks alongside the active day; do not restart entire earlier days.
Preserve old scorecard evidence and add a dated outcome after each actual attempt.

| ID | Gap / prompt | Priority | Evidence anchor | Recall targets (+1, +2, +4, +8, +15, +31 days) | State |
|---|---|---|---|---|---|
| R1 | Trace `new` versus `override` through base and derived references; explain virtual slots | High | Day 3 Q3, 31 Oct, 1/3 | 1 Nov, 2 Nov, 4 Nov, 8 Nov, 15 Nov, 1 Dec 2026 | Due 1 Nov; result pending |
| R2 | Choose interface, abstract class, or composition when a contract and shared validation/logging are required | High | Day 3 Q6, 31 Oct, 1.5/3 | 1 Nov, 2 Nov, 4 Nov, 8 Nov, 15 Nov, 1 Dec 2026 | Due 1 Nov; result pending |
| R3 | Separate RetryPolicy configuration from RetryHandler execution; explain transient failures and cancellation | Medium | Day 3 Q5, 31 Oct, 2/3 | 1 Nov, 2 Nov, 4 Nov, 8 Nov, 15 Nov, 1 Dec 2026 | Due 1 Nov; result pending |
| R4 | Explain explicit-interface access and why a snippet containing an invalid concrete call does not compile as a whole | Medium | Day 3 Q4, 31 Oct, 2/3; historical explanation corrected | 1 Nov, 2 Nov, 4 Nov, 8 Nov, 15 Nov, 1 Dec 2026 | Due 1 Nov; result pending |
| R5 | Enforce all BankAccount invariants; explain same-class private access and focused interfaces | Medium | Day 3 Q1/Q8, 31 Oct, 2/3 each; implementation skipped | 1 Nov, 2 Nov, 4 Nov, 8 Nov, 15 Nov, 1 Dec 2026 | Due 1 Nov; code/tests still unverified |
| R6 | Predict nullable `??`, `.Value`, `GetValueOrDefault()`, and `in` mutation/reassignment behavior | High | Day 2 assessment, 25 Oct, unanswered/unverified | 26 Oct, 27 Oct, 29 Oct, 2 Nov, 9 Nov, 25 Nov 2026 | Earlier targets pending verification; next target 2 Nov |
| R7 | Debug integer division; explain compile-time overload choice, `var` versus `dynamic`, and practical execution stages | Medium | Day 1 assessment, 25 Oct, corrections recorded | 26 Oct, 27 Oct, 29 Oct, 2 Nov, 9 Nov, 25 Nov 2026 | Earlier targets pending verification; next target 2 Nov |
| R8 | Trace boxing copies and exact-type unboxing before numeric conversion; produce annotated examples | High | Day 2 assessment, 25 Oct, integrated trace corrected to `5,3,3` | 26 Oct, 27 Oct, 29 Oct, 2 Nov, 9 Nov, 25 Nov 2026 | Earlier targets pending verification; next target 2 Nov |
| R9 | Older-to-younger references, write barriers/card tables; disposal versus GC; managed heap versus process memory | Medium | Existing memory/GC notes and provisional scorecard | Set new targets after an actual Day 5 recall attempt; original per-topic learning dates not reconstructed here | Retained; not newly reassessed |
| R10 | Distinguish constructed generic types; apply `class`, `struct`, `new()`, and interface constraints; explain `List<int>` boxing avoidance | High | Day 4 follow-up, 1 Nov; several corrections and final boxing prompt unanswered | 2 Nov, 3 Nov, 5 Nov, 9 Nov, 16 Nov, 2 Dec 2026 | Earlier targets missed; next target 2 Dec |
| R11 | OS book Chapters 1–2: virtualization/resource management, races/atomicity, semaphore wait/signal, and message ordering | Medium | 22–23 Nov book session; explanations and answered quizzes, no independent learner assessment | 24 Nov, 25 Nov, 27 Nov, 1 Dec, 8 Dec, 24 Dec 2026 | Introduced; independent recall not yet attempted |
| R12 | OSTEP Chapters 3–24: process state/APIs, scheduling, address spaces, C memory APIs, paging, TLBs, smaller page tables, swap, page faults, replacement policies, the VAX/VMS case study, and memory-virtualization synthesis | Medium | 24–28 Nov book session; Chapters 3–10 and 13–24 explained, Chapters 11–12 learner-reported complete, no independent assessment | 29 Nov, 30 Nov, 2 Dec, 6 Dec, 13 Dec, 29 Dec 2026 | Introduced; independent recall not yet attempted |
| R13 | Translate virtual to physical addresses using VPN/offset and multilevel directory/table fields; distinguish PFN selection from entry indexing | High | 28 Nov Chapter 20 follow-ups and post-Chapter-21 multilevel/TLB problems with supplied solutions | 29 Nov, 30 Nov, 2 Dec, 6 Dec, 13 Dec, 29 Dec 2026 | Instructor-guided practice reviewed; no independent result yet |
| R14 | Explain thread-private versus shared state, expand a shared increment into load/modify/store, and identify a race and critical section | Medium | 28 Nov Chapters 25–26; explanations and answered reviews, no independent assessment | 29 Nov, 30 Nov, 2 Dec, 6 Dec, 13 Dec, 29 Dec 2026 | Introduced; independent recall not yet attempted |
| R15 | Trace C++ `std::thread`, `join`, mutex RAII, `lock_guard` versus `unique_lock`, and condition-variable predicate waiting | High | 28 Nov Chapter 27; C++ re-explanation and syntax/consumer follow-ups, no independent assessment | 29 Nov, 30 Nov, 2 Dec, 6 Dec, 13 Dec, 29 Dec 2026 | Introduced with clarification; independent recall not yet attempted |
| R16 | Explain why check-then-set is not atomic; compare test-and-set spinning, yielding, sleeping locks, and queue-based fairness | Medium | 28 Nov Chapter 28; C++-first explanation and answered review, no independent assessment | 29 Nov, 30 Nov, 2 Dec, 6 Dec, 13 Dec, 29 Dec 2026 | Introduced; independent recall not yet attempted |
| R17 | Compare coarse and fine-grained locking for counters, linked lists, queues, and per-bucket hash tables; explain correctness and scalability trade-offs | Medium | 28 Nov Chapter 29; C++-first explanation and answered review, no independent assessment | 29 Nov, 30 Nov, 2 Dec, 6 Dec, 13 Dec, 29 Dec 2026 | Introduced; independent recall not yet attempted |
| R18 | Trace a C++ bounded queue using `notEmpty` and `notFull`; explain predicates, Mesa semantics, `unique_lock`, and `notify_one` versus `notify_all` | High | 28 Nov Chapter 30; C++-first explanation and answered review, no independent assessment | 29 Nov, 30 Nov, 2 Dec, 6 Dec, 13 Dec, 29 Dec 2026 | Introduced; independent recall not yet attempted |
| R19 | Implement and compare C++20 binary/counting semaphore patterns: ordering, multiplex, bounded buffer, readers-writers, and deadlock-free dining philosophers | High | 28–29 Nov Chapter 31; supplied code and multiple follow-up clarifications, no compiled or independent result | 30 Nov, 1 Dec, 3 Dec, 7 Dec, 14 Dec, 30 Dec 2026 | Introduced with clarification; independent implementation pending |
| R20 | Distinguish atomicity/order violations, deadlock, livelock, and starvation; apply the four deadlock conditions and global lock ordering | High | 29 Nov Chapter 32; C++ examples and answered review, no independent assessment | 30 Nov, 1 Dec, 3 Dec, 7 Dec, 14 Dec, 30 Dec 2026 | Introduced; independent recall not yet attempted |
| R21 | Compare event loops, shared-frontier multithreaded crawlers, condition-variable worker pools, and level-synchronous BFS termination | Medium | 29 Nov Chapter 33 follow-ups; instructor-provided C++ sketches and corrections, no compiled or independent result | 30 Nov, 1 Dec, 3 Dec, 7 Dec, 14 Dec, 30 Dec 2026 | Introduced with clarification; independent implementation pending |
| R22 | Implement a thread-safe C++ Singleton without unnecessary synchronization; explain local-static initialization versus locking every access | Medium | 29 Nov concurrency/design detour; several overcomplicated alternatives corrected to a Meyers Singleton | 30 Nov, 1 Dec, 3 Dec, 7 Dec, 14 Dec, 30 Dec 2026 | Introduced with clarification; independent implementation pending |
| R23 | Map LLD scenarios to the right pattern family and justify trade-offs for Singleton/Factory/Builder, Strategy/Observer/Command/Mediator/State/Template/Chain, and Decorator/Adapter/Composite | Medium | 13 Dec off-track learner-reported pattern strategy map from CodeWithAryan source; conceptual reference only, no implementation/assessment | 14 Dec, 15 Dec, 17 Dec, 21 Dec, 28 Dec 2026, 13 Jan 2027 | Introduced as revision artifact; independent implementation and timed defense pending |

## Review result format

Use the [readiness contract](../study-plan/swe-interview-readiness-contract.md):
2–4 due prompts per session, one weak and one previously strong item where
possible, with weekly mixed old-topic sampling after those topics are taught.
Resume an existing unanswered active prompt first when appropriate, then recall.
Do not reveal solutions before an attempt or turn missed dates into an unbounded quiz.

Record date, prompt, actual learner answer, score and denominator, correction,
follow-up result, evidence link, and next target. Do not advance dates merely
because the calendar passed. Preserve previous wrong answers.

An incorrect or hint-dependent attempt triggers a recorded repair and fresh
+1/+4-day checks from that attempt, without deleting earlier history. After stable
delayed recall, schedule +60/+90-day maintenance. Continue core-subject recall
during book extensions and independent tracks. The existing dated targets below
are not newly marked reviewed by this planning update.

## Implementation follow-through

- Day 4: complete the notification/event component with runnable tests, covering
  valid/invalid inputs, dependency interactions, and failure paths actually introduced.
- Day 5/6: finish BankAccount and resource-lifetime examples; record build/test results.
- Day 6: close Day 1/2 annotated traces/comparison table and Day 3 object/process
  artifacts, then assess the first week's syllabus. Record residual gaps separately.

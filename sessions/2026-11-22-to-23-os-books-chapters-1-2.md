# Alternating OS books — Chapters 1–2, 22–23 November 2026

**Sources:** supplied local OSTEP 0.90 and *The Little Book of Semaphores*
2.2.2 PDFs. The PDFs and extracted text are not committed.

**Sequence:** OSTEP 1, Semaphores 1, OSTEP 2, Semaphores 2.
**Status:** source read/taught; introduced only. No independent implementation,
formal assessment, or delayed-retention result exists.

The learner requested quizzes with answers included and does not answer each quiz
interactively. The learner signals chapter completion with `done`.

## OSTEP Chapter 1 — A Dialogue on the Book

Covered the book's three pillars: virtualization, concurrency, and persistence.
Recorded the authors' emphasis on learning through real projects and revisiting
material. The learner marked the chapter done.

## Semaphores Chapter 1 — Introduction

Covered synchronization constraints, serialization, mutual exclusion, sequential
versus concurrent execution, message ordering, nondeterminism, shared variables,
concurrent writes, lost updates, atomicity, and message-based exclusion.

Answered chapter puzzles included:

- possible execution paths for two writes and one print;
- maximum `10000` and minimum `2` for 100 threads performing 100 split
  read/write increments;
- one-message serialization for the reactor-lunch puzzle when the order is
  agreed in advance.

The learner asked why the minimum counter result is `2`. The explanation used a
delayed read of `0`, a stale write of `1`, a final read of `1`, and a delayed
last write of `2`; final value `1` is impossible because program order prevents
a thread from completing its later iterations before its first write.

The learner also pasted the reactor puzzle. The response distinguished the
one-message fixed-order solution from a more flexible request/token protocol.
The learner marked the chapter done.

## OSTEP Chapter 2 — Introduction to Operating Systems

Covered fetch/decode/execute, the OS as virtual machine/resource manager/system
call interface, CPU and memory virtualization, concurrency, persistence, design
goals, user/kernel mode, traps, multiprogramming, UNIX, Linux, and modern OS
history. Mechanism versus policy was introduced.

The learner requested explanations of two examples:

1. The looping `cpu.c` example: command-line arguments, validation, `Spin(1)`,
   repeated printing, termination with Ctrl+C, and its CPU-virtualization purpose.
2. The shared-counter pthread example: global shared state, non-atomic
   `counter++`, lost updates, thread creation, joining, and why `volatile` is not
   synchronization.

The learner separately asked about `Pthread_create` and `Pthread_join`. The
explanation covered all arguments, the `worker(void *)` signature, concurrent
start, waiting for completion, ignored return values, and the fact that joining
does not prevent races. The learner marked the chapter done.

## Semaphores Chapter 2 — Semaphores

Covered the book's integer-like semaphore model, atomic `wait`/`signal`, blocking
and waking, scheduler behavior after a wake, stored permissions, conceptual
positive/zero/negative values, `P`/`V` aliases, common initial values, and why
semaphore solutions are useful. Clarified that real implementations may represent
waiters differently while preserving the abstraction.

The learner marked the chapter done.

## Evidence boundary and next unit

- Ledger rows OS01, OS02, and S01–S08 advance from `planned` to `introduced`.
- No row advances to `practised`, `assessed`, or `retained`.
- The 112-day SWE schedule remains on Day 4; this book sequence is parallel.
- Sequence update on 24 November: finish OSTEP Chapters 3–50 before returning
  to the semaphore book. Semaphores Chapter 3 started, and signaling/rendezvous
  were taught; resume it later at mutex/multiplex. OSTEP Chapter 3 was completed
  as introduced on 24 November; Chapter 4 is next.

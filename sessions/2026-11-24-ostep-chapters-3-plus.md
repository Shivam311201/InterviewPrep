# OSTEP completion track — started 24 November 2026

**Source:** supplied local OSTEP PDF. The PDF and extracted text are not committed.
**Goal:** complete OSTEP Chapters 3–50 in order before returning to the semaphore
book. Quizzes include their answers; the learner marks a chapter done after reading.

## Chapter 3 — A Dialogue on Virtualization

**Status:** read/taught; introduced. No independent implementation, formal
assessment, or delayed-retention result exists.

Covered the physical-versus-virtual resource distinction, CPU time sharing,
state preservation, isolation, and the fact that virtualization creates an
abstraction rather than additional physical compute capacity. The answered
review distinguished a physical CPU from a process's virtual CPU and explained
why CPU-heavy processes slow down when sharing limited processors.

The learner marked Chapter 3 done on 24 November 2026.

## Chapter 4 — The Abstraction: The Process

**Status:** read/taught; introduced. No independent implementation, formal
assessment, or delayed-retention result exists.

Covered program versus process, CPU time sharing, policy/mechanism separation,
machine state, basic process API, process creation, running/ready/blocked states,
PCB/process-list bookkeeping, register context, zombie state, and the process
simulator's CPU/I/O scheduling policies. The answered review and homework
concepts distinguished ready from blocked and explained why overlapping CPU work
with I/O improves utilization.

The learner marked Chapter 4 done on 24 November 2026.

## Chapter 5 — Interlude: Process API

**Status:** read/taught; introduced. No independent implementation, formal
assessment, or delayed-retention result exists.

Covered `fork()`, return-value branching, nondeterministic parent/child order,
`wait()`/`waitpid()`, `exec()` replacement semantics, shell motivation,
redirection, pipes, signals, process inspection, and coding-homework behavior.

The learner requested simpler explanations for why `exec()` keeps the PID and
does not return, why zombies remain, and why shells combine `fork()` with
`exec()`. The learner also requested a beginner-first pipe explanation. The
follow-up used an OS-managed byte-tube model, two pipe ends, `dup2()`, inherited
descriptors, EOF, and the requirement to close unused write ends.

The learner marked Chapter 5 done on 25 November 2026.

## Chapter 6 — Mechanism: Limited Direct Execution

**Status:** read/taught; introduced. No independent implementation, formal
assessment, measurement run, or delayed-retention result exists.

Covered direct execution versus control, user/kernel modes, system-call traps,
trap tables, exceptions, cooperative versus timer-driven preemption, scheduler
policy versus context-switch mechanism, the two layers of saved context, kernel
stacks, nested interrupt concerns, and system-call/context-switch measurement.

Follow-up questions covered the typical OS-call path when launching a terminal
program, return-from-trap, the purpose of a per-thread kernel stack, and where
user/kernel stacks reside. The explanation clarified that both are RAM-backed
virtual memory, but kernel-stack pages are protected from user-mode access.

The learner marked Chapter 6 done on 26 November 2026.

## Chapter 7 — Scheduling: Introduction

**Status:** introduced; detailed revisit completed. No independent
implementation, formal assessment, simulator run, or delayed-retention result
exists.

Covered workload assumptions; turnaround and response metrics; FIFO and the
convoy effect; SJF; preemptive STCF; Round Robin; quantum versus context-switch
overhead; I/O overlap; and the limitation that real schedulers do not know
future job lengths.

The answered homework compared FIFO, SJF, and RR for equal and unequal job
lengths. It calculated response and turnaround times, characterized when FIFO
matches SJF, and derived response-time trends:

```text
SJF response(i) = sum of all earlier sorted job lengths
RR response(i) = (i - 1) * quantum
```

The RR quantum-1 completion calculation for jobs of lengths 100, 200, and 300
was independently simulated: completion times were 298, 499, and 600. These
were provided answers, not an independent learner assessment.

The learner marked Chapter 7 done on 26 November 2026.

## Chapter 8 — Scheduling: The Multi-Level Feedback Queue

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Covered MLFQ's priority queues, highest-priority selection, Round Robin within a
queue, high initial priority, feedback-based demotion, quantum versus allotment,
I/O behavior, starvation, periodic priority boosts, gaming through strategic
yields, improved CPU accounting, behavior changes, and tuning trade-offs.

The answered review distinguished quantum from allotment and explained why a
job must be demoted after exhausting its allotment even if it repeatedly yields.
These were provided answers, not an independent learner assessment.

The learner marked Chapter 8 done on 26 November 2026.

## Chapter 9 — Scheduling: Proportional Share

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Covered lottery scheduling; probabilistic ticket shares; random-winner
selection; ticket currency, transfer, and inflation; short-term unfairness;
stride and pass values; deterministic proportional sharing; new-job pass
initialization; and the unresolved policy problem of ticket assignment.

The answered review compared lottery and stride scheduling and calculated how
ticket ratios map to expected CPU shares and inverse stride sizes. These were
provided answers, not an independent learner assessment.

The learner marked Chapter 9 done on 26 November 2026.

## Chapter 10 — Multiprocessor Scheduling (Advanced)

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Covered multicore caches, cache coherence versus synchronization, shared queue
locking and scalability, cache affinity, single-queue multiprocessor scheduling,
multi-queue multiprocessor scheduling, load imbalance, migration, and work
stealing.

Follow-up explanations distinguished MLFQ's priority policy from SQMS/MQMS queue
placement. They used one global MLFQ for SQMS versus one local MLFQ per CPU for
MQMS, then explained SQMS lock contention, cache-line movement, and lost cache
affinity. These explanations were not an independent learner assessment.

The learner reported Chapter 10 and all chapters before Chapter 13 complete on
27 November 2026.

## Chapters 11–12 — CPU Summary and Memory-Virtualization Dialogue

**Status:** learner-reported complete; recorded as introduced. No lesson,
independent explanation, implementation, assessment, or retention evidence was
captured for either chapter.

The learner explicitly requested proceeding to Chapter 13 and stated that all
earlier chapters were complete on 27 November 2026.

## Chapter 13 — The Abstraction: Address Spaces

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Covered early physical-memory systems, multiprogramming, time sharing, the
address-space abstraction, code/data/heap/stack layout, virtual versus physical
addresses, relocation, hardware-enforced protection, sparse physical backing,
and the transparency, efficiency, and protection goals of memory
virtualization.

The answered review distinguished virtual pointers from physical addresses and
explained how identical virtual addresses in different processes can map to
different physical locations. These were provided answers, not an independent
learner assessment.

After initially marking the chapter done, the learner clarified that Chapter 13
needed a more detailed rather than high-level explanation. The follow-up
expanded the historical motivation, address-space regions, virtual-to-physical
mapping, per-process isolation, thread sharing, sparse mappings, faults, context
switch implications, and the transparency/efficiency/protection goals.

On 28 November 2026, the learner explicitly restarted Chapter 13 for a detailed
pass. The revisit covered the historical progression from direct physical
memory through multiprogramming/time sharing, address-space regions, virtual
versus physical placement, per-process mappings, context-switch implications,
permissions, controlled sharing, process/thread distinctions, and the three
virtualization goals. The learner marked the detailed revisit done on
28 November 2026.

## Chapter 14 — Interlude: Memory API

**Status:** read/taught; introduced. No independent implementation, formal
assessment, sanitizer run, or delayed-retention result exists.

A high-level and then detailed preview was provided before the learner clarified
that the requested detailed treatment was for Chapter 13. The resumed detailed
lesson covered stack versus heap lifetime, `malloc()`/`calloc()`/`realloc()`/
`free()`, size and overflow calculations, arrays and strings, pointer aliases,
ownership contracts, allocator metadata, undefined behavior, common memory
errors, fragmentation, userspace allocation versus OS mechanisms, and debugging
tools.

The answered review was provided by the instructor and does not constitute an
independent learner assessment. The learner marked Chapter 14 done on
28 November 2026.

## Chapter 15 — Mechanism: Address Translation

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Covered limited direct execution for memory, static versus dynamic relocation,
base-and-bounds translation, MMU checks, instruction/data translation,
privileged register updates, protection traps, hardware requirements, OS
allocation/reclamation duties, context-switch state, contiguous placement, and
internal fragmentation.

The answered review and worked translations were provided by the instructor and
do not constitute an independent learner assessment. The learner marked Chapter
15 done on 28 November 2026.

## Chapter 16 — Segmentation

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Covered per-segment base/bounds pairs, virtual-address decomposition, positive
and negative growth, segment tables, sharing, permissions, fine-grained
protection, external versus internal fragmentation, compaction, allocator
policies, OS responsibilities, and segmentation's limitations.

A follow-up clarified downward-growing stack translation: with a 4096-byte
segment slot and a 2048-byte stack, raw offsets 2048–4095 map to signed offsets
-2048 through -1 relative to the physical stack top. The worked raw offset 3500
became -596 and therefore remained within bounds. This explanation and the
answered review were instructor-provided, not an independent assessment.

The learner marked Chapter 16 done on 28 November 2026.

## Chapter 17 — Free-Space Management

**Status:** read/taught; introduced. No independent implementation, formal
assessment, allocator run, or delayed-retention result exists.

Covered free lists, splitting, coalescing, allocation headers, embedded free
nodes, size recovery, alignment, minimum block size, first/next/best/worst fit,
external and internal fragmentation, heap growth, segregated lists, slab/object
caches, buddy allocation, invariants, and time/space trade-offs.

The worked allocation traces and answered review were instructor-provided and
do not constitute an independent learner assessment. The learner marked Chapter
17 done on 28 November 2026.

## Chapter 18 — Paging: Introduction

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Covered fixed-size virtual pages and physical frames, VPN/offset decomposition,
per-process linear page tables, PTE validity and protection, PTBR-based PTE
lookup, binary and decimal translation traces, sharing, frame allocation,
external versus internal fragmentation, page-table size, page-size trade-offs,
and the two-memory-access translation cost without a cache.

The worked translations and answered review were instructor-provided and do not
constitute an independent learner assessment. The learner marked Chapter 18
done on 28 November 2026.

## Chapter 19 — Paging: Faster Translations (TLBs)

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Covered TLB entries, hits and misses, TLB miss versus page fault, spatial and
temporal locality, array traces, alignment, associative lookup, hardware- and
software-managed misses, recursive-miss avoidance, TLB versus PTE valid bits,
permissions, context-switch flushing, ASIDs and reuse, replacement policies,
TLB reach, effective access time, stale-entry invalidation, and multiprocessor
shootdowns.

The worked hit/miss traces and answered review were instructor-provided and do
not constitute an independent learner assessment. The learner marked Chapter
19 done on 28 November 2026.

## Chapter 20 — Paging: Smaller Tables

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Covered page-table size pressure, larger pages, segmentation/paging hybrids,
multilevel page tables, directory/index decomposition, space/time trade-offs,
inverted page tables, and hash-based alternatives.

Follow-up explanations focused on a two-level 32-bit translation with 4-KB
pages and 4-byte entries. The learner preferred binary over hexadecimal and
needed the roles separated clearly: the PDBR supplies the page-directory base;
the directory index selects a PDE; the PDE's PFN locates a second-level page
table; and the table index selects a PTE within it. The worked example used
directory index 1, table index 3, PDE PFN 5, and PTE PFN 9, producing physical
address `0x9004`. It also clarified that one PDE covers an existing 4-MB virtual
range rather than allocating 4 MB of physical memory.

The worked translations and answered review were instructor-provided and do
not constitute an independent learner assessment. The learner marked Chapter
20 done on 28 November 2026.

## Chapter 21 — Beyond Physical Memory: Mechanisms

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Covered swap space, resident versus non-resident pages, the present bit, page
faults, trap-and-handler control flow, locating a page on disk, obtaining or
evicting a physical frame, clean versus dirty victims, PTE/TLB updates,
instruction restart, and the distinction among TLB misses, page faults,
protection faults, and invalid accesses.

The answered review was instructor-provided and does not constitute an
independent learner assessment. The learner marked Chapter 21 done on
28 November 2026, while explicitly requesting more virtual-to-physical
address-mapping problems before continuing.

The follow-up practice combined multilevel page-table walks with TLB hits,
TLB misses, PDE/PTE address calculation, page faults, TLB refill, and final
physical-address formation. Problems and solutions were supplied together;
the learner marked the practice done on 28 November 2026. This records guided
review, not an independent translation result.

### Virtual-to-physical address practice with supplied solutions

These are instructor-provided practice problems and solutions. They preserve
the learner's preferred binary-first, step-by-step format and are not evidence
of an independent assessment result.

#### Problem 1 — Single-level paging

```text
Virtual address = 00101101 10100110
Page size = 256 bytes = 2^8
PTE[45] = PFN 7
```

Solution:

```text
VPN    = 00101101 = 45
Offset = 10100110 = 166

Physical address = (7 * 256) + 166
                 = 1958

Binary physical address = 00000111 10100110
                          PFN      offset
```

#### Problem 2 — Invalid page

```text
VPN = 20
PTE[20].valid = 0
```

Solution: no physical address is produced. The access is invalid, so hardware
traps into the OS.

#### Problem 3 — Valid page currently on disk

```text
VPN = 8
Offset = 50
valid = 1
present = 0
```

Suppose the OS loads the page into PFN 12. A page fault occurs first; after the
load:

```text
Physical address = (12 * 4096) + 50
                 = 49202
```

#### Problem 4 — Two-level page table

```text
PD index  = 2
PT index  = 5
Offset    = 100
Page size = 4096
PDBR      = 8192
PDE size  = 4 bytes
PDE[2]    = PFN 6
PTE[5]    = PFN 11
```

Solution:

```text
PDE address = 8192 + (2 * 4)
            = 8200

Page-table base = 6 * 4096
                = 24576

PTE address = 24576 + (5 * 4)
            = 24596

Physical address = (11 * 4096) + 100
                 = 45156
```

PFN 6 identifies the frame containing the page table, index 5 selects an entry
inside that table, and PFN 11 identifies the frame containing the actual data.

#### Problem 5 — Find the page-directory index

Each directory entry covers 4 MB. Which entry covers virtual address 10 MB?

```text
Directory index = floor(10 MB / 4 MB)
                = 2

Index 0 covers 0–4 MB
Index 1 covers 4–8 MB
Index 2 covers 8–12 MB
```

Therefore, 10 MB uses directory index 2.

### Multilevel page-table practice with a TLB

Assume a 32-bit virtual address divided as:

```text
10-bit PD index | 10-bit PT index | 12-bit offset
Page size = 4096 bytes
```

The TLB caches the final VPN-to-PFN mapping; it does not cache one page-table
level at a time in these examples.

#### Problem 6 — TLB hit

```text
PD index = 1
PT index = 3
Offset   = 4
TLB contains VPN 1027 -> PFN 9
```

Solution:

```text
VPN = (PD index * 1024) + PT index
    = (1 * 1024) + 3
    = 1027

Physical address = (9 * 4096) + 4
                 = 0x9004
```

Because this is a TLB hit, neither the PDE nor PTE needs to be read.

#### Problem 7 — TLB miss followed by a successful page-table walk

```text
PDBR = 0x1000
PD index = 1
PT index = 3
Offset = 4
PDE[1] contains PFN 5
PTE[3] contains PFN 9
```

Solution:

```text
PDE address = 0x1000 + (1 * 4)
            = 0x1004

Page-table base = 5 * 4096
                = 0x5000

PTE address = 0x5000 + (3 * 4)
            = 0x500C

Physical address = (9 * 4096) + 4
                 = 0x9004
```

The hardware can then cache `VPN 1027 -> PFN 9` in the TLB.

#### Problem 8 — TLB miss followed by a page fault

```text
PD index = 2
PT index = 5
Offset = 100
PDE[2] points to a page table in PFN 6
PTE[5].present = 0
```

Solution:

1. The TLB lookup misses.
2. The system reads PDE 2 and locates the second-level table in PFN 6.
3. It reads PTE 5 and finds `present = 0`.
4. Hardware traps into the OS page-fault handler.
5. Suppose the OS loads the page into PFN 12.
6. The OS updates the PTE; the translation is inserted into the TLB.
7. The faulting instruction restarts.

```text
Physical address = (12 * 4096) + 100
                 = 0xC064
```

Overall decision path:

```text
Check TLB
  |
  +-- hit  -> obtain PFN -> form physical address
  |
  +-- miss -> read PDE -> read PTE
                         |
                         +-- present     -> refill TLB -> form physical address
                         +-- not present -> page fault -> load page -> restart
```

## Chapter 22 — Beyond Physical Memory: Policies

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Covered the goal of page-replacement policy; the future-aware optimal policy as
a comparison baseline; FIFO and Belady's anomaly; random replacement; LRU and
the cost of exact recency tracking; Clock/second-chance approximation with use
bits; clean versus dirty eviction cost; and thrashing when active working sets
exceed available memory.

The answered review was instructor-provided and does not constitute an
independent learner assessment. The learner marked Chapter 22 done on
28 November 2026.

## Chapter 23 — Complete Virtual Memory Systems

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Used VAX/VMS as an integrated virtual-memory case study. Covered its 32-bit
addresses and 512-byte pages, the page-table pressure created by small pages,
separate P0/P1/system regions, upward-growing heap and downward-growing stack,
pageable process page tables with essential translation state kept resident,
replacement approximations, dirty-page clustering, demand-zero allocation, and
copy-on-write sharing followed by protection-fault-driven copying.

The answered review was instructor-provided and does not constitute an
independent learner assessment. The learner marked Chapter 23 done on
28 November 2026.

## Chapter 24 — Summary Dialogue on Memory Virtualization

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Synthesized the memory-virtualization section: private address spaces,
VPN/offset decomposition, TLB hit and miss paths, multilevel page-table walks,
valid/present/protection outcomes, page-fault handling, frame allocation or
replacement, dirty-page writeback, instruction restart, paging benefits and
costs, and the distinction between mechanisms and policies. An integrated
translation followed a TLB miss through PDE/PTE lookup, a non-present page,
loading into PFN 9, TLB refill, restart, and physical address `0x9004`.

The worked translation and answered review were instructor-provided and do not
constitute an independent learner assessment. The learner marked Chapter 24
done on 28 November 2026.

## Generalized interview approach for concurrency chapters

**Default interview foundation: shared state + mutex + condition variable +
correct predicate.** Treat this as a reusable monitor pattern for blocking
shared-memory problems, not as a claim that every concurrency requirement is
interchangeable.

1. Define the shared state and invariant; protect every access with the mutex.
2. Wait using `cv.wait(lock, predicate)` for the condition that permits progress.
   The predicate form rechecks after wakeups, including spurious wakeups.
3. Change the protected state under the lock, preserving the invariant.
4. After the state change, notify the relevant waiter(s), commonly after
   unlocking when that is safe and clear.
5. Explain termination and wakeup conditions, fairness assumptions, and how
   waiters make progress; account for cancellation and failure where relevant.

This is the default starting point when an interview asks for a correct
blocking shared-memory design. If the prompt explicitly requires a semaphore,
atomic operation, or lock-free progress, use and justify that requested
primitive instead.

## Chapter 25 — A Dialogue on Concurrency

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Introduced concurrency through multiple execution sequences, thread-private
registers/stacks versus shared code/heap/global state, the expansion of
`counter++` into load/modify/store, lost updates under interleaving, race
conditions, critical sections, atomicity, mutual exclusion, progress, fairness,
and synchronization overhead.

The lost-update trace and answered review were instructor-provided and do not
constitute an independent learner assessment. The learner marked Chapter 25
done on 28 November 2026.

## Chapter 26 — Concurrency: An Introduction

**Status:** read/taught; introduced. No independent implementation, formal
assessment, simulator run, or delayed-retention result exists.

Covered why threads are used for parallelism and overlapping CPU work with I/O;
shared process state versus per-thread program counters, registers, stacks, and
scheduling state; thread creation and context switching; the expansion of a
shared increment into load/add/store; interruption-driven lost updates even on
one CPU; race conditions, critical sections, atomicity, nondeterminism, and the
need for both mutual exclusion and condition-based waiting.

The execution traces and answered review were instructor-provided and do not
constitute an independent learner assessment. The learner marked Chapter 26
done on 28 November 2026.

## Chapter 27 — Interlude: Thread API

**Status:** read/taught; introduced. No independent implementation, formal
assessment, compiled program, or delayed-retention result exists.

Introduced thread creation, argument lifetime, joining, return values, mutexes,
condition variables, atomic release-and-sleep, predicate rechecking, signaling,
and common API mistakes. At the learner's request, the API was re-explained in
C++ with `std::thread`, `join()`, `std::ref`, `std::future`, `std::mutex`,
`std::lock_guard`, `std::unique_lock`, and `std::condition_variable`.

Follow-ups decomposed declarations such as
`std::lock_guard<std::mutex> guard(counterMutex)` into type, variable, and
constructor argument; contrasted simple scoped locking with the unlock/relock
flexibility required by condition variables; and traced a queue consumer that
waits on `!items.empty()`, atomically sleeps without holding the mutex,
reacquires it, rechecks the predicate, and removes an item.

The code and answered review were instructor-provided and were not compiled or
independently explained by the learner. The learner marked Chapter 27 done on
28 November 2026.

## Chapter 28 — Locks

**Status:** read/taught; introduced. No independent implementation, formal
assessment, compiled program, or delayed-retention result exists.

Explained lock correctness, fairness, and performance in C++-first terms.
Covered why ordinary Boolean check-then-set is racy; atomic test-and-set through
`std::atomic_flag`; spinlocks; compare-and-swap; yielding; sleeping locks and
wait queues; queue-based fairness; and why normal code should prefer
`std::mutex`, `std::lock_guard`, and `std::unique_lock` over handwritten locks.

The code and answered review were instructor-provided and were not compiled or
independently explained by the learner. The learner marked Chapter 28 done on
28 November 2026.

## Chapter 29 — Lock-based Concurrent Data Structures

**Status:** read/taught; introduced. No independent implementation, formal
assessment, compiled program, or delayed-retention result exists.

Covered correctness and scalability for lock-based structures in C++:
single-lock counters, approximate local counters with periodic global updates,
coarse-grained linked-list locking, node-level locking complexity, separate
queue head/tail locks, dummy nodes, per-bucket hash-table locks, and the
trade-offs between coarse and fine-grained synchronization. The lesson
emphasized starting with the simplest correct design and refining granularity
only after measured contention.

The code and answered review were instructor-provided and were not compiled or
independently explained by the learner. The learner marked Chapter 29 done on
28 November 2026.

## Chapter 30 — Condition Variables

**Status:** read/taught; introduced. No independent implementation, formal
assessment, compiled program, or delayed-retention result exists.

Built a C++ bounded queue around one mutex and separate `notEmpty`/`notFull`
condition variables. Covered producer and consumer predicates, `unique_lock`,
atomic unlock-and-sleep, reacquisition and predicate rechecking, Mesa semantics,
why notifications do not guarantee the predicate remains true, targeted
`notify_one()` calls, `notify_all()` and the thundering-herd cost, and changing
shared state under the mutex before notifying.

The code and answered review were instructor-provided and were not compiled or
independently explained by the learner. The learner marked Chapter 30 done on
28 November 2026.

## Chapter 31 — Semaphores

**Status:** read/taught; introduced. No independent implementation, formal
assessment, compiled program, or delayed-retention result exists.

Covered binary and counting semaphore semantics in C++20, zero-initialized
ordering, multiplex capacity limits, bounded-buffer `emptySlots`/`fullSlots`
coordination with a separate queue mutex, lock-order deadlock, readers-writers,
and dining philosophers. Standalone instructor-provided code covered ordering,
a three-permit multiplex, a bounded queue, readers-writers, and a deadlock-free
five-philosopher solution using a four-permit room semaphore.

Follow-ups simplified the readers-writers example with `std::shared_mutex`,
explained `std::shared_lock`, then implemented writer-preference readers-writers
coordination manually with a condition variable. Clarifications distinguished
waiting writers from an active writer, identified the dining example's output
mutex as console-only, distinguished binary fork semaphores from the
four-permit room semaphore, and proved why limiting five philosophers to four
competitors prevents circular deadlock while preserving concurrency.

The code was written by the instructor but not compiled in the repository or
independently implemented by the learner. The learner marked Chapter 31 done
on 29 November 2026.

## Chapter 32 — Common Concurrency Problems

**Status:** read/taught; introduced. No independent implementation, formal
assessment, compiled program, or delayed-retention result exists.

Covered non-deadlock atomicity and order violations; condition-variable
ordering; deadlock cycles; mutual exclusion, hold-and-wait, no preemption, and
circular wait; global lock ordering; C++ `std::scoped_lock` for multiple
mutexes; try-lock and retry trade-offs; and the distinctions among deadlock,
livelock, and starvation. Practical guidance included short critical sections,
consistent lock ordering, and avoiding slow or external calls while holding a
mutex.

The code and answered review were instructor-provided and were not compiled or
independently explained by the learner. The learner marked Chapter 32 done on
29 November 2026.

## Chapter 33 — Event-based Concurrency

**Status:** read/taught; learner-marked done on 8 December 2026; introduced.
No independent implementation, formal assessment, compiled program, or
delayed-retention result exists.

On 6 December 2026, the learner explicitly requested restarting Chapter 33
from the beginning. Treat the prior explanation as earlier exposure and teach
the chapter again mechanism-first: motivation, event-loop structure, readiness
APIs, nonblocking and partial I/O, asynchronous disk I/O, explicit request
state/manual stack management, hidden blocking, backpressure, multicore/hybrid
designs, failure modes, and interview follow-ups. Include supplied review
answers; do not mark the chapter complete until the learner says `done`.

The restarted lesson supplied:

- the contrast between thread-per-request and event-driven concurrency;
- the run-to-completion event-loop invariant;
- readiness notification versus operation completion;
- nonblocking descriptors, `EAGAIN`, partial reads/writes, framing, and
  level-triggered versus edge-triggered responsibilities;
- asynchronous disk I/O and bounded worker-pool fallback;
- manual stack management through explicit per-request state machines;
- backpressure, bounded queues, fairness, timeouts, cancellation, and stale
  completion protection;
- hidden blocking and CPU-heavy handler hazards;
- one-loop, loop-per-core, and event-loop-plus-worker designs;
- an end-to-end file-serving request trace and supplied interview answers.

This restart remains instructor-provided conceptual exposure. Chapter 33 is not
independently implemented, assessed, retained, or learner-marked complete.

On 8 December 2026, the learner reported that the restarted Chapter 33 lesson
was still difficult and not understood. Do not advance to Chapter 34. Re-explain
Chapter 33 from a single concrete web-server example, separating:

1. concurrency from parallelism;
2. blocking thread-per-request execution from one event-loop thread;
3. readiness notification from actual reads/writes and completion;
4. partial I/O from complete application messages;
5. automatic thread-stack state from explicit event-driven request state;
6. network nonblocking I/O from potentially blocking disk/database/DNS work;
7. responsiveness from capacity/backpressure;
8. a single event loop from multicore hybrid designs.

Treat edge-triggering, stale completions, and worker-pool details as later
extensions after the learner can trace one connection. This clarification is
new teaching evidence, not completion or assessment.

The learner then clarified the following understanding:

- Event-driven concurrency does not eliminate per-request state. It replaces
  implicit continuation state in a thread's call stack, local variables,
  current instruction, and blocked-thread record with explicit connection
  objects, request buffers, phases, and offsets.
- The benefit is not "no state." It is avoiding one blocked thread and a full
  reserved stack per waiting connection, reducing scheduler work and context
  switching. The trade-off is that application code must explicitly manage
  phases, partial I/O, cleanup, and object lifetime.
- In the simplest teaching model, one event-loop thread interleaves short
  nonblocking steps for many connections on one core.
- This model does not restrict the whole process to one core or eliminate
  multithreading. Real systems may run one event loop per core and use bounded
  worker threads or processes.
- Event loops fit large amounts of nonblocking, I/O-bound coordination.
  CPU-heavy work and operations that may block, including synchronous disk,
  DNS, or database calls, require genuine asynchronous APIs or bounded workers.
- The key dividing line is whether an operation can block or monopolize the
  event-loop thread, not merely whether it is labeled I/O.

These points are learner-clarified conceptual understanding. They are not
evidence of mastery, an independent implementation, a formal assessment, or a
delayed-retention result. The learner subsequently said `done` on 8 December
2026, closing Chapter 33 as conceptual exposure. Chapter 34 is the next
in-order unit.

Introduced a single-threaded event loop, readiness APIs such as
`select`/`poll`/`epoll`/`kqueue`, callback execution, why blocking a handler
stalls the loop, explicit request state across asynchronous operations,
offloading unavoidable blocking work to worker threads, and the multicore
trade-offs of one event loop.

Follow-up crawler examples compared a robust shared-frontier worker pool using
a condition variable and active-worker count with a simpler version whose idle
workers exit when the queue is temporarily empty. The learner correctly noted
that the remaining worker can continue crawling, so the simple version can
remain correct while losing parallelism. A level-synchronous BFS alternative
processed each depth in parallel and joined all workers before advancing,
simplifying termination at the cost of waiting for the slowest URL per level.
None of the crawler code was compiled or independently implemented.

A concurrency/design detour translated a Java-style lazy Logger Singleton to
C++. Initial responses overcomplicated construction with condition variables
and a mutex on every access. The corrected practical solution used a
function-local static (Meyers Singleton), whose initialization is thread-safe
since C++11 and which does not serialize later access merely to retrieve the
instance. This was an instructor correction, not an independent implementation.

On 1 December 2026, the learner switched from the paused Azure AI Search pass
back to completing OS. Resume Chapter 33 without repeating the already
introduced event-loop and crawler material. Close the chapter with asynchronous
I/O and completion notification, explicit continuation/state management,
hidden blocking operations, multicore limitations, hybrid event/thread designs,
and an end-to-end request trace. The learner will signal completion with
`done`; supplied review answers are teaching evidence, not independent
assessment.

The learner then requested a fair semaphore in a producer-consumer design.
Provide a C++20 FIFO semaphore whose `release()` transfers a permit directly
to the oldest queued waiter, preventing newcomer barging. Use separate fair
semaphores for empty and filled slots plus a short buffer mutex. Clarify that
this guarantees FIFO permit grants within each waiter class, not global
producer-versus-consumer ordering or deterministic execution after a permit is
granted. No C++ compiler was available locally, so record the example as
reviewed instructor-provided code, not compiled or learner-owned evidence.

The learner then asked whether every concurrency problem can technically be
solved with a condition variable, mutex, and global variable. Correct the scope:
mutex plus condition variable plus mutex-protected shared state can express
many blocking shared-memory synchronization patterns as a monitor, including
semaphores, barriers, bounded buffers, readers-writers policies, and ordering.
It is not a universal solution for distributed coordination, interrupt/signal
contexts, nonblocking progress requirements, crash tolerance, or problems whose
state is not in one shared address space. Also distinguish expressive power
from a correct design: predicates, invariants, `while` waits, lock discipline,
termination, fairness, cancellation, and failure handling remain necessary.

The learner then supplied a `FairSemaphore` implementation using an integer
permit count, an internal mutex, a FIFO `deque<Waiter*>`, and one stack-local
waiter/condition variable per blocked caller. The central direct-handoff
mechanism is conceptually correct: `release()` removes the oldest waiter, marks
it granted, and notifies it without incrementing the shared permit count, so a
new caller cannot steal that reserved permit.

Corrections and boundaries:

- Construct it as `FairSemaphore fs(1)` for mutual exclusion; `FairSemaphore
  fs;` does not compile because there is no default constructor.
- FIFO means queue insertion order after acquiring the internal mutex, not
  wall-clock call order or guaranteed OS scheduling after a grant.
- With stack-local raw waiter pointers, notifying while still holding the mutex
  is necessary for lifetime safety. Unlock-then-notify would require owned
  waiter lifetime, such as `shared_ptr`.
- Make the fast-path invariant explicit with `permits > 0 &&
  waitQueue.empty()`, validate nonnegative initial permits, explicitly delete
  move operations, and never destroy the semaphore while callers are waiting.
- A granted but unscheduled thread owns the permit, which preserves no-barging
  fairness but can cause convoying. Use an RAII permit guard around critical
  sections so exceptions or early returns cannot leak permits.

This is meaningful learner-supplied design evidence, but it was not compiled or
stress-tested because no local C++ compiler was available.

### Learner-supplied fair semaphore — reviewed version

```cpp
#include <condition_variable>
#include <deque>
#include <mutex>
#include <stdexcept>

class FairSemaphore {
    struct Waiter {
        std::condition_variable cv;
        bool granted = false;
    };

    int permits;
    std::mutex mtx;
    std::deque<Waiter*> waitQueue;

public:
    explicit FairSemaphore(int initialPermits) : permits(initialPermits) {
        if (initialPermits < 0) {
            throw std::invalid_argument("permits cannot be negative");
        }
    }

    FairSemaphore(const FairSemaphore&) = delete;
    FairSemaphore& operator=(const FairSemaphore&) = delete;
    FairSemaphore(FairSemaphore&&) = delete;
    FairSemaphore& operator=(FairSemaphore&&) = delete;

    void acquire() {
        std::unique_lock<std::mutex> lock(mtx);

        if (permits > 0 && waitQueue.empty()) {
            --permits;
            return;
        }

        Waiter waiter;
        waitQueue.push_back(&waiter);
        waiter.cv.wait(lock, [&waiter] {
            return waiter.granted;
        });
    }

    void release() {
        std::unique_lock<std::mutex> lock(mtx);

        if (waitQueue.empty()) {
            ++permits;
            return;
        }

        Waiter* next = waitQueue.front();
        waitQueue.pop_front();
        next->granted = true;

        // Keep the lock through notification because next points to a
        // stack-local waiter that is destroyed when acquire() returns.
        next->cv.notify_one();
    }
};
```

Mutual-exclusion usage:

```cpp
FairSemaphore semaphore(1);

semaphore.acquire();
// Critical section. Use an RAII guard in production so exceptions and early
// returns cannot skip release().
semaphore.release();
```

The FIFO guarantee begins when a waiter acquires the internal mutex and enters
`waitQueue`. A direct grant reserves the permit for that waiter even if the OS
does not schedule it immediately. This prevents barging but may cause convoying.
The semaphore must outlive all waiting callers.

## Chapter 34 — Summary Dialogue on Concurrency

**Status:** read/taught; learner-marked done on 9 December 2026; introduced.
No independent implementation, formal assessment, or delayed-retention result
exists.

The lesson synthesizes Chapters 26–33 around four questions:

1. What shared state or ordering constraint must be correct?
2. Is the required property safety, liveness, or both?
3. Which mechanism expresses the requirement most directly: mutex, condition
   variable, semaphore, or event-driven state machine?
4. Does the architecture need parallel CPU execution, scalable I/O waiting, or
   a hybrid of event loops and bounded workers?

The teaching distinguishes mutual exclusion from ordering, mechanism from
policy, and data-race freedom from complete correctness. It preserves the
remaining risks of deadlock, starvation, livelock, unfairness, hidden blocking,
incorrect predicates, premature termination, and overload. Chapter 34 remains
open until the learner says `done`.

The learner subsequently said `done` on 9 December 2026. This closes the
Chapter 34 teaching pass as conceptual exposure without claiming independent
implementation, assessment, mastery, or retention. Chapter 35 is the next
in-order unit.

## Chapter 35 — A Dialogue on Persistence

**Status:** read/taught; learner-marked done on 13 December 2026; introduced.
No independent implementation, formal assessment, or delayed-retention result
exists.

The lesson introduces persistence as survival of data beyond process exit,
reboot, and loss of volatile memory. It separates persistence from mere object
lifetime and from replication, then previews the mechanism chain developed in
Chapters 36–45: device communication, disks, RAID, files/directories, file-system
implementation, placement, crash consistency, log structuring, and integrity.
The teaching uses an explicit failure model: ordinary process termination,
power loss, torn or reordered writes, device failure, and broader correlated
failures require different guarantees. The learner subsequently said `done` on
13 December 2026, closing Chapter 35 as conceptual exposure only.

## Chapter 36 — I/O Devices

**Status:** read/taught; learner-marked done on 13 December 2026; introduced.
No independent implementation, formal assessment, or delayed-retention result
exists.

Chapter 36 begins device-facing persistence mechanics: command protocol
boundaries, programmed I/O versus interrupt-driven completion, DMA data movement
to reduce CPU copy overhead, and the role of drivers in normalizing device
differences for higher OS layers. The learner subsequently said `done` on
13 December 2026, closing Chapter 36 as conceptual exposure only.

## Chapter 37 — Hard Disk Drives

**Status:** in progress; conceptual lesson started on 13 December 2026. No
independent implementation, formal assessment, or delayed-retention result
exists.

Chapter 37 begins physical disk performance mechanics: tracks/sectors/cylinders
as a mental model, seek plus rotational plus transfer latency composition,
workload locality effects, and scheduling trade-offs that motivate policies
such as SSTF and SCAN-family approaches.

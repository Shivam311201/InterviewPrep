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

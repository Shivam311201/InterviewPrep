# Session Log — C# OOP, References, Managed Memory, and GC

## Continuation index — 1 November 2026

### Plan review, version 1.2

The learner requested an interview-readiness audit, implementation-based OOP/OS/
DBMS questions, rigorous LLD/HLD assessments, and continued recall of old topics.
They also supplied OSTEP and The Little Book of Semaphores and asked for
book-backed OOP/DBMS coverage using the existing references.

The supplied OS contents were inspected locally: OSTEP 0.90 (50 chapters) and
semaphore book 2.2.2 (nine chapters plus appendices). DBMS uses the selected
Database System Concepts seventh edition's author chapter inventory; the old
Java reference remains thematic because its exact edition/contents are unavailable.
Modern C# semantics use official supplements rather than assumed Java equivalence.

The [readiness contract](study-plan/swe-interview-readiness-contract.md),
[book coverage](study-plan/book-coverage.md), ledger, and
[assessment bank](assessments/swe-interview-bank.md) add runnable labs, real SQL/
isolation/plan experiments, mixed weekly rounds, evidence gates, and ongoing
delayed revision. Full-book extensions are explicit; 16 weeks is not a promise
to master every textbook at 10–12 hours/week.

**No new learner answers, grades, completed labs, or recall results were produced
by this plan review.** Day 4's generics prompt and the historical scorecard remain
unchanged. The independent AI/ML track is not replaced or credited as SWE evidence.

This file preserves the earlier records below. Continue from
[current state](progress/current-state.md), not an older “next session” paragraph.

- [Day 3, 29–31 October: preserved question/answer history and corrected assessment](sessions/2026-10-29-to-31-csharp-day3.md)
- [Day 4, 1 November: generics introduction and exact unanswered exercise](sessions/2026-11-01-csharp-day4.md)
- [All 112 daily states](progress/daily-progress.md) and [revision queue](progress/revision-queue.md)

The migration reconciles chat numbering with the daily schedule, retains Day 1/2
gaps without restarting those days, and preserves Day 3's corrected **22.5/30**
score. No new quiz answers or runnable test evidence were produced. The learner
subsequently authorized this migration's publication and ongoing study-state
check-ins for InterviewPrep on 1 November 2026. Validate, commit, push, and verify
remote results after each session; surface failures rather than claiming success.

### Follow-up learning — 1 and 22–23 November 2026

The learner completed the original Day 4 `Box<T>` exchange and continued through
generic invariance, common constraints, `Factory<T>`, interface constraints, and
type inference. Several misconceptions were corrected; no formal score or
runnable evidence was created. The exact next SWE prompt is the boxing avoided
by `List<int>` compared with non-generic `ArrayList`.

The learner then began a separate end-to-end alternating book sequence using the
supplied OSTEP 0.90 and semaphore-book 2.2.2 PDFs. OSTEP Chapters 1–2 and
Semaphores Chapters 1–2 were read/taught and marked introduced. Follow-up
questions covered the minimum lost-update result, message-based mutual exclusion,
the OSTEP CPU and pthread examples, and create/join semantics. No independent
assessment, implementation, or retention evidence was claimed.

Evidence:

- [Day 4 generics follow-up](sessions/2026-11-01-csharp-day4.md)
- [OSTEP/Semaphores Chapters 1–2](sessions/2026-11-22-to-23-os-books-chapters-1-2.md)
- [Book ledger](study-plan/book-coverage.csv)

Sequence update: Semaphores Chapter 3 began and covered signaling/rendezvous.
On 24 November, the learner chose to pause it and complete OSTEP end to end
first. OSTEP Chapters 3–10 were read/taught and marked introduced. The learner
reported Chapters 11–12 complete without a recorded lesson or assessment.
Chapter 13 was introduced and its detailed pass was completed on 28 November;
Chapters 14–15 were then taught in detail and marked introduced; Chapter 16 is
also taught in detail and marked introduced; Chapter 17 was taught in detail
and marked introduced; Chapter 18 was taught in detail and marked introduced;
Chapter 19 was taught in detail and marked introduced; Chapter 20 was taught in
detail and marked introduced; Chapter 21 was taught and marked introduced;
Chapter 22 was taught and marked introduced; Chapter 23 was taught and marked
introduced; Chapter 24 was taught and marked introduced; Chapter 25 was taught
and marked introduced; Chapter 26 was taught and marked introduced; Chapter 27
was taught and marked introduced; Chapter 28 was taught and marked introduced;
Chapter 29 was taught and marked introduced; Chapter 30 was taught and marked
introduced; Chapter 31 was taught and marked introduced; Chapter 32 was taught
and marked introduced; Chapter 33 is active, with follow-ups on event loops,
multithreaded/BFS crawler coordination, and thread-safe Singleton initialization.
Additional
multilevel page-table and TLB translation
problems were reviewed with supplied solutions before continuing; this was not
an independent assessment.
Chapter 5 required follow-up explanations of `exec()`, zombies,
shell creation, and pipes. Chapter 6 required follow-ups on launching terminal
programs, return-from-trap, and kernel stacks. Chapter 7 included answered
scheduling calculations and response-time equations; these were not an
independent assessment. Semaphores Chapter 3 will later resume at mutex/multiplex. The 112-day
SWE schedule remains on Day 4.

### Off-track LLD pattern reference — 13 December 2026

The learner requested a side-track repository update to capture a commonly used
LLD pattern strategy map and a source link. The note was added at:

- [LLD pattern strategy reference](notes/system-design/lld-patterns-reference.md)

Source link recorded in that note:

- https://codewitharyan.com/system-design/low-level-design

This update is a conceptual revision artifact only. It is not treated as
independent implementation evidence, a scored assessment, or mastery.

This is a structured record of the lesson's questions, follow-ups, corrections, and concepts. Quiz questions are recorded in `assessments/quizzes/memory-gc-quiz.md`; topic notes are in `notes/csharp-oop/memory-and-gc.md`.

> Transcript fidelity note: Questions and answers that are available verbatim in the conversation are preserved as closely as possible. One earlier long user-pasted Java GC-roots explanation is represented by its subject and the discussion points, rather than reconstructed as a verbatim quote.

## A. Questions asked by the user

### 1. Stack, heap, and references
**User's question:** “where stack/heap come into references”

**What we covered**
- A class variable usually contains a reference to an object, not the full object inline.
- Conceptually, method-call state and local variables/parameters belong to a thread's execution state/stack frame, but the JIT may keep values in registers or optimize locals away.
- Managed objects are generally allocated on the managed heap.
- Do not simplify this to “value types always stack, reference types always heap.”
- A value-type field such as `int Age` can be embedded in a heap-allocated class object.
- Passing a class variable by value copies the reference, so a method can mutate the shared object.
- Reassigning the local parameter does not reassign the caller's variable unless `ref`/`out` semantics are used.
- When a method returns, the object can outlive its frame if still reachable; otherwise it becomes eligible for GC, not necessarily collected immediately.

### 2. Java GC roots / reachability explanation
**User's request:** Asked whether their understanding of Java GC roots was correct, sharing a detailed explanation.

**Discussion points**
- GC determines liveness from roots and reachable object graphs.
- Reachability is transitive; cycles can be collected if disconnected from all roots.
- Static references can retain objects and cause memory leaks.
- A local variable is not necessarily considered live for the entire lexical method; JIT liveness analysis matters.
- Class-loader unloading and static roots have runtime-specific details.
- Active thread execution state can keep objects alive.
- “Busy monitors are GC roots” is too broad; monitor use alone does not imply permanent retention.
- JNI local and global references have different lifetime rules.
- Out-of-memory errors do not always mean unreachable objects are being retained; possible causes include legitimate live-set size, heap limits, native memory, or other constraints.
- .NET has a similar reachability model, but exact root types and runtime details differ.
- .NET may move objects while compacting and update references; pinning can temporarily prevent movement.
- The managed heap is virtual address space, not synonymous with physical RAM.
- `Dispose()` is not object destruction or GC.

### 3. Generational GC behavior
**User's question:** “no so I am able to get how does collection happen for each gen like is there diffeence in freq or collection method”

**What we covered**
- Gen 0 collections are typically most frequent and cheapest.
- Gen 1 collections normally collect Gen 0 and Gen 1.
- Gen 2 collections cover Gen 0, Gen 1, and Gen 2, and are typically broader and more expensive.
- There is no fixed timer per generation; the runtime reacts to allocation budgets, allocation patterns, memory pressure, and GC configuration.
- The underlying tracing/reclamation principles are broadly similar; collection scope and bookkeeping differ.
- Gen 2 background collection may allow managed threads to run during much of the collection, though some phases require pauses.
- Large objects generally live on the LOH, which is normally collected as part of Gen 2 collections.

### 4. Request to record learning in GitHub
**User's request:** Asked to commit all OOP, memory, GC, Gen 0/1/2 learning, questions, and quizzes to `Shivam311201/InterviewPrep`.

**Follow-up clarification:** Asked that all questions asked by both user and assistant, every important topic and detail, and all quizzes be checked in.

**Status:** The GitHub integration initially returned HTTP 403 “Resource not accessible by integration” on write attempts. After the user reported granting permission, writes succeeded; the initial README, topic notes, and quiz file have now been committed. See repository history and README for the current record.

## B. Questions asked by the assistant

These are the question prompts asked during the lesson, with the recorded answer and learning point.

### 1. Return value and object reference
**Prompt:** If `CreateAccount()` returns a new object, what happens when the method returns?

**User response:** Chose B; the explanation suggested the reference would be put on the stack after return.

**Evaluation:** Correct option, but refine the explanation: the caller receives the returned reference and may store it in a caller variable. There is no special rule that moves the reference to the stack. The object remains alive while reachable.

### 2. Mutation versus parameter reassignment
**Prompt:** In `ChangeBalance(BankAccount account)`, the method mutates `account.Balance` to 900, then reassigns the local parameter to a new object with balance 200. What does `result.Balance` print?

**User response:** 900.

**Learning point:** Class references are passed by value by default. The reference is copied, so the method can mutate the shared object but cannot replace the caller's variable merely by reassigning its local parameter.

### 3. `ref` parameter
**Prompt:** What changes if the method receives `ref BankAccount account` and replaces it with a new object whose balance is 200?

**User response:** Correctly predicted 200.

**Learning point:** `ref` lets the method operate on the caller's variable rather than a copied reference value.

### 4. Aliasing and reassignment
**Prompt:** Two objects `a` and `b` are created, then `b = a`, followed by `b.Balance = 700`. What are the two printed values, and how many objects were initially created?

**User response:** Both values are 700; two objects were initially created.

**Learning point:** Assignment copies the reference; it does not clone an object. The second object may become eligible for GC if no other references reach it.

### 5. Both references set to null
**Prompt:** `BankAccount a = new(); BankAccount b = a; a = null; b = null;` What happens to the object?

**User response:** It becomes eligible for GC, but is not necessarily collected immediately. Reasoning was initially not supplied.

**Learning point:** Eligibility and actual collection timing are distinct.

### 6. Static field retaining an object
**Prompt:** A static field `savedAccount` references an account with balance 100. What does the static field retain?

**User response:** Correctly explained that the reference still reaches the object.

**Learning point:** Say the field holds a reference to the object; avoid assuming the language-level model is literally a raw address.

### 7. Clearing a static field
**Prompt:** What happens when `savedAccount = null` and no other references exist?

**User's initial misconception:** Suggested `Dispose` would be called when the reference is set to null.

**Correction:** Setting a reference to null does not call `Dispose()`. The object becomes eligible for GC only if no other paths reach it.

### 8. FileStream disposal
**Prompt:** What happens after a `FileStream` is disposed?

**User's initial response:** Said it depends on implementation of Dispose.

**Clarification:** The documented `FileStream` disposal behavior releases underlying file resources. The managed `FileStream` object may still exist until GC reclaims it.

**User follow-up:** Correctly selected that the object can still exist while the handle has been released.

### 9. Static list and memory leak
**Prompt:** A static list retains request objects after they are logically no longer needed. Can GC reclaim them?

**User response:** Correctly identified that the static list keeps them reachable.

**Learning point:** A managed memory leak can be caused by unintended retention of reachable objects.

### 10. Does GC immediately return memory to the OS?
**Prompt:** After objects become unreachable, are they immediately collected and is their memory immediately returned to the operating system?

**User response:** Correctly reasoned that collection is not immediate and learned that the runtime may retain heap memory for reuse.

**Learning point:** Reclaimed object memory and OS-visible process working set are different metrics.

### 11. Does `GC.Collect()` guarantee lower process memory?
**Prompt:** Does explicit collection guarantee that process memory immediately decreases?

**User response:** Correctly said no, and chose to investigate reachable objects and managed heap/allocation metrics first.

**Learning point:** Inspect allocation rate, retained objects/root paths, heap metrics/dumps, and native memory as relevant; do not assume manual GC is the fix.

### 12. Generational GC basics
**Prompt:** Why are Gen 0, Gen 1, and Gen 2 useful?

**User response:** Initially did not know the generation model.

**Learning point:** Gen 0 is the youngest and most frequently collected; survivors may be promoted. Gen 1 is an intermediate generation; Gen 2 holds longer-lived survivors. Generations are not permanent homes.

### 13. Unreachable Gen 2 object
**Prompt:** Can an unreachable Gen 2 object be reclaimed?

**User response:** B — yes.

**Learning point:** Generation reflects collection history/age, not immunity from collection.

### 14. Gen 0 collection and older-generation references
**Prompt:** A service allocates many short-lived objects. Gen 0 fills up, so .NET performs a Gen 0 collection. Which statement is most accurate?

A. The GC collects only unreachable Gen 0 objects, and every object in Gen 1 and Gen 2 is ignored completely.  
B. The GC primarily collects Gen 0, but it must account for references from older generations into Gen 0.  
C. The GC always collects Gen 0, Gen 1, and Gen 2 together.  
D. Gen 0 objects cannot reference Gen 2 objects.

**User response:** A.

**Correct answer:** B.

**Learning point:** A reachable older object can reference a young object. .NET uses a write barrier and tracking structures such as a card table to track relevant older-to-younger references. It does not need to fully scan all older objects on every Gen 0 collection.

### 15. Why are generational GCs efficient?
**Prompt:** A service creates many short-lived objects and retains a small cache for hours. Why is generational GC a good fit?

**User response:** “bcz short lived can easilty be cleared in gen0 and those who survied can be promoted to 1 and 2 accordignly”

**Evaluation:** Correct. Interview-ready version: Most objects are short-lived, so frequent Gen 0 collections reclaim many dead objects cheaply. Survivors may be promoted and older generations can be collected less frequently. Survival does not guarantee an object reaches Gen 2.

### 16. Transitive reachability across generations
**Prompt:** A reachable Gen 2 `Parent` references a Gen 0 `Child`. Why can't the GC reclaim `Child` just because it has no direct reference from a GC root?

**User response:** “because of transitive reference”

**Evaluation:** Correct core concept. The root reaches Parent; Parent reaches Child, so Child is transitively reachable and must survive. The runtime tracks relevant older-to-younger references.

### 17. Removing the root of an object graph
**Prompt:** `savedParent` roots Parent, and Parent references Child. If `savedParent = null` and there are no other references, what happens?

**User response:** B — both become eligible for collection.

**Learning point:** Both objects are unreachable from roots, even though Parent references Child. Unreachable cycles can be collected. Collection is not immediate.

### 18. Follow-up not yet answered
**Prompt:** A Gen 2 Parent remains reachable and references a Gen 0 Child. During Gen 0 collection, why can't the GC reclaim Child simply because Child has no direct root reference?

**Expected answer:** Reachability is transitive. The runtime must account for the older-to-younger reference; write barriers/card tables help it do so without fully scanning the entire older heap every young collection.

### 19. OS transition question asked at the end
**Prompt:** “What is the difference between a program and a process?”

**Status:** Not yet answered. This is the transition to the OS fundamentals track.

## C. Important concepts checklist

- [x] Class vs. object
- [x] Reference assignment and aliasing
- [x] Object mutation vs. reference reassignment
- [x] Default pass-by-value semantics for class parameters
- [x] `ref` parameter semantics
- [x] Conceptual stack/thread execution state vs. managed heap
- [x] Why value types are not always on the stack
- [x] GC roots and transitive reachability
- [x] Unreachable object graphs and cycles
- [x] Static references and managed memory leaks
- [x] GC eligibility vs. collection timing
- [x] Managed heap vs. process working set/OS memory
- [x] Why `GC.Collect()` is not a general memory fix
- [x] `Dispose()` vs. GC
- [x] Gen 0 / Gen 1 / Gen 2 roles, collection scope, relative frequency
- [x] Promotion of survivors and why survival does not guarantee Gen 2
- [x] Older-to-younger references, write barrier, card table
- [x] LOH and Gen 2 relationship (introductory)
- [x] Background Gen 2 collection (introductory)
- [ ] More detailed finalization, finalizer queue, SafeHandle, and `IDisposable` patterns
- [ ] Detailed workstation vs. server GC and background/concurrent GC modes
- [ ] OS process address space, virtual memory, threads, and context switching

## D. Next revision plan

1. Re-quiz write barrier/card table and remembered references.
2. Revisit `Dispose`, finalization, `SafeHandle`, and deterministic resource management.
3. Revisit stack, registers, JIT liveness, and managed heap.
4. Continue OS fundamentals with program vs. process, process address space, thread, stack, and context switching.
5. Preserve all future user questions, assistant questions, answers, corrections, scores, and revision items in this repository structure.


## E. OS fundamentals session — 24 October 2026

### Teaching preference feedback
**User feedback (verbatim):** “see I obsereved u tend to introduce new terms in between like physical memory pages

i would prefer to be taught as abeginner while intorudcing thrse terms”

**Action:** Adopt a beginner-first teaching contract: begin with intuition and concrete examples; define every new term before relying on it; introduce one new term at a time; distinguish the essential model from advanced detail; check prerequisites; and avoid unexplained jargon chains. This preference is also recorded in the roadmap for any continuing agent.

### Questions asked by the assistant and learner responses

1. **Prompt:** “Your service has 100 threads but only 4 CPU cores. Does that mean 100 threads execute simultaneously? What does the OS do with the runnable threads?”  
   **Learner follow-up:** Asked what 4 CPU cores means.  
   **Teaching points:** A core is a processing unit that can execute instructions. Many processes/threads can exist on a machine with four cores, but only a limited number of threads execute at once. The OS schedules runnable threads over time. Distinguish physical cores from logical processors; avoid implying four cores always means exactly four logical processors.

2. **Prompt:** “How many process i can run on 4 core cpu”  
   **Teaching points:** Process count is not fixed by core count. OS resource limits, memory, and workload matter. The OS schedules threads, not processes as indivisible units. Runnable CPU-bound threads compete for available execution capacity.

3. **Prompt:** With 100 CPU-bound threads on four cores, what happens if thread count increases to 500?  
   **Learner answer:** “decrease”  
   **Evaluation:** Directionally reasonable: throughput may decrease due to context-switching, scheduling, memory, and contention overhead, but it is not guaranteed; workload and original saturation matter.

4. **Prompt:** During a context switch, what information must the OS save and restore?  
   **Learner answer:** “it will stack allocation info, where is that present in the memory”  
   **Teaching points:** A thread's stack resides in its process's virtual address space; the OS does not normally copy the whole stack during a context switch. The saved CPU context includes the instruction pointer, stack pointer, and other necessary registers. Avoid unexplained address-space terminology; define it before using it.

5. **Prompt:** Does the OS need to copy the entire stack of Thread A before switching away?  
   **Learner answer:** “no it just need the stack pointer”  
   **Evaluation:** Partly correct. The stack remains in memory and need not be copied, but the OS must preserve more than the stack pointer, including the instruction pointer and other required register state.

6. **Prompt:** How does a thread resume inside Add() rather than restart at Calculate()?  
   **Learner answer:** “instruction pointer”  
   **Evaluation:** Correct. The instruction pointer identifies the next instruction to execute; the stack pointer identifies the current stack position; the call stack holds active call information.

7. **Prompt:** Can Thread A access a local variable on Thread B's stack?  
   **Learner answer:** “Yess they can access but that would require cross thread communication”  
   **Evaluation:** Needs nuance. Ordinary code cannot directly name another function's local variable due to scope and per-thread execution state. Threads in one process share an address space, so shared objects can be accessed when references are passed/shared; this is different from directly accessing another thread's local variable.

8. **Prompt:** Can two threads increment a shared counter and end with an incorrect value?  
   **Learner answer:** “if counter is shared variable the final value canbe incorrect due to race condition”  
   **Evaluation:** Correct. Increment is a read-modify-write operation and can cause a lost update without synchronization. Introduced lock and Interlocked.Increment as different ways to handle synchronization/atomicity.

9. **Prompt:** Can a reader see stale data if another thread writes a shared field?  
   **Learner answer:** “Yesss”  
   **Evaluation:** Correct direction. Need distinguish atomicity from memory visibility and learn C# memory-model guarantees.

10. **Prompt:** Thread A writes under a lock, but Thread B reads without the same lock—does the lock alone guarantee visibility?  
    **Learner answer:** “no it's gurrantee bcz lock is being acquired on update not read”  
    **Evaluation:** Correct underlying conclusion: no guarantee from the writer's lock alone. Matching synchronization requires the reader to acquire the same lock (or another appropriate synchronization mechanism).

11. **Prompt:** What if the two threads use different lock objects?  
    **Learner answer:** “no, two different locks can't gurantte sync at any cost”  
    **Evaluation:** Correct core idea. Different lock objects do not synchronize with one another. Shared state should be consistently protected with the same lock or another correctly applied synchronization primitive.

12. **Prompt:** What is a program vs. a process, if the same executable is launched twice?  
    **Learner answer:** “yeah so program you can treat it as code while process is a set of intructions to be executred. we will have 2 provss with its' own Virtual address space”  
    **Evaluation:** Mostly correct. A program is passive instructions stored as an executable; a process is a running instance with execution state and OS-managed resources. Two ordinary launches typically create two processes, each with its own virtual address space and threads/stacks.

13. **Prompt:** If Process A sets its global counter to 10, what does Process B's separate counter show?  
    **Learner answer:** “it will see 0”  
    **Evaluation:** Correct, assuming B hasn't changed its own counter. Each process has its own instance of writable global state. The same executable's read-only code may sometimes be shared in physical memory, but that advanced detail was introduced too early; explain the prerequisite concepts before revisiting it.

### Concepts introduced; revisit with a slower explanation
- CPU core vs. logical processor
- Runnable vs. blocked threads; scheduling and context switching
- Thread stack vs. saved CPU context
- Instruction pointer vs. stack pointer vs. call stack
- Process vs. program; process isolation and per-process global variables
- Race conditions and lost updates
- Atomicity vs. memory visibility
- Lock and why both threads must use the same lock
- Virtual address space vs. physical memory; do not expand into page mapping until the foundational model is taught

### Next session / next steps
1. Briefly recap program vs. process in plain language.
2. Build the idea of a process's memory from the basics: what memory is used for, what it means for each process to have its own address space, and why one process normally cannot directly read another process's variables. Define each term before using it.
3. Only after that foundation, introduce code/data/heap/stack and later virtual vs. physical memory.
4. Continue threads and context switching with a simple step-by-step execution trace.
5. Revisit races, atomicity, visibility, and locks after defining each concept from first principles.
6. Continue to record exact learner answers, misconceptions, corrections, and revision items.


## F. C# Day 1/Day 2 assessment — 25 October 2026

## Learner preference
- Prefers practical SWE interview assessment over low-value memorization questions. When the learner pushes back on a question, clarify its practical relevance and adapt toward code tracing, debugging, language behavior, and engineering scenarios.
- Wants the complete remaining question set when requested, rather than an indefinitely extended one-at-a-time quiz.
- Distinguish mastery from mere exposure; correct answers need adequate reasoning where relevant.

## Day 1 — C# foundations assessment

### Questions already answered in the prior turn sequence
1. Pass-by-value with `int`: correctly predicted `10`; understands that the parameter receives a copy.
2. Reference aliasing/mutation/reassignment: correctly predicted `Bob`, `Charlie`; understands shared object mutation vs. reassignment.
3. Overload selection with `object value = "hello"`: initially answered `string`; corrected to `object`. Needs reinforcement that overload resolution uses the argument's compile-time type.
4. `Show(null)` overloads `string` vs `object`: initially answered `object`; corrected to `string`, because string is more specific.
5. `Show(null)` overloads `string` vs `StringBuilder`: correctly identified ambiguity / compile-time error.
6. Optional-parameter overload vs. exact one-parameter overload: correctly selected the one-parameter overload.
7. `int` argument to `long` vs `double`: correctly selected `long`.
8. `var x = "hello"`: initially gave the wrong reason; correction established that `var` infers a fixed compile-time `string` type, so assigning `123` fails.
9. `dynamic` reassignment: correctly predicted value `123`; runtime type name is `Int32`, not “Integer.”
10. Boxing `int` into `object`: initially predicted second value incorrectly; correction established both outputs are `10`, because boxing stores a copy.
11. Unboxing boxed `long` as `int`: did not identify runtime exception; needs practice distinguishing unboxing from numeric conversion.
12. Scope/shadowing: correctly suspected a compile issue in a different nested-local example, but was given an incorrect explanation in the prior assistant turn; clarify carefully in future review. The valid class-field/local example correctly prints `5`, then `2`.
13. Return-type-only overload: correctly identified compile-time error.
14. Named arguments: correctly predicted `int-int`.
15. `out`: correctly predicted `42`.
16. `ref`: correctly predicted `15`.

### Consolidated submitted assessment
- Types/expressions: identified types but missed integer division. For `int a=5; double b=a/2; double c=(double)a/2;`, correct values are `a=5`, `b=2.0`, `c=2.5`.
- Method overload return-type-only conflict: correct.
- Scope sample with class field `x=1`, local `x=2`, inner `y=x+3`: correctly predicted `5`, `2`.
- Compile-time vs runtime: basic idea present; needs sharper explanation of static type and overload resolution.
- Value-type assignment: correct `10`, `11`.
- Reference aliasing and reassignment: correct `2`, `3`.
- Passing a reference-type argument by value: correct output `7`; explanation needs ensure distinction between copying a reference and cloning an object.
- `ref`/ `out`/ `in`: knows caller initialization differs for `ref` vs `out`; `in` and full read/write semantics unverified.
- Nullable values: unanswered.
- Boxing/unboxing: identified boxed `long` cannot be directly unboxed as `int`; did not evaluate all cases.
- Integrated challenge: answered `5,5,5`; correct output is `5,3,3`, because `object o=x` boxes the value `3` before `x` is changed.

## Corrective clarification made after grading
- `object` is a reference type. Boxing a value type such as `int` creates a separate boxed object holding a copy of the value.
- Assigning a reference-type variable to `object` copies the reference, not the referenced object.
- A boxed numeric value must be unboxed to its actual underlying type first; a numeric conversion can then be performed separately.

## Current mastery evidence
**Demonstrated at a basic level:** value copying; aliasing; mutation vs. reassignment; basic pass-by-value; basic `ref` and `out`; method overload signature constraints; some overload selection cases.

**Needs reinforcement:** compile-time type vs runtime type; integer vs floating-point division; `var` vs `dynamic`; boxed value copy; unboxing exact type; nullable values; `in` parameters; practical code-trace reasoning across combined concepts.

## Remaining work — must resume first next session
1. Complete targeted checks:
   - Nullable values: `int? x=null; int y=x??5;`, `GetValueOrDefault()`, and `Value` behavior.
   - `in` parameter: assignment restrictions and caller/method semantics.
   - Practical debugging: integer division in a percentage calculation.
2. Verify remaining Day 1 syllabus in a practical format: execution/compiler/runtime concepts at interview-relevant depth; variables/types/expressions; scope; methods/overloading. Do not over-index on memorizing the pipeline; use code, debugging, and follow-up relevance.
3. Finish Day 2 topics: value/reference assignment, aliasing, mutation/reassignment, default pass-by-value, `ref`/`out`/`in`, nullable values, boxing/unboxing. Require annotated traces or small runnable experiments.
4. Produce the Day 2 deliverable: compact comparison table and annotated code traces.
5. Reassess the identified mistakes, then mark each day complete only if its syllabus and practical checkpoint are demonstrated.

## Status
- Day 1: **In progress — not complete**
- Day 2: **In progress — not complete**
- Next starting point: the three targeted checks above, then the remaining Day 1/Day 2 checkpoint gaps.


## G. C# / OOP Day 3 theory and mixed assessment — 31 October 2026

### Session status
- Theory: complete for the planned Day 3 syllabus.
- Mixed assessment: complete (10 questions).
- Notification Delivery System assignment: conceptually complete by learner agreement; executable code and tests were not run or verified. Do not reopen unless requested.
- Mastery: developing; targeted revision remains for method hiding/overriding, abstract class vs interface trade-offs, and retry policy boundaries.

### Theory and edge cases covered
1. `new` vs `override`: `new` hides a member and does not override the base virtual slot. A call through a Base reference selects the Base virtual slot; runtime dispatch reaches a derived implementation only if that slot is overridden. A FurtherDerived override fails with CS0506 when the nearest inherited same-named member in Derived is non-virtual due to `new`. Learner predicted failure; explanation supplied.
2. `abstract`, `virtual`, `override`, `sealed override`: concrete derived types must implement abstract members but may inherit virtual implementations. `sealed override` overrides a virtual slot and prevents further overrides while remaining callable/inherited. Learner understood sealed and correctly said Dog need not override virtual Sleep after implementing abstract Eat.
3. Abstract constructors: abstract classes may have instance constructors, which execute in the base-constructor chain when a concrete derived instance is created. Learner initially answered no; corrected.
4. Static constructors: abstract classes may have static constructors; type initialization runs automatically once when the runtime first needs the type initialized. Learner answered yes.
5. Virtual calls during construction: derived field initializers run before the base constructor body; the derived constructor body runs afterward. A base constructor virtual call dispatches to the derived override. `name = "Shivam"` field initializer prints Shivam; without it, default string value null prints; later constructor-body assignment to Developer occurs after the base call. Learner answered both traces correctly. Avoid virtual calls from constructors because derived state may be partially initialized.
6. Explicit/implicit interfaces: explicit implementations are callable through interface references, not concrete references. Two same-signature interface methods can have distinct explicit implementations. One matching public method can implicitly satisfy both interfaces. Implementing a derived interface includes inherited base interface members. Learner correctly identified concrete `n.Send()` failure; reason is interface-only accessibility, not ambiguity in interface calls.
7. Default interface methods (C# 8+): a class can omit an interface member with a default body; invoke it through an interface reference, not a concrete reference. A matching public class method satisfies the interface member and takes precedence for both interface references. If two interfaces each supply a default same-signature method and the class supplies none, calls through each interface select that interface default. Learner reasoned through conflict and class implementation cases.
8. Composition and DI: prefer injected RetryHandler, logger, and metrics collaborators over inheriting merely to reuse those capabilities. RetryHandler owns execution mechanics (backoff, cancellation, exception handling); RetryPolicy carries configuration such as max retries and retryable exceptions. Email/SMS/Push can receive policies with 3/5/0 retries. Learner selected composition and configurable policy; refinement separated mechanism from policy.
9. ISP: split IWorker into focused IWorkable and IEatable interfaces; HumanWorker implements both, RobotWorker only IWorkable. Learner proposed separation; explanation of why unsupported behavior should not be forced remains a small revision item.

### Day 3 mixed assessment — prompts, answers, and scores
1. Encapsulation/BankAccount invariant. Prompt: identify problems in public get/set Balance and unchecked Withdraw. Learner: “no check if balance is engough / balance is directly settable”. **2/3** — correctly identified insufficient-funds validation and public setter bypassing invariants; also reject non-positive amounts and route mutations through validated methods/private setter.
2. Constructor order. Prompt: base constructor calls virtual Print; Child field initializer sets value=10 and constructor body sets 20. Learner: “10”. **3/3** — derived field initializer runs before base constructor body; derived constructor body runs later.
3. Method hiding. Prompt: Parent.Execute virtual, Child.Execute declared new, Parent reference to Child invokes Execute. Learner: “Child”. **1/3** — correct output is Parent because Child did not override the Parent virtual slot. Highest-priority revision.
4. Explicit interfaces. Prompt: Notification explicitly implements IEmail.Send and ISms.Send; call via both interfaces and concrete reference. Learner said it fails because it does not know which Send to call. **2/3** — interface calls work and print Email then SMS; only concrete `n.Send()` fails because explicit members are not exposed on the concrete type.
5. Retry policy. Prompt: Email retries 3, SMS 5, Push 0; design mechanism and configuration. Learner: “retryhandler shoukld have a method that take retry count as input and accordinly return policy”. **2/3** — good instinct for per-service configuration; refine so RetryPolicy stores config and RetryHandler executes using it.
6. Abstract class vs interface. Prompt: payment types share Pay contract plus logging/validation implementation. Learner: “interface”. **1.5/3** — interface is suitable for contract but misses shared implementation; consider IPayment plus abstract PaymentBase, or composition if inheritance is unsuitable.
7. Readonly reference. Prompt: mutate a readonly List then reassign field. Learner: “1st complies 2nd fail”. **3/3** — readonly prevents field-reference reassignment, not mutation of referenced object.
8. ISP. Prompt: HumanWorker can Work/Eat; RobotWorker can Work only. Learner: “seperate”. **2/3** — correct direction; articulate focused capability contracts and avoid forcing RobotWorker to implement Eat.
9. Constructor chaining. Prompt: Parent has only Parent(int), Child constructor omits base initializer. Learner: “no, there is no default cobstrucitr for parent”. **3/3** — correct; Child must call an accessible base constructor such as `: base(10)`.
10. DIP. Prompt: OrderService constructs `new EmailSender()` internally. Learner: “DIP, and also it's not testable as we can't moq emailSender”. **3/3** — correctly identified DIP, tight coupling, and lack of a mockable seam; inject IEmailSender.

### Assessment total and correction
The ten item scores are 2, 3, 1, 2, 2, 1.5, 3, 2, 3, 3 = **22.5/30 (75%)**. The prior assistant summary incorrectly stated 24.5/30; this repository entry corrects the arithmetic.

### Revision queue and next session
1. High priority: `new` vs `override`, virtual slots, compile-time reference type vs runtime object type; include a two-reference trace.
2. Abstract class vs interface vs composition when a common contract and shared implementation are both required.
3. RetryPolicy configuration vs RetryHandler execution mechanism.
4. Brief spaced recall: explicit interface implementation and ISP.
Next session: short targeted revision of items 1–3, then continue to Day 4. Do not repeat all Day 3 theory.
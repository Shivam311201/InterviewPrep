# Programming and runtime fundamentals — 2-hour pass

**Concrete runtime:** C# and .NET. The underlying ideas transfer to other
managed languages and runtimes, but exact implementation details differ.

**Sequence:** complete the DBMS, Azure AI Search, OSTEP persistence, and
Computer Networks passes first.

**Goal:** understand what happens beneath ordinary source code: compilation,
types, object layout, allocation, dispatch, garbage collection, resource
ownership, exceptions, concurrency, and diagnostics.

**Complete guide:** [all eight blocks with traces and model answers](programming-runtime-fundamentals-interview-guide.md).

**Total focused study:** exactly 120 minutes.

## Block 1 — Source code to execution

**Time:** 00:00–00:15 (15 minutes)

- Source, compiler, assembly, metadata, and Intermediate Language.
- CLR loading, verification/type safety, method tables, and runtime services.
- JIT compilation, tiered compilation, inlining, and optimization boundaries.
- Ahead-of-time compilation at a high level.
- Managed code, native code, system calls, and interoperability boundaries.

**Checkpoint:** trace a method from C# source through IL and JIT-generated
machine code to execution, identifying what happens once versus per call.

## Block 2 — Types, storage, and parameter semantics

**Time:** 00:15–00:30 (15 minutes)

- Value types, reference types, variables, objects, and object references.
- Stack frames, registers, managed heap, static storage, and captured variables.
- Assignment, aliasing, mutation, and reassignment.
- Pass-by-value, `ref`, `out`, and `in`.
- Boxing, unboxing, nullable value types, copying cost, and escape/lifetime
  intuition.

**Checkpoint:** draw storage and aliases for one method containing a struct,
class, boxed integer, array, closure, and by-reference parameter.

## Block 3 — Object model, dispatch, generics, and collections

**Time:** 00:30–00:45 (15 minutes)

- Object headers, type identity, fields, references, and alignment intuition.
- Static, non-virtual, virtual, interface, and delegate calls.
- Inheritance versus composition and runtime dispatch cost.
- Generic type safety, constructed types, constraints, code sharing, and
  specialization intuition.
- Arrays and `List<T>` locality; hash table buckets, equality, and hashing.
- Why algorithmic complexity and allocation behavior both matter.

**Checkpoint:** explain dispatch and allocation for a generic collection of
value types versus storing the same values through `object`.

## Block 4 — Garbage collection foundations

**Time:** 00:45–01:00 (15 minutes)

- Allocation pointer and why small managed allocations are usually cheap.
- Roots: stacks, statics, handles, and runtime references.
- Reachability, transitive object graphs, cycles, and collection eligibility.
- Marking, relocation/compaction, reference updating, and free-space recovery.
- Stop-the-world phases and why setting a variable to `null` does not force GC.

**Checkpoint:** mark live and unreachable objects in one graph containing a
cycle, then explain eligibility versus the time of actual collection.

## Block 5 — Generational GC, LOH, and managed leaks

**Time:** 01:00–01:15 (15 minutes)

- Generations 0, 1, and 2; ephemeral collections and promotion.
- Generational hypothesis.
- Older-to-younger references, write barriers, and card tables.
- Large Object Heap and fragmentation intuition.
- Background/server/workstation GC at interview depth.
- Finalization queue cost, pinned objects, and weak references.
- Managed memory leaks through roots, statics, events, caches, timers, and
  long-lived collections.

**Checkpoint:** explain why a reachable unused object is a leak, how an event
subscription can retain an object, and why frequent Gen 2 collections matter.

## Block 6 — Resource lifetime and exception mechanics

**Time:** 01:15–01:30 (15 minutes)

- Memory lifetime versus external-resource lifetime.
- `IDisposable`, `using`, `try/finally`, ownership, and idempotent cleanup.
- Finalizers and `SafeHandle` as fallback mechanisms, not normal cleanup.
- Exception creation, stack unwinding, handlers, filters, and `finally`.
- `throw` versus `throw ex`; preserving stack evidence.
- Avoiding exceptions for expected hot-path control flow.

**Checkpoint:** design deterministic cleanup for a wrapper around an unmanaged
handle and trace cleanup when construction or work throws.

## Block 7 — Threads, async, and memory visibility

**Time:** 01:30–01:45 (15 minutes)

- Process, thread, call stack, thread pool, and task.
- CPU-bound work versus asynchronous I/O.
- `async`/`await` state-machine transformation and continuation scheduling.
- Exceptions and cancellation across task boundaries.
- Race conditions, atomicity, locks, immutability, and thread-safe collections.
- Visibility, ordering, `volatile`, interlocked operations, and lock
  happens-before intuition.

**Checkpoint:** explain why `async` is not automatically parallel, then trace
one awaited I/O operation and one shared-counter race.

## Block 8 — Runtime diagnosis and synthesis

**Time:** 01:45–02:00 (15 minutes)

For one slow, memory-growing service, distinguish:

1. High allocation rate.
2. Excessive Gen 2 or LOH pressure.
3. Retention through roots.
4. Thread-pool starvation.
5. Blocking asynchronous code.
6. Lock contention.
7. Exception storms.
8. CPU/JIT hot paths.

Use the appropriate evidence: allocation profile, heap snapshot and root path,
GC counters, CPU profile, thread stacks, task/thread-pool metrics, lock
contention, and exception traces.

**Final output:** draw one request through source method, JIT-compiled code,
objects/stack frames, asynchronous I/O, exception cleanup, and eventual GC.

Record every mechanism that cannot be explained precisely as a follow-up gap.
This pass does not complete the roadmap's implementation exercises, assessment,
or delayed recall.

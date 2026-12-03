# C# and .NET programming/runtime fundamentals — complete interview guide

**Prepared:** 4 December 2026  
**Purpose:** rapid interview revision of all eight blocks in the
[two-hour pass](programming-runtime-fundamentals-two-hour-pass.md).

This guide is conceptual teaching material. Reading it does not prove
independent implementation, assessment, debugging ability, or retention.
Exact runtime layouts and optimization choices are implementation details unless
the .NET contract explicitly guarantees them.

---

## Block 1 — Source code to execution

### Execution pipeline

```text
C# source
    ↓ Roslyn compiler
.NET assembly
    ├── Common Intermediate Language (CIL/IL)
    ├── type/member metadata
    ├── assembly manifest
    └── resources
    ↓ CLR loading and resolution
JIT or precompiled native code
    ↓
CPU execution
    ↓ when required
runtime/native libraries → operating-system system calls
```

Roslyn normally compiles C# into IL and metadata, not directly into x64 or ARM
instructions. Metadata describes types, members, signatures, attributes,
generic parameters, and referenced assemblies.

The CLR provides:

- assembly and type loading;
- JIT compilation;
- garbage collection;
- exception handling;
- threading and task infrastructure;
- interoperability;
- diagnostics.

Loading an assembly does not mean every method is immediately compiled.
Ordinary JIT execution compiles methods as needed and reuses the generated
native code in that process.

### Tiered compilation

```text
first use
    ↓
Tier 0: quick JIT or ReadyToRun code
    ↓ method becomes hot
Tier 1: optimized JIT code
```

Dynamic profile-guided optimization can use observed types and hot paths to
optimize later code. The JIT can inline a small method into its caller, so a
source-level call and stack frame might not exist in optimized machine code.

### JIT, ReadyToRun, and Native AOT

| Model | Main idea | Important trade-off |
|---|---|---|
| JIT | Compile IL when methods are needed | Startup compilation, strong runtime optimization |
| ReadyToRun | Ship some precompiled native code | Faster startup; runtime may still JIT/replace code |
| Native AOT | Compile IL to target-specific native code at publish time | No runtime JIT; reduced dynamic-code/reflection flexibility |

Native AOT still includes required runtime functionality such as GC and
exception handling. “No JIT” does not mean “no runtime.”

### Once versus repeated work

| Operation | Typical frequency |
|---|---|
| C# to IL compilation | Build/publish time |
| Assembly loading | Once per relevant load context |
| Type initialization | According to runtime initialization rules |
| Initial JIT | When a method is needed |
| Tiered recompilation | When runtime policy promotes a method |
| Native instructions | Every invocation |
| Object allocation | Each executed allocation unless optimized away |
| GC | According to allocation and memory pressure |

### Managed/native boundary

Managed code eventually executes native machine instructions. File, socket,
thread, memory, and interoperability operations cross into runtime/native code
and operating-system services.

### Interview traps

- **C# always compiles directly to machine code:** false for ordinary builds.
- **The whole assembly is JIT-compiled at startup:** false.
- **The JIT runs on every call:** false; tiering may produce several versions,
  but compiled code is reused.
- **Managed code never runs native code:** false.
- **Native AOT removes GC/runtime services:** false.

### Model checkpoint answer

> Roslyn compiles C# into an assembly containing IL and metadata. The CLR loads
> and resolves the assembly and provides runtime services. In ordinary
> execution, the JIT converts required methods into CPU-specific instructions,
> reuses them, and may later replace hot methods with optimized tiered code.
> Managed execution still crosses native runtime and OS boundaries.

---

## Block 2 — Types, storage, and parameter semantics

### Correct mental model

```text
Value-type variable     contains its value.
Reference-type variable contains a reference to an object.
```

Do not memorize “struct means stack, class means heap.” Storage follows context
and optimization:

- a struct local can be in a stack frame, register, or optimized away;
- a struct field is embedded in its containing object;
- struct array elements are stored inline;
- a boxed struct is copied into a managed object;
- a captured local can be hoisted into a closure object.

### Assignment

```csharp
struct Point { public int X; }

Point first = new() { X = 1 };
Point second = first;
second.X = 9;

Console.WriteLine(first.X); // 1
```

The complete struct value is copied.

```csharp
class Person { public string Name = ""; }

Person first = new() { Name = "A" };
Person second = first;
second.Name = "B";

Console.WriteLine(first.Name); // B
```

The reference is copied, so both variables point to the same object.

### Default parameter passing

C# passes arguments by value unless a by-reference modifier is used:

```text
value-type argument     → copy of value
reference-type argument → copy of reference
```

```csharp
static void Change(Person person)
{
    person.Name = "mutated"; // visible: same object
    person = new Person();   // not visible: only copied reference changes
}
```

### `ref`, `out`, and `in`

| Form | Meaning |
|---|---|
| `T value` | Copy the variable value |
| `ref T value` | Read/write alias; caller initializes it |
| `out T value` | Write-oriented alias; callee must assign it |
| `in T value` | Read-only alias; commonly useful for larger structs |

```csharp
static void Replace(ref Person person)
{
    person = new Person { Name = "replacement" };
}
```

Because `person` aliases the caller variable, reassignment is visible.

Mutable structs passed with `in` can cause defensive copies for member access.
Prefer immutable or `readonly` structs when using readonly-reference patterns.

### Boxing and unboxing

```csharp
int number = 42;
object boxed = number;
```

Boxing:

1. allocates a managed object;
2. copies the value into it;
3. returns an object/interface reference.

The boxed value is independent:

```csharp
number = 100;
Console.WriteLine(boxed); // 42
```

Unbox to the exact original type before numeric conversion:

```csharp
object value = 42;

int valid = (int)value;
long invalid = (long)value;       // InvalidCastException
long validLong = (long)(int)value;
```

### Nullable value types

`int?` is syntax for `Nullable<int>`, representing an `int` plus absence:

```csharp
int? count = null;
int fallback = count ?? 0;
int defaultValue = count.GetValueOrDefault();
```

Accessing `.Value` without a value throws `InvalidOperationException`.

Nullable boxing is special:

```csharp
int? present = 5;
object boxedPresent = present; // boxes underlying int

int? missing = null;
object? boxedMissing = missing; // null
```

### Closures

```csharp
Func<int> CreateCounter()
{
    int count = 0;
    return () => ++count;
}
```

Captured state must survive the method return. The compiler can transform it
into generated heap-backed state retained by the delegate.

### Interview traps

- Reference types are passed by reference by default: false.
- Mutating an object and reassigning a reference parameter are equivalent:
  false.
- Structs always live on the stack: false.
- Boxing aliases the original value: false; it copies.
- Any boxed numeric value can be directly unboxed to any numeric type: false.

### Model checkpoint answer

> Value-type variables hold values, and reference-type variables hold
> references. Default parameter passing copies either one. `ref`, `out`, and
> `in` alias caller storage with different access rules. Storage location is
> contextual. Boxing allocates and copies a value; closures may extend captured
> local lifetime through generated state.

---

## Block 3 — Object model, dispatch, generics, and collections

### Object model

Conceptually, a class object contains runtime bookkeeping/type identity and its
instance fields. Method code is associated with the type, not copied into every
object. Exact header sizes, field offsets, and padding are implementation
details.

Runtime type identity supports:

- virtual/interface dispatch;
- casts and type checks;
- reflection;
- GC reference scanning.

### Dispatch trace

```csharp
class Base
{
    public void Normal() => Console.WriteLine("Base.Normal");
    public virtual void Virtual() => Console.WriteLine("Base.Virtual");
}

class Derived : Base
{
    public new void Normal() => Console.WriteLine("Derived.Normal");
    public override void Virtual() => Console.WriteLine("Derived.Virtual");
}

Base value = new Derived();

value.Normal();  // Base.Normal
value.Virtual(); // Derived.Virtual
```

- Static and nonvirtual member selection primarily uses compile-time type.
- `new` hides an independent member.
- `override` participates in runtime polymorphic dispatch.
- Interface dispatch maps an interface slot to the implementing method.
- The JIT may devirtualize/invoke directly when it proves the concrete type.

### Delegates

A delegate conceptually contains a method identity and, for an instance method,
a target object. Multicast delegates contain an invocation list.

```csharp
Action action = worker.DoWork;
action();
```

Because the delegate retains its target, event/delegate ownership can also
retain objects and cause managed leaks.

### Runtime generics

Generic arguments remain available in runtime type information:

```csharp
typeof(List<int>) != typeof(List<long>);
typeof(List<string>) != typeof(List<object>);
```

Value-type constructions receive specialized behavior/code:

```text
List<int>  → int[] backing storage
List<long> → long[] backing storage
```

Reference-type constructions remain distinct runtime types, while the runtime
can share generated implementation code because references have compatible
representation.

Constraints make operations type-safe:

```text
where T : class
where T : struct
where T : Base
where T : IFoo
where T : new()
```

### `List<int>` versus `List<object>`

```text
List<int> backing array:     [42]

List<object> backing array:  [reference]
                                  ↓
                             boxed int 42
```

`List<int>` avoids boxed-object allocation, copying into that object, unboxing,
extra indirection, and associated GC pressure.

### Collections

#### Array

- fixed length;
- contiguous element storage;
- O(1) indexing;
- inline value-type elements or inline references.

#### `List<T>`

- dynamic array;
- O(1) indexing;
- amortized O(1) append;
- O(n) resize when capacity is exhausted;
- O(n) insertion/removal in the middle.

#### `Dictionary<TKey,TValue>`

```text
hash(key) → bucket → candidate entries → equality check
```

Average lookup is approximately O(1), not guaranteed worst-case O(1).

Equality contract:

```text
if a.Equals(b), then a.GetHashCode() == b.GetHashCode()
```

Do not mutate key fields participating in equality/hash while the key is stored.

### Performance beyond Big-O

Also consider:

- contiguous locality versus pointer chasing;
- allocation and GC pressure;
- boxing;
- resize/copy costs;
- hash/equality cost;
- virtual dispatch;
- thread contention.

### Model checkpoint answer

> Static/nonvirtual calls are selected from compile-time information, while
> virtual/interface calls can use runtime type identity. Reified generics retain
> type arguments; value-type constructions avoid boxing and receive specialized
> behavior, while reference constructions can share implementation code.
> Collection choice depends on complexity, locality, allocation, and equality
> behavior.

---

## Block 4 — Garbage-collection foundations

### Allocation-pointer intuition

Ordinary small-object allocation is often conceptually:

```text
object address = allocation pointer
allocation pointer += object size
```

Individual allocation can be cheap, while high allocation volume creates later
GC, initialization, cache, and memory-pressure costs.

### Roots and reachability

Typical roots include:

- live references in stacks/registers;
- static fields;
- GC/runtime handles;
- finalization-related roots.

The GC traces the transitive graph from roots:

```text
root → A → B → C

X ↔ Y      // no path from a root
```

`A`, `B`, and `C` are reachable. The `X ↔ Y` cycle is unreachable and can be
collected despite its internal references.

### Eligibility versus actual collection

```text
last root path disappears
    ↓
object becomes eligible
    ↓ unknown delay
GC runs
    ↓
memory is reclaimed/reused
```

Assigning `null` removes one reference. It does not prove that no other path
exists, trigger GC, call `Dispose()`, or immediately reduce process memory.

### Simplified collection phases

1. identify roots;
2. mark reachable objects;
3. identify unreachable objects;
4. optionally plan relocation/compaction;
5. move survivors where appropriate;
6. update references;
7. reuse reclaimed space.

```text
before: [A live][X dead][B live][Y dead]
after:  [A live][B live][free...........]
```

Not every heap region or collection is compacted.

### Stop-the-world

Critical phases suspend managed threads at safe points to obtain a coherent
graph and safely update references. Background GC can perform some work while
managed execution continues, but pause phases remain.

### Collection triggers

- allocation/heap thresholds;
- OS memory pressure;
- explicit `GC.Collect()`.

Manual forced collection is rarely the correct production fix. It can perform
expensive work or promote objects without correcting allocation or retention.

### Reclaimed objects versus process memory

GC can reclaim object space for managed-heap reuse without immediately
returning the corresponding process memory to the operating system.

### Model checkpoint answer

> The CLR traces from roots to identify reachable objects. Objects with no
> transitive root path, including isolated cycles, are eligible. A collection
> can mark, relocate, compact, update references, and reuse dead space. Removing
> a reference changes the graph but does not force collection or deterministic
> cleanup.

---

## Block 5 — Generational GC, LOH, and managed leaks

### Generational hypothesis

```text
Most new objects die young.
Repeated survivors tend to live longer.
```

| Generation | Role |
|---|---|
| Gen 0 | New/short-lived |
| Gen 1 | Buffer |
| Gen 2 | Long-lived |

```text
Gen 0 GC → Gen 0
Gen 1 GC → Gen 0 + Gen 1
Gen 2 GC → all generations + LOH
```

Promotion means survival through a collection, not elapsed wall-clock age.

### Old-to-young references

```text
static root → Gen 2 Parent → Gen 0 Child
```

A Gen 0 collection must preserve `Child` without scanning every old object.
When managed code writes an object reference, a write barrier records the
affected card/region:

```text
oldParent.Child = youngChild
    ↓
write barrier marks card dirty
```

Young collection:

1. scans direct roots;
2. scans dirty cards/remembered regions;
3. finds old-to-young edges;
4. preserves referenced young objects.

### Large Object Heap

Large allocations, commonly arrays, use the LOH. On Windows .NET, the normal
threshold is approximately 85,000 bytes.

- LOH is collected with Gen 2.
- clearing large memory is itself expensive;
- ordinary LOH collection usually sweeps reusable regions rather than always
  moving every survivor;
- fragmentation can leave enough total free space but no sufficiently large
  contiguous region;
- optional LOH compaction is available for selected scenarios.

### Pinning

Pinned objects cannot move. Excessive or long-lived pinning makes compaction
work around fixed objects, creating fragmentation. Pin only when necessary and
for short durations.

### Finalization

```text
unreachable finalizable object
    ↓ retained for finalization
finalizer thread runs
    ↓
later GC can reclaim memory
```

Finalization delays reclamation and adds work. Use deterministic disposal and
`SafeHandle`; treat finalizers as fallback.

### Weak references

A weak reference does not keep its target strongly alive. Code must tolerate
the target disappearing. Weak references are not a substitute for clear
ownership or a guaranteed cache.

### Managed leaks

Reachable but unwanted objects are leaks from the application’s perspective:

```text
static → unbounded collection → old requests
publisher → event delegate → subscriber
timer → callback target
singleton → cache → object graph
task/closure → captured state
```

Diagnosis:

1. confirm managed heap growth;
2. compare heap snapshots;
3. identify growing retained types;
4. follow paths to GC roots;
5. fix lifetime/ownership.

Frequent Gen 2 collections are a symptom, not proof of a leak. Allocation
pressure, LOH pressure, memory limits, or legitimate long-lived data can also
cause them.

### Workstation/server/background GC

- Workstation GC targets client/interactivity scenarios.
- Server GC uses multiple heaps and dedicated GC threads for throughput and can
  consume more resources.
- Background GC performs portions of older-generation work concurrently but
  still has pause phases.

### Model checkpoint answer

> Generational GC focuses frequent work on young objects. Survivors are
> promoted, while write barriers/card tables preserve correctness for old-to-
> young references. Large objects are collected with Gen 2 and can create
> clearing and fragmentation pressure. Managed leaks occur when unwanted
> objects remain reachable through roots such as statics, events, caches,
> timers, and closures.

---

## Block 6 — Resource lifetime and exception mechanics

### Memory lifetime versus resource lifetime

GC manages managed-object memory. It does not know when an external resource
must be released:

- file/socket/database handles;
- native memory;
- locks/semaphores;
- graphics/device handles;
- transactions.

```text
managed object unreachable → GC may reclaim later
external resource finished → release deterministically now
```

### `IDisposable` and ownership

The owner that creates/acquires a disposable dependency is usually responsible
for disposing it.

```csharp
using FileStream stream = File.OpenRead(path);
// use stream
```

Conceptually:

```csharp
FileStream stream = File.OpenRead(path);
try
{
    // use stream
}
finally
{
    stream.Dispose();
}
```

`Dispose()` should generally be idempotent. Do not dispose a dependency that
the object merely borrows unless ownership was explicitly transferred.

### Simple owned-resource pattern

```csharp
public sealed class ReportReader : IDisposable
{
    private readonly Stream _stream;
    private bool _disposed;

    public ReportReader(Stream stream)
    {
        _stream = stream;
    }

    public void Read()
    {
        ObjectDisposedException.ThrowIf(_disposed, this);
        // Read from _stream.
    }

    public void Dispose()
    {
        if (_disposed)
            return;

        _stream.Dispose();
        _disposed = true;
    }
}
```

Whether this class should dispose `_stream` depends on the ownership contract.

### Native handles and `SafeHandle`

Prefer a `SafeHandle` implementation for native handles. It encapsulates
critical release logic and provides a reliable fallback. Finalizers are not the
normal cleanup path because their timing is nondeterministic.

### Constructor/work failure

If work throws inside a `using`, disposal still occurs. If construction acquires
several resources and later acquisition fails, already-acquired resources must
be cleaned up before rethrowing.

### Exception mechanics

```text
throw exception
    ↓
runtime searches for a compatible handler
    ↓
stack unwinds
    ↓
finally/cleanup executes
    ↓
catch handles or exception escapes
```

Exception filters can inspect a candidate exception without treating it as
handled:

```csharp
catch (HttpRequestException ex) when (ex.StatusCode == HttpStatusCode.NotFound)
{
    // Handle only this case.
}
```

### Rethrowing

```csharp
catch
{
    RollBack();
    throw;       // preserves original stack evidence
}
```

Avoid:

```csharp
catch (Exception ex)
{
    throw ex;    // resets stack trace origin to this location
}
```

When adding domain context, preserve the original as `InnerException`.

### Exception policy

- Catch only when you can recover, translate with useful context, or clean up.
- Do not swallow failures.
- Prefer `TryParse`/`TryGetValue` for expected, frequent outcomes.
- Preserve invariants when an operation fails.
- Cancellation is normally represented by `OperationCanceledException`.
- Avoid exceptions as expected hot-path control flow.

### Model checkpoint answer

> GC controls managed memory, while `IDisposable` provides deterministic
> resource release. `using` compiles to `try/finally`, so cleanup happens across
> exceptions. Finalizers and `SafeHandle` are fallback protection for native
> resources. Exceptions unwind the stack and run cleanup; use `throw;` to
> preserve the original trace and avoid using exceptions for routine outcomes.

---

## Block 7 — Threads, async, and memory visibility

### Process, thread, task

- A process owns address space and runtime resources.
- A thread has an execution stack and runs instructions.
- The thread pool reuses worker threads.
- `Task` represents asynchronous/completable work; it is not necessarily a
  dedicated thread.

### I/O-bound versus CPU-bound

```text
I/O-bound:
start true async operation → await → no worker thread required merely to wait

CPU-bound:
computation needs CPU time → execute directly or schedule parallel/thread-pool work
```

Do not wrap naturally asynchronous I/O in `Task.Run()` without a specific
reason. Use `Task.Run()` primarily to move CPU-bound work from a responsiveness-
sensitive thread, not to make synchronous server I/O magically scalable.

### `async`/`await` state machine

```csharp
async Task<string> LoadAsync(HttpClient client, string url)
{
    string body = await client.GetStringAsync(url);
    return body.ToUpperInvariant();
}
```

Conceptual transformation:

```text
state 0: start request
if task incomplete:
    save locals/state
    register continuation
    return Task

completion:
    resume state machine
    obtain result
    continue method
```

`async` does not automatically mean parallel. Code before the first incomplete
await runs synchronously on the calling thread.

### Continuations and context

UI frameworks commonly use a synchronization context so the continuation
returns to the UI thread. General library code often avoids depending on a
specific context. ASP.NET Core does not use the classic request synchronization
context model.

### Exceptions and cancellation

Exceptions after asynchronous execution begins are stored in the returned task
and observed when awaited.

```csharp
try
{
    await WorkAsync(token);
}
catch (OperationCanceledException) when (token.IsCancellationRequested)
{
    // Expected cooperative cancellation.
}
```

Cancellation is cooperative:

```text
request cancellation
    ↓
operation observes token
    ↓
operation exits/throws cancellation
```

`async void` should generally be limited to event handlers because callers
cannot await it or normally observe its completion/failure.

### Race-condition trace

```csharp
counter++;
```

Conceptual operations:

```text
load counter
increment local value
store counter
```

Two threads can both load `5`, both compute `6`, and both store `6`. One update
is lost.

Solutions depend on the invariant:

```csharp
Interlocked.Increment(ref counter); // simple atomic update
```

```csharp
lock (_gate)
{
    // compound invariant
}
```

### `volatile`, `Interlocked`, and `lock`

- `volatile` influences visibility/ordering for reads and writes to that field;
  it does not make compound operations such as `counter++` atomic.
- `Interlocked` provides atomic operations for simple shared state.
- `lock`/`Monitor` protects multi-step invariants and provides mutual exclusion
  plus memory-ordering guarantees at lock boundaries.
- Immutability and ownership partitioning often avoid synchronization entirely.

Never lock on publicly accessible objects, strings, `this`, or public `Type`
objects. Use a private dedicated lock object.

### Thread-pool starvation

Blocking thread-pool threads on asynchronous work can reduce available workers:

```csharp
var result = SomeAsync().Result; // sync-over-async risk
```

Symptoms:

- growing queue;
- high latency;
- low CPU despite stalled requests;
- rising thread count;
- many stacks blocked in `.Wait()`/`.Result`/locks.

Prefer async all the way.

### Model checkpoint answer

> `Task` models work and is not synonymous with a thread. True asynchronous I/O
> releases the calling thread while the operation is pending; CPU-bound work
> still requires CPU execution. `await` compiles into a continuation state
> machine. Shared-memory correctness requires atomicity and visibility:
> `Interlocked` handles simple atomic updates, `lock` protects compound
> invariants, and `volatile` alone does not make read-modify-write atomic.

---

## Block 8 — Runtime diagnosis and synthesis

### Diagnose from evidence, not guesses

Start with:

```text
What is slow/growing?
When did it begin?
Which resource is saturated?
Is the problem allocation, retention, CPU, blocking, contention, or failure rate?
```

### Symptom matrix

| Symptom | Likely mechanism | Evidence |
|---|---|---|
| High allocation rate, stable post-GC heap | Temporary allocation churn | Allocation profile, allocation rate, Gen 0 frequency |
| Heap grows after full GCs | Retention/leak | Heap snapshots, type growth, GC root paths |
| Frequent Gen 2 / LOH growth | Long-lived or large-object pressure | GC counters, LOH size, allocation stacks |
| Low CPU, high request latency | Blocking/starvation/I/O | Thread stacks, thread-pool queue/thread metrics |
| High CPU | Hot code, GC, exceptions, spin | CPU trace/profile |
| Many blocked threads | Lock contention or sync-over-async | Thread stacks, contention trace |
| High exception rate | Exception storm/retry loop | Exception counters and traces |
| Startup spikes | JIT/loading/configuration | Startup trace, JIT events |

### Tool mapping

- `dotnet-counters`: live first-level metrics such as CPU, GC, exceptions, and
  thread-pool behavior.
- `dotnet-trace`: EventPipe traces for CPU, GC, contention, exceptions, and
  runtime events.
- `dotnet-gcdump`: managed heap/type information with lower overhead than a full
  process dump in many scenarios.
- `dotnet-dump`: collect/analyze a process dump, managed heaps, roots, and
  threads.
- `dotnet-stack`: quickly print managed stacks.
- `dotnet-monitor`: production collection of metrics, traces, logs, and dumps.
- Visual Studio profiler, PerfView, or platform profilers: deeper CPU/allocation
  analysis where appropriate.

Diagnostic tools themselves consume CPU, memory, buffers, and disk. Validate
their overhead, especially under container memory limits.

### Memory-growing service workflow

```text
1. Observe process and managed-heap trends.
2. Determine whether full GC returns heap size to baseline.
3. If yes: investigate allocation churn/LOH.
4. If no: capture snapshots/dump and compare retained types.
5. Follow unexpected objects to roots.
6. Fix ownership/lifetime and remeasure.
```

### Slow-service workflow

```text
1. Check CPU saturation.
2. High CPU → profile hot methods, GC, exceptions, spin.
3. Low CPU + high latency → inspect stacks, queues, I/O, locks, starvation.
4. Correlate with request, dependency, and runtime metrics.
5. Reproduce and verify the specific mechanism.
```

### Common distinctions

#### High allocation versus leak

```text
High allocation:
heap rises between GCs and falls after collection.

Leak/retention:
post-full-GC baseline keeps rising.
```

#### Thread-pool starvation versus CPU saturation

```text
Starvation:
queued work grows; many workers block; CPU may be moderate/low.

CPU saturation:
workers actively execute; CPU is near available limit.
```

#### Lock contention versus deadlock

```text
Contention:
progress continues slowly.

Deadlock:
cycle or permanent wait prevents progress.
```

### End-to-end request synthesis

```text
1. Request reaches managed server code.
2. CLR/JIT-prepared native instructions execute.
3. Request/DTO objects allocate on managed heap.
4. Method locals/references live in frames/registers as determined by JIT.
5. Code starts asynchronous database/network I/O.
6. Await stores continuation state and returns the request thread.
7. I/O completion schedules/resumes continuation.
8. Virtual/interface/generic calls execute business logic.
9. Exception path unwinds and runs using/finally cleanup.
10. Response is produced.
11. Request objects lose root paths.
12. A later GC reclaims eligible managed memory.
13. External resources were already disposed deterministically.
```

### Final interview answer

> C# normally compiles to IL and metadata, which the CLR loads and JIT-compiles
> into machine code. Variables hold either values or references, while actual
> storage follows context and optimization. Runtime type identity drives
> dispatch and reified generics avoid many object conversions. The tracing,
> generational GC reclaims unreachable managed objects but cannot infer
> application intent or deterministically release external resources.
> `IDisposable` handles ownership cleanup, exceptions unwind through `finally`,
> and async methods become continuation state machines rather than automatically
> creating threads. Production diagnosis must distinguish allocation,
> retention, GC, CPU, blocking, starvation, contention, and exception pressure
> using counters, traces, stacks, heap snapshots, root paths, and dumps.

---

## Rapid-fire interview checklist

1. **Does C# compile directly to machine code?** Usually IL first; JIT/AOT then
   produce native code.
2. **Does the JIT run every call?** No; generated code is reused and can be
   tier-replaced.
3. **Are structs always on the stack?** No.
4. **Are class arguments passed by reference?** The reference is passed by
   value unless `ref`/`out`/`in` applies.
5. **What does boxing do?** Allocates and copies a value into an object.
6. **`new` versus `override`?** Hiding based on compile-time type versus virtual
   runtime dispatch.
7. **Does `List<int>` box?** No; values are stored directly.
8. **Can GC reclaim cycles?** Yes, if no root reaches the cycle.
9. **Does `null` force collection?** No.
10. **Why write barriers?** Record old-to-young references for correct young GC.
11. **Why can reachable objects leak?** GC follows reachability, not intent.
12. **Why use `Dispose()`?** Deterministic external-resource release.
13. **`throw` versus `throw ex`?** `throw;` preserves the original stack trace.
14. **Does `async` imply another thread?** No.
15. **Does `volatile` make `counter++` atomic?** No.
16. **How do you prove a managed leak?** Growing post-GC baseline plus retained
    types and root paths.
17. **How do you detect starvation?** Queue growth, blocked workers, rising
    thread count, low/moderate CPU, stack evidence.
18. **First rule of performance diagnosis?** Measure the actual bottleneck.

## Evidence boundary

Blocks become learner-reviewed only when the learner explicitly marks them
done. This guide does not replace:

- runnable examples and tests;
- IL/native-code inspection;
- heap/dump/trace practice;
- formal assessment;
- delayed recall.


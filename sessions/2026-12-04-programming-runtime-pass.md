# Programming and runtime fundamentals pass — 4 December 2026

## Status

The learner requested a quick C#/.NET programming-fundamentals pass. The
existing two-hour plan remains the coverage contract, but explanations should
be concise and interview-focused.

OSTEP Chapter 33 is paused, not completed. Azure AI Search remains
learner-marked complete as conceptual exposure with its missing artifacts
preserved.

## Active resume point

Begin Block 1, source code to execution:

- C# source, compiler, assembly, metadata, and IL;
- CLR loading and runtime services;
- JIT, tiered compilation, inlining, and optimization;
- ahead-of-time compilation at interview depth;
- managed/native/system-call and interoperability boundaries.

Include supplied checkpoint answers. Treat the lesson as conceptual exposure,
not independent assessment or runtime implementation evidence.

## Block 1 lesson — source code to execution

Cover the compact execution trace:

1. Roslyn compiles C# source into a PE assembly containing CIL, metadata, and a
   manifest.
2. The host starts the CLR, resolves and loads assemblies/types, and provides
   runtime services.
3. Ordinary JIT execution compiles a method to architecture-specific native
   code when needed and reuses that code within the process.
4. Tiered compilation can begin with quick or ReadyToRun code and replace hot
   methods with optimized JIT code; dynamic PGO can optimize observed hot types
   and paths.
5. Managed code still calls native runtime/OS code at interop and system-call
   boundaries.
6. Native AOT compiles IL to target-specific native code at publish time and
   avoids runtime JIT, trading portability/dynamic-code flexibility for startup
   and deployment characteristics.

Include model answers for what happens once versus per call, whether IL is
machine code, why the JIT can outperform static assumptions for hot paths, and
why managed code is not isolated from native execution. This remains
instructor-provided conceptual exposure until the learner signals `done`.

The learner marked Block 1 done. Record source-to-execution as introduced
conceptual exposure without independent IL inspection, executable tracing,
formal assessment, or delayed recall.

## Active resume point — Block 2

Continue with types, storage, and parameter semantics:

- value-type values versus reference-type references;
- stack-frame, register, heap, static, array, closure, and object-field storage;
- assignment, aliasing, mutation, and reassignment;
- default pass-by-value plus `ref`, `out`, and `in`;
- boxing/unboxing, nullable value types, copying, and lifetime intuition.

Require one integrated storage/alias trace and supplied checkpoint answers.

The learner marked Block 2 done. Record types, storage, parameter semantics,
boxing, nullable values, and closures as introduced conceptual exposure without
independent code execution or assessment.

## Active resume point — Block 3

Continue with object model, dispatch, generics, and collections:

- runtime type identity, object bookkeeping, fields, references, and layout
  intuition without promising undocumented fixed layouts;
- static, nonvirtual, virtual, interface, and delegate calls;
- overriding versus hiding;
- constructed generic types, constraints, value-type specialization, and
  reference-type code sharing;
- arrays, `List<T>`, dictionaries, equality, hashing, locality, allocation,
  and complexity.

Require one dispatch trace and one `List<int>` versus `List<object>` allocation
comparison.

The learner marked Block 3 done. Record object-model, dispatch, generics, and
collection internals as introduced conceptual exposure without independent
execution or assessment.

## Active resume point — Block 4

Continue with garbage-collection foundations:

- allocation-pointer intuition and why small allocations can be cheap;
- roots, reachability, transitive graphs, cycles, and eligibility;
- marking, optional relocation/compaction, reference updating, and reuse;
- collection triggers and stop-the-world phases;
- why assigning `null` changes reachability but neither guarantees eligibility
  nor forces immediate collection.

Require one object-graph reachability trace and supplied checkpoint answers.

The learner marked Block 4 done. Record allocation, roots, reachability,
cycles, marking, compaction, collection triggers, and eligibility-versus-timing
as introduced conceptual exposure without independent heap inspection or
assessment.

## Active resume point — Block 5

Continue with generational GC, LOH, and managed leaks:

- generations 0–2, promotion, survival, and the generational hypothesis;
- older-to-younger references, write barriers, and card-table intuition;
- LOH allocation, collection with generation 2, sweeping/fragmentation, and
  optional compaction;
- workstation/server and foreground/background GC at interview depth;
- finalization, pinning, weak references, and retention through statics,
  events, caches, timers, and long-lived collections.

Require one older-to-younger graph trace and one event-retention diagnosis.

At the learner's request, generated one complete Markdown guide containing all
eight blocks, code traces, interview traps, checkpoint answers, diagnostics,
and final synthesis:
`study-plan/programming-runtime-fundamentals-interview-guide.md`.

Generating the material does not mark Blocks 5–8 reviewed. Block 5 remains the
active resume point until the learner signals completion.

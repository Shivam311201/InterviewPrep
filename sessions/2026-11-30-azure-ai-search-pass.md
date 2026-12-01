# Azure AI Search interview pass — 30 November 2026

## Status

The Azure AI Search interviewer-depth pass is in progress. The original
one-hour outline remains the ordering framework, not the depth ceiling.

The four-hour DBMS conceptual pass was completed first. This module remains
separate from Elasticsearch and does not claim production mastery.

## Active resume point

The learner received the first-principles Block 1 explanation covering the
source-of-truth boundary, denormalized search documents, field capabilities,
analysis, inverted indexes, query execution, exact filters, BM25,
precision/recall, zero-result diagnosis, and supplied interview answers. This
is instructor-provided conceptual exposure, not independent assessment.

On 1 December 2026, the learner explicitly added internal infrastructure and
algorithm depth. Continue with **Block 1B — engine infrastructure and retrieval
algorithms**:

- transferable Lucene segment, update, deletion, and merge intuition;
- Azure service, index, partition/shard, replica, and search-unit boundaries;
- partition fan-out, shard-local candidate generation, and result merging;
- postings traversal, Boolean operations, phrase positions, BM25, and top-k;
- exhaustive KNN versus HNSW graph construction/traversal and tuning;
- vector filtering modes and their recall implications;
- parallel lexical/vector execution, RRF, and semantic reranking;
- ingestion workers, contention, throttling, freshness, and failure recovery.

Label each claim as documented Azure behavior, transferable Lucene mechanism,
or architectural inference. Require data-structure/algorithm traces,
configuration choices, time/space intuition, trade-offs, failure modes,
observability, and adversarial follow-ups.

## Block 1B execution trace — 1 December 2026

The learner asked to continue. Supply one end-to-end mechanism trace using three
documents:

- analyzer output and positional postings;
- Lucene segment/update/delete/merge intuition, explicitly not an Azure-private
  implementation claim;
- distribution across two partitions with replica copies;
- query parsing, postings union/intersection, phrase checks, shard-local BM25
  candidates, and service-level top-k merge;
- local versus global scoring statistics;
- query-vector traversal through an illustrative HNSW graph;
- lexical/vector rank fusion with calculated RRF scores;
- semantic reranking of the candidate set only;
- latency, recall, freshness, throttling, and observability implications.

This is instructor-guided conceptual exposure. Do not mark the block assessed or
mastered. After the learner signals `done`, advance to Block 2 index-schema
internals and require a defensible enterprise-document schema.

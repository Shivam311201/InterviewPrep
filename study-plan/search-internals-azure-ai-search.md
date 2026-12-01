# Azure AI Search — interviewer-depth pass

**Sequence:** complete the four-hour DBMS pass first, then take this one-hour
module.

**Goal:** understand the search-engine algorithms and service infrastructure
required to reason about Azure AI Search, then trace ingestion, lexical and
vector retrieval, distributed execution, ranking, scaling, security, and
production failure modes. The original one-hour blocks preserve topic order;
they are not a depth ceiling.

## Important boundary

Azure AI Search and Elasticsearch solve overlapping search problems, but they
are separate products. Azure documents its use of Lucene for full-text search,
so Lucene concepts may explain publicly documented behavior. Do not claim that
undocumented Azure placement, caching, scheduling, failover, segment-merging,
or replication details are known. Distinguish documented behavior, transferable
Lucene mechanisms, and architectural inference.

## Required internal-infrastructure and algorithm depth

Trace these layers rather than memorizing feature names:

1. **Document construction:** source records, denormalization, chunking,
   enrichment, JSON search documents, keys, and update semantics.
2. **Lexical indexing:** analysis, term dictionaries, postings, frequencies,
   positions, norms, immutable-segment intuition, deletion/update cost, and
   merge trade-offs where Lucene behavior is applicable.
3. **Lexical retrieval:** query parsing, analyzed versus multi-term queries,
   postings intersection/union, phrase positions, candidate generation, BM25,
   top-k collection, and scoring-statistics effects.
4. **Vector indexing:** embedding spaces, cosine/dot-product/Euclidean metrics,
   exhaustive k-nearest neighbors, HNSW graph construction and traversal, and
   memory/latency/recall parameters.
5. **Distributed service execution:** service, index, partition/shard,
   replica, search unit, query fan-out, per-shard candidates, global merge,
   indexing/query contention, throttling, and availability boundaries.
6. **Multi-stage ranking:** parallel BM25 and vector retrieval, reciprocal-rank
   fusion, optional weighting, top-50 semantic reranking, captions/answers, and
   the distinction between candidate generation and reranking.
7. **Filtering and security:** exact filter structures, prefilter/postfilter
   effects on vector recall, tenant/ACL enforcement, and why authorization is
   not a relevance signal.
8. **Ingestion infrastructure:** pull indexers versus push ingestion, change
   detection, document cracking, skillsets, enrichment trees, batch failures,
   freshness lag, reindexing, and blue/green alias changes.
9. **Operations:** partitions versus replicas, capacity and SLA implications,
   p50/p95/p99 latency, 429s, indexer failures, vector quota, embedding-version
   migrations, multi-region copies, and recovery from source.

For each mechanism, require: input/output trace, algorithm or data structure,
important configuration, time/space intuition, quality trade-off, failure
mode, observable signal, and one adversarial interview follow-up.

## Block 1 — Search foundations

**Time:** 00:00–00:10

- Document, field, token, term, corpus.
- Analyzer pipeline: character filters, tokenizer, token filters.
- Analyzed text versus exact keyword-style fields.
- Inverted index: term dictionary and postings lists.
- Filtering versus relevance scoring.
- BM25 intuition: term frequency, document frequency, document length.
- Precision, recall, and top-k retrieval.
- Lucene segment intuition: independently searchable immutable segments,
  updates as replacement plus deletion, and background merge trade-offs.
- Query execution across partitions: shard-local candidates followed by a
  service-level merge; separate documented behavior from implementation detail.

**Checkpoint:** explain how one sentence becomes searchable and why a normal
database index is not equivalent to a full-text inverted index. Then trace one
term query from the request through partition-local retrieval to final top-k.

## Block 2 — Azure AI Search index schema

**Time:** 00:10–00:20

- Search service, index, JSON search document, and key field.
- Field data types.
- `searchable`, `filterable`, `sortable`, `facetable`, and `retrievable`.
- Analyzer selection and token testing.
- Raw content, inverted indexes, and vector indexes.
- BM25 keyword ranking and scoring profiles.
- Filters, facets, autocomplete, and synonym maps.

**Checkpoint:** design fields for an enterprise document containing ID, title,
body, department, permissions, timestamp, and embedding.

## Block 3 — Ingestion and enrichment

**Time:** 00:20–00:30

- Source system remains the system of record.
- Push ingestion versus indexer-based pull ingestion.
- Data source, indexer, target index, field mappings.
- Change detection, schedules, failures, and freshness lag.
- Document cracking for files.
- Skillsets for OCR, chunking, metadata extraction, and enrichment.
- Integrated vectorization and embedding-version changes.
- Reindexing and alias/blue-green strategy.

**Checkpoint:** trace a PDF from Blob Storage through extraction, chunking,
embedding, indexing, and queryability.

## Block 4 — Keyword, vector, hybrid, and semantic retrieval

**Time:** 00:30–00:40

- Keyword search over analyzed text.
- Embeddings, dimensions, similarity, and nearest neighbors.
- Approximate HNSW-style versus exhaustive vector search.
- HNSW layers, entry-point traversal, neighbor expansion, `m`,
  `efConstruction`, and `efSearch` trade-offs.
- Metadata filters with vector retrieval.
- Vector prefilter, postfilter, and strict-postfilter recall implications.
- Hybrid keyword and vector execution.
- Reciprocal Rank Fusion for merging result lists.
- Semantic reranking after first-stage retrieval.
- Chunk size/overlap and relevance evaluation.
- Why vector search does not replace exact matching or filters.

**Checkpoint:** compare keyword-only, vector-only, hybrid, and
hybrid-plus-semantic-ranking for one user query.

## Block 5 — Scale, reliability, security, and cost

**Time:** 00:40–00:50

- Partitions increase storage and indexing capacity.
- Replicas increase query throughput and availability.
- Search units as partitions multiplied by replicas in dedicated capacity.
- Fan-out, shard-local work, merge cost, and the difference between data
  parallelism and redundant copies.
- Indexing/query contention and throttling.
- Capacity inputs: document count, index size, vector dimensions, query rate,
  update rate, filters, and replicas.
- Regional service design and multi-region index synchronization.
- Managed identity, private endpoints, RBAC, and network restrictions.
- Document-level and tenant security filters.
- Monitoring latency, throttling, indexer failures, freshness, capacity, and
  relevance quality.

**Checkpoint:** explain when to add a partition versus a replica and why a
separate search index introduces consistency/freshness trade-offs.

## Block 6 — Ten-minute hands-on synthesis

**Time:** 00:50–01:00

Design one enterprise-document search system:

1. Define the source of truth.
2. Define index fields and field attributes.
3. Choose analyzer and synonym behavior.
4. Choose chunking and embedding strategy.
5. Choose push or indexer ingestion.
6. Trace keyword, filter, facet, vector, and hybrid queries.
7. Add permission filters.
8. Select initial partitions and replicas.
9. Define freshness and failure handling.
10. State what must be measured before scaling.

## Completion evidence

Record:

- One hand-built analyzer/inverted-index trace.
- One segment/update/merge trace, explicitly labeled as transferable Lucene
  behavior rather than an undocumented Azure guarantee.
- One partition/replica query fan-out and top-k merge trace.
- One Azure AI Search index schema.
- One ingestion pipeline diagram.
- One exhaustive-KNN versus HNSW trace and tuning table.
- One BM25/vector/RRF/semantic-ranking pipeline comparison.
- One partition/replica/security/freshness trade-off table.

This pass provides interviewer-depth conceptual coverage. It does not claim
production Azure experience, undocumented Azure internals, independent
implementation, or mastery without the listed outputs and assessment.

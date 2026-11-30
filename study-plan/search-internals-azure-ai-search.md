# Azure AI Search — 1-hour interview pass

**Sequence:** complete the four-hour DBMS pass first, then take this one-hour
module.

**Goal:** understand the minimum search-engine internals required to reason
about Azure AI Search, then trace its ingestion, retrieval, scaling, security,
and production trade-offs.

## Important boundary

Azure AI Search and Elasticsearch solve overlapping search problems, but they
are separate products. This pass uses only a short conceptual comparison. It
does not attempt a separate Elasticsearch/Lucene internals course and does not
claim Elasticsearch operational knowledge.

## Block 1 — Search foundations

**Time:** 00:00–00:10

- Document, field, token, term, corpus.
- Analyzer pipeline: character filters, tokenizer, token filters.
- Analyzed text versus exact keyword-style fields.
- Inverted index: term dictionary and postings lists.
- Filtering versus relevance scoring.
- BM25 intuition: term frequency, document frequency, document length.
- Precision, recall, and top-k retrieval.

**Checkpoint:** explain how one sentence becomes searchable and why a normal
database index is not equivalent to a full-text inverted index.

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
- Metadata filters with vector retrieval.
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
- One Azure AI Search index schema.
- One ingestion pipeline diagram.
- One keyword/vector/hybrid query comparison.
- One partition/replica/security/freshness trade-off table.

This one-hour pass provides interview-ready conceptual coverage. It does not
claim deep Elasticsearch internals, production Azure experience, or mastery
without the listed outputs.

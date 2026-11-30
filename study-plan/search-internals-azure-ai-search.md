# Search-engine internals and Azure AI Search — 3-hour module

**Sequence:** complete the five-hour DBMS pass first, then take this module.

**Goal:** understand the internals common to modern search engines, use
Elasticsearch/Lucene as the transparent reference architecture, and then map
those concepts to Azure AI Search as a managed Microsoft service.

## Important boundary

Azure AI Search is not Elasticsearch and should not be presented as an
Elasticsearch deployment. They share information-retrieval concepts such as
documents, schemas/mappings, analyzers, inverted indexes, relevance scoring,
vector search, replication, and horizontal scaling, but expose different
architectures and operational controls.

- Elasticsearch exposes indices, Lucene-backed shards, primary/replica shard
  copies, segments, refresh/flush/merge behavior, routing, coordinating nodes,
  and cluster operations.
- Azure AI Search exposes search services, indexes, documents, field
  attributes, analyzers, indexers, skillsets, vector configurations,
  partitions, replicas, hybrid retrieval, semantic ranking, and managed
  capacity.

Do not infer an Azure AI Search implementation detail merely because
Elasticsearch or Lucene implements a concept in a particular way.

## Block 1 — Information-retrieval foundations

**Time:** 00:00–00:30

- Document, field, term, token, vocabulary, corpus.
- Character filters, tokenizers, token filters, normalization, stemming,
  stopwords, synonyms, n-grams.
- Inverted index, term dictionary, postings lists, document frequency, term
  frequency, positions, phrase/proximity matching.
- Exact keyword fields versus analyzed text.
- Boolean retrieval, filtering versus scoring.
- Precision, recall, ranking, and top-k retrieval.
- TF-IDF intuition and BM25 term-frequency/document-length trade-offs.

**Trace:** analyze one sentence into tokens, construct a three-document inverted
index, and rank a two-term query manually.

**Checkpoint:** explain why a B+ tree over raw strings is not a substitute for
an analyzed inverted index.

## Block 2 — Lucene and Elasticsearch storage internals

**Time:** 00:30–01:00

- JSON documents, mappings, field types, dynamic versus explicit mapping.
- Elasticsearch index versus Lucene index/shard.
- Primary shards and replica shard copies.
- Immutable Lucene segments.
- Near-real-time visibility and refresh.
- Durable transaction-log purpose and flush.
- Segment merging, deleted-document reclamation, and write amplification.
- Update as a new document version plus old-version deletion.
- Stored fields, inverted indexes, doc values, and source retrieval.
- Index aliases and zero-downtime reindexing.

**Trace:** follow one document through analysis, primary-shard routing, segment
creation, refresh, replica propagation, update, and later merge.

**Checkpoint:** distinguish refresh, flush, and merge; distinguish a replica
shard from a backup.

## Block 3 — Distributed Elasticsearch query execution

**Time:** 01:00–01:30

- Document routing to a shard.
- Coordinating-node role.
- Scatter/gather search.
- Query phase versus fetch phase.
- Per-shard top-k and global reduction.
- Distributed term statistics and score variation.
- Aggregation partial results and reduction.
- Adaptive replica selection and read scaling.
- Primary failure and replica promotion.
- Query/request cache purposes and invalidation trade-offs.
- Oversharding, hot shards, fan-out, heap pressure, and merge pressure.

**Trace:** execute one search across three primary shards and replicas, then
merge local top-k results and fetch the winning documents.

**Checkpoint:** explain why increasing shard count can improve distribution yet
hurt latency and memory usage.

## Block 4 — Azure AI Search architecture and ingestion

**Time:** 01:30–02:00

- Search service, index, JSON search document, and key field.
- `searchable`, `filterable`, `sortable`, `facetable`, and `retrievable`
  attributes.
- Analyzer selection and Analyze API.
- Keyword scoring with BM25.
- Raw content, inverted indexes, and vector indexes.
- Push ingestion versus indexer-based pull ingestion.
- Data sources, field mappings, change detection, and schedules.
- Document cracking, skillsets, chunking, OCR, enrichment, and integrated
  vectorization.
- Partitions for storage/indexing capacity; replicas for query throughput and
  availability.
- Freshness lag caused by maintaining a separate search index.

**Trace:** map a Blob/SQL source through an indexer and skillset into searchable
text, metadata, chunks, and vectors.

**Checkpoint:** explain why Azure AI Search remains a derived search index, not
the transactional system of record.

## Block 5 — Vector, hybrid, and semantic retrieval

**Time:** 02:00–02:30

- Embeddings, dimensions, similarity metrics, and top-k nearest neighbors.
- Approximate HNSW-style search versus exhaustive vector search.
- Vector-index memory and compression/quantization trade-offs.
- Chunk size and overlap.
- Metadata filters before/after vector candidate retrieval.
- Keyword and vector queries executed together.
- Reciprocal Rank Fusion for hybrid result merging.
- Semantic reranking after first-stage retrieval.
- Recall/latency/cost trade-offs and evaluation datasets.
- Embedding-version migration and reindexing.

**Trace:** run the same question through keyword-only, vector-only, hybrid, and
hybrid-plus-semantic-ranking flows.

**Checkpoint:** explain why vector search does not replace keyword filters,
exact identifiers, or lexical relevance.

## Block 6 — Hands-on design and operational interview pass

**Time:** 02:30–03:00

Design one enterprise-document search system:

1. Define source-of-truth data and synchronization strategy.
2. Define index fields and attributes.
3. Choose analyzers and synonym handling.
4. Define chunking and embedding strategy.
5. Ingest five representative documents.
6. Run keyword, filtered, faceted, vector, and hybrid queries.
7. Compare scores and failure cases.
8. Add document-level security filters and tenant boundaries.
9. Estimate index size, vector dimensions, query rate, update rate, partitions,
   and replicas.
10. Define monitoring for latency, throttling, indexing failures, freshness,
    capacity, and relevance quality.

**Final oral questions:**

- How does text become an inverted index?
- What happens during an Elasticsearch distributed search?
- Why are segments immutable, and why are merges necessary?
- How do shards differ from Azure AI Search partitions?
- How do replicas affect throughput and availability?
- How are keyword and vector results combined?
- Why can indexing and querying contend for capacity?
- How would you rebuild an index without application downtime?
- How would you enforce tenant/document access?
- Which metrics reveal poor relevance versus insufficient capacity?

## Completion evidence

This module is not complete from reading alone. Record:

- One hand-built inverted-index and BM25 trace.
- One Elasticsearch shard/query/fetch trace.
- One Azure AI Search index schema.
- One ingestion and enrichment pipeline diagram.
- Keyword, vector, hybrid, filter, facet, and semantic-ranking query results.
- One capacity/security/freshness trade-off table.
- Answers to the final oral questions.

Do not claim Elasticsearch implementation knowledge solely from using Azure AI
Search, and do not claim Azure AI Search operational knowledge solely from
studying Elasticsearch internals.

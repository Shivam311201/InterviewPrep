# Resume topic revision — 2-hour defense pass

**Source:** the latest tracker-backed resume, currently the Databricks
infrastructure version prepared and approved on 15 November 2026.

**Sequence:** complete the ten-hour technical crash plan first, then use this
block to connect those mechanisms to every claim made on the resume.

**Goal:** explain each resume item truthfully from first principles: problem,
constraints, architecture, personal contribution, alternatives, failure modes,
measurement, and result. This is revision, not resume rewriting.

**Total focused study:** exactly 120 minutes.

## Block 1 — Resume map and interview narrative

**Time:** 00:00–00:15 (15 minutes)

- Build a claim inventory: experience bullets, skills, coursework, and awards.
- Prepare 30-second, 2-minute, and deep-dive versions of current-role work.
- Separate team context from personal ownership.
- Define every metric precisely: population, baseline, measurement window, and
  causal contribution.
- Prepare one success, one failure, one disagreement, and one trade-off story.

**Output:** one evidence table with claim, mechanism, ownership, metric source,
trade-off, and likely follow-up.

## Block 2 — Policy platform, Kubernetes, IaC, and CI/CD

**Time:** 00:15–00:30 (15 minutes)

- API-based policy enforcement and validation placement.
- Hosted service boundaries, request flow, idempotency, and failure handling.
- Kubernetes scheduling, deployments, services, health checks, and scaling.
- Terraform/IaC state, plan/apply, drift, modules, and rollback boundaries.
- CI/CD gates, safe rollout, configuration validation, and automated rollback.
- Security and compliance without overstating guarantees.

**Checkpoint:** draw the 100K+-daily-release validation path and explain what
happens when the policy service, network, or central store fails.

## Block 3 — Kafka, Kusto, replication, and data pipelines

**Time:** 00:30–00:45 (15 minutes)

- Kafka topics, partitions, consumer groups, offsets, ordering, and delivery
  semantics.
- Idempotency, duplicate handling, replay, backpressure, and poison messages.
- Application Insights as source and Kusto as analytical destination.
- Schema evolution, checkpoints, lag, freshness, and reconciliation.
- Cross-region resilience versus true consistency and disaster recovery.

**Checkpoint:** trace one of the 10M+ records end to end and defend the chosen
partition key, retry behavior, correctness model, and recovery process.

## Block 4 — Redis caching and distributed-system trade-offs

**Time:** 00:45–01:00 (15 minutes)

- Cache-aside/read-through/write-through choices.
- Keys, values, TTLs, invalidation, consistency, and cache stampedes.
- Partitioning, replication, failover, hot keys, and multi-region behavior.
- Availability versus stale data.
- Eviction, memory limits, observability, and graceful degradation.
- How redundant-call and latency reductions were measured.

**Checkpoint:** explain the 500 ms to 100 ms result, what remained on cache
miss, and how the service behaves during Redis or regional failure.

## Block 5 — Scheduling, concurrency, load balancing, and performance

**Time:** 01:00–01:15 (15 minutes)

- Job queues, workers, concurrency limits, fairness, and starvation.
- Throttling, rate limiting, backpressure, retries, and cancellation.
- Locking versus lock-free/state-partitioned designs.
- L7 routing, Azure Front Door, health probes, TLS termination, and failover.
- Latency percentiles, throughput, saturation, bottleneck identification, and
  controlled before/after measurement.

**Checkpoint:** defend the 3.3-minute to 30-second startup improvement and the
1M+-monthly-request load-balancing architecture without confusing concurrency,
parallelism, throughput, and latency.

## Block 6 — Azure AI Search, RAG, Semantic Kernel, and MCP

**Time:** 01:15–01:30 (15 minutes)

- Source of truth, ingestion, chunking, embeddings, indexes, and freshness.
- Keyword, vector, hybrid, and semantic retrieval.
- RAG retrieval, prompt/context assembly, grounding, citations, and evaluation.
- Semantic Kernel orchestration and tool/plugin boundaries.
- MCP server resources/tools, authentication, authorization, validation, and
  operational safety.
- Agentic workflows, feedback loops, failure modes, and human oversight.

**Checkpoint:** trace one troubleshooting query through MCP, Azure AI Search,
RAG generation, validation, and response; explain how the 45% and 150K+ metrics
were defined.

## Block 7 — Languages, backend tools, and core CS claims

**Time:** 01:30–01:45 (15 minutes)

- C++, C#, Python, SQL, and JavaScript: strongest use case and runtime model for
  each; do not claim equal depth.
- Node.js event loop and asynchronous I/O.
- APIs, Docker containers, Azure, Grafana, YAML, and operational telemetry.
- Operating Systems, DBMS, OOP, and Computer Networks connections to the
  production systems above.
- Choose one concrete code/design example for every listed skill family.

**Checkpoint:** answer “Where did you use it, why was it selected, what broke,
and what would you change?” for every technical-skills line.

## Block 8 — Full resume defense mock

**Time:** 01:45–02:00 (15 minutes)

For each experience bullet, answer:

1. What exact problem existed?
2. What constraints mattered?
3. What did you personally design or implement?
4. What was the request/data/control flow?
5. Why this design over alternatives?
6. What failed and how was it detected/recovered?
7. How was the metric measured?
8. What would change at 10x scale?

Include the internship, awards, coursework, and strongest/weakest listed
language. Record any unsupported or imprecise claim for resume correction rather
than inventing an answer.

**Final output:** six architecture sketches and one claim-defense sheet covering
every resume bullet and skills line.

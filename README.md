# NostraDB

**A database built for stateful AI agents.**

Most agent stacks glue together a vector store for semantic lookup, a relational database for app state, Redis for scratchpads, and ad-hoc JSON logs for traces. Context fractures across those boundaries: updated facts overwrite history, parallel subagents trample shared state, and retrieval returns raw text chunks with no awareness of token budgets or prompt caches.

NostraDB unifies agent memory, state branching, and context retrieval into a single engine.

> **Status:** Early design and initial repository setup. Architecture and storage primitives are currently in active planning before implementation begins.

---

## Why Agents Need a Different Database

Traditional databases and flat RAG pipelines assume human analysts or stateless CRUD requests. Autonomous agents operate differently:

- **Knowledge changes over time:** An agent needs to know both what is true *now* and what was believed *when a past decision was made*.
- **Execution is speculative:** Subagents fork hypotheses, run parallel tool attempts, fail, backtrack, and merge only verified outcomes.
- **Reads are bounded by context windows:** Queries shouldn't just return matching rows—they should pack deduplicated, provenance-backed context within a strict token budget without invalidating LLM prompt caches.
- **Agents learn procedures, not just facts:** Remembering *how* a task succeeded or failed (tool sequences, preconditions, error patterns) matters as much as static documents.

---

## Core Architecture (Planned)

### 1. Four-Tier Agent Memory Model
- **Semantic Memory:** Entities, policies, and structured facts stored in a **bitemporal knowledge graph** (`valid_time` + `system_time`) with non-destructive fact supersession and lineage.
- **Episodic Memory:** Time-ordered conversation turns, observations, and decision traces linked back to the entities they touched.
- **Procedural Memory:** Indexed tool-call DAGs and execution trajectories tagged with preconditions, outcomes, and reliability scores so agents can recall proven playbooks.
- **Working Memory (Blackboard):** Ephemeral, TTL-scoped shared state with optimistic concurrency for coordinating multi-agent runs.

### 2. True Copy-on-Write State Branching (`fork` / `diff` / `merge`)
Instead of a single mutable state or linear append-only log, NostraDB treats agent state like Git:
- **`fork`:** Snapshot memory in O(1) for a subagent, speculative plan, or evaluation run.
- **`diff` & `rewind`:** Inspect exactly which facts, edges, or workspace entries changed during a run, and roll back failed trajectories cleanly.
- **`merge`:** Promote verified facts and learned procedures back to `main` with conflict detection on contradictory assertions.

### 3. Embedded-First, Object-Store Scalable
- **Local-first ergonomics:** Designed to run embedded in-process with zero external services for sub-millisecond local reads and single-file portability.
- **Cloud tiering:** Optionally sync snapshots and WAL segments to S3-compatible object storage to scale across distributed agent fleets without changing the query API.

### 4. Deterministic-First Ingestion
Calling an LLM to extract entities on every write adds latency, token cost, and eventual-consistency lag. NostraDB separates the write path:
- **Synchronous structural ingest:** Deterministically indexes tool inputs/outputs, JSON payloads, code ASTs, and diffs on commit for immediate transactional visibility.
- **Optional async enrichment:** Runs LLM entity resolution and relation extraction in the background only for unstructured prose.

### 5. Token-Budget & Prompt-Cache-Aware Retrieval
Hybrid retrieval fuses **dense vector similarity**, **BM25 lexical search**, and **multi-hop graph traversal**, governed by context-native constraints:
- Explicit `token_budget` allocation across memory tiers.
- Salience and recency decay scoring.
- **Prefix-stable ordering** so static system/semantic blocks stay pinned at the front of the prompt and keep provider KV/prompt caches warm.

### 6. Active Memory Consolidation
Append-only memory degrades over time. Scheduled background compaction handles:
- Duplicate entity merging and contradiction resolution.
- Salience decay and TTL eviction of stale working state.
- **Episodic-to-semantic distillation**—compressing raw action logs into concise, durable rules linked to their source traces.

---

## Roadmap

- [ ] **Phase 1 — Storage & Branching Core:** Embedded storage layout, MVCC snapshots, and Copy-on-Write `fork` / `diff` / `merge` primitives.
- [ ] **Phase 2 — Bitemporal Graph & Hybrid Index:** Typed entity/edge store, valid-time/system-time queries, integrated vector + BM25 indexing.
- [ ] **Phase 3 — Context Query Engine:** Token-budgeted context packing, prefix-stable serialization, and procedural trajectory indexing.
- [ ] **Phase 4 — Agent Ecosystem:** Native MCP server, Python & TypeScript bindings, background consolidation workers, and S3-compatible snapshot sync.

---

## License

TBD

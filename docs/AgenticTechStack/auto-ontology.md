---
type: Reference
title: NVIDIA Auto Ontology
description: "NVIDIA Auto Ontology is an open-source Python framework for building semantic, graph-based reasoning layers over data — enabling deterministic query generation, accurate text-to-SQL, and explainable AI for LLM and agent workflows."
tags: [tech-stack, semantic-layer, ontology, knowledge-graph, text-to-sql, agentic-ai]
timestamp: 2026-11-17T00:00:00Z
---

# NVIDIA Auto Ontology

## Overview

NVIDIA Auto Ontology is an open-source library that generates and serves an enterprise ontology from existing data context (schemas, metadata, query history) and exposes it to any agent harness through MCP, CLI, and API. Its primary use case is structured data analytics (text-to-SQL), where an ontology — a governed map from business concepts to underlying data — improves agent accuracy by grounding ambiguous natural-language queries in certified definitions.

The core premise: agents can retrieve documents and query databases, but reliability gates agentic analytics. An ontology provides the context agents need to answer accurately — what each business concept means, where the data lives, how it connects, how to calculate it, and whether to trust it. Auto Ontology reduces the expert effort required to build that ontology by drafting a first version automatically, leaving experts to certify the judgment calls that schemas and metadata alone cannot capture.

Auto Ontology leads the BIRD-Interact and BEAVER benchmarks, which test text-to-SQL accuracy in interactive flows with ambiguous user inputs and large, messy databases.

## How It Works

Auto Ontology operates in two stages: **Generate** (build the ontology) and **Answer** (use it to respond to questions).

### Stage 1 — Generate

The ingestion service builds a first draft from source databases, then experts certify it:

1. **Catalog ingest** — read tables, columns, keys, views, and query history; tag PII if enabled; embed tables and columns in pgvector
2. **Per-table profiling** — a model finds foreign key candidates and junction tables, writes column descriptions, and names the terms
3. **Cross-table grouping** — group copies of a schema into term families, link foreign keys to referenced terms; a model attaches unlinked foreign key columns, suggests SQL attributes from query history, and describes each column attribute
4. **Output** — the ontology in Postgres with embeddings in pgvector, exportable as Apache Ossie YAML

The result is a semantic graph. Terms answer six questions:

| Question | Ontology element |
|---|---|
| What does it mean? | **Concept** — a term (e.g. Customer, Invoice Line) with description and synonyms |
| Where is it? | **Mapping** — column attributes tying each term to tables and columns |
| What's connected? | **Relationship** — joins between tables including bridge tables |
| How do I calculate it? | **Metric** — SQL attributes: reviewed SQL expressions under a term |
| Where does it come from? | **Lineage** — each term and attribute links to its source tables and columns |
| Should I use it? | **Certification** — experts mark names, descriptions, and attributes as reviewed |

### Stage 2 — Answer

The reasoning model answers each question in a loop, choosing one tool at a time:

- **`retrieve`** — search the semantic layer by meaning and by name for business concepts, column meanings, and named calculations; results include tables and columns with their descriptions, definitions with SQL, and join paths
- **`run_sql`** — examine stored values or test a draft query; before running, table and column names are checked against the catalog
- **`submit`** — deliver the final query with explanation; the query is checked and run; errors go back to the model to fix
- **`check_answerable`** — before answering, verify that the ontology covers the question; if not, clarify rather than hallucinate

Every answer comes back with its SQL and the steps that produced it, so the result can be checked against the source.

## Architecture

| Component | Technology | Port |
|---|---|---|
| Frontend (web UI + API gateway) | Next.js, Better Auth, Prisma | 3000 |
| Backend (text-to-SQL agent, ontology APIs) | FastAPI (Python 3.12+), LangChain | 3001 |
| Ingestion service (semantic compilation) | FastAPI (Python 3.12+) | 3002 |
| MCP server (read-only agent tools) | FastMCP | 3003 |
| Postgres + pgvector | PostgreSQL 17 | 5432 |
| HashiCorp Vault (optional) | Vault | — |

Clients (browser, REST scripts, MCP clients) connect through the web app on port 3000; MCP clients connect through the MCP server on port 3003. The backend (3001) and ingestion service (3002) should remain on a private network.

## MCP Tools for Agents

The MCP server exposes read-only tools over the ontology, with each call running under the signed-in user's permissions:

| Job | Tools |
|---|---|
| Readiness | `check_readiness` |
| Terms | `search_terms`, `get_term`, `get_term_columns`, `get_term_sql_attributes`, `get_sql_attribute`, `describe_table` |
| Answerability | `check_answerable` |
| Questions | `ask_question` |

## Model Roles

Auto Ontology uses four model roles, defaulting to NVIDIA NIM on build.nvidia.com:

| Role | Default model | Function |
|---|---|---|
| REASONING | nvidia/nemotron-3.5-lightning-30b-a3b | Runs the answering agent, `check_answerable`, builds the ontology, detects PII |
| NON_REASONING | nvidia/nemotron-3.5-lightning-30b-a3b | Rewrites follow-up questions, plans charts, runs quick steps |
| EMBED | nvidia/nemotron-3.5-embed-1b | Indexes tables, columns, terms, and SQL attributes in pgvector |
| RERANK | nvidia/nemotron-3.5-rerank-8b | Picks term owning each bridge-table SQL attribute during compilation |

Any OpenAI-compatible endpoint can be substituted per role via `<ROLE>_ENDPOINT`, `<ROLE>_API_KEY`, and `<ROLE>_MODEL`.

## Data Source Connectors

Auto Ontology connects to 12 engines: PostgreSQL, MySQL, Oracle, Databricks, Snowflake, ClickHouse, Trino, Google BigQuery, Apache Kyuubi, HeavyDB, Microsoft Fabric (Warehouse or Lakehouse SQL endpoint), DuckDB, SQLite.

## Apache Ossie Compatibility

Auto Ontology is compatible with **Apache Ossie**, the open standard for exchanging semantic models. Ossie provides a YAML-based portable format for exporting and importing ontology definitions, making models portable across tools and organizations. Import/export via Settings → Import / Export or the REST API (`POST /api/model/import`, `POST /api/model/export`).

## Agent Skill Files

Three `SKILL.md`-format skills teach a coding agent to work with Auto Ontology:

| Skill | Covers |
|---|---|
| `nvidia-ontology-setup` | Install, connect sources, compile, prove readiness |
| `nvidia-ontology-management` | Inspect, model, certify, import/export, and publish |
| `nvidia-ontology-query` | Ask questions and validate the SQL, rows, and answer |

## Relationship to Other Semantic Layer Approaches

| Approach | Auto Ontology's role |
|---|---|
| Raw text-to-SQL (no semantic layer) | Auto Ontology adds an ontology stage that grounds queries in governed term definitions, reducing hallucinated joins and inconsistent metric logic |
| Metric-focused semantic layers (dbt, Cube, Snowflake Semantic Views) | Complementary: semantic layers govern metric SQL; Auto Ontology governs the semantic mapping from business questions to those metrics — both can coexist |
| OpenMetadata | Complementary: OpenMetadata captures metadata, lineage, and institutional memory; Auto Ontology builds the query-time ontology that agents use to formulate SQL |
| Knowledge graphs (JanusGraph, Neo4j) | Auto Ontology outputs an Ossie-portable semantic graph that can feed into a broader knowledge graph infrastructure |

## Best Practices

| Challenge / Area | Description | Solution / Recommendation |
|---|---|---|
| Ambiguous business terms in queries | Agents conflate "revenue" definitions across systems | Define metric SQL attributes in the ontology and certify them before production use; `check_answerable` surfaces coverage gaps before the agent attempts a query |
| Expert bottleneck on ontology creation | Semantic modeling is slow when done from scratch | Use Auto Ontology's automated draft to handle schema-derivable structure; focus expert time on business logic (revenue recognition, active-user definition) that schemas cannot infer |
| Multi-source definition conflicts | The same concept is defined differently in different source systems | Use Auto Ontology's reconciliation step to group copies into term families; certify the canonical definition per term |
| Agent hallucinating unavailable data | Agent generates SQL for a concept that has no data coverage | Use `check_answerable` as the first tool call; return a coverage score and clarification request rather than a hallucinated answer |
| Keeping ontology current | Schema drift makes certified terms stale | Re-run ingestion after significant schema changes; re-certification surfaces only changed objects, not the whole ontology |

## See Also

- [Semantic Data Layer Technology Radar](./semantic-data-layer-radar.md) — full landscape of semantic layer tools, including where Auto Ontology fits
- [OpenMetadata](./open-metadata.md) — open-source metadata and context platform; complementary to Auto Ontology for lineage and institutional memory
- [JanusGraph](./README.md#graph-databases) — distributed graph database that can store the semantic graph Auto Ontology generates
- [Agent Tech Stack References](./README.md) — broader stack overview
- [Context Engineering](../ContextEngineering/README.md) — strategies for curating agent context; Auto Ontology is a supply-side context engineering tool
- [RAG Implementation](../RAG/Readme.md) — retrieval-augmented generation; Auto Ontology's retrieve tool applies RAG principles to the ontology for agent query resolution
- [Production Best Practices: Context Engineering](../ProductionBestPractices/context-engineering.md) — production context management guidance
- [Standards: MCP](../Standards/mcp.md) — the Model Context Protocol that Auto Ontology's MCP server implements

## References

- [NVIDIA Auto Ontology — GitHub](https://github.com/NVIDIA/auto-ontology) — open-source Python framework for semantic, graph-based reasoning layers over data; MCP server, text-to-SQL agent, Apache Ossie compatibility; Apache 2.0 license

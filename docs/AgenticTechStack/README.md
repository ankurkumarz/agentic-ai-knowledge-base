---
type: Reference
title: Agent Technology Stack
description: "The Agent Technology Stack represents the comprehensive ecosystem of platforms, tools, and frameworks that enable the development, deployment, and operation of AI agents at scale"
tags: [tech-stack, agentic-ai]
timestamp: 2026-07-17T00:00:00Z
---
# Agent Technology Stack

## Overview

The Agent Technology Stack represents the comprehensive ecosystem of platforms, tools, and frameworks that enable the development, deployment, and operation of AI agents at scale. This section provides detailed coverage of the technology landscape from foundational platforms to specialized workflow engines and popular agent implementations.

## Agent Tech Stack References

![Comprehensive agent technology stack overview showing the layers and components for building AI agents](../assets/images/platforms-agent-tech-stack-overview.png)

*Source: [Letta AI Agent Stack](https://www.letta.com/blog/ai-agents-stack)*

The modern agent technology stack encompasses multiple layers:

- **Agent Platforms**: Cloud-native platforms providing comprehensive agent development and deployment capabilities
- **Workflow Engines**: Orchestration frameworks for building complex agent workflows
- **Development Frameworks**: Libraries and SDKs for agent development (covered in Section 4)
- **Infrastructure**: Runtime environments, memory systems, and observability tools
- **Integration Layer**: APIs, protocols, and connectors for external system integration

Across these layers, this wiki maintains **Technology Radars** that summarize ecosystem choices:

- **Thoughtworks Tech Radar (Vol. 34, Apr 2026)**: [Agentic AI Digest](thoughtworks-radar-vol34.md) — 118-blip industry radar with full agentic AI coverage (Section 5.1.1)
- **Semantic Data Layer Radar**: [Semantic Data Layer Technology Radar](semantic-data-layer-radar.md) — cloud-native (Snowflake Semantic Views, Databricks Metric Views, Power BI/Fabric, QuickSight Topics, Looker) vs. universal semantic layers (dbt Semantic Layer, Cube, AtScale, Denodo, Honeydew) and the emerging Open Semantic Interchange (OSI) standard (Section 5.1.2)
- **Frameworks Radar**: [Agentic Framework Solutions](../AgenticFrameworks/solutions.md) (Section 4.16)
- **Agent Platforms & Stack**: Platform coverage in this section (5.2) plus vendor deep dives in Section 5 and 18
- **Observability Radar**: [Agent Observability Tech Radar](../Observability/tech-radar.md) (Section 12.4)

## Key Components

### Platform Layer
- **Google Vertex AI Agent Builder**: Enterprise-grade agent development platform
- **AWS AgentCore**: Scalable agent deployment and operation platform
- **Microsoft Azure AI Agent Service**: Integrated agent services within Azure ecosystem
- **Third-party SaaS Platforms**: Specialized agent platforms and marketplaces

### Infrastructure and Hosting
- **AWS**: [GenAI Foundation with AWS](https://aws.amazon.com/blogs/machine-learning/architect-a-mature-generative-ai-foundation-on-aws/) provides comprehensive infrastructure for generative AI applications
![Generative AI foundation](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2025/05/29/ML-18501-Platform-Components.png)
- **GPU Hosting**: [Lambda.ai](https://lambda.ai) offers NVIDIA H100, A100 & more Tensor Core GPUs available on-demand in a public cloud for high-performance agent workloads

### Caching and Performance
- **Semantic Caching**: [Redis LangCache](https://redis.io/langcache/) - A fully-managed semantic cloud caching service that reduces large language model (LLM) costs and improves response times for AI applications

### LLM (AI) Gateway
- **AISuite**: [AISuite by Andrew Ng](https://github.com/andrewyng/aisuite) - Simple, unified interface to multiple Generative AI providers
- **Arch Gateway**: [Arch Gateway](https://www.archgw.com/) - An AI-native Gateway built on top of Envoy providing request clarification, query routing, and data extraction

### Code Execution and Sandboxes
Agents' ability to spin up fully-isolated environments to safely execute AI-generated and untrusted code at scale.

#### Managed Sandboxes
- **Koyeb Sandbox**: [Koyeb Sandboxes](https://www.koyeb.com/blog/koyeb-sandboxes-fast-scalable-fully-isolated-environments-for-ai-agents) - Fast, scalable, fully isolated environments for AI agents and workflows, executing untrusted or user-generated code securely, prototyping applications quickly, testing APIs or libraries in clean environments

### Web Search and Data Extraction
- **AgentQL**: [AgentQL.com](https://www.agentql.com/) - Query language and Playwright integrations for interacting with elements and extracting data quickly
- **Lightpanda**: [github.com/lightpanda-io/browser](https://github.com/lightpanda-io/browser) — Headless browser built from scratch in Zig for AI agents and automation. Not a Chromium fork: 16× less memory (123 MB vs 2 GB peak for 100 pages) and 9× faster execution (5 s vs 46 s) than headless Chrome on the same benchmark workload. Exposes a CDP server (drop-in replacement for Chrome DevTools Protocol), WebDriver Bidi, and an MCP server, so existing Puppeteer/Playwright scripts connect without code changes. Native `lightpanda agent` mode drives the browser with natural-language commands and outputs a **PandaScript** (vanilla JS with browser primitives) that can be replayed deterministically without an LLM at runtime — useful for prototyping with an LLM and shipping the script to production. Supports Anthropic, OpenAI, Gemini, Vertex AI, Mistral, OpenRouter, Ollama, and any OpenAI-compatible endpoint. Apache 2.0. Available via Homebrew, AUR, Docker, and pre-built binaries for Linux/macOS.

### Context Engines for Coding Agents
- **Unblocked**: [getunblocked.com](https://getunblocked.com/) - AI "context engine" that indexes a codebase alongside its documentation, tickets, and team conversations into a knowledge graph, surfaced to coding agents and developers via Slack, terminal, web, and MCP. Raised a $20M Series A; positions itself as the missing institutional-knowledge layer that pure code-search tools lack — answering "why" a piece of code exists, not just "what" it does.

### Agent Communication Infrastructure
- **Novu**: [github.com/novuhq/novu](https://github.com/novuhq/novu) - Open-source Agent Communication Infrastructure (ACI) providing a unified conversation model that connects any agent to messaging surfaces — Slack, Microsoft Teams, Telegram, WhatsApp, email, and an in-app inbox — without each agent needing bespoke integration code per channel.

### Orchestration Layer
- **Open Source Workflow Engines**: MIT/Apache licensed orchestration frameworks
- **Self-hosted Solutions**: Enterprise-controlled workflow platforms
- **Business Process Integration**: Workflow engines designed for enterprise processes
- **No-code Solutions**: Visual workflow builders for non-technical users

### Agent Ecosystem
- **Coding Agents**: Specialized agents for software development tasks (Claude Code, Cursor, OpenCode, OpenAI Codex)
- **Research Agents**: Agents focused on information gathering and analysis
- **Personal AI Agents**: Self-improving, persistent agents with cross-session memory — see **[Hermes Agent](../AgentPlatforms/hermes-agent.md)** (Nous Research) as a leading OSS example
- **Super Agents**: General-purpose agents capable of complex multi-domain tasks
- **Domain-specific Agents**: Agents tailored for specific industries or use cases

## Navigation

This section is organized into the following subsections:

- **5.2 Agentic AI Platforms**: Comprehensive coverage of major cloud platforms and SaaS solutions
- **5.3 Workflow Engine/Frameworks**: Detailed analysis of orchestration and workflow tools
- **5.4 Popular AI Agents**: Survey of notable agent implementations across different categories

Each subsection provides detailed technical analysis, architecture diagrams, and practical guidance for selecting and implementing the appropriate technology stack components for your agentic AI initiatives.

## Integration with Other Sections

The Agent Technology Stack closely integrates with:
- **Section 4**: Agent Development Frameworks (the development layer) — see the **Agentic Framework Solutions Tech Radar** for framework selection
- **Section 6**: Industry Standards (protocols and interoperability)
- **Section 11**: Security (platform security considerations)
- **Section 12**: Observability (monitoring and operations) — see the **Agent Observability Tech Radar** for tooling and platform choices

## Search and Vector Databases

- [PageIndex AI](https://pageindex.ai/): vectorless, reasoning-based retrieval framework

## Graph Databases

Persistent graph stores for knowledge graphs, ontologies, and relationship-driven agent reasoning.

| Tool | Type | License | Notes |
|---|---|---|---|
| **[JanusGraph](https://janusgraph.org/)** | Distributed graph database | Apache 2.0 | Linux Foundation project (since 2017); supports 100B+ vertices/edges; ACID + eventual consistency; native Apache TinkerPop™ / Gremlin; pluggable storage backends (Cassandra, HBase, Bigtable, ScyllaDB) and index backends (Elasticsearch, Solr, Lucene); OLTP + OLAP via Apache Spark; suited as the graph store layer under agent-facing knowledge graphs and ontologies |

For a broader semantic knowledge stack assessment (ontologies, knowledge graphs, semantic layers) see the **[Semantic Data Layer Technology Radar](semantic-data-layer-radar.md)**.

## Memory and Context Management

Dedicated infrastructure for agent memory — persisting context across sessions, managing retrieval, and unifying memory with skills and resources.

| Tool | Type | Open Source | Radar Rating | Notes |
|---|---|---|---|---|
| **[OpenViking](https://openviking.ai/)** | Hierarchical context database (filesystem paradigm) | Yes (Apache 2.0) | 🟡 Assess | ByteDance/Volcano Engine; unifies memory, resources, skills via L0/L1/L2 tiering; ~80% token reduction vs. flat RAG |
| **[Mem0](https://github.com/mem0ai/mem0)** | Memory layer + managed API | Yes (Apache 2.0) | 🟢 Adopt | ~54K stars; semantic + episodic; most widely adopted |
| **[Graphiti (Zep)](https://github.com/getzep/graphiti)** | Temporal knowledge graph | Yes (Apache 2.0) | 🟢 Adopt | ~25K stars; bi-temporal data model |
| **[Letta (MemGPT)](https://github.com/letta-ai/letta)** | Stateful agent runtime | Yes (Apache 2.0) | 🔵 Trial | OS-inspired working memory; ~21K stars |
| **[Supermemory](https://github.com/supermemoryai/supermemory)** | Memory API + Memory Router | Yes (MIT) | 🔵 Trial | Sub-300ms recall; transparent context injection |
| **[Redis Agent Memory Server](https://github.com/redis/agent-memory-server)** | Session + semantic memory | Yes (MIT) | 🔵 Trial | Official Redis project; working + LTM in one store |

For full radar assessments, decision criteria, and selection guidance see **[Agent Memory Solutions](../AgentMemory/solutions.md)**.

#### See Also

- **[Semantic Data Layer Technology Radar](semantic-data-layer-radar.md)**: Radar for cloud-native and universal semantic data layer products
- **[Agent Memory Solutions Radar](../AgentMemory/solutions.md)**: Full radar for memory and context management tooling
- **[Agent Development Frameworks](../AgenticFrameworks/README.md)**: Development tools and frameworks
- **[Frameworks Technology Radar](../AgenticFrameworks/solutions.md)**: Technology radar for development frameworks
- **[Agent Platforms](../AgentPlatforms/README.md)**: Cloud and SaaS platform options
- **[Observability](../Observability/Readme.md)**: Monitoring and observability solutions
- **[Observability Tech Radar](../Observability/tech-radar.md)**: Technology radar for observability tools and platforms
- **[Security Frameworks](../SecurityFrameworks/Readme.md)**: Security considerations for tech stacks

## References

- [Unblocked](https://getunblocked.com/) — AI context engine indexing codebase, docs, tickets, and conversations into a knowledge graph
- [Novu — GitHub](https://github.com/novuhq/novu) — Open-source Agent Communication Infrastructure connecting agents to messaging channels
- [Lightpanda — GitHub](https://github.com/lightpanda-io/browser) — Headless browser built in Zig for AI agents; 16× less memory, 9× faster than headless Chrome; CDP/Bidi/MCP server; native agent mode with PandaScript output
- [JanusGraph](https://janusgraph.org/) — Distributed, open source, massively scalable graph database under the Linux Foundation; native Apache TinkerPop / Gremlin; pluggable storage and index backends

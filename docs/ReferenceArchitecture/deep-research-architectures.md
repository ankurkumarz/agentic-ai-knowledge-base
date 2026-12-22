---
type: Architecture
title: Deep Research Agent Architectures
description: Four architectural patterns for Deep Research agents — Monolithic, Pipeline-Based, Multi-Agent, and Hybrid — derived from a survey of 80 products.
tags: [architecture, deep-research, multi-agent, agentic-ai]
timestamp: 2025-06-01T00:00:00Z
---

# Deep Research Agent Architectures

## Overview

Deep Research is a class of AI system capability that performs in-depth analysis of a topic by autonomously searching and synthesising hundreds of online sources into a structured report. Use cases span academic research, business intelligence, competitive analysis, and scientific discovery. A 2025 survey (arXiv:2506.12594) reviewed 80 Deep Research products and distilled four recurring architectural patterns. All four share the same functional components; they differ in how those components are integrated and who controls the execution flow.

![Design Patterns](../assets/images/deep-research-domains.png)
(Source: https://shchegrikovich.substack.com/p/4-architectures-of-deep-research)

---

## Common Components

Every Deep Research system, regardless of architecture, includes these functional units:

| Component | Role |
|---|---|
| **Foundation Model** | Core reasoning and generation |
| **Task Planning** | Breaks the user query into a search strategy |
| **Tools & API Integrations** | Access to external data sources |
| **Web Browsing** | Live retrieval of online content |
| **State Management (Memory)** | Tracks progress, intermediate findings, context |
| **Source Evaluation** | Validation and fact-checking of retrieved content |
| **Output Generation** | Synthesis of findings into the final report |

The high-level flow is consistent across architectures: receive user request → plan search queries → browse and retrieve content → analyse and validate → generate report.

---

## The Four Architectures

### 1. Monolithic

All components are tightly integrated into — and controlled by — a single Foundation Model.

**Characteristics:**
- Single FM manages the entire execution flow end-to-end
- No explicit pipeline stages or agent boundaries
- Quality of the final report is directly bounded by how well the model uses its tools

**Trade-offs:**

| Advantage | Limitation |
|---|---|
| Easiest to implement and debug | Hard to scale and extend |
| High reasoning coherence (unified context) | No modularity — component upgrades require full model changes |
| Low architectural overhead | Performance ceiling set by single model capability |

**When to choose:** Initial prototyping, quick proof-of-concept, or scenarios where end-to-end coherence matters more than scale.

---

### 2. Pipeline-Based

Execution is split into a fixed sequence of single-responsibility stages, each processing the output of the previous stage.

**Canonical stage sequence:**

1. **Query Processing** — classifies intent and expands the initial query
2. **Information Retrieval** — uses a browser/crawler to fetch content
3. **Content Analysis** — extracts facts and verifies claims
4. **Output Generation** — synthesises the final report

**Characteristics:**
- Execution flow is controlled by the pipeline definition itself, not by an FM
- Each stage focuses on a single job

**Trade-offs:**

| Advantage | Limitation |
|---|---|
| Highly modular — stages can be swapped independently | Fixed sequence restricts research flexibility |
| Reproducible and deterministic | Poor at handling novel query types that break the assumed stage order |
| Easier to test and monitor individual stages | Inter-stage handoff failures can silently degrade quality |

**When to choose:** When reproducibility is paramount, or when usage patterns are well-understood and stable.

---

### 3. Multi-Agent

Multiple specialised agents collaborate to produce the final answer, connected via a shared message bus with separate memory instances per agent.

**Characteristics:**
- Execution flow is fully dynamic, driven by agent specialisations and coordination
- Agents communicate via a message bus
- Each agent maintains its own memory instance
- Requires a dedicated **Agent Coordination Layer**

**Trade-offs:**

| Advantage | Limitation |
|---|---|
| Highly flexible — agents can dynamically route and re-route tasks | Coordination overhead; harder to debug and trace |
| Scales well to novel or complex query types | Requires robust coordination layer design |
| Specialised agents can be independently improved | Message bus and memory isolation add infrastructure complexity |

**When to choose:** When research tasks are highly varied and an agent's specialisation provides meaningful improvement over a generalist approach.

---

### 4. Hybrid

Combines elements from the previous three architectures: predefined pipelines handle well-known intents; multi-agent coordination handles novel or ambiguous intents.

**Characteristics:**
- Uses Monolithic or Pipeline paths for recognised, stable query types
- Falls back to Multi-Agent for open-ended or unfamiliar requests
- Balances reproducibility (pipeline) with flexibility (multi-agent)

**Trade-offs:**

| Advantage | Limitation |
|---|---|
| Best of all worlds — reproducible where possible, flexible where needed | Most complex to design, test, and operate |
| Can progressively migrate patterns as usage matures | Intent classification at the routing boundary must be reliable |

**When to choose:** Production systems with a mix of well-defined and exploratory research workloads.

---

## Evolutionary Migration Path

The four architectures form a natural progression for teams building Deep Research products:

1. **Start Monolithic** — write custom tools and embed them in a prompt. Fastest path to a working prototype.
2. **Migrate to Pipeline** — once usage patterns stabilise, split tool usage into discrete stages for reproducibility.
3. **Evolve to Multi-Agent** — when the pipeline's fixed stages become a bottleneck for research flexibility, convert stages into specialised agents.
4. **Adopt Hybrid** — use predefined pipelines for well-known intents and multi-agent routing for new or ambiguous ones.

---

## Best Practices

| Challenge | Description | Recommendation |
|---|---|---|
| Architecture selection | Choosing the right starting point | Default to Monolithic for prototypes; switch to Pipeline once patterns stabilise |
| Intent routing in Hybrid | Misrouting degrades both reproducibility and quality | Invest in a reliable intent classifier before building the Hybrid layer |
| Source evaluation | Hallucinated or low-quality retrieved content | Make Source Evaluation an explicit, mandatory stage regardless of architecture |
| State management | Long research tasks lose context mid-run | Use persistent state (memory) with checkpointing, especially in multi-agent and hybrid designs |
| Coordination layer | Multi-agent systems fail silently on message bus errors | Build observability into the coordination layer from day one |

---

## See Also

- [Multi-Agent System Architecture](../Architecture/multi-agent-system.md)
- [RAG Reference Architecture](rag-architecture.md)
- [AI Automation](ai-automation.md)
- [Agentic Design Patterns: System-Theoretic Framework](../DesignPatterns/system-theoretic-patterns.md)
- [Agent Memory Management](../AgentMemory/README.md)
- [Observability Goals](../Observability/goals.md)

## References

- [4 Architectures of Deep Research Agents](https://shchegrikovich.substack.com/p/4-architectures-of-deep-research) — shchegrikovich, Substack summary of the survey paper
- [A Comprehensive Survey of Deep Research: Systems, Methodologies, and Applications](https://www.arxiv.org/abs/2506.12594) — primary survey paper covering 80 Deep Research products
- [Awesome Deep Research list](https://github.com/scienceaix/deepresearch) — curated resource list

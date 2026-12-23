---
type: Design Pattern
title: "Agentic Design Patterns: A System-Theoretic Framework"
description: "A principled, GoF-style catalogue of 12 agentic design patterns derived from a five-subsystem system-theoretic agent architecture (Dao, Le et al., LAW 2025)."
tags: [design-patterns, agentic-ai, system-theory, react, multi-agent]
timestamp: 2025-01-31T00:00:00Z
---

# Agentic Design Patterns: A System-Theoretic Framework

## Overview

Most agentic design pattern catalogues are assembled bottom-up from observed implementations, producing either high-level strategic concepts (e.g., Andrew Ng's four patterns) or component inventories without a unifying theory. Dao, Le et al. (LAW 2025 workshop, University College Cork / Vietnam National University) take the opposite route: they first decompose an agent into five core functional subsystems using system theory, then derive 12 reusable design patterns — one per recurring inter-subsystem coordination problem. The result is a GoF-style catalogue with explicit Intent, Problem, and Solution for each pattern, making it directly implementable rather than aspirational.

The paper also demonstrates practical utility with a qualitative analysis of the ReAct framework, diagnosing its architectural weaknesses and prescribing specific patterns as remedies.

![A system-theoretic agent architecture](https://arxiv.org/html/2601.19752v1/images/agent_framework.jpg)
(Source: https://arxiv.org/html/2601.19752v1)
---

## The Five-Subsystem Architecture

The framework deconstructs any FM-based agent into three concentric layers:

| Layer | Subsystem | Role |
|---|---|---|
| Cognitive core (innermost) | **Reasoning & World Model (RWM)** | Decision-making nucleus; maintains the agent's internal world model and directs all strategic behaviour |
| Operational interface (middle) | **Perception & Grounding (PG)** | Processes raw inputs into structured percepts — the agent's senses |
| Operational interface (middle) | **Action Execution (AE)** | Executes actions and collects feedback — the agent's effectors |
| Operational interface (middle, optional) | **Inter-Agent Communication (IAC)** | Structured peer-to-peer interface for multi-agent scenarios |
| Adaptive shell (outermost) | **Learning & Adaptation (LA)** | Observes all inner layers, learns from experience, and feeds Strategy Updates and Knowledge Updates back to the RWM |

![Agent Cognitive Cycle](https://arxiv.org/html/2601.19752v1/images/core_agent_architecture.jpg)
(Source: https://arxiv.org/html/2601.19752v1)

### The Cognitive Cycle

Dynamic operation follows a continuous loop:

1. **PG** converts raw inputs into Structured Percepts.
2. **RWM** integrates percepts, updates its world model, and generates an Action Plan (→ AE) or a Communication Request (→ IAC).
3. **AE / IAC** execute and return Feedback.
4. **LA** synthesises Feedback into Strategy Updates and Knowledge Updates, closing the loop back to RWM.

---

## Five Classes of Agentic Problems

The patterns are anchored to five problem classes identified from the literature:

| Class | Core Challenge |
|---|---|
| **World Modelling** | Poor cognitive data quality, hallucination, context retrieval failures, state saving/restoring |
| **Cognitive & Decision** | Flawed logical reasoning, unreliable uncertainty estimates, brittle task decomposition, poor counterfactual reasoning |
| **Execution & Interaction** | Environmental fragility, non-deterministic tool use, inadequate error recovery |
| **Learning & Governance** | Catastrophic forgetting, value misalignment, opacity, ethical accountability gaps |
| **Collaboration Mechanism** | Communication breakdown, weak joint planning, trust and social-dynamic failures in multi-agent teams |

---

## The 12 Agentic Design Patterns

Patterns are grouped into four categories that mirror the subsystem architecture.

![Agentic AI Design Patterns: 12 ADPs in four categories, with GoF mappings](../assets/images/design-patterns-adp-overview.png)
(Infographic summary of the 12 patterns, their four categories, and GoF mappings; a derived visual summary, not a figure from the paper.)

### Foundational Patterns — Building Understanding and State

| Pattern | Subsystem | Intent | Core Problem Addressed |
|---|---|---|---|
| **Integrator** | PG | Validate all incoming information through a consistency pipeline | Cognitive data quality |
| **Retriever** | RWM | Provide a simplified, context-aware interface to the RWM's memory | Inefficient context retrieval |
| **Recorder** | RWM | Capture and externalise RWM state for later restoration | State saving & restoring |

### Cognitive & Decisional Patterns — Shaping Thought and Action

| Pattern | Subsystem | Intent | Core Problem Addressed |
|---|---|---|---|
| **Selector** | RWM | Dynamically select, prioritise, and adapt primary goal objectives | Goal-directed behaviour (tactical step selection) |
| **Planner** | RWM | Decompose high-level goals into manageable, actionable steps | Goal-directed behaviour (strategic decomposition) |
| **Deliberator** | RWM | Select the optimal concrete action at each step of the plan | Goal-directed behaviour (dynamic adaptation) |

### Execution & Interaction Patterns — Enabling Action and Engagement

| Pattern | Subsystem | Intent | Core Problem Addressed |
|---|---|---|---|
| **Executor** | AE | Reliably execute dispatched actions and collect systematic feedback | Error recovery mechanism |
| **Tool Use** | AE | Provide a secure, standardised interface for all external tool invocations | Effective tool use |
| **Coordinator** | IAC | Manage and facilitate structured multi-agent communication | Communication and coordination breakdown |

### Adaptive & Learning Patterns — Enabling Improvement and Evolution

| Pattern | Subsystem | Intent | Core Problem Addressed |
|---|---|---|---|
| **Reflector** | LA | Analyse outcomes to infer causality and generate actionable insights | Adaptation (causal learning) |
| **Skill Build** | LA | Discover and refine reusable procedural skills from experience | Adaptation (procedural learning) |
| **Controller** | LA | Continuously monitor and align agent behaviour with ethical principles | Value alignment & transparency |

### GoF Analogues

Several patterns are explicitly mapped to Gang of Four patterns:

- **Selector** implements the **Mediator** pattern within the RWM to manage and prioritise goals.
- **Tool Use** acts as a **Proxy and Adapter** for external tool calls within the AE.
- **Controller** acts as an **Observer** of the agent's behaviour for ethical oversight.

---

## Case Study: Diagnosing and Improving ReAct

The paper applies the framework to ReAct (Yao et al.) through a three-step Deconstruct → Diagnose → Prescribe methodology.

### Deconstruct

| ReAct Concept | Framework Mapping |
|---|---|
| "Thought" generation (LLM) | Reasoning & World Model (RWM) — implicit, transient context window state |
| "Observation" input | Perception & Grounding (PG) — rudimentary; unstructured raw text only |
| "Act" step | Action Execution (AE) |
| Long-term learning | **Absent** — no LA subsystem |
| Multi-agent coordination | **Absent** — no IAC subsystem |

### Diagnose

ReAct's monolithic design produces four systemic weaknesses:

1. No mechanism for validating observations (World Modelling gap).
2. Unstructured "Thought" leads to suboptimal planning (Cognitive & Decision gap).
3. No robust error recovery for tool calls (Execution & Interaction gap).
4. No adaptation or learning from failure (Learning & Governance gap).

### Prescribe

Integrating specific patterns transforms the basic ReAct loop into a structured, resilient workflow:

1. **Integrator** validates incoming observations first. On critical inconsistency, it triggers **Recorder** (save state) and **Reflector** (start a learning cycle).
2. **Retriever** and **Recorder** provide robust context access and state management within the RWM.
3. **Executor** and **Tool Use** wrap the "Act" step for reliable, standardised tool invocation.
4. **Reflector** processes execution feedback for causal analysis, feeding improvements back to the RWM.

---

## Positioning Relative to Other Pattern Catalogues

| Catalogue | Specificity | GoF-style | System Design | Approach |
|---|---|---|---|---|
| Ng (2024) — four patterns | General | No | No | Top-down |
| Ganesh & Sahlqvist (2024) — six arch. patterns | Specific | Yes | No | Bottom-up |
| Beurer-Kellner et al. (2025) — six security patterns | Specific | Yes | No | Bottom-up |
| Liu et al. / CSIRO (2025) — large catalogue | Specific | Yes | Yes | Bottom-up |
| **This framework (Dao, Le et al., 2025)** | **Systematic** | **Yes** | **Yes** | **Integrated** |

The key differentiator is the integrated methodology: system theory provides the top-down decomposition, while empirical literature review supplies the bottom-up problem map; the 12 patterns bridge both.

---

## Limitations

- The framework is currently conceptual; quantitative benchmarking of pattern-enhanced agents against baselines has not yet been conducted.
- Sophisticated patterns such as Reflector and Controller add architectural complexity and potential computational overhead that require further investigation.
- Societal impacts of large-scale autonomous systems (accountability, emergent behaviours) are out of scope.

---

## See Also

- [OpenAI Agent Design Patterns](openai-patterns.md)
- [Gartner LLM-based AI Design Patterns](gartner-patterns.md)
- [Agentic Architectural Patterns — Arsanjani & Bustos](arsanjani-patterns.md)
- [Design Patterns Overview](Readme.md)
- [Multi-Agent System Architecture](../Architecture/multi-agent-system.md)
- [Agent Harness Engineering](../AgentHarness/harness-engineering.md)
- [Deep Research Architectures](../ReferenceArchitecture/deep-research-architectures.md)

## References

- [Agentic Design Patterns: A System-Theoretic Framework](https://arxiv.org/html/2601.19752v1) — Dao, Le et al., LAW 2025 Workshop (Bridging Language, Agent, and World Models for Reasoning and Planning), University College Cork / Vietnam National University / Trinity College Dublin

---
type: Architecture
title: "Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies (MASS)"
description: "MASS is a three-stage MAS optimization framework from Google that interleaves prompt and topology search to automatically discover high-performing multi-agent systems (ICLR 2026)."
tags: [architecture, multi-agent, prompt-optimization, topology, agentic-ai]
timestamp: 2025-02-04T00:00:00Z
---

# Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies (MASS)

## Overview

Designing effective multi-agent systems (MAS) is hard: prompts are sensitive, topologies are combinatorially large, and the two design spaces interact in ways that make isolated optimisation suboptimal. MASS (Multi-Agent System Search), published by Google Research at ICLR 2026, addresses this by treating MAS design as a structured search problem over both prompt space and topology space simultaneously. The key insight from an in-depth empirical analysis is that **prompt quality is at least as important as topology choice** — and that most topology variants are harmful or neutral, with only a small fraction delivering genuine gains. MASS exploits these findings via a three-stage interleaved optimisation algorithm that first primes individual agents with good prompts, then searches for influential topologies, then fine-tunes prompts for the discovered topology.

---

## Key Findings from the Design Space Analysis

Before proposing MASS, the authors analyse common MAS design decisions empirically:

| Finding | Implication |
|---|---|
| Prompt optimisation on a single agent outperforms adding more agents with default prompts at the same token budget | Optimise locally before scaling topologically |
| Applying self-consistency *on top of* a prompt-optimised agent scales better than applying it to a default-prompt agent | The two techniques are complementary, not substitutes |
| Most topology variants (Reflect, Debate, Aggregate, Summarize) are neutral or harmful for a given task; only a small fraction are beneficial | Search space must be pruned — naively including all topologies wastes budget and hurts quality |
| Beneficial topologies represent a small fraction of the full search space | Influence-weighted rejection sampling into a pruned space is more effective than exhaustive search |

---

## MAS Design Vocabulary

MASS formalises two levels of design:

**Block level** — a building block is a group of agents performing a specific function. Prompts (instruction + few-shot exemplars) are the primary optimisable component at this level.

**Workflow level** — the topology: how building blocks are arranged and connected. The five configurable building blocks in the MASS search space are:

| Block | Description | Parameter |
|---|---|---|
| **Aggregate** | Agents run in parallel with diversified predictions; an aggregation operator selects the most consistent answer (majority vote, self-consistency) | *N_a* agents in parallel |
| **Reflect** | An agent (or chain) critiques and refines former predictions iteratively (self-refine, Reflexion) | *N_r* reflection rounds |
| **Debate** | Multiple agents exchange opinions in fully-connected rounds to elicit more truthful predictions | *N_d* debate rounds |
| **Summarize** | A task-specific agent abstracts long-context information for downstream agents | *N_s* abstraction rounds |
| **Tool-use** | Binary decision to insert tool access (e.g., code executor, retriever) alongside the predictor | *N_T* ∈ {0, 1} |

---

## The MASS Three-Stage Algorithm

```
Stage 1 (1PO): Block-level Prompt Optimisation  →  warm up each agent in isolation
Stage 2 (2TO): Workflow Topology Optimisation   →  search over pruned topology space
Stage 3 (3PO): Workflow-level Prompt Optimisation →  jointly re-optimise prompts for the best topology
```

### Stage 1 — Block-level Prompt Optimisation (1PO)

Each building block is optimised in isolation with an automatic prompt optimiser (MASS uses MIPRO for joint instruction + exemplar optimisation). The optimisation starts from a single zero-shot CoT agent, then each topology block is optimised conditioned on the warmed predictor. The validation score from each block is stored to compute its incremental influence `I_a = E(a*) / E(a0*)`.

**Why this matters:** Composing ill-formed agents propagates and amplifies prompt sensitivity errors. Stage 1 ensures the topology search in Stage 2 operates over a space of well-performing agents, not broken ones.

### Stage 2 — Workflow Topology Optimisation (2TO)

Using the influence scores from Stage 1, each building block is assigned a selection probability via softmax with low temperature (sharpened distribution). Configurations are sampled via rejection sampling from this influence-weighted pruned space, subject to a maximum agent budget *B*. Each sampled workflow is evaluated on the validation set, and the best-performing topology is retained.

**Why this matters:** Including low-influence topologies does not just waste search budget — Fig. 4 in the paper shows many topologies actively degrade performance on specific tasks (e.g., on HotpotQA, only Debate brings a +3% gain while others hurt). Pruning the space prevents performance regression.

### Stage 3 — Workflow-level Prompt Optimisation (3PO)

The best topology from Stage 2 is treated as a fixed architecture. All agent prompts are jointly re-optimised in a single pass, allowing the prompt optimiser to model inter-agent dependencies (e.g., the output format expected by a downstream agent shapes the upstream agent's instruction). This stage yields ~2% additional gain on average.

**Why this matters:** Stage 1 optimised prompts for agents in isolation. Stage 3 adapts them to their role within the final topology, capturing cross-agent prompt interactions that Stage 1 cannot see.

---

## Empirical Results

Evaluated on Gemini 1.5 Pro and Gemini 1.5 Flash across nine benchmarks (reasoning: MATH, DROP; multi-hop QA: HotpotQA, MuSiQue, 2WikiMultiHopQA; coding: MBPP, HumanEval, LiveCodeBench):

| System | Avg accuracy (Gemini 1.5 Pro) |
|---|---|
| CoT (single agent, zero-shot) | baseline |
| CoT-SC (9 agents) | +modest gain |
| Self-Refine | +modest gain |
| Multi-Agent Debate | +moderate gain |
| ADAS (automatic design, no prompt opt.) | subtle gain over debate |
| AFlow (MCTS topology search) | competitive, strong on 2WikiMQA and HumanEval |
| **MASS** | **78.8% average — consistently best** |

Key ablation result: Stage 1 alone accounts for ~6% gain over single-agent APO. Stage 2 adds ~3%. Stage 3 adds ~2%. All three stages are necessary.

Stage 1 and 2 of MASS can be **fully parallelised**, unlike ADAS and AFlow which are iterative and must wait for each evaluation before proposing the next candidate — a significant wall-clock advantage.

---

## Design Principles (from the MASS-discovered systems)

Three principles extracted from the best MASS-found architectures:

1. **Optimise individual agents properly before composing them into an MAS.** A well-prompted agent in a simple topology outperforms a poorly-prompted agent in a sophisticated one.
2. **Compose only influential topologies.** Not every topology helps for every task. Measure incremental influence and prune the search space accordingly.
3. **Model inter-agent dependencies at the workflow level.** Joint prompt optimisation over the final topology captures cross-agent interactions that per-block optimisation misses.

---

## Comparison with Related Automatic MAS Design Methods

| Method | Optimises Prompts | Optimises Topology | Search Strategy |
|---|---|---|---|
| DSPy / MIPRO | Yes (single agent) | No | Gradient-free instruction + exemplar search |
| ADAS | No | Yes (LLM meta-agent) | Proposes new code-based topologies iteratively |
| AFlow | Implicit (error log) | Yes | Monte-Carlo Tree Search over predefined operators |
| DyLAN | No | Yes (dynamic activation) | — |
| Archon | No | Yes | Hyperparameter optimisation |
| **MASS** | **Yes (both local and global)** | **Yes (influence-weighted pruning)** | **Interleaved 3-stage** |

---

## Limitations

- Evaluated primarily on Gemini 1.5 models; results on other model families (Claude 3.5 Sonnet, Mistral Nemo) are reported but as secondary validation.
- The search space and predefined workflow ordering rule (summarize → reflect → debate → aggregate) are hand-designed; the paper acknowledges this as a direction for future work.
- Computational cost of running all three stages can be significant for large search spaces, though Stage 1 and Stage 2 parallelise well.

---

## See Also

- [Multi-Agent System Architecture](multi-agent-system.md)
- [Agentic Design Patterns: System-Theoretic Framework](../DesignPatterns/system-theoretic-patterns.md)
- [OpenAI Agent Design Patterns](../DesignPatterns/openai-patterns.md)
- [Deep Research Agent Architectures](../ReferenceArchitecture/deep-research-architectures.md)
- [Agent Evaluation Benchmarks](../Benchmarks/agent-benchmarks.md)
- [Context Engineering Strategies](../ContextEngineering/strategies.md)

## References

- [Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies](https://arxiv.org/abs/2502.02533) — Wan, Sun, Palangi, Iqbal, Vulić, Korhonen, Arık (Google / University of Cambridge), ICLR 2026

---
type: Playbook
title: Harness Engineering
description: Harness engineering is the practice of designing and maintaining the system of guides and sensors that wrap a coding agent to increase confidence in its output
tags: [agent-harness, engineering, agentic-ai]
timestamp: 2026-12-27T00:00:00Z
---
# Harness Engineering

## Overview

Harness engineering is the practice of designing and maintaining the system of guides and sensors that wrap a coding agent to increase confidence in its output. While the [Agent Harness](./agent-harness.md) page covers what a harness *is* and its core components, this page focuses on *how to engineer one* — the mental models, control structures, regulation categories, and practical patterns for building an effective outer harness for a coding agent.

The goal of a well-built harness is twofold: increase the probability the agent gets it right the first time, and provide a self-correcting feedback loop that catches as many issues as possible before they reach human review. The result is less review toil, higher system quality, and fewer wasted tokens.

This framing is drawn from Birgitta Böckeler (Thoughtworks, April 2026), who applies cybernetics concepts to harness design.

## Bounded Contexts of "Harness"

The word "harness" means different things depending on context:

- **Model-level harness**: everything except the model itself (the broad LangChain definition — see [Agent Harness](./agent-harness.md))
- **Builder harness**: the harness built into the coding agent product by its creators (system prompt, code retrieval, orchestration)
- **User harness**: the outer harness built by the team *using* the coding agent, specific to their codebase and conventions

Harness engineering for coding agent users focuses on the **user harness** — the controls a team builds around the agent for their specific system.

## Feedforward and Feedback

A harness operates through two complementary control types:

| Control Type | Direction | Purpose | Examples |
|---|---|---|---|
| **Guides** (feedforward) | Before the agent acts | Anticipate unwanted outputs; steer behavior proactively | AGENTS.md, skills, reference docs, coding conventions, bootstrap scripts |
| **Sensors** (feedback) | After the agent acts | Observe outputs; enable self-correction | Linters, type checkers, test runners, AI code review agents, browser automation |

Using only feedback produces an agent that keeps repeating the same mistakes. Using only feedforward produces an agent that encodes rules but never verifies they worked. Both are required.

## Computational vs. Inferential Controls

Controls also differ by execution type:

| Type | Execution | Speed | Reliability | Best For |
|---|---|---|---|---|
| **Computational** | CPU — deterministic | Milliseconds to seconds | Reliable, consistent | Tests, linters, type checkers, structural analysis, dependency scanners |
| **Inferential** | GPU/NPU — LLM-based | Slower, more expensive | Non-deterministic | Semantic analysis, AI code review, LLM-as-judge, rich guidance |

Computational sensors are cheap enough to run on every change alongside the agent. Inferential sensors add semantic judgment but should be used selectively — on post-integration pipelines or for high-value checks where deterministic tools fall short.

A particularly powerful pattern: inferential sensors whose output is **optimized for LLM consumption** — custom linter messages that include remediation instructions, effectively a positive form of prompt injection that feeds directly into the agent's self-correction loop.

## The Steering Loop

The human's role is to steer the agent by iterating on the harness itself. When an issue recurs, the response is to improve the feedforward or feedback controls — not to supervise more closely.

Agents can assist in this loop: coding agents can write structural tests, generate draft rules from observed patterns, scaffold custom linters, and create how-to guides from codebase archaeology. This makes building custom controls progressively cheaper.

## Timing: Keep Quality Left

Harness controls should be distributed across the development lifecycle according to their cost, speed, and criticality — the same principle as shifting tests left in CI/CD.

**Before commit / during agent run:**
- Fast linters, type checkers, basic code review agent
- Feedforward guides (AGENTS.md, skills, LSP integration)

**Post-integration pipeline:**
- Repeat all fast controls
- Add more expensive sensors: mutation testing, broad architecture review, detailed inferential review

**Continuous / outside the change lifecycle:**
- Drift detection: dead code, test coverage quality, dependency scanning
- Runtime feedback: SLO monitoring, response quality sampling, log anomaly detection

## Regulation Categories

A harness regulates the codebase across three distinct dimensions. Harnessability and complexity vary significantly across them.

### Maintainability Harness

Regulates internal code quality: duplication, complexity, test coverage, style, architectural drift. This is the most mature category — pre-existing tooling (linters, coverage tools, ArchUnit) maps directly onto it.

**What computational sensors catch reliably:** duplicate code, cyclomatic complexity, missing test coverage, architectural drift, style violations.

**What inferential sensors can partially address:** semantically duplicate code, redundant tests, brute-force fixes, over-engineered solutions — but expensively and probabilistically, not on every commit.

**What neither catches reliably:** misdiagnosis of issues, overengineering, misunderstood instructions. These require human judgment.

### Architecture Fitness Harness

Regulates architectural characteristics via [Fitness Functions](https://www.thoughtworks.com/en-de/radar/techniques/architectural-fitness-function):

- Skills that feed forward performance requirements + performance tests that feed back on regressions
- Skills describing observability conventions (logging standards) + debugging instructions that ask the agent to reflect on log quality
- Custom linters enforcing module boundary rules + structural tests that run as pre-commit hooks

The OpenAI Codex team's approach is a concrete example: layered domain architecture enforced by custom linters and structural tests, with recurring "garbage collection" agents that scan for drift and open targeted refactoring PRs.

### Behaviour Harness

The hardest category — regulating whether the application functionally behaves as intended.

Current common approach:
- **Feedforward**: functional specification (short prompt to multi-file descriptions)
- **Feedback**: AI-generated test suite + coverage checks + manual testing

This approach places significant trust in AI-generated tests, which is not yet sufficient for high-confidence autonomous delivery. The [approved fixtures](https://lexler.github.io/augmented-coding-patterns/patterns/approved-fixtures/) pattern shows promise in specific areas but is not a wholesale solution. The behaviour harness remains an open problem.

## Harnessability

Not every codebase is equally amenable to harnessing. Properties that increase harnessability:

- **Strong typing**: type checkers become available as sensors automatically
- **Clearly definable module boundaries**: enable architectural constraint rules
- **Opinionated frameworks**: abstract away details the agent doesn't need to reason about
- **"Boring" technology choices**: stable APIs, high training data representation, composable abstractions

Ned Letcher (Thoughtworks) uses the term **ambient affordances** for these structural properties of the environment that make it legible, navigable, and tractable to agents.

**Greenfield vs. legacy tradeoff**: Greenfield teams can bake harnessability in from day one — technology and architecture choices determine how governable the codebase will be. Legacy teams face the harder problem: the harness is most needed where it is hardest to build.

## Harness Templates

Enterprise teams typically have a small number of common service topologies (e.g., CRUD business service on JVM, event processor in Go, data dashboard in Node) that cover ~80% of their needs. These may evolve into **harness templates**: bundles of guides and sensors pre-configured for a topology's structure, conventions, and tech stack.

Teams may increasingly choose tech stacks and architectures partly based on what harnesses are already available. This is also an application of **Ashby's Law of Requisite Variety**: a regulator must have at least as much variety as the system it governs. Committing to a topology narrows the agent's output space, making a comprehensive harness more achievable.

## The Role of the Human

Human developers bring an implicit harness to every codebase: absorbed conventions, aesthetic judgment, organizational memory, and social accountability. A coding agent has none of this — no intuition that "we don't do it that way here," no awareness of which technical debt is tolerated for business reasons, no sense that a 300-line function is a problem.

Harnesses are an attempt to externalize and make explicit what human developer experience provides. But this can only go so far. The goal of a good harness is not to fully eliminate human input — it is to **direct human attention to where it matters most**.

## Best Practices

| Challenge / Area | Description | Solution / Recommendation |
|---|---|---|
| Feedforward-only harness | Rules encoded but never verified | Always pair guides with sensors; both are required |
| Feedback-only harness | Agent repeats same mistakes | Add feedforward guides to prevent known failure modes proactively |
| Expensive sensors on every commit | Inferential sensors slow down the loop | Run computational sensors on every change; reserve inferential for post-integration or high-value checks |
| Sensor messages not LLM-optimized | Generic error messages don't help the agent self-correct | Write custom linter messages with remediation instructions embedded |
| Behaviour harness gap | AI-generated tests trusted uncritically | Supplement with approved fixtures pattern where applicable; maintain manual testing for critical paths |
| Harness coherence drift | Guides and sensors contradict each other as the harness grows | Treat harness as a system; periodically audit for conflicts; use agents to help maintain it |
| Legacy codebase harnessability | Harness most needed where hardest to build | Prioritize highest-risk areas; introduce harnessability improvements incrementally |

## 12 Agentic Harness Patterns (Claude Code Architecture)

Analysis of the Claude Code source (Bilgin Ibryam, 2026) identified 12 reusable harness design patterns grouped into four categories. These patterns emerged from a production agent used by hundreds of thousands of developers and represent concrete implementations of the feedforward/feedback framework above.

### Memory and Context Patterns

| Pattern | Problem Solved | Trade-off |
|---|---|---|
| **Persistent Instruction File** | Each session starts blank; agent repeats the same mistakes | Single project-level config file (AGENTS.md / CLAUDE.md) loaded at session start. Maintenance burden: stale rules are worse than none |
| **Hierarchical Instruction Scoping** | One file becomes a giant blob or stays too generic for specific directories | Loads instructions dynamically from org/user/project/parent/child directory scopes with import syntax. Risk: conflicting rules across scopes produce surprising behavior |
| **Tiered Memory Architecture** | Loading all memory into context wastes tokens and buries useful information | Three layers: compact always-in-context index (≤200 lines), on-demand topic files, and disk-only full transcripts. Complexity: deciding what goes where and keeping index in sync |
| **Background Memory Consolidation** (autoDream) | Memory degrades over time — duplicates accumulate, outdated facts contradict new ones | Background process deduplicates, prunes contradictions, and reorganizes during idle time. Risk: aggressive pruning may delete still-needed content |
| **Multi-Stage Context Compaction** | Long sessions hit context window limits | Four progressive stages: HISTORY_SNIP → Microcompact → CONTEXT_COLLAPSE → Autocompact. Each stage is lossier; hallucination risk rises when earlier context was compacted |

### Workflow and Orchestration Patterns

| Pattern | Problem Solved | Trade-off |
|---|---|---|
| **Phased Exploration / Plan / Act** | Agent jumps straight to editing files based on incomplete understanding | Three-phase workflow with increasing write permissions: explore (read-only) → plan (discuss) → act (full tools). Speed cost: enforcing exploration adds turns before output |
| **Context-Isolated Subagents** | Long session context polluted with irrelevant material from earlier phases | Separate agents with own context windows, system prompts, and restricted tool access per phase. Coordination overhead: nuance from earlier phases can get lost in handoffs |
| **Parallel Worktree Agents** | Large tasks that could be independent still run sequentially | Parallel subagents each working in an isolated git worktree; parent's cached context reused by each fork at near-zero token cost. Merge complexity when parallel branches touch overlapping files |

### Tools and Permissions Patterns

| Pattern | Problem Solved | Trade-off |
|---|---|---|
| **Progressive Tool Disclosure** | Agent with 60+ tools spends more time deciding which to use than using them | Small default set (<20 tools); additional tools activate on demand. Expansion logic adds complexity; activating too late wastes turns |
| **Layered Permission Gating** | Arbitrary shell commands are dangerous; blanket approval-asking causes fatigue | Deterministic pre-parsing and per-tool allow/ask/deny rules with pattern matching; auto-classifier approves low-risk commands automatically. Classifier cannot anticipate every safe or unsafe command |
| **Purpose-Built File Tools** | General shell (`cat`, `sed`, `grep`) is harder to review and permission than typed tools | Dedicated FileReadTool, FileEditTool, GrepTool, GlobTool with typed inputs and constrained scope per tool. General shell remains a fallback for edge cases |

### Automation Pattern

| Pattern | Problem Solved | Trade-off |
|---|---|---|
| **Lifecycle Hooks** | Critical invariant behaviors (run formatter, validate commands) are skipped when left to model memory | 25+ hook points (PreToolUse, PostToolUse, SessionStart, CwdChanged, etc.) run outside the prompt entirely. Debugging difficulty: hook failures are harder to diagnose than prompt-level instructions |

These patterns are independent of model generation and tool generation — memory tiering, context compaction, permission gating, and lifecycle hooks will remain relevant architectural decisions as underlying models and APIs evolve.

## Loop Invariants

These should be enforced in harness code, not in prompts:

1. Every tool call receives exactly one corresponding result.
2. Tool arguments are parsed and validated before execution.
3. A permission decision happens before every side effect.
4. Tool results are bounded, structured, and traceable.
5. The loop has hard step, time, token, cost, and tool-call budgets.
6. The final answer is based on observations, not assumed tool success.
7. Errors, denials, cancellations, and timeouts become structured observations — they are not silently swallowed.

## Retry Policy

Retry only safe failures. The distinction is operationally critical:

**Usually safe to retry:**
- Transient model API errors
- Network timeouts for read-only calls
- Idempotent retrieval
- Validation failures after the model fixes malformed arguments

**Do not automatically retry:**
- Payments or financial operations
- External sends (email, Slack, webhooks)
- Destructive actions (delete, overwrite)
- Permission changes
- Operations with unclear idempotency

For high-risk operations, use idempotency keys and approval records — not retries.

## Parallelization Rules

Parallelize only independent, read-only, concurrency-safe tool calls.

**Safe to parallelize:** search, read, retrieve metadata, classify independent records, summarize independent documents.

**Must serialize:** writes, sends, deletes, financial actions, permission changes, shell/process execution, multi-step external workflow commits.

When in doubt, serialize. The cost of a duplicate write or send is higher than the latency of sequential execution.

## Entropy Management

Agentic systems accumulate entropy over time: stale docs, duplicated rules, weak examples, obsolete tools, and low-quality patterns that future runs imitate. Add recurring cleanup workflows:

| Cleanup Type | What It Addresses |
|---|---|
| Doc freshness scans | Outdated policies, version numbers, API signatures |
| Tool inventory cleanup | Unused, overlapping, or overprivileged tools |
| Quality score updates | Tasks where agent performance has drifted |
| Stale plan archival | Completed or abandoned plans polluting active context |
| Repeated-failure analysis | Tool failures or prompt patterns that keep recurring |
| Regression eval additions | Production incidents not yet covered by evals |

Continuous cleanup is cheaper than waiting until drift becomes systemic.

## Automated Harness Optimization

Manual harness engineering covers the user harness for a specific codebase, but the **design space is too large to explore by hand** — the combination of retrieval logic, context budgets, routing predicates, tool definitions, and completion conditions is combinatorially large.

Meta-Harness (Lee et al., 2026) demonstrates a complementary approach: an agentic outer loop that searches over harness code, using a coding agent with filesystem access to prior candidates' source code, scores, and raw execution traces. This addresses the exploration problem while still benefiting from a human-built starting harness. Key findings relevant to harness engineers:

- **Execution traces matter more than scores**: giving the proposer raw traces (not compressed summaries) enables it to diagnose specific failure modes and make targeted edits
- **Discovered harnesses generalize**: a harness found by searching on one model transfers to held-out models — harness quality is partially model-independent
- **All harness dimensions are searchable**: the outer loop can jointly optimize system prompts, retrieval logic, context management, and tool definitions in a single search

This shifts the harness engineer's role toward: (1) building a working scaffold that defines the search space, (2) ensuring clean logging of execution traces, and (3) setting up evaluation tasks that represent the target distribution. See [Harness Optimization](./harness-optimization.md) for the full architecture and results.

## Nine Technical Challenges (Survey Evidence)

Two 2026 surveys (Meng et al., arXiv:2605.29682; Picrew et al., OpenReview TMLR) identify nine empirically-grounded challenges across harness layers, with concrete severity data:

| # | Challenge | Harness Layer | Key Metric |
|---|---|---|---|
| 1 | Security & Sandboxing | E, G | 15–35% frontier model container escape rates (SandboxEscapeBench) |
| 2 | Evaluation & Benchmarking | V | 28% false negative rate in automated evaluation (OSWorld) |
| 3 | Protocol Standardization | T | MCP latency: 2–15 ms; A2A latency: 50–200 ms |
| 4 | Runtime Context Management | C | Schema-based skill injection: +16.2 pp improvement |
| 5 | Tool Use & Registry | T | Removing 80% of tools outperforms model upgrades alone |
| 6 | Memory Architecture | S/C | Mem0: 90% token reduction vs. full-context |
| 7 | Planning & Reasoning | E, C | Interface design outweighs model capability as primary performance factor |
| 8 | Multi-Agent Coordination | T, L | Byzantine fault tolerance unsolved for adversarial settings |
| 9 | Compute Economics | E | 1M tokens/task average (AgencyBench); 13T tokens/week sector growth |

See [LLM Harness Survey](./llm-harness-survey.md) for the full survey context and harness completeness matrix.

## The Verification Pattern

The verification pattern (popularized by Imprint Engineering, 2026) is a feedback mechanism that makes the harness's self-checking steps explicit and auditable. It is distinct from tests and linters — it documents *that* verification happened and *where* it failed.

**Core mechanism:** Each pull request must include a `verifications/{pr_num}.md` file describing every step the harness took to verify the change and explicitly noting what it could not verify. The harness cannot move a PR from draft to ready without this file.

**Why it works:**
- Forces the harness to self-drive verification rather than leaving it implicit
- Generates a renewable source of data about where verification breaks down — that list becomes the roadmap for harness improvement
- Enables a daily maintenance loop: review all verification files for gaps, auto-generate issues for unverified areas, tighten AI code review guidance based on accepted/rejected feedback

**Five-step verification loop (Imprint Engineering):**
1. Implement a change (agent-driven or human-initiated)
2. Create a PR — blocked from ready until `verifications/{pr}.md` exists
3. AI code review tool automatically reviews the PR
4. Agent incorporates or explicitly dismisses feedback (using `/dismiss {reason}` syntax)
5. Daily maintenance: update feature maps from verification gaps, generate follow-up issues

**Explore vs. exploit tradeoff:** Centralizing the verification corpus raises the floor (everyone gets better PR review and consistent guidance) but can over-optimize for a team's current preferences. Treat misaligned guidance as "context poison" — eliminate duplicate guidance on any topic, then continue allowing some exploration for emerging best practices.

**Relationship to feedback sensors:** The verification file is a feedback sensor optimized for LLM consumption. When the harness cannot complete a step, the resulting gap entry is a structured prompt injection that feeds directly into the next harness improvement cycle.

## Open Questions

- How do we evaluate harness coverage and quality? (Analogous to code coverage and mutation testing for tests)
- How do we keep guides and sensors in sync as the harness grows, preventing contradictions?
- If sensors never fire, is that high quality or inadequate detection?
- How far can agents make sensible trade-offs when instructions and feedback signals conflict?
- What tooling can help configure, sync, and reason about feedforward and feedback controls as a unified system?
- Can automated harness search (e.g., Meta-Harness) be extended to optimize the feedforward/feedback control structure itself, not just retrieval and context management?

## See Also

- [Warp Factories](../SoftwareAIFactory/warp-factories.md): foreman-led work items, reviewed handoff, and execution/inference boundaries.
- [OpenAI's Agentic Software Factory](../SoftwareAIFactory/openai-software-factory.md): reported CI/review, supervised rollout, and production feedback.
- [Building Your Own Software Factory](../SoftwareAIFactory/building-your-own-software-factory.md): runnable environments, isolated agents, verification, and feedback loops.
- [Agent Harness](./agent-harness.md)
- [Loop Engineering](./loop-engineering.md) — the outer, scheduled/self-feeding loop built on top of a per-run harness: automations, worktrees, skills, connectors, sub-agents, and externalized state
- [Harness Optimization](./harness-optimization.md) — automated harness search with Meta-Harness; complements manual harness engineering
- [Harness Self-Evolution](./harness-self-evolution.md) — self-evolving harnesses; HUC vs. HBC distinction; update validation gates
- [Code as Agent Harness](./code-as-agent-harness.md) — research survey formalizing code as the executable, inspectable, stateful substrate of agent harnesses
- [LLM Harness Survey](./llm-harness-survey.md) — ETCLOVG taxonomy, nine technical challenges, harness completeness matrix
- [The 8 Levels of Agentic Engineering](../MaturityModels/agentic-engineering-levels.md) — harness engineering corresponds to Level 6 in the practitioner progression framework
- [Context Engineering Strategies](../ContextEngineering/strategies.md)
- [Context Engineering Challenges](../ContextEngineering/challenges.md)
- [Agent Testing & Evaluations](../ProductionBestPractices/testing-evaluations.md)
- [Production Best Practices: Deployment](../ProductionBestPractices/deployment.md)
- [Observability](../ProductionBestPractices/observability.md)
- [Agentic Design Patterns](../DesignPatterns/openai-patterns.md)
- [Factory Autonomy Maturity Model](../MaturityModels/factory-autonomy.md)

## References

- [Warp Factories overview](https://docs.warp.dev/factories/): canonical source for the related factory platform and operating model.
- [Inside OpenAI's agentic software factory](https://newsletter.pragmaticengineer.com/p/openai-software-factory): interview-based account; accessible sections only, not public-product documentation.
- [Building your own software factory](https://youtu.be/rnDm57Py54A?is=bkOS_zVfmSgXgxSz): Eric Zakariasson, Cursor; workshop and Q&A on delegated software delivery.
- [agents-best-practices — DenisSergeevitch (2025)](https://github.com/DenisSergeevitch/agents-best-practices) — provider-neutral skill; source for loop invariants, retry policy, parallelization rules, entropy management, and harness maturity levels
- [Agent Harness for Large Language Model Agents: A Survey — Meng et al., arXiv:2605.29682 (2026)](https://arxiv.org/pdf/2605.29682) — H=(E,T,C,S,L,V) formal model; Harness Completeness Matrix; eight future research directions; 110+ papers annotated; DOI: 10.20944/preprints202604.0428.v3
- [Agent Harness Engineering: A Survey — picrew et al., OpenReview / TMLR submission (2026)](https://openreview.net/forum?id=3hXEPbG0dh) — ETCLOVG seven-layer taxonomy; nine empirically-grounded technical challenges; completeness matrix for 23+ systems
- [Meta-Harness: End-to-End Optimization of Model Harnesses — Lee, Nair, Zhang, Lee, Khattab, Finn; arXiv:2603.28052 (March 2026)](https://arxiv.org/abs/2603.28052) — automated harness search via agentic proposer with filesystem access to execution traces; empirical evidence that harness optimization is model-independent
- [Harness Engineering for Coding Agent Users — Birgitta Böckeler, martinfowler.com (April 2, 2026)](https://martinfowler.com/articles/harness-engineering.html) — feedforward/feedback framework, regulation categories, harnessability, and cybernetics framing
- [12 Agentic Harness Patterns from Claude Code — Bilgin Ibryam, Generative Programmer (2026)](https://generativeprogrammer.com/p/12-agentic-harness-patterns-from) — 12 patterns in four categories derived from Claude Code source analysis; memory/context, workflow/orchestration, tools/permissions, automation
- [Adopting the Verification Pattern — Lethain (2026)](https://lethain.com/adopting-verification-pattern/) — PR-level verification files, five-step verification loop, explore-vs-exploit tradeoff, feedback tool complement
- [The Anatomy of an Agent Harness — Vivek Trivedy, LangChain (March 10, 2026)](https://www.langchain.com/blog/the-anatomy-of-an-agent-harness) — foundational definition of Agent = Model + Harness
- [Harness Engineering: Leveraging Codex in an Agent-First World — Ryan Lopopolo, OpenAI (February 11, 2026)](https://openai.com/index/harness-engineering) — real-world harness engineering at scale
- [Code as Agent Harness: Toward Executable, Verifiable, and Stateful Agent Systems — Ning et al., arXiv:2605.18747 (May 2026)](https://arxiv.org/abs/2605.18747) — research survey formalizing harness mechanisms (planning, memory, tool use, iterative debugging, feedback-driven control) and multi-agent scaling via shared code artifacts

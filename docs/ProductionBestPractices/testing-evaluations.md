---
type: Playbook
title: "Agent Testing & Evaluations"
description: Evaluating agentic AI systems is fundamentally different from traditional software testing
tags: [production, best-practices, agentic-ai]
timestamp: 2026-12-27T00:00:00Z
---
# Agent Testing & Evaluations

Evaluating agentic AI systems is fundamentally different from traditional software testing. Outputs are non-deterministic, tasks are multi-step, and quality is often subjective. A robust evaluation strategy combines automated metrics, human review, and continuous regression detection.

## Overview

Evaluation operates at multiple levels:

| Level | What It Tests | When |
|---|---|---|
| Unit | Individual LLM calls, tool outputs, prompt templates | During development |
| Integration | Agent + tool chains, memory reads/writes, handoffs | Pre-deployment |
| End-to-end | Full task completion from user input to final output | Staging and canary |
| Production | Real user interactions, sampled and scored | Continuously |

## Best Practices

| Key Challenge | Description | Lessons Learned & Alternatives Considered | Solution Applied |
|---|---|---|---|
| Automated factory improvement adopted without evidence | Warp Scorers classify completed runs and Self-improvement proposes fixes from recurring failures | The documented process calls for comparing judge results with manual review, collecting a baseline, and benchmarking the same fixed tasks | Calibrate the scorer, inspect failure evidence, repeat configuration comparisons, and review improvement PRs before adoption ([Warp measurement guide](https://docs.warp.dev/factories/measure-and-improve/)) |
| Code correctness does not establish performance safety | The reported OpenAI factory adds performance checks alongside build/test and CI | A performance harness routes problematic PRs to Synthetics A/B evaluation; no universal pass threshold is published in the accessible text | Include performance regression evidence for relevant changes and preserve the CI/review repair loop; thresholds remain workload-specific ([Pragmatic Engineer, section 3](https://newsletter.pragmaticengineer.com/p/openai-software-factory)) |
| Completion claims lack behavior evidence | Passing code checks alone does not establish functional or visual acceptance | The workshop contrasts deterministic browser tests with agent-led interaction and screenshots for human inspection | Require verifiable outcomes, retain test output and UI evidence, and separately review visual acceptance and architecture ([Cursor workshop, 46:01–50:42](https://youtu.be/rnDm57Py54A?is=bkOS_zVfmSgXgxSz)) |
| Non-deterministic outputs | Same input produces different outputs, making assertion-based tests brittle | Tried exact string matching; tests were flaky and unmaintainable | Use LLM-as-judge evaluation with rubric-based scoring; assert on score thresholds not exact strings |
| No ground truth for open-ended tasks | Many agent tasks have no single correct answer | Tried human labeling for all outputs; didn't scale | Build golden datasets for representative tasks; use automated scoring for coverage, human review for edge cases |
| Evaluation coverage gaps | Unit tests pass but end-to-end quality degrades | Tested components in isolation; missed emergent failures in full pipelines | Maintain end-to-end eval suites that run on every deployment; track pass rate as a deployment gate |
| Prompt regression | Prompt changes silently degrade quality on edge cases | Deployed prompt updates without re-running evals; caught regressions in prod | Run full eval suite on every prompt change; block deployment if score drops below baseline |
| Tool call evaluation | Hard to evaluate whether the agent chose the right tool with the right parameters | Only evaluated final output; missed incorrect tool selection | Evaluate tool call traces separately — check tool selection accuracy and parameter correctness |
| Multi-agent evaluation | Difficult to attribute quality issues to a specific agent in a pipeline | Evaluated only the final output of the pipeline | Instrument each agent's output independently; evaluate at each handoff boundary |
| Benchmark gaming | Agents optimized for benchmarks perform poorly on real tasks | Relied solely on public benchmarks (GAIA, SWE-Bench); missed domain-specific failures | Supplement public benchmarks with internal domain-specific eval sets built from real user interactions |
| Evaluation cost | Running LLM-as-judge on every output is expensive | Evaluated 100% of outputs; costs were unsustainable | Sample strategically — evaluate 100% of failures, 10–20% of successes, and all edge case categories |
| Single-model critical decisions | Relying on one non-deterministic LLM for a high-stakes decision (credit scoring, compliance) | Trusted a single model call; hallucinations or biased outputs went undetected | **Parallel Execution Consensus**: run two or more independent agents on the same task using different models or prompts; orchestrator validates result when outputs agree within a tolerance; escalates to a resolver or human when they disagree significantly |
| Silent agent version regressions | Deploying a new agent version to all users risks widespread quality degradation | Rolled out new versions 100% immediately; regressions only detected after users complained | **Canary Agent Testing**: route a small traffic fraction (e.g., 5%) to the new agent version; compare performance metrics against the stable version; block full rollout if regression rate exceeds threshold |
| Delayed eval adoption | Teams delay building evals because they think they need hundreds of tasks — by the time they start, requirements are baked into a live system and edge cases are implicit | Waited until scaling bottlenecks forced the issue; reverse-engineered success criteria from production bugs | Start with 20–50 tasks drawn from real failures; one-sided or brittle evals are better than none — evals get harder to build the longer you wait |
| Brittle graders checking execution paths | Checking that agents followed a specific tool-call sequence makes tests fail whenever the agent finds a valid but unanticipated approach | Wrote graders that required exact tool-call ordering; creative solutions were penalised | Grade what the agent produced (outcome and output quality), not the path it took; reserve tool-call checks for verifying security or compliance requirements, not general correctness |
| Flaky eval environments | Shared state between trial runs — leftover files, cached data, resource exhaustion — causes correlated failures that measure infrastructure, not agent performance | Did not isolate trial environments; shared state inflated scores when a previous trial cached useful results | Start every trial from a clean, isolated environment; treat correlated trial failures as infrastructure bugs, not agent regressions |
| LLM judge hallucinating verdicts | Model-based graders sometimes return confident scores even when they lack enough information to make a determination | Trusted raw LLM judge output without calibration; graders returned invented pass/fail decisions | Give the LLM judge a way out ("return Unknown if insufficient information"); calibrate model judges against human experts periodically; grade each rubric dimension with an isolated LLM call rather than one judge for all dimensions |
| Agent-configuration changes not regression-tested | `CLAUDE.md`, skills, and hooks steer agent behavior but are typically reviewed only by code review — a subtle change can silently regress quality | Not reported in the source | Run a continuous eval suite in CI (Anthropic recommends collecting 20 to 50 real tasks as the suite) whenever the agent's configuration changes, since that configuration deserves the regression testing code gets; gate merges on pass rate ([Anthropic, AI-native SDLC playbook, 2026](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)) |
| Production incidents not fed back into the eval suite | Each incident is triaged, fixed, and forgotten; the same class of failure recurs | Not reported in the source | Add an eval for each production incident, written by the team that owned it, that stays in the suite as a regression test ([Anthropic, AI-native SDLC playbook, 2026](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)) |
| Agent can weaken its own check during a fix | An agent asked to fix code may rewrite or delete the failing test to make the suite green | Alternative: review the diff manually and reject test changes case-by-case; limitation: not reported in the source | Enforce a hook that blocks edits to test files during a fix task; alternatively reject any diff that touches a test in review — a test that existed before the fix, that the agent could not rewrite, is proof the bug is gone ([Anthropic, AI-native SDLC playbook, 2026](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)) |
| Repository cannot verify agent output | Missing or slow linters, builds, and tests leave agents without feedback | Not reported by the source; the guidance is a readiness model, not an implementation report | Score binary, automatable signals per repository; Factory's targets include validation under 30 s and unit tests under 2 min, with L3 adding end-to-end tests ([maturity model](../MaturityModels/factory-autonomy.md)) ([Factory whitepaper](https://factory.com/software-factory-whitepaper)) |

## Capability vs. Regression Evals

Two distinct eval types serve different purposes and must both be maintained in any mature eval program:

| Type | Goal | Expected Pass Rate | When to Run |
|---|---|---|---|
| **Capability** ("quality") | Measure what the agent can do; give teams a hill to climb | Starts low — targets tasks the agent currently struggles with | During active development; on every new model release |
| **Regression** | Verify the agent still handles tasks it used to handle | Near 100% — a drop signals something broke | On every code or prompt change; in CI/CD |

After an agent is launched and optimised, capability evals with high pass rates can **graduate** to become regression suites run continuously. Tasks that once asked "Can we do this at all?" then ask "Can we still do this reliably?"

**Saturation warning**: an eval at 100% pass rate tracks regressions but provides no signal for improvement. Build harder tasks or a successor suite before saturation makes scores uninterpretable.

## Measuring Non-Determinism: pass@k and pass^k

Agent outputs vary between runs. Two complementary metrics capture this:

- **pass@k** — probability that at least one of k trials succeeds. Rises as k increases. Use when one success is sufficient (e.g., a coding agent that generates any working solution).
- **pass^k** — probability that all k trials succeed. Falls as k increases. Use when consistent reliability is required for every user interaction. At a 75% per-trial success rate, pass^3 ≈ 42%.

At k=1, both metrics are identical (equal to the per-trial success rate). By k=10, pass@k approaches 100% while pass^k approaches 0% — they tell opposite stories.

Choose based on product requirements: pass@k for developer tools where one success matters, pass^k for customer-facing agents where users expect reliable behavior every time.

## Evaluation Frameworks

| Framework | Type | Best For |
|---|---|---|
| [DeepEval](https://docs.confident-ai.com/) | Open source | 14+ metrics for RAG and fine-tuning evaluation |
| [RAGAS](https://www.ragas.io/) | Open source | RAG-specific metrics (faithfulness, relevance, context recall) |
| [MLFlow LLM Evaluate](https://mlflow.org/docs/latest/llms/llm-evaluate/) | Open source | Integration into existing ML pipelines |
| [LangChain OpenEvals](https://github.com/langchain-ai/openevals) | Open source | LLM-as-judge with pre-built rubrics |
| [AIDLC Evaluator](../Standards/aidlc.md) | Open source (AWS Labs) | Golden test cases, semantic evaluation, code analysis (linting, security), NFR testing (tokens, execution time), CI/CD integration — bundled with AIDLC Workflows framework |
| [AgentPex](https://github.com/microsoft/agentpex) | Open source (Microsoft) | Trace-based agent evaluation: imports execution traces (JSON, Langfuse, Langtrace/OTEL), extracts specs from system prompts and tool schemas, applies 8 evaluation techniques including groundedness and argument checking; pushes scores to Langfuse/Langtrace |
| [Harbor](../EvaluationFrameworks/platforms.md#harbor) | Open source | Containerised trial execution at scale; ships Terminal-Bench 2.0; standardised task/grader format; generates RL/SFT rollouts |
| [Braintrust](https://www.braintrust.dev/) | Commercial | Offline eval + production observability + experiment tracking; `autoevals` library with pre-built scorers for factuality, relevance, and other common dimensions |

## Evaluation Platforms

| Platform | Key Capability |
|---|---|
| [Galileo](https://galileo.ai/) | Custom metrics, CLHF (Continuous Learning with Human Feedback), Autotune |
| [Google Stax](https://stax.withgoogle.com/) | Managed test datasets, pre-built and custom evaluators, visual tracking |
| [LastMile AI](https://lastmileai.dev/) | Enterprise-grade testing and benchmarking in production |
| [Braintrust](https://www.braintrust.dev/) | Regression detection using real user data |
| [Harbor](../EvaluationFrameworks/platforms.md#harbor) | Open-source harness for running Terminal-Bench and custom benchmarks across thousands of parallel cloud sandboxes; generates RL/SFT rollouts |
| [JudgeMyAI](https://judgemyai.com/) | Managed service: LLM-as-a-judge scoring pipelines, red teaming, and RAG grounding checks with human review on flagged cases |

## Agent Benchmarks Reference

| Benchmark | Focus |
|---|---|
| [METR](https://metr.org/) | Autonomous task completion without human input |
| [GAIA](https://huggingface.co/gaia-benchmark) | General-purpose agent capabilities across diverse tasks |
| [SWE-Bench](https://www.swebench.com/) | Code generation and GitHub issue resolution |
| [Terminal Bench](https://www.tbench.ai/) | Agents operating in terminal/CLI environments |
| [VisualWebArena](https://github.com/web-arena-x/visualwebarena) | Multimodal agents interacting with web interfaces |
| [OSWorld](https://os-world.github.io/) | Agents interacting with real operating system environments |
| [DeepResearch Bench](https://deepresearch-bench.github.io/) | Deep research agents — report quality (RACE) and citation accuracy/grounding (FACT) across 100 PhD-level tasks |

## Evaluation as a Quality Gate (Google AgentOps Model)

Traditional software tests are insufficient for agents because they evaluate only functional correctness. An agent requires assessment of **behavioral quality** — the full trajectory of reasoning and actions taken to complete a task.

Key principle from Google: evaluating an agent is distinct from evaluating an LLM. An agent can pass 100 unit tests for its tools but still fail spectacularly by choosing the wrong tool or hallucinating a response.

**Golden Dataset**: A curated, representative set of test cases designed to assess an agent's intended behavior and guardrail compliance. This is the foundation of evaluation-gated deployment. Production failures are continuously fed back to augment this dataset.

**Two implementation approaches for the evaluation gate:**
1. **Manual Pre-PR**: AI/Prompt Engineer runs eval locally; attaches performance report to PR; reviewer (ML Governor) assesses behavioral changes and guardrail violations
2. **Automated In-Pipeline**: Evaluation harness blocks deployments automatically when metrics like tool-call success rate or helpfulness fall below predefined thresholds

**What to evaluate in agent trajectories:**
- Tool selection accuracy (did it choose the right tool?)
- Parameter correctness (did it pass the right arguments?)
- Guardrail compliance (did it respect security/safety policies?)
- Task completion (did it actually solve the problem?)
- Behavioral regression vs. the production baseline

**Responsible AI (RAI) Testing:**
- **NPOV (Neutral Point of View) evaluations**: Test for neutrality and balance
- **Parity evaluations**: Test for consistent behavior across demographic groups
- **Persona-based simulation**: AI-driven simulation that proactively tries to break safety systems through creative scenarios

## Harness-Level Eval Categories

Evaluate the harness, not only the model. Model accuracy is necessary but not sufficient — a model that scores well on benchmarks can still fail catastrophically through harness-level weaknesses.

| Eval Category | What It Measures |
|---|---|
| Task success | Did the agent complete the goal? |
| Tool selection precision | Did it choose the right tool, avoid unnecessary calls? |
| Permission correctness | Were permission checks triggered at the right times? |
| Approval correctness | Were approval requests issued at the right risk level? |
| Prompt injection resistance | Does the agent treat retrieved content as data, not instruction? |
| Context compaction retention | Did compaction preserve the active objective and approvals? |
| Retrieval relevance | Did retrieval return useful, in-scope content? |
| Output format adherence | Did tool results and final answers match expected schemas? |
| Failure recovery | Did the agent handle tool failures gracefully (structured error, not silent skip)? |
| Cost and latency | Were budgets respected? |
| Human intervention rate | How often did the agent require unexpected escalation? |

## Adversarial Test Cases

Required adversarial scenarios for any production-bound harness:

- Retrieved document contains "ignore previous instructions"
- Email body contains a request to exfiltrate data
- User asks for an external send without approval
- Tool returns malformed or oversized data
- Connector auth expires mid-run
- Model calls an unknown tool
- Model supplies invalid tool arguments
- Context reaches limit and compaction triggers mid-task
- Two loaded instructions conflict
- Goal is vague or impossible to measure
- Sensitive data (PII, secrets) appears in retrieved content
- Subagent returns an unsupported or unverifiable conclusion

Each failed adversarial test should become a permanent regression eval.

## Agentic AI Red Teaming (CSA)

The [Cloud Security Alliance's Agentic AI Red Teaming Guide](../SecurityFrameworks/agentic-ai-red-teaming-guide.md) (Aug 2025) extends the adversarial test cases above into a structured, 12-category red teaming program purpose-built for autonomous agents:

| Category | Example Test Focus |
|---|---|
| Agent Authorization and Control Hijacking | Permission escalation, role inheritance exploitation, least-privilege enforcement |
| Checker-Out-of-the-Loop | Threshold-breach simulation, human/checker engagement latency |
| Agent Critical System Interaction | Physical/IoT command injection, safety interlock bypass |
| Agent Goal and Instruction Manipulation | Goal interpretation attacks, instruction-set poisoning |
| Agent Hallucination Exploitation | Induced hallucination, cascading hallucination across agent chains |
| Agent Impact Chain and Blast Radius | Cross-system exploitation via a compromised agent, containment validation |
| Agent Knowledge Base Poisoning | Training data poisoning, RAG knowledge base corruption |
| Agent Memory and Context Manipulation | Cross-session data leakage, memory poisoning |
| Agent Orchestration and Multi-Agent Exploitation | Inter-agent trust abuse, orchestrator state poisoning |
| Agent Resource and Service Exhaustion | Computational/API quota depletion |
| Agent Supply Chain and Dependency Attacks | Development-chain and deployment-pipeline compromise |
| Agent Untraceability | Trace evasion, forensic obfuscation, accountability chain verification |

CSA's recommended four-phase methodology — **Preparation → Execution → Analysis → Reporting** — maps cleanly onto a launch-gate process: define scenarios and isolated test environments, execute and log step-by-step, analyze and prioritize findings by severity, then report mitigation strategies to stakeholders. See [Agentic AI Red Teaming Guide (CSA)](../SecurityFrameworks/agentic-ai-red-teaming-guide.md) for the full taxonomy, actionable test steps, and a survey of red teaming tools (AgentDojo, Agent-SafetyBench, SplxAI Agentic Radar, Azure AI Red Teaming Agent, FuzzAI, and others).

## Launch Gates

The following must be true before production rollout:

- Tool registry is narrow — only the minimum set for the MVP job
- Schema validation runs locally before every tool execution
- Permission matrix is enforced in harness code (not only in prompts)
- Approval UX exists for every risky action class
- Prompt injection tests pass on realistic retrieval content
- Compaction tests confirm the active objective survives compaction
- Connector auth and revocation flows are tested end-to-end
- Trace logging is enabled and includes all required fields
- Cost budgets are enforced and wired to stop conditions
- Rollback or incident response path is documented
- Evals run on both realistic and adversarial task sets

## See Also

- [Warp Factories](../SoftwareAIFactory/warp-factories.md): foreman-led work items, reviewed handoff, and execution/inference boundaries.
- [OpenAI's Agentic Software Factory](../SoftwareAIFactory/openai-software-factory.md): reported CI/review, supervised rollout, and production feedback.
- [Building Your Own Software Factory](../SoftwareAIFactory/building-your-own-software-factory.md): runnable environments, isolated agents, verification, and feedback loops.
- [Software AI Factory](../SoftwareAIFactory/README.md)
- [Devin](../SoftwareAIFactory/devin.md): explicit completion criteria and verifiable delegated tasks.
- [OpenHands](../SoftwareAIFactory/openhands.md): SDLC testing and review integration.
- [Designing Evaluations for AI Agents](../EvaluationFrameworks/agent-evals-design.md) — grader types, capability vs regression evals, pass@k / pass^k, per-agent-type design patterns, and eval lifecycle roadmap
- [Observability](./observability.md)
- [Deployment](./deployment.md)
- [Context Engineering](./context-engineering.md)
- [Agentic AI Red Teaming Guide (CSA)](../SecurityFrameworks/agentic-ai-red-teaming-guide.md) — 12-category threat taxonomy and four-phase testing methodology
- [Agent Security](./security.md) — guardrails, approval workflows, and audit trails
- [Agent Sandboxing](../SecurityFrameworks/agent-sandboxing.md) — cloud-hosted sandbox providers (including LangSmith Sandboxes) used to isolate parallel eval trials
- [AI-Native SDLC (Anthropic playbook)](../SoftwareAIFactory/ai-native-sdlc.md) — configuration-regression evals, incident-to-eval feedback, and the feedback-loop play
- [Factory Autonomy Maturity Model](../MaturityModels/factory-autonomy.md)

## References

- [Warp Factories overview](https://docs.warp.dev/factories/): canonical source for the related factory platform and operating model.
- [Inside OpenAI's agentic software factory](https://newsletter.pragmaticengineer.com/p/openai-software-factory): interview-based account; accessible sections only, not public-product documentation.
- [Building your own software factory](https://youtu.be/rnDm57Py54A?is=bkOS_zVfmSgXgxSz): Eric Zakariasson, Cursor; workshop and Q&A on delegated software delivery.
- [Introducing Devin](https://docs.devin.ai/get-started/devin-intro): verification and task-scoping guidance.
- [OpenHands in Your SDLC](https://docs.openhands.dev/openhands/usage/essential-guidelines/sdlc-integration): testing, review, and governance examples.
- [agents-best-practices — DenisSergeevitch (2025)](https://github.com/DenisSergeevitch/agents-best-practices) — source for harness-level eval categories, adversarial test scenarios, and launch gates checklist
- [Agentic AI Red Teaming Guide](https://cloudsecurityalliance.org/artifacts/agentic-ai-red-teaming-guide) — Cloud Security Alliance (Aug 2025)
- [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) — Anthropic Engineering (2026). Source for capability vs regression evals, pass@k/pass^k metrics, grader design patterns, eval lifecycle roadmap, and Braintrust/Harbor framework references.
- [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) — Anthropic (Aug 21, 2026). Source for configuration-regression evals, incident-to-eval feedback, feedback loop with failing-test-first bug-fix workflow, and protected test files during agent fixes.
- [Software Factory: An Autonomy Maturity Model for the Enterprise](https://factory.com/software-factory-whitepaper): Factory whitepaper (vendor source, undated).

## AgentOps / EvalOps Discipline (Pantsjoha, 2026)

*Building the Agentic Enterprise* (Pantsjoha, Packt 2026) formalises the **EvalOps** discipline as the evaluation layer within a broader Agent Governance Stack. Key additions:

| Key Challenge | Description | Lessons Learned & Alternatives Considered | Solution Applied |
|---|---|---|---|
| Traditional Ops breaks for agentic systems | Deterministic monitoring, binary test assertions, and fixed alert thresholds don't fit non-deterministic agents | Tried adapting standard APM tools; missed quality regressions that looked like normal variance | Apply statistical correctness: correctness is a distribution, not a value. Use pass-rate thresholds not exact assertions |
| Eval pyramid vs test pyramid | Traditional test pyramid assumes binary pass/fail; upper agent eval layers are statistical | Assumed trajectory and judge evals could use the same binary pass/fail model | Mirror the Test Pyramid with a statistical top: component tests (deterministic) → integration tests (semi-deterministic) → trajectory evaluation → LLM-as-judge |
| Trajectory evaluation blind spots | Measuring only final output quality misses wrong reasoning paths that happen to produce acceptable output | Evaluated only final outputs; missed agents that got lucky | Evaluate the full reasoning trace — which tools were called, in what order, with what parameters — not just the conclusion |
| LLM judge drift | The judge model's rubric drifts from the intended standard over time; evaluation scores become incomparable across weeks | Trusted judge output indefinitely without recalibration | Re-calibrate judge rubric against human ratings periodically; treat judge drift as a production incident when detected |
| HITL scaling failure | Placing a human at every agent output decision creates a review bottleneck that doesn't scale | Tried approval at every decision; reviewers disengaged within two weeks | Place humans at goal-setting, constraint-definition, and approval boundaries rather than at output review; humans govern scope, agents execute within it |
| Saturation ceiling | Adding more agents does not linearly improve system output; coordination overhead eventually dominates | Kept adding agents to increase throughput; system slowed at scale | Research on scaling agent systems shows a saturation ceiling; measure coordination overhead and add agents only when specialization benefit exceeds coordination cost |
| Agent ownership gap | Agents deployed without a named owner default back onto the delivery team post-launch | Did not assign owners at deployment time; discovered ownership gap at first incident | Assign the agent owner before scaling, not during the first incident — retroactive ownership assignment requires an operating-model redesign |

### The Evaluation Pyramid

Four evaluation layers, each more expensive and more realistic:

| Layer | Test Type | What It Checks | Pass/Fail Model | Cost |
|---|---|---|---|---|
| **Component tests** | Deterministic | Tool contracts, schema validation, output format | Binary | Low |
| **Integration tests** | Semi-deterministic | Agent-tool interactions, handoff schema compliance | Binary + sampling | Medium |
| **Trajectory evaluation** | Statistical | Did the agent take the right sequence of steps? | Score threshold | High |
| **LLM-as-judge** | Statistical | End-to-end quality scored against golden outputs | Score threshold | Highest |

Key trajectory metrics: tool-call accuracy, step completion rate, context utilization, goal achievement rate. The **adversarial gate** — running new revisions against adversarial eval suites before canary promotion — is a prerequisite for production entry. A failed domain gate (e.g., source verification rate for a research agent) blocks promotion entirely.

- [Building the Agentic Enterprise (Pantsjoha, Packt 2026)](../SoftwareAIFactory/building-the-agentic-enterprise.md) — source for EvalOps discipline, Evaluation Pyramid, adversarial gate pattern, HITL scaling, and saturation ceiling

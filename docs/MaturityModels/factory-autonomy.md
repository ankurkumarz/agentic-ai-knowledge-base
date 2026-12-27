---
type: Reference
title: Factory Autonomy Maturity Model
description: "Factory's Autonomy Maturity Model (AMM) measures how ready repositories and engineering processes are for autonomous software delivery, using eight technical pillars scored across five levels."
tags: [maturity, software-ai-factory, factory-ai, agentic-ai]
timestamp: 2026-12-27T00:00:00Z
---

# Factory Autonomy Maturity Model

## Overview

Factory's Autonomy Maturity Model (AMM) measures how ready repositories and engineering processes are for autonomous software delivery, using eight technical pillars scored across five levels. It is described in the vendor whitepaper [*Software Factory: An Autonomy Maturity Model for the Enterprise*](https://factory.com/software-factory-whitepaper), written for C-suite and engineering leadership. The copy ingested here carries no publication date.

The whitepaper defines a **software factory** as an autonomous system in which work flows from a signal or goal (ticket, bug report, alert, KPI) through execution, review, deployment, and back to completion tracking, while humans set intent and make judgment calls:

`Signal → Triage → Execute → Review → Deploy → Measure → (loop)`

Factory argues that autonomy limited to code writing has little effect (a 10× improvement in that step yields roughly 10% overall) and that returns compound only when planning, review, testing, security, deployment, and operations are also covered. The whitepaper does not show the data behind this estimate. It also states the model's limit as "precision, not prevention": a factory executes intent faithfully but does not correct poor architecture or product decisions.

## Model Structure

| Component | Content |
|---|---|
| Dimension 1: technical foundation | Eight Pillars that provide fast feedback, clear instructions, reproducible environments, and observable behavior |
| Dimension 2: autonomous processes | Engineering workflows that run on that foundation |
| Scale | Five maturity levels, from manual execution to a self-sustaining factory |
| Improvement method | DMASI (Define, Measure, Analyze, Scale, Integrate) plus a standardized deployment motion |

## The Eight Pillars

| Pillar | Purpose | Key signals |
|---|---|---|
| 1. Style & Validation | Catch errors instantly | Linter enforced, type checker active, standard formatter, pre-commit hooks, validation under 30 seconds |
| 2. Build System | Let agents verify changes before committing | Documented and discoverable build, pinned dependencies, succeeds on fresh checkout, clear errors |
| 3. Testing | Tight feedback loops | Core coverage, no external dependencies locally, unit tests under 2 minutes, clear diagnostics, flaky tests fixed |
| 4. Documentation & Instructions | Capture tribal knowledge (e.g., [AGENTS.md](../Standards/agents-md.md)) | Discoverable setup/build/test/deploy commands, troubleshooting and architecture docs, updated with code |
| 5. Dev Environment & Remote Execution | Reproducible, sandboxed, persistent environments | Cold start under 10 minutes, sessions survive disconnect, sandbox-by-default isolation |
| 6. Code Quality | Help agents reason within context windows | Files under 500 lines, functions under 50, complexity under 15, clear boundaries, consistent naming |
| 7. Debugging & Observability | Runtime visibility | Structured logging, distributed tracing, instrumented metrics, actionable error messages |
| 8. Security & Governance | Guardrails that let agents move fast | Branch protection, secret scanning, CODEOWNERS, dependency scanning, STRIDE threat modeling, sandbox enforcement, sovereign deployment control |

**Sovereign deployment** is treated as part of governance: the organization chooses a point between managed SaaS, regional, self-hosted data plane, and air-gapped or on-premise deployment without handing over source code.

## Autonomous Processes

| Process | Description | Representative target |
|---|---|---|
| Human-agent collaboration and orchestration | Deepens from single-task execution to intra-task parallelism, inter-task parallelism (tickets picked up from Linear/Jira), then automatic decomposition into a DAG; multi-day execution is the frontier | — |
| Triage (signal-to-action) | Turns Slack, GitHub, Linear, and support signals into deduplicated, routed work items | Time-to-triage under 24 hours |
| Long-running goal agents | Own a surface or hold a KPI; triage, build, monitor, and notify continuously, escalating only judgment calls | — |
| Code review | Automated feedback so humans focus on architecture and business logic | Review comments within 1 minute |
| Incident response | Detects anomalies, correlates errors, remediates or prepares context | Mean time to detection under 2 minutes |
| Documentation | Generated within the same change as the code | Freshness above 90% |
| Security scanning | Continuous, on every commit | Zero secrets committed |
| Deployment | Progressive, staged rollouts with automatic rollback | — |
| QA | Change-aware validation that drives the product like a user | — |
| Model routing | Per-task model selection with multi-provider fallback | Best quality/cost trade-off per task |
| Outcome measurement | Business results rather than activity | Cycle time, autonomy ratio, MTTR, cost per change |

The whitepaper argues these processes are most effective on a shared foundation: review findings inform security analysis, and documentation reflects what shipped.

## The Five Maturity Levels

| Level | Points threshold | Characteristics |
|---|---|---|
| **L1 Functional** | 5 | Code runs but needs manual setup and lacks automated validation. Signals: README, linter, type checker, formatter, unit tests exist |
| **L2 Documented** | 19 | Workflows written down, some automation. Signals: AGENTS.md, reproducible dev environment, pre-commit hooks, documented build, branch protection, structured logging, CODEOWNERS |
| **L3 Standardized** | 36 | **Minimum production-grade bar.** Processes enforced by automation. Signals: end-to-end tests, current documentation, active security scanning, distributed tracing, metrics |
| **L4 Optimized** | 60 | Sub-minute feedback, comprehensive observability, tickets auto-picked for parallel execution, automated review/QA/triage, remote execution as standard |
| **L5 Software Factory** | 100 | Self-improving orchestration: DAG decomposition, reliable multi-day missions, goal-agent squads; people manage portfolios and set intent. Few organizations reach it |

The whitepaper says even the most advanced organizations are only a small fraction of the way to fully autonomous signal-to-deploy, and treats this as a multi-year, phased journey under human governance.

## Measurement and Scoring

- Repositories accumulate points from completed **signals**. A signal is worth 1 (L1), 2 (L2), 4 (L3), 8 (L4), or 16 (L5) points.
- Signals are binary (present or absent), automatable, actionable, relevant to autonomous execution, and measurable in under five minutes per repository.
- The headline metric is **Organizational Readiness = repositories at L3+ ÷ active repositories × 100**, preferred over an average score because the goal is to raise the floor.
- Readiness is a leading indicator. Pair it with lagging outcomes: cycle time, autonomy ratio (work completed with minimal human intervention), code shelf life, incident MTTR, and cost per change.

!!! note "Open scoring question"
    The whitepaper says every pillar must clear L3, but also defines levels by point totals. A total alone does not guarantee a per-pillar floor, and the paper does not say whether levels are additionally gated per pillar. This is an observation by this wiki, not a claim from the source.

## Improvement Method and Rollout

### DMASI

| Phase | Objective |
|---|---|
| Define | Choose the repositories, teams, or systems to measure and the target maturity; start with high-value, actively developed repositories |
| Measure | Automate non-disruptive measurement of the pillars and baseline the scope |
| Analyze | Find the largest and most common gaps and the highest-value fixes |
| Scale | Apply templates, automated remediation, and agents so new repositories start at L3 |
| Integrate | Embed measurement into standard workflows |

### Phased rollout

| Phase | Levels | Activities |
|---|---|---|
| 1. Establish | L1 → L3 | Baseline every repository; fix build, test, and environment; stand up code review and QA |
| 2. Expand | L3 → L4 | Roll out Missions and Automations; add security review and Droid Shield; wire observability end to end |
| 3. Compound | L4 → L5 | Close the signal-to-deploy loop; self-improving pipelines; portfolio-level governance |

The deployment motion maps a customer's user journeys to a fixed capability checklist that both sides sign, proves one team end to end, then replicates across teams under a dedicated owner.

## Vendor-Reported Outcomes

These figures come from Factory's whitepaper ("measured across enterprise deployments"). It gives no sample size, baseline, time period, or method, so treat them as marketing claims until reproduced.

| Metric | Reported value |
|---|---|
| Feature delivery | 7× faster |
| Migration time | −96.1% |
| On-call resolution time | −95.8% |
| Autonomy ratio | 72% with no human touch |

The whitepaper also splits merged work into about 72% autonomous execution, 23% guardrailed (command classification, deny-lists, secret scanning, sandboxed runs), and 5% human judgment.

## Capability to Product Mapping

The whitepaper maps each capability to a Factory product; see [Factory AI](../SoftwareAIFactory/factory-ai.md#capability-map-from-the-autonomy-maturity-model). The pillars and levels can be used as an assessment checklist independently of those products.

## Getting Started

1. Baseline the pillars across active repositories and compute organizational readiness.
2. Prioritize high-value repositories and the most common pillar gaps.
3. Remediate at scale with templates, defaults, and agents.
4. Prove one team end to end, then replicate.
5. Integrate measurement into standard workflows.

The stated objective is not L5 everywhere but a predictable L3+ floor, with autonomy compounding from there.

## See Also

- [Factory AI](../SoftwareAIFactory/factory-ai.md)
- [Software AI Factory](../SoftwareAIFactory/README.md)
- [Maturity Models Overview](README.md)
- [The 8 Levels of Agentic Engineering](agentic-engineering-levels.md): a practitioner-level progression; this model instead scores repositories and processes
- [Harness Engineering](../AgentHarness/harness-engineering.md)
- [Testing and Evaluations](../ProductionBestPractices/testing-evaluations.md)
- [Production Deployment](../ProductionBestPractices/deployment.md)
- [Agent Security](../ProductionBestPractices/security.md)
- [Observability](../ProductionBestPractices/observability.md)
- [Cost Management](../ProductionBestPractices/cost-management.md)

## References

- [Software Factory: An Autonomy Maturity Model for the Enterprise](https://factory.com/software-factory-whitepaper): Factory whitepaper (undated; ingested from a 16-page PDF copy).

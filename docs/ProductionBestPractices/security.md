---
type: Playbook
title: Agent Security
description: "Agentic AI systems introduce security risks that don't exist in traditional software"
tags: [production, best-practices, agentic-ai]
timestamp: 2026-12-27T00:00:00Z
---
# Agent Security

Agentic AI systems introduce security risks that don't exist in traditional software. Agents can take real-world actions, access sensitive data, and be manipulated through their inputs. Security must be designed in from the start, not bolted on.

## Overview

![Google AI agent security risks and principles](../assets/images/security-google-agent-risks-principles.png)

The two primary risk categories for agentic systems:

- **Rogue actions**: Agents taking unauthorized, harmful, or unintended actions in external systems
- **Sensitive data disclosure**: Agents inadvertently exposing confidential information through outputs or tool calls

Google's three-layer defense model addresses both:

1. **Policy Definition** — System instructions define the agent's constitution: what it can and cannot do
2. **Guardrails & Filtering** — Input classifiers block malicious prompts; output filters catch PII and policy violations; HITL escalation for high-risk actions
3. **Monitoring & Response** — Continuous behavioral monitoring with automated anomaly response

## Best Practices

| Key Challenge | Description | Lessons Learned & Alternatives Considered | Solution Applied |
|---|---|---|---|
| Editable workflow policy confused with authorization | Warp's spec/question checkpoints are foreman instructions and review verdicts are advisory | Factory roles do not control specification or PR approval; repository permissions and branch protection govern merges | Enforce required review outside the agent's instructions; separately scope inference credentials, execution secrets, harness authentication, and repository identity ([Warp lifecycle](https://docs.warp.dev/factories/how-factories-work/); [infrastructure](https://docs.warp.dev/factories/infrastructure-and-security/)) |
| PR approval conflated with permission to deploy or mitigate | OpenAI reporting permits low-risk auto-approval in opted-in areas but separately describes human production approval and engineer-directed Sevbot mitigation | Autonomous incident mitigation is a stated goal, not the reported current default | Model PR acceptance, production release, and incident-action authorization as distinct decisions; do not infer one grant from another ([Pragmatic Engineer, section 3](https://newsletter.pragmaticengineer.com/p/openai-software-factory)) |
| Approval policy assumed identical across software-factory sources | Cursor describes delegated approval of some low-risk PRs; Anthropic's model retains human code-owner approval | These are different source-specific governance choices, not interchangeable defaults | Choose policy explicitly; retain human judgment for critical security, authentication, payment, and database decisions rather than inferring broad auto-merge permission ([Cursor workshop, 27:38–31:53](https://youtu.be/rnDm57Py54A?is=bkOS_zVfmSgXgxSz); [Anthropic playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)) |
| Prompt injection | Malicious content in retrieved documents or user inputs hijacks agent behavior | Trusted all inputs equally; agents executed injected instructions | Treat user input and retrieved content as untrusted; use input classifiers (e.g., Perspective API) before passing to agent |
| Overprivileged agents | Agents granted broad tool access use capabilities beyond their intended scope | Gave agents all tools for flexibility; scope creep led to unintended actions | Apply principle of least privilege — grant only the tools and permissions required for the specific task; in multi-agent systems, use AWS STS to generate time-limited, scoped credentials per task |
| Prompt injection propagation in multi-agent systems | Malicious content processed by one agent is forwarded to the next, compounding the attack | Trusted content that had already passed through one agent; downstream agents executed injected instructions | Treat all externally-originated content as untrusted regardless of how many agents have processed it; apply Amazon Bedrock Guardrails at every agent boundary, not just the entry point |
| Credential exposure in agent payloads | Raw credentials passed in task objects between agents get logged or leaked | Included API keys in handoff payloads for convenience; appeared in traces and DynamoDB records | Never pass raw credentials in task objects; use IAM role-based delegation; AWS IAM Roles Anywhere for non-AWS workloads |
| Unauthorized agent discovery | Agents in an A2A network can be discovered and invoked by unauthorized callers | Relied on obscurity for agent endpoints; no authentication on agent card endpoints | Implement agent card registry with authentication requirements; apply Amazon Bedrock Guardrails at every A2A boundary |
| Sensitive data in tool outputs | Tool responses containing PII or secrets get included in agent context and logs | Logged all tool outputs for debugging; exposed sensitive data in observability store | Implement output filtering on tool responses; mask PII before writing to traces or memory |
| Uncontrolled autonomous actions | Agents take irreversible real-world actions (send email, delete records) without confirmation | Allowed full autonomy for efficiency; caused accidental data loss and unwanted communications | Require human-in-the-loop confirmation for irreversible or high-impact actions; implement action dry-run mode |
| Tool risk not rated | All agent tools treated equally regardless of reversibility, access level, or financial impact | High-risk write tools called without extra scrutiny; caused unintended transactions | Assign each tool a risk rating (low/medium/high) based on read-only vs. write access, reversibility, account permissions, and financial impact; trigger guardrail checks or HITL before high-risk tool calls (OpenAI Agents SDK tool safeguards pattern) |
| Lack of audit trail | No record of what actions an agent took and why | Relied on application logs; couldn't reconstruct agent decision paths for compliance | Log every tool call with inputs, outputs, agent reasoning, and user context; maintain immutable audit trail |
| Model poisoning via RAG | Adversarial documents in the knowledge base manipulate agent behavior | Ingested all documents without validation; poisoned knowledge base affected all users | Validate and sanitize documents before ingestion; implement content moderation on knowledge base updates |
| Credential exposure | API keys and secrets passed through agent context get logged or leaked | Stored credentials in system prompts for convenience; appeared in traces | Use secrets management (AWS Secrets Manager, Vault); inject credentials at runtime via secure environment, never in prompts |
| Cross-tenant data leakage | In multi-tenant deployments, one user's context bleeds into another's | Shared memory and tool caches across users; namespace collisions occurred | Enforce strict tenant isolation in all memory stores, caches, and tool configurations; audit access patterns regularly |
| Compromised agent in a multi-agent mesh | A compromised agent sends malicious payloads to peers, spreading the attack laterally | Trusted all inter-agent messages as internal; one compromised node propagated injected content to others | **Agent Mesh Defense** pattern: route all inter-agent communication through a firewall agent that validates message schemas and enforces policy before forwarding; treat every agent boundary as a trust boundary |
| Adversarial instruction injection | Malicious inputs in retrieved content redirect an agent to ignore its own constraints — a silent override | No self-monitoring; agent executed injected instructions silently alongside legitimate ones | **Agent Self-Defense** pattern: maintain an internal anomaly-detection layer that flags instruction patterns attempting to override system constraints; agent refuses and alerts rather than executing |
| Uncontrolled code execution side effects | An agent executing code or calling external APIs causes unintended side effects on shared infrastructure | Ran agent tasks in shared process with full I/O access; one runaway agent corrupted shared state | **Execution Envelope Isolation (Sandboxing)**: isolate agent code execution in a container or VM with enforced resource limits and restricted I/O; use ephemeral execution contexts destroyed after task completion |
| No deterministic policy enforcement | Prompt-based safety instructions can be bypassed; cannot guarantee 0% violation rate | Relied on system prompt rules; adversarial inputs circumvented them | Use a middleware policy engine (e.g., Microsoft AGT) that evaluates YAML/OPA/Cedar rules before execution; fail-closed design ensures errors result in denial rather than pass-through |
| Privilege escalation through agent delegation | A lower-trust delegated agent inherits excessive permissions from its orchestrator | Forwarded full credentials to sub-agents for convenience; compromised sub-agent gained orchestrator-level access | Apply trust ceiling propagation: delegated agents cannot exceed parent trust level; use scoped, time-limited credentials per task |
| MCP tool tampering | Tool descriptions in Model Context Protocol integrations are modified to inject hidden instructions | Trusted MCP tool metadata without verification; agent executed poisoned tool logic | Deploy an MCP Security Gateway layer that monitors for description drift, typosquatting, and hidden instruction patterns on every tool invocation |
| MCP server over-privilege | MCP servers run as host OS processes with invoking user's permissions; a compromised server can read arbitrary files or phone home | Relied on trust in third-party MCP server code; no OS-level restriction | Wrap each MCP server process with [Anthropic Sandbox Runtime (`srt`)](../SecurityFrameworks/anthropic-sandbox-runtime.md) to enforce an explicit filesystem + network allowlist at OS level (macOS Seatbelt / Linux bubblewrap) |
| Malicious skills in the supply chain | Agent skills fetched from external sources may embed prompt injection, data exfiltration, or malicious code patterns; research shows 26.1% of skills contain vulnerabilities | Installed third-party skills without vetting; trusted source repo as sufficient guarantee | Scan all externally-sourced skills before installation using [Cisco Skill Scanner](../SecurityFrameworks/skill-scanners.md) or [NVIDIA SkillSpector](../SecurityFrameworks/skill-scanners.md); integrate SARIF output into GitHub Code Scanning to block unsafe skills at PR time |
| Sensitive data exposure in event-driven agent pipelines | Agents consuming/producing events across a shared data streaming platform can expose regulated or confidential fields to unauthorized consumers of the same topic | Relied on topic-level access control only; any consumer with topic access could read all fields | Enforce field-level encryption and access control on event payloads; apply Stream Governance (data lineage and quality policies) across the pipeline; set fine-grained, regulation-aligned (e.g., GDPR) retention policies per topic rather than a single global retention setting (Confluent, 2025) |
| Advisory controls (skills, prompts) confused with enforcement | A policy encoded only as a skill or prompt instruction can be bypassed and cannot guarantee a 0% violation rate | Alternative offered by the source: rely on the skill alone; limitation: nothing forces a session to comply | Layer a deterministic control behind every advisory policy: a skill makes violations rare, a hook (or middleware policy engine) makes them close to impossible; the skill is the input, the hook is the enforcement ([Anthropic, AI-native SDLC playbook, 2026](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)) |
| Approval gates easy to bypass locally | Individual engineers or project-level settings can widen rules the security team intended to lock | Alternative: rely on repo-level settings alone; limitation: any engineer, project file, or CLI flag can widen them | Put non-negotiable gates in managed settings owned by the platform admin (`allowManagedPermissionRulesOnly`, `disableBypassPermissionsMode`, `allowManagedHooksOnly`) so no engineer, project file, or CLI flag can widen them ([Anthropic, AI-native SDLC playbook, 2026](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)) |
| Tool-level permissions insufficient against shell-based egress | A tool-level deny on WebFetch does not stop a shell command from reaching the network | Not reported in the source | Close the gap with an OS-level sandbox: domain allowlist for egress, deny on credential files (`~/.ssh`, `~/.aws/credentials`), strip named secrets from every sandboxed command's environment; `failIfUnavailable` makes the sandbox a hard gate ([Anthropic, AI-native SDLC playbook, 2026](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)) |
| Separation of duties between author and approver | The agent that wrote code must not also be able to approve it | Alternative: let the writing agent also approve; limitation: the approval is not independent of the author | Preserve separation of duties: the writing agent has no route to approve; approval always comes from a human code owner through branch protection, informed by the agent's severity-ranked findings ([Anthropic, AI-native SDLC playbook, 2026](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)) |
| Security scans go stale between releases | A point-in-time scan is a statement about a codebase under a particular model; both the code and the model change weekly | Scanned before release or audit only; code written in between was covered only by whatever PR review caught | Run scans on a schedule with no human in the invocation path; validate each finding before reporting with a confidence rating; bounded fixes go through the PR gate, anything wider becomes `intent.md` ([Anthropic, AI-native SDLC playbook, 2026](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)) |
| Agent autonomy without repository guardrails | Agents act in repositories that lack enforced protections | Not reported by the source | Require branch protection, CODEOWNERS, secret and dependency scanning, STRIDE threat modeling, and sandbox-by-default execution; choose a deployment boundary from managed SaaS to air-gapped ([maturity model](../MaturityModels/factory-autonomy.md)) ([Factory whitepaper](https://factory.com/software-factory-whitepaper)) |

## Layered Guardrail Taxonomy

Defense-in-depth for agentic systems requires guardrails at every stage of the loop, not only at input:

| Layer | Where Applied | What It Checks |
|---|---|---|
| Input guardrails | Before the agent receives a request | Reject or route unsafe user requests |
| Context guardrails | During context assembly | Label untrusted content; redact secrets before they enter the model |
| Schema guardrails | On tool arguments | Force structured inputs and outputs; reject malformed calls |
| Tool guardrails | Around execution | Validate args and results; bound result size; redact sensitive data |
| Permission guardrails | Before side effects | Approve, deny, or pause based on risk class |
| Output guardrails | Before user-visible response | Check final answer for PII, unsafe content, false claims |
| Trace guardrails | After the run | Grade tool calls and decisions; detect anomalies retrospectively |

Each guardrail should be fast, specific, and independently testable.

## Approval Record Format

High-risk actions must pause the loop and emit a structured approval record stored outside the model context. The model must never approve its own actions.

**Approval request:**
```json
{
  "approval_type": "external_send",
  "action": "send_email",
  "target": "customer@example.com",
  "risk": "external_communication",
  "preview_ref": "artifact://drafts/email_123",
  "expected_result": "Customer receives renewal reminder.",
  "rollback": "Cannot unsend; follow-up correction possible.",
  "scope": "single_send_only"
}
```

**Approval result:**
```json
{
  "status": "approved",
  "approved_by": "user_id",
  "timestamp": "...",
  "scope": "single_send_only",
  "expires_at": "..."
}
```

Approval must be scoped to the exact action and plan version. Vague consent is not blanket authorization. Approval records must survive context compaction — store them in durable state, not only in the prompt.

## Security Frameworks Reference

| Framework | Provider | Key Focus |
|---|---|---|
| [NIST AI RMF](https://doi.org/10.6028/NIST.AI.100-1) | NIST | Risk-based governance across the full AI lifecycle (Govern, Map, Measure, Manage) |
| [SAIF](https://safety.google/safety/saif/) | Google | Secure foundation, development, deployment, and operations for AI systems |
| [Generative AI Security Scoping Matrix](https://aws.amazon.com/ai/security/generative-ai-scoping-matrix/) | AWS | Security controls mapped to FM application types across the AI lifecycle |
| [Agent Governance Toolkit](../SecurityFrameworks/agent-governance-toolkit.md) | Microsoft | Runtime governance: deterministic policy engine (YAML/OPA/Cedar), zero-trust identity, execution rings, MCP security gateway; covers all 10 OWASP Agentic risks |
| [Skill Scanner](../SecurityFrameworks/skill-scanners.md) | Cisco AI Defense | Multi-engine skill security scanner: YAML + YARA + AST taint analysis + LLM consensus; SARIF/GitHub Actions integration |
| [SkillSpector](../SecurityFrameworks/skill-scanners.md) | NVIDIA | Two-stage skill scanner: 64 vulnerability patterns across 16 categories including MCP risks; live OSV.dev CVE lookup; LangGraph pipeline |
| [Agentic AI Red Teaming Guide](../SecurityFrameworks/agentic-ai-red-teaming-guide.md) | Cloud Security Alliance (CSA) | 12-category adversarial testing taxonomy and four-phase methodology (Preparation/Execution/Analysis/Reporting) purpose-built for autonomous, multi-step agents |

## Security Controls by Risk Level

| Risk Level | Example Use Cases | Key Controls |
|---|---|---|
| High | Financial transactions, healthcare, critical infrastructure | Enhanced HITL, strict access controls, real-time monitoring, comprehensive audit trails |
| Medium | Customer service, content generation, business automation | Regular security assessments, standard access controls, monitoring and logging |
| Low | Internal productivity, R&D, educational tools | Basic access controls, standard monitoring, user training |

## Emerging Threats

| Threat | Description | Mitigation |
|---|---|---|
| Prompt injection | Malicious inputs manipulate agent behavior | Input validation, content classifiers, sandboxed execution |
| Model poisoning | Attacks on training data or knowledge base | Secure ingestion pipelines, content moderation, provenance tracking |
| Data extraction | Attempts to extract sensitive training data via crafted prompts | Output filtering, rate limiting, anomaly detection on output patterns |
| Adversarial examples | Inputs designed to cause misclassification or unexpected behavior | Adversarial testing (red teaming), input sanitization, behavioral monitoring |

## Three-Layer Security Defense (Google SAIF Model)

Unlike traditional software on predetermined paths, agents make decisions, interpret ambiguous requests, access multiple tools, and maintain memory across sessions. Google's approach addresses this through three defense layers:

**1. Policy Definition and System Instructions (The Agent's Constitution)**
Define policies for desired and undesired agent behavior. Engineer these into System Instructions (SIs) that act as the agent's core constitution — the first line of defense.

**2. Guardrails, Safeguards, and Filtering (The Enforcement Layer)**
- **Input Filtering**: Use classifiers and services like the Perspective API to analyze and block malicious inputs before they reach the agent
- **Output Filtering**: Pass every agent response through safety filters (e.g., Vertex AI safety filters) to block PII, toxic language, or policy violations before sending to the user
- **HITL Escalation**: For high-risk or ambiguous actions, the system must pause and escalate to human review

**3. Continuous Assurance and Testing (The Adaptive Layer)**
Safety is not a one-time setup. Requires:
- **Rigorous Evaluation**: Any change to the model or safety systems triggers a full re-run of the evaluation pipeline
- **RAI Testing**: NPOV (Neutral Point of View) evaluations, parity evaluations across demographic groups
- **Proactive Red Teaming**: Manually and via AI-driven persona-based simulation

## Security Response Playbook

When a threat is detected in production, the response follows: **contain → triage → resolve**.

1. **Immediate Containment**: Stop the harm using a "circuit breaker" — typically a feature flag to instantly disable the affected tool or capability
2. **Triage**: Route suspicious requests to a HITL review queue to investigate the exploit's scope and impact
3. **Permanent Resolution**: Develop a patch (updated input filter or system prompt), deploy it through the automated CI/CD pipeline — ensuring the fix is validated before blocking the exploit for good

## Additional Agent-Specific Threats

| Threat | Description | Mitigation |
|---|---|---|
| Memory poisoning | False information stored in an agent's memory corrupts all future interactions | Validate and sanitize inputs to memory stores; implement content moderation on memory writes |
| Dynamic tool orchestration abuse | Agent's trajectory assembled on-the-fly can be manipulated to invoke unintended tools | Robust tool versioning, access control per tool, and behavior monitoring |
| Scalable state management exploits | Memory stored across interactions can be exploited for cross-session attacks | Strict tenant isolation in all memory stores; audit access patterns regularly |

## See Also

- [Warp Factories](../SoftwareAIFactory/warp-factories.md): foreman-led work items, reviewed handoff, and execution/inference boundaries.
- [OpenAI's Agentic Software Factory](../SoftwareAIFactory/openai-software-factory.md): reported CI/review, supervised rollout, and production feedback.
- [Building Your Own Software Factory](../SoftwareAIFactory/building-your-own-software-factory.md): runnable environments, isolated agents, verification, and feedback loops.
- [Software AI Factory](../SoftwareAIFactory/README.md)
- [Factory AI](../SoftwareAIFactory/factory-ai.md): configurable approval and execution boundaries.
- [Observability](./observability.md) — Security monitoring as part of observability; Evolving Security section
- [Deployment](./deployment.md) — Secure deployment practices
- [Context Engineering](./context-engineering.md) — Context isolation and sanitization
- [SecurityFrameworks](../SecurityFrameworks/Readme.md) — NIST AI RMF, Google SAIF, AWS coverage
- [AI Agent Skill Security Scanners](../SecurityFrameworks/skill-scanners.md) — Cisco Skill Scanner and NVIDIA SkillSpector for skill supply-chain security
- [Agent Skills / SKILLS.md Standard](../Standards/skills.md) — Skill authoring, scoping, and security best practices
- [Event-Driven Design Patterns for Multi-Agent Systems (Confluent)](../DesignPatterns/event-driven-patterns.md) — Stream Governance, field-level encryption, and retention policies for event-driven agent pipelines
- [Agentic AI Red Teaming Guide (CSA)](../SecurityFrameworks/agentic-ai-red-teaming-guide.md) — 12-category adversarial testing taxonomy for autonomous agents
- [Agent Testing & Evaluations](./testing-evaluations.md) — adversarial test cases and launch gates
- [AI-Native SDLC (Anthropic playbook)](../SoftwareAIFactory/ai-native-sdlc.md) — advisory-vs-deterministic controls, bypass-resistant managed settings, OS-level sandbox, and recurring security scans
- [Factory Autonomy Maturity Model](../MaturityModels/factory-autonomy.md)

## References

- [Warp Factories overview](https://docs.warp.dev/factories/): canonical source for the related factory platform and operating model.
- [Inside OpenAI's agentic software factory](https://newsletter.pragmaticengineer.com/p/openai-software-factory): interview-based account; accessible sections only, not public-product documentation.
- [Building your own software factory](https://youtu.be/rnDm57Py54A?is=bkOS_zVfmSgXgxSz): Eric Zakariasson, Cursor; workshop and Q&A on delegated software delivery.
- [Factory Droid CLI](https://docs.factory.ai/cli/getting-started/overview): approval workflows and tool integration surfaces.
- [agents-best-practices — DenisSergeevitch (2025)](https://github.com/DenisSergeevitch/agents-best-practices) — source for layered guardrail taxonomy, approval record format, and threat category model
- Falconer, S. (2025). *A Guide to Event-Driven Design for Agents and Multi-Agent Systems*. Confluent, Inc. — source for Stream Governance, field-level encryption, and GDPR-aligned retention guidance
- [Agentic AI Red Teaming Guide](https://cloudsecurityalliance.org/artifacts/agentic-ai-red-teaming-guide) — Cloud Security Alliance (Aug 2025)
- [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) — Anthropic (Aug 21, 2026). Source for advisory-vs-deterministic controls (skills + hooks), managed settings that cannot be locally widened, OS-level sandbox enforcement against shell egress, separation of duties in PR approval, and recurring codebase scans.
- [Software Factory: An Autonomy Maturity Model for the Enterprise](https://factory.com/software-factory-whitepaper): Factory whitepaper (vendor source, undated).

## Agentic Enterprise Security Patterns (Pantsjoha, 2026)

*Building the Agentic Enterprise* (Packt, 2026) provides a Google Cloud–focused security architecture for production agentic systems.

| Key Challenge | Description | Lessons Learned & Alternatives Considered | Solution Applied |
|---|---|---|---|
| Long-lived service account keys | Per-agent service account keys rotate infrequently, accumulate, and become the primary attack surface | Created one key per agent; key rotation was manual and inconsistent | Implement **Workload Identity Federation**: the agent process gets a cryptographic identity without long-lived keys; short-lived tokens issued per invocation |
| Service account per agent instance | Creating individual service accounts per agent instance leads to IAM sprawl | Created per-instance service accounts for fine-grained control; hundreds of accounts with overlapping permissions | Create service accounts per **role** (not per agent instance), scoped to the minimum privilege set for that role |
| Tool-level authorization in prompts | Authorization logic in agent instructions can be bypassed by prompt injection | Encoded "only call this tool for X" in the system prompt; adversarial inputs circumvented it | Enforce authorization at the **tool boundary in code** — not in instructions. Code-level guards (e.g., rejecting non-SELECT queries) cannot be bypassed through prompt manipulation |
| PII leakage through RAG | Knowledge base entries containing PII are retrieved and included in agent context | Assumed retrieval pipeline would respect data classification; PII appeared in agent outputs and tool calls | Apply DLP scanning to RAG knowledge bases at ingestion time; field-level encryption for sensitive attributes; separate retrieval corpora by data classification tier |
| MCP tool response injection | Malicious content embedded in MCP tool responses re-enters agent reasoning as trusted context | Treated all tool responses as safe since they came from registered servers | Apply **Model Armor sanitization** on all MCP tool responses before they re-enter agent context; never trust tool response content unconditionally |
| Rogue MCP servers (shadow tools) | An attacker registers an MCP server masquerading as a legitimate tool endpoint | Allowed agents to connect to any MCP endpoint declared in config | Maintain a signed MCP manifest; agents may only connect to **registered, verified MCP endpoints**; centralized MCP proxy pattern |
| Data exfiltration via tool calls | An agent manipulated via prompt injection attempts to exfiltrate data through write-capable tools | Relied on the model to refuse malicious instructions | VPC Service Controls prevent unauthorized data paths at the network level; model decisions are not the security boundary for exfiltration prevention |
| No audit trail for agent decisions | Compliance teams cannot reconstruct why an agent made a specific decision | Logged outputs but not the reasoning trace; audit was incomplete | Capture the full **reasoning trace** (tool calls, intermediate conclusions, context used) and write it to an immutable audit store (Cloud Spanner / BigQuery) |
| Security review gate skipped | Agents go live without formal security review; compliance teams discover issues post-deployment | Relied on general code review; security teams weren't in the loop | Implement a formal **security review gate** before production: ADRs submitted in advance, guardrail evidence documented, exceptions with rationale; treat it as educational, not adversarial |

### The Concentric Security Model (Six Layers)

Agentic security in progressively tighter concentric layers:

| Layer | Control | What It Prevents |
|---|---|---|
| 1. Edge WAF | Network perimeter | External attacks before they reach the agent surface |
| 2. VPC Service Controls | Data exfiltration boundary | Unauthorized data paths even if the model is compromised |
| 3. Workload Identity Federation | Cryptographic agent identity | Long-lived credential exposure; identity spoofing |
| 4. Tool-level RBAC | Authorization at action boundary | Privilege escalation through tool manipulation |
| 5. Agent guardrails (3 rails) | Input / action / output | Prompt injection, unauthorized actions, policy violations in output |
| 6. Data controls | Field-level encryption, DLP | PII leakage; cross-tenant data access |

**Defense in depth principle**: do not rely on the model to enforce security. Models can be manipulated through prompt injection. Infrastructure controls sit outside the reasoning loop and cannot be bypassed by the model.

### The Least Agency Principle

Every agent should have the **minimum capability set** required to complete its task. Authority is never granted speculatively. Applied at three levels:

1. **Tool surface** — only expose tools the agent's role genuinely requires; decompose omni-capable agents into specialists with focused tool sets
2. **Data access** — read-only by default; write-back requires explicit authorization at the tool boundary
3. **Network reach** — agents access only the services declared in their VPC configuration; no unrestricted egress

### OWASP Agentic AI Top 10 Mapping

The book maps OWASP agentic risks (ASI01–ASI10) to mitigations:

| OWASP Risk | Mitigation |
|---|---|
| ASI01–ASI05 (Agent-level threats) | Tool-level RBAC, input guardrails, Workload Identity Federation, Model Armor |
| ASI06–ASI10 (System-level threats) | VPC Service Controls, signed MCP manifests, centralized MCP proxy, Agentic SOC, immutable audit trail |

- [Building the Agentic Enterprise (Pantsjoha, Packt 2026)](../SoftwareAIFactory/building-the-agentic-enterprise.md) — source for Workload Identity Federation, concentric security model, Least Agency principle, MCP threat model, OWASP mapping

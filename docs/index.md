---
okf_version: "0.1"
---

<p class="vc-eyebrow">vedcraft / knowledge-base</p>

# Agentic AI Knowledge Base

A comprehensive, structured knowledge repository consolidating cutting-edge research, patterns, frameworks, and best practices for building, deploying, and operating agentic AI systems at scale.

<p align="center">
<a href="https://agentic-ai.readthedocs.io"><img src="https://img.shields.io/badge/agentic-@readthedocs.io-blue"></a>
</p>

<p align="center">
<a href="https://opensource.org/licenses/Apache"><img src="https://img.shields.io/badge/license-Apache--2.0-green"></a>
</p>

## Executive Overview

The **Agentic AI Knowledge Base** serves as a consolidated knowledge hub designed to support the full lifecycle of agentic AI development—from foundational concepts and architectural patterns to production deployment, security, and operational excellence. This repository brings together curated knowledge articles, architecture patterns, white papers, research insights, and industry best practices spanning the entire agentic AI ecosystem.

Our comprehensive knowledge base structure provides systematic coverage of all aspects of agentic AI, enabling architects, engineers, researchers, and platform teams to design robust, secure, and production-ready agentic AI solutions. The knowledge base spans core topics including agent architectures and frameworks, technology stacks, industry standards, evaluation methodologies, security frameworks, and operational best practices.

## Knowledge Base Structure

### **1. Introduction**
- **Overview**: Welcome and foundational information about the knowledge base
- **Disclaimer and Usage Guidelines**: Important usage information and disclaimers
- **Target Audience**: Architects, engineers, researchers, and platform teams working with agentic AI

### **2. Agent Harness**
- **Agent Harness**: What a harness is and its core components (system prompts, tools, sandbox, orchestration, hooks); the Model–Harness Co-Evolution Loop
- **Harness Engineering**: Feedforward/feedback control, computational vs. inferential sensors, regulation categories (maintainability, architecture fitness, behaviour), harnessability factors
- **Code as Agent Harness**: 197-paper survey (Ning et al., 2026) establishing code as the executable, inspectable, and stateful substrate for agent systems; three-layer taxonomy: harness interface (reasoning/acting/environment modeling), harness mechanisms (planning/memory/tool use/iterative debugging), and harness scaling (multi-agent coordination over shared code artifacts); application domains spanning code assistants, GUI/OS agents, scientific discovery, embodied robotics, DevOps, and enterprise workflows
- **Harness Optimization**: Automated search over harness code using an agentic proposer with filesystem access to prior execution traces (Meta-Harness, Lee et al., 2026); +7.7 points on text classification (4x fewer tokens), +4.7 points on IMO math reasoning across 5 held-out models, surpasses hand-engineered baselines on TerminalBench-2
- **Loop Engineering**: Designing scheduled, self-feeding systems that prompt the agent instead of being prompted by a human — six primitives (automations, worktrees, skills, connectors, sub-agents, externalized state), mapped across the Codex app and Claude Code; verification, comprehension rot, and cognitive surrender remain unresolved as the loop improves; **Loop Library** (Forward Future, 85 patterns, Jul 2026) catalogs ready-to-use loops with explicit stopping conditions and verification requirements across Engineering, Evaluation, Operations, and Design categories — including adversarial-review, maker/checker worktree, self-improving champion, and cross-run playbook patterns
- **LLM Harness Survey & Taxonomy**: ETCLOVG seven-layer taxonomy (Execution, Tooling, Context, Lifecycle, Observability, Verification, Governance); formal H=(E,T,C,S,L,V) model; harness completeness matrix across 23+ systems; nine empirically-grounded technical challenges; covers 110+ papers and timeline from 1997–2026

### **3. Concepts**
- **Agent Definition**: Fundamental definitions and terminology for agentic AI systems; Chat-Engine vs. Do-Engine framing (You.com, 2026); AI Engineering definition (Huyen, 2025) — an agent perceives its environment and acts upon it via tools, with a foundation model as the planning brain
- **Agent Types**: Classification and comparison of different agent architectures
- **AI Engineering**: The discipline of building applications on top of foundation models — prompt engineering, RAG, finetuning, and agents as the four core adaptation techniques; AI engineering stack (infrastructure, model, application layers); AI engineering vs. ML engineering comparison (Huyen, O'Reilly 2025)
- **References**: Key research papers and foundational materials
- **2026 AI Predictions (You.com)**: 35 predictions by Richard Socher and Bryan McCann covering workforce transformation, reward engineering, 10-person unicorns, software development, vertical AI agents, space computing, biotech, and consumer media
- **Foundation Models**: Core concepts — training phases, sampling, hallucinations, and model selection; now covers diffusion LLMs as an autoregressive alternative (Inception Mercury 3, Oct 2026) — [Foundation Models](Concepts/foundation-models.md)

### **4. Architecture and Design Patterns**
- **Agentic Architecture Components**: Selection criteria for system components
- **Design Pattern Selection**: Proven patterns including OpenAI's agentic patterns, the Arsanjani & Bustos pattern catalog (Agent Router, Supervisor, Swarm, Blackboard, FCoT, Instruction Fidelity Auditing, Adaptive Retry, Canary Agent Testing, and 20+ others), and Confluent's event-driven realizations of Orchestrator-Worker, Hierarchical, Blackboard, and Market-Based patterns over Kafka/Flink
- **Multi-agent Systems**: Four architectures (centralized, decentralized, hierarchical, hybrid); Supervisor vs. Swarm comparison; Agent Router pattern; seven benefits; failure modes and decision framework; framework comparison for architecture selection; event-driven (Kafka consumer-group) realizations of Orchestrator-Worker, Hierarchical, Blackboard, and Market-Based coordination
- **Applying the Twelve-Factor App to Agent Services**: Deployment and operational principles for agent services
- **Gartner LLM Patterns**: Industry-recognized design patterns

### **5. Agent Development Frameworks**
Comprehensive coverage of major development frameworks:
- **LangChain & LangGraph**: Industry-standard frameworks with 1M+ builders; LangGraph excels at complex stateful multi-agent workflows
- **Google ADK**: Model-agnostic framework optimized for Google Cloud; hierarchical agent composition with built-in evaluation
- **AWS Strands Agents**: Model-driven autonomous agent framework with native MCP and A2A support
- **Microsoft Agent Framework**: Unified .NET and Python framework
- **AutoGen**: Multi-agent conversation framework by Microsoft
- **Semantic Kernel**: Production-ready SDK for enterprise applications
- **LlamaIndex**: Data-intensive LLM applications and knowledge management; **Parse Gateway** routes each PDF page to the cheapest capable parser tier based on per-page complexity (LiteParse `is_complex`), avoiding uniform premium-tier parsing costs
- **AutoGPT**: Continuous AI agents for workflow automation
- **CrewAI**: Role-based multi-agent collaboration framework; minimal configuration
- **Agno**: High-performance multi-agent framework (~2μs agent creation, ~3.75 KiB per agent)
- **Mastra**: TypeScript-first framework for web applications integrating with existing REST APIs
- **PydanticAI**: Type-safe GenAI development
- **Spring AI**: Java ecosystem integration
- **Haystack**: Production-ready LLM applications and RAG pipelines
- **AI Coding Agents**: Claude Code, OpenAI Codex, Kiro (AWS's ground-up replacement for Amazon Q Developer), Cursor, Devin, GitHub Copilot, and more; **Google Antigravity** (CLI/2.0/SDK/IDE) supersedes Gemini CLI (sunsetting Jun 2026 for Free/Pro/Ultra tiers); **Snowflake CoCo** (formerly Cortex Code) and **Databricks Genie Code** bring data-native and lakehouse-native coding agents into the comparison; **Maxwell (doubleAI)** is a complementary Code Execution Model that rewrites the running binary with formally proven optimizations, leaving agent-written source unchanged
- **FreePHDLabor**: Open-source multiagent framework (smolagents-based) automating the scientific research lifecycle via a ManagerAgent orchestrating Ideation, Experimentation, Writeup, Reviewer, and Proofreading agents

### Software AI Factory

- **Overview**: [Software AI Factory](SoftwareAIFactory/README.md) groups lifecycle operating models and platforms for governed agent-driven software delivery.
- **Anthropic Playbook**: [AI-Native SDLC](SoftwareAIFactory/ai-native-sdlc.md) is now housed here, with its six-stage artifact chain and approval gates.
- **Cursor Workshop**: [Building Your Own Software Factory](SoftwareAIFactory/building-your-own-software-factory.md) covers runnable environments, isolated agents, verification artifacts, and feedback loops, including Q&A.
- **OpenAI Case Study**: [OpenAI's Agentic Software Factory](SoftwareAIFactory/openai-software-factory.md) covers the accessible reporting on CI/review loops, supervised rollout, Perf Factory, and Sevbot, with an explicit partial-access boundary.
- **Platforms**: [Factory AI](SoftwareAIFactory/factory-ai.md), [Devin](SoftwareAIFactory/devin.md), and [OpenHands](SoftwareAIFactory/openhands.md) have dedicated sourced pages; individual coding tools remain in the AI Coding Agents category.
- **Autonomy Maturity Model**: [Factory's readiness model](MaturityModels/factory-autonomy.md) with DMASI and a three-phase rollout; outcome figures are vendor-reported.
- **Warp Factories**: [Standing factory orchestration](SoftwareAIFactory/warp-factories.md) adds foreman-led work items, definitions as code, explicit hosting/approval boundaries, and reviewed improvement.
- **Agentic Enterprise Field Guide**: [Building the Agentic Enterprise (Pantsjoha, 2026)](SoftwareAIFactory/building-the-agentic-enterprise.md) covers the Three Pillars (Skills/Context/Culture), RAO loop, eight architectural patterns, AgentOps/EvalOps, platform engineering with AICCoE, and organizational transformation from PoC to production on Google Cloud/ADK.

### **6. Agent Technology Stack**
- **Tech Stack References**: Comprehensive technology landscape overview including graph databases (JanusGraph — distributed, massively scalable, Apache TinkerPop/Gremlin, Linux Foundation)
- **Semantic Data Layer Technology Radar**: Thoughtworks-style radar of cloud-native semantic layers (Snowflake Semantic Views, Databricks Metric Views, Power BI/Fabric semantic models, AWS QuickSight Topics, Google Looker/LookML) vs. universal semantic layers and metrics stores (dbt Semantic Layer, Cube, AtScale, Denodo, Honeydew, Bright Analytics) and the emerging Open Semantic Interchange (OSI) standard; Semantic Knowledge Stack now includes JanusGraph, OpenMetadata, and NVIDIA Auto Ontology
- **OpenMetadata**: Open-source AI context platform (#1 by GitHub stars; 4,000+ enterprise deployments); three primitives — Metadata (schemas, lineage), Meaning (W3C RDF/OWL/DCAT), Memory (decisions, corrections, audit trail); native MCP server + AI SDK; 150+ data connectors; gives agents trusted, understood data via a living knowledge graph
- **NVIDIA Auto Ontology**: Open-source Python framework generating enterprise ontologies from metadata schemas and query history; text-to-SQL agent grounds natural-language queries in certified term definitions; exposes ontology to agents via MCP, CLI, and REST API; leads BIRD-Interact and BEAVER benchmarks; Apache Ossie portable
- **Agentic AI Platforms**: Google Gemini Enterprise Agent Platform (GA April 22, 2026 at Cloud Next '26, successor to Vertex AI and absorbing Agentspace), AWS AgentCore, Microsoft Azure AI, **Databricks Genie** (Genie One, Genie Agents/formerly Genie Spaces, Genie Code, Genie App Builder, Genie ZeroOps, Genie Ontology); **Enterprise Platform Comparison (2026)** covering Salesforce Agentforce, Microsoft Copilot Studio, ServiceNow, Kore.ai, UiPath Maestro, Azure AI Foundry Agent Service, IBM watsonx Orchestrate, LangGraph, and CrewAI Enterprise with pricing, adoption data, and honest constraints
- **Workflow Engines**: Open source, self-hosted, and SaaS solutions; **Temporal** for durable execution — fault-tolerant, long-running AI agent workflows with Event History replay, Signals for human-in-the-loop, and Child Workflows for multi-agent fan-out; **Confluent** (Apache Kafka & Flink) as the event-streaming backbone for high fan-out multi-agent coordination, agentic RAG ingestion, and real-time stream processing; **Kestra** (Apache 2.0) as a declarative, YAML-first orchestration platform that added native AI Agent tasks, memory/tools, and an MCP server/client in its 1.0 LTS release
- **Popular AI Agents**: Coding agents, research agents, and super agents; personal AI agents now include **LifeOS** (Daniel Miessler's harness-agnostic personal operating system built as a Claude Code skill) and **OpenWorker** (Andrew Ng's open-source, local-first desktop AI coworker that returns finished deliverables); **Discovery Loop** (Jeff Dean, Sanjay Ghemawat, Oriol Vinyals, Quoc Le's PBC for massively parallel automated ML research); **Dosu** (AI GitHub/GitLab maintainer agent for issue triage and docs upkeep); **MindStudio** (no-code AI agent builder with 200+ model access)

### **7. Agentic AI Industry Standards**
- **Agentic AI Foundation**: Linux Foundation initiative for open standards
- **Model Context Protocol (MCP)**: Anthropic's standardization for LLM context
- **Agent2Agent (A2A) Protocol**: Google's agent interoperability standard
- **AGENTS.md**: Industry standard for AI agent instructions
- **OpenSpec & AG-UI**: Emerging standards for development and interfaces
- **AIDLC Workflows (AWS)**: Methodology-first AI-driven development lifecycle with structured Inception → Construction phases, approval gates, and a built-in evaluator for CI/CD quality gates
- **Open Knowledge Format (OKF)**: Google Cloud's open specification (v0.1, June 2026) for portable, agent- and human-readable knowledge bundles — markdown files with YAML frontmatter, no SDK or runtime required; formalizes Karpathy's "LLM-wiki" pattern
- **Cloud Security Alliance (CSA)**: Industry standards body for Agentic AI testing and governance — Agentic AI Red Teaming Guide (12-category threat taxonomy) and the MAESTRO threat-modeling framework
- **SPIFFE and SPIRE**: CNCF workload-identity standard (SPIFFE IDs, X.509/JWT SVIDs, attestation-based issuance in SPIRE) used as the basis for per-agent identity
- **Agent Client Protocol (ACP)**: Zed Industries' open standard (JSON-RPC over stdio) for editor-agent integration — session lifecycle, tool-call reporting, and permission requests; adopted natively by Gemini CLI and via JetBrains' ACP Agent Registry, with adapters for Claude Code and Codex CLI
- **Open Responses**: Open-source, vendor-neutral specification built on the OpenAI Responses API, aiming for one interoperable schema for model calls, streaming, and agent workflows across providers; conformance test suite still missing per secondary coverage
- **Kubernetes Agent Sandbox**: Kubernetes SIG Apps subproject (launched KubeCon Atlanta, November 2025) standardizing isolated execution environments for agent tool calls via Sandbox/SandboxTemplate/SandboxClaim CRDs, plus WarmPools for sub-second cold starts; GKE productization now GA, plus **Agent Substrate**, a new minimal-control-plane open-source project for ultra-scale, sub-second tool-call agent fleets

### **8. Agentic AI Reference Architecture**
- **AI Automation**: LangManus framework and automation patterns
- **Self-learning Agents**: Agent0 series and self-evolving systems
- **AI Assistant Architecture**: Reference implementations and blueprints
- **RAG Architecture**: Retrieval-augmented generation patterns; eight chunking strategies (fixed-size, recursive, document-based, semantic, LLM-based, agentic, late chunking, hierarchical) — [Chunking Strategies for RAG](RAG/chunking-strategies.md)
- **Search as Code (SaC)**: Perplexity's paradigm where models generate code to assemble task-specific retrieval pipelines; three layers — Models as Control Plane, Compute Sandboxes, Agentic Search SDK; 2.5× advantage on WANDR benchmark; 85.1% token reduction in CVE audit case study
- **NVIDIA AI Blueprints**: Video search and summarization agents

### **9. Agentic AI Maturity Models**
- **Gartner's Perspective**: Industry maturity assessment frameworks
- **AWS Perspective**: Generative AI maturity models and progression paths
- **Google's Perspective**: Cloud-native maturity considerations
- **IDC's Perspective**: Market evolution and adoption patterns
- **Arsanjani GenAI Maturity Model**: 7-level framework (data foundation → RAG → tuning → grounding → single-agent → multi-agent) with agent anatomy, the new agentic stack (Function Calling, MCP, A2A), and maturity-to-pattern mapping
- **Factory Autonomy Maturity Model**: [eight pillars and five levels](MaturityModels/factory-autonomy.md) for repository readiness for autonomous software delivery

### **10. Agents Marketplace**
- **AWS AI Agents Marketplace**: Enterprise agent solutions and platforms
- **AgentOps Marketplace**: Operational tools and services
- **Miscellaneous Platforms**: Community and specialized marketplaces
- **Knowledge Work Plugins (Anthropic)**: Apache-2.0 catalog of file-based, role-specific plugins (sales, legal, finance, support, product, data, and more) for Claude Cowork and Claude Code; connectors are the main access-control surface

### **11. AI Agents Best Practices**
- **Anthropic**: Building effective agents and safety considerations
- **Google**: Enterprise deployment and scaling best practices
- **Microsoft**: .NET and Azure integration patterns
- **OpenAI**: Practical guide to building agents and agentic patterns

---

## Production Best Practices & Guidelines

A dedicated section consolidating all production-readiness guidance — cross-cutting concerns for teams moving agents from prototype to production.

### **Observability**
- **Goals & Objectives**: Monitoring, debugging, and performance optimization
- **Observability Solutions**: LangSmith, Langfuse, Openlit, Braintrust, W&B Weave, Galileo (Graph/Trace/Timeline views, Insights Engine)
- **Best Practices**: Distributed tracing, alerting, dashboards, and predictive observability; three-level tracking (session/step/system); production benchmarks (Action Completion, Tool Selection Quality)

### **State & Memory Management**
- **Three Functional Tiers**: Short-term, episodic, and long-term memory systems; AWS duration × scope taxonomy (in-context / session / cross-agent / semantic)
- **Context Window Token Budget**: KV cache hit rate optimization, windowing strategies (last-k, token-budget, semantic, progressive summarization), LangGraph checkpointer pattern
- **LTM Strategies**: Vector RAG (HNSW vs IVF+PQ selection guide), hybrid BM25+dense+RRF+reranker pipeline (~62ms end-to-end), knowledge graphs, GraphRAG for structural dependency queries, AgentCore Memory extraction tiers, Redis/MongoDB hot-cold handoff pattern
- **Memory Governance**: Data lineage (CloudTrail), retention policies by tier (24h session → 90d workflow → 7yr archive), PII detection (Bedrock Guardrails + Macie), right-to-delete (GDPR/CCPA) implementation patterns
- **Memory Solutions**: Mem0, MemMachine, Zep, AgentFS, cloud-managed memory services (AWS AgentCore, Vertex, Azure, Anthropic Managed Agents, Salesforce Agentic Memory, Cloudflare Agent Memory), agentmemory, MinnsDB, and framework-native memory (LangGraph, LlamaIndex, CrewAI) — full Technology Radar comparison

### **Deployment**
- **AgentOps & GenOps**: Evolution of MLOps for generative AI systems; lifecycle playbooks and software-delivery platforms are cross-linked from the separate [Software AI Factory](SoftwareAIFactory/README.md) category.
- **Lifecycle Management**: Development, testing, deployment, and operations; **OpenGeni** (Apache-2.0) is a self-hostable agentic runtime for durable, replayable sessions, human approvals, and governed credentials/memory
- **Production Operations**: Container orchestration, auto-scaling, and multi-agent coordination
- **Kubernetes-Native Agent Orchestration**: kagent (CNCF Sandbox), Agentic Ops Framework (AOF), and KAOS run agents, tools, and models as Kubernetes Custom Resources; the separate Kubernetes SIG Apps "Agent Sandbox" subproject standardizes isolated execution environments for individual agent tool calls

### **Agent Testing & Evaluations**
- **LLM Evaluation Frameworks**: DeepEval, MLFlow, RAGAS, and OpenEvals; plus field-tested methodology for [designing agent evaluations](EvaluationFrameworks/agent-evals-design.md) — grader types (code/model/human), capability vs regression evals, pass@k/pass^k non-determinism metrics, and per-agent-type design patterns (Anthropic, 2026)
- **AI as a Judge**: Using foundation models to evaluate other AI outputs — three usage patterns (absolute scoring, reference comparison, pairwise), prompt design for AI judges, limitations (inconsistency, length bias, positional bias), and judge model selection guidance (Huyen, 2025; Zheng et al., 2023 — 85% GPT-4/human agreement on MT-Bench)
- **Agent Benchmarks**: METR, Terminal Bench, VisualWebArena, GAIA, BrowseComp (open-web needle-in-haystack), τ2-bench (adversarial multi-turn customer service), and DeepResearch Bench (RACE/FACT evaluation of deep research agents); Terminal-Bench 2.0/2.1 now run via the open-source [Harbor](EvaluationFrameworks/platforms.md#harbor) evaluation harness
- **Evaluation Platforms**: Galileo, Google Stax, LastMile AI, Harbor (distributed benchmark/RL-rollout harness), AWS Agent-EvalKit, Google LLM EvalKit (open-source, no-code prompt engineering and evaluation hub on Vertex AI), AWS Bedrock Evaluations (managed model/RAG/human evaluation, GA Mar 2025), and Azure AI Foundry Evaluation (quality + risk/safety evaluators)
- **OpenEnv**: BSD-3 framework packaging agent environments as isolated Docker services with a Gymnasium-style `reset`/`step`/`state` API; used for agentic RL rollouts, rubric rewards, and Inspect AI evaluation; early-stage API
- **Evaluation Tech Radar**: Adopt/Trial/Assess/Hold mapping of open-source evaluation frameworks (DeepEval, RAGAS, MLFlow) and managed platforms (Galileo, LangSmith, Bedrock Evaluations, Foundry Evaluation)

### **Context Engineering**
- **Key Challenges**: Context rot, poisoning, distraction, confusion, and clash — with empirical evidence from DeepMind, Gemini 2.5, Berkeley, Microsoft/Salesforce research
- **Memory vs. Context**: The 100:1 rule; what to keep in context vs. store in memory; four types of context
- **Management Strategies**: Offloading, reduction, retrieval, isolation, and caching; context size thresholds; phased implementation roadmap
- **Efficiency Frontier**: Deployment-aware cost-performance optimization; reuse-parameter (N) driven strategy selection; ~25% token savings; transition boundaries between retrieval and compression (Shen et al., 2026)
- **Implementation References**: Manus, Anthropic, LangGraph, and Devin approaches

### **Agent Security**
- **Security Standards**: NIST AI Risk Management Framework
- **Google Perspective**: SAIF Framework and secure AI agents approach
- **AWS Perspective**: Generative AI Security Scoping Matrix
- **Microsoft Perspective**: Agent Governance Toolkit — runtime governance with deterministic policy enforcement (YAML/OPA/Cedar), zero-trust identity, execution sandboxing, MCP Security Gateway; covers all 10 OWASP Agentic Top 10 risks
- **CSA Perspective**: Agentic AI Red Teaming Guide — 12-category adversarial testing taxonomy (authorization hijacking, checker-out-of-the-loop, hallucination exploitation, blast radius, knowledge base poisoning, multi-agent exploitation, and more) with a four-phase Preparation/Execution/Analysis/Reporting methodology
- **Risk Management**: Rogue actions, data disclosure, prompt injection, and mitigation strategies
- **Agent Identity**: Per-agent, short-lived identities for autonomous agents — Google Cloud Agent Identity (SPIFFE-based, not impersonable, with an auth manager for outbound credentials) as the worked example
- **OpenShell (NVIDIA)**: Apache-2.0 runtime for agent fleets — sandboxes governed by declared filesystem, network, and process policies, with credentials injected only at approved endpoints; early 0.1.x release line
- **Agent Sandboxing**: Isolation taxonomy spanning OS-level policy, container, microVM, and cloud-hosted tiers — grouped by architecture with a selection table: E2B, Daytona, Modal, Vercel, Cloudflare, Northflank, Fly.io Sprites, Docker, MXC, OpenShell, Agent Substrate, OpenSandbox, BoxLite, Firecracker, gVisor, Kata Containers, and more
- **Prompt Hacking Education**: Learn Prompt Hacking — open-source course covering jailbreaks, prompt injection against GPT Assistants/custom GPTs, and red team/blue team LLM defenses

### **Cost Management**
- **Token Optimization**: Model routing, prompt optimization, and caching strategies
- **Budget Controls**: Per-request budgets, alerting thresholds, and hard stops
- **Cost Monitoring**: Langfuse, Openlit, LangSmith, Braintrust cost tracking
- **Vendor Guidance**: Anthropic, OpenAI, Google, and AWS cost optimization approaches

### **19. Agent Skills Catalog**
- **Skills Catalog**: Curated catalog of open-source agent skills installable into Claude Code, Codex, Cursor, Gemini CLI, and compatible harnesses — [diagram-design](AgentSkills/catalog.md) (44 diagram types, self-contained HTML+SVG), [brag](AgentSkills/catalog.md) (one-command project launch video), [openrig](AgentSkills/catalog.md) (persistent YAML-defined multi-agent teams), [Agent-Reach](AgentSkills/catalog.md) (multi-platform internet access with zero API fees), [caveman](AgentSkills/catalog.md) (33%+ token compression proxy+skill, cited by Adobe Research and JetBrains), and [andrej-karpathy-skills](AgentSkills/catalog.md) (four LLM coding-behavior principles from Karpathy)

---

## Target Audiences

### **Architects & Technical Leaders**
- System architects designing agentic AI solutions
- Technical leaders evaluating frameworks and platforms
- Enterprise architects planning AI transformation initiatives

### **Software Engineers & Developers**
- Developers building agentic applications and workflows
- Engineers integrating AI agents into existing systems
- Full-stack developers working with AI-powered applications

### **AI/ML Engineers & Researchers**
- ML engineers implementing agent-based systems
- AI researchers exploring multi-agent architectures
- Data scientists building intelligent automation solutions

### **Platform & DevOps Teams**
- Platform engineers deploying agent infrastructure
- DevOps teams managing AI agent lifecycles
- Site reliability engineers monitoring agent systems

### **Product & Business Teams**
- Product managers defining agent capabilities
- Business analysts evaluating AI agent ROI
- Innovation teams exploring agentic AI opportunities

## Learning Paths

### **Beginner Path: Foundations**
1. **Start Here**: Introduction → Concepts → Architecture Patterns
2. **Choose Framework**: Agent Development Frameworks (start with LangChain/LangGraph)
3. **Build First Agent**: Technology Stack → Reference Architecture
4. **Learn Standards**: Industry Standards → Best Practices

### **Intermediate Path: Implementation**
1. **Deep Dive Frameworks**: Compare multiple frameworks for your use case
2. **Architecture Design**: Reference Architecture → Context Engineering
3. **Memory & State**: State & Memory Management → Agent Testing & Evaluations
4. **Production Readiness**: Agent Security → Observability → Deployment

### **Advanced Path: Production & Scale**
1. **Enterprise Patterns**: Maturity Models → Agent Security → Cost Management
2. **Operational Excellence**: Deployment → Observability → Agent Testing & Evaluations
3. **Marketplace & Ecosystem**: Agents Marketplace → Industry Standards
4. **Innovation & Research**: Latest research papers and emerging patterns

### **Specialized Paths**

**Security-Focused Path**: Agent Security → Agent Testing & Evaluations → Standards → Observability

**Research-Oriented Path**: Concepts → Reference Architecture → Agent Testing & Evaluations → State & Memory Management

**Platform Engineering Path**: Technology Stack → Deployment → Observability → Cost Management → Marketplace

## Key Features

- **Comprehensive Coverage**: Structured sections covering the entire agentic AI landscape
- **Framework Comparison**: Detailed analysis of 14+ major development frameworks
- **Production Focus**: Dedicated Production Best Practices section covering security, observability, cost, deployment, and testing
- **Industry Standards**: Coverage of emerging standards like MCP, A2A, and AGENTS.md
- **Visual Documentation**: 60+ diagrams and architectural references with meaningful naming
- **Research Integration**: Latest academic research and industry white papers
- **Vendor Perspectives**: Multi-cloud and vendor-agnostic approach
- **Community Driven**: Open source with Apache 2.0 license

## Getting Started

### **Quick Start**
1. **Explore the Structure**: Browse the 16-section navigation to understand the scope
2. **Choose Your Path**: Select a learning path based on your role and experience
3. **Start with Concepts**: Begin with foundational concepts if new to agentic AI
4. **Pick a Framework**: Choose a development framework that fits your technology stack

### **For Developers**
- Start with **Agent Development Frameworks** to choose your development approach
- Review **Reference Architecture** for implementation patterns
- Explore **Technology Stack** for platform and tooling decisions

### **For Architects**
- Begin with **Architecture and Design Patterns** for system design
- Review **Production Best Practices & Guidelines** (Security, Observability, Cost Management) for production considerations
- Study **Maturity Models** for organizational readiness assessment

### **For Researchers**
- Dive into **Concepts** and **Reference Architecture** for theoretical foundations
- Explore **Evaluation** frameworks and benchmarks
- Review **Memory Management** and **Context Engineering** for advanced topics

## Contributing

We welcome contributions from the community! This knowledge base is designed to be a living resource that evolves with the rapidly advancing field of agentic AI.

### **How to Contribute**
- **Content Updates**: Submit pull requests for new research, frameworks, or best practices
- **Framework Reviews**: Add analysis of new or updated development frameworks
- **Case Studies**: Share real-world implementation experiences and lessons learned
- **Documentation**: Improve existing content clarity and accuracy

### **Contribution Guidelines**
- Follow the established 16-section structure
- Include proper citations and references
- Maintain vendor-neutral perspective where possible
- Add visual diagrams with meaningful file names

## Disclaimer

*This knowledge base includes images, diagrams, and visual references sourced or adapted from external articles, research papers, vendor documentation, and publicly available materials. All such visuals remain the property of their respective owners and are used for educational, reference, and illustrative purposes only. Where applicable, original sources are cited or referenced, and no claim of ownership is made over third-party content.*

## License

This project is licensed under the Apache License 2.0.

## Acknowledgments

This knowledge base builds upon the incredible work of the open source community, academic researchers, and industry practitioners who continue to advance the field of agentic AI. Special thanks to all contributors and the organizations that have shared their research and insights publicly.

---

**GitHub Repository**: [https://github.com/ankurkumarz/agentic-ai-knowledge-base/](https://github.com/ankurkumarz/agentic-ai-knowledge-base/)

**Documentation Site**: [https://agentic-ai.readthedocs.io](https://agentic-ai.readthedocs.io)

## References

- [Warp Factories overview](https://docs.warp.dev/factories/): source for the Warp Factories platform page.

- [Inside OpenAI's agentic software factory](https://newsletter.pragmaticengineer.com/p/openai-software-factory): partial-access case-study ingest.

- [Building your own software factory](https://youtu.be/rnDm57Py54A?is=bkOS_zVfmSgXgxSz): Eric Zakariasson, Cursor; full-transcript workshop ingest.

- [Factory Droid CLI](https://docs.factory.ai/cli/getting-started/overview): Factory AI platform scope.
- [Introducing Devin](https://docs.devin.ai/get-started/devin-intro): Devin engineering workflows.
- [OpenHands introduction](https://docs.openhands.dev/overview/introduction): OpenHands platform components.
- [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) — Anthropic (Aug 21, 2026). Source for the AI-native SDLC playbook noted in the AgentOps & GenOps section above.

## See Also

- [Warp Factories](SoftwareAIFactory/warp-factories.md)

- [OpenAI's Agentic Software Factory](SoftwareAIFactory/openai-software-factory.md)

- [Building Your Own Software Factory](SoftwareAIFactory/building-your-own-software-factory.md)

- [Software AI Factory](SoftwareAIFactory/README.md)
- [AI-Native SDLC (Anthropic playbook)](SoftwareAIFactory/ai-native-sdlc.md) — six-stage loop from intent capture to autonomous loop closure

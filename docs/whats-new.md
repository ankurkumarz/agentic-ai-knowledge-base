# What's New

> Chronological view of knowledge base updates. Newest first.
> For the full technical audit trail see [log.md](log.md) and [ingest-log.md](ingest-log.md).

---

## 2026-12-27

- **[Agent Sandboxing](SecurityFrameworks/agent-sandboxing.md)** — Grouped sandboxes by architecture, added a selection table and more platforms, and corrected Daytona, Docker, E2B, Modal, OpenShell and Agent Substrate details. Source: [OpenShell at CNCF](https://www.cncf.io/blog/2026/11/10/welcoming-openshell-to-the-cncf-open-governance-to-secure-agentic-ai/)
- **[Factory Autonomy Maturity Model](MaturityModels/factory-autonomy.md)** — New page on a five-level, eight-pillar model for judging whether repositories are ready for autonomous software delivery. Source: [Factory whitepaper](https://factory.com/software-factory-whitepaper)
- **[Security](SecurityFrameworks/agent-sandboxing.md)** — Added Depot Sandboxes to the agent sandboxing comparison, covering isolation, network rules, snapshots and limits. Source: [Depot Sandboxes](https://depot.dev/docs/sandboxes/overview)

## 2026-12-26

- **[Architecture](Architecture/12-factor-agents.md)** — Retitled the former "12-Factor Agents" page to "Applying the Twelve-Factor App to Agent Services" and clarified that its factors come from the Twelve-Factor App, not HumanLayer's 12-Factor Agents. Source: [Issue #77](https://github.com/ankurkumarz/agentic-ai-knowledge-base/issues/77)

## 2026-12-23

- **[Design Patterns](DesignPatterns/system-theoretic-patterns.md)** — Added an overview infographic of the 12 agentic design patterns, their four categories, and GoF mappings.

## 2026-12-21

- **[Agent Harness](AgentHarness/harness-engineering.md)** — Added 12 harness patterns from Claude Code across four categories (memory/context, workflow/orchestration, tools/permissions, automation). Source: [Generative Programmer](https://generativeprogrammer.com/p/12-agentic-harness-patterns-from)
- **[Agent Harness](AgentHarness/harness-engineering.md)** — Added the Verification Pattern: PR-level verification files, five-step loop, and explore-vs-exploit tradeoff. Source: [Lethain](https://lethain.com/adopting-verification-pattern/)
- **[Reference Architecture](ReferenceArchitecture/self-learning-agents.md)** — Added the "software as its own backpropagation loop" model: fitness functions, the meat-proxy concept, and the unknown-unknowns problem. Source: [Boris Tane / Polylane](https://boristane.com/blog/self-improving-software-is-inevitable/)
- **[Software AI Factory](SoftwareAIFactory/warp-factories.md)** — Added the Warp Open Factory Spec: `factory.yaml` structure and factories-as-code rationale. Source: [Warp](https://www.warp.dev/blog/introducing-the-open-factory-spec-an-open-specification-for-software-factories)
- **[Software AI Factory](SoftwareAIFactory/ai-native-sdlc.md)** — Added Anthropic's FDE Methodology: five-phase / 13-step playbook, golden dataset, hillclimbing, and shadow mode. Source: [Anthropic](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents)
- **[Software AI Factory](SoftwareAIFactory/README.md)** — Added the light/dark/dim software factory spectrum and stop-the-line principle. Source: [MIT Technology Review](https://www.technologyreview.com/2026/12/11/1152208/why-dim-software-factories-are-the-way-forward/)
- **[Software AI Factory](SoftwareAIFactory/README.md)** — Added Port context lake (Software Engineering Daily) and Uber's supervised factory model. Source: [SED](https://softwareengineeringdaily.com/podcasts/the-rise-of-the-software-factories/)
- **[Software AI Factory](SoftwareAIFactory/building-your-own-software-factory.md)** — Added Cloudflare's internal AI engineering stack: three-layer architecture, iMARS, MCP Portal Code Mode, Backstage knowledge layer, AGENTS.md at scale, AI Code Reviewer, and Engineering Codex. Source: [Cloudflare Blog](https://blog.cloudflare.com/internal-ai-engineering-stack/)
- **[Architecture](Architecture/multi-agent-system.md)** — Added the AWS Deep Insight case study: 8-agent hierarchy, 5 production challenges, selective prompt caching, and LG Electronics 288× improvement. Source: [AWS Blog](https://aws.amazon.com/blogs/machine-learning/5-production-challenges-in-multi-agent-systems-and-how-deep-insight-solved-them/)
- **[Maturity Models](MaturityModels/agentic-engineering-levels.md)** — Added Level 7 of the 8 Levels of Agentic Engineering: Ralph loop, Dispatch pattern, local vs. cloud agents, multi-model dispatch, and CI integration. Source: [Bassim Eledath](https://www.bassimeledath.com/blog/levels-of-agentic-engineering)
- **[Agent Memory](AgentMemory/solutions.md)** — Expanded the Hindsight OSS entry: five memory types, three-method API, four-strategy retrieval, observation consolidation, decision models, and benchmark table. Source: [hindsight.ai](https://hindsight.ai/oss/)
- **[Tech Stack](AgenticTechStack/semantic-data-layer-radar.md)** — Added Timbr, PuppyGraph, DataHub, and Forrester's context layer definition to the Semantic Data Layer Radar. Sources: [Timbr](https://timbr.ai/timbr-core/ontology-based-semantic-layer/), [PuppyGraph](https://www.puppygraph.com/how-it-works), [DataHub](https://datahub.com/), [Forrester](https://www.forrester.com/blogs/the-next-evolution-of-ai-will-rely-on-context-layers/)
- **[RAG](RAG/Readme.md)** — Added Progress Agentic RAG-as-a-Service to the RAG engines list. Source: [Progress](https://www.progress.com/agentic-rag/features/rag-as-a-service)

## 2026-12-14

- **[Agent Memory](AgentMemory/knowledge-graph-memory.md)** — Added five new sections to Knowledge Graph Memory: hypergraphs, spectral graph theory, ontology standards (RDF/OWL/SKOS/JSON-LD/SPARQL), graph database landscape, and a build-your-own six-step pipeline. Source: [The Memory Layer — Safi Shamsi](raw/the-memory-layer.pdf)
- **[Agent Harness](AgentHarness/loop-engineering.md)** — Added the Loop Pattern Library: 85 loops across four categories with structural pattern table and six-primitive mapping. Source: [Forward Future Loop Library](https://signals.forwardfuture.com/loop-library/)
- **[Tech Stack](AgenticTechStack/semantic-data-layer-radar.md)** — Added JanusGraph to the Semantic Data Layer Radar and Tech Stack index. Source: [JanusGraph](https://janusgraph.org/)
- **[Tech Stack](AgenticTechStack/open-metadata.md)** — New page: OpenMetadata open-source context platform. Source: [OpenMetadata](https://open-metadata.org/)
- **[Tech Stack](AgenticTechStack/auto-ontology.md)** — New page: NVIDIA Auto Ontology. Source: [NVIDIA GitHub](https://github.com/NVIDIA/auto-ontology)

## 2026-12-08

- **[Agent Platforms](AgentPlatforms/enterprise-platforms-2026.md)** — Added Ema, an HR, IT and Finance agent platform, in a new Additional Platforms section (contributed by an Ema employee, based on vendor-published information). Source: [Ema](https://www.ema.ai/)

## 2026-11-29

- **[Security](SecurityFrameworks/agent-sandboxing.md)** — Added kosa8 under Cloud-Hosted Sandboxes with a comparison summary row. Source: [kosa8 docs](https://docs.kosa8.com/guides/secure-agents/)

## 2026-11-16

- **[Agent Platforms](AgentPlatforms/aws-agentcore.md)** — Expanded AWS AgentCore: 13-service table, Harness, Payments, Optimization, Policy, and Registry services added. Source: [AWS Bedrock AgentCore Developer Guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)

## 2026-11-03

- **[Context Engineering](ContextEngineering/neo4j-context-graph.md)** — New page: Building Context Graphs with Neo4j (create-context-graph CLI + NAMS). Sources: [neo4j-labs/create-context-graph](https://github.com/neo4j-labs/create-context-graph), [NAMS blog](https://neo4j.com/blog/genai/a-tour-of-the-neo4j-agent-memory-service-nams/)

## 2026-10-30

- **[Agent Memory](AgentMemory/knowledge-graph-memory.md)** — New page: Knowledge Graph Memory — Goldfish Problem, graph types, confidence system, GraphRAG/HybridRAG, Graphify, and neurosymbolic AI. Source: [The Memory Layer — Safi Shamsi](raw/the-memory-layer.pdf)
- **[Context Engineering](ContextEngineering/cache-engineering.md)** — New page: Cache Engineering for Agents — cache-aware scheduling, semantic caching, and cost tradeoffs. Source: [arXiv:2610.28577](https://arxiv.org/abs/2610.28577)
- **[Tech Stack](AgenticTechStack/README.md)** — Added Lightpanda headless browser to Web Search & Data Extraction and Agent Harness sandboxes. Source: [lightpanda-io/browser](https://github.com/lightpanda-io/browser)

## 2026-10-27

- **[Software AI Factory](SoftwareAIFactory/building-the-agentic-enterprise.md)** — New page: Building the Agentic Enterprise (Pantsjoha, Packt 2026) covering transformation paradox, Agency Scope Framework, AICCoE mandate, and Culture as Code. Source: raw PDF

## 2026-10-24

- **[Standards](Standards/k8s-agent-sandbox.md)** — Added Agent Substrate repository detail to the Kubernetes Agent Sandbox page. Source: [agent-substrate/substrate](https://github.com/agent-substrate/substrate)
- **[Marketplace](Marketplace/knowledge-work-plugins.md)** — New page: Anthropic Knowledge Work Plugins. Source: [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)
- **[Security](SecurityFrameworks/agent-identity.md) / [Standards](Standards/spiffe-spire.md)** — New pages: Agent Identity and SPIFFE/SPIRE. Sources: [Google Cloud Agent Identity](https://docs.cloud.google.com/iam/docs/agent-identity-overview), [spiffe.io](https://spiffe.io/)
- **[Standards](Standards/open-responses.md)** — New page: Open Responses protocol. Source: [openresponses.org](https://www.openresponses.org/)
- **[Evaluation](EvaluationFrameworks/openenv.md)** — New page: OpenEnv universal agent evaluation environment. Source: [openenv/OpenEnv](https://github.com/openenv/OpenEnv)
- **[Security](SecurityFrameworks/openshell.md)** — New page: OpenShell (NVIDIA). Source: [NVIDIA/OpenShell](https://github.com/NVIDIA/OpenShell)

## 2026-10-20

- **[Software AI Factory](SoftwareAIFactory/warp-factories.md)** — New page: Warp Factories — standing factories, foreman policy, control/execution/inference/data boundaries. Source: [docs.warp.dev/factories](https://docs.warp.dev/factories/)
- **[Software AI Factory](SoftwareAIFactory/openai-software-factory.md)** — New page: OpenAI's Agentic Software Factory (Pragmatic Engineer, partial access). Source: [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/openai-software-factory)
- **[Software AI Factory](SoftwareAIFactory/README.md)** — New section category created with README, reorganising SDLC playbooks from AgentOps.
- **[Software AI Factory](SoftwareAIFactory/factory-ai.md)** — New page: Factory AI / Droids. Source: [factory.com](https://factory.com/product/droids)
- **[Software AI Factory](SoftwareAIFactory/devin.md)** — New page: Devin (Cognition). Source: [docs.devin.ai](https://docs.devin.ai/get-started/devin-intro)
- **[Software AI Factory](SoftwareAIFactory/openhands.md)** — New page: OpenHands. Source: [docs.openhands.dev](https://docs.openhands.dev/overview/introduction)
- **[Software AI Factory](SoftwareAIFactory/building-your-own-software-factory.md)** — New page: Building Your Own Software Factory (Cursor workshop). Source: [YouTube](https://youtu.be/rnDm57Py54A)
- **[AI Coding Agents](AICodingAgents/maxwell.md)** — New page: Maxwell — the first Code Execution Model by doubleAI. Source: [heymaxwell.ai](https://heymaxwell.ai/)
- **[Concepts](Concepts/foundation-models.md)** — Added diffusion LM type and Mercury 3 to Foundation Models. Source: [Inception Labs](https://www.inceptionlabs.ai/blog/introducing-mercury-3)

## 2026-10-18

- **[RAG](RAG/chunking-strategies.md)** — New page: 8 Chunking Strategies for RAG. Source: [ByteByteGo EP229](https://blog.bytebytego.com/p/ep229-8-chunking-strategies-for-rag)

## 2026-10-10

- **[Agent Skills](AgentSkills/catalog.md)** — New section: Agent Skills Catalog with six community skill repositories. Sources: [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) and others

## 2026-09-14

- **[Agent Platforms](AgentPlatforms/agent-company-platforms.md)** — New pages: Agent Company Platforms comparison guide and [Agent Workforce SaaS Platforms](AgentPlatforms/agent-workforce-saas.md). Source: [PolsiaAI/Polsia](https://github.com/PolsiaAI/Polsia)
- **[Agent Platforms](AgentPlatforms/paperclip.md)** — New page: Paperclip agent orchestration platform. Source: [paperclip.ing](https://paperclip.ing/)

## 2026-09-13

- **[Evaluation](EvaluationFrameworks/agent-evals-design.md)** — New page: Designing Evaluations for AI Agents (Anthropic Engineering). Source: [Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- **[Benchmarks](Benchmarks/rag-benchmarks.md)** — New page: RAG Evaluation Benchmarks — seven benchmarks from Evidently AI. Source: [Evidently AI](https://www.evidentlyai.com/blog/rag-benchmarks)
- **[Evaluation](EvaluationFrameworks/llm-eval-metrics.md)** — New page: LLM App Evaluation Metrics. Source: internal metrics.csv
- **[Security](SecurityFrameworks/agentic-ai-red-teaming-guide.md)** — New page: Agentic AI Red Teaming Guide (Cloud Security Alliance). Source: [CSA](https://cloudsecurityalliance.org/artifacts/agentic-ai-red-teaming-guide)
- **[Standards](Standards/w3c-agent-protocol.md)** — New page: W3C AI Agent Protocol. Source: [W3C Community Group](https://www.w3.org/community/agentprotocol/)
- **[Standards](Standards/design-md.md)** — New page: DESIGN.md visual identity format for coding agents (Google Labs). Source: [google-labs-code/design.md](https://github.com/google-labs-code/design.md)
- **[Standards](Standards/nist-ai-agent-standards.md)** — New page: NIST AI Agent Standards Initiative. Source: [NIST](https://www.nist.gov/artificial-intelligence/ai-agent-standards-initiative)
- **[Observability](Observability/otel-genai-conventions.md)** — New page: OTel GenAI Semantic Conventions. Source: [open-telemetry/semantic-conventions-genai](https://github.com/open-telemetry/semantic-conventions-genai)
- **[Benchmarks](Benchmarks/agent-benchmarks.md)** — Added DeepSWE long-horizon software engineering benchmark. Source: [datacurve.ai](https://deepswe.datacurve.ai/)
- **[Agent Harness](AgentHarness/agent-harness.md)** — Added OpenSandbox and Opengeni sovereign AI harness entries. Sources: [open-sandbox.ai](https://open-sandbox.ai/), [opengeni.ai](https://opengeni.ai/)
- **[AI Coding Agents](AICodingAgents/ai-coding-agents.md)** — Added Gartner Magic Quadrant for Enterprise AI Coding Agents (May 2026). Source: raw PDF

## 2026-08-09

- **[Agent Platforms](AgentPlatforms/README.md)** — Added Dosu, MindStudio, OpenWorker, and OpenGeni entries. Sources: [dosu.dev](https://dosu.dev/), [mindstudio.ai](https://www.mindstudio.ai/), [openworker.com](https://openworker.com/), [opengeni.ai](https://opengeni.ai/)
- **[Frameworks](AgenticFrameworks/llamaindex.md)** — Updated LlamaIndex with Parse Gateway (smart document parser routing). Source: [LlamaIndex Blog](https://www.llamaindex.ai/blog/parse-gateway-smart-page-level-document-parser-routing)

## 2026-08-07

- **[AI Coding Agents](AICodingAgents/ai-coding-agents.md)** — Updated: Gemini CLI transitioning to Antigravity CLI. Source: [Google Developers Blog](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)
- **[Agent Platforms](AgentPlatforms/gemini-enterprise-agent-platform.md)** — Updated Gemini Enterprise Agent Platform to GA (April 22, 2026, Cloud Next '26), absorbing Agentspace. Source: [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/the-new-gemini-enterprise-one-platform-for-agent-development)
- **[AI Coding Agents](AICodingAgents/ai-coding-agents.md)** — Added Kiro as the replacement for Amazon Q Developer. Source: [AWS Blog](https://aws.amazon.com/blogs/devops/amazon-q-developer-end-of-support-announcement/)
- **[AI Coding Agents](AICodingAgents/ai-coding-agents.md)** — Added Snowflake CoCo (formerly Cortex Code). Source: [Snowflake](https://www.snowflake.com/en/product/snowflake-coco/)
- **[Agent Platforms](AgentPlatforms/databricks-genie.md)** — New page: Databricks Genie product family (Genie One, Genie Agents, Genie Code). Source: [Databricks Blog](https://www.databricks.com/blog/introducing-genie-one-genie-ontology-and-genie-agents)
- **[Reference Architecture](ReferenceArchitecture/self-learning-agents.md)** — New page: FreePHDLabor multi-agent self-evolving framework. Source: [freephdlabor.github.io](https://freephdlabor.github.io/)
- **[Agent Platforms](AgentPlatforms/lifeos.md)** — New page: LifeOS (Daniel Miessler). Source: [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS)
- **[Security](SecurityFrameworks/learn-prompt-hacking.md)** — New page: Learn Prompt Hacking. Source: [TrustAI-laboratory/Learn-Prompt-Hacking](https://github.com/TrustAI-laboratory/Learn-Prompt-Hacking)
- **[Agent Platforms](AgentPlatforms/discovery-loop.md)** — New page: Discovery Loop. Source: [discoveryloop.com](https://www.discoveryloop.com/)

## 2026-07-23

- **[Evaluation](EvaluationFrameworks/tech-radar.md)** — New page: Evaluation Tech Radar covering AWS Bedrock Evaluations, Azure AI Foundry Evaluation, and Google LLM EvalKit. Sources: [AWS](https://aws.amazon.com/bedrock/evaluations/), [Microsoft](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app), [Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/introducing-llm-evalkit)

## 2026-07-13

- **[Security](SecurityFrameworks/agent-sandboxing.md)** — Added Kubernetes Agent Sandbox and Docker Sandboxes to agent sandboxing. Sources: [agent-sandbox.sigs.k8s.io](https://agent-sandbox.sigs.k8s.io/), [Docker](https://www.docker.com/products/docker-sandboxes/)
- **[Maturity Models](MaturityModels/gartner.md)** — Added Gartner Emerging Market Quadrant for No-Code Agent Builders (May 2026). Source: Gartner report 850246

## 2026-07-10

- **[Agent Memory](AgentMemory/functional-tiers.md)** — Added AWS Agent Memory Systems module: working memory, episodic, semantic, and procedural memory patterns with AgentCore mapping. Source: [AWS Marketplace Module 7](raw/awsmp-building-agentic-systems-module-7.pdf)

## 2026-07-06

- **[Evaluation](EvaluationFrameworks/platforms.md) / [Security](SecurityFrameworks/agent-sandboxing.md)** — Added Harbor Framework and LangSmith Sandboxes. Sources: [harborframework.com](https://www.harborframework.com), [LangSmith](https://www.langchain.com/langsmith/)

## 2026-07-05

- **[Workflow Builders](WorkflowBuilders/orchestration.md)** — Added Kestra declarative agentic orchestration platform. Source: [kestra.io](https://kestra.io)

## 2026-06-30

- **[Agent Memory](AgentMemory/solutions.md)** — Updated memory solutions radar with Anthropic, Salesforce, Cloudflare, MindsDB, and framework-native memory entries. Source: multi-source research
- **[Tech Stack](AgenticTechStack/semantic-data-layer-radar.md)** — New page: Semantic Data Layer Technology Radar. Source: research synthesis
- **[Evaluation](EvaluationFrameworks/platforms.md)** — Added Gartner AI Evaluation and Observability Platforms (AEOPs) entry. Source: Gartner

## 2026-06-27

- **[Workflow Builders](WorkflowBuilders/open-source.md)** — Added ByteChef open-source workflow automation. Source: [bytechef.io](https://www.bytechef.io/)
- **[Architecture](Architecture/multi-agent-system.md)** — Added Google Cloud multi-tenant agentic AI system architecture. Source: [Google Cloud docs](https://docs.cloud.google.com/architecture/multi-tenant-agentic-ai-system)
- **[Frameworks](AgenticFrameworks/eve.md)** — New page: Eve (Vercel) agent framework. Source: [vercel/eve](https://github.com/vercel/eve)
- **[Security](SecurityFrameworks/agent-sandboxing.md)** — Added AWS Lambda MicroVMs to agent sandboxing. Source: [AWS docs](https://docs.aws.amazon.com/lambda/latest/dg/lambda-microvms-guide.html)
- **[Evaluation](EvaluationFrameworks/platforms.md)** — Added AWS Agent-EvalKit. Source: [AWS Blog](https://aws.amazon.com/blogs/machine-learning/evaluate-ai-agents-systematically-with-agent-evalkit/)
- **[AgentOps](AgentOps/README.md)** — Added AWS AgentOps four-pillar framework. Source: [AWS Blog](https://aws.amazon.com/blogs/machine-learning/agentops-operationalize-agentic-ai-at-scale-with-amazon-bedrock-agentcore/)
- **[Prompt Engineering](PromptEngineering/gepa.md)** — New page: GEPA (Genetic-Pareto evolutionary prompt optimisation). Source: [gepa-ai.github.io](https://gepa-ai.github.io/gepa/)
- **[Agent Harness](AgentHarness/harness-optimization.md)** — Added Databricks Omnigent meta-harness. Source: [Databricks Blog](https://www.databricks.com/blog/introducing-omnigent-meta-harness-combine-control-and-share-your-agents)
- **[Standards](Standards/k8s-agent-sandbox.md)** — Added GKE Agent Sandbox GA and Agent Substrate. Source: [Google Cloud Blog](https://cloud.google.com/blog/products/containers-kubernetes/bringing-you-agent-sandbox-on-gke-and-agent-substrate)

## 2026-06-22

- **[AgentOps](AgentOps/kagent.md)** — New pages: [kagent (CNCF)](AgentOps/kagent.md), [Agentic Ops Framework (AOF)](AgentOps/agentic-ops-framework.md), and [KAOS](AgentOps/kaos.md) Kubernetes-native agent orchestration. Source: [kagent.dev](https://kagent.dev/)
- **[Standards](Standards/k8s-agent-sandbox.md)** — New page: Kubernetes Agent Sandbox specification. Source: [agent-sandbox.sigs.k8s.io](https://agent-sandbox.sigs.k8s.io/)

## 2026-06-21

- **[Standards](Standards/agent-client-protocol.md)** — New page: Agent Client Protocol (ACP). Source: [agentclientprotocol.com](https://agentclientprotocol.com/)

## 2026-06-17

- **[Agent Harness](AgentHarness/loop-engineering.md)** — New page: Loop Engineering — agent control loops, primitives, and patterns. Source: [Addy Osmani](https://addyosmani.com/blog/loop-engineering/)
- **[Design Patterns](DesignPatterns/event-driven-patterns.md)** — New page: Event-Driven Design Patterns for Agents (Confluent). Source: local PDF
- **[Security](SecurityFrameworks/agentic-ai-red-teaming-guide.md)** — New page: Agentic AI Red Teaming Guide and new [CSA Standards](Standards/csa.md) page. Source: [CSA](https://cloudsecurityalliance.org/artifacts/agentic-ai-red-teaming-guide)

## 2026-06-14

- **[Standards](Standards/open-knowledge-format.md)** — New page: Open Knowledge Format (OKF) v0.1. Source: [Google Cloud Blog](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing)
- **[Benchmarks](Benchmarks/agent-benchmarks.md)** — Added DeepResearch Bench (DRB). Source: [deepresearch-bench.github.io](https://deepresearch-bench.github.io/)

## 2026-06-04

- **[Agent Platforms](AgentPlatforms/microsoft-fabric-databases-2026.md)** — New page: Microsoft Build 2026 — Fabric & Databases for agentic apps. Source: [Azure Blog](https://azure.microsoft.com/en-us/blog/microsoft-build-2026-building-agentic-apps-with-microsoft-fabric-and-microsoft-databases/)

## 2026-06-02

- **[Workflow Builders](WorkflowBuilders/claude-orchestration-guide.md)** — New pages: Claude Code Orchestration Primitives Decision Guide and [Dynamic Workflows](WorkflowBuilders/dynamic-workflows.md). Source: [Claude Code docs](https://code.claude.com/docs/en/agents)
- **[RAG](RAG/search-as-code.md)** — New page: Rethinking Search as Code Generation (Perplexity AI Research). Source: [Perplexity Research](https://research.perplexity.ai/articles/rethinking-search-as-code-generation)
- **[Evaluation](EvaluationFrameworks/llm-frameworks.md)** — Added microsoft/agentpex to evaluation frameworks. Source: [GitHub](https://github.com/microsoft/agentpex)
- **[Agent Harness](AgentHarness/harness-self-evolution.md)** — New page: Harness Self-Evolution — disentangling update vs. benefit in self-evolving agents. Source: [arXiv:2605.30621](https://arxiv.org/abs/2605.30621)
- **[Benchmarks](Benchmarks/agent-benchmarks.md)** — Added LongMemEval (ICLR 2025) and LongMemEval-V2. Source: [xiaowu0162.github.io](https://xiaowu0162.github.io/long-mem-eval/)

## 2026-06-01

- **[Context Engineering](ContextEngineering/efficiency-frontier.md)** — New page: The Efficiency Frontier — cost-performance framework for LLM context management. Source: [arXiv:2605.23071](https://arxiv.org/abs/2605.23071)
- **[Prompt Engineering](PromptEngineering/skillopt.md)** — New page: SkillOpt — Microsoft's self-evolving agent skills framework. Source: [microsoft.github.io/SkillOpt](https://microsoft.github.io/SkillOpt/)
- **[Agent Platforms](AgentPlatforms/saas-platforms.md)** — Added Hyperagent SaaS platform entry. Source: [hyperagent.com](https://www.hyperagent.com/)

## 2026-05-31

- **[Security](SecurityFrameworks/skill-scanners.md)** — New page: Skill Security Scanners (Cisco AI Defense skill-scanner + NVIDIA skillspector). Source: multi-source
- **[Standards](Standards/skills.md)** — Added provider skills repositories from Anthropic, Google, Microsoft, OpenAI, AWS, Cloudflare, and Vercel. Source: multi-source

## 2026-05-30

- **[Agent Harness](AgentHarness/llm-harness-survey.md)** — Updated LLM Harness Survey with arXiv:2605.29682. Source: [arxiv.org](https://arxiv.org/pdf/2605.29682)
- **[Benchmarks](Benchmarks/agent-benchmarks.md)** — Added ALE-Bench (Sakana AI). Source: [sakanaai.github.io](https://sakanaai.github.io/ALE-Bench-Leaderboard/)

## 2026-05-29

- **[Agent Harness](AgentHarness/llm-harness-survey.md)** — New page: LLM Harness Survey & Taxonomy (OpenReview/TMLR 2026). Source: [picrew.github.io/LLM-Harness](https://picrew.github.io/LLM-Harness/)
- **[Frameworks](AgenticFrameworks/flue.md)** — New page: Flue agent framework. Source: [flueframework.com](https://flueframework.com/)
- **[Benchmarks](Benchmarks/agent-benchmarks.md)** — Added OSWorld-Verified, SWE-bench Pro, Terminal-Bench 2.1, Finance Agent v2, Humanity's Last Exam. Source: multi-source

## 2026-05-28

- **[Agent Harness](AgentHarness/harness-optimization.md)** — New page: Harness Optimization — meta-harness end-to-end optimisation (arXiv:2603.28052). Source: [arXiv](https://arxiv.org/abs/2603.28052)

## 2026-05-27

- **[Security](SecurityFrameworks/agent-sandboxing.md)** — New page: Agent Sandboxing — E2B, Daytona, Modal, Firecracker, gVisor, Kata Containers, nsjail. Source: web research

## 2026-05-26

- **[Security](SecurityFrameworks/anthropic-sandbox-runtime.md)** — Added Anthropic Sandbox Runtime. Source: [anthropic-experimental/sandbox-runtime](https://github.com/anthropic-experimental/sandbox-runtime)

## 2026-05-24

- **[Workflow Builders](WorkflowBuilders/orchestration.md)** — Added Temporal durable workflow orchestration. Source: [temporal.io](https://temporal.io/ai/agentic-ai)
- **[Agent Memory](AgentMemory/solutions.md)** — Added Maximem (Synap + Vity), LanceDB, Cognee, Honcho, Hindsight, Holographic, RetainDB, ByteRover to memory solutions radar. Source: multi-source
- **[Concepts](Concepts/ai-predictions-2026.md)** — New page: You.com 2026 AI Predictions Whitepaper. Source: [you.com](https://you.com/resources/2026-ai-predictions)
- **[Agent Platforms](AgentPlatforms/openhuman.md)** — New page: OpenHuman (TinyHumans AI). Source: [tinyhumans.ai](https://tinyhumans.ai/openhuman)

## 2026-05-23

- **[Agent Harness](AgentHarness/code-as-agent-harness.md)** — New page: Code as Agent Harness (arXiv:2605.18747) — executable, verifiable, stateful agent systems. Source: [arXiv](https://arxiv.org/abs/2605.18747)
- **[Marketplace](Marketplace/google-cloud-marketplace.md)** — New pages: [Google Cloud Agent Gallery](Marketplace/google-cloud-marketplace.md) and [Anthropic Marketplace Presence](Marketplace/anthropic-marketplace.md). Source: [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/partner-built-agents-available-in-gemini-enterprise)
- **[Standards](Standards/skills.md)** — New page: Agent Skills / SKILLS.md. Source: [Anthropic](https://claude.com/blog/skills)

## 2026-05-22

- **[Standards](Standards/aidlc.md)** — New page: AIDLC Workflows (AWS Labs v0.1.8). Source: [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows)
- **[Standards](Standards/openspec.md)** — Full rewrite: OpenSpec (Fission AI v1.3.1). Source: [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)
- **[Agent Platforms](AgentPlatforms/claude-managed-agents.md)** — New page: Claude Managed Agents — memory and dreaming for self-learning agents. Source: [YouTube / Anthropic](https://youtu.be/RtywqDFBYnQ)

## 2026-05-21

- **[Security](SecurityFrameworks/agent-governance-toolkit.md)** — New page: Microsoft Agent Governance Toolkit. Source: [microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit)

## 2026-05-20

- **[Agent Platforms](AgentPlatforms/enterprise-platforms-2026.md)** — New page: Best Enterprise Agentic AI Platforms for 2026. Source: [MarkTechPost](https://www.marktechpost.com/2026/05/19/best-enterprise-level-agentic-ai-platforms-for-2026/)

## 2026-05-18

- **[AI Coding Agents](AICodingAgents/ai-coding-agents.md)** — Added pi.dev, opencode.ai, Goose, Cline, ChatGPT Codex, Gemini CLI, Devin, Kiro, Factory AI, Warp, and IBM Bob to the coding agents overview. Source: multi-source

## 2026-05-17

- **[Agent Platforms](AgentPlatforms/openclaw.md)** — New pages: [OpenClaw](AgentPlatforms/openclaw.md) and [Hermes Agent (Nous Research)](AgentPlatforms/hermes-agent.md). Sources: [openclaw.ai](https://openclaw.ai/), [nousresearch.com](https://hermes-agent.nousresearch.com/)
- **[Tech Stack](AgenticTechStack/thoughtworks-radar-vol34.md)** — New page: Thoughtworks Technology Radar Vol. 34 (Apr 2026) — Agentic AI focus. Source: PDF upload
- **[Design Patterns](DesignPatterns/openai-patterns.md)** — Major update: OpenAI Practical Guide to Building Agents. Source: PDF upload
- **[Design Patterns](DesignPatterns/arsanjani-patterns.md)** — New page: Agentic Architectural Patterns (Arsanjani & Bustos, Packt 2026). Source: local file
- **[Maturity Models](MaturityModels/arsanjani-genai-maturity.md)** — New page: Arsanjani GenAI Maturity Model. Source: local file
- **[Maturity Models](MaturityModels/agentic-engineering-levels.md)** — New page: 8 Levels of Agentic Engineering (Bassim Eledath). Source: URL fetch

## 2026-05-12

- **[Agent Memory](AgentMemory/functional-tiers.md)** — Full rewrite of Functional Memory Tiers using CoALA cognitive architecture framework. Source: [arXiv:2309.02427](https://arxiv.org/abs/2309.02427)
- **[Agent Memory](AgentMemory/solutions.md)** — New page: Memory Solutions & Technology Radar (Mem0, Graphiti/Zep, AWS AgentCore Memory, Letta/MemGPT, and others). Source: research synthesis

## 2026-05-10

- **[Agent Harness](AgentHarness/agent-harness.md)** — New pages: [Agent Harness overview](AgentHarness/agent-harness.md) and [Harness Engineering](AgentHarness/harness-engineering.md). Sources: LangChain, OpenAI, Martin Fowler
- **[Architecture](Architecture/multi-agent-system.md)** — Extended Multi-Agent Systems with Mastering Multi-Agent Systems eBook. Source: raw PDF
- **[Frameworks](AgenticFrameworks/mastra.md)** — New page: Mastra agent framework. Source: raw PDF

## 2026-04-30

- **[Architecture](Architecture/multi-agent-system.md) / [Platforms](AgentPlatforms/aws-agentcore.md)** — Extended multi-agent system design with AWS Marketplace Module 4 (A2A, deployment, security, observability). Source: raw PDF
- **[Context Engineering](ContextEngineering/context-graph.md)** — Rewrote Context Graph page with Foundation Capital research and arXiv:2406.11160v3. Source: URL fetch
- **[Agent Platforms](AgentPlatforms/gemini-enterprise-agent-platform.md)** — Added Gemini Enterprise Agent Platform introduction. Source: Google Cloud Blog

## 2026-04-28

- **[Context Engineering](ContextEngineering/challenges.md)** — Full rewrite of all six context engineering pages from Lance Martin's Context Engineering Meetup deck. Source: raw PPTX

## 2026-04-27

- **Multiple sections** — Bulk update from internal Agentic AI Knowledge Base 2026 draft (AgentMemory, Frameworks, Benchmarks, Evaluation, and 17+ more files). Source: raw DOCX

## 2025-12-04

- **[Concepts](Concepts/ai-engineering.md) / [Evaluation](EvaluationFrameworks/ai-as-judge.md) / [Architecture](ReferenceArchitecture/ai-engineering-architecture.md)** — New pages from AI Engineering (Chip Huyen, O'Reilly): AI Engineering overview, AI-as-a-Judge, and AI Engineering Reference Architecture. Source: [AI Engineering, O'Reilly](raw/AIEngineering.pdf)

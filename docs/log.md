# Directory Update Log

> OKF-conformant log (§7). Full ingest details remain in [ingest-log.md](ingest-log.md).

## 2026-12-27

* **Update**: [Agent sandbox landscape, vendor documentation] → SecurityFrameworks, Standards, index — https://docs.e2b.dev/
  * Extended: `docs/SecurityFrameworks/agent-sandboxing.md`
  * Extended: `docs/SecurityFrameworks/openshell.md`
  * Extended: `docs/Standards/k8s-agent-sandbox.md`

* **Ingest**: [Software Factory: An Autonomy Maturity Model for the Enterprise — Factory] → MaturityModels, SoftwareAIFactory, ProductionBestPractices, Observability, SecurityFrameworks, EvaluationFrameworks, AgentOps, AgentHarness — https://factory.com/software-factory-whitepaper
  * Created: `docs/MaturityModels/factory-autonomy.md`
  * Extended: `docs/MaturityModels/README.md`
  * Extended: `docs/MaturityModels/agentic-engineering-levels.md`
  * Extended: `docs/SoftwareAIFactory/factory-ai.md`
  * Extended: `docs/SoftwareAIFactory/README.md`
  * Extended: `docs/ProductionBestPractices/testing-evaluations.md`
  * Extended: `docs/ProductionBestPractices/deployment.md`
  * Extended: `docs/ProductionBestPractices/security.md`
  * Extended: `docs/ProductionBestPractices/observability.md`
  * Extended: `docs/ProductionBestPractices/cost-management.md`
  * Extended: `docs/Observability/Readme.md`
  * Extended: `docs/SecurityFrameworks/Readme.md`
  * Extended: `docs/EvaluationFrameworks/Readme.md`
  * Extended: `docs/AgentOps/README.md`
  * Extended: `docs/AgentHarness/harness-engineering.md`
  * Extended: `docs/index.md`
  * Extended: `mkdocs.yml`

* **Update**: [Depot Sandboxes documentation] → SecurityFrameworks — https://depot.dev/docs/sandboxes/overview
  * Extended: `docs/SecurityFrameworks/agent-sandboxing.md` (Added Depot Sandboxes under Cloud-Hosted Sandboxes, a Comparison Summary row and References)

## 2026-12-26

* **Update**: [Twelve-Factor App attribution fix] → Architecture — https://github.com/ankurkumarz/agentic-ai-knowledge-base/issues/77
  * Extended: `docs/Architecture/12-factor-agents.md` (Retitled; attributed the twelve factors to the Twelve-Factor App and distinguished HumanLayer's 12-Factor Agents)

## 2026-12-25

* **Update**: Broken image repair → PromptEngineering, AgenticFrameworks, AIGovernance, AgentMemory, AgentPlatforms, ReferenceArchitecture — git history
  * Extended: `docs/assets/images/` (restored five figures deleted in commit e33ac00)
  * Extended: four pages (replaced six never-committed image embeds with source links)

## 2026-12-23

* **Update**: [Agentic AI Design Patterns infographic] → DesignPatterns — user-provided image
  * Created: `docs/assets/images/design-patterns-adp-overview.png`
  * Extended: `docs/DesignPatterns/system-theoretic-patterns.md` (Added overview infographic of the 12 patterns, categories, and GoF mappings)

## 2026-12-21

* **Ingest**: [12 Agentic Harness Patterns from Claude Code — Generative Programmer] → AgentHarness — https://generativeprogrammer.com/p/12-agentic-harness-patterns-from
  * Extended: `docs/AgentHarness/harness-engineering.md` (Added 12-pattern section in four categories: memory/context, workflow/orchestration, tools/permissions, automation)

* **Ingest**: [Adopting the Verification Pattern — Lethain] → AgentHarness — https://lethain.com/adopting-verification-pattern/
  * Extended: `docs/AgentHarness/harness-engineering.md` (Added Verification Pattern section: PR-level verification files, five-step loop, explore-vs-exploit tradeoff)

* **Ingest**: [Self-improving software is inevitable — Boris Tane, Polylane] → ReferenceArchitecture — https://boristane.com/blog/self-improving-software-is-inevitable/
  * Extended: `docs/ReferenceArchitecture/self-learning-agents.md` (Added Software as Its Own Backpropagation Loop section: meat proxy concept, fitness functions table, unknown-unknowns problem, forward/backprop analogy)

* **Ingest**: [Warp: Open Factory Spec] → SoftwareAIFactory — https://www.warp.dev/blog/introducing-the-open-factory-spec-an-open-specification-for-software-factories
  * Extended: `docs/SoftwareAIFactory/warp-factories.md` (Added Open Factory Spec section: factory.yaml structure, factories-as-code rationale)

* **Ingest**: [Anthropic FDE Methodology — How Anthropic's Engineers Turn Ideas into AI Agents] → SoftwareAIFactory — https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents
  * Extended: `docs/SoftwareAIFactory/ai-native-sdlc.md` (Added FDE Methodology section: five-phase/13-step playbook, agent-shaped checklist, golden dataset, hillclimbing, shadow mode)
  * Extended: `docs/SoftwareAIFactory/README.md` (Added row to Playbooks table; added to References)

* **Ingest**: [MIT Technology Review: Why Dim Software Factories Are the Way Forward] → SoftwareAIFactory — https://www.technologyreview.com/2026/12/11/1152208/why-dim-software-factories-are-the-way-forward/
  * Extended: `docs/SoftwareAIFactory/README.md` (Added Industry Perspectives section: light/dark/dim spectrum, stop-the-line principle)

* **Ingest**: [SED: The Rise of Software Factories; Uber's Approach to Running a Software Factory] → SoftwareAIFactory — https://softwareengineeringdaily.com/podcasts/the-rise-of-the-software-factories/ + https://softwareengineeringdaily.com/podcasts/ubers-approach-to-running-a-software-factory/
  * Extended: `docs/SoftwareAIFactory/README.md` (Added Port context lake and Uber supervised factory summaries to Industry Perspectives)

* **Ingest**: [Cloudflare: Internal AI Engineering Stack] → SoftwareAIFactory — https://blog.cloudflare.com/internal-ai-engineering-stack/
  * Extended: `docs/SoftwareAIFactory/building-your-own-software-factory.md` (Added Cloudflare case study: three-layer architecture, iMARS, MCP Portal Code Mode, Backstage knowledge layer, AGENTS.md at scale, AI Code Reviewer, Engineering Codex)

* **Ingest**: [AWS: 5 Production Challenges in Multi-Agent Systems — Deep Insight] → Architecture — https://aws.amazon.com/blogs/machine-learning/5-production-challenges-in-multi-agent-systems-and-how-deep-insight-solved-them/
  * Extended: `docs/Architecture/multi-agent-system.md` (Added Deep Insight section: 8-agent hierarchy, 5 challenges, selective prompt caching, LG Electronics 288× improvement)
  * Extended: `docs/AllThingsAWS/README.md` (Added Deep Insight hub row)

* **Ingest**: [The 8 Levels of Agentic Engineering — Bassim Eledath (updated)] → MaturityModels — https://www.bassimeledath.com/blog/levels-of-agentic-engineering
  * Extended: `docs/MaturityModels/agentic-engineering-levels.md` (Added Level 7 in Depth section: Ralph loop, Dispatch pattern, local vs. cloud agents, multi-model dispatch, CI integration)

* **Ingest**: [Hindsight OSS Docs — hindsight.ai] → AgentMemory — https://hindsight.ai/oss/
  * Extended: `docs/AgentMemory/solutions.md` (Expanded Hindsight entry: five memory types, three-method API, four-strategy retrieval, observation consolidation, Pages, decision models, benchmark table, deployment options)

* **Ingest**: [Timbr: Ontology-Based Semantic Layer] → AgenticTechStack — https://timbr.ai/timbr-core/ontology-based-semantic-layer/
  * Extended: `docs/AgenticTechStack/semantic-data-layer-radar.md` (Added Timbr to Semantic Knowledge Stack and Radar Summary Table)

* **Ingest**: [PuppyGraph: How It Works] → AgenticTechStack — https://www.puppygraph.com/how-it-works
  * Extended: `docs/AgenticTechStack/semantic-data-layer-radar.md` (Added PuppyGraph to Semantic Knowledge Stack and Radar Summary Table)

* **Ingest**: [DataHub: AI & Data Context Management Platform] → AgenticTechStack — https://datahub.com/
  * Extended: `docs/AgenticTechStack/semantic-data-layer-radar.md` (Added DataHub to Semantic Knowledge Stack and Radar Summary Table)

* **Ingest**: [Forrester: The Next Evolution of AI Will Rely on Context Layers] → AgenticTechStack — https://www.forrester.com/blogs/the-next-evolution-of-ai-will-rely-on-context-layers/
  * Extended: `docs/AgenticTechStack/semantic-data-layer-radar.md` (Added Forrester Context Layer definition and two-subcategory market view section)

* **Ingest**: [Progress Agentic RAG-as-a-Service] → RAG — https://www.progress.com/agentic-rag/features/rag-as-a-service
  * Extended: `docs/RAG/Readme.md` (Added Progress Agentic RAG to RAG Engines list)

## 2026-12-14

* **Update**: [The Memory Layer — Safi Shamsi (2026)] → AgentMemory, ProductionBestPractices — raw/the-memory-layer.pdf
  * Extended: `docs/AgentMemory/knowledge-graph-memory.md` (Added five new sections not present in prior ingest: Hypergraphs with incidence matrix / HGNN / XGI tools / simplicial complexes; Spectral Graph Theory with Laplacian / Fiedler vector / PageRank-as-eigenvector; Ontology Standards covering RDF / OWL / SKOS / JSON-LD / SPARQL / Schema.org / FHIR / Wikidata; Graph Database Landscape with eight databases mapped to "walls" + benchmark table; Build-Your-Own-Memory-Layer six-step pipeline with common mistakes; updated See Also and References)
  * Extended: `docs/ProductionBestPractices/state-memory.md` (Added two rows to Best Practices table: confidence-firewall for graph edges, graph database selection path)

* **Ingest**: [Loop Library — Forward Future] → AgentHarness — https://signals.forwardfuture.com/loop-library/
  * Extended: `docs/AgentHarness/loop-engineering.md` (Added Loop Pattern Library section: 85 loops across 4 categories, structural pattern table, notable loop designs, six-primitive mapping table; added reference)
  * Extended: `docs/index.md` (Updated Loop Engineering bullet with Loop Library details)

* **Ingest**: [JanusGraph] → AgenticTechStack — https://janusgraph.org/
  * Extended: `docs/AgenticTechStack/semantic-data-layer-radar.md` (Added JanusGraph to Semantic Knowledge Stack table and Radar Summary Table; added reference)
  * Extended: `docs/AgenticTechStack/README.md` (Added Graph Databases section with JanusGraph entry; added reference)

* **Ingest**: [OpenMetadata] → AgenticTechStack — https://open-metadata.org/
  * Created: `docs/AgenticTechStack/open-metadata.md`
  * Extended: `docs/AgenticTechStack/semantic-data-layer-radar.md` (Added OpenMetadata to Semantic Knowledge Stack table and Radar Summary Table; added reference)
  * Extended: `docs/index.md` (Added OpenMetadata bullet to Section 6)
  * Extended: `mkdocs.yml` (Added 5.1.3 nav entry)

* **Ingest**: [NVIDIA Auto Ontology — GitHub] → AgenticTechStack — https://github.com/NVIDIA/auto-ontology
  * Created: `docs/AgenticTechStack/auto-ontology.md`
  * Extended: `docs/AgenticTechStack/semantic-data-layer-radar.md` (Added NVIDIA Auto Ontology to Semantic Knowledge Stack table and Radar Summary Table; added reference)
  * Extended: `docs/index.md` (Added NVIDIA Auto Ontology bullet to Section 6)
  * Extended: `mkdocs.yml` (Added 5.1.4 nav entry)

## 2026-12-08

* **Update**: [Ema vendor documentation] → AgentPlatforms - https://www.ema.ai/
  * Extended: `docs/AgentPlatforms/enterprise-platforms-2026.md` (Added Additional Platforms section with Ema entry; Quick Reference and Selection Guide rows; vendor references)

## 2026-11-29

* **Update**: [kosa8 documentation] → SecurityFrameworks — https://docs.kosa8.com/guides/secure-agents/
  * Extended: `docs/SecurityFrameworks/agent-sandboxing.md` (Added kosa8 under Cloud-Hosted Sandboxes, a Comparison Summary row and References)

## 2026-11-16

* **Ingest**: [Amazon Bedrock AgentCore Developer Guide] → AgentPlatforms, AllThingsAWS — https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html
  * Extended: `docs/AgentPlatforms/aws-agentcore.md` (Added Harness, Payments, Optimization, Policy, Registry services; restructured Core Services as 13-service table; replaced Key Features with Key Capabilities by Theme; updated References)
  * Extended: `docs/AllThingsAWS/README.md` (Added hub rows for AgentCore Harness, Payments, Optimization, Policy, AWS Agent Registry)

## 2026-11-03

* **Creation**: [Building Context Graphs with Neo4j] → ContextEngineering
  * Created: `docs/ContextEngineering/neo4j-context-graph.md` (separated from context-graph.md: create-context-graph CLI + NAMS)
  * Extended: `docs/ContextEngineering/context-graph.md` (Part 3 removed; cross-link to new page added)
  * Extended: `mkdocs.yml` (8.3.1 entry added)

* **Ingest**: [Neo4j create-context-graph (GitHub)] → ContextEngineering — https://github.com/neo4j-labs/create-context-graph
  * Extended: `docs/ContextEngineering/context-graph.md` (Part 3: Neo4j scaffolding tool — three-memory-type architecture, 8 agent frameworks, 27 domains, SaaS connectors, NAMS backend, MCP integration)

* **Ingest**: [A Tour of the Neo4j Agent Memory Service (NAMS)] → ContextEngineering, AgentMemory — https://neo4j.com/blog/genai/a-tour-of-the-neo4j-agent-memory-service-nams/
  * Extended: `docs/ContextEngineering/context-graph.md` (NAMS subsection: three-memory-type graph, background compression pipeline, console tabs, HITL entity resolution, ontology management, platform integrations)

## 2026-10-30

* **Ingest**: [The Memory Layer — Safi Shamsi (2026)] → AgentMemory, RAG — the-memory-layer (PDF attachment)
  * Created: `docs/AgentMemory/knowledge-graph-memory.md` (new page: Goldfish Problem, graph types, confidence system, GraphRAG/HybridRAG, Graphify, neurosymbolic AI, multi-agent graphs, future of machine memory)
  * Extended: `docs/AgentMemory/ltm-strategies.md` (Knowledge Graphs section — Graphify reference, compression insight, link to new page; added book to References and See Also)
  * Extended: `docs/AgentMemory/README.md` (See Also — link to knowledge-graph-memory.md)
  * Extended: `docs/RAG/Readme.md` (Graph RAG and HybridRAG section — GraphRAG, LightRAG, HybridRAG α-blend formula, structural blindness of pure vector RAG; link to new page; added book to References)
  * Extended: `mkdocs.yml` (9.6 entry for knowledge-graph-memory.md; renumbered 9.7 for overview)

* **Ingest**: [Cache Engineering for Agents — Fu et al., arXiv:2610.28577] → ContextEngineering — https://arxiv.org/abs/2610.28577
  * Created: `docs/ContextEngineering/cache-engineering.md`
  * Extended: `docs/ContextEngineering/strategies.md` (Strategy 5a: Cache Engineering; updated Strategy Comparison table; added See Also and References entries)

## 2026-10-30

* **Ingest**: [Lightpanda headless browser] → AgenticTechStack, AgentHarness — https://github.com/lightpanda-io/browser
  * Extended: `docs/AgenticTechStack/README.md` (Web Search and Data Extraction section — Lightpanda entry)
  * Extended: `docs/AgentHarness/agent-harness.md` (Sandboxes section — Lightpanda as lightweight CDP/MCP browser for agent harnesses)

## 2026-10-27

* **Ingest**: [Building the Agentic Enterprise — Pantsjoha, Packt 2026] → SoftwareAIFactory, Architecture, AgentOps, ProductionBestPractices, AIGovernance, ContextEngineering, AllThingsGoogle — `raw/9781807604455_Watermark_Ebook 1.pdf`
  * Created: `docs/SoftwareAIFactory/building-the-agentic-enterprise.md`
  * Extended: `docs/Architecture/multi-agent-system.md` (Multi-Agent Design Principles: Three Cs, decision heuristic, orchestration maturity model, runaway autonomy failure modes, orchestration vs choreography)
  * Extended: `docs/ProductionBestPractices/testing-evaluations.md` (AgentOps/EvalOps discipline, Evaluation Pyramid, adversarial gate, HITL scaling, saturation ceiling)
  * Extended: `docs/ProductionBestPractices/deployment.md` (governance stage gates, Agent Runtime vs Cloud Run, shadow/canary, AI-BOM, five-layer inference pricing)
  * Extended: `docs/ProductionBestPractices/security.md` (Concentric Security Model, Workload Identity Federation, Least Agency, OWASP mapping, MCP threat model)
  * Extended: `docs/ProductionBestPractices/state-memory.md` (four-tier memory hierarchy ADK mapping, schema migration Day 2, graceful amnesia, hydration/dehydration, session-rewind)
  * Extended: `docs/ProductionBestPractices/context-engineering.md` (context-as-moat, prompting vs context engineering, context quality dimensions, RAG vs tools decision)
  * Extended: `docs/AIGovernance/governance-strategy.md` (transformation paradox, agentic maturity stages, Agency Scope Framework, AICCoE mandate, Culture as Code, transformation anti-patterns)
  * Extended: `docs/AllThingsGoogle/README.md` (hub row for Building the Agentic Enterprise)
  * Extended: `docs/index.md` (SoftwareAIFactory bullet for the field guide)
  * Extended: `mkdocs.yml` (4b.9 entry)

## 2026-10-24

* **Ingest**: Agent Substrate (GitHub README) — https://github.com/agent-substrate/substrate → Standards, index — https://github.com/agent-substrate/substrate
  * Extended: `docs/Standards/k8s-agent-sandbox.md` (Agent Substrate repository detail, See Also, References)

* **Ingest**: knowledge-work-plugins (Anthropic) — https://github.com/anthropics/knowledge-work-plugins → Marketplace, AllThingsAnthropic, AICodingAgents, Standards, index — https://github.com/anthropics/knowledge-work-plugins
  * Created: `docs/Marketplace/knowledge-work-plugins.md`
  * Extended: `docs/AllThingsAnthropic/README.md` (hub row), `docs/AICodingAgents/claude-code.md`, `docs/Marketplace/anthropic-marketplace.md`, `docs/Standards/skills.md` (See Also), `docs/index.md` (Agents Marketplace), `mkdocs.yml` (15.6)

* **Ingest**: Google Cloud Agent Identity overview and SPIFFE — https://docs.cloud.google.com/iam/docs/agent-identity-overview; https://spiffe.io/ (both fetched via search only; direct fetch unavailable) → SecurityFrameworks, Standards, AllThingsGoogle, index — https://docs.cloud.google.com/iam/docs/agent-identity-overview
  * Created: `docs/SecurityFrameworks/agent-identity.md`, `docs/Standards/spiffe-spire.md`
  * Extended: `docs/AllThingsGoogle/README.md` (hub row), `docs/AgentPlatforms/gemini-enterprise-agent-platform.md`, `docs/SecurityFrameworks/agent-governance-toolkit.md`, `docs/SecurityFrameworks/openshell.md`, `docs/Standards/nist-ai-agent-standards.md` (See Also), `docs/index.md`, `mkdocs.yml` (6.17, 11.11)

* **Ingest**: Open Responses — https://www.openresponses.org/ (search-only; direct fetch unavailable) → Standards, AllThingsOpenAI, index — https://www.openresponses.org/
  * Created: `docs/Standards/open-responses.md`
  * Extended: `docs/AllThingsOpenAI/README.md` (hub row), `docs/index.md` (Standards), `mkdocs.yml` (6.16)

* **Ingest**: OpenEnv — https://github.com/openenv/OpenEnv → EvaluationFrameworks, index — https://github.com/openenv/OpenEnv
  * Created: `docs/EvaluationFrameworks/openenv.md`
  * Extended: `docs/EvaluationFrameworks/Readme.md` (See Also), `docs/index.md` (Agent Testing & Evaluations), `mkdocs.yml` (10.9)

* **Ingest**: OpenShell (NVIDIA) — https://github.com/NVIDIA/OpenShell → SecurityFrameworks, index — https://github.com/NVIDIA/OpenShell
  * Created: `docs/SecurityFrameworks/openshell.md`
  * Extended: `docs/SecurityFrameworks/agent-sandboxing.md` (See Also), `docs/index.md` (Agent Sandboxing bullet area), `mkdocs.yml` (11.10)

## 2026-10-20

* **Ingest**: Warp Factories documentation: https://docs.warp.dev/factories/
  * Created: `docs/SoftwareAIFactory/warp-factories.md`
  * Extended: category/product/workshop links, AI Coding Agents, harness/loop engineering, sandboxing, production deployment/testing/security/observability/cost guidance, index, navigation, and `AGENTS.md` layout.
  * Preserved distinctions: editable foreman policy versus repository-enforced authorization; control/execution/inference/data boundaries; scorer calibration; reviewed improvement; metric coverage and cost attribution.
* **Ingest**: Inside OpenAI's agentic software factory, The Pragmatic Engineer: https://newsletter.pragmaticengineer.com/p/openai-software-factory
  * Created: `docs/SoftwareAIFactory/openai-software-factory.md`
  * Extended: category/playbook/workshop links, OpenAI vendor hub, AI Coding Agents, harness/loop engineering, production deployment/testing/security/observability/context guidance, index, navigation, and `AGENTS.md` layout.
  * Access limitation: accessible introduction, sections 1–3, and start of section 4 only; subscriber-gated remainder not ingested or inferred.
* **Creation**: Software AI Factory category requested by the user, organizing lifecycle playbooks separately from individual coding agents.
  * Created: `docs/SoftwareAIFactory/README.md`
  * Extended: `AGENTS.md` (layout, section mapping, approved-type directory guidance), `mkdocs.yml` (4b category), `hooks/graph_hook.py` (category color), `docs/index.md`
* **Update**: Anthropic AI-Native SDLC canonical home moved to Software AI Factory at the user's request: https://claude.com/resources/articles/the-ai-native-sdlc-playbook
  * Moved: `docs/AgentOps/ai-native-sdlc.md` content to `docs/SoftwareAIFactory/ai-native-sdlc.md`; old path retained as a compatibility pointer.
  * Extended: existing backlinks in AgentOps, AICodingAgents, AgentHarness, AgentPlatforms, AllThingsAnthropic, Standards, EvaluationFrameworks, SecurityFrameworks, Observability, ProductionBestPractices, and the site index.
* **Ingest**: Factory AI / Droids product and CLI documentation: https://factory.com/product/droids and https://docs.factory.ai/cli/getting-started/overview
  * Created: `docs/SoftwareAIFactory/factory-ai.md`
  * Extended: category overview, AI Coding Agents survey, Loop Engineering, deployment/security guidance, index, and navigation; older survey material retained as historical context.
* **Ingest**: Devin cloud and CLI documentation: https://docs.devin.ai/get-started/devin-intro and https://docs.devin.ai/cli
  * Created: `docs/SoftwareAIFactory/devin.md`
  * Extended: category overview, AI Coding Agents survey, testing guidance, index, and navigation.
* **Ingest**: OpenHands component map, SDK, platform, and SDLC guidance: https://docs.openhands.dev/overview/introduction
  * Created: `docs/SoftwareAIFactory/openhands.md`
  * Extended: category overview, AI Coding Agents survey, deployment/testing guidance, agent sandboxing, index, and navigation.
* **Ingest**: Building your own software factory, Eric Zakariasson (Cursor), full workshop transcript including Q&A: https://youtu.be/rnDm57Py54A?is=bkOS_zVfmSgXgxSz
  * Created: `docs/SoftwareAIFactory/building-your-own-software-factory.md`
  * Extended: category and platform pages, Anthropic playbook cross-reference, coding-agent survey, harness/loop engineering, context strategies, observability, sandboxing, index, and navigation.
  * Extended: ProductionBestPractices deployment, testing/evaluations, security, observability, state/memory, context engineering, and cost management; preserved differing source-specific approval models.

* **Ingest**: [The AI-native SDLC playbook — Anthropic] → AgentOps, AICodingAgents, AgentHarness, Standards, AgentPlatforms, AllThingsAnthropic, ProductionBestPractices, EvaluationFrameworks, SecurityFrameworks, Observability, index — https://claude.com/resources/articles/the-ai-native-sdlc-playbook
  * Created: `docs/AgentOps/ai-native-sdlc.md`
  * Extended: `docs/AICodingAgents/claude-code.md` (See Also, References)
  * Extended: `docs/AgentHarness/loop-engineering.md` (See Also, References)
  * Extended: `docs/AgentOps/genops.md` (See Also, References)
  * Extended: `docs/Standards/skills.md` (See Also, References)
  * Extended: `docs/AgentPlatforms/claude-managed-agents.md` (See Also, References)
  * Extended: `docs/AllThingsAnthropic/README.md` (hub row, See Also)
  * Extended: `docs/ProductionBestPractices/README.md` (Anthropic vendor row)
  * Extended: `docs/ProductionBestPractices/deployment.md` (3 best-practice rows, See Also, References)
  * Extended: `docs/ProductionBestPractices/testing-evaluations.md` (3 best-practice rows, References)
  * Extended: `docs/ProductionBestPractices/security.md` (5 best-practice rows, References)
  * Extended: `docs/ProductionBestPractices/observability.md` (3 best-practice rows, See Also, References)
  * Extended: `docs/EvaluationFrameworks/agent-evals-design.md` (See Also, References)
  * Extended: `docs/SecurityFrameworks/anthropic-sandbox-runtime.md` (See Also, References)
  * Extended: `docs/Observability/Readme.md` (SDLC Observability Patterns subsection)
  * Extended: `docs/index.md` (AgentOps bullet, References)
  * Extended: `mkdocs.yml` (section 13.4 Lifecycle Playbooks)

* **Ingest**: [Maxwell: The first Code Execution Model — doubleAI] → AICodingAgents, Architecture, index — https://heymaxwell.ai/
  * Created: `docs/AICodingAgents/maxwell.md`
  * Extended: `docs/AICodingAgents/ai-coding-agents.md` (Complementary Tools section, See Also, References)
  * Extended: `docs/Architecture/inference-optimization.md` (Runtime Code Optimization section, See Also, References)
  * Extended: `docs/index.md` (AI Coding Agents bullet)
  * Extended: `mkdocs.yml` (section 4a.3)

* **Ingest**: [Diffusion at Scale: Introducing Mercury 3 — Inception Labs] → Concepts, ProductionBestPractices, index — https://www.inceptionlabs.ai/blog/introducing-mercury-3
  * Extended: `docs/Concepts/foundation-models.md` (diffusion LM type, autoregressive qualifier, Mercury 3 section, References)
  * Extended: `docs/ProductionBestPractices/cost-management.md` (Inception vendor cost guidance)
  * Extended: `docs/index.md` (Foundation Models bullet)

## 2026-10-18

* **Ingest**: [8 Chunking Strategies for RAG — ByteByteGo (EP229)] → RAG, ReferenceArchitecture, index — https://blog.bytebytego.com/p/ep229-8-chunking-strategies-for-rag
  * Created: `docs/RAG/chunking-strategies.md`
  * Extended: `docs/RAG/Readme.md`
  * Extended: `docs/ReferenceArchitecture/rag-architecture.md`
  * Extended: `docs/index.md`
  * Extended: `mkdocs.yml`

## 2026-10-10

* **Ingest**: [Agent Skills Catalog — 6 community skill repos] → AgentSkills (new), Standards, AICodingAgents, AgentHarness — https://github.com/cathrynlavery/diagram-design, https://github.com/latent-spaces/brag, https://github.com/mvschwarz/openrig, https://github.com/Panniantong/Agent-Reach, https://github.com/juliusbrussee/caveman, https://github.com/multica-ai/andrej-karpathy-skills
  * Created: `docs/AgentSkills/catalog.md`
  * Extended: `mkdocs.yml` (section 19 Agent Skills Catalog)
  * Extended: `docs/index.md` (section 19 bullet)

## 2026-09-14

* **Ingest**: [Agent Company Platform Landscape — 3 comparison tables + Polsia GitHub] → AgentPlatforms, AgenticFrameworks — https://github.com/PolsiaAI/Polsia
  * Created: `docs/AgentPlatforms/agent-company-platforms.md`
  * Created: `docs/AgentPlatforms/agent-workforce-saas.md`
  * Extended: `docs/AgenticFrameworks/README.md`
  * Extended: `docs/AgentPlatforms/saas-platforms.md`
  * Extended: `docs/AgentPlatforms/README.md`
  * Extended: `mkdocs.yml`

* **Ingest**: [Paperclip — Agent Orchestration Platform] → AgentPlatforms — https://paperclip.ing/
  * Created: `docs/AgentPlatforms/paperclip.md`
  * Extended: `docs/AgentPlatforms/README.md`
  * Extended: `mkdocs.yml`

## 2026-09-13

* **Ingest**: [Demystifying Evals for AI Agents — Anthropic Engineering] → EvaluationFrameworks, ProductionBestPractices, Benchmarks, AllThingsAnthropic — https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
  * Created: `docs/EvaluationFrameworks/agent-evals-design.md`
  * Extended: `docs/ProductionBestPractices/testing-evaluations.md`
  * Extended: `docs/Benchmarks/agent-benchmarks.md`
  * Extended: `docs/AllThingsAnthropic/README.md`
  * Extended: `docs/index.md`
  * Extended: `mkdocs.yml`

* **Ingest**: [DeepSWE — Long-Horizon Software Engineering Benchmark] → Benchmarks — https://deepswe.datacurve.ai/
  * Extended: `docs/Benchmarks/agent-benchmarks.md`

* **Ingest**: [7 RAG Benchmarks — Evidently AI] → Benchmarks — https://www.evidentlyai.com/blog/rag-benchmarks
  * Created: `docs/Benchmarks/rag-benchmarks.md`
  * Extended: `docs/Benchmarks/llm-benchmarks.md` (RULER entry links to new page; RAG Benchmarks added to See Also)
  * Extended: `docs/RAG/Readme.md` (added RAG Evaluation Benchmarks to See Also)
  * Extended: `mkdocs.yml` (added 10.4.1 RAG Evaluation Benchmarks)

* **Update**: [LLM App Evaluation Metrics — metrics.csv] → EvaluationFrameworks — metrics.csv
  * Created: `docs/EvaluationFrameworks/llm-eval-metrics.md`
  * Extended: `docs/EvaluationFrameworks/llm-frameworks.md` (metrics section replaced with link to new page)
  * Extended: `mkdocs.yml` (added 10.1.1 LLM App Evaluation Metrics)

* **Ingest**: [OpenSandbox — Universal Sandbox Infrastructure for AI Applications] → AgentHarness — https://open-sandbox.ai/
  * Extended: `docs/AgentHarness/agent-harness.md`

* **Ingest**: [Opengeni — Sovereign AI Harness] → AgentHarness — https://opengeni.ai/
  * Extended: `docs/AgentHarness/agent-harness.md`

* **Ingest**: [Gartner Magic Quadrant for Enterprise AI Coding Agents (May 2026)] → AICodingAgents — raw/Gartner-Magic Quadrant for Enterprise AI Coding Agents-2026.pdf
  * Extended: `docs/AICodingAgents/ai-coding-agents.md`

* **Ingest**: [Evidently AI — Open-source AI Evaluation and Observability] → EvaluationFrameworks, Observability — https://www.evidentlyai.com/
  * Extended: `docs/EvaluationFrameworks/platforms.md`
  * Extended: `docs/Observability/solutions.md`

* **Ingest**: [W3C AI Agent Protocol Community Group] → Standards — https://www.w3.org/community/agentprotocol/
  * Created: `docs/Standards/w3c-agent-protocol.md`
  * Extended: `docs/Standards/agentic-ai-foundation.md`

* **Ingest**: [DESIGN.md — Visual Identity Format for Coding Agents (google-labs-code)] → Standards, AICodingAgents — https://github.com/google-labs-code/design.md
  * Created: `docs/Standards/design-md.md`
  * Extended: `docs/AllThingsGoogle/README.md`

* **Ingest**: [NIST AI Agent Standards Initiative] → Standards, SecurityFrameworks — https://www.nist.gov/artificial-intelligence/ai-agent-standards-initiative
  * Created: `docs/Standards/nist-ai-agent-standards.md`
  * Extended: `docs/SecurityFrameworks/nist-ai-rmf.md`

* **Ingest**: [OpenTelemetry GenAI Semantic Conventions] → Observability, Standards — https://github.com/open-telemetry/semantic-conventions-genai
  * Created: `docs/Observability/otel-genai-conventions.md`
  * Extended: `docs/Observability/solutions.md`
  * Extended: `docs/ProductionBestPractices/observability.md`

* **Update**: [Standards cross-linking] → Standards — internal
  * Extended: `docs/Standards/README.md`
  * Extended: `mkdocs.yml`

## 2026-08-09 (2)

* **Ingest**: [Dosu] → AgentPlatforms — https://dosu.dev/
  * Extended: `docs/AgentPlatforms/README.md`

* **Ingest**: [MindStudio] → AgentPlatforms — https://www.mindstudio.ai/
  * Extended: `docs/AgentPlatforms/saas-platforms.md`

* **Update**: [LlamaIndex Parse Gateway] → AgenticFrameworks — https://www.llamaindex.ai/blog/parse-gateway-smart-page-level-document-parser-routing
  * Extended: `docs/AgenticFrameworks/llamaindex.md`

* **Ingest**: [OpenGeni] → AgentOps, SecurityFrameworks — https://opengeni.ai/
  * Extended: `docs/AgentOps/README.md`
  * Extended: `docs/SecurityFrameworks/agent-sandboxing.md`

* **Ingest**: [OpenWorker] → AgentPlatforms — https://openworker.com/
  * Extended: `docs/AgentPlatforms/README.md`

* No new pages created for this batch — all five sources were added as entries/subsections on existing pages per explicit instruction.
  * Extended: `docs/index.md`

## 2026-08-09

* **Ingest**: [FreePHDLabor] → AgenticFrameworks, Architecture, ReferenceArchitecture — https://freephdlabor.github.io/
  * Created: `docs/AgenticFrameworks/freephdlabor.md`
  * Extended: `docs/AgenticFrameworks/README.md`
  * Extended: `docs/Architecture/multi-agent-system.md`
  * Extended: `docs/ReferenceArchitecture/self-learning-agents.md`
  * Extended: `docs/index.md`
  * Extended: `mkdocs.yml`

* **Ingest**: [LifeOS] → AgentPlatforms, AICodingAgents, AgentMemory, ReferenceArchitecture — https://github.com/danielmiessler/LifeOS
  * Created: `docs/AgentPlatforms/lifeos.md`
  * Extended: `docs/AgentPlatforms/README.md`
  * Extended: `docs/AICodingAgents/claude-code.md`
  * Extended: `docs/AgentMemory/ltm-strategies.md`
  * Extended: `docs/ReferenceArchitecture/self-learning-agents.md`
  * Extended: `docs/index.md`
  * Extended: `mkdocs.yml`

* **Ingest**: [Learn-Prompt-Hacking] → SecurityFrameworks, PromptEngineering — https://github.com/TrustAI-laboratory/Learn-Prompt-Hacking
  * Created: `docs/SecurityFrameworks/learn-prompt-hacking.md`
  * Extended: `docs/SecurityFrameworks/Readme.md`
  * Extended: `docs/SecurityFrameworks/agentic-ai-red-teaming-guide.md`
  * Extended: `docs/PromptEngineering/README.md`
  * Extended: `docs/index.md`
  * Extended: `mkdocs.yml`

* **Ingest**: [Discovery Loop] → AgentPlatforms, ReferenceArchitecture — https://www.discoveryloop.com/
  * Created: `docs/AgentPlatforms/discovery-loop.md`
  * Extended: `docs/AgentPlatforms/README.md`
  * Extended: `docs/ReferenceArchitecture/self-learning-agents.md`
  * Extended: `docs/AgenticFrameworks/freephdlabor.md`
  * Extended: `mkdocs.yml`

## 2026-08-07

* **Ingest**: [Gemini CLI → Antigravity CLI transition] → AICodingAgents, AgenticFrameworks, AgentPlatforms, AllThingsGoogle — https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/ and https://github.com/google-gemini/gemini-cli/discussions/27274
  * Extended: `docs/AICodingAgents/ai-coding-agents.md`
  * Extended: `docs/AgenticFrameworks/ai-coding-agents.md`
  * Extended: `docs/AgentPlatforms/README.md`
  * Extended: `docs/AllThingsGoogle/README.md`

* **Update**: [Vertex AI → Gemini Enterprise Agent Platform, GA + Agentspace consolidation] → AgentPlatforms, AllThingsGoogle — https://cloud.google.com/blog/products/ai-machine-learning/the-new-gemini-enterprise-one-platform-for-agent-development
  * Updated: `docs/AgentPlatforms/gemini-enterprise-agent-platform.md` *(previous claim: announced 2025; current evidence: GA April 22, 2026 at Cloud Next '26, absorbing Agentspace)*
  * Extended: `docs/AllThingsGoogle/README.md`

* **Ingest**: [Kiro as replacement for Amazon Q Developer] → AICodingAgents, AgenticFrameworks, AllThingsAWS — https://aws.amazon.com/blogs/devops/amazon-q-developer-end-of-support-announcement/
  * Extended: `docs/AICodingAgents/ai-coding-agents.md`
  * Extended: `docs/AgenticFrameworks/ai-coding-agents.md`
  * Extended: `docs/AllThingsAWS/README.md`

* **Ingest**: [Snowflake Cortex Code renamed CoCo] → AICodingAgents, AgenticFrameworks — https://www.snowflake.com/en/product/snowflake-coco/
  * Extended: `docs/AICodingAgents/ai-coding-agents.md`
  * Extended: `docs/AgenticFrameworks/ai-coding-agents.md`

* **Ingest**: [Databricks Genie product family — Genie One, Genie Agents (formerly Genie Spaces), Genie Code] → AgentPlatforms (new), AICodingAgents, AgenticFrameworks, AgenticTechStack — https://www.databricks.com/blog/introducing-genie-one-genie-ontology-and-genie-agents
  * Created: `docs/AgentPlatforms/databricks-genie.md`
  * Extended: `docs/AICodingAgents/ai-coding-agents.md`
  * Extended: `docs/AgenticFrameworks/ai-coding-agents.md`
  * Extended: `docs/AgenticTechStack/semantic-data-layer-radar.md`
  * Extended: `docs/index.md`

## 2026-07-23

* **Ingest**: [Google Cloud LLM EvalKit] → EvaluationFrameworks/platforms.md, AllThingsGoogle/README.md, index.md — https://cloud.google.com/blog/products/ai-machine-learning/introducing-llm-evalkit (WebFetch
  * Extended: `docs/EvaluationFrameworks/platforms.md`
  * Extended: `docs/AllThingsGoogle/README.md`
  * Extended: `docs/index.md`

* **Ingest**: [AWS Bedrock Evaluations + Azure AI Foundry Evaluation + new Evaluation Tech Radar] → EvaluationFrameworks/platforms.md, EvaluationFrameworks/tech-radar.md (new), EvaluationFrameworks/llm-frameworks.md, EvaluationFrameworks/ai-as-judge.md + 8 more — https://aws.amazon.com/bedrock/evaluations/ and https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-gener...
  * Extended: `docs/EvaluationFrameworks/platforms.md`
  * **New page**: `docs/EvaluationFrameworks/tech-radar.md`
  * Extended: `docs/EvaluationFrameworks/llm-frameworks.md`, `docs/EvaluationFrameworks/ai-as-judge.md`, `docs/EvaluationFrameworks/Readme.md`
  * Extended: `docs/AllThingsAWS/README.md`
  * Extended: `docs/AllThingsMicrosoft/README.md`
  * Extended: `docs/AllThingsGoogle/README.md`
  * Extended: `docs/AgenticFrameworks/solutions.md`, `docs/Observability/tech-radar.md`
  * Extended: `docs/index.md`
  * *(+ 1 more files)*

## 2026-07-13

* **Ingest**: [Kubernetes Agent Sandbox (agent-sandbox.sigs.k8s.io)] → Standards/k8s-agent-sandbox.md, SecurityFrameworks/agent-sandboxing.md — https://agent-sandbox.sigs.k8s.io/ and https://agent-sandbox.sigs.k8s.io/docs
  * Extended: `docs/Standards/k8s-agent-sandbox.md`
  * Extended: `docs/SecurityFrameworks/agent-sandboxing.md`

* **Ingest**: [Docker Sandboxes (docker.com/products/docker-sandboxes)] → SecurityFrameworks/agent-sandboxing.md — https://www.docker.com/products/docker-sandboxes/
  * Extended: `docs/SecurityFrameworks/agent-sandboxing.md`

* **Ingest**: [Gartner — Emerging Market Quadrant for No-Code Agent Builders — Startup Vendors (May 2026)] → MaturityModels/gartner.md, WorkflowBuilders/README.md — Attached image (Gartner report 850246, dated May 2026)
  * Extended: `docs/MaturityModels/gartner.md`
  * Extended: `docs/WorkflowBuilders/README.md`

## 2026-07-10

* **Ingest**: [AWS Marketplace — Building Agentic Systems on AWS: Agent Memory Systems (Module 7)] → AgentMemory/short-term.md, AgentMemory/functional-tiers.md, AgentMemory/ltm-strategies.md, ProductionBestPractices/state-memory.md + 3 more — `raw/awsmp-building-agentic-systems-module-7.pdf`
  * Extended: `docs/AgentMemory/short-term.md`
  * Extended: `docs/AgentMemory/functional-tiers.md`
  * Extended: `docs/AgentMemory/ltm-strategies.md`
  * Extended: `docs/ProductionBestPractices/state-memory.md`
  * Extended: `docs/AgentPlatforms/aws-agentcore.md`
  * Extended: `docs/AllThingsAWS/README.md`
  * Extended: `docs/index.md`

## 2026-07-06

* **Ingest**: [Harbor Framework + LangSmith Sandboxes] → EvaluationFrameworks/platforms.md, Benchmarks/agent-benchmarks.md, SecurityFrameworks/agent-sandboxing.md, ProductionBestPractices/testing-evaluations.md + 1 more — https://www.harborframework.com, https://github.com/harbor-framework/harbor, https://www.langchain.com/langsmith/sand...
  * Extended: `docs/EvaluationFrameworks/platforms.md`
  * Extended: `docs/Benchmarks/agent-benchmarks.md`
  * Extended: `docs/SecurityFrameworks/agent-sandboxing.md`
  * Extended: `docs/ProductionBestPractices/testing-evaluations.md`
  * Extended: `docs/index.md`

## 2026-07-05

* **Ingest**: [Kestra — Declarative Agentic Orchestration Platform] → WorkflowBuilders/orchestration.md, Standards/mcp.md, index.md — Multi-source WebSearch/WebFetch research (kestra.io, github.com/kestra-io/kestra)
  * Extended: `docs/WorkflowBuilders/orchestration.md`
  * Extended: `docs/Standards/mcp.md`
  * Extended: `docs/index.md`

## 2026-06-30

* **Ingest**: [Memory Solutions Radar updates — Anthropic, Salesforce, Cloudflare, MinnsDB, agentmemory, framework-native memory] → AgentMemory/solutions.md, AgentPlatforms/claude-managed-agents.md, AgenticFrameworks/langchain.md, AgenticFrameworks/crewai.md + 2 more — Multi-source WebSearch/GitHub API research (no single raw document); user-supplied candidate list of 6 memory tools/v...
  * Extended: `docs/AgentMemory/solutions.md`
  * Extended: `docs/AgentPlatforms/claude-managed-agents.md`
  * Extended: `docs/AgenticFrameworks/langchain.md`
  * Extended: `docs/AgenticFrameworks/crewai.md`
  * Extended: `docs/AgenticFrameworks/llamaindex.md`
  * Extended: `docs/index.md`

* **Ingest**: [Semantic Data Layer Landscape — ThoughtWorks-style Technology Radar (pasted research)] → AgenticTechStack/semantic-data-layer-radar.md (new), AgenticTechStack/README.md, AgenticTechStack/thoughtworks-radar-vol34.md, AllThingsAWS/README.md + 7 more

* **Ingest**: [Gartner — AI Evaluation and Observability Platforms (AEOPs)] → EvaluationFrameworks/platforms.md, Observability/Readme.md

## 2026-06-27

* **Ingest**: [ByteChef (bytechef.io)] → WorkflowBuilders — https://www.bytechef.io/
  * Extended: `docs/WorkflowBuilders/open-source.md`

* **Ingest**: [Google Cloud — Multi-tenant agentic AI system architecture] → Architecture — https://docs.cloud.google.com/architecture/multi-tenant-agentic-ai-system
  * Extended: `docs/Architecture/multi-agent-system.md`

* **Ingest**: [Eve (vercel/eve)] → AgenticFrameworks, Standards — https://github.com/vercel/eve
  * Created: `docs/AgenticFrameworks/eve.md`
  * Extended: `docs/AgenticFrameworks/flue.md`
  * Extended: `docs/Standards/skills.md`
  * Extended: `docs/AgenticFrameworks/README.md`
  * Extended: `mkdocs.yml`

* **Ingest**: [AWS Lambda MicroVMs] → SecurityFrameworks, AllThingsAWS — https://docs.aws.amazon.com/lambda/latest/dg/lambda-microvms-guide.html
  * Extended: `docs/SecurityFrameworks/agent-sandboxing.md`
  * Extended: `docs/AllThingsAWS/README.md`

* **Ingest**: [AWS Agent-EvalKit] → EvaluationFrameworks, AllThingsAWS — https://aws.amazon.com/blogs/machine-learning/evaluate-ai-agents-systematically-with-agent-evalkit/
  * Extended: `docs/EvaluationFrameworks/platforms.md`
  * Extended: `docs/AllThingsAWS/README.md`

* **Ingest**: [AWS AgentOps Four-Pillar Framework] → AgentOps, AgentPlatforms, AllThingsAWS — https://aws.amazon.com/blogs/machine-learning/agentops-operationalize-agentic-ai-at-scale-with-amazon-bedrock-agentcore/
  * Extended: `docs/AgentOps/README.md`
  * Extended: `docs/AgentPlatforms/aws-agentcore.md`
  * Extended: `docs/AllThingsAWS/README.md`

* **Ingest**: [Unblocked (getunblocked.com)] → AgenticTechStack — https://getunblocked.com/
  * Extended: `docs/AgenticTechStack/README.md`

* **Ingest**: [Novu / Agent Communication Infrastructure (novuhq/novu)] → AgenticTechStack — https://github.com/novuhq/novu
  * Extended: `docs/AgenticTechStack/README.md`

* **Ingest**: [GEPA (Genetic-Pareto)] → PromptEngineering, AgentHarness — https://gepa-ai.github.io/gepa/
  * Created: `docs/PromptEngineering/gepa.md`
  * Extended: `docs/AgentHarness/harness-optimization.md`
  * Extended: `docs/PromptEngineering/skillopt.md`
  * Extended: `mkdocs.yml`

* **Ingest**: [Databricks Omnigent] → AgentHarness — https://www.databricks.com/blog/introducing-omnigent-meta-harness-combine-control-and-share-your-agents
  * Extended: `docs/AgentHarness/harness-optimization.md`

* **Ingest**: [cobusgreyling/loop-engineering Claude Code examples] → AgentHarness — https://github.com/cobusgreyling/loop-engineering/tree/main/examples/claude-code
  * Extended: `docs/AgentHarness/loop-engineering.md`

* **Verification**: [kagent.dev] → none (no-op) — https://kagent.dev/

* **Ingest**: [Dataiku — Enterprise AI Transformation] → MaturityModels — https://www.dataiku.com/stories/blog/enterprise-ai-transformation (WebFetch blocked 403; content sourced via WebSearch)
  * Extended: `docs/MaturityModels/README.md`

* **Ingest**: [GKE Agent Sandbox GA + Agent Substrate (Google Cloud Blog)] → Standards, AllThingsGoogle, index.md — https://cloud.google.com/blog/products/containers-kubernetes/bringing-you-agent-sandbox-on-gke-and-agent-substrate
  * Extended: `docs/Standards/k8s-agent-sandbox.md`
  * Extended: `docs/AllThingsGoogle/README.md`
  * Extended: `docs/index.md`

* **Ingest**: [Contrast Security — 8 Levels of Context Maturity (webinar)] → MaturityModels — https://watch.getcontrast.io/register/context-maturity
  * Extended: `docs/MaturityModels/agentic-engineering-levels.md`

* **Ingest**: [20+ Agent Skills, Repos, and Marketplaces (Generative Programmer)] → Standards — https://generativeprogrammer.com/p/20-agent-skills-repos-and-marketplaces (WebFetch blocked 403; content sourced via ...
  * Extended: `docs/Standards/skills.md`
  * Fixed + Extended: `docs/AgentMemory/solutions.md`
  * Extended: `docs/AgentMemory/ltm-strategies.md`

## 2026-06-22

* **Ingest**: [NVIDIA/skills (github.com/NVIDIA/skills)] → Standards/skills.md — https://github.com/NVIDIA/skills
  * Extended: `docs/Standards/skills.md`

* **Ingest**: [Kagent / kagent.dev, Agentic Ops Framework (AOF), KAOS] → AgentOps, Standards, AllThingsGoogle, index.md + 1 more — - https://kagent.dev/ (WebFetch blocked 403; supplemented via WebSearch + https://github.com/kagent-dev/kagent)
  * Created: `docs/AgentOps/kagent.md`
  * Created: `docs/AgentOps/agentic-ops-framework.md`
  * Created: `docs/AgentOps/kaos.md`
  * Created: `docs/Standards/k8s-agent-sandbox.md`
  * Extended: `docs/AgentOps/README.md`
  * Extended: `docs/AllThingsGoogle/README.md`
  * Extended: `docs/index.md`
  * Extended: `mkdocs.yml`

## 2026-06-21

* **Ingest**: [Agent Client Protocol (agentclientprotocol.com)] → Standards, AgenticFrameworks, AllThingsAnthropic, AllThingsGoogle + 2 more — https://agentclientprotocol.com/ (site returned HTTP 403 to direct WebFetch; canonical citation URL used per user ins...
  * Created: `docs/Standards/agent-client-protocol.md`
  * Extended: `docs/Standards/mcp.md`
  * Extended: `docs/Standards/agent2agent.md`
  * Extended: `docs/AgenticFrameworks/ai-coding-agents.md`
  * Extended: `docs/AllThingsAnthropic/README.md`
  * Extended: `docs/AllThingsGoogle/README.md`
  * Extended: `docs/index.md`
  * Extended: `mkdocs.yml`

## 2026-06-17

* **Ingest**: [https://addyosmani.com/blog/loop-engineering/ — Loop Engineering] → AgentHarness (new), WorkflowBuilders, AgenticFrameworks, AllThingsAnthropic + 3 more — https://addyosmani.com/blog/loop-engineering/ (host blocked by this session's network egress allowlist; full article ...
  * New: `docs/AgentHarness/loop-engineering.md`
  * Extended: `mkdocs.yml`
  * Extended: `docs/AgentHarness/harness-engineering.md`
  * Extended: `docs/AgentHarness/agent-harness.md`
  * Extended: `docs/WorkflowBuilders/claude-orchestration-guide.md`
  * Extended: `docs/AgenticFrameworks/ai-coding-agents.md`
  * Extended: `docs/AllThingsAnthropic/README.md`
  * Extended: `docs/AllThingsOpenAI/README.md`
  * *(+ 4 more files)*

* **Ingest**: [A Guide to Event-Driven Design for Agents and Multi-Agent Systems (Confluent)] → DesignPatterns, Architecture, ProductionBestPractices, WorkflowBuilders + 2 more — Local PDF
  * Created: `docs/DesignPatterns/event-driven-patterns.md`
  * Extended: `docs/DesignPatterns/Readme.md`
  * Extended: `docs/Architecture/multi-agent-system.md`
  * Extended: `docs/Architecture/components-selection.md`
  * Extended: `docs/ProductionBestPractices/state-memory.md`
  * Extended: `docs/ProductionBestPractices/security.md`
  * Extended: `docs/ProductionBestPractices/deployment.md`
  * Extended: `docs/WorkflowBuilders/orchestration.md`
  * *(+ 2 more files)*

* **Ingest**: [Agentic AI Red Teaming Guide (Cloud Security Alliance)] → SecurityFrameworks, Standards, ProductionBestPractices, EvaluationFrameworks + 2 more — https://cloudsecurityalliance.org/artifacts/agentic-ai-red-teaming-guide (PDF fetched via expiring signed S3 URL; can...
  * Created: `docs/SecurityFrameworks/agentic-ai-red-teaming-guide.md`
  * Created: `docs/Standards/csa.md`
  * Extended: `mkdocs.yml`
  * Extended: `docs/SecurityFrameworks/Readme.md`
  * Extended: `docs/ProductionBestPractices/testing-evaluations.md`
  * Extended: `docs/ProductionBestPractices/security.md`
  * Extended: `docs/EvaluationFrameworks/Readme.md`
  * Extended: `docs/index.md`

## 2026-06-14

* **Ingest**: [Open Knowledge Format (OKF) v0.1 — Google Cloud] → Standards/open-knowledge-format.md (new), AllThingsGoogle/README.md, mkdocs.yml, index.md + 4 more — https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing
  * Created: `docs/Standards/open-knowledge-format.md`
  * Extended: `docs/AllThingsGoogle/README.md`
  * Extended: `mkdocs.yml`
  * Extended: `docs/index.md`
  * Extended: `docs/Standards/agents-md.md`
  * Extended: `docs/Standards/skills.md`
  * Extended: `docs/ContextEngineering/strategies.md`
  * Extended: `docs/AgentMemory/README.md`

* **Ingest**: [https://deepresearch-bench.github.io/ — DeepResearch Bench (DRB)] → Benchmarks, ProductionBestPractices, index — https://deepresearch-bench.github.io/ (project site returned HTTP 403; content sourced from the linked GitHub repo RE...
  * Extended: `docs/Benchmarks/agent-benchmarks.md`
  * Extended: `docs/ProductionBestPractices/testing-evaluations.md`

## 2026-06-04

* **Ingest**: [Microsoft Build 2026 — Building Agentic Apps with Microsoft Fabric and Microsoft Databases] → AgentPlatforms/microsoft-fabric-databases-2026.md (new), AllThingsMicrosoft/README.md, AgentPlatforms/microsoft-azure.md, mkdocs.yml — - https://azure.microsoft.com/en-us/blog/microsoft-build-2026-building-agentic-apps-with-microsoft-fabric-and-microso...
  * Created: `docs/AgentPlatforms/microsoft-fabric-databases-2026.md`
  * Extended: `docs/AllThingsMicrosoft/README.md`
  * Extended: `docs/AgentPlatforms/microsoft-azure.md`
  * Extended: `mkdocs.yml`

## 2026-06-02

* **Synthesis**: [Claude Code Orchestration Primitives Decision Guide] → WorkflowBuilders/claude-orchestration-guide.md (new), WorkflowBuilders/dynamic-workflows.md, AllThingsAnthropic/README.md, Standards/mcp.md + 1 more — - https://code.claude.com/docs/en/agents
  * Created: `docs/WorkflowBuilders/claude-orchestration-guide.md`
  * Extended: `docs/WorkflowBuilders/dynamic-workflows.md`
  * Extended: `docs/AllThingsAnthropic/README.md`
  * Extended: `docs/Standards/mcp.md`
  * Extended: `mkdocs.yml`

* **Ingest**: [Dynamic Workflows — Claude Code (code.claude.com/docs/en/workflows)] → WorkflowBuilders/dynamic-workflows.md (new), AllThingsAnthropic/README.md, RAG/search-as-code.md, AgentHarness/code-as-agent-harness.md + 1 more — https://code.claude.com/docs/en/workflows
  * Created: `docs/WorkflowBuilders/dynamic-workflows.md`
  * Extended: `docs/AllThingsAnthropic/README.md`
  * Extended: `docs/RAG/search-as-code.md`
  * Extended: `docs/AgentHarness/code-as-agent-harness.md`
  * Extended: `mkdocs.yml`

* **Ingest**: [Rethinking Search as Code Generation (Perplexity AI Research)] → RAG/search-as-code.md (new), Benchmarks/agent-benchmarks.md, ProductionBestPractices/context-engineering.md, RAG/Readme.md + 2 more — https://research.perplexity.ai/articles/rethinking-search-as-code-generation
  * Created: `docs/RAG/search-as-code.md`
  * Updated: `docs/Benchmarks/agent-benchmarks.md`
  * Updated: `docs/ProductionBestPractices/context-engineering.md`
  * Updated: `docs/RAG/Readme.md`
  * Updated: `mkdocs.yml`
  * Updated: `docs/index.md`

* **Ingest**: [microsoft/agentpex (GitHub)] → EvaluationFrameworks/llm-frameworks.md, ProductionBestPractices/testing-evaluations.md, AllThingsMicrosoft/README.md — https://github.com/microsoft/agentpex
  * Updated: `docs/EvaluationFrameworks/llm-frameworks.md`
  * Updated: `docs/ProductionBestPractices/testing-evaluations.md`
  * Updated: `docs/AllThingsMicrosoft/README.md`

* **Ingest**: [Harness Updating Is Not Harness Benefit: Disentangling Evolution Capabilities in Self-Evolving LLM Agents (arXiv:2605.30621)] → AgentHarness/harness-self-evolution.md (new), AgentHarness/agent-harness.md, AgentHarness/harness-engineering.md, AgentHarness/harness-optimization.md + 1 more — https://arxiv.org/abs/2605.30621
  * Created: `docs/AgentHarness/harness-self-evolution.md`
  * Updated: `docs/AgentHarness/agent-harness.md`
  * Updated: `docs/AgentHarness/harness-engineering.md`
  * Updated: `docs/AgentHarness/harness-optimization.md`
  * Updated: `mkdocs.yml`

* **Ingest**: [https://xiaowu0162.github.io/long-mem-eval/ — LongMemEval benchmark (ICLR 2025) and LongMemEval-V2 (May 2026)] → Benchmarks, AgentMemory

## 2026-06-01

* **Ingest**: [The Efficiency Frontier: A Unified Framework for Cost-Performance Optimization in LLM Context Management (arXiv:2605.23071)] → ContextEngineering/efficiency-frontier.md (new), ContextEngineering/strategies.md, ProductionBestPractices/cost-management.md, ProductionBestPractices/context-engineering.md + 1 more — https://arxiv.org/abs/2605.23071

* **Ingest**: [Hyperagent (https://www.hyperagent.com/)] → AgentPlatforms/saas-platforms.md

* **Ingest**: [SkillOpt: Executive Strategy for Self-Evolving Agent Skills (microsoft.github.io/SkillOpt, arXiv:2605.23904)] → PromptEngineering/skillopt.md (new), AllThingsMicrosoft/README.md, Standards/skills.md, mkdocs.yml — https://microsoft.github.io/SkillOpt/ (+ https://arxiv.org/abs/2605.23904, https://github.com/microsoft/SkillOpt)
  * Created: `docs/PromptEngineering/skillopt.md`
  * Extended: `docs/AllThingsMicrosoft/README.md`
  * Extended: `docs/Standards/skills.md`
  * Extended: `mkdocs.yml`

* **Ingest**: [pi.dev — Pi Coding Agent Harness] → AgentHarness, AgenticFrameworks

## 2026-05-31

* **Ingest**: [cisco-ai-defense/skill-scanner + nvidia/skillspector] → SecurityFrameworks/skill-scanners.md (new), SecurityFrameworks/Readme.md, ProductionBestPractices/security.md, Standards/skills.md + 1 more

* **Reference**: [Provider Skills Repositories (Anthropic, Google, Microsoft, OpenAI, AWS, Cloudflare, Vercel)] → Standards/skills.md, AllThingsAnthropic/README.md, AllThingsGoogle/README.md, AllThingsMicrosoft/README.md + 2 more — https://github.com/anthropics/skills, https://github.com/google/skills, https://github.com/microsoft/azure-skills, ht...
  * Extended: `docs/Standards/skills.md`
  * Extended: `docs/AllThingsAnthropic/README.md`
  * Extended: `docs/AllThingsGoogle/README.md`
  * Extended: `docs/AllThingsMicrosoft/README.md`
  * Extended: `docs/AllThingsOpenAI/README.md`
  * Extended: `docs/AllThingsAWS/README.md`

## 2026-05-30

* **Ingest**: [Agent Harness for Large Language Model Agents: A Survey (arXiv:2605.29682)] → AgentHarness/llm-harness-survey.md, AgentHarness/agent-harness.md, AgentHarness/harness-engineering.md — https://arxiv.org/pdf/2605.29682
  * Updated: `docs/AgentHarness/llm-harness-survey.md`
  * Updated: `docs/AgentHarness/agent-harness.md`
  * Updated: `docs/AgentHarness/harness-engineering.md`

* **Ingest**: [ALE-Bench (Sakana AI) — https://sakanaai.github.io/ALE-Bench-Leaderboard/] → Benchmarks/agent-benchmarks.md

* **Ingest**: [agents-best-practices — https://github.com/DenisSergeevitch/agents-best-practices] → AgentHarness/agent-harness.md, AgentHarness/harness-engineering.md, ProductionBestPractices/security.md, ProductionBestPractices/observability.md + 3 more

## 2026-05-29

* **Update**: [Benchmark additions: OSWorld-Verified, SWE-bench Pro, Terminal-Bench 2.1, Finance Agent v2, Humanity's Last Exam] → Benchmarks/agent-benchmarks.md, Benchmarks/llm-benchmarks.md

* **Ingest**: [Agent Harness Engineering: A Survey — https://picrew.github.io/LLM-Harness/ (OpenReview/TMLR, 2026)] → AgentHarness/llm-harness-survey.md (new), AgentHarness/agent-harness.md, AgentHarness/harness-engineering.md, docs/index.md + 1 more

* **Ingest**: [https://flueframework.com/] → AgenticFrameworks/flue.md (new), AgenticFrameworks/README.md, AgentHarness/agent-harness.md, mkdocs.yml

## 2026-05-28

* **Ingest**: [Meta-Harness: End-to-End Optimization of Model Harnesses (arXiv:2603.28052, Lee et al., March 2026)] → AgentHarness/harness-optimization.md (new), AgentHarness/agent-harness.md, AgentHarness/harness-engineering.md, Benchmarks/agent-benchmarks.md + 4 more

## 2026-05-27

* **Ingest**: [E2B, Daytona, Modal, Firecracker, gVisor, Kata Containers, nsjail (web research)] → SecurityFrameworks/agent-sandboxing.md (new), SecurityFrameworks/Readme.md, SecurityFrameworks/anthropic-sandbox-runtime.md, mkdocs.yml

## 2026-05-26

* **Ingest**: [https://github.com/anthropic-experimental/sandbox-runtime] → SecurityFrameworks, ProductionBestPractices/security, AllThingsAnthropic, Standards/mcp + 1 more

## 2026-05-24

* **Ingest**: [Temporal — Durable Workflow Orchestration for Agentic AI] → WorkflowBuilders/orchestration.md (Temporal section added), index.md — https://temporal.io/ai/agentic-ai; https://youtu.be/GEXllEH2XiQ?si=2uQ0Ov0VPxjGPf_o; https://docs.temporal.io/evaluat...

* **Ingest**: [Agent Memory Providers — Maximem (Synap + Vity)] → AgentMemory/solutions.md — https://www.maximem.ai/; https://www.maximem.ai/product; https://www.maximem.ai/vity; https://www.maximem.ai/compare/...

* **Ingest**: [Agent Memory Providers — LanceDB, Cognee] → AgentMemory/solutions.md — https://github.com/lancedb/lancedb; https://github.com/CortexReach/memory-lancedb-pro; https://www.lancedb.com/blog/o...

* **Ingest**: [Agent Memory Providers — Honcho, Hindsight, Holographic, RetainDB, ByteRover + Redis context engine reference] → AgentMemory/solutions.md — https://github.com/plastic-labs/honcho; https://github.com/vectorize-io/hindsight; https://github.com/NeoVertex1/nugg...

* **Ingest**: [You.com | 2026 AI Predictions Whitepaper] → Concepts/ai-predictions-2026 (new), Concepts/agent-definition, AgentOps/genops, index.md + 1 more — https://you.com/resources/2026-ai-predictions
  * Created: `docs/Concepts/ai-predictions-2026.md`
  * Extended: `docs/Concepts/agent-definition.md`
  * Extended: `docs/AgentOps/genops.md`
  * Extended: `docs/index.md`
  * Extended: `mkdocs.yml`

* **Ingest**: [OpenHuman (TinyHumans AI) — https://tinyhumans.ai/openhuman] → AgentPlatforms
  * Created: `docs/AgentPlatforms/openhuman.md`
  * Extended: `docs/AgentPlatforms/README.md`
  * Extended: `docs/AgentPlatforms/hermes-agent.md`
  * Extended: `docs/AgentPlatforms/openclaw.md`
  * Extended: `mkdocs.yml`

## 2026-05-23

* **Ingest**: [Code as Agent Harness: Toward Executable, Verifiable, and Stateful Agent Systems (arXiv:2605.18747)] → AgentHarness/code-as-agent-harness.md (new), AgentHarness/agent-harness.md, AgentHarness/harness-engineering.md, index.md + 1 more — https://arxiv.org/abs/2605.18747
  * Created: `docs/AgentHarness/code-as-agent-harness.md`
  * Updated: `docs/AgentHarness/agent-harness.md`
  * Updated: `docs/AgentHarness/harness-engineering.md`
  * Updated: `docs/index.md`
  * Updated: `mkdocs.yml`

* **Ingest**: [OpenViking (volcengine/OpenViking)] → AgentMemory/solutions.md — https://github.com/volcengine/OpenViking; https://openviking.ai/; https://www.marktechpost.com/2026/03/15/meet-openvi...

* **Ingest**: [Google Cloud Agent Gallery — Partner-Built Agents in Gemini Enterprise] → Marketplace/google-cloud-marketplace.md (new), Marketplace/anthropic-marketplace.md (new), Marketplace/Readme.md, AllThingsGoogle/README.md + 2 more — https://cloud.google.com/blog/products/ai-machine-learning/partner-built-agents-available-in-gemini-enterprise; Anthr...

* **Ingest**: [Agent Skills / SKILLS.md (Anthropic, 2025)] → Standards/skills-md.md (new), AllThingsAnthropic/README.md, mkdocs.yml — https://claude.com/blog/skills, https://claude.com/blog/skills-explained, https://resources.anthropic.com/hubfs/The-C...

## 2026-05-22

* **Ingest**: [AIDLC Workflows (AWS Labs) v0.1.8] → Standards/aidlc.md (new), AllThingsAWS/README.md, ProductionBestPractices/testing-evaluations.md, Standards/openspec.md + 2 more — https://github.com/awslabs/aidlc-workflows + https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/
  * Created: `docs/Standards/aidlc.md`
  * Updated: `docs/AllThingsAWS/README.md`
  * Updated: `docs/ProductionBestPractices/testing-evaluations.md`
  * Updated: `docs/Standards/openspec.md`
  * Updated: `docs/index.md`
  * Updated: `mkdocs.yml`

* **Update**: [OpenSpec (Fission AI) v1.3.1] → Standards/openspec.md, AllThingsOpenAI/README.md — https://github.com/Fission-AI/OpenSpec
  * Full rewrite: `docs/Standards/openspec.md`
  * Corrected: `docs/AllThingsOpenAI/README.md`

* **Ingest**: [Memory and dreaming for self-learning agents (YouTube — Anthropic)] → AgentPlatforms/claude-managed-agents (new), AllThingsAnthropic/README, AgentMemory/ltm-strategies, ReferenceArchitecture/self-learning-agents + 2 more — https://youtu.be/RtywqDFBYnQ
  * Created: `docs/AgentPlatforms/claude-managed-agents.md`
  * Extended: `docs/AllThingsAnthropic/README.md`
  * Extended: `docs/AgentMemory/ltm-strategies.md`
  * Extended: `docs/ReferenceArchitecture/self-learning-agents.md`
  * Extended: `docs/ProductionBestPractices/state-memory.md`
  * Extended: `mkdocs.yml`

## 2026-05-21

* **Ingest**: [Microsoft Agent Governance Toolkit (GitHub)] → SecurityFrameworks/agent-governance-toolkit (new), SecurityFrameworks/Readme, ProductionBestPractices/security, AIGovernance/governance-solutions + 3 more — https://github.com/microsoft/agent-governance-toolkit
  * Created: `docs/SecurityFrameworks/agent-governance-toolkit.md`
  * Extended: `docs/SecurityFrameworks/Readme.md`
  * Extended: `docs/ProductionBestPractices/security.md`
  * Extended: `docs/AIGovernance/governance-solutions.md`
  * Extended: `docs/AllThingsMicrosoft/README.md`
  * Extended: `docs/index.md`
  * Extended: `mkdocs.yml`

## 2026-05-20

* **Ingest**: [Best Enterprise Level Agentic AI Platforms for 2026 (MarkTechPost)] → AgentPlatforms/enterprise-platforms-2026 (new), AllThingsMicrosoft/README, AllThingsGoogle/README, index.md + 1 more — https://www.marktechpost.com/2026/05/19/best-enterprise-level-agentic-ai-platforms-for-2026/
  * Created: `docs/AgentPlatforms/enterprise-platforms-2026.md`
  * Extended: `docs/AllThingsMicrosoft/README.md`
  * Extended: `docs/AllThingsGoogle/README.md`
  * Extended: `docs/index.md`
  * Extended: `mkdocs.yml`

## 2026-05-18

* **Ingest**: [AI Coding Agents (pi.dev, opencode.ai, thenewstack.io/claude-code-source-leak, goose-docs.ai, cline.bot, code.claude.com, chatgpt.com/codex, github.com/google-gemini/gemini-cli, devin.ai, kiro.dev)] → AgenticFrameworks, AllThingsAnthropic, AllThingsOpenAI, AllThingsGoogle + 1 more

* **Ingest**: [AI Coding Agents additions (factory.ai, warp.dev, IBM Bob)] → AgenticFrameworks

## 2026-05-17

* **Ingest**: [OpenClaw] → AgentPlatforms/openclaw (new), AgentPlatforms/README, AgentPlatforms/hermes-agent, mkdocs.yml — https://openclaw.ai/ + https://github.com/openclaw/openclaw + https://github.com/openclaw/clawhub
  * Created: `docs/AgentPlatforms/openclaw.md`
  * Updated: `docs/AgentPlatforms/README.md`
  * Updated: `docs/AgentPlatforms/hermes-agent.md`
  * Updated: `mkdocs.yml`

* **Ingest**: [Hermes Agent (Nous Research)] → AgentPlatforms/hermes-agent (new), AgentPlatforms/README, AgenticTechStack/README, mkdocs.yml — https://hermes-agent.nousresearch.com/ + https://github.com/NousResearch/hermes-agent + https://github.com/NousResear...
  * **New page**: `docs/AgentPlatforms/hermes-agent.md`
  * Extended: `docs/AgentPlatforms/README.md`
  * Extended: `docs/AgenticTechStack/README.md`
  * Extended: `mkdocs.yml`

* **Ingest**: [Thoughtworks Technology Radar Vol. 34 (Apr 2026) — Agentic AI focus] → AgenticTechStack/thoughtworks-radar-vol34 (new), AgenticTechStack/README, AgenticFrameworks/solutions, Observability/tech-radar + 1 more — PDF upload
  * **New page**: `docs/AgenticTechStack/thoughtworks-radar-vol34.md`
  * Extended: `docs/AgenticTechStack/README.md`
  * Updated: `docs/AgenticFrameworks/solutions.md`
  * Extended: `docs/Observability/tech-radar.md`
  * Extended: `mkdocs.yml`

* **Ingest**: [A Practical Guide to Building Agents (OpenAI)] → DesignPatterns/openai-patterns, Concepts/agent-definition, ProductionBestPractices/security, AllThingsOpenAI/README — PDF upload
  * Major update: `docs/DesignPatterns/openai-patterns.md`
  * Extended: `docs/Concepts/agent-definition.md`
  * Extended: `docs/ProductionBestPractices/security.md`
  * Extended: `docs/AllThingsOpenAI/README.md`

* **Ingest**: [Agentic Architectural Patterns for Building Multi-Agent Systems (Arsanjani & Bustos, Packt 2026, ISBN 978-1-80602-957-0)] → DesignPatterns, MaturityModels, Architecture, ProductionBestPractices/security + 4 more — Local file
  * Created: `docs/DesignPatterns/arsanjani-patterns.md`
  * Created: `docs/MaturityModels/arsanjani-genai-maturity.md`
  * Extended: `docs/Architecture/components-selection.md`
  * Extended: `docs/Architecture/multi-agent-system.md`
  * Extended: `docs/ProductionBestPractices/security.md`
  * Extended: `docs/ProductionBestPractices/deployment.md`
  * Extended: `docs/ProductionBestPractices/testing-evaluations.md`
  * Extended: `docs/DesignPatterns/Readme.md`
  * *(+ 3 more files)*

* **Ingest**: [The 8 Levels of Agentic Engineering — Bassim Eledath] → Concepts/agentic-engineering-levels, AgentHarness/harness-engineering, index, mkdocs.yml — URL fetch
  * Created: `docs/Concepts/agentic-engineering-levels.md`
  * Extended: `docs/AgentHarness/harness-engineering.md`
  * Extended: `docs/index.md`
  * Updated: `mkdocs.yml`

## 2026-05-12

* **Ingest**: [Cognitive Architectures for Language Agents (CoALA) — arXiv:2309.02427] → AgentMemory/functional-tiers, AgentMemory/README, AgentMemory/ltm-strategies, AgentMemory/short-term + 2 more — URL fetch
  * Rewritten: `docs/AgentMemory/functional-tiers.md`
  * Updated: `docs/AgentMemory/README.md`
  * Updated: `docs/AgentMemory/ltm-strategies.md`
  * Updated: `docs/AgentMemory/short-term.md`
  * Updated: `docs/AgentMemory/research-papers.md`
  * Updated: `mkdocs.yml`

* **Restructure**: [Agent Memory vendor consolidation + Technology Radar] → AgentMemory/solutions, AgentMemory/README, AgentMemory/ltm-strategies, mkdocs.yml — Research synthesis
  * Created: `docs/AgentMemory/solutions.md`
  * Trimmed: `docs/AgentMemory/README.md`
  * Trimmed: `docs/AgentMemory/ltm-strategies.md`
  * Updated: `mkdocs.yml`
  * 🟢 Adopt: `Mem0`
  * 🟢 Adopt: `Graphiti (Zep)`
  * 🟢 Adopt: `AWS AgentCore Memory`
  * 🔵 Trial: `Letta (MemGPT)`
  * *(+ 4 more files)*

## 2026-05-10

* **Ingest**: [agenttrace GitHub repository] → Observability/solutions, Observability/Readme, ProductionBestPractices/observability — URL fetch
  * Extended: `docs/Observability/solutions.md`
  * Extended: `docs/Observability/Readme.md`
  * Extended: `docs/ProductionBestPractices/observability.md`

* **Ingest**: [The Anatomy of an Agent Harness — LangChain] → AgentHarness/agent-harness — URL fetch
  * Created: `docs/AgentHarness/agent-harness.md`

* **Ingest**: [Harness Engineering: Leveraging Codex in an Agent-First World — OpenAI] → AgentHarness/agent-harness, AgentHarness/harness-engineering — URL fetch
  * Extended: `docs/AgentHarness/agent-harness.md`
  * Created: `docs/AgentHarness/harness-engineering.md`

* **Ingest**: [Harness Engineering for Coding Agent Users — martinfowler.com] → AgentHarness/harness-engineering — URL fetch
  * Primary source: `docs/AgentHarness/harness-engineering.md`
  * Extended: `docs/AgentHarness/agent-harness.md`

* **Ingest**: [Mastering Multi-Agent Systems eBook.pdf] → Architecture/multi-agent-system, AgenticFrameworks/README, AgenticFrameworks/mastra, ContextEngineering/challenges + 4 more — `raw/Mastering Multi-Agent Systems eBook.pdf`
  * Extended: `docs/Architecture/multi-agent-system.md`
  * Extended: `docs/ContextEngineering/challenges.md`
  * Extended: `docs/ContextEngineering/strategies.md`
  * Extended: `docs/ProductionBestPractices/observability.md`
  * Extended: `docs/Observability/solutions.md`
  * Extended: `docs/AgenticFrameworks/README.md`
  * Created: `docs/AgenticFrameworks/mastra.md`
  * Updated: `docs/index.md`
  * *(+ 1 more files)*

## 2026-04-30

* **Ingest**: [awsmp-buiding-agentic-systems-module-4.pdf] → Architecture/multi-agent-system, AgentPlatforms/aws-agentcore, Standards/agent2agent, ProductionBestPractices/deployment + 3 more — `raw/4. awsmp-buiding-agentic-systems-module-4.pdf`
  * Extended: `docs/Architecture/multi-agent-system.md`
  * Extended: `docs/AgentPlatforms/aws-agentcore.md`
  * Extended: `docs/Standards/agent2agent.md`
  * Extended: `docs/ProductionBestPractices/deployment.md`
  * Extended: `docs/ProductionBestPractices/security.md`
  * Extended: `docs/ProductionBestPractices/observability.md`
  * Extended: `docs/ProductionBestPractices/state-memory.md`
  * Extended: `docs/ProductionBestPractices/deployment.md`
  * *(+ 8 more files)*

* **Ingest**: [Tool Use Context Engineering Cookbook — Anthropic] → ContextEngineering/anthropic, ContextEngineering/strategies, ProductionBestPractices/context-engineering, AllThingsAnthropic — URL fetch
  * Extended: `docs/ContextEngineering/anthropic.md`
  * Extended: `docs/ContextEngineering/strategies.md`
  * Extended: `docs/ProductionBestPractices/context-engineering.md`
  * Extended: `docs/AllThingsAnthropic/README.md`

* **Ingest**: [Context Graphs — Foundation Capital + arXiv:2406.11160v3] → ContextEngineering/context-graph — - URL fetch
  * Rewritten: `docs/ContextEngineering/context-graph.md`

* **Ingest**: [Introducing Gemini Enterprise Agent Platform (Google Cloud blog)] → AgentPlatforms, AllThingsGoogle, AgenticFrameworks, Concepts + 3 more

## 2026-04-28

* **Ingest**: [Context Engineering Meetup-Lance-Martin.pptx] → ContextEngineering — `raw/Context Engineering Meetup-Lance-Martin.pptx`
  * Rewritten: `docs/ContextEngineering/README.md`
  * Rewritten: `docs/ContextEngineering/challenges.md`
  * Rewritten: `docs/ContextEngineering/strategies.md`
  * Rewritten: `docs/ContextEngineering/manus.md`
  * Rewritten: `docs/ContextEngineering/anthropic.md`
  * Rewritten: `docs/ContextEngineering/langgraph.md`
  * Rewritten: `docs/ContextEngineering/devin.md`

## 2026-04-27

* **Ingest**: [Agentic-AI-Knowledge-Base-2026-DRAFT.docx] → AgentMemory, AgenticFrameworks, Benchmarks, EvaluationFrameworks + 4 more — `raw/Agentic-AI-Knowledge-Base-2026-DRAFT.docx`
  * Updated: `docs/AgentMemory/functional-tiers.md`
  * Updated: `docs/AgentMemory/ltm-strategies.md`
  * Updated: `docs/AgentMemory/research-papers.md`
  * Updated: `docs/AgentMemory/short-term.md`
  * Updated: `docs/AgenticFrameworks/README.md`
  * Updated: `docs/AgenticFrameworks/autogpt.md`
  * Updated: `docs/AgenticFrameworks/haystack.md`
  * Updated: `docs/AgenticFrameworks/pydantic-ai.md`
  * *(+ 17 more files)*

## 2025-12-04

* **Ingest**: [AI Engineering: Building Applications with Foundation Models (Chip Huyen, O'Reilly)] → Concepts/ai-engineering.md (new), EvaluationFrameworks/ai-as-judge.md (new), ReferenceArchitecture/ai-engineering-architecture.md (new), PromptEngineering/README.md + 7 more — `raw/AIEngineering.pdf`
  * Created: `docs/Concepts/ai-engineering.md`
  * Created: `docs/EvaluationFrameworks/ai-as-judge.md`
  * Created: `docs/ReferenceArchitecture/ai-engineering-architecture.md`
  * Full rewrite: `docs/PromptEngineering/README.md`
  * Extended: `docs/RAG/Readme.md`
  * Extended: `docs/Concepts/agent-definition.md`
  * Extended: `docs/EvaluationFrameworks/llm-frameworks.md`
  * Extended: `docs/ProductionBestPractices/cost-management.md`
  * *(+ 3 more files)*

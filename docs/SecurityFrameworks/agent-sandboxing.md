---
type: Playbook
title: Agent Sandboxing
description: "Sandboxing is the practice of running agent-invoked code or tools in an isolated execution environment that constrains what resources the process can access"
tags: [security, agentic-ai]
timestamp: 2026-12-27T00:00:00Z
---
# Agent Sandboxing

## Overview

Sandboxing is the practice of running agent-invoked code or tools in an isolated execution environment that constrains what resources the process can access. As agents increasingly execute arbitrary code, invoke third-party MCP servers, and operate multi-step tool chains, sandboxing becomes a foundational security control — limiting the blast radius of a compromised tool, a malicious prompt injection payload, or an unintended side effect.

The core guarantee a sandbox provides: **a process running inside it cannot access filesystem paths, network endpoints, or system calls that the sandbox policy does not explicitly allow**, regardless of what instructions it receives at runtime.

## Isolation Taxonomy

Agent sandboxes exist across four tiers, trading isolation strength against startup speed and operational complexity:

| Tier | Mechanism | Isolation Strength | Startup Speed | Examples |
|---|---|---|---|---|
| **OS-level policy** | Kernel syscall filters, seccomp, Seatbelt, namespace jails | Medium | <10 ms | srt, nsjail, bubblewrap |
| **Container** | Linux namespaces + cgroups; shared host kernel | Medium | <100 ms | Docker, gVisor (userspace kernel overlay) |
| **MicroVM** | Hardware virtualization (KVM); minimal guest kernel | High | 100–500 ms | Firecracker, Kata Containers |
| **Cloud-hosted sandbox** | Managed sandbox-as-a-service; isolation handled by provider | High (opaque) | <1 s (warm) | E2B, Daytona, Modal |

Choosing a tier is primarily a tradeoff between the **trust level** of the code being executed and the **latency budget** of the agent workflow.

## Solutions by Architecture

A second way to read the market is by what the product is built around. Details for each are under [Solution Landscape](#solution-landscape).

| Group | Built around | Solutions |
|---|---|---|
| Policy- and identity-first runtimes | What the agent may reach, and with whose credentials | [OpenShell](openshell.md), [Agent Substrate](../Standards/k8s-agent-sandbox.md#agent-substrate-new-separate-open-source-project) |
| Managed microVM and snapshot SDKs | Disposable or resumable machines behind an API | E2B, Daytona, Vercel Sandbox, Cloudflare Sandbox, Prime Sandboxes |
| GPU-capable and persistent workspaces | Long-lived state, attached volumes, accelerators | Modal, Northflank, Fly.io Sprites, CreateOS, DigitalOcean Managed Agents |
| Local and local-to-cloud containment | Coding agents on developer machines | Docker Sandboxes, Microsoft Execution Containers, Anthropic srt |
| Self-hosted and Kubernetes-native | Running the whole stack yourself | Kubernetes Agent Sandbox, OpenSandbox, E2B Embed, BoxLite, microsandbox |

| Primary need | Options to evaluate first |
|---|---|
| Multi-tenant agents on Kubernetes with per-actor identity | Agent Substrate; Kubernetes Agent Sandbox with Kata or gVisor |
| Declared policy, request inspection and audit | OpenShell |
| MicroVMs with pause, resume and fork | E2B, Daytona, CreateOS |
| GPUs inside the sandbox | Modal, Daytona, Northflank |
| Persistent workspaces | Northflank, Fly.io Sprites, Daytona |
| Coding agents that move from laptop to cloud | Docker Sandboxes with Cloud Sandboxes |
| Open source and self-hosted | OpenShell, OpenSandbox, E2B Embed, BoxLite, microsandbox |

These are starting points for evaluation, not rankings. Product capabilities in this area change quickly; the facts on this page were checked in December 2026 against the linked sources.

## Solution Landscape

### Cloud-Hosted Sandboxes

Managed services that provide on-demand isolated execution environments via API. The provider owns the isolation layer; teams consume sandboxes as a primitive.

#### E2B

[E2B](https://github.com/e2b-dev/e2b) is an open-source infrastructure platform for running AI-generated code in secure, isolated cloud sandboxes. Agents start a sandbox, execute commands or code via SDK, and destroy it when done — the provider handles all isolation.

| Attribute | Detail |
|---|---|
| Deployment model | E2B Cloud; bring-your-own-cloud on AWS, GCP or Azure for Enterprise customers ([BYOC](https://docs.e2b.dev/byoc)); self-hosted single machine with [E2B Embed](https://github.com/e2b-dev/runtime/tree/main/embed) |
| SDK languages | Python, TypeScript/JavaScript |
| Primary use case | AI code interpreter; executing untrusted LLM-generated code |
| GitHub stars | ~12.4k |
| License | Open-source (Apache-2.0 core) |

- **Strengths**: Simple API; no infrastructure knowledge required; purpose-built for AI agent code execution
- **State**: Pause and resume, plus forking a running sandbox with its filesystem and memory, up to 20 copies per call ([forking](https://docs.e2b.dev/sandbox/fork))
- **Credentials**: An egress proxy outside the sandbox adds stored secrets to matching outbound requests ([secrets](https://docs.e2b.dev/secrets))
- **Isolation**: Firecracker microVMs ([runtime](https://github.com/e2b-dev/runtime))
- **Limitations**: CPU only, with no GPU option ([GPU support](https://docs.e2b.dev/faq/gpu-support)); managed BYOC is Enterprise only
  *(Updated: previously listed self-hosting through Terraform and cloud-only limitations)*

#### Daytona

[Daytona](https://www.daytona.io/docs/) provides sandboxes for AI-generated code and agent workflows. Its documentation describes each sandbox as a hardware-isolated virtual machine with its own kernel; Linux sandboxes run as Firecracker microVMs ([sandboxes](https://www.daytona.com/docs/sandboxes)).

| Attribute | Detail |
|---|---|
| Deployment model | Managed cloud; bring-your-own-compute regions on the Enterprise plan ([BYOC](https://www.daytona.com/docs/bring-your-own-compute)) |
| SDK languages | Python, TypeScript, Ruby, Go, Java |
| Isolation | Virtual machine per sandbox |
| State | Pause, resume, fork and snapshots for CPU sandboxes |
| GPU | Dedicated GPUs; GPU sandboxes are ephemeral and support no pause or fork |
| License | Proprietary since June 2026 |

*(Updated: previously listed as open source under Apache-2.0 and self-hostable. The [daytonaio/daytona](https://github.com/daytonaio/daytona) repository states that core development moved to a private codebase in June 2026; the last open release, v0.190.0, remains available without support.)*

- **Strengths**: Kernel-level isolation; resumable state for multi-step agents; broad SDK coverage; GPU option
- **Limitations**: Closed-source core; self-operated compute needs the Enterprise plan

#### Modal

[Modal](https://modal.com) is a cloud execution platform targeting ML/AI workloads. It runs Python functions in isolated containers with GPU access, and is commonly used to give agents access to compute-intensive tools (model inference, batch jobs) in a sandboxed environment.

| Attribute | Detail |
|---|---|
| Deployment model | Fully managed cloud |
| Primary language | Python |
| Isolation | gVisor, or a VM runtime; GPU sandboxes run on gVisor only ([resources](https://modal.com/docs/guide/sandbox-resources)) |
| Network and state | Outbound policies by domain or CIDR ([networking](https://modal.com/docs/guide/sandbox-networking)); filesystem and directory snapshots, memory snapshots in Alpha ([snapshots](https://modal.com/docs/guide/sandbox-snapshots)) |
| Key differentiator | GPU support; fast cold-start; pay-per-use |
| Primary use case | Compute-intensive agent tools; model inference sandboxing |

- **Strengths**: GPU access; low operational overhead; per-invocation billing
- **Limitations**: Managed cloud only; outbound access is open unless a policy or `block_network` restricts it; GPU sandboxes can be preempted
  *(Updated: previously said container-only isolation with limited network policy)*

#### LangSmith Sandboxes

[LangSmith Sandboxes](https://www.langchain.com/langsmith/sandboxes) (launched in Private Preview) are secure, ephemeral environments for running untrusted agent-generated code, built by LangChain. Each sandbox runs in a hardware-virtualized microVM with kernel-level isolation between sandboxes — a stronger guarantee than shared-namespace containers.

| Attribute | Detail |
|---|---|
| Deployment model | Fully managed cloud (LangSmith) |
| Isolation mechanism | Hardware-virtualized microVM per sandbox |
| SDK languages | Python, TypeScript (LangSmith SDK) |
| Framework coupling | Framework-agnostic — works with any agent framework or none; integrates natively with Deep Agents |
| Credential handling | Authentication Proxy — sandboxes reach external services through the proxy, so secrets never enter the sandbox runtime |
| Primary use case | Untrusted agent code execution; horizontally scaled evals where each trial gets a fresh, state-isolated sandbox |
| Status | Private Preview |

- **Strengths**: Single-line-of-code setup for teams already on the LangSmith SDK (tracing or deployment); each eval trial runs in its own sandbox so trials never share state, enabling hundreds of parallel runs; credentials never touch the sandbox thanks to the Authentication Proxy
- **Limitations**: Private Preview — not yet generally available; tied to the LangSmith platform for provisioning and billing
- **Agent relevance**: Used as one of the pluggable sandbox providers behind the [Harbor](../EvaluationFrameworks/platforms.md#harbor) evaluation harness for distributed, parallel agent benchmark execution

#### Docker Sandboxes

[Docker Sandboxes](https://www.docker.com/products/docker-sandboxes/) is a dedicated product for running AI coding agents in disposable, isolated microVM environments on a developer's local machine. It is distinct from standard Docker containers: each sandbox is a full microVM with a hard security boundary from the host, not just a namespaced container.

| Attribute | Detail |
|---|---|
| Deployment model | Local developer machine; [Cloud Sandboxes](https://www.docker.com/blog/introducing-cloud-sandboxes-start-on-your-laptop-finish-in-the-cloud/) (September 2026, pay-as-you-go) run the same model hosted, and `sbx move` carries a sandbox between the two |
| Isolation mechanism | MicroVM per agent session |
| Supported agents | Claude Code, Gemini CLI, Copilot CLI, Codex, OpenCode, Kiro (and custom) |
| Install (macOS) | `brew trust docker/tap && brew install docker/tap/sbx` |
| Install (Windows) | `winget install Docker.sbx` |
| Docker Desktop required | No |
| License | Proprietary (free to get started; team/enterprise admin controls require talking to Docker) |

Key capabilities:
- **YOLO mode safely** — enables `--dangerously-skip-permissions` (no approval prompts) without risk to the host, because the agent runs inside a microVM rather than directly on the machine
- **Agents can use Docker inside sandboxes** — agents can spin up their own containers within the sandbox environment
- **Real dev environment** — agents can install packages, modify configs, and run services unattended; only the project workspace is mounted in
- **Customizable controls** — fine-grained network, filesystem, and resource limits; enterprise tier adds centralized admin configuration for team-wide policies
- **Disposable by default** — faster to spin up than VMs; tear down with one command

- **Strengths**: Zero-friction local setup; no Kubernetes required; works with all major coding agents; microVM isolation is stronger than standard Docker containers; purpose-built for the agentic coding workflow
- **Limitations**: Cloud sessions run for one hour by default and at most 24 hours; team-level governance requires contacting Docker
  *(Updated: previously described as local-only)*
- **Agent relevance**: The primary use case is giving AI coding agents (Claude Code, Gemini CLI, Kiro, etc.) unattended execution without risking the developer's host machine

#### Kubernetes Agent Sandbox (kubernetes-sigs)

[Agent Sandbox](https://agent-sandbox.sigs.k8s.io/) is a Kubernetes-native platform for managing isolated, stateful, singleton workloads — purpose-built for AI agent runtimes, development environments, and scenarios that demand long-running containers with a stable identity. It is a formal Kubernetes SIG Apps subproject (`kubernetes-sigs/agent-sandbox`).

| Attribute | Detail |
|---|---|
| Deployment model | Self-hosted on any Kubernetes cluster |
| Isolation backends | Standard containers, gVisor (userspace kernel), Kata Containers (VM-grade hardware virtualization) |
| Provisioning speed | Pre-warmed pools via `SandboxWarmPool` — sub-millisecond sandbox assignment |
| SDK languages | Python, Go |
| License | Apache-2.0 |
| Status | Active (last updated April 2026) |

Key capabilities beyond standard Pods:
- **`SandboxWarmPool`** — pre-warmed pod pools eliminate cold-start latency; sandboxes are handed out in milliseconds rather than waiting for pod scheduling
- **Hibernation & resume** — sandboxes pause on idle and resume automatically on incoming network connections; compute cost during idle periods drops to near-zero while state is preserved
- **Stable identity** — each Sandbox has a stable DNS hostname and optional PVC-backed persistent storage that survives restarts; agents reconnect without application-level re-initialization
- **Scheduled deletion** — TTL-based automatic cleanup via the controller
- **Filesystem and volume APIs** — Python/Go SDKs expose read/write/list/transfer operations directly into sandboxes; volumes can be mounted for persistent data

- **Strengths**: Kubernetes-native (RBAC, namespaces, network policies all apply); runtime-agnostic isolation; WarmPool solves cold-start for interactive agent workloads; first-class Python and Go SDKs; no vendor lock-in
- **Limitations**: Requires an existing Kubernetes cluster; operational complexity of cluster management; isolation strength depends on chosen backend (gVisor or Kata required for strong guarantees)
- **Agent relevance**: Suitable as the execution layer for multi-tenant agent platforms on Kubernetes, CI/CD agent pipelines, coding agents, computer-use agents, and long-running agent environments (OpenClaw on Agent Sandbox is a documented use case)

See [Kubernetes Agent Sandbox](../Standards/k8s-agent-sandbox.md) for full architecture detail including GKE productization and Agent Substrate.

#### AWS Lambda MicroVMs

[AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-microvms-guide.html) executes every function invocation inside a dedicated Firecracker microVM (see [Firecracker](#firecracker-aws) below), giving agent tool calls hardware-virtualization-level isolation without managing VMs directly. As a managed cloud sandbox it sits alongside E2B, Daytona, and Modal — the isolation mechanism is the same microVM tier as raw Firecracker, but consumed as a fully managed, pay-per-invocation service rather than self-operated infrastructure.

| Attribute | Detail |
|---|---|
| Deployment model | Fully managed cloud (AWS) |
| Isolation mechanism | Firecracker microVM per invocation |
| Max runtime | Up to 8 hours per invocation |
| Max memory | Up to 10 GB (aligned to standard Lambda limits) |
| Cold start overhead | ~100–200 ms added vs. standard Lambda cold start |
| Burst scaling | Up to 4x vertical burst scaling |
| Lifecycle control | Configurable auto-suspend and auto-resume |

- **Strengths**: No infrastructure to operate; integrates directly with the broader AWS agent stack (Bedrock AgentCore, Step Functions); auto-suspend/resume reduces idle cost for long-running agent sessions
- **Limitations**: AWS-only; the added cold-start overhead versus standard Lambda matters for latency-sensitive single-tool-call agent loops
- **Agent relevance**: Suitable for AWS-native agent platforms needing per-invocation hardware isolation for tool execution without standing up Firecracker themselves

#### kosa8

[kosa8](https://kosa8.com) describes itself as "Zero Trust cybersecurity infrastructure for AI agents" ([docs](https://docs.kosa8.com/)). Each sandbox is a virtual machine with its own kernel, disk and private network; the network guard, egress broker, policy and audit log run in the `kosa8d` service on the host, outside the sandbox ([How kosa8 works](https://docs.kosa8.com/guides/how-it-works/), [Securing an agent](https://docs.kosa8.com/guides/secure-agents/)). It is a commercial product with a free Starter tier ([pricing](https://kosa8.com/pricing/)).

| Attribute | Detail |
|---|---|
| Deployment model | Managed cloud (kosa8 Cloud); local or self-hosted via `kosa8d` on macOS (Apple silicon), x86-64 Linux and Windows 11 via WSL2 (preview) ([install](https://docs.kosa8.com/guides/install/)); air-gapped installs ([air-gapped](https://docs.kosa8.com/guides/air-gapped/)) |
| Isolation mechanism | MicroVM per sandbox with its own kernel: Apple Virtualization framework on macOS, Cloud Hypervisor on KVM on Linux ([install](https://docs.kosa8.com/guides/install/)) |
| Network policy | No network, or an allow-list of hosts and networks enforced on the host ([Network rules](https://docs.kosa8.com/guides/network/)) |
| Credential handling | Host-side egress broker holds API keys and adds them to outbound requests; the sandbox holds only a placeholder ([Keep API keys out of the sandbox](https://docs.kosa8.com/guides/credentials/)) |
| Human approval | Tool-call rules can allow, deny or hold a call for a person's approval based on its arguments ([Tool rules](https://docs.kosa8.com/guides/tool-rules/)) |
| Audit | Hash-chained log of brokered requests, commands and tool decisions, with each entry also signed; checked with `kosa8 audit verify` ([The audit log](https://docs.kosa8.com/guides/audit/)) |
| State | Checkpoint, rewind and fork a running sandbox, memory and processes included ([Fork, checkpoints and rewind](https://docs.kosa8.com/concepts/fork-rewind/)) |
| Interfaces | CLI, HTTP API, MCP server ([kosa8 Cloud MCP server](https://docs.kosa8.com/guides/cloud-mcp/)), Docker Engine API ([JavaScript paths](https://docs.kosa8.com/guides/js-overview/)) |
| SDK languages | Python, TypeScript, Go, Ruby, Java (MIT licensed) ([SDKs](https://docs.kosa8.com/guides/sdks/)) |
| License | Proprietary runtime; SDKs MIT |

- **Strengths**: Same sandbox model on a laptop, on owned servers and in the managed cloud; credentials and policy enforcement sit on the host rather than in the sandbox; checkpoint and fork support multi-step agents and parallel rollouts
- **Limitations**: Closed-source runtime; Windows support is in preview through WSL2; Docker Engine API containers run in a shared engine VM rather than a microVM each ([JavaScript paths](https://docs.kosa8.com/guides/js-overview/)); the vendor's own docs note that request bodies to an allowed host are not inspected ([Securing an agent](https://docs.kosa8.com/guides/secure-agents/))
- **Agent relevance**: Coding agents, tests and RL rollouts that need a network allow-list, keys kept outside the sandbox, and an audit record of what the agent did

#### Depot Sandboxes

[Depot Sandboxes](https://depot.dev/docs/sandboxes/overview) are managed Linux microVMs for running code, tests and agents. Teams can control them from their own code with the Sandbox SDK, or connect Claude Code, Claude Managed Agents, OpenAI, Devin or Amp so the agent's commands run on Depot ([Managed Agents](https://depot.dev/docs/managed-agents/overview)). It is a commercial product with a 7-day trial.

| Attribute | Detail |
|---|---|
| Deployment model | Managed cloud |
| Isolation mechanism | MicroVM per sandbox, x86-64 or ARM64; Docker can run inside ([overview](https://depot.dev/docs/sandboxes/overview)) |
| Resources | 2 to 64 vCPUs through the SDK; default 2 vCPUs, 4 GB memory, 100 GB disk ([SDK reference](https://depot.dev/docs/api/sandbox-sdk-reference)) |
| Max runtime | 24 hours; default timeout 120 minutes ([SDK reference](https://depot.dev/docs/api/sandbox-sdk-reference)) |
| Network policy | Allow or deny rules by hostname, domain, IP or CIDR, assignable to Managed Agents connections, with logs of DNS lookups and outbound connections ([Network policies](https://depot.dev/docs/network-policies)) |
| Private services | Sandboxes can join the organization's Tailscale tailnet ([Tailscale](https://depot.dev/docs/integrations/tailscale)) |
| State | File snapshots of the home directory and `/workspace`, up to 25 GiB ([Snapshot and resume](https://depot.dev/docs/api/sandbox-sdk-reference#snapshot-and-resume)) |
| SDK languages | TypeScript/JavaScript (Node.js 20+) |
| License | Proprietary service; SDK MIT ([depot/sandbox-sdk](https://github.com/depot/sandbox-sdk)) |

- **Strengths**: Works with existing agent providers without running workers yourself; outbound rules and network logs for agent runs; build caches carry over between runs
- **Limitations**: Linux only; no Python SDK; snapshots keep files, not running processes or memory; standard container images can't be booted directly ([custom images](https://depot.dev/docs/api/sandbox-sdk-reference)); a stopped sandbox can't be restarted
- **Agent relevance**: Coding agents that need to build and test real projects, including Docker builds, away from a developer's laptop

---

### More Managed Platforms

| Platform | Isolation | What stands out | Watch for |
|---|---|---|---|
| [Vercel Sandbox](https://vercel.com/docs/sandbox/concepts/security) | Firecracker microVM | Egress firewall that can add credentials outside the sandbox ([credentials](https://vercel.com/docs/sandbox/concepts/credentials)); persistent sandboxes | Outbound access is open by default |
| [Cloudflare Sandbox](https://developers.cloudflare.com/sandbox/sdk/concepts/security/) | Separate VM per sandbox | Outbound handlers in Workers attach secrets and apply allow-lists ([outbound traffic](https://developers.cloudflare.com/sandbox/sdk/guides/outbound-traffic/)) | Tied to the Workers platform |
| [Prime Sandboxes](https://www.primeintellect.ai/blog/sandboxes) | MicroVM | Built for RL rollouts and evals; new accounts start at 1,024 concurrent sandboxes | GPU sandboxes announced as coming soon |
| [Northflank](https://northflank.com/docs/v1/application/sandboxes/sandboxes-on-northflank) | MicroVM; gVisor for GPU workloads on Northflank Cloud | GPUs, persistent volumes, bring-your-own-cloud | Storage without a volume is lost on restart |
| [Fly.io Sprites](https://docs.sprites.dev/) | Persistent Linux VM | Hibernates when idle with no compute charge; filesystem checkpoints | Storage and checkpoints are still billed ([billing](https://docs.sprites.dev/reference/billing)) |
| [CreateOS Sandbox](https://github.com/NodeOps-app/createos-sandbox) | Firecracker microVM | Pause, resume and fork; domain and IP allow-lists; Apache-2.0 and self-hostable | Self-hosting needs KVM hosts, PostgreSQL and object storage |
| [DigitalOcean Managed Agents](https://investors.digitalocean.com/news/news-details/2026/DigitalOcean-Launches-Managed-Agents-Bringing-Agent-Execution-Tool-Access-and-Inference-Together-on-One-Cloud/default.aspx) | Hardware-isolated runtime per session | Durable sessions with pause and fork, brokered credentials, human approval | Public preview since September 2026 |

---

### Policy- and Identity-First Runtimes

- **[OpenShell](openshell.md)**: enforces declared filesystem, network and process policies and adds credentials only at approved endpoints. Apache-2.0; a CNCF Sandbox project since November 2026.
- **[Agent Substrate](../Standards/k8s-agent-sandbox.md#agent-substrate-new-separate-open-source-project)**: suspends and resumes actors in gVisor or microVM workers on Kubernetes, with per-actor SPIFFE identity and no credentials inside the sandbox. Apache-2.0, pre-1.0; a CNCF Sandbox project since November 2026 ([CNCF announcement](https://www.cncf.io/announcements/2026/11/10/cncf-hits-major-milestones-with-global-community-growth-record-industry-investment-and-a-new-generation-of-projects-to-build-ai-systems-in-production/)).

---

### Local Containment and Self-Hosted Runtimes

#### Microsoft Execution Containers (MXC)

[MXC](https://github.com/microsoft/mxc) is an SDK (Rust, .NET, Node) that runs model output, plugins and tools under one containment policy on Windows, Linux and macOS, using backends such as process containers, WSL containers, Bubblewrap and Seatbelt. Microsoft [announced general availability](https://blogs.windows.com/windowsdeveloper/2026/10/07/microsoft-execution-containers-policy-driven-containment-for-ai-agents/) in October 2026; the repository still marks several backends, including MicroVM, as experimental. Isolation strength depends on the backend chosen.

#### OpenSandbox

[OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) is an Apache-2.0 [Agentic AI Foundation project](https://aaif.io/projects/opensandbox) that exposes one sandbox API for code, commands, files, browsers and desktops, starting locally on Docker and deploying on Kubernetes.

#### BoxLite and microsandbox

[BoxLite](https://github.com/boxlite-ai/boxlite) (Apache-2.0) embeds hardware-isolated microVMs that run OCI images without a daemon, with egress restriction and host-side secret injection. Its usage reporting is on by default; set `BOXLITE_TELEMETRY=off` to disable it. [microsandbox](https://github.com/superradcompany/microsandbox) (Apache-2.0) runs local microVMs on Linux, macOS and Windows with fork, snapshot and secrets that stay outside the VM.

---

### Infrastructure Primitives

Lower-level tools that implement isolation via OS or hypervisor mechanisms. These form the foundation that cloud-hosted services build on top of, and can be used directly when fine-grained policy control is needed.

#### Anthropic Sandbox Runtime (srt)

[srt](https://github.com/anthropic-experimental/sandbox-runtime) enforces filesystem and network restrictions at the OS level without a container. Its primary use case is wrapping individual MCP server processes in a least-privilege policy envelope.

| Attribute | Detail |
|---|---|
| Tier | OS-level policy |
| macOS mechanism | `sandbox-exec` with dynamically generated Seatbelt profiles |
| Linux mechanism | `bubblewrap` with network namespace isolation |
| Network filtering | HTTP and SOCKS5 proxies; allow-list only |
| Install | `npm install -g @anthropic-ai/sandbox-runtime` |
| License | Apache-2.0 |

See [Anthropic Sandbox Runtime](./anthropic-sandbox-runtime.md) for full detail.

#### Firecracker (AWS)

[Firecracker](https://github.com/firecracker-microvm/firecracker) is a virtual machine monitor (VMM) that uses KVM to create microVMs. It powers AWS Lambda and AWS Fargate. Each microVM boots in milliseconds, has a minimal attack surface (no unnecessary devices), and is isolated at the hardware virtualization boundary.

| Attribute | Detail |
|---|---|
| Tier | MicroVM |
| Isolation mechanism | KVM hardware virtualization + seccomp filters + Jailer (cgroup/namespace) |
| Startup time | ~125 ms (cold), < 5 ms (restored snapshots) |
| Default resources | 1 vCPU, 128 MiB RAM (configurable) |
| License | Apache-2.0 |
| Adoption | Powers AWS Lambda and AWS Fargate |

- **Strengths**: Near-VM isolation with near-container startup speed; used at massive scale; snapshot/restore support
- **Limitations**: Linux KVM host required; not a drop-in container replacement; operational complexity
- **Agent relevance**: Suitable for per-agent-run microVM isolation where strong multi-tenant security is required

#### gVisor (Google)

[gVisor](https://github.com/google/gvisor) is an application kernel written in Go that runs in userspace and intercepts system calls before they reach the host kernel. Its OCI runtime (`runsc`) integrates with Docker and Kubernetes as a drop-in replacement for `runc`.

| Attribute | Detail |
|---|---|
| Tier | Container (userspace kernel overlay) |
| Isolation mechanism | Syscall interception and re-implementation in Go (Sentry + Gofer processes) |
| Container integration | OCI-compatible; `runsc` runtime for Docker/Kubernetes |
| Performance overhead | 10–30% for syscall-heavy workloads |
| License | Apache-2.0 |
| Adoption | Used in Google Cloud Run, GKE Sandbox |

- **Strengths**: Strong reduction in host kernel attack surface vs. standard containers; OCI-compatible; no hardware virtualization required
- **Limitations**: Performance penalty from syscall interception; some Linux syscalls not yet implemented
- **Agent relevance**: Drop-in hardening for containerized agent tools in Kubernetes clusters; used in Cloud Run for agent deployments

#### Kata Containers

[Kata Containers](https://github.com/kata-containers/kata-containers) wraps each container in a lightweight VM using hardware virtualization (Intel VT-x, AMD SVM, ARM Hyp), combining VM-grade isolation with container-like operations. It implements the containerd shimv2 API, making it transparent to container orchestrators.

| Attribute | Detail |
|---|---|
| Tier | MicroVM (container-wrapped) |
| Isolation mechanism | Hypervisor-based (supports QEMU, Cloud Hypervisor, Firecracker as VMM) |
| Container integration | containerd shimv2; OCI-compatible |
| Multi-arch | x86_64, aarch64, ppc64le, s390x |
| License | Apache-2.0 |

- **Strengths**: VM-grade isolation with Kubernetes-native operation; supports Firecracker as the underlying VMM for ultra-fast boot
- **Limitations**: Requires hardware virtualization support; higher resource overhead than gVisor
- **Agent relevance**: Suitable for multi-tenant agent platforms where Kubernetes is the orchestration layer and strong workload separation is required

#### nsjail (Google)

[nsjail](https://github.com/google/nsjail) is a lightweight process isolation tool using Linux namespaces, cgroup, and seccomp-bpf. Used by Google's infrastructure to sandbox arbitrary processes with fine-grained policy control.

| Attribute | Detail |
|---|---|
| Tier | OS-level policy |
| Isolation mechanism | Linux namespaces (PID, network, mount, UTS, IPC) + cgroups + seccomp-bpf |
| Deployment | Linux only; binary or Docker-based |
| License | Apache-2.0 |

- **Strengths**: Very low overhead; fine-grained syscall policy; no daemon required
- **Limitations**: Linux only; requires familiarity with seccomp policy authoring; less MCP-specific tooling than `srt`
- **Agent relevance**: Appropriate for sandboxing agent-invoked shell scripts or CLI tools on Linux hosts where container overhead is unacceptable

---

## Comparison Summary

| Solution | Type | Startup | Isolation Level | Agent-Native | OS Support | License |
|---|---|---|---|---|---|---|
| **E2B** | Cloud SaaS | < 1 s (warm) | High (provider-managed) | Yes — code interpreter focus | Cloud | Apache-2.0 |
| **Daytona** | Cloud SaaS / Enterprise BYOC | < 90 ms (vendor claim) | High (VM) | Yes — agent workflow focus | Cloud | Proprietary (since June 2026) |
| **Modal** | Cloud SaaS | < 1 s (warm) | High (gVisor or VM) | Partial — compute focus | Cloud | Proprietary |
| **LangSmith Sandboxes** | Cloud SaaS (Private Preview) | Not published | High (microVM) | Yes — untrusted agent code & eval scaling | Cloud | Proprietary |
| **AWS Lambda MicroVMs** | Cloud (managed) | ~100–200 ms added cold start | Very High (Firecracker microVM) | Partial — general serverless, AWS-native agent stacks | Cloud (AWS) | Proprietary (managed service) |
| **kosa8** | Cloud SaaS / Local / Self-hosted | Seconds | High (microVM) | Yes — agent sandboxes with host-side egress control and key brokering | macOS, Linux, Windows (WSL2, preview), Cloud | Proprietary (SDKs MIT) |
| **Depot Sandboxes** | Cloud SaaS | Not published | High (microVM) | Yes — coding agents that build and test code | Cloud (Linux) | Proprietary (SDK MIT) |
| **Docker Sandboxes** | Local (developer machine) | Fast (sub-VM) | High (microVM) | Yes — local AI coding agents (Claude Code, Kiro, Gemini CLI, etc.) | macOS, Windows, Cloud | Proprietary |
| **Kubernetes Agent Sandbox** | Self-hosted (Kubernetes) | < 1 ms (warm pool) | Configurable: Low→Very High | Yes — multi-tenant k8s agent platforms | Any Kubernetes cluster | Apache-2.0 |
| **Anthropic srt** | OS-level | < 10 ms | Medium (policy-based) | Yes — MCP server focus | macOS, Linux | Apache-2.0 |
| **Firecracker** | MicroVM | ~125 ms | Very High (KVM) | No — infrastructure primitive | Linux (KVM) | Apache-2.0 |
| **gVisor** | Container (userspace kernel) | < 100 ms | High (syscall interception) | No — infrastructure primitive | Linux | Apache-2.0 |
| **Kata Containers** | MicroVM + Container | ~200–500 ms | Very High (hypervisor) | No — infrastructure primitive | Linux | Apache-2.0 |
| **nsjail** | OS-level | < 10 ms | Medium (namespace+seccomp) | No — general-purpose | Linux | Apache-2.0 |
| **Docker (standard containers)** | Container | < 100 ms | Low–Medium (namespaces) | No — general-purpose | Linux, macOS, Windows | Apache-2.0 |

## Selection Guide

| Requirement | Recommended Approach |
|---|---|
| Sandbox individual MCP server processes on a developer machine | Anthropic srt (`npm install -g @anthropic-ai/sandbox-runtime`) |
| Run AI coding agents (Claude Code, Kiro, Gemini CLI) unattended on a local machine | Docker Sandboxes (`brew install docker/tap/sbx`) — microVM isolation, no Docker Desktop required |
| Execute AI-generated code in cloud with minimal setup | E2B (SDK-first, cloud-native) |
| Multi-step agent workflows with persistent state across steps | Daytona or E2B (pause, resume and fork) |
| Compute-intensive agent tools (GPU, ML inference) | Modal |
| Horizontally scaling agent evals with per-trial state isolation | LangSmith Sandboxes (fresh sandbox per trial, Authentication Proxy for credentials) |
| Multi-tenant Kubernetes agent platform needing configurable isolation | Kubernetes Agent Sandbox (WarmPool + gVisor or Kata backends) |
| Multi-tenant Kubernetes agent platform needing VM-grade isolation (non-k8s) | gVisor (drop-in) or Kata Containers (stronger) |
| Serverless agent invocations at scale (own AWS infrastructure) | Firecracker microVMs |
| Serverless agent invocations on AWS without operating Firecracker directly | AWS Lambda (managed microVM per invocation, configurable auto-suspend/resume) |
| Sandboxing CLI tools / shell commands on Linux with zero overhead | nsjail |
| Rapid prototype; already using Docker | Docker standard containers + resource limits (lowest bar; not sufficient for high-trust scenarios) |

## Best Practices

| Challenge | Description | Solution |
|---|---|---|
| Choosing isolation tier | Mismatch between threat model and sandbox strength | Map trust level of code to isolation tier: dev tooling → OS-level; untrusted user code → microVM or cloud-hosted |
| Sandbox escape via network | A sandboxed process phones home or exfiltrates data | Apply allow-list network policy at every tier; use proxy-based filtering (srt, Daytona) |
| Cold-start latency in agent loops | Spinning up a new sandbox per tool call adds hundreds of ms | Use warm sandbox pools (E2B, Daytona) or snapshot/restore (Firecracker) to amortize startup cost |
| State persistence across agent steps | Agent needs to write a file in step 1 and read it in step 2 | Use stateful sandbox sessions (Daytona snapshots, E2B persistent filesystems) rather than ephemeral per-call sandboxes |
| Observability gap | Sandbox violations and resource usage not visible in agent traces | Pipe sandbox violation logs and resource metrics into your observability stack alongside agent traces |
| Resource exhaustion (CPU/RAM) | Runaway sandbox process consumes host resources | Set hard cgroup limits (CPU, memory, disk I/O) at the sandbox layer; cloud-hosted services handle this automatically |
| Credential leakage into sandbox | Secrets injected into sandbox environment variables can be exfiltrated | Never inject long-lived credentials; use IAM role-based short-lived tokens; restrict sandbox network egress to prevent exfiltration |
| Over-trusting containers | Standard Docker containers share the host kernel; a kernel exploit breaks isolation | Upgrade to gVisor or Kata Containers for untrusted code; reserve plain Docker for fully-trusted internal tools only |

## Relationship to Other Security Controls

Sandboxing addresses **execution isolation** — it constrains what a running process can do. It is one layer in a defense-in-depth posture and does not replace:

- **Input filtering** — prompt injection defense before code reaches the sandbox
- **Output filtering** — screening tool responses for PII or exfiltrated content before returning to the agent
- **Identity and least-privilege access** — the agent's credentials should be scoped regardless of the sandbox
- **Policy engines** — deterministic pre-execution policy checks (e.g., Microsoft AGT) applied above the OS layer
- **Audit logging** — every sandbox invocation should be recorded alongside the agent trace

## See Also

- [Warp Factories](../SoftwareAIFactory/warp-factories.md): foreman-led work items, reviewed handoff, and execution/inference boundaries.
- [Building Your Own Software Factory](../SoftwareAIFactory/building-your-own-software-factory.md): runnable environments, isolated agents, verification, and feedback loops.
- [OpenHands](../SoftwareAIFactory/openhands.md): Agent Server and Sandbox Server are distinct execution components.
- [OpenShell (NVIDIA)](openshell.md): policy-governed sandbox runtime with kernel-level enforcement and credential injection at approved endpoints.

- [Anthropic Sandbox Runtime](./anthropic-sandbox-runtime.md)
- [Kubernetes Agent Sandbox (kubernetes-sigs)](../Standards/k8s-agent-sandbox.md)
- [Agent Security — Production Best Practices](../ProductionBestPractices/security.md)
- [Agentic AI Security Overview](./Readme.md)
- [Agent Governance Toolkit (Microsoft)](./agent-governance-toolkit.md)
- [Model Context Protocol (MCP)](../Standards/mcp.md)
- [Architecture Components Selection](../Architecture/components-selection.md)
- [AgentOps — Deployment](../ProductionBestPractices/deployment.md)
- [AWS — Agentic AI Overview](../AllThingsAWS/README.md)
- [Agent Evaluation Platforms](../EvaluationFrameworks/platforms.md) — LangSmith and Harbor, which uses LangSmith Sandboxes as one of its pluggable execution providers
- [Agent Evaluation Benchmarks](../Benchmarks/agent-benchmarks.md) — Terminal-Bench 2.0/2.1, executed via the Harbor harness
- [AgentOps Overview](../AgentOps/README.md) — Open-Source Agentic Runtimes section: OpenGeni, a self-hostable agent runtime offering managed-sandbox or self-hosted execution alongside durable sessions and audit trails

## References

- [Warp Factories overview](https://docs.warp.dev/factories/): canonical source for the related factory platform and operating model.
- [Building your own software factory](https://youtu.be/rnDm57Py54A?is=bkOS_zVfmSgXgxSz): Eric Zakariasson, Cursor; workshop and Q&A on delegated software delivery.
- [OpenHands introduction](https://docs.openhands.dev/overview/introduction): runtime, sandbox, and deployment boundaries.

- [E2B documentation](https://docs.e2b.dev/) — forking, secrets, BYOC and GPU support
- [E2B Runtime](https://github.com/e2b-dev/runtime) — Apache-2.0 backend, including the single-machine Embed package
- [Daytona documentation](https://www.daytona.io/docs/) — sandboxes and bring-your-own-compute
- [Microsoft Execution Containers](https://github.com/microsoft/mxc) — SDK, backends and policy model
- [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox), [BoxLite](https://github.com/boxlite-ai/boxlite), [microsandbox](https://github.com/superradcompany/microsandbox) — self-hosted runtimes
- [E2B GitHub](https://github.com/e2b-dev/e2b) — Open-source cloud sandbox infrastructure for AI-generated code; ~12.4k stars; Apache-2.0
- [Daytona GitHub (archived line)](https://github.com/daytonaio/daytona) — no longer maintained since June 2026
- [Docker Sandboxes](https://www.docker.com/products/docker-sandboxes/) — Docker's microVM sandbox product for running AI coding agents locally on macOS and Windows; supports Claude Code, Gemini CLI, Kiro, Codex, and others
- [Docker Sandboxes Documentation](https://docs.docker.com/ai/sandboxes/) — official docs including installation, configuration, and agent integration guides
- [LangSmith Sandboxes](https://www.langchain.com/langsmith/sandboxes) — LangChain's product page for its microVM-isolated agent code execution sandboxes
- [Introducing LangSmith Sandboxes: Secure Code Execution for Agents (LangChain Blog)](https://blog.langchain.com/introducing-langsmith-sandboxes-secure-code-execution-for-agents/) — architecture, Authentication Proxy, and eval-scaling use case
- [Anthropic Sandbox Runtime](https://github.com/anthropic-experimental/sandbox-runtime) — OS-level MCP server sandboxing via Seatbelt/bubblewrap; ~4.1k stars; Apache-2.0
- [Firecracker GitHub](https://github.com/firecracker-microvm/firecracker) — AWS microVM VMM using KVM; powers Lambda and Fargate; Apache-2.0
- [gVisor GitHub](https://github.com/google/gvisor) — Google userspace application kernel for container sandboxing; OCI-compatible; Apache-2.0
- [Kata Containers GitHub](https://github.com/kata-containers/kata-containers) — VM-wrapped containers using hardware virtualization; containerd shimv2; Apache-2.0
- [nsjail GitHub](https://github.com/google/nsjail) — Google lightweight Linux namespace+seccomp process isolation tool; Apache-2.0
- [AWS Lambda MicroVMs Guide](https://docs.aws.amazon.com/lambda/latest/dg/lambda-microvms-guide.html) — AWS documentation on Firecracker microVM isolation per Lambda invocation, runtime/memory limits, and lifecycle controls
- [kosa8 docs: Securing an agent](https://docs.kosa8.com/guides/secure-agents/) — microVM per sandbox, host-enforced egress allow-list, host-side key broker, approvals and hash-chained signed audit log
- [kosa8 docs: Install](https://docs.kosa8.com/guides/install/) — supported hosts: Apple silicon Mac (Virtualization framework), x86-64 Linux (KVM + Cloud Hypervisor), Windows 11 via WSL2 (preview)
- [Depot docs: Sandboxes](https://depot.dev/docs/sandboxes/overview) — managed Linux microVMs, resources, snapshots and pricing
- [Depot docs: Network policies](https://depot.dev/docs/network-policies) — outbound allow and deny rules plus network logs for agent runs

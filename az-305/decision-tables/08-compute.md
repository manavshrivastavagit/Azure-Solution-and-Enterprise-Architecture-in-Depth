# 08 — Compute Solutions

**Day 8 · Domain 4:** Compute components by workload requirement · VM-based · container-based · serverless · batch processing.

## 1. Compute selection tree

| Signal in the stem | Recommend | Why |
|--------------------|-----------|-----|
| Lift-and-shift server, custom OS/drivers, legacy app, SAP, full admin control | **Azure Virtual Machines** | IaaS; you own OS and runtime |
| Many identical stateless VMs, autoscale, rolling upgrades | **Virtual Machine Scale Sets** | Uniform (same image) or Flexible (mix of VMs); zone-spanning |
| Monolithic/legacy VMware workload with tight latency to on-prem | **Azure VMware Solution** | Native VMware on dedicated bare metal in Azure |
| Compliance/isolation: dedicated physical hosts, own server licenses | **Azure Dedicated Host** | Single-tenant host; BYOL |
| Existing .NET/Java/PHP/Node web app or API, minimal changes, managed platform | **Azure App Service** | PaaS; slots, autoscale, TLS, custom domains, backups |
| Static front-end + serverless API | **Azure Static Web Apps** | Static hosting + built-in Functions API |
| One-shot container / simple burst / no orchestration | **Azure Container Instances (ACI)** | Serverless containers; per-second billing; fast start |
| Microservices in containers, scale-to-zero, Dapr, revisions/traffic splitting, no cluster ops | **Azure Container Apps** | Serverless Kubernetes-backed platform; KEDA autoscale |
| Full Kubernetes control: custom operators, CRDs, service mesh, node pools, GPU, Windows containers | **AKS** | Managed Kubernetes; most flexible, most operational work |
| Existing containerized web app, no Kubernetes features needed | **App Service for Containers** (Web App for Containers) | PaaS web hosting for containers |
| Event-driven short task, pay per execution, < 10–60 min | **Azure Functions (Consumption or Flex Consumption)** | Serverless; bindings and triggers |
| Functions needing no cold start, VNet, long timeout | **Functions Premium** (pre-warmed, VNet) | Always-ready instances |
| Stateful long-running workflow with human approvals, 400+ connectors | **Logic Apps (Standard for VNet/stateful)** | Low-code workflow engine |
| Long-running code-first workflow with checkpoints/retries | **Durable Functions** | Orchestrator/activity/entity functions |
| Large-scale parallel/batch compute (rendering, risk simulation, genomics), cost-sensitive, preemptible | **Azure Batch** | Pools, jobs, tasks; low-priority nodes; autoscale |
| Tightly-coupled HPC (MPI, InfiniBand) | **Azure HPC / CycleCloud** | Specialized HPC orchestration; InfiniBand SKUs |
| Cloud-native Java Spring microservices | (Consider managed Spring options / Container Apps / AKS) | Avoid self-managed platform unless required |

**Decision shortcut:** "minimize operational overhead" → PaaS/serverless (App Service, Functions, Container Apps); "maximum control / custom runtime" → VM/AKS; "existing licensing and no code change" → VM or dedicated host.

## 2. Azure Functions hosting plans

| Plan | Scale | Cold start | VNet | Timeout | Pick when |
|------|-------|-----------|------|---------|-----------|
| **Consumption** | Scale to zero → scale out on events | Yes | No (limited network features) | 5 min default, up to 10 min | Sporadic, cost-optimized |
| **Flex Consumption** | Scale to zero, faster scaling, instance memory options | Yes (less) | Yes | Longer | New serverless projects needing VNet + scale |
| **Premium** | Pre-warmed, minimum instances | No | Yes | Long (unbounded in Elastic Premium) | Latency-sensitive, VNet, high throughput |
| **Dedicated (App Service Plan)** | Same as App Service | No | Yes | Long | Already have spare App Service capacity, predictable cost |

## 3. App Service plan cheat sheet

| Tier | Use |
|------|-----|
| Free / Shared | Dev/test only, no SLA, no custom domains (TLS for custom domains requires Basic+) |
| Basic | Dev/test with custom domains + manual scale |
| Standard | Production general workloads, autoscale, deployment slots, backups |
| Premium (v3) | Higher scale, more slots, VNet integration, zone redundancy, better performance |
| Isolated (ASE v3) | Dedicated environment, private inbound networking, very high scale, compliance |

Features that drive answers: **deployment slots** (zero-downtime staging swap), **autoscale** (metrics/schedule), **VNet integration** (outbound to VNet), **private endpoint** (inbound private access), **Easy Auth**, **TLS/custom domain**, **backup/restore**, **Always On**, **App Service Environment v3**.

## 4. Containers: ACI vs Container Apps vs AKS vs App Service

| Feature | ACI | Container Apps | AKS | App Service (containers) |
|---------|-----|----------------|-----|--------------------------|
| Serverless / scale to zero | Yes (no scale-out orchestration) | Yes (KEDA) | With autoscaler (nodes cost) | With autoscale (not to zero) |
| Orchestration | Single container/pod | Managed microservices platform (Dapr, revisions, ingress) | Full Kubernetes | PaaS web hosting |
| Networking/VNet | Optional VNet injection | VNet integration + private endpoint | Full CNI/overlay control | VNet integration + private endpoint |
| Operational effort | Low | Low–medium | High | Low |
| Choose for | Batch jobs, burst, simple tasks | Microservices, APIs, event-driven containers | Platform-level control, operators, multi-team | Simple containerized web apps |

**Registry:** private images → **Azure Container Registry** (tiers Basic/Standard/Premium; geo-replication, private endpoint, ACR Tasks, content trust/scanning).

## 5. Batch vs serverless vs scale sets

| Requirement | Answer |
|-------------|--------|
| Thousands of parallel independent compute tasks, lowest cost, results in hours | Azure Batch + low-priority nodes |
| Autoscale a stateless tier of web VMs behind a load balancer or behind an autoscaling PaaS web app | VMSS / App Service autoscale |
| Event arrives sporadically (new image uploaded), run 2 min of processing | Functions Consumption / Container Apps |
| Long-running stateful orchestration with checkpoints and human approval | Durable Functions or Logic Apps Standard |
| Run containers on a schedule/batch without managing servers | ACI / Container Apps jobs |

## 6. One-line answers

- **"Minimize cold starts with serverless functions in a VNet"** → Functions Premium.
- **"Kubernetes but no cluster management"** → Container Apps.
- **"Dedicated physical hardware + existing Windows Server licenses"** → Dedicated Host + Azure Hybrid Benefit.
- **"Batch workload, cost first, can tolerate interruptions"** → Azure Batch with low-priority VMs.

## Add your own rows

| Workload requirement | Answer | Why |
|----------------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — Azure Functions hosting options, App Service plans, Container Apps vs AKS, ACI, Batch, Dedicated Host, Azure VMware Solution docs.

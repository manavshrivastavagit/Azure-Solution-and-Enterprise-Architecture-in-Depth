# AZ-305 14-Day Study Plan (AWS SAA → Azure Solutions Architect Expert)

**Role:** Azure Solutions Architect Expert (certification: Microsoft Certified: Azure Solutions Architect Expert) · **Exam:** AZ-305: Designing Microsoft Azure Infrastructure Solutions
**Plan window:** Day 1 = Thu 31 Dec 2026 → Day 14 = Wed 13 Jan 2027 · **Exam target:** Thu 14 Jan 2027 (shift Day 14 to "light review" only if you sit earlier)
**Assumed load:** ~2 h weekday evenings + 4–5 h each weekend day ≈ 34–38 h total. If you only have 1 h/day, do the "Key decisions" and "Checkpoint" columns and skip a lab.

> Skills measured as of the 17 Apr 2026 update (verified on Microsoft Learn, 31 Dec 2026). Always re-check the official study guide before exam day.
> **Prerequisite:** AZ-305 alone does not grant the Expert badge — you must also hold Microsoft Certified: Azure Administrator Associate (AZ-104). See [`../az-104/`](../az-104/README.md) and the [`../TRACKER.md`](../TRACKER.md).

---

## 1. What you are being tested on

| # | Domain | Weight | Midpoint | Share of plan |
|---|--------|--------|----------|---------------|
| 1 | Design identity, governance, and monitoring solutions | 25–30% | 27.5% | Days 2–4 |
| 2 | Design data storage solutions | 20–25% | 22.5% | Days 5–6 + Day 11 review |
| 3 | Design business continuity solutions | 15–20% | 17.5% | Day 7 |
| 4 | Design infrastructure solutions | 30–35% | 32.5% | Days 8–11 |

**Passing score:** 700 / 1000. **Question style:** scenario-based "recommend the solution" — case studies, drag-and-drop, hotspot, multiple choice. Very few "what is the cmdlet/portal click" questions. Every stem hides a constraint: *cheapest, least effort, minimal latency, RTO/RPO, hybrid, sovereign/compliance, existing skills, SLA*. Your job is to name the constraint, eliminate two options that miss it, then pick between the two that remain using the decision tables in [`./decision-tables/`](./decision-tables/).

**Where your AWS SAA knowledge already pays off (roughly 40–50% of the thinking):** resource hierarchy, landing zones, HA vs DR, RPO/RTO, decoupling, queue vs pub/sub, private connectivity vs internet egress, managed-service-first instinct, cost tiers, Well-Architected trade-offs.

**Where AWS habits will get you wrong (spend your energy here):**
1. **Identity is split in two:** Entra ID (who you are / SSO / Conditional Access / B2B / hybrid identity) vs Azure RBAC (what you can do on Azure resources). AWS IAM fuses both; Azure does not.
2. **Policy vs permissions:** guardrails are *Azure Policy* on management groups + subscriptions, not SCPs. Governance lives above the resource group.
3. **Hybrid is first-class:** Entra Connect / Cloud Sync, password hash sync vs pass-through auth vs federation, Entra Domain Services, Azure Arc, Azure File Sync show up constantly.
4. **Licensing & cost levers are different:** Azure Hybrid Benefit (Windows Server / SQL Server), reservations, savings plans, spot, Dev/Test pricing, serverless tiers. "Minimize cost" answers usually hinge on one of these.
5. **Networking topology:** hub-spoke with Azure Firewall + UDR + peering, Private Endpoints + Private DNS zones, and the load-balancer family (Front Door, Application Gateway, Traffic Manager, Load Balancer, plus service built-ins).
6. **Data names have no 1:1 map:** SQL Database vs SQL Managed Instance vs SQL on VM vs PostgreSQL Flexible Server; Cosmos DB consistency levels; Blob tiers + redundancy codes (LRS/ZRS/GRS/GZRS).
7. **The exam wants "recommend", not "implement".** Don't burn time memorizing portal blades.

### Decision tables (one set per study day)

| Day | Decision table |
|-----|----------------|
| 1 | [01 — AWS → Azure translation](./decision-tables/01-aws-to-azure-translation.md) |
| 2 | [02 — Identity & authentication](./decision-tables/02-identity-authentication.md) |
| 3 | [03 — Authorization & secrets](./decision-tables/03-authorization-secrets.md) |
| 4 | [04 — Governance, logging & monitoring](./decision-tables/04-governance-monitoring.md) |
| 5 | [05 — Relational data](./decision-tables/05-relational-data.md) |
| 6 | [06 — Non-relational data & integration](./decision-tables/06-nonrelational-integration.md) |
| 7 | [07 — Backup, DR & high availability](./decision-tables/07-bcdr.md) |
| 8 | [08 — Compute](./decision-tables/08-compute.md) |
| 9 | [09 — Application architecture](./decision-tables/09-application-architecture.md) |
| 10 | [10 — Networking](./decision-tables/10-networking.md) |
| 11 | [11 — Migrations (CAF)](./decision-tables/11-migrations.md) |

---

## 2. The 14-day calendar at a glance

| Day | Date | Focus | Domain | Output / checkpoint |
|-----|------|-------|--------|---------------------|
| 1 | Thu 31 Dec | Baseline diagnostic + set up + AWS→Azure map | All | Untimed practice score, error log created, study environment ready |
| 2 | Fri 1 Jan | Identity 1: Entra ID, hybrid identity, Conditional Access, managed identities | D1 | Lab + 15-Q identity quiz |
| 3 | Sat 2 Jan | Identity 2: RBAC, PIM, on-prem access, Key Vault | D1 | Lab + decision table: auth method, RBAC vs Key Vault access |
| 4 | Sun 3 Jan | Governance + monitoring + logging | D1 | Lab + **D1 checkpoint: 30 Q, target ≥80%** |
| 5 | Mon 4 Jan | Relational data: SQL family, tiers, scale, protection | D2 | Lab + tier-selection table |
| 6 | Tue 5 Jan | Non-relational data + data integration/analysis | D2 | Lab + **D2 checkpoint: 25 Q, target ≥80%** |
| 7 | Wed 6 Jan | Business continuity: backup, DR, HA | D3 | Lab + **D3 checkpoint: 20 Q, target ≥80%** |
| 8 | Thu 7 Jan | Compute: VM, containers, serverless, batch | D4 | Lab + compute decision tree |
| 9 | Fri 8 Jan | Application architecture: messaging, events, API, cache, config, deployment | D4 | Lab + integration decision table |
| 10 | Sat 9 Jan | Networking: connectivity, performance, security, load balancing | D4 | Lab + LB routing decision tree |
| 11 | Sun 10 Jan | Migrations (CAF) + wrap-up + **full mixed set 40 Q** | D4/All | **D4 checkpoint: 40 Q, target ≥80%** |
| 12 | Mon 11 Jan | **Full timed practice exam #1** + deep review | All | Score ≥75%; error log by domain updated |
| 13 | Tue 12 Jan | Weak-domain repair + **practice exam #2** | All | Score ≥80–85%; all decision tables recalled |
| 14 | Wed 13 Jan | Light review, logistics, rest | All | One-page cheat sheet only; no new topics |

**Daily rhythm (weekdays ~2 h):** 10 min recall of yesterday's decision table → 50 min Learn module / study guide objective → 40 min hands-on lab → 20 min checkpoint questions + log misses.
**Weekend rhythm (~4–5 h):** 2 blocks with a real break; end every day by writing 3–5 lines into your error log (question → why I missed it → the rule I'll use next time).

**Resources used on repeat**
- Microsoft Learn study guide for AZ-305 (the objective list — tick each one off) and the free **Practice Assessment** on the exam page.
- Microsoft Learn self-paced paths: *AZ-305: Design identity, governance, and monitoring solutions*; *Design data storage solutions*; *Design business continuity solutions*; *Design infrastructure solutions* (search the path names on Learn).
- Microsoft Learn **Azure Architecture Center** (reference architectures, decision trees for load balancing, data stores, messaging).
- Hands-on: your own Azure subscription. A pay-as-you-go subscription with the 30-day US$200 credit is enough; tear down expensive labs (Firewall, App Gateway, SQL Business Critical, ExpressRoute) the same day. Many services have free tiers (Functions, Service Bus Basic, Event Hubs Basic, Key Vault, SQL serverless with auto-pause).
- One paid official-style question bank is the highest-ROI optional spend if you can: MeasureUp or the Microsoft Official Practice Test. If budget is tight, Microsoft Learn Practice Assessment + your own error log is enough.
- Videos for gaps: John Savill's AZ-305 study cram on YouTube; Microsoft's Exam Readiness Zone "Preparing for AZ-305" four-part series on Learn.

---

## 3. Day-by-day plan

### Day 1 — Thu 31 Dec 2026 · Baseline and orientation (~2 h)
- **Do:** Take the Microsoft Learn AZ-305 practice assessment once, untimed, no notes. Record overall % and split by domain. Anything you guess goes in the error log marked "guess".
- **Set up:** Confirm your exam slot (book it for 14 Jan if not already). Create/verify an Azure subscription and get Global Administrator on the tenant (or know your admin limitations). Create a resource group `rg-az305-lab` in a region near you and pin Azure Monitor, Microsoft Entra admin center, Azure Policy, Key Vault, Cost Management.
- **Read:** skim the full skills-measured list in the study guide and mark every objective you cannot explain in one sentence.
- **Build:** start the [AWS→Azure translation sheet](./decision-tables/01-aws-to-azure-translation.md) and add rows as the fortnight goes on.
- **Exit criteria:** a baseline score, a booked exam, and one resource group ready.

### Day 2 — Fri 1 Jan · Identity part 1: authentication and identities (~2–2.5 h)
- **Objectives:** Recommend an authentication solution · Recommend an identity management solution.
- **Key decisions to master** → full tables in [02 — Identity & authentication](./decision-tables/02-identity-authentication.md):
  - Entra ID tenants; workforce vs external identities (**Microsoft Entra External ID** for customers/partners); B2B collaboration vs B2C (legacy) — know which is which.
  - Hybrid identity with Entra Connect Sync vs Microsoft Entra Cloud Sync; sign-in methods: **password hash synchronization** (simplest, syncs hash to cloud), **pass-through authentication** (password never leaves on-prem, needs PTA agents), **federation with AD FS** (third-party MFA/complex claims; most components to manage). "Least effort / no on-prem footprint" → Cloud Sync + PHS.
  - Authentication methods: MFA, passwordless (passkeys/FIDO2, Authenticator, Windows Hello for Business), Temporary Access Pass, certificate-based auth. **Conditional Access** = if/then policy on user/group, cloud app, location, device state, risk; needs Entra ID P1 (P2 for risk-based policies).
  - Workload identities: **managed identities** (system-assigned vs user-assigned; no secrets to store) > service principals with certificates/secrets > workload identity federation for external (GitHub, Kubernetes). "Avoid secrets" → managed identity.
  - Application publishing: app registrations, enterprise apps, Microsoft Entra Application Proxy for on-prem web apps without opening firewall ports; SSO modes (SAML, OIDC, password-based, linked, header-based via App Proxy).
  - **Microsoft Entra Domain Services:** managed LDAP/Kerberos/NTLM domain in Azure for legacy apps that need domain join/LDAP without extending AD FS/DCs; one-way sync from Entra ID.
- **Lab:** create a user + security group; create a managed identity on a VM or Function App and grant it access to a storage account; try a Conditional Access "require MFA for a group" policy in report-only (needs P1 trial); enable self-service password reset.
- **Checkpoint:** 15 mixed questions on auth choices; target ≥12/15.

### Day 3 — Sat 2 Jan · Identity part 2: authorization, secrets, on-prem access (~4 h)
- **Objectives:** Recommend a solution for authorizing access to Azure resources · …to on-premises resources · Recommend a solution to manage secrets, certificates, and keys.
- **Key decisions to master** → [03 — Authorization & secrets](./decision-tables/03-authorization-secrets.md):
  - **Azure RBAC:** security principal + role definition + scope (management group → subscription → RG → resource). Built-in vs custom roles; **ABAC conditions** for fine-grained rules such as resource tags; role assignment vs role definition; deny assignments.
  - **Microsoft Entra PIM:** eligible vs active assignments, approval, MFA, justification, time-bound — for Entra roles *and* Azure RBAC. Access reviews, entitlement management (access packages), lifecycle workflows, privileged access groups.
  - **On-premises authorization:** Entra Connect / Cloud Sync; **Kerberos** requires line-of-sight to a DC or Entra Domain Services; hybrid-joined devices; Azure Files identity-based SMB auth via Entra DS or on-prem AD DS (or Entra Kerberos for hybrid-joined clients); Azure Bastion for admin access without public RDP/SSH; Azure Arc for managing outside Azure.
  - **Secrets management:** Azure Key Vault (secrets, keys, certificates) vs **Managed HSM** (single-tenant, FIPS 140-2/3 Level 3, dedicated — for strict compliance); Key Vault access via Azure RBAC (recommended) or legacy vault access policies; **Key Vault references** in App Service/Functions/App Configuration; managed identity for vault access; software- vs HSM-protected keys, customer-managed keys for Storage/SQL/Cosmos; rotation policies and secret versioning; compare to AWS KMS/Secrets Manager.
  - **Storage data-plane auth:** Entra ID + RBAC vs SAS vs storage account keys vs shared-key disable.
- **Lab:** create a custom role (e.g., "VM restart operator") and assign it at RG scope; create a Key Vault (RBAC mode), add a secret and a key, grant a managed identity "Key Vault Secrets User", and read the secret from a Function/CLI; enable PIM for a role if you have P2.
- **Checkpoint:** 15 questions on RBAC vs Entra roles vs Key Vault; target ≥12/15.

### Day 4 — Sun 3 Jan · Governance, logging, monitoring + Domain 1 checkpoint (~4.5 h)
- **Objectives:** Recommend a structure for management groups, subscriptions, and resource groups, and a tagging strategy · compliance · identity governance · logging · log routing · monitoring.
- **Key decisions to master** → [04 — Governance, logging & monitoring](./decision-tables/04-governance-monitoring.md):
  - **Hierarchy:** management groups → subscriptions → resource groups → resources. Management groups for policy inheritance and cost boundaries; subscriptions as units of scale/limits/quota and billing; RGs are lifecycle/management boundaries (not security or cost boundaries). One RG per workload/lifecycle. Cloud Adoption Framework **landing zones** (platform vs application landing zones).
  - **Azure Policy:** effects (deny, audit, append, modify, deployIfNotExists, auditIfNotExists), initiatives (policy sets), exemptions, remediation tasks, compliance dashboard, regulatory compliance built-ins (CIS, ISO 27001, NIST); tag inheritance via modify policies; Policy vs RBAC vs Template Specs/Deployment Stacks (stacks = lifecycle-managed ARM/Bicep deployments).
  - **Cost governance:** budgets, alerts, Cost Management exports, tags for chargeback, Cost Analysis views; reservation/savings plan/Azure Hybrid Benefit recommendations.
  - **Compliance & identity governance:** Microsoft Purview (data map, data catalog, sensitivity labels, DLP), Entra ID Governance (PIM, access reviews, entitlement management, lifecycle workflows).
  - **Monitoring sources:** Azure Monitor **metrics** (time-series, near real-time, platform metrics kept 93 days) vs **logs** (Log Analytics workspace, KQL, interactive retention up to 730 days plus long-term archive). **Diagnostic settings** route **resource logs / activity log / platform metrics** to: Log Analytics workspace, Storage account, Event Hubs, or a partner. **Data collection rules (DCR)** define what the Azure Monitor Agent collects.
  - **Observability tools:** VM Insights, Container Insights, Application Insights (distributed tracing, availability tests, Profiler), Log Analytics, Azure Monitor alerts (metric, log, activity log, smart detection), action groups, Workbooks, Managed Grafana, Azure Monitor Agent. **Microsoft Sentinel** = cloud-native SIEM/SOAR built on Log Analytics.
  - **Log routing scenarios to recognize:** "all subscriptions, immutable long-term storage for 7 years" → diagnostic setting to Storage (immutable policy) + Log Analytics; "send to third-party SIEM" → Event Hubs; "central IT sees everything, business unit only sees its own" → resource-context RBAC vs workspace-level; "audit admin changes" → activity log.
- **Lab:** assign a built-in "require tag + inherit tag from RG" initiative at subscription scope and remediate the lab RG; create a Log Analytics workspace, route activity log + a storage account's diagnostics to it, run one KQL query (`AzureActivity | summarize count() by OperationName`); create an alert rule with an action group (email).
- **Build:** one-page governance cheat sheet: hierarchy diagram + where each control attaches (Policy at MG/sub, RBAC assignment vs deny, tag inheritance, diagnostic destinations).
- **Checkpoint (D1):** 30 mixed questions on identity/governance/monitoring; target ≥80%. Review every miss today.

### Day 5 — Mon 4 Jan · Relational data storage (~2 h)
- **Objectives:** Storing relational data · database service tier and compute tier · scalability · data protection.
- **Key decisions to master** → [05 — Relational data](./decision-tables/05-relational-data.md):
  - **Service choice:** Azure SQL Database (fully managed single DB / elastic pool — cloud-native, SaaS multi-tenant, minimal ops) vs Azure SQL Managed Instance (near 100% SQL Server compatibility, instance-scoped features: cross-DB queries, SQL Agent, CLR, linked servers; lift-and-shift of on-prem SQL with minimal changes) vs SQL Server on Azure VM (full control, OS access, unsupported features, third-party agents, specific versions; you manage patching/HA; SQL Server IaaS Agent extension; Azure Hybrid Benefit). Alternative engines: Azure Database for **PostgreSQL Flexible Server**, MySQL Flexible Server; Oracle on Azure VMs / Oracle Database@Azure.
  - **Tiers:** DTU (Basic/Standard/Premium — simple, bundled) vs **vCore** (General Purpose, Business Critical, Hyperscale; serverless compute auto-pause/auto-scale in GP/Hyperscale; provisioned vs serverless). Azure SQL MI tiers: GP, BC, Next-gen GP. "Occasional/dev workload, auto-pause" → serverless. "In-memory OLTP, local SSD, readable secondary, lowest latency" → Business Critical. "Up to 100 TB, rapid scale-out, read replicas" → Hyperscale. "Predictable low cost, small DB, no vCore management" → DTU. **Elastic pools** for many DBs with fluctuating usage (SaaS).
  - **Scalability:** vertical scale up/down, read scale-out (BC built-in readable secondary; Hyperscale named replicas), geo-replication / active geo-replication, elastic pools, sharding (Elastic Database tools / Citus for PostgreSQL), connection pooling (PgBouncer for PostgreSQL; drivers pool connections for SQL).
  - **Protection:** TDE (encryption at rest, on by default; service-managed vs customer-managed key in Key Vault), Always Encrypted (client-side, even DBAs can't see plaintext), Dynamic Data Masking, Row-Level Security, Ledger, auditing to Storage/Log Analytics, Microsoft Defender for SQL, Microsoft Purview classification, long-term retention (LTR up to 10 years), automated backups (point-in-time restore 7–35 days), failover groups, Azure SQL Database free offer.
- **Lab:** create an Azure SQL Database (serverless GP, Entra-only auth or SQL auth with your IP), auto-pause settings; set a server-level firewall rule; enable TDE with platform-managed key, run a query with `sqlcmd`/portal; create an elastic pool or a geo-secondary if quota allows; check backup retention/LTR.
- **Checkpoint:** 12 questions on relational choices.

### Day 6 — Tue 5 Jan · Non-relational data + integration and analysis (~2–2.5 h)
- **Objectives:** Storing semi-structured and unstructured data · balancing features, performance, cost · protection and durability · data integration · data analysis.
- **Key decisions to master** → [06 — Non-relational data & integration](./decision-tables/06-nonrelational-integration.md):
  - **Blob Storage:** object store; tiers **Hot / Cool / Cold / Archive** (Archive = offline, hours to rehydrate, early-deletion penalty), lifecycle management policies (move to cool after N days, delete after N days), blob types (block, append, page), immutable storage (WORM with time-based retention/legal hold), versioning, soft delete, snapshots, change feed, blob index tags.
  - **Azure Files:** managed SMB and NFS v4.1 shares; key auth (lift-and-shift) or identity-based (AD DS / Entra DS / Entra Kerberos); tiers (transaction-optimized, hot, cool — capacity vs transactions); **Azure File Sync** to tier/cache on-prem Windows Servers and cloud tiering; Azure NetApp Files for high-performance enterprise NFS/SMB (latency-sensitive, SAP, HPC).
  - **Other stores:** Managed Disks (Standard HDD/SSD, Premium SSD, Premium SSD v2, Ultra Disk) for VM-attached block; **Azure Data Lake Storage Gen2** (hierarchical namespace on Blob + POSIX ACLs, big-data analytics); Queue Storage vs Service Bus vs Event Hubs; Table Storage (NoSQL key-value, cheap, high scale — often the answer when cost is the constraint and a simple key-value store with a fixed schema is fine); Azure Managed Redis / Azure Cache for Redis (Day 9).
  - **Azure Cosmos DB:** globally distributed multi-model NoSQL; APIs (NoSQL, MongoDB, PostgreSQL, Cassandra, Gremlin, Table); **consistency levels:** Strong, Bounded Staleness, Session (default), Consistent Prefix, Eventual (strongest → weakest, trading latency/availability); request units (RU/s), partition key choice, autoscale vs manual vs serverless; single-write vs multi-region writes; backup modes (periodic vs continuous, point-in-time restore); integrated cache; Synapse Link.
  - **Durability/redundancy (storage + disks):** LRS, ZRS, GRS, GZRS, RA-GRS, RA-GZRS; choose by region-pair / availability-zone needs; read access to secondary endpoint; **Azure Backup** vs native protection; object replication for Blob across regions/accounts; encryption: SSE (platform/customer-managed keys), double encryption; private endpoints; SAS tokens (account, service, user delegation — most secure; stored access policies; short-lived).
  - **Data integration:** Azure Data Factory / Synapse pipelines (code-free ETL/ELT, 100+ connectors, SSIS runtime, mapping data flows, triggers), **Microsoft Fabric** (unified SaaS analytics: OneLake, Data Factory, Data Engineering/Spark, Data Warehouse, Power BI, Real-Time Intelligence), Azure Synapse Analytics (dedicated SQL pools, serverless SQL, Spark, pipelines), **Azure Databricks** (Spark/AI/ML, lakehouse), **Azure Stream Analytics** (real-time stream processing from Event Hubs/IoT Hub), Event Hubs (big-data streaming ingestion) vs IoT Hub; Azure Data Box for offline bulk transfer.
  - **Data analysis:** Synapse vs Fabric vs Databricks vs HDInsight vs SQL Server big data edge; Power BI; Data Lake Storage Gen2 as the landing zone; Azure SQL Database/Synapse serverless querying lake files.
  - **Data protection/durability objective mapping:** "immutable, tamper-proof copy" → Blob immutable + locked vault/immutability; "protect against storage account deletion" → soft delete + versioning + resource lock + backup; "cheapest long-term archive" → Blob Archive/Cold tier with lifecycle.
- **Lab:** storage account (StorageV2, LRS) with two containers, upload blobs, add a lifecycle rule to move to cool after 30 days and delete after 365; enable soft delete + versioning; create a SAS via CLI with expiry; query with AzCopy/Storage Explorer. Create a Cosmos DB for NoSQL serverless account (or free tier) and change consistency level; optionally create a Data Factory with a simple Copy activity from Blob to Blob.
- **Checkpoint (D2):** 25 mixed questions on data storage + integration; target ≥80%.

### Day 7 — Wed 6 Jan · Business continuity: backup, DR, high availability (~2.5 h)
- **Objectives:** Recommend a recovery solution for Azure and hybrid workloads that meets recovery objectives · backup and recovery for compute, databases, unstructured data · high availability for compute, relational data, semi-structured/unstructured data.
- **Key decisions to master** → [07 — Backup, DR & high availability](./decision-tables/07-bcdr.md):
  - **Framing:** RTO = how long can it be down; RPO = how much data can be lost. HA = survive within a region (zones, replicas, mostly automatic failover); DR = survive region loss (backups, replication, failover runbooks). Backup ≠ DR.
  - **Azure Backup:** Recovery Services vault (VM, SQL in VM, SAP HANA, Azure Files, on-prem via MARS/MABS/DPM) vs Backup vault (newer: Blob, Managed Disks, PostgreSQL/MySQL Flexible Server, AKS). Policy = schedule + retention (daily/weekly/monthly/yearly); instant restore tiers; **soft delete** (always on), **immutability** (cannot be deleted before expiry), multi-user authorization (Resource Guard) for tamper protection; **cross-region restore**; Backup Center; encryption + customer-managed keys. **Azure VM backup** is agentless via snapshot; application-consistent for SQL using the workload extension.
  - **Azure Site Recovery (ASR):** replication + orchestrated failover for Azure VMs (Azure-to-Azure, another region), on-prem VMware/Hyper-V/physical to Azure, recovery plans with ordered groups, test failovers, RTO minutes. File-share DR uses Azure Backup + redundancy / Azure File Sync rather than ASR; for SQL use failover groups / ASR.
  - **HA compute:** availability sets (fault/update domains, 99.95% SLA) vs **availability zones** (99.99%, physically separate DCs); VMSS spread across zones/flexible; zone-redundant App Service/Functions/AKS/Container Apps; zone-redundant Load Balancer/App Gateway; paired regions.
  - **HA relational:** Azure SQL DB — Business Critical is zone-redundant by default; General Purpose (and Hyperscale where supported) can be configured zone-redundant; **auto-failover groups** (active geo-replication with listener endpoints, automatic/manual failover, read-write + read-only listeners; cross-region replication is asynchronous, typical RPO seconds–minutes), active geo-replication (readable secondaries, manual failover), MI failover groups; PostgreSQL/MySQL **Flexible Server zone-redundant HA** (standby in another zone, automatic failover) and geo-redundant backup / read replicas; SQL on VM Always On Availability Groups; Azure SQL DB backup (PITR 7–35 days + LTR up to 10 years).
  - **HA non-relational:** storage redundancy (ZRS within region, GRS/GZRS across paired region, RA-GRS read secondary; object replication for finer control); Cosmos DB multi-region writes + conflict resolution + backup; Azure Files redundancy (standard shares: LRS/ZRS/GRS/GZRS; premium shares: LRS/ZRS); Event Hubs/Service Bus geo-disaster recovery (namespace pairing) and geo-replication on premium tiers; AKS with zones + multi-region active-active behind Front Door/Traffic Manager.
  - **Hybrid:** Azure Backup (MARS/MABS/DPM) for on-prem; ASR for on-prem→Azure; Azure File Sync for file server DR (cloud tiering + cloud endpoint); Azure Arc-enabled services.
- **Lab:** create a Recovery Services vault, enable a VM backup policy (daily, 30-day retention) and run an on-demand backup; enable soft delete/immutability; if quota allows, configure ASR Azure-to-Azure replication (or walk the wizard and note the steps); create a SQL DB failover group if budget allows, otherwise read the auto-failover group doc.
- **Checkpoint (D3):** 20 questions; target ≥80%.

### Day 8 — Thu 7 Jan · Compute solutions (~2–2.5 h)
- **Objectives:** Specify components of a compute solution based on workload requirements · VM-based solution · container-based solution · serverless-based solution · compute for batch processing.
- **Key decisions to master** → [08 — Compute](./decision-tables/08-compute.md):
  - **Compute selection:** VMs (full OS control, legacy apps, custom software, SAP/HPC), VM Scale Sets (identical stateless VMs, autoscale, uniform vs flexible), Availability Sets/Zones, Dedicated Hosts (isolation, bring-your-own-license), Azure VMware Solution (VMware workloads, latency to on-prem), Azure Stack HCI (hybrid on-prem). **Azure Batch** for large-scale parallel batch jobs (rendering, financial risk, genomics) — pools of VMs, jobs/tasks, low-priority nodes, autoscale; **Azure HPC / CycleCloud** for tightly-coupled HPC; **Azure Functions** for event-driven compute.
  - **App Service:** PaaS web apps/API apps/WebJobs; **App Service Plan** tiers — Free/Shared (dev-test, no SLA), Basic (dev/test), Standard (production general), Premium v3 (more scale, slots, VNet integration, zone redundancy) and **Isolated v2 / App Service Environment v3** (dedicated, private, high scale, inbound private networking). Key features: deployment slots + swap (staging/canary), autoscale (schedule + metrics), custom domains + TLS, VNet integration (outbound) vs private endpoint (inbound), Easy Auth, backup/restore, Always On. Static Web Apps for static front-end + API.
  - **Containers:** **Azure Container Registry** (private OCI registry, geo-replication, ACR Tasks); **Azure Container Instances (ACI)** (single container/pod, fast, burst, no orchestration — serverless containers, can use virtual nodes with AKS); **Azure Container Apps** (serverless container platform on Kubernetes with KEDA scale-to-zero, Dapr, revisions/traffic splitting, ingress, no cluster management — best default for microservices); **AKS** (full Kubernetes control, custom networking/CNI, node pools, operators, service mesh, Windows containers, GPU node pools, cluster autoscaler, upgrade control; you manage more); **App Service for Containers** (lift simple web app containers); Azure Red Hat OpenShift.
  - **Serverless:** Azure Functions hosting plans — **Consumption** (scale to zero, pay per execution, cold starts, 5-min default timeout up to 10 min), **Flex Consumption** (newer, faster scaling, VNet, instance memory choice, pay-as-you-go), **Premium** (pre-warmed, no cold start, VNet, longer timeouts, "always ready" instances), **Dedicated/App Service Plan** (predictable cost, existing spare capacity). Triggers/bindings; Durable Functions (orchestrator, activity, entity — long-running stateful workflows). **Logic Apps:** Consumption (multi-tenant, serverless workflow, 400+ connectors, pay per action) vs **Standard** (single-tenant, App Service-based, VNet integration, higher throughput, stateful + stateless workflows, local dev). Event Grid for reactive events.
  - **Batch vs serverless vs containers vs VMs scenarios:** "nightly Monte Carlo simulation across thousands of cores, cost-sensitive, can be interrupted" → Azure Batch with low-priority nodes; "short-lived task triggered by blob upload, under 10 min, pay per use" → Functions Consumption; "long-running, stateful workflow with human approvals" → Durable Functions or Logic Apps Standard; "existing .NET web app with minimal changes" → App Service; "microservices with scale-to-zero, Dapr" → Container Apps; "full Kubernetes API, custom operators, multi-team cluster" → AKS.
- **Lab:** deploy a Function App (Flex Consumption or Consumption) with an HTTP trigger or Blob trigger; deploy a simple container to ACI or Container Apps from ACR (`az containerapp up`); inspect App Service plan scaling; optionally create an Azure Batch account to see pools/jobs.
- **Checkpoint:** 15 questions on compute.

### Day 9 — Fri 8 Jan · Application architecture (~2–2.5 h)
- **Objectives:** Recommend a messaging architecture · event-driven architecture · API integration · caching solution · application configuration management · automated deployment.
- **Key decisions to master** → [09 — Application architecture](./decision-tables/09-application-architecture.md):
  - **Messaging vs events:**
    - **Azure Queue Storage:** simple queue, massive scale, cheap, at-least-once, no ordering guarantee, small messages (64 KB in classic API), needs polling (or Functions queue trigger). Good for simple decoupling/backlog when you already use Storage.
    - **Azure Service Bus:** enterprise message broker: queues (point-to-point) and **topics/subscriptions** (pub/sub with filters), sessions for FIFO ordering, transactions, dead-letter queue, duplicate detection, scheduled messages, large messages (100 MB on Premium), AMQP; tiers Basic/Standard/Premium (Premium = dedicated resources, VNet/private endpoint, geo-DR). Pick when ordering, transactions, filtering, dead-letter, or complex routing matter.
    - **Azure Event Hubs:** big-data event streaming (millions/sec), partitioned append-only log, consumer groups, Kafka protocol compatibility, Capture to Storage, tiers Basic/Standard/Premium/Dedicated; retention varies by tier (up to 90 days on Premium/Dedicated). Pick for telemetry/stream analytics pipelines.
    - **Azure Event Grid:** lightweight event routing (pub/sub to discrete state-change events), system topics from Azure services (Blob created, Resource changed) and custom topics, event domains for multi-tenant, filtering, retries, dead-letter, webhooks/Functions/Service Bus/Event Hubs handlers, CloudEvents. Pick for reactive serverless "when X happens, do Y".
    - **IoT Hub** for device telemetry/command with device identity and management; **Azure Relay** for hybrid connections without opening inbound firewall ports.
  - **Event-driven:** Event Grid + Functions/Logic Apps; Event Hubs + Stream Analytics/Functions; patterns: publisher/subscriber, claim-check, idempotency, retry with exponential backoff, dead-letter, circuit breaker, competing consumers, Saga via Durable Functions/Logic Apps.
  - **API integration:** **Azure API Management** — facade/gateway over any backend (Azure or on-prem), policies (rate limiting, quotas, JWT validation, caching, transformation, CORS), products/subscriptions for developer portal monetization, tiers (Consumption, Developer, Basic, Standard, Premium), **self-hosted gateway** for hybrid/on-prem/edge, VNet injection (internal/external) or private endpoint; **API Center** for inventory (optional); **App Configuration** for feature flags/config.
  - **Caching:** **Azure Front Door** caching (global edge, static/dynamic); classic **Azure CDN** is being consolidated into Front Door; **Azure Managed Redis** (newer first-party Redis offering, Redis Enterprise-based tiers incl. active-active geo-replication) vs **Azure Cache for Redis** (classic Basic/Standard/Premium: replica, clustering, VNet, geo-replication); use Redis for session state, output cache, distributed locks, leaderboards (sorted sets); Front Door for global HTTP acceleration; in-memory vs distributed cache.
  - **Configuration management:** **Azure App Configuration** (centralized key-value, labels for environments, feature flags + Feature Manager, Key Vault references, snapshots, point-in-time), Key Vault for secrets, App Service app settings, Azure Automation / Guest Configuration for machine config, Azure Policy for guardrails.
  - **Automated deployment:** **ARM templates / Bicep** (declarative, idempotent, `what-if`), **Deployment Stacks** (lifecycle-managed, deny outside changes, delete protection), **Template Specs** (versioned reusable templates in an RG), **Azure Verified Modules**; CI/CD via Azure DevOps Pipelines or GitHub Actions (workload identity federation/OIDC); patterns: blue-green (slot swaps), canary (weighted routing), rolling updates (VMSS/AKS), immutable infrastructure; configuration management (Ansible/Chef/Puppet, DSC); GitOps for AKS (Flux/Argo). "No code / citizen developer integration" → Logic Apps; "repeatable environment provisioning across subscriptions" → Bicep + Deployment Stacks at MG scope.
- **Lab:** create a Service Bus namespace + topic + subscription with a filter; deploy a Function with a Service Bus trigger (or peek messages in the portal); create an APIM instance (Consumption tier is cheapest) and import an HTTP API (e.g., your Function) with a rate-limit policy; create an App Configuration store with a feature flag and Key Vault reference; write a small Bicep file to deploy a storage account and run `az deployment group what-if`.
- **Checkpoint:** 15 questions on application architecture.

### Day 10 — Sat 9 Jan · Networking (~4.5 h — the hardest day; go slow)
- **Objectives:** Connect Azure resources to internet · to on-premises networks · optimize network performance · optimize network security · load-balancing and routing.
- **Key decisions to master** → [10 — Networking](./decision-tables/10-networking.md):
  - **Fundamentals:** VNet, subnets, IP addressing (plan non-overlapping address space), NSG (stateful, allow/deny, priority, service tags, application security groups) vs **Azure Firewall** (stateful, FQDN filtering, threat intelligence, DNAT, SNAT, forced tunneling, network/application rules; Premium adds TLS inspection/IDPS); Azure Firewall Basic/Standard/Premium; **Azure Virtual Network Manager (AVNM)** (hub-and-spoke/mesh topology across subscriptions + **Security Admin Rules** that evaluate before NSGs); **DDoS Protection** (infrastructure always on; **Network Protection** for VNets/up to 100 public IPs vs **IP Protection** for per-IP adaptive tuning and telemetry); Web Application Firewall on Application Gateway/Front Door (OWASP rules, bot protection).
  - **Internet ingress/egress:** Public IP (Standard SKU, zone-redundant, static), **NAT Gateway** (outbound SNAT for a subnet, scalable — preferred over Load Balancer outbound rules), **Azure Bastion** (managed RDP/SSH over TLS in browser, no public IP on VMs; Basic/Standard/Premium tiers), Just-in-Time VM access (Defender for Cloud).
  - **Private access to PaaS:** **Service endpoints** (subnet → Azure service over the Microsoft backbone; service still has a public endpoint, restricted by firewall/ACL; no extra cost) vs **Private Endpoints / Private Link** (private IP in your VNet from a Private Link resource, disables public exposure, requires **Private DNS zone** or DNS forwarding; costs per endpoint/hour). "No public internet exposure" → Private Endpoint + Private DNS; "restrict Storage to a specific subnet, no extra cost, no private IP needed" → Service Endpoint.
  - **Hybrid connectivity:** **Site-to-Site VPN** over internet (IPsec/IKE, active-active, route-based vs policy-based, BGP, local network gateways, connection objects, VPN Gateway SKUs), **Point-to-Site VPN** (certificate, Entra ID, RADIUS auth; Azure VPN Client), **ExpressRoute** (private dedicated circuit via connectivity provider; not encrypted by default → ExpressRoute Direct/MACsec or IPsec over ExpressRoute; circuits + peerings: Azure private, Microsoft, public; Global Reach for site-to-site via Microsoft backbone; FastPath for bypassing the gateway data path; ExpressRoute Gateway SKUs), **VPN Gateway vs ExpressRoute** decision (budget, SLA, bandwidth, deterministic latency → ER; quick/cost-effective → VPN; HA via active-active gateways and zone-redundant SKUs), **Virtual WAN** (managed global transit hub, any-to-any, branch/VPN/ER/peering, secured virtual hubs with Firewall Manager), **Azure Route Server** (dynamic routing with NVAs in a VNet, BGP), ExpressRoute + VPN coexistence (ER primary, VPN failover).
  - **Global/regional routing and load balancing:**
    - **Front Door** — global L7 HTTP(S), anycast edge, latency-based routing, caching, WAF, TLS offload, URL rewrite, health probes, failover across regions; Standard vs Premium (Private Link origins). Global HTTP(S) app across regions.
    - **Application Gateway** — regional L7 HTTP(S) reverse proxy, path/host-based routing, TLS termination/end-to-end, WAF, autoscaling, zone redundancy, VNet-internal or public; v2 SKUs. Regional web app routing inside a VNet or with private backends; rewrite, header rules, mTLS, WebSocket.
    - **Traffic Manager** — global DNS-based routing for any endpoint: priority, weighted, performance, geographic, multivalue, subnet; not a proxy, no TLS termination/caching. Global failover/load distribution for non-HTTP or when a proxy is not possible/needed, or DNS-level routing.
    - **Azure Load Balancer** — regional L4 TCP/UDP, ultra-low latency, public or internal, Standard SKU zone-redundant, HA ports, health probes, floating IP; no TLS termination/URL routing. Backend pool of VMs/VMSS, internal tiers, non-HTTP protocols, SQL Always On listeners.
    - **Service built-ins** — App Service/AKS/Functions built-in load balancing; Application Gateway for Containers for AKS ingress.
    - Chain to remember: Front Door (global HTTP) → Application Gateway (regional HTTP in VNet) → Load Balancer (regional L4) → Traffic Manager (global DNS).
  - **Routing & topology:** system routes vs **user-defined routes (UDR)** vs BGP; next-hop types (virtual appliance, virtual network gateway, internet, VNet peering); **hub-and-spoke** (hub: Firewall, Bastion, VPN/ER gateway, DNS; spokes peer to hub, transit via Firewall + UDR; spoke-to-spoke via hub firewall); VNet peering (non-transitive; global peering; gateway transit; allow forwarded traffic); **Azure DNS** public zones vs **Private DNS zones** + Private Resolver / DNS forwarding; **Azure DNS Private Resolver** for on-prem ↔ Azure DNS.
  - **Performance optimization:** region proximity, Front Door anycast + caching, ExpressRoute FastPath, gateway SKUs, accelerated networking, zone-redundant gateways, Virtual WAN, peering instead of hairpinning through VPN, Premium networking on VMs.
- **Lab (pick 3–4, tear down after):** VNet with app subnet + NSG rules; Private Endpoint for a storage account + Private DNS zone link, test resolution from a VM; create a VPN Gateway (takes 20–45 min) or just the local network gateway/plan; deploy an internal Standard Load Balancer with two VMs or Application Gateway with path-based routing; write a UDR to a firewall/NVA; create Azure Firewall only if you delete it right after (costs ~US$1+/h).
- **Checkpoint:** 20 questions on networking; target ≥16/20.

### Day 11 — Sun 10 Jan · Migrations + full mixed checkpoint (~4 h)
- **Objectives:** Evaluate a migration solution that leverages the **Microsoft Cloud Adoption Framework (CAF)** for Azure · evaluate on-premises servers, data, applications for migration · recommend a migration solution to IaaS and PaaS · migrating databases · migrating unstructured data.
- **Key decisions to master** → [11 — Migrations (CAF)](./decision-tables/11-migrations.md):
  - **CAF phases:** Strategy → Plan → Ready (landing zones, identity, network, governance baseline) → Adopt (Migrate + Innovate) → Govern → Manage. Landing zones: platform landing zone (identity, management groups, networking, security, logging) vs application landing zones. Azure landing zone accelerator / Terraform/Bicep deployment. Well-Architected Framework pillars: reliability, security, cost optimization, operational excellence, performance efficiency.
  - **Azure Migrate:** Discovery/Assessment (agentless VMware/Hyper-V/physical; dependency analysis; sizing recommendations; cost estimation), Server Migration tool, Database Migration tooling, App Service Migration Assistant, Data Migration Assistant (DMA), Azure Database Migration Service (DMS), Azure Data Box (offline bulk), AzCopy/Storage Mover, Azure File Sync, Azure Site Recovery for servers.
  - **Evaluating workloads / strategies:** the 6 Rs (rehost, replatform, refactor/re-architect, repurchase, retain, retire) and when each fits: rehost for fastest/lowest risk (VMs/AVS); replatform for PaaS with minimal code change (SQL → Azure SQL MI, web → App Service); refactor when cloud-native gains justify code change (microservices, Functions, Container Apps); repurchase → SaaS; retain → keep on-prem/hybrid (latency, compliance; manage with Arc); retire → decommission.
  - **IaaS vs PaaS migration decisions:** SQL Server → Azure SQL MI (near-zero code change) vs SQL Database (modernize) vs SQL on VM (unsupported features); web apps → App Service / App Service Environment / containers; file servers → Azure Files (SMB, identity-based) + Azure File Sync for caching; large unstructured datasets → Data Box (offline, limited bandwidth, TB–PB) vs AzCopy over network vs Azure File Sync; databases with minimal downtime → DMS online mode / Managed Instance link / log shipping.
  - **Cost & licensing:** Azure Hybrid Benefit for Windows Server/SQL Server, Extended Security Updates options (on Azure VMs, on-prem, multi-cloud via Azure Arc), right-sizing from Azure Migrate assessments, reservations/savings plans.
  - **Hybrid management:** Azure Arc-enabled servers/Kubernetes/SQL Server/data services, Azure Update Manager, Azure Monitor for hybrid, Defender for Cloud multi-cloud.
- **Lab / review:** in Azure Migrate create a project and walk through assessment creation on a sample/imported inventory (or review a sample assessment in the portal docs); re-read the two decision tables you scored worst on.
- **Checkpoint (D4 + mixed):** 40-question mixed set covering all four domains (or the first full practice assessment if you've held off); target ≥80%. Log misses by domain.

### Day 12 — Mon 11 Jan · Full timed practice exam #1 + deep review (~2.5–3 h)
- **Do:** Sit a full official-style practice exam in one timed block, closed-book ([`practice/Question-Bank.md`](./practice/Question-Bank.md) Q1–Q100 in 90 min, or Microsoft Learn Practice Assessment). No pausing to look things up.
- **Review (more important than the exam):** for every question — right or wrong — write one line: *what constraint did the stem give me, what did I pick, what should I have picked, and the one rule that separates them.* Tag by domain. Group misses: knowledge gap vs misread stem vs AWS reflex.
- **Target:** ≥75% correct. Below 70% → Day 13 = weak domains only, replace practice exam #2 with two 20-question sets from your worst domains.
- **Drill:** re-take all the mini-quiz questions you got wrong on Days 2–11.

### Day 13 — Tue 12 Jan · Repair weak domains + practice exam #2 (~3 h)
- **Block 1 (90 min):** targeted re-study of the 2 domains with the lowest Day-12 scores or most misses — re-read your decision tables, watch the matching segment of a cram video, do 15–20 questions per weak domain.
- **Block 2:** practice exam #2 — complete **Q101–Q125** (gap-fill, multi-format & Case Study 1) in [`practice/Question-Bank.md`](./practice/Question-Bank.md) plus any missed items from Day 12. Target ≥80–85%. Review misses the same way.
- **Memory consolidation (30 min):** from blank paper, reproduce: (1) the four domains and weights, (2) AWS→Azure map, (3) the five load balancers, (4) the five messaging services, (5) SQL deployment options, (6) storage redundancy codes, (7) backup vs DR matrix, (8) auth methods and when each is right. If you can't reproduce one, re-read that page tonight.
- **Stop rule:** no new topics after today.

### Day 14 — Wed 13 Jan · Light review, logistics, rest (~1–1.5 h max)
- **Do:** review only your own one-page cheat sheet and error log (the rules you wrote). Skim the official study guide's objective list one last time and tick anything you can now explain in one sentence.
- **Logistics:** confirm exam date/time/time zone, ID requirements, test center/online proctoring setup (system test, quiet room, webcam), internet/power backup, and what tools are allowed (none for this exam). Follow the on-screen instructions for case studies.
- **Don't:** take another practice exam, cram a new service, or stay up late. Sleep is worth more than one more note.
- **Exam day (Thu 14 Jan):** skim the cheat sheet over breakfast only. During the exam: read the last sentence of the stem first, underline constraints (cost/effort/SLA/RTO), eliminate two options, flag and move on. If a question says "minimize administrative effort" and two options are technically valid, the managed/PaaS option wins. If it says "minimize cost" and two are valid, the tier/licensing lever decides.

---

## 4. Checkpoint tracker (fill in daily)

The canonical, interactive version lives in [`../TRACKER.md`](../TRACKER.md). Quick copy:

| Day | Topic | Score | Target | Missed rules to revisit |
|-----|-------|-------|--------|--------------------------|
| 1 | Baseline diagnostic | ___% | baseline | |
| 2 | Identity 1 | __/15 | 12 | |
| 3 | Identity 2 | __/15 | 12 | |
| 4 | D1 governance/monitoring | __/30 | 24 | |
| 5 | Relational data | __/12 | 10 | |
| 6 | D2 data + integration | __/25 | 20 | |
| 7 | D3 business continuity | __/20 | 16 | |
| 8 | Compute | __/15 | 12 | |
| 9 | Application architecture | __/15 | 12 | |
| 10 | Networking | __/20 | 16 | |
| 11 | D4 + mixed | __/40 | 32 | |
| 12 | Practice exam #1 | ___% | 75 | |
| 13 | Practice exam #2 | ___% | 80–85 | |

## 5. If your time is shorter than planned

- **Only 7–8 days:** keep Days 1, 4 (governance+monitoring), 5–7 (data + BC), 8–10 (compute, app, network), 12–13 (practice exams). Skip most labs; read the decision tables and do 15–20 questions per domain per day.
- **Only 1 h/day:** each day do the "Key decisions" + checkpoint only; move all labs to one weekend day (Day 10 or 11) and do 2–3 high-value labs (RBAC + Key Vault, Private Endpoint + DNS, Service Bus vs Event Grid, SQL deployment choice).
- **Never cut:** the two full practice exams with review (Days 12–13), the networking decision tables (Day 10), and Domain 1's hierarchy/RBAC/Policy/monitoring routing rules (Days 2–4).

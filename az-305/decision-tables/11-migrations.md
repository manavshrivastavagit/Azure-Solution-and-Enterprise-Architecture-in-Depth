# 11 — Migrations (Microsoft Cloud Adoption Framework)

**Day 11 · Domain 4:** Evaluate a migration solution that leverages the Microsoft CAF · evaluate on-premises servers, data, applications for migration · recommend IaaS/PaaS migration · databases · unstructured data.

## 1. CAF phases and what belongs in each

| Phase | Purpose | Outputs / tools |
|-------|---------|-----------------|
| **Strategy** | Why move; desired business outcomes; create the business case | Motivations, outcomes, financial justification |
| **Plan** | Which workloads, in what order; digital estate | Inventory, assessments, migration waves, timelines |
| **Ready** | Prepare the landing zone and people | Platform landing zone (identity, networking, governance, logging, security), application landing zones; Azure landing zone accelerator |
| **Adopt** | Migrate and/or innovate | Migrate (Azure Migrate, ASR, DMS, Data Box, File Sync); Innovate (new cloud-native builds) |
| **Govern** | Control cost, security, operations | Azure Policy, budgets, security baselines, compliance |
| **Manage** | Operate the cloud estate | Azure Monitor, Backup, Update Manager, Defender for Cloud, Arc |

**Landing zones:** platform landing zone (shared services: identity, connectivity, management groups, policies, logging) vs application landing zones (workload subscriptions). Subscriptions are the unit of scale and governance.

**Well-Architected Framework pillars:** reliability, security, cost optimization, operational excellence, performance efficiency. Use for "evaluate the design" case studies.

## 2. Migration strategies (the 6 Rs)

| Strategy | Definition | Azure example | Choose when |
|----------|-----------|---------------|-------------|
| **Rehost** | Move as-is, IaaS | VMware VM → Azure VM (ASR/Azure Migrate); SQL → SQL on VM | Speed/lowest risk; no code change; incompatible app |
| **Replatform** | Move with minor changes to PaaS | Web app → App Service; SQL → SQL Managed Instance / SQL Database; file server → Azure Files | Get managed benefits with minimal code change |
| **Refactor / re-architect** | Change the architecture for cloud | Monolith → microservices on Container Apps/Functions; add cache/queue | Long-term agility/scale worth the investment |
| **Repurchase** | Replace with SaaS | CRM → Dynamics 365 / Salesforce | SaaS exists and fits |
| **Retain** | Keep on-prem or hybrid | Latency/compliance/regulatory; manage with Azure Arc | Moving adds no value/blocked |
| **Retire** | Decommission | Duplicate/unused workloads | No longer needed |

(Some frameworks add "Relocate" at hypervisor level, e.g., Azure VMware Solution.) "Fastest migration with least risk" → rehost; "minimize ongoing admin effort while keeping app working" → replatform; "optimize for cloud scale and resilience" → refactor.

## 3. Migration assessment and tooling

| Need | Tool / service |
|------|----------------|
| Discover on-prem inventory, dependencies, readiness, right-size, cost estimate | **Azure Migrate: Discovery and Assessment** (agentless VMware/Hyper-V/physical; agent-based for bare metal/dependencies) |
| Migrate on-prem servers (VMware/Hyper-V/physical) to Azure VMs | **Azure Migrate: Server Migration**; ASR for DR-style replication |
| Migrate whole VMware software-defined datacenters, keep VMware tools | Azure VMware Solution (relocate) |
| Migrate SQL Server: assess compatibility, then move | Data Migration Assistant (assessment), **Azure Database Migration Service**; Azure SQL Managed Instance link / log shipping for low downtime; backup/restore to blob → restore |
| Migrate PostgreSQL/MySQL to Flexible Server | Azure Database Migration Service / pg_dump/mysqldump / replication tools |
| Migrate web apps to App Service | **App Service Migration Assistant** / Azure Migrate web app assessment |
| Move files/shares to Azure Files | Azure File Sync / Azure Migrate / Storage Mover / robocopy |
| Bulk offline data transfer | **Azure Data Box** (one-time, TB–PB, slow/intermittent network) / Data Box Disk |
| Online data copy | AzCopy, Storage Explorer, Storage Mover, Azure Data Factory |
| Plan network and identity before migration | Landing zone: hybrid identity (Entra Connect/Cloud Sync), ExpressRoute/VPN, DNS, private access |
| Cost after migration | Azure Migrate cost estimates; Azure Hybrid Benefit; right-size from assessment; reservations |

## 4. Migration decision table by workload

| Workload | IaaS path | PaaS path (preferred when compatible) | Key lever |
|----------|-----------|---------------------------------------|-----------|
| Web/API app on VMs using IIS/.NET/PHP/Node | Azure VMs | **App Service** / Containers / Container Apps | Minimal code change vs managed platform |
| SQL Server OLTP | SQL on Azure VM | **SQL Managed Instance** (near zero change) or **Azure SQL Database** (modernize) | Compatibility features vs cloud benefits |
| Open-source database | VM | PostgreSQL/MySQL Flexible Server | Managed HA, backups, scale |
| File server (SMB) | Azure Files + File Sync (cache on-prem) | Azure Files (identity auth) | Identity-based access; cloud tiering |
| Large unstructured archive | Blob Storage (Cool/Archive) via Data Box/AzCopy | — | Offline vs online transfer; cost tier |
| Data warehouse / BI | VMs/SQL | Synapse / Fabric / Databricks | Modern analytics architecture |
| Containers | AKS self-managed apps | Container Apps / AKS | Operational overhead vs control |
| Legacy needing LDAP/Kerberos | VMs + Entra Domain Services | Entra Domain Services + domain-joined resources | Managed directory |

**Low-downtime database migration signals:** Azure SQL Managed Instance link (SQL Server 2019/2022 to MI), DMS online mode, active geo-replication/log shipping for cutover; for file servers, Azure File Sync with cloud tiering.

## 5. Cost & licensing after migration

| Lever | Effect |
|-------|--------|
| **Azure Hybrid Benefit** (Windows Server, SQL Server; Azure Arc-enabled servers for on-prem licenses) | Save the OS/SQL license portion on Azure VMs/SQL; can run on Azure (AHB), on-prem with Software Assurance, or multi-cloud via Arc |
| **Right-sizing from Azure Migrate assessment** | Avoid overprovisioned VMs |
| **Reserved capacity / savings plans** | 1- or 3-year discounts for steady workloads |
| **Decommission unused workloads (retire)** | Largest quick win |
| **Tier selection** | Blob Cool/Archive, SQL serverless/DTU, App Service Standard vs Premium as needed |

**Extended Security Updates (ESU) for Windows Server 2012/R2, SQL Server 2012/2014:** can be delivered on Azure VMs, on-prem, or multi-cloud via Azure Arc (verify current options). "Unsupported on-prem OS must keep getting security patches with minimal change" → rehost to Azure VM with ESU/AHB or upgrade path.

## 6. One-line answers

- **Server dependency mapping before migration** → Azure Migrate agent-based dependency analysis (or agentless VMware).
- **Petabyte dataset, 100 Mbps link** → Azure Data Box.
- **SQL Server with SQL Agent jobs and linked servers to Azure PaaS with no code changes** → Azure SQL Managed Instance.
- **Branch office file server, need local performance + cloud backup** → Azure File Sync.
- **Keep the workload on-prem for data sovereignty but use Azure management** → Retain + Azure Arc.

## Add your own rows

| Requirement | Answer | Why |
|-------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — Cloud Adoption Framework, Azure Migrate, Azure SQL Managed Instance link, Azure File Sync, Data Box, Azure Hybrid Benefit docs. Verify current tooling names and ESU options on Microsoft Learn.

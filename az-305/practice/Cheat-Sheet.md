# AZ-305 Cheat Sheet — Decision Matrices, Numbers & Traps

**Exam:** AZ-305 Designing Microsoft Azure Infrastructure Solutions · passing score **700/1000** · skills measured as of **17 Apr 2026**.
**Weights:** Identity, governance & monitoring **25–30%** · Data storage **20–25%** · Business continuity **15–20%** · Infrastructure **30–35%**.
**Prerequisite for the Expert badge:** AZ-104 (Azure Administrator Associate).
**Use:** daily 5-minute recall; full read 48 hours before the exam. Everything here is detailed in the [decision tables](../decision-tables/) and drilled by the [100-question bank](./Question-Bank.md).

---

## 0. The exam in one box

| Question type | Clue | Strategy |
|---------------|------|----------|
| Single-answer scenario | Long stem, 4 designs | Read ask first → underline hard constraints → eliminate → apply qualifier |
| Choose two/three | "Which two…" | Check if each answer is *part of* or a *complete* solution |
| Yes/No ("Does this meet the goal?") | Proposed fix | Must satisfy **all** requirements; partial = No |
| Drag/drop, hotspot, dropdown | Order or pick values | Dependency order; scope (zone/region/global) and layer (L4/L7/DNS) first |
| Case study | Long brief + several questions | Build a numbered requirements table once; each question uses only 1–2 rows |

**Qualifier → winner:** *minimize admin effort* → managed/PaaS with fewest components · *minimize cost* → cheapest tier/licence that still passes constraints · *lowest latency* → closest/fastest tier · *least privilege* → built-in data-plane role at narrowest scope · *RPO 0 in-region* → zone redundancy · *RTO minutes across regions* → geo-replication/failover groups/ASR · *hours* → backup.

---

## 1. Identity, governance & monitoring

### 1.1 Entra ID features by requirement

| Requirement | Recommend |
|-------------|-----------|
| Partners/consultants sign in with their own corporate credentials | **B2B collaboration** (guest users) + Conditional Access |
| Customers sign up themselves (email/social), branded | **Microsoft Entra External ID** (external tenant; B2C is legacy) |
| Legacy app needs LDAP/Kerberos/NTLM/domain join, no on-prem DCs | **Microsoft Entra Domain Services** |
| Publish on-prem web app over HTTPS with no inbound firewall ports (Kerberos/WIA) | **Application Proxy** (+ KCD) |
| MFA, block legacy auth, require compliant device, location-based rules | **Conditional Access** (P1) |
| Sign-in/user risk policies, Identity Protection, PIM, access reviews | **Entra ID P2** (Identity Protection: user risk + sign-in risk Conditional Access) |
| Phishing-resistant passwordless admin sign-in | **Passkeys (FIDO2)** + Conditional Access authentication strength |
| SaaS app used by users from many customer tenants | **Multitenant app registration** + consent + app roles |
| On-prem AD users access Azure apps | Entra Connect Sync / Cloud Sync |

| Hybrid auth method | Password checked | Key traits | Pick when |
|--------------------|------------------|------------|-----------|
| **PHS** (password hash sync) | Entra ID | Simplest; hash of hash synced; leaked-credential detection | Default, least on-prem |
| **PTA** (pass-through) | On-prem AD via lightweight agents | No password hash in cloud; outbound only | Policy forbids hash sync in cloud; no AD FS |
| **Federation (AD FS)** | On-prem AD FS | Most components (farm, WAP, certs) | Existing third-party MFA/claims or smart-card requirement |
| **Cloud Sync** vs Connect Sync | — | Cloud Sync: lightweight, no SQL; Connect Sync: advanced transformations, writebacks | Lightweight → Cloud Sync |

### 1.2 Workload identity & secrets

| Requirement | Recommend |
|-------------|-----------|
| Azure resource accesses Key Vault/Storage/SQL without secrets | **Managed identity** + Azure RBAC role |
| One identity shared by several resources; survives resource re-creation | **User-assigned** managed identity (system-assigned = tied to one resource's lifecycle) |
| External CI/CD (GitHub Actions etc.) with no stored secret | **Workload identity federation (OIDC)** |
| Secret referenced from App Service config, not visible to developers | **Key Vault reference** + managed identity |
| Read secret values only, one vault | **Key Vault Secrets User** at vault scope |
| Manage secrets (write) | Key Vault Secrets Officer; vault management = Key Vault Contributor/Administrator |
| Single-tenant dedicated HSM, FIPS 140-2 Level 3 | **Azure Managed HSM** (Key Vault Premium = multi-tenant HSM-protected keys) |
| Non-secret settings, environment labels, feature flags | **Azure App Configuration** + Key Vault references |

### 1.3 Authorization & identity governance

| Requirement | Recommend |
|-------------|-----------|
| Read-only everything across all subscriptions, least admin | **Reader at management group scope** to a group |
| Manage VMs but not networking/RBAC | **Virtual Machine Contributor** at RG scope |
| Manage all resources but not grant access | Contributor |
| Grant access only | User Access Administrator / Owner |
| Just-in-time admin role with approval, MFA, justification, expiry | **PIM eligible assignment** |
| Bundle of access (resources + apps + SharePoint) with approval + expiry | **Entitlement management access package** |
| Periodic attestation of who still needs access | **Access reviews** |
| Custom permission set not covered by built-in roles | Custom role JSON (`Actions`, `NotActions`, `DataActions`, `AssignableScopes`) |

### 1.4 Governance

| Requirement | Recommend |
|-------------|-----------|
| Enforce allowed regions / required tags across existing and future subscriptions | **Azure Policy initiative at management group scope** |
| Block deployments violating rules | Policy effect **Deny** |
| Flag non-compliance only | **Audit** |
| Add a field/default at create | **Append** |
| Auto-add/change tags (including existing resources) | **Modify** + **remediation task** |
| Deploy diagnostics/monitoring automatically when missing | **DeployIfNotExists** + remediation |
| Prevent accidental deletion but allow edits | **CanNotDelete** lock (inherits to children) |
| Prevent all changes | ReadOnly lock (can break operations) |
| Chargeback by department | **Tags** (not inherited by default; use Modify policy) + Cost Management |
| Alert on spend thresholds | **Budgets** (actual + forecasted alerts → email/action group) |
| Recommendations to cut waste | Azure Advisor |
| Cloud security posture (CSPM), Secure Score, regulatory compliance | **Microsoft Defender for Cloud** |
| Data governance, data map, catalog, sensitivity labels across estates | **Microsoft Purview** |

**Hierarchy:** management group → subscription → resource group → resource (RBAC/Policy inherit down). MGs = governance/cost grouping; subscriptions = scale/quota + billing; RGs = lifecycle boundary; resources belong to exactly one RG.

### 1.5 Logging & monitoring

| Requirement | Recommend |
|-------------|-----------|
| Centralize platform/resource logs for querying & alerting | **Diagnostic settings → Log Analytics workspace** (KQL) |
| Cheap, immutable, long-term (7 years) archive, never queried | Diagnostic settings → **Storage account** + **time-based retention (immutability)** |
| Stream logs to third-party SIEM near real time | Diagnostic settings → **Event Hubs** (direct; no workspace first) |
| Native cloud SIEM/SOAR | **Microsoft Sentinel** on a Log Analytics workspace |
| One workspace, central team sees all, app teams see only their resources via existing RBAC | Single workspace with **resource-context access** ("resource or workspace permissions") |
| Know which resource was deleted/modified and by whom | **Activity log** (export for >90 days retention) |
| Alert on resource deletion | **Activity log alert** |
| Alert on CPU > 80% | **Metric alert** + action group |
| Alert when an event count in logs crosses a threshold | **Log search alert** (KQL + frequency/window) |
| Update recipients once for many alert rules | One **action group** referenced by all alert rules |
| Suppress alerts during maintenance | **Alert processing rule** |
| App request failures, latency, dependencies, traces | **Application Insights** |
| VM guest CPU/memory/process/dependency map | **VM Insights** (**Azure Monitor Agent (AMA)** + **Data Collection Rules (DCR)**; legacy MMA/OMS retired) |
| Kubernetes monitoring | **Container Insights** |
| Dashboards across subscriptions | Workbooks / Managed Grafana |
| Network connectivity & traffic logging | Network Watcher: IP flow verify, next hop, connection monitor; **VNet flow logs** (NSG flow logs retiring Sep 2027; new creation blocked) |

**Numbers:** platform metrics **93 days** · activity log **90 days** in portal (export for longer) · Log Analytics interactive retention default **30 days**, up to **730 days** (+ archive tier) · Azure Monitor Agent collects via **data collection rules (DCR)**.

---

## 2. Data storage

### 2.1 Relational: which deployment?

| Signal | Service |
|--------|---------|
| Cloud-native app, single DB / many small DBs, minimal ops | **Azure SQL Database** |
| Many tenant DBs with spiky, non-overlapping usage | SQL Database **elastic pool** |
| Lift-and-shift SQL Server needing **SQL Agent, cross-DB three-part names, CLR, linked servers, transactions across DBs**, no OS patching | **Azure SQL Managed Instance** |
| Needs **OS access, registry, third-party agents/drivers, specific SQL build/update**, unsupported features | **SQL Server on Azure VMs** |
| Managed open-source PostgreSQL/MySQL with HA, read replicas | **Azure Database for PostgreSQL / MySQL Flexible Server** |
| Third-party engine (Oracle, Db2, custom) | On Azure VM / marketplace |

| Azure SQL Database tier | Signal |
|-------------------------|--------|
| **DTU** (Basic/Standard/Premium) | Small/simple, predictable, bundled, least planning |
| **Serverless GP** | Dev/test or intermittent, **auto-pause** when idle |
| **General Purpose vCore** | Standard production OLTP; configurable zone redundancy |
| **Business Critical** | **In-memory OLTP, local SSD, lowest latency, readable secondary included**, zone-redundant by default |
| **Hyperscale** | Very large DB (up to ~100 TB), **rapid scale-out, named read replicas** |
| **Elastic pool** | Many DBs sharing fluctuating compute/storage |

**Protection features:** TDE (at rest, on by default; CMK possible) · **Always Encrypted** (client-side; DBAs never see plaintext; keys held by app) · **Dynamic Data Masking** (masks for non-privileged users; UNMASK role for finance) · Row-Level Security (row filtering) · Ledger (tamper evidence) · **PITR 7–35 days** · **LTR up to 10 years** · Defender for SQL · auditing · auto-failover groups (stable listeners, automatic/manual failover).

### 2.2 Storage accounts, redundancy & access

| Requirement | Account / option |
|-------------|------------------|
| General Blob/Files/Queue/Table, all redundancy codes | **Standard GPv2** |
| Highest-performance block blobs | **Premium Block Blobs** (LRS/ZRS) |
| Premium SMB/NFS file shares | **Premium File Shares** (LRS/ZRS) |
| Page blobs for VHDs | Premium Page Blobs (LRS) |

| Redundancy | Survives zone failure? | Survives region failure? | Secondary readable? |
|------------|:---------------------:|:------------------------:|:-------------------:|
| LRS | ❌ | ❌ | ❌ |
| ZRS | ✅ | ❌ | ❌ |
| GRS | ❌ (primary LRS) | ✅ async | ❌ |
| RA-GRS | ❌ | ✅ async | ✅ read-only secondary endpoint |
| GZRS | ✅ | ✅ async | ❌ |
| RA-GZRS | ✅ | ✅ async | ✅ |

**Traps:** geography replication is **asynchronous** (RPO minutes). **Azure Files does not support RA-GRS/RA-GZRS read access** — standard SMB shares support LRS/ZRS/GRS/GZRS only, and you must initiate a storage account failover to use the secondary region; premium/SSD shares LRS/ZRS only (no geo). Standard SMB shares are the only Azure Files option for geo-redundancy.

| Access method | Scope | Key fact |
|---------------|-------|----------|
| Account key | Whole account | Full data access; rotate with 2 keys; store in Key Vault; can disable shared key |
| Service SAS | One service | Signed with account key; can be tied to a **stored access policy** (revocable, max 5 per container/queue/table) |
| Account SAS | Multiple services | Signed with account key; no stored-policy revocation |
| **User delegation SAS** | Blob only | **Entra-backed, most secure**, max 7 days |
| Entra ID + RBAC data roles | Data plane | Storage Blob Data Reader/Contributor/Owner |

| Blob need | Feature |
|-----------|---------|
| Overwritten blob → restore previous content automatically | **Blob versioning** |
| Deleted blob/container → recover | **Soft delete** (blob + container), 1–365 days |
| Immutable WORM for compliance | Immutability policy (time-based retention / legal hold) |
| Cheapest rarely/never-read archive (hours to rehydrate) | **Archive tier** + lifecycle rule (Cool 30d, Cold 90d, Archive 180d early-deletion penalties) |
| Async copy specific containers to another account/region | **Object replication** (needs versioning + change feed) |
| Restrict storage to one subnet cheaply, no private IP | **Service endpoint** + storage firewall |
| No public endpoint, private IP, on-prem access | **Private endpoint** + Private DNS zone + disable public access |
| Vaulted blob backups with retention restored to new account | **Backup vault** + blob backup policy |

| File need | Option |
|-----------|--------|
| SMB lift-and-shift with AD DS/Entra DS/Entra Kerberos auth | **Azure Files** |
| High-performance NFS/SMB (SAP HANA, HPC, sub-ms) | **Azure NetApp Files** |
| Local LAN-speed cache + central cloud share + tiering | **Azure File Sync** (cloud endpoint + server endpoints + cloud tiering) |
| Simple cheap key-value NoSQL, fixed schema | **Table Storage** |
| Big data analytics lake, hierarchical namespace, atomic renames, POSIX ACLs + RBAC | **Azure Data Lake Storage Gen2 (ADLS Gen2)** |
| Global JSON/multi-model NoSQL, multi-region writes, low latency | **Cosmos DB** (NoSQL, MongoDB, Cassandra, Gremlin, Table APIs) |

**Cosmos DB consistency (strongest → weakest):** Strong → Bounded staleness → **Session (default; read your own writes)** → Consistent prefix → Eventual. Multi-region writes require non-strong levels. **Partition key:** high-cardinality, even distribution, immutable once chosen (20 GB logical partition max). **Throughput:** Provisioned (predictable), Autoscale (spiky), Serverless (dev/intermittent).

### 2.3 Integration & analytics

| Requirement | Service |
|-------------|---------|
| Code-free ETL/ELT, 100+ sources, SSIS | **Azure Data Factory** |
| Provisioned MPP data warehouse, T-SQL | **Synapse dedicated SQL pool** |
| Query lake files without loading (pay per query) | Synapse serverless SQL pool |
| Spark notebooks, Delta Lake, ML, lakehouse | **Azure Databricks** |
| Unified SaaS analytics (OneLake, warehouse, Spark, Power BI, real time) | **Microsoft Fabric** |
| Real-time stream processing with SQL-like windows | **Azure Stream Analytics** |
| High-volume event ingestion / telemetry stream | **Event Hubs** |
| Offline bulk data transfer (TB–PB, slow link) | **Azure Data Box** |

---

## 3. Business continuity

### 3.1 Vault and workload map

| Workload | Backup | HA in-region | DR across region |
|----------|--------|--------------|------------------|
| Azure VM | Recovery Services vault; agentless snapshot; **file/folder recovery** from recovery point | Availability zone (99.99%) or availability set (99.95%) | **Azure Site Recovery** Azure→Azure (+ recovery plans) |
| SQL in Azure VM | Recovery Services vault (workload extension) | Always On AG across zones | Always On across regions / ASR |
| Azure SQL Database | Built-in PITR 7–35 d + LTR up to 10 y | Zone redundancy (BC default; GP configurable) + readable secondary | **Auto-failover group** (stable listener; async replication) / active geo-replication |
| Azure SQL Managed Instance | Built-in PITR + LTR | Zone redundancy | Failover group |
| PostgreSQL/MySQL Flexible Server | Built-in backups (geo-redundant optional) + LTR | **Zone-redundant HA** (standby in another zone, auto-failover) | Geo-redundant backup / read replicas |
| Blob | **Backup vault** (vaulted backup policy); soft delete/versioning | ZRS/GZRS | GRS/GZRS or object replication |
| Azure Files (standard SMB) | Recovery Services vault (share snapshots) + share snapshots/soft delete | ZRS | GRS/GZRS + storage account failover (no RA read) |
| Cosmos DB | Periodic or continuous backup (PITR) | Multi-region replication | **Multi-region writes** + conflict resolution |
| AKS | Backup extension / third-party | Zones + multiple node pools | Multi-region active-active behind Front Door/TM |

**Vault rule:** VMs, SQL in VM, SAP HANA in VM, Azure Files, on-prem agents (MARS for files/folders; MABS/DPM for app-aware VMs/SQL) → **Recovery Services vault**. Blobs, disks/operational, PostgreSQL/MySQL Flexible Server, AKS → **Backup vault**.

**Composite SLA:** Serial dependencies multiply ($SLA_{\text{total}} = SLA_1 \times SLA_2$); parallel active-active redundancy raises availability ($1 - (1 - SLA)^n$). Example: two 99.95% regions active-active = $1 - 0.0005^2 = 99.999975\%$.

| Requirement | Recommend |
|-------------|-----------|
| Recover single folder/file from VM backup | File/folder recovery from recovery point |
| Recover deleted container | Container soft delete |
| Backup deletion must need approval from another tenant/team | **Multi-user authorization + Resource Guard** in separate tenant/subscription |
| Immutable backups / tamper-proof | Vault immutability + Resource Guard |
| Copy backups to paired region | GRS vault + **cross-region restore** |
| Zero data loss planned move of VMs to another region | ASR **planned failover** |
| DR drill without impacting production | ASR **test failover** into isolated VNet |
| Unexpected regional outage, pick recovery point | ASR **unplanned failover** → commit → re-protect |
| On-prem VMware/Hyper-V DR with ordered multi-tier startup + scripts | **ASR + recovery plans** |
| RPO 4 h / RTO 8 h data | Backup, not geo-replication |
| RTO minutes / RPO seconds–minutes across regions | ASR (VMs) / auto-failover group (SQL) / multi-region writes (Cosmos) / GRS failover (storage) |

**Traps**
- **Azure SQL geo-replication and failover groups are asynchronous** — no Azure SQL Database PaaS option gives zero RPO across regions. Zero data loss across regions = SQL Server on VMs with a synchronous Always On AG where latency allows; zero data loss in-region = zone redundancy.
- **Availability set** = rack/host failure; **zone** = datacenter failure; **region pair** = region loss. Match the failure scope in the stem.
- Backup ≠ DR; GRS alone doesn't give you a running app; a resource lock doesn't protect blob data; soft delete doesn't recover an overwritten blob (versioning does).
- Azure SQL failover groups need a secondary server in another region; geo-redundant backup storage is for restore, not automatic failover.

---

## 4. Infrastructure

### 4.1 Compute

| Signal | Recommend |
|--------|-----------|
| Existing .NET/IIS web app, minimal change, slots, autoscale | **Azure App Service** (Windows) / Web App for Containers |
| Full OS control, legacy, custom agents, registry/drivers, OS-specific SQL build | **Azure VMs** |
| Identical stateless VMs, autoscale, zone-spanning rolling upgrades | **VM Scale Sets** |
| Full Kubernetes API, operators/CRDs, node pools, GPU | **AKS** |
| Microservices, scale-to-zero, revisions/traffic split, Dapr, no cluster ops | **Azure Container Apps** |
| One-off/short-lived containers, no orchestration, per-second billing | **Azure Container Instances** |
| Private container registry | **Azure Container Registry** (Premium: private endpoint, geo-replication, content trust) |
| Sporadic event-driven tasks, pay per execution, cold start OK | **Functions Consumption** (+ Event Grid trigger) |
| Functions: VNet, scale-to-zero, per-function scaling, optional always-ready instances | **Functions Flex Consumption** (recommended serverless VNet plan) |
| Functions: no cold start, VNet, continuous, long timeout, custom containers | **Functions Premium** (always-ready, VNet) |
| Long-running stateful code-first workflow | **Durable Functions** |
| Low-code workflow, 400+ connectors, approvals | **Logic Apps** |
| Thousands of independent parallel tasks, interruption OK, cost first | **Azure Batch** with low-priority nodes |
| Single-tenant physical server, BYOL, hardware isolation | **Azure Dedicated Host** |
| VMware on dedicated Azure bare metal | Azure VMware Solution |

**VM facts:** availability set = fault domains + update domains; zone = datacenter isolation; **encryption at host** encrypts temp disk, caches, and data in transit (needs supported VM size); **Azure Disk Encryption** is guest-OS BitLocker/DM-Crypt backed by Key Vault. Premium SSD v2/Ultra don't support host caching. Ephemeral OS disk for stateless VMs. Cross-region VM move → Azure Resource Mover / backup-restore / IaC.

**App Service:** deployment slots/swaps require Standard+ (staging slot → swap, slot settings stick to the slot); autoscale Standard+; custom domains/TLS from Basic+ (Managed Certificate free, non-exportable, subdomains only); backup requires Standard+; **VNet integration = outbound**; **private endpoint/access restrictions = inbound**; App Service Environment v3 for dedicated private-scale.

### 4.2 Messaging & application architecture

| Signal | Recommend |
|--------|-----------|
| Ordered per customer (FIFO), duplicate detection, DLQ, transactions, filters | **Service Bus** queues with **sessions** / topics with subscriptions |
| High-volume stream (millions/sec), independent consumer groups, replay | **Event Hubs** (partition key for per-key ordering, Capture to Storage) |
| React within seconds to Azure resource events (blob created etc.), multiple subscribers, no polling | **Event Grid** system topic + event subscriptions |
| Simple cheap queue, no ordering/transactions, existing storage account | **Queue Storage** |
| Hybrid connection without opening firewall ports | Azure Relay |
| API gateway: rate limits/quotas, subscription keys, JWT validation, transformation, developer portal, self-hosted gateway | **API Management** |
| Central config, per-environment labels, feature flags, Key Vault refs | **App Configuration** |
| Distributed cache: sessions, sorted-set leaderboard, survive node failure | **Azure Managed Redis** (successor to retiring Azure Cache for Redis) |
| Cache public HTTP content globally | Front Door caching |
| Deny out-of-band changes to deployed resources + delete protection | **Deployment Stacks** with deny-settings + deletion protection |
| Preview IaC changes / reusable versioned templates | Bicep `what-if` / Template Specs |

**Purview** = data governance/compliance (data map, catalog, sensitivity labels, DLP). **Azure Arc** = manage servers/K8s/SQL outside Azure. **Microsoft Defender for Cloud** = security posture and recommendations.

### 4.3 Networking — load balancing

| Service | Layer | Scope | Protocols | Key features |
|---------|-------|-------|-----------|--------------|
| **Front Door** (Standard/Premium; Premium adds Private Link origins) | L7 | Global | HTTP(S) | Anycast, latency routing, caching, WAF, TLS offload, path routing, health probes |
| **Application Gateway** (v2) | L7 | Regional | HTTP(S), WS | Path/host routing, TLS termination/end-to-end, WAF, autoscale, zone redundancy, internal/external |
| **Traffic Manager** | DNS | Global | Any | Priority, weighted, performance, geographic, multivalue, subnet; health probes; no proxy/TLS |
| **Load Balancer** (Standard) | L4 | Regional | TCP/UDP | Zone-redundant, secure by default, HA ports, floating IP, probes, internal or public |

- Global HTTP + WAF + path routing + private origins → **Front Door Premium**.
- Regional HTTP + path routing + WAF inside VNet → **Application Gateway WAF v2**.
- Internal SQL AG listener on 1433, always to primary → **internal Standard LB + floating IP + probe**.
- Non-HTTP/on-prem endpoints across regions → **Traffic Manager**.
- SNAT exhaustion / outbound internet without inbound exposure → **NAT Gateway**.

### 4.4 Networking — connectivity, private access, routing

| Requirement | Recommend |
|-------------|-----------|
| One subnet → PaaS only, no private IP, no extra cost, backbone | **Service Endpoint** + PaaS firewall rule |
| No public endpoint, private IP, on-prem over VPN/ER | **Private Endpoint** + **Private DNS zone** (`privatelink.*`) + disable public access |
| Dedicated private circuit, 10 Gbps, deterministic latency, SLA | **ExpressRoute** (not encrypted by default; IPsec over ER or ER Direct + MACsec) |
| Branch over internet, IPsec, days, cheapest | **Site-to-Site VPN Gateway** |
| Many branches + VNets global any-to-any, secured hubs | **Virtual WAN** |
| Browser RDP/SSH to VMs with no public IP, no inbound 3389/22 | **Azure Bastion** (AzureBastionSubnet /26+) |
| Lease: block egress except Storage, no appliances | NSG outbound (allow Storage tag, deny Internet) + service endpoint |
| Spoke-to-spoke through hub Azure Firewall | **UDR** to firewall private IP + peering allow forwarded traffic + firewall IP forwarding |
| On-prem ↔ Azure DNS resolution | Private DNS zones + **Azure DNS Private Resolver** / DNS forwarding |
| Web app outbound calls into VNet | VNet integration |
| Inspect outbound FQDN, threat intel, DNAT, centralized egress | Azure Firewall (Basic/Standard/Premium) |
| Manage hub-and-spoke / mesh VNets at scale + org-wide **security admin rules** (evaluated before NSGs) | **Azure Virtual Network Manager (AVNM)** |
| Volumetric L3/L4 DDoS mitigation (all VNets in sub vs specific public IPs) | **Azure DDoS Protection** (Network Protection = up to 100 public IPs/plan; IP Protection = per-IP) |

**Design facts:** peering is **non-transitive**; VNets/subnets reserve **5 IPs** per subnet; NSG is stateful, default inbound allows VNet + Azure Load Balancer and denies everything else at 65500; NSG can attach to subnet and NIC, both apply; UDR overrides system/BGP routes (longest prefix match first, then UDR > BGP > system); next hops = VirtualNetworkGateway, VirtualNetwork, Internet, VirtualAppliance, None; Application Gateway is regional, Front Door is global; Standard LB + Standard public IP SKU matching required.

### 4.5 Migrations (CAF)

**CAF phases:** Strategy → Plan → Ready (landing zones) → Adopt (Migrate + Innovate) → Govern → Manage. **Well-Architected pillars:** reliability, security, cost optimization, operational excellence, performance efficiency.

| Requirement | Recommend |
|-------------|-----------|
| Fastest, lowest-risk, no app change, deadline (e.g., lease expiry) | **Rehost** to Azure VMs with Azure Migrate |
| Move to PaaS with minor changes | Replatform (SQL → MI, web → App Service, files → Azure Files) |
| Redesign for cloud scale | Refactor/re-architect |
| Replace with SaaS / keep on-prem with Arc / decommission | Repurchase / Retain / Retire |
| Discover, assess readiness, dependencies, cost | **Azure Migrate: Discovery & Assessment** (agentless or agent-based dependency analysis) |
| Migrate on-prem VMs (VMware/Hyper-V/physical) | Azure Migrate: Server Migration / ASR |
| SQL Server → Managed Instance with minutes of downtime | **Managed Instance link** (continuous replication, short cutover) |
| SQL assessment before migration | Data Migration Assistant (DMA); Azure Database Migration Service (DMS) for online DB moves |
| Web apps → App Service with readiness assessment | App Service Migration Assistant / Azure Migrate web app tooling |
| Large dataset, limited bandwidth, deadline | **Azure Data Box** |
| File server + local caching + multi-site sync | Azure File Sync |
| Reuse Windows Server/SQL licences on Azure | **Azure Hybrid Benefit** (also on-prem with SA / Arc for ESU) |

---

## 5. Numbers and defaults worth remembering

| Fact | Value |
|------|-------|
| Passing score (role-based exams) | 700 / 1000 |
| AZ-305 domain weights | 27.5 / 22.5 / 17.5 / 32.5 (midpoints) |
| Platform metrics retention | 93 days |
| Activity log retention (portal) | 90 days |
| Log Analytics interactive retention | 30 days default, up to 730 days |
| Azure SQL DB PITR / LTR | 7–35 days / up to 10 years |
| Blob early-deletion penalties | Cool 30 d, Cold 90 d, Archive 180 d |
| Blob soft delete / versioning | 1–365 days; versioning keeps prior versions automatically |
| Stored access policies per container/queue/table | 5 |
| User delegation SAS max validity | 7 days |
| Subnet reserved IPs | 5 |
| AzureBastionSubnet minimum | /26 |
| Availability set SLA / Zone SLA | 99.95% / 99.99% |
| Functions Consumption timeout | 5 min default, up to 10 min |
| Azure Files geo-redundancy | Standard SMB shares only (GRS/GZRS); **no read access to secondary**; premium/SSD = LRS/ZRS |
| Azure Files share snapshots max | 200 |
| Standard LB / App Gateway / Front Door | L4 / regional L7 / global L7 |
| Key Vault soft delete / Cosmos DB item & partition max | 90 d default (7–90 configurable) / 2 MB item, 20 GB logical partition |

---

## 6. Last-24-hours rapid-fire

1. SQL Agent + cross-DB + CLR → **Managed Instance**. OS/registry/driver access → **SQL on VM**.
2. In-memory OLTP + local SSD + readable secondary → **Business Critical**.
3. Dev/test idle nights → **serverless auto-pause**.
4. Overwritten blob → **versioning**. Deleted container → **soft delete**. WORM archive → **immutability + Archive**.
5. Azure Files + region loss → **GRS (failover required); no RA read**.
6. Global JSON + writes in every region → **Cosmos DB multi-region writes**. Read-your-own-writes → **Session**.
7. SQL regional failover, unchanged connection strings → **auto-failover group with listener**. Zero RPO across regions is not a SQL DB PaaS feature.
8. Compromised subscription Owner must not delete backups → **Resource Guard (MUA) in another tenant**.
9. VMs to another region, RTO minutes, no app change → **ASR**; planned move → **planned failover**; DR test → **test failover**; ordered multi-tier → **recovery plans**.
10. .NET/IIS lift-and-shift → **App Service**; thousands of independent tasks → **Batch low-priority**; microservices scale-to-zero → **Container Apps**; full K8s API → **AKS**; one-off containers → **ACI**.
11. Ordered + DLQ + duplicate detection → **Service Bus sessions**; millions/sec + replay → **Event Hubs**; blob created + multiple subscribers → **Event Grid**; cheapest simple queue → **Queue Storage**.
12. Global HTTP + WAF + private origins → **Front Door Premium**; regional HTTP inside VNet → **Application Gateway WAF v2**; internal SQL listener → **internal Standard LB + floating IP**; global DNS + non-HTTP/on-prem → **Traffic Manager**; SNAT exhaustion → **NAT Gateway**.
13. One subnet, no private IP, no cost → **service endpoint**; no public endpoint + private IP → **private endpoint + Private DNS zone**.
14. Dedicated circuit, SLA, deterministic → **ExpressRoute**; quick/low-cost branch → **Site-to-Site VPN**; browser RDP/SSH no public IPs → **Bastion**.
15. Spoke-to-spoke via hub firewall → **UDR + allow forwarded traffic + IP forwarding**.
16. Partners with own credentials → **B2B**; customers self-signup → **External ID**; legacy LDAP/Kerberos → **Entra Domain Services**; no hash in cloud → **PTA**; lightweight sync → **Cloud Sync**.
17. Shared identity surviving resource re-creation → **user-assigned MI**; no stored CI/CD secrets → **workload identity federation**; single-tenant HSM → **Managed HSM**; read secret values only → **Key Vault Secrets User**.
18. All current/future subscriptions → **Policy at management group**; auto-tag existing → **Modify + remediation**; prevent delete but allow changes → **CanNotDelete**; bundle of access with expiry → **access package**; JIT admin role → **PIM**.
19. 7-year immutable logs never queried → **Storage + immutability**; SIEM only Event Hubs → **diagnostic settings → Event Hubs**; single workspace + per-resource visibility → **resource-context access**; delete alert → **activity log alert**; one place for recipients → **one action group**.
20. Fastest migration path → **rehost with Azure Migrate**; huge data + slow link → **Data Box**; SQL low-downtime to MI → **Managed Instance link**.

> Validated against Microsoft Learn documentation on 2 Jan 2027. Service features, SKUs, and limits change — if the exam wording conflicts with an old memory, trust the current Microsoft Learn page.

# AZ-104 14-Day Study Plan (Azure Administrator Associate — prerequisite for the Architect Expert badge)

**Role:** Azure Administrator Associate · **Exam:** AZ-104: Microsoft Azure Administrator
**Why this plan exists:** The Azure Solutions Architect Expert badge requires **both** Microsoft Certified: Azure Administrator Associate (AZ-104) **and** AZ-305. If you already hold AZ-104, ignore this folder and focus on the [AZ-305 plan](../az-305/AZ-305-14-Day-Study-Plan.md). If you don't, this plan is sequenced **right after** the AZ-305 sitting.
**Plan window (suggested):** Day 1 = Fri 15 Jan 2027 → Day 14 = Thu 28 Jan 2027 · **Exam target:** Fri 29 Jan 2027. (If you'd rather take AZ-104 first, swap the two plans — but don't study both at once.)
**Assumed load:** ~2 h weekday evenings + 4–5 h each weekend day ≈ 34–38 h total. AZ-104 is more hands-on than AZ-305, so the labs matter more here.

> Skills measured as of the **23 Nov 2026** update (verified on Microsoft Learn, 31 Dec 2026). Passing score 700/1000. Re-check the official study guide before booking.

---

## 1. What you are being tested on

| # | Domain | Weight | Midpoint | Days |
|---|--------|--------|----------|------|
| 1 | Manage Azure identities and governance | 20–25% | 22.5% | 1–2 |
| 2 | Implement and manage storage | 15–20% | 17.5% | 3–4 |
| 3 | Deploy and manage Azure compute resources | 20–25% | 22.5% | 5–6 |
| 4 | Implement and manage virtual networking | 15–20% | 17.5% | 7 (+ part of 8) |
| 5 | Monitor and maintain Azure resources | 10–15% | 12.5% | 8–9 |

**Question style:** unlike AZ-305's "recommend the design", AZ-104 asks *how* you implement, configure and troubleshoot in the portal, CLI/PowerShell, ARM/Bicep, plus "which SKU/option meets the requirement". Expect case studies, drag-and-drop, hotspot, and tasks like "which three actions should you perform in sequence". Know the **defaults**, **limits** and **SKU capabilities**.

**Your AWS SAA leverage:** IAM ↔ Entra ID/RBAC, S3 ↔ Blob, EBS ↔ Managed Disks, VPC ↔ VNet, ALB ↔ App Gateway/Load Balancer, CloudFormation ↔ ARM/Bicep. It helps with concepts, less with Azure-specific mechanics.

**What gets AWS-certified people on AZ-104:**
1. **Portal/CLI mechanics:** which blade, which setting is required at creation vs after, which SKU supports the feature.
2. **Exact limits and defaults:** NSG default rules and priority, storage redundancy support by type, SKU capabilities, RBAC scope inheritance, private IP ranges.
3. **ARM/Bicep reading:** templates appear directly; you must interpret, modify, deploy, export/convert.
4. **Ordering and troubleshooting questions:** effective NSG rules, connectivity troubleshooting with Network Watcher, why a peering/route/DNS/VPN isn't working.

### Decision tables (one set per study block)

| Table | Use on |
|-------|--------|
| [01 — Identity & governance](./decision-tables/01-identity-governance.md) | Days 1–2 |
| [02 — Storage](./decision-tables/02-storage.md) | Days 3–4 |
| [03 — Compute & ARM/Bicep](./decision-tables/03-compute.md) | Days 5–6 |
| [04 — Virtual networking](./decision-tables/04-networking.md) | Days 7–8 |
| [05 — Monitoring, backup & recovery](./decision-tables/05-monitor-backup.md) | Days 8–9 |

---

## 2. The 14-day calendar at a glance

| Day | Date | Focus | Domain | Output / checkpoint |
|-----|------|-------|--------|---------------------|
| 1 | Fri 15 Jan | Baseline diagnostic + Entra ID users, groups, licenses, external users, SSPR | D1 | Untimed practice score; users/groups created; 12-Q quiz |
| 2 | Sat 16 Jan | Azure RBAC, subscriptions, management groups, policy, locks, tags, cost tools | D1 | Lab + **D1 checkpoint: 25 Q, target ≥80%** |
| 3 | Sun 17 Jan | Storage accounts, access, redundancy, encryption, AzCopy/Storage Explorer | D2 | Lab + 15-Q quiz |
| 4 | Mon 18 Jan | Blob + Azure Files data management (tiers, lifecycle, snapshots, soft delete) | D2 | Lab + **D2 checkpoint: 20 Q, target ≥80%** |
| 5 | Tue 19 Jan | ARM/Bicep reading, modifying, deploying, exporting | D3 | Lab + template drills |
| 6 | Wed 20 Jan | VMs, disks, availability, VMSS + containers (ACR/ACI/Container Apps) + App Service | D3 | Lab + **D3 checkpoint: 30 Q, target ≥80%** |
| 7 | Thu 21 Jan | VNets, peering, NSGs/ASGs, public IPs, UDR, DNS, Bastion | D4 | Lab + 20-Q quiz |
| 8 | Fri 22 Jan | Service/private endpoints, load balancing, troubleshooting; Azure Monitor metrics/logs, KQL, alerts | D4 + D5 | Lab + 20-Q quiz |
| 9 | Sat 23 Jan | Backup, Backup vault, Recovery Services vault, ASR, backup alerts + Insights/Network Watcher | D5 | Lab + **D5 checkpoint: 25 Q, target ≥80%** |
| 10 | Sun 24 Jan | Hands-on speed day + weak-domain repair | All | Timed portal/CLI drill + 30-Q mixed set |
| 11 | Mon 25 Jan | **Full timed practice exam #1** + deep review | All | ≥75%; error log by domain |
| 12 | Tue 26 Jan | Targeted repair of two weakest domains + Bicep/ARM/CLI drills | All | 20 Q per weak domain; templates recalled |
| 13 | Wed 27 Jan | **Full timed practice exam #2** + review; reproduce tables from memory | All | ≥80–85% |
| 14 | Thu 28 Jan | Light review, logistics, rest | All | Error log + defaults sheet only; **exam Fri 29 Jan** |

**Daily rhythm:** 10 min recall of yesterday's table → 45–60 min Learn module for the objective → 45–60 min hands-on in the portal/CLI → 20 min questions + error log. Weekends: 2 blocks with a break; labs first, theory second.

**Resources on repeat**
- Microsoft Learn study guide for AZ-104 (objective checklist) + free **Practice Assessment** on the exam page.
- Microsoft Learn paths: *AZ-104: Manage identities and governance in Azure*; *Implement and manage storage in Azure*; *Deploy and manage Azure compute resources*; *Implement and manage virtual networking*; *Monitor and maintain Azure resources* (search the path names on Learn).
- **Hands-on is mandatory:** your own subscription, Azure Cloud Shell (Bash/PowerShell) or Azure CLI locally, VS Code with Bicep extension. Official Microsoft Learn **sandboxes** in modules cover many labs without cost. Delete resource groups after each lab.
- `az` CLI / `Az` PowerShell: practice at least the core commands for VMs, storage, NSG, VNet, RBAC, backup.
- One paid practice test (MeasureUp / Official Practice Test) if budget allows; otherwise Microsoft Learn Practice Assessment + your error log.
- Videos for gaps: John Savill's AZ-104 study cram on YouTube; Microsoft Exam Readiness Zone for AZ-104.

---

## 3. Day-by-day plan

### Day 1 — Fri 15 Jan · Baseline + Entra ID identities (~2–2.5 h)
- **Objectives:** Create users and groups · manage user and group properties · manage licenses in Microsoft Entra ID · manage external users · configure self-service password reset (SSPR).
- **Do first:** take the Microsoft Learn AZ-104 practice assessment untimed for a baseline; record % by domain; open the error log in [`../TRACKER.md`](../TRACKER.md).
- **Key decisions to master** → [01 — Identity & governance](./decision-tables/01-identity-governance.md):
  - Entra ID editions (Free, P1, P2) and what needs P1/P2 (Conditional Access, PIM=P2, SSPR for on-prem writeback=P1, Identity Protection=P2).
  - Users (cloud, synced, guest), groups (**Microsoft 365** vs **Security**; **Assigned** vs **Dynamic membership** — dynamic needs P1), group owners, licenses (direct vs group-based licensing; required service plans).
  - External users: B2B invitation vs self-service sign-up; external collaboration settings.
  - SSPR: authentication methods, number of methods required, admin vs user policies, **password writeback** to on-prem AD requires Entra Connect + P1, combined registration.
  - Entra roles vs Azure RBAC (again — a favorite).
- **Lab:** create 2 users + a security group (assigned), add members, assign an owner; create a dynamic group (if P1 trial available) with a rule like `user.department -eq "Sales"`; configure SSPR for a pilot group; invite an external user with a guest email.
- **Checkpoint:** 12 questions on identities; target ≥10.

### Day 2 — Sat 16 Jan · Access control, subscriptions, governance, cost (~4 h)
- **Objectives:** Manage built-in Azure roles · assign roles at different scopes · interpret access assignments · implement and manage Azure Policy · configure resource locks · apply and manage tags · manage resource groups · manage subscriptions · manage costs via alerts, budgets, Azure Advisor recommendations · configure management groups.
- **Key decisions to master** → [01 — Identity & governance](./decision-tables/01-identity-governance.md):
  - **RBAC anatomy:** security principal, role definition, scope; assignments inherited down MG → subscription → RG → resource; built-in roles most tested — Owner, Contributor, Reader, User Access Administrator, Virtual Machine Contributor, Storage Account Contributor, Storage Blob Data Contributor/Reader, Key Vault Contributor, Key Vault Secrets User, Backup Contributor/Operator/Reader, Network Contributor, DNS Zone Contributor, Monitoring Contributor/Reader.
  - **Interpret access assignments:** effective permissions = union of role assignments at all scopes; deny assignments override; RBAC for control plane vs data-plane roles (Storage Blob Data Reader needed to read blobs when using Entra auth); role assignments vs PIM-eligible.
  - Custom roles JSON (`Actions`, `NotActions`, `DataActions`, `AssignableScopes`) — read the JSON and choose what's allowed.
  - **Subscriptions:** billing scopes, cost management, invoice sections, transfer subscription; subscription limits/quotas; management groups (each MG/subscription has one parent; 6 levels of depth default limit? avoid exact numbers unless sure — say "limited depth, 10,000 management groups is the default limit? don't quote unless needed"). Keep: root MG, hierarchy for policy/RBAC.
  - **Azure Policy:** effects deny/audit/append/modify/deployIfNotExists/disabled; initiatives; exemptions; remediation; assignment scope; policy vs RBAC.
  - **Resource locks:** CanNotDelete vs ReadOnly; apply at RG/resource/subscription; inherit down; owners can remove locks; ReadOnly affects control plane (and can break operations).
  - **Tags:** key/value pairs; not inherited by default → policy Modify to inherit from RG/subscription; cost reporting.
  - **Cost:** budgets (cost + usage + forecast; alerts at % thresholds), cost alerts (budget/credit/quota), Azure Advisor cost recommendations (right-size, shut down underutilized, reserved instances), Cost Analysis, exports.
- **Lab:** create a custom role "VM Operator" that can start/restart VMs but not delete; assign at RG scope to a group; inspect effective access (IAM → Check access); create a policy "Allowed locations" and try creating a resource in a blocked region; add a CanNotDelete lock; create a budget with a 50%/90% alert; create a management group (if tenant allows) and assign policy at MG scope.
- **Build:** cheat sheet of top 12 built-in roles + their data-plane equivalents.
- **Checkpoint (D1):** 25 mixed questions on identities, RBAC, policy, locks, cost; target ≥80%.

### Day 3 — Sun 17 Jan · Storage accounts and access (~4 h)
- **Objectives:** Create and configure storage accounts · configure Azure Storage redundancy · configure object replication · configure storage account encryption · configure Azure Storage firewalls and virtual networks · create and use SAS tokens · configure stored access policies · manage access keys · configure identity-based access for Azure Files.
- **Key decisions to master** → [02 — Storage](./decision-tables/02-storage.md):
  - **Account types/SKUs:** Standard general-purpose v2 (Blob, Files, Queues, Tables; all redundancy options), Premium Block Blobs (LRS/ZRS), Premium File Shares (LRS/ZRS), Premium Page Blobs (LRS only), Premium Tables? (skip unless current). "Highest performance for block blobs" → Premium Block Blobs; "NFS file shares" → Premium FileStorage? (NFS on premium file shares).
  - **Redundancy:** LRS, ZRS, GRS, RA-GRS, GZRS, RA-GZRS; supported combinations by type (e.g., Standard GPv2 supports all; Premium block blobs LRS/ZRS; Premium files LRS/ZRS); ZRS needs a region that supports zones; GRS copies to paired region asynchronously; RA-GRS gives read-only secondary endpoint `<account>-secondary.blob.core.windows.net`.
  - **Access:** account keys (full access; rotate in Azure Key Vault; two keys for rotation), **SAS**: service SAS vs account SAS vs **user delegation SAS** (Entra ID–backed, most secure, blob only, max 7 days?), stored access policies (revocable, up to 5 per container? verify) on container/queue/table; **identity-based Azure Files access** (on-prem AD DS / Entra DS / Entra Kerberos — SMB; REST API via Entra ID with AzureFiles identity roles).
  - **Networking:** firewall allow selected networks + service endpoints or private endpoints; "allow trusted Microsoft services"; deny all; SAS from specific IP.
  - **Encryption:** SSE at rest always on (platform-managed keys) vs customer-managed keys in Key Vault (needs a managed identity with key permissions; supports rotation); infrastructure encryption for double encryption; TLS minimum version; secure transfer required; blob/container/public access settings.
  - **AzCopy vs Storage Explorer:** AzCopy is CLI (copy/sync blobs & files; `azcopy login` with Entra ID, or SAS); Storage Explorer is GUI; Azure Storage Explorer vs portal; Storage Mover for managed migrations.
  - **Object replication:** requires versioning + change feed on source and destination (destination may differ region/account); asynchronous; blob only.
- **Lab:** create Standard GPv2 storage account with ZRS (or GRS if ZRS not available in your region); enable soft delete/versioning; upload a blob; generate a container SAS with expiry and a stored access policy; create a user delegation SAS with `az storage blob generate-sas --auth-mode login`; disable anonymous blob access and test; enable firewall "selected networks" and add your IP; try AzCopy copy between containers; create second account and configure object replication (requires versioning + change feed).
- **Checkpoint:** 15 questions on storage accounts/access; target ≥12.

### Day 4 — Mon 18 Jan · Blob & Azure Files data management (~2–2.5 h)
- **Objectives:** Create and configure a file share in Azure Files · create and configure a container · configure storage tiers · configure soft delete for blobs and containers · configure snapshots and soft delete for Azure Files · configure blob lifecycle management · configure blob versioning · manage data by using Azure Storage Explorer and AzCopy.
- **Key decisions to master** → [02 — Storage](./decision-tables/02-storage.md):
  - **Blob:** containers (private default; anonymous levels removed/disabled by account setting), blob types (block, append, page), access tiers Hot/Cool/Cold/Archive (account default + per-blob), smart tiering? (skip), lifecycle management rules (prefix/tags, days after creation/modification/last access, delete), snapshots, versioning, soft delete (blob + container + account), legal hold/immutability, blob index tags.
  - **Azure Files:** tiers (transaction-optimized, hot, cool — Standard v2? plus Premium provisioned), share quota, snapshots (read-only point-in-time; restore), soft delete for shares, Azure Backup integration, SMB vs NFS, identity-based auth, private endpoint, **Azure File Sync** (cloud endpoint + server endpoint, cloud tiering, registered server, sync group).
  - **Queues vs tables:** queue messages (max 64 KB, up to 7 days? max TTL; base64; dequeue count/dequeue visibility timeout), table storage (partition key + row key, entity, 1 MB entity limit), Azurite emulator (local).
  - **Storage tools:** AzCopy syntax (`azcopy copy`, `azcopy sync`), `--recursive`, `--dry-run`, log location, SAS or Entra; Storage Explorer connection to emulator/accounts.
- **Lab:** add a lifecycle rule (move to cool after 30 days, delete after 365); enable blob versioning + soft delete and recover a deleted blob; create a file share (standard), upload files, take a snapshot, enable soft delete, restore/rename; try Azure Backup for file share if time; use AzCopy to sync a local folder to a container; use Azurite emulator for queue/table (documentation walkthrough if time).
- **Checkpoint (D2):** 20 questions on storage; target ≥80%.

### Day 5 — Tue 19 Jan · ARM templates and Bicep (~2–2.5 h)
- **Objectives:** Interpret an Azure Resource Manager template or a Bicep file · modify an existing ARM template · modify an existing Bicep file · deploy resources using an ARM template or Bicep file · export a deployment as an ARM template or convert an ARM template to a Bicep file.
- **Key decisions to master** → [03 — Compute & ARM/Bicep](./decision-tables/03-compute.md):
  - **ARM template sections (JSON, case-insensitive):** `$schema`, `contentVersion`, `parameters`, `variables`, `functions`, `resources`, `outputs`; `apiVersion`, `name`, `type`, `location`, `properties`, `dependsOn`, `sku`, `tags`, `identity`; parameter properties (allowedValues, defaultValue, min/maxLength, securestring vs string vs secureObject); resource symbolic references; `copy` loops; `condition`; linked/deployment templates; scopes (resourceGroup default, subscription, managementGroup, tenant) and `targetScope` in Bicep.
  - **Bicep:** `param`, `var`, `resource`, `module`, `output`, `targetScope`, decorators (`@secure()`, `@allowed`, `@minLength`, `@description`), `existing` keyword, string interpolation, `dependsOn` implicit via references, loops `for`, conditions `if`. `az bicep build`/`decompile`; `bicepconfig.json`; linter.
  - **Deploy/export/convert:** `New-AzResourceGroupDeployment` / `az deployment group create` with `--template-file` / `--parameters`; `what-if`; local validation; `Export-AzResourceGroup` / `az group export` produces an ARM template from existing RG (not all resources support export); portal "Export template"; "Decompile" (ARM → Bicep) via `az bicep decompile` or Bicep Playground; `az deployment group show`.
  - **Deployment modes:** Incremental (default) vs Complete (deletes resources not in template); deployment scopes; `--no-wait`; parameter files.
  - You will be given a template/Bicep snippet and asked what it creates, which parameter type to use, what a missing property does, or what command deploys it. Practice reading them aloud.
- **Lab:** write a Bicep file that creates a storage account + blob container with parameters for name, SKU, location and a `@allowed` region list; deploy it with `az deployment group create`; inspect the deployment; export the RG template from the portal; decompile an ARM template with `az bicep decompile`; run `az deployment group what-if` after changing a tag.
- **Checkpoint:** 10 template-reading questions + explain 3 templates line by line.

### Day 6 — Wed 20 Jan · VMs, VMSS, containers, App Service (~2.5–3 h)
- **Objectives:** Create a VM · configure encryption at host · move a VM to another RG/subscription/region · manage VM sizes · manage VM disks · deploy VMs to availability zones and availability sets · deploy and configure VMSS · create and manage ACR · provision containers with ACI · provision containers with Container Apps · manage sizing/scaling for ACI and Container Apps · provision App Service plan · configure scaling for an App Service plan · create an App Service · configure certificates/TLS · map custom DNS · configure backup for App Service · configure networking settings · configure deployment slots.
- **Key decisions to master** → [03 — Compute & ARM/Bicep](./decision-tables/03-compute.md):
  - **VM creation:** image, size/series (B, D, E; burstable B for dev/test), region + zone/availability set, public IP (Standard SKU static or none → Bastion), NIC NSG, OS disk type, data disks, authentication (SSH key vs password), hybrid benefit, automanage? (skip), boot diagnostics, managed identity.
  - **Disks:** OS disk (Premium SSD default for production), data disks, ephemeral OS disk (for stateless/VMSS), **Ultra Disk / Premium SSD v2** (no hosting caching; zone restrictions), disk caching (None/ReadOnly/ReadWrite), IOPS/throughput tier, **encryption at host** (encrypts temp disk + cache + data in transit to storage; needs explicit enable + supported VM sizes), Azure Disk Encryption (guest OS encryption, BitLocker/DM-Crypt; uses Key Vault), disk snapshots, managed identity + CMK (disk encryption set).
  - **Move:** same subscription/RG move (all dependent resources must move; verify), across subscriptions/RG (change scope of managed identity? move limitations), across regions via **Azure Resource Mover** or backup/restore or AzCopy; `ReadOnly` lock on source not needed? (avoid).
  - **Availability:** availability set = fault domains + update domains (rack/host failures); zone = datacenter failure; VMSS uniform vs flexible; VMSS autoscale rules (metric, schedule, manual instance count); VMSS upgrade policies (manual, automatic, rolling); zones in VMSS; spot VMs (eviction, best for batch/dev).
  - **Containers:** ACR SKUs (Basic, Standard, Premium — private endpoint, geo-replication, content trust), `az acr build`, tasks; ACI (container groups, restart policy, environment variables, public IP/private VNet, emptyDir, no autoscale built-in); Container Apps (environments, revisions, scale rules including HTTP/KEDA, ingress, Dapr, custom domains/certs, min/max replicas); scale for containers (ACI has no autoscale? Container Apps has scale rules).
  - **App Service:** plan tiers (Free/Shared/Basic/Standard/Premium/Isolated); scaling manual vs autoscale (metric/schedule) vs scale-up; slots (Standard+; swap types: warm-up, preview, swap with preview; slot-specific settings like connection strings), custom domains + TLS (CNAME/A verification, apex via A/TXT, App Service Managed Certificate vs uploaded PFX/Key Vault), backup (needs Standard+ plan and storage account; what is backed up: content + config, not linked DBs), networking (inbound: private endpoint, access restrictions; outbound: VNet integration needs Basic+? Standard+ for regional VNet integration; hybrid connections), App Service Environment, deployment methods (zip deploy, GitHub Actions, Azure DevOps, Local Git, containers), Easy Auth, App Service health check.
- **Lab:** create a B-series VM in a zone with SSH, add a data disk, enable backup? (Day 9); create a VMSS with autoscale rule; build a container image with ACR and deploy to Container Apps (`az containerapp up`); create an App Service plan Standard, a web app, a staging slot, swap; map a custom domain (if you have one) or note the DNS records; configure autoscale on the plan; create a private endpoint for the web app (or access restriction).
- **Checkpoint (D3):** 30 questions on compute; target ≥80%.

### Day 7 — Thu 21 Jan · Networking part 1: VNets, security, routing, DNS (~2.5 h)
- **Objectives:** Create and configure VNets and subnets · create and configure VNet peering · configure public IP addresses · configure user-defined routes · troubleshoot network connectivity · create and configure NSGs and ASGs · evaluate effective security rules in NSGs · implement Azure Bastion · configure Azure DNS.
- **Key decisions to master** → [04 — Virtual networking](./decision-tables/04-networking.md):
  - **VNet/subnets:** address space planning; reserved addresses per subnet (first 4 + last: x.x.x.0 network, .1 gateway, .2/.3 DNS, last broadcast → 5 reserved); minimum subnet size; subnet delegation (for App Service/Container Apps/ etc.); service endpoints on subnets.
  - **NSG:** inbound/outbound rules (priority 100–4096, lower number wins, stops at first match; default rules 65000 allow VNet inbound, 65001 allow LB inbound, 65500 deny all inbound; outbound 65000 allow VNet, 65001 allow internet, 65500 deny all); stateful; service tags (Internet, VirtualNetwork, AzureLoadBalancer, Storage, Sql, etc.), source/destination application security groups; NSG can be attached to subnet and NIC; effective rules = both NSGs; **evaluate effective security rules** tool; NSGs do not apply to traffic within the same subnet? (traffic between VMs in same subnet is allowed by default rule VirtualNetwork but NSG rules can still block? remember NSG applies at subnet/NIC; default VirtualNetwork allow applies).
  - **ASG:** group NICs (VMs) by role (e.g., WebServers, AppServers) and use ASG as source/destination in NSG rules.
  - **Public IP:** Standard SKU (static, zone-redundant/regional, secure by default — NSG required to allow inbound), Basic SKU being retired; public IP prefix; SKU match required between LB/public IP; instance-level public IP only Basic.
  - **UDR:** next hop types VirtualNetworkGateway, VirtualNetwork, Internet, VirtualAppliance, None; route priority (longest prefix match, then UDR over BGP over system); `None` drops; service tags.
  - **Peering:** same/global region; non-transitive; `allowVirtualNetworkAccess`, `allowForwardedTraffic`, `allowGatewayTransit`/`useRemoteGateways`; no overlapping address spaces; can't change address space if peered; gateway transit.
  - **DNS:** Azure DNS public zones + record sets (A, AAAA, CNAME, MX, TXT, NS, SOA, SRV, CAA, PTR; alias records for apex), private DNS zones + virtual network links + auto-registration, DNS private resolver, custom DNS servers in VNet; Azure-provided DNS at 168.63.129.16.
  - **Bastion:** Basic/Standard/Premium (Standard adds VNet peering, custom ports, shareable link; Premium adds session recording/private-only); requires `AzureBastionSubnet` (/26 or /27? current minimum /26), no peering to? (supported with Standard); replaces public RDP/SSH.
- **Lab:** build VNet 10.0.0.0/16 with web/app/db/Bastion subnets; peer to a second VNet; NSG rules with ASGs allowing 443 to web tier only; use Network Watcher effective security rules and IP flow verify; create a UDR to send traffic to a virtual appliance; create a private DNS zone with an A record and link to VNet; deploy Bastion and connect to a VM with no public IP.
- **Checkpoint:** 20 questions on VNets/NSG/DNS/peering; target ≥16.

### Day 8 — Fri 22 Jan · Connectivity, load balancing + Azure Monitor (~2.5–3 h)
- **Objectives:** Configure service endpoints for PaaS · configure private endpoints for PaaS · configure an internal or public load balancer · troubleshoot load balancing · configure name resolution · interpret metrics in Azure Monitor · configure log settings in Azure Monitor · query and analyze logs in Azure Monitor · set up alert rules, action groups, alert processing rules · configure and interpret monitoring with Azure Monitor Insights · use Azure Network Watcher and Connection Monitor.
- **Key decisions to master** → [04 — Virtual networking](./decision-tables/04-networking.md) and [05 — Monitoring, backup & recovery](./decision-tables/05-monitor-backup.md):
  - **Service endpoint vs private endpoint** (AZ-305 table [10](../az-305/decision-tables/10-networking.md) §2 applies): service endpoint = subnet-level, service keeps public IP + firewall rules restrict; private endpoint = private IP in VNet, disables public access, needs private DNS zone; configure service endpoint on subnet + allow the VNet/subnet in the PaaS firewall.
  - **Load Balancer:** SKUs Basic (legacy) vs Standard (zone-redundant, secure by default, HA ports, supports HTTPS health probes, outbound rules); public vs internal (frontend private IP); components: frontend IP, backend pool (NICs/IPs/VMSS), health probe, load-balancing rule (protocol/port/backend port, floating IP, session persistence, idle timeout, SNAT), inbound NAT rules, outbound rules; internal LB for app tiers; troubleshooting (backend health probe failure, NSG blocking probe port, guest firewall, wrong backend port, floating IP for SQL AG).
  - **Name resolution:** Azure DNS public/private zones, aliases, private DNS autoregistration; on-prem ↔ Azure forwarding; Private Resolver; Private Link DNS integration (`privatelink.blob.core.windows.net` etc.).
  - **Azure Monitor:** metrics (default 93 days), multi-dimensional, metric explorer; **diagnostic settings** for resource logs (categories) and activity log → Log Analytics/Storage/Event Hubs/partner; Log Analytics workspace, **KQL** (`AzureActivity | where ... | summarize count() by ...`, `Heartbeat`, `InsightsMetrics`, `AzureDiagnostics`, `StorageBlobLogs`), query time range, `take`, `project`, `order by`, `bin()`.
  - **Alerts:** metric alerts (static/dynamic thresholds, dimensions, multiple resources), log search alerts (query + frequency + threshold, state), activity log alerts (service health, resource health, category), smart detection (Application Insights), **action groups** (email, SMS, voice, push, Logic App, webhook, Function, Automation Runbook, Event Hubs, ITSM), **alert processing rules** (suppression/action group override, maintenance windows).
  - **Insights:** VM Insights (performance, map, dependencies), Container Insights, Application Insights, monitoring of storage accounts and networks; **Network Watcher** tools: IP flow verify, next hop, effective security rules, connection troubleshoot, **Connection Monitor** (continuous connectivity tests), packet capture, topology, NSG diagnostic; enable/disable Network Watcher per region.
  - **Advisor / Service Health / Resource Health** (AZ-104 monitoring includes Advisor recommendations in D1).
- **Lab:** create a Standard internal Load Balancer with 2 web VMs + health probe + rule and test; configure a private endpoint for a storage account + private DNS zone and verify from a VM; set a diagnostic setting sending activity log + storage logs to Log Analytics and run 3 KQL queries; create a metric alert (CPU > 70%) with an action group; create an alert processing rule to suppress during a window; use Network Watcher IP flow verify and next hop on a VM; create a Connection Monitor test between two VMs.
- **Checkpoint:** 20 questions on networking endpoints/LB + monitoring; target ≥16.

### Day 9 — Sat 23 Jan · Backup, recovery, and monitoring wrap-up (~4 h)
- **Objectives:** Create a Recovery Services vault · create an Azure Backup vault · create and configure a backup policy · perform backup and restore operations using Azure Backup · configure Azure Site Recovery for Azure resources · perform a failover to a secondary region using Site Recovery · configure and interpret reports and alerts for backups.
- **Key decisions to master** → [05 — Monitoring, backup & recovery](./decision-tables/05-monitor-backup.md):
  - **Recovery Services vault vs Backup vault:** RSV for VMs, SQL in VM, SAP HANA, Azure Files, on-prem (MARS/MABS/DPM); Backup vault for blobs, disks, PostgreSQL/MySQL Flexible Server, AKS. Vault redundancy: LRS/GRS/Geo-redundant with cross-region restore; soft delete (always on; 14 days default?), immutability, multi-user authorization.
  - **Backup policy:** schedule (daily/weekly, time, timezone), instant restore retention (snapshots), retention daily/weekly/monthly/yearly, backup types (full, incremental, log for SQL), LTR.
  - **VM backup:** agentless snapshot, app consistency for SQL via extension; backup of Azure Files (share snapshot-based); restore options (create new VM, restore disks, replace existing, restore files via recovery points), cross-region restore, restore to secondary region.
  - **Backup reports & alerts:** Backup Center, diagnostic settings on vault → Log Analytics/Storage for reports; built-in backup alerts (configure notification email; alerts for failed backup/job); Azure Monitor alerts on backup metrics? (alerts via vault notifications/Backup Center).
  - **ASR:** replication policy (RPO, recovery point retention, app-consistent frequency), Azure-to-Azure replication requires target region/VNet, cache storage account in source, replication → test failover (isolated VNet) → planned failover (zero data loss, shut down source) vs unplanned failover (latest available/recovery point) → commit → re-protect; recovery plans (ordered groups, scripts, manual actions); ASR vs Backup difference.
  - **Update Manager, Advisor, Defender** (light: Azure Update Manager for patching across Azure/Arc; Azure Advisor recommendations; Microsoft Defender for Cloud secure score — optional).
- **Lab:** create a Recovery Services vault, enable a backup policy for a VM, run on-demand backup, restore a file (or create new VM); configure backup notification email; create a Backup vault and configure blob backup (if available in your region); configure ASR replication for a VM to a secondary region (or run test failover walkthrough if quota/cost); view Backup Center job status.
- **Checkpoint (D5):** 25 questions on backup/ASR/monitoring; target ≥80%.

### Day 10 — Sun 24 Jan · Hands-on speed day + weak-domain repair (~4 h)
- **Morning — timed CLI/portal drills (90 min):** do these from scratch with no notes (look up only after 5 min stuck):
  1. Create a resource group + storage account (ZRS, secure transfer, public access disabled) + container + upload a blob via `az storage blob upload`.
  2. Create a VM with no public IP, SSH key, in a zone; attach a data disk; open only 443 via NSG.
  3. Create a VNet + 2 subnets, peer with an existing VNet, create a UDR and a private DNS zone linked to the VNet.
  4. Assign Contributor to a group at RG scope; create a CanNotDelete lock; add a budget alert.
  5. Create a Standard App Service plan + app + staging slot; swap.
  6. Create a Log Analytics workspace + diagnostic setting + metric alert with action group.
- **Afternoon — repair (2 h):** pick your two lowest-scoring domains from the tracker; re-read their Azure Learn modules; redo 20 questions each.
- **Evening — mixed set (30 Q, 40 min):** target ≥80%. Log misses.
- **Exit criteria:** every lab above completed at least once end-to-end; no domain below 70%.

### Day 11 — Mon 25 Jan · Full timed practice exam #1 + deep review (~2.5–3 h)
- Sit a full official-style AZ-104 practice exam in one timed block, closed-book.
- Review every question (right or wrong): what was the key phrase in the stem, what I chose, what was correct, and the rule that separates them. Tag by domain.
- Note whether the miss was: (a) knowledge gap, (b) SKU/limit/default unknown, (c) misread requirement, (d) ordering/portal mechanics.
- **Target:** ≥75%. Under 70% → Day 12 focuses only on the two weakest domains; move practice exam #2 to Day 13 morning and make Day 12 a repair day.

### Day 12 — Tue 26 Jan · Targeted repair + mechanics drills (~2–2.5 h)
- **Block 1 (60–75 min):** two weakest domains — re-read the matching decision table, redo the relevant Learn module labs, do 15–20 questions per weak domain.
- **Block 2 (45 min):** template/CLI drill — write one Bicep file from memory that deploys a storage account + VNet + subnet; read two ARM templates and state what each parameter/type does; list the `az` commands for VM, storage, NSG, RBAC.
- **Block 3 (20 min):** memorize the defaults sheet: NSG defaults + priority, storage redundancy support matrix, Entra edition features, Backup vault vs RSV mapping, LB SKU features.

### Day 13 — Wed 27 Jan · Full timed practice exam #2 + consolidation (~2.5–3 h)
- Practice exam #2 (different set if possible), timed, closed-book. **Target ≥80–85%.** Review misses the same day.
- From blank paper, reproduce: (1) RBAC roles vs Entra roles, (2) storage redundancy matrix, (3) VMSS vs availability sets vs zones, (4) NSG defaults + effective rules, (5) LB vs App Gateway vs Front Door vs Traffic Manager, (6) Backup vault vs RSV and what each protects, (7) ASR failover types, (8) alert types.
- **Stop rule:** no new topics after tonight.

### Day 14 — Thu 28 Jan · Light review, logistics, rest (~1 h)
- Review only your error log and defaults sheet. Skim the study guide objectives and tick any you can explain in one sentence.
- Confirm exam slot, ID, test center/online proctor system test, quiet room, webcam, backup connectivity.
- **Don't** take another practice exam or cram new services. Sleep.
- **Exam day (Fri 29 Jan):** work with the clock; case studies first or last per your practice-exam habit; read the requirement sentence before the options; for "which three actions in sequence" questions, write the dependency order (create before configure) in the scratchpad; when two options both meet the requirement, pick the one that matches the stated constraint (cost/SKU/least privilege/existing platform). Flag and return to long questions.

---

## 4. Checkpoint tracker (quick copy)

The canonical version is in [`../TRACKER.md`](../TRACKER.md).

| Day | Topic | Score | Target |
|-----|-------|-------|--------|
| 1 | Baseline diagnostic | ___% | baseline |
| 1 | Identities | __/12 | 10 |
| 2 | D1 identity + governance | __/25 | 20 |
| 3 | Storage accounts & access | __/15 | 12 |
| 4 | D2 blob + files | __/20 | 16 |
| 5 | ARM/Bicep drills | pass/fail | pass |
| 6 | D3 compute | __/30 | 24 |
| 7 | VNets/NSG/DNS | __/20 | 16 |
| 8 | Connectivity + monitoring | __/20 | 16 |
| 9 | D5 backup/recovery | __/25 | 20 |
| 10 | Mixed set | __/30 | 24 |
| 11 | Practice exam #1 | ___% | 75 |
| 13 | Practice exam #2 | ___% | 80–85 |

## 5. If your time is shorter than planned

- **Only 5–6 days:** Days 1–2 (identity/governance), 3–4 (storage), 6 (compute), 7 (network), 9 (monitor/backup) — labs only for the 6 drills in Day 10; then two practice exams.
- **Only 1 h/day:** do the checkpoints + one lab per domain; skip exhaustive module reading — use the decision tables and only look up items you miss.
- **Never cut:** RBAC/policy, storage redundancy + SAS + lifecycle, App Service slots + VMSS, NSG effective rules + private endpoints + load balancer, and Azure Backup/ASR failover types.

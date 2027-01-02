# AZ-104 Cheat Sheet — Admin Defaults, SKUs, CLI & Troubleshooting

**Exam:** AZ-104 Microsoft Azure Administrator · passing score **700/1000** · skills measured as of **23 Nov 2026**.
**Weights:** Identity & Governance **20–25%** · Storage **15–20%** · Compute **20–25%** · Networking **15–20%** · Monitor & Backup **10–15%**.

---

## 1. Identity & Governance (20–25%)

- **Entra ID roles vs. Azure RBAC:** Entra roles manage directory objects (users, groups, apps); Azure RBAC manages Azure resources (VMs, storage, VNets).
- **Dynamic groups:** Require **Entra ID P1/P2**; membership rule syntax e.g. `(user.department -eq "Sales")`.
- **External users:** B2B guests (`UserType = Guest`); can restrict guest invites in External Collaboration Settings.
- **SSPR:** Self-service password reset; requires authentication methods (e.g., 1 or 2 methods); writeback to on-prem requires Entra Connect + P1/P2.
- **RBAC precedence:** `Deny` assignments (e.g., Deployment Stacks / Blueprints) > `Allow` (`Actions`/`DataActions`). `NotActions` in one role does **not** block `Actions` granted by another role.
- **Locks:** `CanNotDelete` (blocks delete, allows read/update) and `ReadOnly` (blocks write/delete, **can break VM start/stop or storage key listing**). Locks inherit downward; even **Owner** must remove the lock before deleting.
- **Tags:** Not inherited by default. Use Azure Policy `Modify` ("Inherit a tag from the resource group") + **Remediation task** for existing resources.
- **Policy effects:** `Deny` (block create/update), `Audit` (log non-compliance), `Append` (add fields), `Modify` (add/update tags on existing/new), `DeployIfNotExists` (deploy missing child resource + remediation).

## 2. Storage (15–20%)

- **Account types:** Standard GPv2 (Blob, Files, Queue, Table; LRS/ZRS/GRS/RA-GRS/GZRS/RA-GZRS) · Premium Block Blobs (LRS/ZRS) · Premium File Shares (LRS/ZRS) · Premium Page Blobs (LRS).
- **Redundancy failovers:** Geo-replication is async. **Azure Files** standard SMB supports GRS/GZRS (must initiate failover; **no RA read access**).
- **Access & SAS:**
  - **User delegation SAS:** Entra ID-backed, **Blob only**, max **7 days**, most secure SAS.
  - **Service SAS + Stored Access Policy:** Revocable without rotating account keys; max **5** stored access policies per container/queue/table.
  - **Entra RBAC data roles:** `Storage Blob Data Reader/Contributor/Owner` (note: `Contributor` control-plane role does *not* grant blob data access).
- **Blob protection & lifecycle:**
  - **Versioning:** Restores overwritten blobs automatically.
  - **Soft delete:** Blob + container soft delete (1–365 days) restores deleted objects.
  - **Tiers & early deletion:** Hot → Cool (**30 d**) → Cold (**90 d**) → Archive (**180 d**; requires rehydration: Standard up to 15 h, High priority < 1 h for < 20 GB).
- **Azure Files & File Sync:**
  - **Azure File Sync:** Register Windows Server → Storage Sync Service → Sync Group (1 **cloud endpoint** + 1+ **server endpoints**) → enable **Cloud Tiering** (volume free space % + date policy).
  - **AzCopy:** `azcopy copy "<src>" "<dst>" --recursive` (uses SAS or `azcopy login` with Entra ID).
- **Storage Explorer:** GUI tool for managing blobs, files, queues, tables, SAS, and AzCopy transfers.

## 3. Compute & ARM/Bicep (20–25%)

- **VM availability:**
  - **Availability Set:** Fault domains (max 3) + Update domains (max 20); **99.95% SLA**; must be chosen at VM creation.
  - **Availability Zones:** Physically separate datacenters; **99.99% SLA** (2+ VMs across 2+ zones).
  - **VMSS:** Uniform vs Flexible orchestration; autoscale on CPU/schedule/queue metrics.
- **VM disks & encryption:**
  - **Encryption at host:** Encrypts temp disk + OS/data disk caches at host level (requires supported VM size; no guest OS overhead).
  - **Azure Disk Encryption (ADE):** BitLocker/DM-Crypt inside guest OS, keys in Key Vault.
  - **Resizing:** May require VM deallocation if changing VM family; **moving VMs** across RGs/subs via Portal/CLI (`az resource move`); across regions via **Azure Resource Mover**.
- **ARM / Bicep:**
  - `Incremental` mode (default): leaves unlisted resources in RG untouched.
  - `Complete` mode: **deletes** any resource in the RG not in the template!
  - `what-if` (`az deployment group what-if`): previews changes before deploying.
- **Containers:**
  - **ACR:** Basic / Standard / **Premium** (Premium adds **private endpoints**, **geo-replication**, content trust, CMK). `az acr build` builds in Azure without local Docker.
  - **ACI:** Single containers/groups, per-second billing, no orchestrator, restart policies (`Always`, `OnFailure`, `Never`).
  - **Container Apps:** Serverless K8s, scale-to-zero (KEDA), revisions + traffic splitting, Dapr, internal/external ingress.
- **App Service SKUs:**
  - **Free/Shared:** Dev/test only; no custom TLS.
  - **Basic:** Custom domains + TLS, manual scale (up to 3 instances).
  - **Standard+:** **Deployment slots** (staging → swap), **autoscale**, **daily backups**, traffic manager.
  - **VNet Integration** = outbound from App Service into VNet; **Private Endpoint** = inbound into App Service.

## 4. Virtual Networking (15–20%)

- **Subnet math:** Azure reserves **5 IPs** per subnet (first 4 + last 1: `.0`, `.1`, `.2`, `.3`, broadcast). Minimum `/29` (3 usable IPs).
- **Special subnets:**
  - `GatewaySubnet` (recommended `/27` or larger; no NSG unless specific scenarios).
  - `AzureBastionSubnet` (minimum **`/26`**).
  - `AzureFirewallSubnet` (minimum **`/26`**).
- **NSG evaluation:** Stateful. **Inbound:** Subnet NSG evaluated first, then NIC NSG (both must allow). **Outbound:** NIC NSG first, then Subnet NSG (both must allow). Default priority `65000` denies all inbound internet and allows VNet + Load Balancer.
- **ASG (Application Security Group):** Logical grouping of NICs inside a VNet for NSG rules without managing IP lists.
- **UDR & Peering:**
  - Peering is **non-transitive**. For hub-and-spoke gateway transit: Hub peering = *Allow gateway transit*; Spoke peering = *Use remote gateway*.
  - Route selection order: **Longest prefix match** → **UDR** → **BGP** → **System route**.
- **Load Balancing:**
  - **Standard Load Balancer:** L4 (TCP/UDP), zone-redundant, secure by default (needs NSG to allow traffic), requires **Standard Public IP**.
  - **Application Gateway v2:** Regional L7 HTTP(S), URL path/host routing, TLS termination, WAF.
  - **Azure DNS:** Public DNS (delegated domain NS records) vs **Private DNS Zones** (linked to VNets; auto-registration for VMs).

## 5. Monitor & Backup (10–15%)

- **Monitoring tools:**
  - **Azure Monitor Agent (AMA) + Data Collection Rules (DCR):** Replaces retired MMA/OMS agent.
  - **Activity Log:** 90 days retention in portal (control-plane events).
  - **Log Analytics (KQL):** `AzureActivity`, `Heartbeat`, `Perf`, `SecurityEvent`; interactive retention 30–730 days.
  - **Alerts:** Metric alerts (near real-time), Log search alerts (KQL schedule), Activity log alerts (control-plane). **Action groups** define notifications/webhooks; **Alert processing rules** suppress during maintenance.
  - **Network Watcher:** **IP flow verify** (NSG block check), **Next hop** (UDR/routing check), **Connection troubleshoot**, **VNet flow logs** (replaces retiring NSG flow logs).
- **Backup & Recovery:**
  - **Recovery Services vault:** Azure VMs (agentless snapshot, file-level recovery), Azure Files, SQL in VM, MARS/MABS on-prem.
  - **Backup vault:** Blobs (vaulted), Managed Disks (operational), PostgreSQL/MySQL Flexible Server, AKS.
  - **Soft delete on vault:** Enabled by default (14 days retention); protects against accidental/malicious deletion.
  - **Azure Site Recovery (ASR):** VMware/Hyper-V/Azure-to-Azure DR; **Test failover** (isolated VNet), **Planned failover** (0 data loss), **Unplanned failover** (outage).

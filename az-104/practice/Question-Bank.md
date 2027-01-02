# Question Bank — AZ-104 (65 Original Exam-Style Questions)

> **Read this first:** these 65 questions are **original**, written to the published AZ-104 skills outline (23 Nov 2026 update) and validated against Microsoft Learn documentation (Jan 2027). They are **not** leaked live exam items. AZ-104 tests *configuring, implementing, and troubleshooting* Azure resources, SKUs, permissions, and templates.

---

## Domain 1 — Manage Azure identities and governance (Q1–Q14)

### Q1

You have a Microsoft Entra ID tenant with Entra ID P1 licenses. You need to create a security group that automatically includes all users whose `Department` attribute is `Engineering` and whose `AccountEnabled` status is `true`. Which group type and membership rule should you configure?

- A. Microsoft 365 group with Assigned membership
- B. Security group with Dynamic User membership: `(user.department -eq "Engineering") -and (user.accountEnabled -eq true)`
- C. Security group with Dynamic Device membership: `(device.department -eq "Engineering")`
- D. Distribution list with Dynamic User membership

### Q2

A user accidentally deleted a critical security group in Microsoft Entra ID three days ago. You need to restore the group along with its members and licenses. What should you do?

- A. Recreate the group manually and re-add all members
- B. Restore the group from the **Deleted groups** blade in Microsoft Entra ID within 30 days
- C. Restore the group from a Recovery Services vault
- D. Run `az group create` with the same name

### Q3

You want to allow members of a specific `PartnerManagers` security group to invite external B2B guests, while blocking all other non-admin users from inviting guests. Where should you configure this?

- A. Azure RBAC User Access Administrator at the subscription scope
- B. Microsoft Entra ID → External Identities → External collaboration settings (**Member users and users assigned to specific admin roles can invite guest users**)
- C. Conditional Access → Require MFA for all guests
- D. Azure Policy → Deny guest accounts

### Q4

You configure Self-Service Password Reset (SSPR) for all users in Microsoft Entra ID and require **2 authentication methods** to reset a password. Which two methods can you enable? *(Choose two.)*

- A. Mobile app notification (Microsoft Authenticator)
- B. Security questions
- C. Azure Key Vault secret
- D. SSH public key
- E. Virtual machine managed identity

### Q5

A user has **Contributor** on Subscription A and **Reader** on Resource Group `RG1` inside Subscription A. A `CanNotDelete` resource lock is applied to `RG1`. The user tries to delete a storage account in `RG1`. What happens?

- A. The deletion succeeds because Contributor overrides Reader
- B. The deletion fails because of the `CanNotDelete` lock, even though Contributor allows deletion
- C. The deletion fails because Reader at RG1 overrides Contributor at Subscription A
- D. The user is prompted for PIM approval

### Q6

You create a custom Azure RBAC role with `Actions: ["*"]` and `NotActions: ["Microsoft.Authorization/*/Delete"]` and assign it to User1 on `RG1`. User1 is also a member of a group assigned the **Owner** role on `RG1`. Can User1 delete role assignments in `RG1`?

- A. No, because `NotActions` in the custom role explicitly denies the action
- B. Yes, because Azure RBAC is additive and `NotActions` only subtracts from that custom role's `Actions`—it does not override the `Owner` role
- C. No, unless User1 elevates via PIM
- D. Yes, only if `RG1` has a `ReadOnly` lock

### Q7

An administrator applies a **ReadOnly** lock to Resource Group `RG-Prod`, which contains a running Azure Storage account (`stprod01`) and a VM (`vmprod01`). Users report they can no longer list the storage account access keys or start/stop `vmprod01`. Why?

- A. `ReadOnly` locks block all `POST` operations, including listing storage keys and VM power actions
- B. The storage account firewall blocked the users
- C. `ReadOnly` locks disable Entra ID authentication
- D. The subscription spending limit was reached

### Q8

You need to ensure that a newly created resource group `RG-App` inherits the `CostCenter: IT-400` tag from its parent subscription, and that all **existing** resources in `RG-App` automatically receive the tag without manual scripting. What should you do?

- A. Rely on Azure's automatic tag inheritance from subscription to resources
- B. Assign the built-in Azure Policy **Inherit a tag from the subscription** (effect: `Modify`) and run a **remediation task**
- C. Apply a `CanNotDelete` lock with tag metadata
- D. Assign the `Tag Contributor` role to all users

### Q9

You assign an Azure Policy with the **Deny** effect to restrict VM SKUs to `Standard_D2s_v5` in Subscription A. What happens to **existing** VMs in Subscription A that use `Standard_B2s`?

- A. They are automatically resized to `Standard_D2s_v5`
- B. They are immediately deallocated
- C. They continue running and are marked **Non-compliant** in Azure Policy; new `Standard_B2s` deployments are blocked
- D. They are deleted after 24 hours

### Q10

You need to grant a junior admin permission to manage virtual machines (start, stop, resize, delete) in `RG-Web`, **without** allowing them to modify virtual networks or assign RBAC roles. Which built-in role and scope should you assign?

- A. `Contributor` at Subscription scope
- B. `Virtual Machine Contributor` at `RG-Web` scope
- C. `Owner` at `RG-Web` scope
- D. `User Access Administrator` at `RG-Web` scope

### Q11

You want to receive an email alert when actual or forecasted monthly Azure spend in Subscription A reaches **80%** of \$5,000. Which feature should you configure?

- A. Azure Monitor Metric Alert on VM CPU
- B. Cost Management **Budgets** with actual and forecasted alert conditions
- C. Azure Advisor Cost recommendations
- D. Azure Policy `Audit` effect

### Q12

You have 3 subscriptions (`Sub-Dev`, `Sub-Test`, `Sub-Prod`) under Management Group `MG-Apps`. You assign `Reader` to `Group-Auditors` on `MG-Apps`. Later, you move a 4th subscription `Sub-QA` into `MG-Apps`. What access does `Group-Auditors` have on `Sub-QA`?

- A. None until you manually assign `Reader` to `Sub-QA`
- B. `Reader` automatically via management group inheritance
- C. `Contributor` automatically
- D. `Owner` on resource groups only

### Q13

You want to prevent accidental deletion of a critical Management Group's policy assignments and ensure consistent governance across 10 subscriptions. Where should you assign your Azure Policy initiatives?

- A. At each individual resource group
- B. At the Management Group scope
- C. On each VM's guest OS
- D. Using an NSG rule

### Q14 (Choose two)

You need to delegate **read-only** access to billing and cost invoices in Cost Management + Billing for an Azure Enterprise Agreement / MCA subscription, while also allowing the user to view resource tags in the Azure portal. **Which two roles should you assign?** *(Choose two.)*

- A. `Billing Reader` at the subscription scope
- B. `Reader` at the subscription scope
- C. `Contributor` at the subscription scope
- D. `User Access Administrator` at the subscription scope
- E. `Storage Blob Data Reader` at the subscription scope

---

## Domain 2 — Implement and manage storage (Q15–Q26)

### Q15

You need to grant an external partner application read-only access to blobs in a single container (`invoices`) for **3 days**. The token must be backed by Microsoft Entra ID credentials (not the storage account key) for maximum security. Which SAS type should you generate?

- A. Account SAS
- B. Service SAS signed with the storage account key
- C. **User delegation SAS**
- D. Anonymous public container access

### Q16

You generated a Service SAS token for a blob container with a 30-day expiration, and you now need to **revoke** it immediately without rotating the storage account keys (which would break other apps). Which prerequisite must have been configured when creating that Service SAS?

- A. Blob versioning
- B. A **Stored Access Policy** on the container that the SAS references
- C. Soft delete for containers
- D. Immutability policy

### Q17

A developer has the **Contributor** role on Storage Account `stapp01` (`RG-Data`). When they try to upload a blob to container `uploads` using Entra ID authentication in Storage Explorer, they receive `AuthorizationPermissionMismatch (403)`. Why?

- A. `Contributor` is a control-plane role and does **not** grant data-plane blob access; they need **Storage Blob Data Contributor**
- B. The storage account requires Premium tier for Entra ID auth
- C. Blob versioning is disabled
- D. The developer must use `Owner` instead

### Q18

You have a General Purpose v2 storage account configured with **LRS**. Management requires that data survive the failure of an entire **availability zone** within the same region, with **no cross-region replication** (for data residency). Which redundancy option should you configure?

- A. GRS
- B. **ZRS** (Zone-Redundant Storage)
- C. RA-GRS
- D. GZRS

### Q19

You store compliance logs in Blob Storage (Hot tier). After 30 days they are rarely read, and after 180 days they are never read unless audited (a 12-hour retrieval delay is acceptable). You need to automate tier transitions to minimize cost. Which tool should you configure?

- A. Azure File Sync cloud tiering
- B. **Blob Lifecycle Management** rules (move to Cool after 30 days, Archive after 180 days)
- C. Object replication
- D. AzCopy scheduled daily

### Q20

A blob in Archive tier (`report-2023.pdf`, 500 MB) is urgently needed within 30 minutes. Which rehydration priority should you select when changing its tier to Hot or Cool?

- A. Standard priority (takes up to 15 hours)
- B. **High priority** (typically completes in under 1 hour for objects under 20 GB)
- C. Immediate tiering via Soft Delete
- D. Enable RA-GRS

### Q21

A user accidentally **overwrote** `config.json` in a Blob container with an empty file. Soft delete for blobs is enabled, but blob versioning was **disabled**. Can you restore the original contents from soft delete alone?

- A. Yes, soft delete restores overwritten versions automatically
- B. No—soft delete only recovers **deleted** blobs/snapshots; **blob versioning** is required to automatically preserve overwritten content
- C. Yes, by switching to Cool tier
- D. Yes, via a `CanNotDelete` lock

### Q22

You need to copy 500 GB of local files from a Linux server to an Azure Blob container `assets` using the command line, authenticating with Entra ID. Which command should you run?

- A. `azcopy login` followed by `azcopy copy "/data/*" "https://stapp01.blob.core.windows.net/assets" --recursive`
- B. `az vm create --image Ubuntu2204`
- C. `robocopy /MIR` directly to `blob.core.windows.net`
- D. `az network vnet create`

### Q23

You are setting up **Azure File Sync** to centralize on-premises Windows file shares (`D:\Shares`) into an Azure File Share (`corp-files`) while keeping 20% free space on the local volume. After deploying the Storage Sync Service and registering the server, what must you create inside a **Sync Group**?

- A. One **cloud endpoint** (the Azure file share) and one or more **server endpoints** (`D:\Shares`) with **Cloud Tiering** enabled
- B. Two cloud endpoints and a SAS token
- C. A Private Link service and a Blob container
- D. A Recovery Services vault

### Q24

You want to mount an Azure File Share (`teamshare`) over SMB from an on-premises Windows client, but your ISP blocks outbound **TCP port 445**. Which solution allows secure SMB access without opening port 445 over the public internet?

- A. Switch the storage account to Table Storage
- B. Connect via **Point-to-Site (P2S) or Site-to-Site VPN / ExpressRoute** to a Private Endpoint for the Azure File Share
- C. Change the SMB port to 8080 in the Azure portal
- D. Enable anonymous blob access

### Q25 (Yes/No — Does this meet the goal?)

You need to ensure that blobs in container `audit` **cannot be modified or deleted by anyone (including the subscription Owner)** for 5 years.

**Proposed solution:** Enable **Blob Soft Delete** with a 365-day retention period and apply a `CanNotDelete` lock on the storage account.

**Does this solution meet the goal?**
- A. Yes
- B. No

### Q26

You configure **Storage Account Firewall** on `stapp01` to allow access only from `Subnet-App` in `VNet-1` (no private IP is needed, and you want zero extra cost). Which feature must be enabled on `Subnet-App`?

- A. Private Endpoint
- B. **Service Endpoint** for `Microsoft.Storage`
- C. Azure Bastion
- D. NAT Gateway

---

## Domain 3 — Deploy and manage Azure compute resources (Q27–Q40)

### Q27

You have a running VM (`vm-web01`, size `Standard_B2s`) in East US. You need to move `vm-web01` into an **Availability Set** to protect against rack hardware failures. What must you do?

- A. Add `vm-web01` directly to an existing Availability Set in the portal without downtime
- B. Recreate the VM (using its existing OS/data disks) and specify the Availability Set **at creation time**
- C. Enable Azure Bastion on the subnet
- D. Resize the VM to `Standard_D4s_v5`

### Q28

You deploy 4 identical VMs in an Availability Set configured with **2 fault domains** and **5 update domains**. During a planned Azure host maintenance event, how many VMs are rebooted at the same time at most?

- A. All 4 VMs
- B. **1 VM** at a time (each VM is placed in a different update domain: UD 0, 1, 2, 3)
- C. 2 VMs at a time
- D. 0 VMs (maintenance never reboots Availability Set VMs)

### Q29

Security requires that the **temporary disk** and **OS/data disk caches** of a new VM be encrypted at the hypervisor/host level without consuming guest OS CPU or requiring BitLocker inside the VM. Which feature should you enable?

- A. Azure Disk Encryption (ADE)
- B. **Encryption at host**
- C. Storage Service Encryption (SSE) with PMK only (which does not encrypt temp disks/caches)
- D. Trusted Launch without encryption

### Q30

You need to resize a VM from `Standard_D2s_v5` to `Standard_E4s_v5`, and the new size is not available on the current physical host cluster. What happens when you resize it?

- A. It resizes live with zero downtime
- B. The VM must be **deallocated** first (or will be stopped/deallocated during resize) to move to a cluster supporting the new family
- C. You must delete all data disks first
- D. You must recreate the VNet

### Q31

You deploy a **Virtual Machine Scale Set (VMSS)** with autoscale rules: **Scale out +1 instance when average CPU > 75% for 10 minutes**; **Scale in -1 instance when average CPU < 25% for 10 minutes**; Cool down = 5 minutes. Current count = 2, Min = 2, Max = 10. CPU spikes to 85% for 12 minutes. What happens?

- A. VMSS immediately scales to 10 instances
- B. VMSS scales out to **3 instances**, then waits at least **5 minutes (cool down)** before evaluating another scale-out
- C. VMSS scales in to 1 instance
- D. Nothing happens because cool down is 5 minutes

### Q32 (Ordering / Drag-and-drop)

You need to move an existing Azure VM (`vm-app01`) from **East US** to **West US** using **Azure Resource Mover**. Put the high-level steps in the correct order:

1. Prepare and initiate the **Move** in Azure Resource Mover.
2. **Add** `vm-app01` and its dependent resources (NIC, disks, VNet) to a Resource Mover collection.
3. **Commit** the move (or discard) after validating the target VM in West US, then delete the source resources.
4. **Validate** dependencies and resolve any missing target settings.

- A. 2 → 4 → 1 → 3
- B. 1 → 2 → 3 → 4
- C. 4 → 2 → 1 → 3
- D. 2 → 1 → 4 → 3

### Q33

You deploy an ARM/Bicep template to Resource Group `RG-App` (which already contains an existing storage account `stlegacy01` not listed in the template) using **`--mode Complete`**. What happens to `stlegacy01`?

- A. `stlegacy01` is left untouched
- B. `stlegacy01` is **deleted** because `Complete` mode deletes any resource in the RG not defined in the template
- C. `stlegacy01` is moved to another RG
- D. The deployment fails automatically

### Q34

In an ARM template (`azuredeploy.json`), you pass an admin password parameter `adminPassword`. Which parameter type ensures the value is never logged or stored in deployment history?

- A. `string`
- B. **`securestring`**
- C. `object`
- D. `array`

### Q35

Before running a Bicep deployment to production, you want to preview exactly which resources will be created, modified, or deleted without making any changes. Which Azure CLI command should you run?

- A. `az deployment group create --mode Complete`
- B. **`az deployment group what-if`**
- C. `az group export`
- D. `az resource list`

### Q36

You need to build a Docker container image from source code in a Git repo and push it to Azure Container Registry (`myacr`) **without having Docker installed locally**. Which command should you use?

- A. `docker build`
- B. **`az acr build --registry myacr --image myapp:v1 .`**
- C. `az container create`
- D. `az webapp up`

### Q37

You need to run a one-off data-processing container that runs for 15 minutes, exits with status 0, and should **not** restart after completing—billed per second with zero cluster management. Which service and restart policy should you use?

- A. AKS with `Always`
- B. **Azure Container Instances (ACI)** with `--restart-policy Never` (or `OnFailure`)
- C. Azure App Service Free tier
- D. Azure Dedicated Host

### Q38

A team deploys a microservice to **Azure Container Apps** and wants to split live HTTP traffic **90% to Revision v1** and **10% to Revision v2**, plus scale down to **0 replicas** when idle. Which ingress/revision mode must be enabled?

- A. Single revision mode
- B. **Multiple revision mode** with traffic splitting and scale rule `minReplicas: 0`
- C. ACI restart policy `Always`
- D. App Service Basic B1

### Q39

You host a web app on **Azure App Service**. You want to use **Deployment Slots** (`staging` → `production` swap) and **Autoscale** based on CPU. What is the **minimum** App Service Plan tier required?

- A. Free (F1)
- B. Basic (B1)
- C. **Standard (S1)**
- D. Shared (D1)

### Q40

Your App Service web app (`app-web01`) needs to make **outbound** calls to an internal VM API inside `VNet-Prod` (`10.0.2.10`), while still accepting **inbound** traffic from the public internet. Which App Service networking feature should you configure?

- A. Private Endpoint on `app-web01`
- B. **Regional VNet Integration** (delegated subnet in `VNet-Prod`)
- C. Service Endpoint on `app-web01`
- D. Azure Bastion

---

## Domain 4 — Implement and manage virtual networking (Q41–Q52)

### Q41

You create a new subnet in `VNet-1` with address prefix `10.1.0.0/28` (16 total IP addresses). How many **usable** IP addresses are available for Azure VMs in this subnet?

- A. 16
- B. 14
- C. **11** (Azure reserves 5 IP addresses per subnet)
- D. 10

### Q42

A VM (`vm-db01`) is in `Subnet-DB`. `Subnet-DB` has `NSG-Subnet` allowing inbound TCP `1433` from `10.0.1.0/24`. `vm-db01`'s NIC has `NSG-NIC` with only the default rules (no custom allow rule for `1433`). Can a VM in `10.0.1.0/24` reach `vm-db01` on TCP `1433`?

- A. Yes, because `NSG-Subnet` allows it
- B. **Yes**—Wait: default NSG rules include `AllowVnetInBound` (priority 65000), which allows all traffic from `VirtualNetwork` (`10.0.1.0/24` in the same/peered VNet)!
- C. No, because `NSG-NIC` blocks all VNet traffic by default
- D. No, because port 1433 is blocked by Azure platform

### Q43

Continuing Q42: Suppose the traffic comes from the **internet** on TCP `443`. `NSG-Subnet` allows inbound TCP `443` from `Internet`, while `NSG-NIC` has only default rules. Will the internet traffic reach `vm-db01`?

- A. Yes, because `NSG-Subnet` is evaluated first
- B. **No**—for inbound traffic, **both** `NSG-Subnet` and `NSG-NIC` must allow it; `NSG-NIC`'s default `DenyAllInBound` (65500) drops the packet
- C. Yes, because `443` is allowed by default
- D. Yes, if Application Security Groups are disabled

### Q44

You have 20 web VMs and 10 database VMs in the **same** subnet (`10.2.0.0/24`). You want an NSG rule allowing TCP `1433` only from the web VMs to the database VMs, without maintaining static IP lists as VMs scale. What should you use?

- A. Service Tags (`Internet` and `Storage`)
- B. **Application Security Groups (ASGs)**: assign `ASG-Web` to web NICs, `ASG-DB` to DB NICs, and create an NSG rule from `ASG-Web` → `ASG-DB`
- C. User-Defined Routes (UDRs)
- D. Azure Bastion

### Q45

You peer `VNet-Hub` and `VNet-Spoke1`, and you peer `VNet-Hub` and `VNet-Spoke2`. There is **no** peering between `VNet-Spoke1` and `VNet-Spoke2` and no NVA/gateway in `VNet-Hub`. Can VMs in `VNet-Spoke1` communicate directly with VMs in `VNet-Spoke2`?

- A. Yes, VNet peering is automatically transitive
- B. **No**—VNet peering is **non-transitive**; you must either peer `Spoke1` ↔ `Spoke2` directly or route via an NVA/Azure Firewall in the hub with UDRs
- C. Yes, if both use the same DNS server
- D. Yes, if they are in the same resource group

### Q46 (Ordering / Drag-and-drop)

You want `VNet-Spoke1` to use the **VPN Gateway** located in `VNet-Hub` to reach on-premises networks (**Gateway Transit**). Put the configuration steps in order:

1. On the `VNet-Hub` → `VNet-Spoke1` peering, enable **Allow gateway transit**.
2. Deploy the **VPN Gateway** in `VNet-Hub`'s `GatewaySubnet`.
3. On the `VNet-Spoke1` → `VNet-Hub` peering, enable **Use remote gateway**.

- A. 2 → 1 → 3
- B. 3 → 1 → 2
- C. 1 → 3 → 2
- D. 2 → 3 → 1

### Q47

A subnet has two routes matching `10.50.0.0/16`:
- System route (`VNet peering`): `10.50.0.0/16` → Next hop `VNetPeering`
- UDR: `10.50.1.0/24` → Next hop `VirtualAppliance (10.0.0.4)`

Where is traffic destined for `10.50.1.25` routed?

- A. `VNetPeering` because system routes win
- B. **`10.0.0.4` (VirtualAppliance)** because `10.50.1.0/24` is a **longer prefix match** than `10.50.0.0/16` (and UDR overrides system routes)
- C. Dropped (`None`)
- D. `Internet`

### Q48

You deploy **Azure Bastion** in `VNet-1` to provide browser-based RDP/SSH to VMs without public IPs. What is the **exact required subnet name** and **minimum subnet size**?

- A. `BastionSubnet`, `/28`
- B. **`AzureBastionSubnet`**, minimum **`/26`**
- C. `GatewaySubnet`, `/27`
- D. `Default`, `/24`

### Q49

You deploy a **Standard Public Load Balancer** in front of 3 VMs in a backend pool. No NSG is attached to the VMs' subnet or NICs, and the Load Balancer has a load-balancing rule for TCP `80` and a health probe. Why is HTTP traffic failing?

- A. Standard Load Balancer is **secure by default**—you must attach an **NSG** explicitly allowing inbound TCP `80` (and probe traffic) to the backend VMs
- B. Standard Load Balancer only supports UDP
- C. Standard Load Balancer requires Basic Public IP SKU
- D. Health probes must be disabled

### Q50

You need to route incoming HTTPS requests on `https://shop.contoso.com/images/*` to `BackendPool-Images` and `https://shop.contoso.com/api/*` to `BackendPool-API` inside a regional VNet, with TLS termination. Which service should you configure?

- A. Azure Load Balancer (Standard)
- B. **Azure Application Gateway v2** (with URL path-based routing rules)
- C. Azure Traffic Manager
- D. Azure Bastion

### Q51 (Yes/No — Does this meet the goal?)

You have an **Azure Private DNS Zone** (`internal.contoso.com`) linked to `VNet-1` with **auto-registration enabled**. You deploy a new VM (`vm01`) in `VNet-2` (which is **not** linked to the Private DNS Zone, though `VNet-2` is peered to `VNet-1`).

**Goal:** `vm01` automatically registers its DNS A record in `internal.contoso.com`.

**Does this configuration meet the goal?**
- A. Yes
- B. No

### Q52

You configure a **Private Endpoint** for `stapp01.blob.core.windows.net` in `VNet-1`. VMs in `VNet-1` still resolve `stapp01.blob.core.windows.net` to a **public** IP address instead of the Private Endpoint's `10.x` IP. What is most likely missing?

- A. Linking the **`privatelink.blob.core.windows.net` Private DNS Zone** (with the A record) to `VNet-1`
- B. Enabling a Service Endpoint on the subnet
- C. Adding a `CanNotDelete` lock
- D. Upgrading to Azure Bastion Premium

---

## Domain 5 — Monitor and maintain Azure resources (Q53–Q60)

### Q53

You need to collect Windows Event Logs from 50 Azure VMs and send them to a Log Analytics workspace using Microsoft's **current** monitoring agent. What should you deploy and configure?

- A. Log Analytics agent (MMA) + workspace legacy data sources
- B. **Azure Monitor Agent (AMA)** + a **Data Collection Rule (DCR)**
- C. Azure Diagnostics extension (WAD) only
- D. Network Watcher Connection Monitor

### Q54

You want to write a KQL query in Log Analytics to find the **average CPU percentage** (`Processor` / `% Processor Time`) per VM in 5-minute intervals over the last hour. Which table should you query?

- A. `AzureActivity`
- B. **`Perf`**
- C. `Heartbeat`
- D. `SecurityEvent`

### Q55

You have 25 Azure Monitor alert rules that all notify the `OnCall-SRE` email and webhook. The team's email address changes. How should you design alerting so you only update the email address in **one place**?

- A. Edit all 25 alert rules manually
- B. Reference a single shared **Action Group** across all 25 alert rules
- C. Use 25 separate Alert Processing Rules
- D. Export Activity Logs to Storage

### Q56

During a scheduled 2-hour maintenance window every Sunday, you want to **suppress** all fired alert notifications for `RG-Prod` without disabling the alert rules. What should you configure?

- A. Delete the Action Group every Sunday
- B. Configure an **Alert Processing Rule** with a weekly recurrence schedule to suppress notifications
- C. Apply a `ReadOnly` lock to `RG-Prod`
- D. Stop the Azure Monitor Agent

### Q57

A VM (`vm-app01`) cannot reach an external API on TCP `443`. You want to quickly test whether an **NSG rule** on `vm-app01`'s subnet or NIC is blocking the outbound connection. Which Azure Network Watcher tool should you use?

- A. Next hop
- B. **IP flow verify**
- C. VNet flow logs
- D. Traffic Analytics

### Q58

You want to back up an Azure VM (`vm-sql01`) daily at 02:00 UTC with a 30-day retention policy. Which vault type should you create in the same region as `vm-sql01`?

- A. **Recovery Services vault**
- B. Backup vault
- C. Azure Key Vault
- D. Azure Container Registry

### Q59

A user accidentally deleted a single configuration folder (`C:\App\Config`) on `vm-app01` two hours ago. You have daily Azure VM backups in a Recovery Services vault. You need to recover **only that folder** without overwriting the rest of the VM. What should you do?

- A. Restore the entire VM and replace the existing VM
- B. Use **File Recovery** from the VM's recovery point (mount the recovery point drive and copy `C:\App\Config`)
- C. Trigger an Azure Site Recovery unplanned failover
- D. Restore from Blob Soft Delete

### Q60

An administrator attempts to delete a Recovery Services vault (`rsv-prod`) that no longer has active backup jobs, but deletion fails because soft-deleted backup items remain in the vault. What is the **default** soft-delete retention period for Azure Backup?

- A. 7 days
- B. **14 days**
- C. 30 days
- D. 90 days

---

## Case Study 1 — Contoso Manufacturing (Q61–Q65)

**Scenario**
Contoso Manufacturing is migrating an ERP web application and file shares to Azure in **East US**.

**Current Environment & Requirements**
- **Identity:** `Group-NetAdmins` must manage VNets, NSGs, and peering in `RG-Net` **only** (least privilege).
- **Storage:** `stcontoso01` (Standard GPv2) hosts `erp-assets` (blobs) and `cad-files` (Azure Files). On-premises CAD engineers need fast local LAN access to `cad-files` with automatic tiering of cold files to Azure.
- **Compute:** The ERP web app runs on App Service (`app-erp01`). Contoso needs zero-downtime deployments via a `staging` slot swap and must connect **outbound** to a private SQL VM (`10.10.2.5`) inside `VNet-ERP`.
- **Networking:** `VNet-ERP` (`10.10.0.0/16`) contains `Subnet-App` (`10.10.1.0/24`) and `Subnet-DB` (`10.10.2.0/24`). No VMs may have public IP addresses; admins will connect via Azure Bastion.
- **Monitoring:** Contoso must track IP traffic flows across `VNet-ERP` using the current supported flow-logging feature.

### Q61 (Case Study 1)

Which role assignment satisfies the `Group-NetAdmins` requirement with least privilege?

- A. `Contributor` at Subscription scope
- B. **`Network Contributor`** at **`RG-Net`** scope
- C. `Owner` at `RG-Net` scope
- D. `Virtual Machine Contributor` at `RG-Net` scope

### Q62 (Case Study 1)

What should Contoso deploy to give on-premises CAD engineers local LAN-speed access to `cad-files` with cold-file tiering?

- A. **Azure File Sync** (Storage Sync Service + Sync Group with `cad-files` cloud endpoint + on-prem server endpoint + Cloud Tiering)
- B. Blob Lifecycle Management to Archive tier
- C. Azure Data Box
- D. AzCopy running every hour

### Q63 (Case Study 1)

What is the **minimum** App Service Plan tier and networking feature needed for `app-erp01` (`staging` slot swap + outbound call to `10.10.2.5`)?

- A. Basic (B1) + Private Endpoint
- B. **Standard (S1)** + **Regional VNet Integration**
- C. Free (F1) + Service Endpoint
- D. Shared (D1) + Azure Bastion

### Q64 (Case Study 1)

To deploy Azure Bastion in `VNet-ERP` so admins can connect to `10.10.2.5` without public IPs, what subnet must be created?

- A. `GatewaySubnet` (`/28`)
- B. **`AzureBastionSubnet`** (minimum **`/26`**)
- C. `Bastion` (`/27`)
- D. `Subnet-DB` (`/24`)

### Q65 (Case Study 1 — Choose two)

To satisfy the **Monitoring** requirement (current supported IP flow logging across `VNet-ERP` + visualization), **which two components should Contoso enable?** *(Choose two.)*

- A. **VNet flow logs** via Azure Network Watcher (storing logs in an Azure Storage account)
- B. **Traffic Analytics** (sending processed flow data to a Log Analytics workspace)
- C. NSG flow logs (deprecated)
- D. `CanNotDelete` lock on `VNet-ERP`
- E. Application Insights availability test

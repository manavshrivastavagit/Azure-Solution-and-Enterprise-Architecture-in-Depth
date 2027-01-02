# Answer Key & Explanations — AZ-104 65-Question Practice Bank

> Score yourself: **1 point per question** (no negative marking). Target ≥80% overall before exam day.
>
> **Answer key at a glance**
>
> | Q | Ans | Q | Ans | Q | Ans | Q | Ans |
> |---|-----|---|-----|---|-----|---|-----|
> | 1 | B | 18 | B | 35 | B | 52 | A |
> | 2 | B | 19 | B | 36 | B | 53 | B |
> | 3 | B | 20 | B | 37 | B | 54 | B |
> | 4 | A, B | 21 | B | 38 | B | 55 | B |
> | 5 | B | 22 | A | 39 | C | 56 | B |
> | 6 | B | 23 | A | 40 | B | 57 | B |
> | 7 | A | 24 | B | 41 | C | 58 | A |
> | 8 | B | 25 | B (No) | 42 | B | 59 | B |
> | 9 | C | 26 | B | 43 | B | 60 | B |
> | 10 | B | 27 | B | 44 | B | 61 | B |
> | 11 | B | 28 | B | 45 | B | 62 | A |
> | 12 | B | 29 | B | 46 | A | 63 | B |
> | 13 | B | 30 | B | 47 | B | 64 | B |
> | 14 | A, B | 31 | B | 48 | B | 65 | A, B |
> | 15 | C | 32 | A | 49 | A | | |
> | 16 | B | 33 | B | 50 | B | | |
> | 17 | A | 34 | B | 51 | B (No) | | |

---

## Domain 1 — Identities & Governance (Q1–Q14)

### Q1 — Correct answer: B
**Why B:** Dynamic User membership requires Entra ID P1/P2 and evaluates user properties (`user.department -eq "Engineering" -and user.accountEnabled -eq true`).
**Why not others:** A is Assigned; C is Dynamic Device; D is a distribution list.

### Q2 — Correct answer: B
**Why B:** Deleted Microsoft 365 and Security groups in Entra ID are soft-deleted for **30 days** and can be restored with their members and licenses intact from **Deleted groups**.

### Q3 — Correct answer: B
**Why B:** External collaboration settings in Entra ID control who can invite B2B guests (everyone, specific admin roles/Guest Inviter, or nobody).

### Q4 — Correct answers: A, B
**Why A & B:** Microsoft Authenticator push notification and Security questions are valid SSPR authentication methods (alongside email, SMS/voice, etc.). Key Vault, SSH keys, and managed identities are not SSPR user methods.

### Q5 — Correct answer: B
**Why B:** Resource locks (`CanNotDelete`) are evaluated at the resource/RG level and block deletion even for `Contributor` or `Owner` until the lock is removed.

### Q6 — Correct answer: B
**Why B:** Azure RBAC is **additive**. `NotActions` in one role only subtracts from that role's `Actions`; it does not create a deny assignment and does not override permissions granted by another role (`Owner`).

### Q7 — Correct answer: A
**Why A:** `ReadOnly` locks block all `POST`/`PUT`/`DELETE` operations on the control plane—which includes listing storage account keys (`listKeys` is a `POST` call) and starting/stopping VMs.

### Q8 — Correct answer: B
**Why B:** Tags are not inherited automatically. The built-in Azure Policy **Inherit a tag from the subscription** uses the `Modify` effect for new/updated resources, and a **remediation task** applies it to existing resources.

### Q9 — Correct answer: C
**Why C:** Azure Policy `Deny` blocks new non-compliant deployments/updates; existing resources are **never** deleted or resized automatically—they are flagged as **Non-compliant**.

### Q10 — Correct answer: B
**Why B:** `Virtual Machine Contributor` at `RG-Web` scope allows managing VMs without granting network or RBAC management rights.

### Q11 — Correct answer: B
**Why B:** Cost Management **Budgets** evaluate actual and forecasted spend and trigger email/action-group alerts at configured thresholds.

### Q12 — Correct answer: B
**Why B:** RBAC assignments at a Management Group inherit downward automatically to all current and newly added child subscriptions.

### Q13 — Correct answer: B
**Why B:** Assigning Azure Policy initiatives at the Management Group scope ensures all child subscriptions inherit the rules consistently.

### Q14 — Correct answers: A, B
**Why A & B:** `Billing Reader` grants read-only access to invoices and billing data in Cost Management, while `Reader` allows viewing Azure resources and their tags in the portal.

---

## Domain 2 — Storage (Q15–Q26)

### Q15 — Correct answer: C
**Why C:** A **User delegation SAS** is signed with Microsoft Entra ID credentials (not the storage account key), applies to Blob Storage only, and is valid for up to 7 days.

### Q16 — Correct answer: B
**Why B:** Tying a Service SAS to a **Stored Access Policy** (max 5 per container) allows you to modify or delete the policy to revoke the SAS immediately without rotating account keys.

### Q17 — Correct answer: A
**Why A:** Control-plane roles (`Contributor`, `Owner`) do not grant data-plane access to blobs/queues/tables via Entra ID; you must assign a data-plane role such as `Storage Blob Data Contributor`.

### Q18 — Correct answer: B
**Why B:** **ZRS** synchronously replicates data across 3 availability zones in the primary region, keeping data within the single region.

### Q19 — Correct answer: B
**Why B:** **Blob Lifecycle Management** policies automate transitions (e.g., Hot → Cool at 30 days → Archive at 180 days) based on last modified/accessed age.

### Q20 — Correct answer: B
**Why B:** **High priority** rehydration typically completes in under 1 hour for objects under 20 GB (Standard priority can take up to 15 hours).

### Q21 — Correct answer: B
**Why B:** Soft delete recovers deleted blobs/containers, not overwritten content. **Blob versioning** automatically saves prior versions on overwrite.

### Q22 — Correct answer: A
**Why A:** `azcopy login` authenticates with Entra ID and `azcopy copy ... --recursive` uploads the directory tree to Blob Storage.

### Q23 — Correct answer: A
**Why A:** An Azure File Sync **Sync Group** links one **cloud endpoint** (Azure File Share) to one or more **server endpoints** (local folder paths), with **Cloud Tiering** enforcing local free space.

### Q24 — Correct answer: B
**Why B:** SMB requires TCP 445. When ISPs block port 445, tunneling over **P2S/S2S VPN or ExpressRoute** to a **Private Endpoint** bypasses public port 445 restrictions.

### Q25 — Correct answer: B (No)
**Why B (No):** Soft delete (max 365 days) and `CanNotDelete` locks do not provide 5-year WORM immutability—an Owner can remove a lock or disable soft delete. You need a **time-based retention immutability policy** (locked) on the container/version.

### Q26 — Correct answer: B
**Why B:** Enabling a **Service Endpoint** (`Microsoft.Storage`) on `Subnet-App` allows the Storage Account Firewall to restrict access to that subnet at zero extra cost and without a private IP.

---

## Domain 3 — Compute & ARM/Bicep (Q27–Q40)

### Q27 — Correct answer: B
**Why B:** Existing VMs cannot be added directly to an Availability Set; you must recreate the VM (attaching its existing disks) and specify the Availability Set at creation time.

### Q28 — Correct answer: B
**Why B:** With 4 VMs and 5 update domains, each VM is placed in a distinct update domain (UD 0–3), so at most **1 VM** is rebooted at a time during planned maintenance.

### Q29 — Correct answer: B
**Why B:** **Encryption at host** encrypts the temporary disk and OS/data disk caches at the host level without guest OS CPU overhead.

### Q30 — Correct answer: B
**Why B:** Changing to a VM family not supported on the current hardware cluster requires **deallocating** the VM so Azure can place it on a compatible host cluster.

### Q31 — Correct answer: B
**Why B:** Autoscale adds +1 instance (2 → 3) after 10 minutes > 75%, then waits for the 5-minute cool-down period before evaluating further scale-out actions.

### Q32 — Correct answer: A (2 → 4 → 1 → 3)
**Why A:** Add resources to a Resource Mover collection (2) → Validate dependencies (4) → Prepare & initiate Move (1) → Commit move and clean up source (3).

### Q33 — Correct answer: B
**Why B:** `Complete` deployment mode **deletes** any resource in the target resource group that is not explicitly declared in the template.

### Q34 — Correct answer: B
**Why B:** `securestring` parameters are masked and never logged or stored in deployment history.

### Q35 — Correct answer: B
**Why B:** `az deployment group what-if` previews creates, modifies, and deletes without applying changes.

### Q36 — Correct answer: B
**Why B:** `az acr build` uploads the build context and builds/pushes the container image remotely using ACR Tasks—no local Docker daemon required.

### Q37 — Correct answer: B
**Why B:** **ACI** with `--restart-policy Never` (or `OnFailure`) runs a single container to completion and bills per second without cluster management.

### Q38 — Correct answer: B
**Why B:** **Multiple revision mode** in Azure Container Apps enables traffic splitting across revisions (90%/10%) alongside KEDA scale-to-zero (`minReplicas: 0`).

### Q39 — Correct answer: C
**Why C:** Deployment slots and autoscale require **Standard (S1)** tier or higher.

### Q40 — Correct answer: B
**Why B:** **Regional VNet Integration** allows App Service to make **outbound** calls into a VNet (e.g., to `10.10.2.5`) while inbound traffic continues normally.

---

## Domain 4 — Virtual Networking (Q41–Q52)

### Q41 — Correct answer: C
**Why C:** `/28` has 16 total IPs; Azure reserves 5 IPs per subnet (`.0`, `.1`, `.2`, `.3`, broadcast), leaving **11** usable IPs.

### Q42 — Correct answer: B
**Why B:** Default NSG rule `AllowVnetInBound` (priority 65000) allows inbound traffic from `VirtualNetwork` (`10.0.1.0/24`), and `NSG-Subnet` allows `1433`, so both NSGs allow it.

### Q43 — Correct answer: B
**Why B:** For inbound traffic, **both** `NSG-Subnet` and `NSG-NIC` must allow the traffic. `NSG-NIC`'s default `DenyAllInBound` (65500) drops internet traffic on `443`.

### Q44 — Correct answer: B
**Why B:** **Application Security Groups (ASGs)** let you group NICs logically inside a VNet and reference them in NSG rules without static IP lists.

### Q45 — Correct answer: B
**Why B:** VNet peering is **non-transitive**; spokes cannot talk to each other through a hub unless peered directly or routed via an NVA/Azure Firewall with UDRs.

### Q46 — Correct answer: A (2 → 1 → 3)
**Why A:** Deploy the VPN Gateway in `VNet-Hub` (2) → Enable *Allow gateway transit* on Hub-to-Spoke peering (1) → Enable *Use remote gateway* on Spoke-to-Hub peering (3).

### Q47 — Correct answer: B
**Why B:** Azure selects routes by **longest prefix match** first (`/24` beats `/16`), so traffic to `10.50.1.25` goes to the UDR next hop `10.0.0.4`.

### Q48 — Correct answer: B
**Why B:** Azure Bastion requires a subnet named exactly **`AzureBastionSubnet`** with a minimum prefix of **`/26`**.

### Q49 — Correct answer: A
**Why A:** Standard Load Balancer is **secure by default**—backend VMs have no inbound internet/LB access until an **NSG** explicitly allows it.

### Q50 — Correct answer: B
**Why B:** **Application Gateway v2** is a regional L7 load balancer supporting URL path-based routing (`/images/*` vs `/api/*`) and TLS termination inside a VNet.

### Q51 — Correct answer: B (No)
**Why B (No):** Auto-registration only registers VMs in VNets **directly linked** to that Private DNS Zone (peering alone does not trigger auto-registration).

### Q52 — Correct answer: A
**Why A:** Without linking the **`privatelink.blob.core.windows.net` Private DNS Zone** (containing the Private Endpoint's A record) to `VNet-1`, VMs resolve the public DNS record.

---

## Domain 5 — Monitor & Backup (Q53–Q60)

### Q53 — Correct answer: B
**Why B:** **Azure Monitor Agent (AMA)** with **Data Collection Rules (DCR)** is the current supported mechanism (replacing the retired MMA agent).

### Q54 — Correct answer: B
**Why B:** Guest OS performance counters (`Processor`, `Memory`, `LogicalDisk`) are stored in the **`Perf`** table.

### Q55 — Correct answer: B
**Why B:** A single shared **Action Group** referenced by all 25 alert rules lets you update notification targets in one place.

### Q56 — Correct answer: B
**Why B:** **Alert Processing Rules** suppress notifications on a schedule (e.g., Sunday maintenance) without modifying or disabling alert rules.

### Q57 — Correct answer: B
**Why B:** **IP flow verify** in Network Watcher checks whether a packet is allowed or denied by NSG rules and identifies the exact blocking rule.

### Q58 — Correct answer: A
**Why A:** Azure VM backups are stored in a **Recovery Services vault** in the same region as the VM.

### Q59 — Correct answer: B
**Why B:** **File Recovery** mounts the VM's recovery point as a local drive so you can copy only `C:\App\Config` without restoring the whole VM.

### Q60 — Correct answer: B
**Why B:** Azure Backup soft delete retains deleted backup data for **14 days** by default.

---

## Case Study 1 — Contoso Manufacturing (Q61–Q65)

### Q61 — Correct answer: B
**Why B:** `Network Contributor` at `RG-Net` scope grants VNet/NSG/peering management in `RG-Net` only, following least privilege.

### Q62 — Correct answer: A
**Why A:** **Azure File Sync** caches hot files locally on-prem for LAN speed and tiers cold files to the Azure File Share (`cad-files`).

### Q63 — Correct answer: B
**Why B:** Deployment slots require **Standard (S1)** or higher; outbound access to `10.10.2.5` inside `VNet-ERP` requires **Regional VNet Integration**.

### Q64 — Correct answer: B
**Why B:** Azure Bastion requires **`AzureBastionSubnet`** with a minimum size of **`/26`**.

### Q65 — Correct answers: A, B
**Why A & B:** **VNet flow logs** (current replacement for retiring NSG flow logs) capture IP flows in Storage, and **Traffic Analytics** visualizes them in Log Analytics.

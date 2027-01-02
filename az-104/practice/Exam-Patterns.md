# AZ-104 Exam Patterns — How Administrator Questions Are Built

AZ-305 asks *what architecture to recommend*; **AZ-104 asks *which setting, SKU, command, or troubleshooting step to execute***.

> **Check the SKU. Check the scope. Trace the effective rule.**

Use this playbook with [`Question-Bank.md`](./Question-Bank.md).

---

## 1. The 5-step AZ-104 decode routine

1. **Identify the operation** — are you *configuring*, *granting access*, *deploying via template/CLI*, or *troubleshooting*?
2. **Check the SKU/tier** — many distractors suggest a feature (slots, private endpoints, geo-replication, autoscale, availability zones) on a tier that doesn't support it.
3. **Check the scope & inheritance** — Entra ID roles vs Azure RBAC; Management Group → Subscription → RG → Resource; Deny assignment / Policy / Locks.
4. **Trace packet or rule evaluation** — NSG inbound (NIC vs Subnet, both must allow), NSG outbound (Subnet vs NIC, both must allow), UDR (longest prefix match → UDR > BGP > System).
5. **Verify command/template syntax** — parameter types (`securestring`), `az` / PowerShell verb-noun pairs, `dependsOn` / Bicep symbolic references.

---

## 2. The 10 recurring AZ-104 question archetypes

| # | Archetype | What the stem tests | The rule that decides it | Examples |
|---|-----------|---------------------|--------------------------|----------|
| 1 | **RBAC & Entra ID roles** | Who can do what, and where | Entra roles ≠ Azure RBAC; `NotActions` doesn't override another role's `Actions`; Locks block Contributors/Owners from deleting | Q1–Q8 |
| 2 | **Policy & tagging** | Enforce region/SKU or auto-tag | Tags don't inherit by default → Policy `Modify` + remediation; `Deny` blocks creation | Q9–Q14 |
| 3 | **Storage access & SAS** | Account key vs SAS vs Entra RBAC | User delegation SAS = Blob only, Entra-backed, max 7 days; stored access policy = revocable Service SAS (max 5) | Q15–Q20 |
| 4 | **Azure Files & AzCopy** | SMB auth, sync, lifecycle | File Sync = cloud endpoint + server endpoints + cloud tiering; lifecycle moves blobs Cool/Cold/Archive | Q21–Q26 |
| 5 | **VM disks, availability & VMSS** | Resize, encrypt, zone/set placement | Encryption at host ≠ ADE; Availability Set requires recreating VM (or planned); VMSS autoscale | Q27–Q32 |
| 6 | **ARM/Bicep templates** | Parameter types, incremental vs complete | `Complete` mode deletes unlisted resources in the RG; `securestring` for secrets; Key Vault reference | Q33–Q35 |
| 7 | **Containers & App Service** | ACR SKUs, ACI vs Container Apps, App Service slots | ACR Premium = Private Link + geo-rep; App Service slots = Standard+; VNet integration = outbound | Q36–Q40 |
| 8 | **NSG, ASG, UDR & Peering** | Will traffic flow? | Both subnet NSG and NIC NSG must allow; peering is non-transitive (need gateway transit or hub NVA + UDR) | Q41–Q47 |
| 9 | **DNS, LB, App Gateway, Bastion** | Internal vs external, L4 vs L7, Bastion subnet | `AzureBastionSubnet` ≥ `/26`; Standard LB + Standard Public IP; App Gateway = regional L7 | Q48–Q52 |
| 10 | **Monitor, KQL, Backup & ASR** | AMA/DCR, alerts, restore targets | AMA + DCR replaces MMA; VNet flow logs replace NSG flow logs; Backup vault vs Recovery Services vault | Q53–Q60 |

---

## 3. Question types in AZ-104

- **Single-answer & Troubleshooting:** Read effective rules/logs carefully; eliminate options that fail SKU or scope constraints.
- **Choose two / three (Q14, Q65):** Verify whether the options are *independent parts* of one solution.
- **Yes/No — "Does this meet the goal?" (Q25, Q51):** If the proposed SKU, scope, or rule misses even **one** requirement, the answer is **No**.
- **Ordering / Drag-and-drop (Q32, Q46):** Follow dependency order (e.g., VNet/subnet → Bastion/PE → DNS link; or detach/resize/attach).
- **Case Study (Q61–Q65):** Build a quick table of subscription, network, identity, and compute constraints before answering.

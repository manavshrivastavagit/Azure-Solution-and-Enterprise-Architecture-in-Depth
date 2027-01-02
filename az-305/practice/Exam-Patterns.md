# AZ-305 Exam Patterns — What the Exam Really Tests and How to Read It

The exam rarely asks "what does service X do?" It gives you a business scenario, a buried constraint, and four Azure designs that all work in general. The pattern is always the same:

> **Constraints eliminate. Qualifiers rank. Distractors echo your keywords.**

Use this playbook with [`Question-Bank.md`](./Question-Bank.md). Question references (Q#) point to examples in this pack.

---

## 1. The 5-step decode routine (standalone questions)

1. **Read the last sentence first** — what are you recommending? (entry point, data store, tier, identity, backup, network path). This tells you which requirements matter.
2. **Underline hard constraints** — words like *must, cannot, no, only, without, never, regulatory, legacy, existing, unsupported*. Each one eliminates at least one option.
3. **Cross out noise** — company size, deployment tooling, unrelated tags, politics. If it doesn't change the target design, ignore it for this question.
4. **Eliminate** — kill an option only by naming the requirement it breaks (scope, layer, protocol, engine feature, RPO/RTO, cost model, admin effort). If you can't name it, the option stays.
5. **Apply the qualifier to the survivors** — "minimize administrative effort", "minimize cost", "highest availability", "least privilege", "fewest components".

**If two options still survive after ~90 seconds:** pick the one that best matches the qualifier, flag the question, and move on. Flagged questions rarely change your score as much as running out of time does.

---

## 2. Qualifier decoder — the words that pick between two valid designs

| Stem says | Apply to survivors | Typical winner | Typical trap |
|-----------|--------------------|----------------|--------------|
| **Minimize administrative effort / least operational overhead** | Fewest components, most managed | PaaS/serverless: SQL Managed Instance over SQL on VM; App Service over VM; Front Door over TM + App Gateway chain | A "working chain" of 2–3 services that the qualifier ranks second |
| **Minimize cost** | Cheapest tier/licence that still meets requirements | Serverless/auto-pause, DTU, Blob Cool/Cold/Archive, DTU/GP, Azure Hybrid Benefit, Basic tiers | A higher tier that adds capability nobody asked for ("waste is not insurance") |
| **Lowest latency** | Closest placement, fastest tier | Zones/region proximity, Premium/BC tier, local SSD, Front Door anycast, Managed Redis | A design that adds extra hops (hub firewall inspection when not required) |
| **RTO / RPO** | Failover mechanism and replication mode | RPO ~0 in-region → zone redundancy; regional minutes → geo-replication/failover groups/ASR; hours → backup | Backup offered as DR with a minutes-level RTO; async replication offered for RPO 0 |
| **Highest availability / survive a region** | Scope: global > regional > zone | Front Door/Traffic Manager active-active across regions; geo-redundant storage | Zone redundancy offered for region loss |
| **No public internet / never traverse public network / private IP** | Private endpoint + Private DNS | Private Link, private endpoints | Service Endpoint (still has a public endpoint) |
| **No stored secrets / no credentials in code** | Managed identity + RBAC | User-assigned MI (shared, survives resource deletion); workload identity federation for external CI/CD | System-assigned MI when shared/survives deletion was required |
| **Least privilege** | Narrowest role at narrowest scope | Built-in data-plane role at resource/container/vault scope | Contributor/Owner/Administrator roles |
| **Existing on-premises code / no code changes** | Compatibility first, managed second | Managed Instance (SQL Agent, cross-DB, CLR), Azure Files SMB, Entra Domain Services, Azure VMware Solution | Azure SQL Database (missing instance features); "rewrite to PaaS" |
| **Fewest subscriptions / works for future resources** | Inherited, centrally assigned controls | Management group scope for Policy/RBAC | Assigning per subscription and updating later |

**Golden rule:** a qualifier **never revives** an option that failed a hard constraint. Apply constraints first, qualifiers second.

---

## 3. The 14 recurring question archetypes

| # | Archetype | How to recognize it | The rule that decides it | Examples |
|---|-----------|--------------------|--------------------------|----------|
| 1 | **SQL deployment fit** | "SQL Agent", "cross-database", "CLR", "OS access", "minimal code change", "no OS patching" | Instance features + OS patching → Managed Instance; OS/driver/registry access → SQL on VM; cloud-native/single DB → SQL Database | Q29, Q30 |
| 2 | **SQL tier fit** | "in-memory OLTP", "serverless auto-pause", "many tenant DBs", "100 TB + named replicas", "readable secondary" | Business Critical = local SSD + in-memory OLTP + readable secondary; serverless = auto-pause; elastic pool = many spiky DBs; Hyperscale = huge + replicas | Q31–Q34, Q67 |
| 3 | **Data store by shape & reach** | JSON + global writes, fixed key-value, objects, NFS/SMB, archive, lakehouse | Cosmos DB (global multi-model), Table Storage (cheap key-value), Blob (tiered objects), Azure Files (SMB), NetApp (high-perf NFS), Databricks (Spark) | Q39–Q50 |
| 4 | **Protection by threat** | "overwritten", "deleted container", "DBA must not read", "restore 10 minutes ago", "compromised admin" | Versioning = overwrite; soft delete = deletion; Always Encrypted = DBAs blind; PITR = minutes; LTR = years; MUA/Resource Guard = malicious admin | Q35–Q40, Q53 |
| 5 | **Hybrid identity method** | "no hash in cloud", "no inbound ports", "lightweight sync", "legacy LDAP/Kerberos" | PTA (on-prem validation, outbound only), PHS (simplest), Cloud Sync (lightweight), Entra Domain Services (legacy LDAP/Kerberos) | Q2–Q4 |
| 6 | **External identity** | "partners/consultants with own corporate credentials" vs "customers sign up themselves" | B2B guests (workforce tenant) vs External ID (customer external tenant) | Q1, Q7 |
| 7 | **Governance scope** | "all current and future subscriptions", "deny deployments in a region", "auto-tag existing resources" | Policy at management group; Modify + remediation for existing resources | Q19, Q20 |
| 8 | **Logging destination** | "cheap immutable archive", "SIEM only ingests Event Hubs", "single workspace, teams see own resources", "alert on control-plane delete" | Storage + immutability; diagnostic settings → Event Hubs; resource-context RBAC; activity log alert | Q22–Q25 |
| 9 | **Backup vs DR vs HA** | "RTO minutes", "RPO 0 in-region", "region loss", "accidental delete", "tamper-proof" | Backup = restore; ASR = Azure VM regional DR; failover group = SQL regional DR with stable listener; zone redundancy = in-region HA; MUA = tamper protection | Q37, Q51–Q67 |
| 10 | **Compute fit** | "no code change .NET/IIS", "thousands of independent tasks, interruptible", "containers, no cluster ops", "full Kubernetes API" | App Service; Azure Batch low-priority; Container Apps; AKS | Q68–Q76 |
| 11 | **Messaging fit** | "ordered per customer, DLQ, transactions" vs "millions/sec replay" vs "react to blob immediately" vs "cheapest decoupling" | Service Bus (sessions/DLQ); Event Hubs (partitions/consumer groups); Event Grid (push events); Queue Storage (cheap simple) | Q77–Q80 |
| 12 | **Load balancer family** | "global vs regional", "HTTP vs TCP", "URL paths", "WAF", "internal SQL listener", "DNS endpoints incl. on-prem" | Front Door = global L7; Application Gateway = regional L7; Load Balancer = L4; Traffic Manager = global DNS | Q85–Q88 |
| 13 | **Private vs service endpoint** | "no extra cost, one subnet" vs "no public endpoint, private IP, on-prem over ER" | Service endpoint + firewall = cheap subnet restriction; private endpoint + Private DNS zone = true private IP / disabled public access | Q90, Q91 |
| 14 | **Hub-spoke routing & hybrid link** | "spokes must talk through firewall", "dedicated private circuit, SLA, deterministic" | UDR to firewall private IP + allow forwarded traffic + IP forwarding; ExpressRoute vs Site-to-Site VPN; AVNM at scale | Q92–Q94, Q115, Q119 |

---

## 4. How distractors are built (and how to spot them)

| Distractor type | What it looks like | Why it tempts | How to kill it |
|-----------------|--------------------|---------------|----------------|
| **IaaS fallback** | A VM-based option that can do anything if you install/script it | Never fails compatibility | The qualifier: "minimize admin effort" / "no OS patching" / cost at scale |
| **Wrong-scope twin** | Right feature, wrong boundary: zone for region loss, Application Gateway for global HTTP, LRS for region durability | Shares the keyword with the stem | Check the failure scope the stem describes (host / zone / region / global) |
| **Working chain** | 2–3 services chained together; genuinely works | Survives constraint elimination | Qualifier "fewest components / least effort" — a single service or a shorter chain wins |
| **Keyword echo** | Repeats a word from the stem: Event Grid for "events", Azure Backup for "disaster recovery", Service Endpoint for "private" | Feels like evidence | Check the capability, not the label (ordering? replay? private IP? RTO?) |
| **Stricter-than-needed** | Strong consistency, synchronous replication, multi-region active-active when not required | "More available/safer" feels right | Qualifier "minimize cost/latency"; only add capability the stem requires |
| **Weaker-than-needed** | Soft delete offered for malicious insider; daily backup offered for 15-minute RPO; LRS offered for zone failure | Looks cheap/simple | Name the hard requirement it breaks (RPO, adversary, scope) |
| **Other question's answer** (case studies) | A valid service that solves a *different* requirement in the brief | You just read that requirement | Map each question to its target; ignore requirements about other topics |
| **Administrative overreach** | Custom role / Contributor / Owner where a built-in least-privilege role exists | "Flexible" or "easy" | Least privilege: built-in data-plane role at narrow scope |

---

## 5. Case studies — the routine

Case studies in AZ-305 can carry several questions on one long brief (company overview, existing environment, planned changes, business and technical requirements). You typically cannot return to previous case-study sections once you move on.

1. **Spend ~3–4 minutes building a requirements table on the first question.** Number each requirement and tag it: *Data / Identity / Network / Continuity / Governance / Cost*. Include the qualifiers verbatim ("minimize administrative effort").
2. **For each question, read only the rows tagged for its target.** Most rows are noise for any given question.
3. Give each option a **verdict + requirement number**: "A — breaks #4 (no OS patching)"; "C — meets all, but 3 components vs 1".
4. **Choose the answer that breaks nothing and best satisfies the qualifier.** Do not add requirements the brief never stated.
5. **Check the review screen** before leaving a section if the exam allows it; case-study answers are final once submitted.

Practice with **Case Study 1 (Fabrikam Global Retail, Q121–Q125)** in [`Question-Bank.md`](./Question-Bank.md): build the table, then answer Q121–Q125 against it.

---

## 6. Question-type playbook

| Type | How it appears | Strategy |
|------|----------------|----------|
| **Single-answer scenario** | Long stem, four options | Decode routine above; ~60–90 seconds |
| **Choose two / three** | "Which two services should you include?" | Read whether each answer is **part of** a solution or a **complete** solution. Pick exactly the number requested. Often pairs are: compute + identity, backup + DR, network + DNS (see Q105, Q125) |
| **Does this solution meet the goal? (Yes/No)** | A proposed change with a yes/no choice | Judge only the proposed solution against **every** stated requirement. Missing one requirement = No. These may be unreturnable — decide carefully, then commit (see Q114, Q122) |
| **Drag-and-drop / ordering** | "Put the steps in order" | Dependency order: identity/network → data → compute → monitoring/governance; or create → configure → assign → validate (see Q120) |
| **Hotspot / dropdown** | Select correct values in a table or diagram | Eliminate by scope (region/zone/global) and layer (L4/L7/DNS) first |
| **Case study** | Long brief + multiple questions | Requirements table first; case-study answers often cannot be revisited |

---

## 7. Time and endurance plan

| Phase | What to do |
|-------|------------|
| First pass | Answer everything you know within ~60–75 seconds; **flag** anything longer. Get all easy points banked first |
| Case study section | Build the requirements table on the first question; reuse it |
| Second pass | Return to flagged questions with the remaining time; apply the qualifier |
| Final minutes | Make sure no question is unanswered (no negative marking). Change an answer only if you can name the requirement you missed the first time |

**Do not** spend 4 minutes proving why two options are both "technically possible". Re-read the qualifier instead.

---

## 8. The 10 one-sentence rules to memorize

1. **Constraints eliminate; qualifiers rank.**
2. **"Managed/PaaS" wins the effort qualifier — only after it passes every hard requirement.**
3. **Region loss → geo/global services; zone loss → zone-redundant; host loss → availability set/zones.**
4. **No public exposure + private IP + on-prem access → Private Endpoint + Private DNS zone; cheap subnet restriction → Service Endpoint.**
5. **Secrets in code → managed identity; external CI/CD with no secret → workload identity federation; shared identity across resources → user-assigned.**
6. **SQL Agent, cross-DB three-part names, CLR → Managed Instance; OS/registry/third-party driver → SQL on VM.**
7. **Overwritten blob → versioning; deleted blob/container → soft delete; immutable archive → Blob immutability + Archive tier.**
8. **Order/transactions/DLQ/filters → Service Bus; high-volume stream with replay → Event Hubs; reactive "when X happens" → Event Grid; cheap simple queue → Queue Storage.**
9. **Global HTTP(S) → Front Door; regional HTTP(S) in a VNet → Application Gateway; L4 TCP/UDP → Load Balancer; global DNS with non-HTTP/on-prem endpoints → Traffic Manager.**
10. **Backup ≠ DR: RTO/RPO numbers choose between zone redundancy, geo-replication/failover groups, ASR, and Azure Backup.**

---

## 9. Your last-week drill with this pack

| When | What | Target |
|------|------|--------|
| Day 4 / 6 / 7 / 11 evenings | Domain blocks Q1–28, Q29–50, Q51–67, Q68–100 closed-book | ≥ 80% each |
| Day 12 | All 100 questions in 90 minutes; review every answer (even correct ones) | ≥ 75% |
| Day 13 morning | Re-read this file + the Answer Key for every miss; re-answer misses without looking | 100% on misses |
| Day 13 afternoon | Random 40–50 questions from the bank or a fresh official-style set | ≥ 85% |
| Day 14 | Cheat-Sheet only. No new questions | — |

> Sources: cross-checked against Microsoft Learn AZ-305 study guide and multiple public AZ-305 guides/sample sets (see [README.md](./README.md#sources-used-for-patterns-and-validation)). All questions are original.

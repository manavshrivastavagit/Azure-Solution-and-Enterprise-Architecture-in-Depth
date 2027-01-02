# Answer Key & Explanations — AZ-305 125-Question Practice Bank

> Score yourself: **1 point per question** (no negative marking). Target ≥80% overall **and** ≥75% in every domain before exam day. Anything below 70% in a domain = repair that domain tomorrow before taking another full set.
>
> **Answer key at a glance (Q1–Q100 Core Bank)**
>
> | Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|-----|---|-----|---|-----|---|-----|
| 1 | D | 26 | C | 51 | D | 76 | D |
| 2 | D | 27 | B | 52 | A | 77 | D |
| 3 | D | 28 | B | 53 | C | 78 | A |
| 4 | D | 29 | D | 54 | D | 79 | D |
| 5 | D | 30 | C | 55 | A | 80 | A |
| 6 | D | 31 | D | 56 | C | 81 | C |
| 7 | D | 32 | D | 57 | D | 82 | A |
| 8 | C | 33 | D | 58 | A | 83 | B |
| 9 | D | 34 | A | 59 | C | 84 | B |
| 10 | A | 35 | D | 60 | A | 85 | A |
| 11 | C | 36 | D | 61 | A | 86 | A |
| 12 | A | 37 | C | 62 | A | 87 | B |
| 13 | C | 38 | B | 63 | C | 88 | C |
| 14 | B | 39 | C | 64 | B | 89 | C |
| 15 | C | 40 | B | 65 | A | 90 | B |
| 16 | C | 41 | D | 66 | B | 91 | B |
| 17 | B | 42 | B | 67 | A | 92 | A |
| 18 | B | 43 | A | 68 | D | 93 | A |
| 19 | A | 44 | B | 69 | D | 94 | B |
| 20 | B | 45 | C | 70 | A | 95 | A |
| 21 | B | 46 | C | 71 | C | 96 | A |
| 22 | D | 47 | A | 72 | C | 97 | B |
| 23 | A | 48 | B | 73 | A | 98 | B |
| 24 | B | 49 | A | 74 | D | 99 | A |
| 25 | B | 50 | B | 75 | A | 100 | C |

> **Gap-Fill, Multi-Format & Case Study 1 (Q101–Q125)**
>
> | Q | Ans | Q | Ans | Q | Ans | Q | Ans | Q | Ans |
> |---|-----|---|-----|---|-----|---|-----|---|-----|
> | 101 | B | 106 | B | 111 | B | 116 | B | 121 | B |
> | 102 | B | 107 | B | 112 | B | 117 | B | 122 | B (No) |
> | 103 | B | 108 | B | 113 | B | 118 | C | 123 | A |
> | 104 | B | 109 | B | 114 | B (No) | 119 | B | 124 | C |
> | 105 | A, B | 110 | B | 115 | B | 120 | A | 125 | A, B |

---

## Domain 1 — Identity, governance, monitoring

### Q1 — Correct answer: D

**Why D:** B2B collaboration creates guest objects in your tenant while the consultants authenticate with their own corporate Entra credentials. Conditional Access applies to guest users, so MFA is enforced centrally, and no local passwords are created.
**Why not the others:** A creates a separate password for every consultant (violates "existing credentials"). C is for customer-facing apps and would require migrating the apps. B is heavy: an AD FS farm plus federation trust per partner.
**Exam signal:** "partners/external companies already have Entra ID" + "existing credentials" → B2B guests.

### Q2 — Correct answer: D

**Why D:** PTA validates passwords on-premises with lightweight agents that make only outbound connections; no password hash is stored in the cloud and no inbound port is needed.
**Why not the others:** A stores a hash (of a hash) in Entra ID, violating policy. C requires inbound 443 to a farm of AD FS/WAP servers. B is a managed LDAP/Kerberos domain for legacy apps, not a sign-in method for Entra ID.
**Exam signal:** "no password hash in cloud" → PTA; "simplest, least on-prem" → PHS.

### Q3 — Correct answer: D

**Why D:** Microsoft Entra Cloud Sync uses lightweight provisioning agents, needs no SQL Server and no Windows Server running Connect Sync, and is designed for simple single-forest (and some multi-forest) sync scenarios.
**Why not the others:** A requires SQL Server/Connect Sync infrastructure. C is a managed domain service, not synchronization. B publishes on-prem web apps; it does not sync identities.
**Exam signal:** "lightweight, no SQL, no sync server" → Cloud Sync.

### Q4 — Correct answer: D

**Why D:** Microsoft Entra Domain Services provides a managed, domain-joined LDAP/Kerberos/NTLM domain in Azure that syncs one-way from Entra ID, so legacy apps work without on-prem or self-managed domain controllers.
**Why not the others:** A cannot serve LDAP/Kerberos for this app. C is for customers, not legacy domain protocols. B syncs identities but does not provide a Kerberos/LDAP domain.
**Exam signal:** "legacy app needs LDAP/Kerberos/domain join" → Entra Domain Services.

### Q5 — Correct answer: D

**Why D:** A user-assigned managed identity is an independent Azure resource. Assigning the same identity to all four resources means a single RBAC role assignment on Key Vault, and deleting/recreating a consumer resource does not affect the identity.
**Why not the others:** A creates four separate identities and lifecycles; recreating a resource then needs a new role assignment. C and B store/expose credentials and require rotation.
**Exam signal:** "shared across resources" + "survive resource deletion" → user-assigned managed identity.

### Q6 — Correct answer: D

**Why D:** Workload identity federation configures a federated credential on an app registration to trust GitHub's OIDC tokens. GitHub gets short-lived Azure tokens — no secret or certificate is stored in GitHub.
**Why not the others:** A: managed identities cannot be attached directly to GitHub-hosted runners outside Azure. B stores a secret. C still stores and rotates a secret, and multitenancy is irrelevant.
**Exam signal:** "external CI/CD", "no stored secrets" → workload identity federation (OIDC).

### Q7 — Correct answer: D

**Why D:** Microsoft Entra External ID (external tenants) is the customer identity solution: self-service sign-up, local email/password or social identity providers, and branded sign-in experiences. Customers are not guest users in the workforce tenant.
**Why not the others:** A is for invited business guests. C is for legacy domain protocols. B is legacy on-prem federation.
**Exam signal:** "customers sign up themselves with social accounts" → External ID.

### Q8 — Correct answer: C

**Why C:** A multitenant app registration allows users from any Entra tenant to sign in after their admin grants consent. App roles and delegated permissions let the ISV authorize tenant users consistently without per-customer registrations.
**Why not the others:** A works only in the ISV's tenant. B only allows personal Microsoft accounts, not organizational users. D creates unnecessary per-customer administration.
**Exam signal:** "many customer tenants, single registration, consent" → multitenant app registration.

### Q9 — Correct answer: D

**Why D:** Passkeys/FIDO2 security keys are phishing-resistant and passwordless. A Conditional Access authentication strength policy for phishing-resistant MFA enforces them for administrators.
**Why not the others:** A and B are weaker phishable methods. C (security questions) is a knowledge factor and is not phishing-resistant.
**Exam signal:** "phishing-resistant", "passwordless", "hardware key" → FIDO2/passkeys with authentication strength.

### Q10 — Correct answer: A

**Why A:** Microsoft Entra Application Proxy publishes on-premises web apps through an outbound-only connector. With Kerberos constrained delegation (KCD), the connector can perform Windows Integrated Authentication on behalf of the user without modifying the app or opening firewall ports.
**Why not the others:** B exposes a public IP and does not solve WIA without more components. C requires VPN clients and firewall changes. D is for HTTP(S) origins in Azure/other clouds, not on-prem WIA.
**Exam signal:** "on-prem web app + Kerberos + no inbound ports" → Application Proxy + KCD.

### Q11 — Correct answer: C

**Why C:** Virtual Machine Contributor allows managing VMs (create/start/restart/delete) but does not grant Network Contributor, Storage Account Contributor, or role-assignment rights. Scoping it to the resource group limits blast radius.
**Why not the others:** A and B include broader permissions (Contributor can manage networking; Owner can assign roles). D is about access, not VMs, and at subscription scope.
**Exam signal:** "manage VMs only, least privilege" → Virtual Machine Contributor at RG scope.

### Q12 — Correct answer: A

**Why A:** An RBAC assignment at a management group is inherited by all child subscriptions, including subscriptions added later. Reader gives view-only access across resources.
**Why not the others:** B needs manual updates when subscriptions are added. C and D grant write/ownership rights.
**Exam signal:** "all subscriptions under one management group" + "least ongoing admin" → assign at MG scope.

### Q13 — Correct answer: C

**Why C:** Key Vault Secrets User grants read access to secret contents (data plane) only. Combined with Azure RBAC on the vault, it follows least privilege for "read secret values from one vault".
**Why not the others:** A and B manage the vault resource/configuration rather than granting least-privilege data read; D can read and write secrets (more than needed). A Contributor role on the vault is control-plane and does not by itself read secrets under RBAC.
**Exam signal:** "read secrets only" → Key Vault Secrets User at vault scope.

### Q14 — Correct answer: B

**Why B:** PIM eligible assignments provide just-in-time activation for privileged roles with approval, MFA, justification, and a time-bound duration. No one holds standing Owner access.
**Why not the others:** A is standing access; Conditional Access does not make it eligible. C is detective, not preventive. D: a custom role is neither needed nor a substitute for PIM's activation controls.
**Exam signal:** "eligible", "approval", "just-in-time", "expire" → PIM.

### Q15 — Correct answer: C

**Why C:** Entitlement management uses access packages to bundle access to resources (including Azure subscriptions, groups, SharePoint sites, apps) with approval policies and expiration.
**Why not the others:** PIM activates privileged roles rather than resource packages. Access reviews periodically re-certify existing access. Conditional Access enforces sign-in conditions.
**Exam signal:** "request a bundle of access", "manager approval", "expires" → access packages.

### Q16 — Correct answer: C

**Why C:** Azure Managed HSM is a single-tenant, FIPS 140-2 Level 3 validated HSM service; it is the right choice when dedicated hardware and single-tenancy are required.
**Why not the others:** Key Vault Standard/Premium are multi-tenant (Premium adds HSM-protected keys, not single-tenant dedicated hardware). App Configuration stores settings, not HSM keys.
**Exam signal:** "single-tenant HSM", "dedicated hardware", "FIPS 140-2 Level 3" → Managed HSM.

### Q17 — Correct answer: B

**Why B:** A Key Vault reference in App Service/Function configuration resolves the secret at runtime using the app's managed identity. Neither developers nor the deployment template see the secret value.
**Why not the others:** A stores the secret in plain text. C writes the secret into the parameters file. D distributes the secret to local machines.
**Exam signal:** "no secret in code/config", "use managed identity" → Key Vault reference.

### Q18 — Correct answer: B

**Why B:** Storage Blob Data Contributor allows read/write/delete of blob data and is a data-plane role. Scoping it to the single container limits access to that container only; it cannot manage the account.
**Why not the others:** A is control-plane management (and does not grant blob data access). C is read-only and at account scope. D is control-plane read-only.
**Exam signal:** "read/write blobs", "cannot manage the account" → Storage Blob Data Contributor at container scope.

### Q19 — Correct answer: A

**Why A:** Azure Policy assigned at the root management group is inherited by all existing and future subscriptions under it. One initiative (policy set) covers both rules with minimum administration.
**Why not the others:** B requires per-subscription work for every new subscription. C: RBAC cannot deny deployments by region/tag. D is monitoring, not enforcement.
**Exam signal:** "every current and future subscription", "minimize effort" → Policy at management group scope.

### Q20 — Correct answer: B

**Why B:** The Modify effect can add or update tags on resources, and a remediation task applies it retroactively to existing non-compliant resources. Updating the policy/assignment to allow modify with the tag value (for example inheriting from the RG) fixes the 400 accounts without recreation.
**Why not the others:** A relies on people and does not meet "automatically". C is a deletion lock and manual work. D is manual and risky for 400 resources.
**Exam signal:** "existing resources", "add tags automatically" → Modify effect + remediation task.

### Q21 — Correct answer: B

**Why B:** A CanNotDelete lock on the resource group prevents deletion of the RG and its resources while still allowing permitted changes. Locks are inherited by child resources.
**Why not the others:** A blocks all changes. C still lets Contributors delete resources and blocks legitimate changes. D only protects data recovery for specific services; does not prevent resource deletion.
**Exam signal:** "prevent deletion but allow changes" → CanNotDelete lock.

### Q22 — Correct answer: D

**Why D:** Diagnostic settings can route logs to a storage account, and a time-based retention policy (immutability) makes blobs WORM for seven years. Storage is the lowest-cost destination when the data is never queried or analyzed.
**Why not the others:** A and B require expensive ingestion and retention for analytics/SIEM features that are not needed. C adds Event Hubs and a consumer to operate, still requires a final archive.
**Exam signal:** "retain, immutable, never query, lowest cost" → Storage + immutability.

### Q23 — Correct answer: A

**Why A:** Diagnostic settings natively stream platform/resource logs to Event Hubs. That is the direct, near-real-time path to an external SIEM and avoids persisting the logs in Log Analytics.
**Why not the others:** B adds polling latency and violates the two-minute requirement. C and D both store the logs in Log Analytics first (D also adds export latency and cost).
**Exam signal:** "third-party SIEM consumes only Event Hubs" → diagnostic settings → Event Hubs.

### Q24 — Correct answer: B

**Why B:** A single workspace minimizes the number of workspaces. With access control mode set to "resource or workspace permissions", a user with Azure RBAC on a resource can query that resource's data by using resource-context queries, while the central team has workspace-level access.
**Why not the others:** A and C multiply workspaces. D gives every employee Contributor, violating least privilege.
**Exam signal:** "one workspace + teams see only their resources with existing RBAC" → resource-context access.

### Q25 — Correct answer: B

**Why B:** Activity log alerts monitor control-plane events in the activity log, such as delete operations, and can be scoped to a subscription. They work even if the resource had no monitoring agent.
**Why not the others:** A requires the resource to exist and report metrics. C needs guest diagnostics that a deleted resource never sent. D is for app anomalies.
**Exam signal:** "control-plane operation", "resource deleted", "no agents" → activity log alert.

### Q26 — Correct answer: C

**Why C:** A log search alert runs a KQL query on a schedule (for example every five minutes over a five-minute window), aggregates by Computer, and fires when the count exceeds the threshold.
**Why not the others:** A monitors CPU, not events. B is control-plane only. D is Azure service health, not VM event logs.
**Exam signal:** "event ID count in logs" → log search alert with KQL.

### Q27 — Correct answer: B

**Why B:** An action group defines the notification/automation targets. Many alert rules can reference the same action group, so changing the group updates every rule at once.
**Why not the others:** A creates 15 places to edit. C routes logs/metrics but does not notify. D defines data collection, not notifications.
**Exam signal:** "update recipients in one place for many alerts" → one shared action group.

### Q28 — Correct answer: B

**Why B:** An Azure Budget can be scoped to a subscription, evaluated against actual and forecasted spend, and configured with multiple alert conditions (for example 80% actual, 100% forecasted) that notify email contacts or an action group.
**Why not the others:** A gives recommendations, not threshold alerts. C cannot cap spend via tags/policy. D monitors resource transactions, not cost.
**Exam signal:** "budget threshold + forecast", "email finance" → Azure Budget alerts.
---

## Domain 2 — Data storage

### Q29 — Correct answer: D

**Why D:** Azure SQL Managed Instance is platform-patched and supports instance-scoped SQL Server features including cross-database (three-part name) queries and SQL Server Agent. The code moves without a rewrite and nobody patches an OS.
**Why not the others:** A (single DBs/elastic pool) lacks cross-database three-part names and Agent; elastic jobs/queries would be a rewrite. C supports everything but the customer still patches the OS, violating the requirement. B is still Azure SQL Database, so the same gaps apply.
**Exam signal:** "SQL Agent + cross-database queries + no OS patching" → Managed Instance.

### Q30 — Correct answer: C

**Why C:** SQL Server on Azure VMs gives OS-level access (registry, drivers, antivirus), lets you choose the exact SQL Server build/cumulative update, and supports custom agents.
**Why not the others:** A and B are managed PaaS with no OS/registry access and controlled patching. D is a different database engine.
**Exam signal:** "OS access, third-party agent/driver, specific SQL build" → SQL Server on VMs.

### Q31 — Correct answer: D

**Why D:** An elastic pool lets many databases share a pool of compute and storage, which is cost-effective for many small tenant databases with spiky, non-overlapping usage.
**Why not the others:** A pays for each DB separately. C is a single instance with fixed resources and more administration. B returns to self-managed VMs with no PaaS pooling benefit.
**Exam signal:** "many tenant DBs + fluctuating usage + share resources" → elastic pool.

### Q32 — Correct answer: D

**Why D:** Serverless General Purpose supports auto-pause (and auto-resume on connection) plus auto-scaling of vCores, so idle periods incur only storage cost while keeping full SQL compatibility.
**Why not the others:** A and B bill compute continuously while provisioned. C is the premium low-latency tier and also bills while provisioned; failover groups are irrelevant.
**Exam signal:** "dev/test, idle nights/weekends, pause when inactive" → serverless with auto-pause.

### Q33 — Correct answer: D

**Why D:** Business Critical supports in-memory OLTP, uses local SSD, and includes a readable secondary replica at no extra replica management. Reporting can be offloaded to the secondary.
**Why not the others:** A has no local SSD/in-memory OLTP and no built-in readable secondary. C scales down to zero and is unsuitable for low-latency production. B is the smallest DTU tier with none of these features.
**Exam signal:** "in-memory OLTP + local SSD + built-in readable secondary" → Business Critical.

### Q34 — Correct answer: A

**Why A:** Hyperscale supports very large databases (up to 100 TB), rapid scale-out, and multiple named read replicas that can be scaled independently. It is fully managed.
**Why not the others:** B has an upper size well below 80 TB and one built-in secondary. C shares compute across smaller DBs and does not fit a single 80 TB database. D is not designed for 80 TB with named replicas.
**Exam signal:** "up to 100 TB + named read replicas + rapid scale-out" → Hyperscale.

### Q35 — Correct answer: D

**Why D:** Always Encrypted keeps data encrypted on the client side; the database engine only ever sees ciphertext, so DBAs cannot read plaintext even in ad-hoc queries. The column master key is held by the client/application.
**Why not the others:** A encrypts data and backups at rest but DBAs with permissions see plaintext. C masks values for non-privileged users but privileged users see plaintext. B filters rows, not column confidentiality.
**Exam signal:** "DBAs must never see plaintext; keys at client" → Always Encrypted.

### Q36 — Correct answer: D

**Why D:** Dynamic Data Masking masks configured columns for non-privileged users automatically, with no app change. Granting UNMASK (for example through a custom role or db_datareader + UNMASK) lets the finance team see full values.
**Why not the others:** A would require client-side changes and key management; TDE is at rest and doesn't mask query results; RLS filters rows but does not mask column values.
**Exam signal:** "mask columns for some users without app changes" → Dynamic Data Masking.

### Q37 — Correct answer: C

**Why C:** Point-in-time restore creates a new database (or restores over the existing one) from automated backups to any point within the retention period (7–35 days for this tier), here 10:10 the same day.
**Why not the others:** A is for long-term backups beyond the PITR window (up to 10 years). B restores to the paired region, not an arbitrary five minutes ago in place. D is not an Azure SQL Database feature.
**Exam signal:** "accidental delete, restore to a time minutes ago" → PITR.

### Q38 — Correct answer: B

**Why B:** An auto-failover group replicates to a secondary server in another region, provides a read-write listener that stays constant so connection strings don't change, and a read-only listener for reporting. Automatic failover policy handles regional outages.
**Why not the others:** A gives readable secondaries but requires manual failover, and each secondary has its own server endpoint — the app must change its connection string. C is for long-term backup retention. D only protects against a zone failure in the same region, not a loss of East US.
**Exam signal:** "regional failover + unchanged connection strings + read-only listener" → auto-failover group. Note: cross-region replication is asynchronous.

### Q39 — Correct answer: C

**Why C:** The Archive tier is the lowest-cost storage tier for rarely accessed data that can tolerate hours of rehydration. An immutability policy (time-based retention) makes blobs WORM for seven years, and a lifecycle rule can move blobs to Archive automatically.
**Why not the others:** A is the most expensive tier. B is cheaper than Hot but still far more expensive than Archive and lacks immutability. D is single-region and a ReadOnly lock does not make blobs immutable or prevent data-plane deletion.
**Exam signal:** "compliance archive + hours to retrieve + lowest cost" → Archive tier + immutability + lifecycle.

### Q40 — Correct answer: B

**Why B:** Blob versioning automatically preserves the previous version whenever a blob is overwritten or deleted, so any prior version can be restored without manual snapshots.
**Why not the others:** A requires scheduled snapshots (manual copies). C recovers deleted containers/blobs but not an overwritten blob's previous content. D replicates the overwrite to another region too.
**Exam signal:** "overwritten blob, restore previous content automatically" → versioning.

### Q41 — Correct answer: D

**Why D:** Azure NetApp Files is the high-performance enterprise file service for NFS v4.1/SMB workloads such as SAP HANA, with sub-millisecond latency, high throughput, and snapshot support.
**Why not the others:** A is fine for general SMB but not sub-millisecond high-throughput NFS for SAP HANA. B is object storage, not a shared POSIX file system for HANA. C is block storage attached to one VM, not a shared file service.
**Exam signal:** "SAP HANA / HPC + NFS + sub-ms latency" → Azure NetApp Files.

### Q42 — Correct answer: B

**Why B:** Azure File Sync keeps the master copy in an Azure file share (cloud endpoint) and caches files on each branch server (server endpoints) with cloud tiering so only hot files stay local. Sync groups keep all branches consistent.
**Why not the others:** A depends entirely on WAN SMB performance and keeps all 20 TB across the link. C is not a supported drive-mapping or sync solution. D is an Azure-only SMB/NFS service without on-premises caching or multi-site sync.
**Exam signal:** "local file server performance + central Azure copy + tiering + multi-site sync" → Azure File Sync.

### Q43 — Correct answer: A

**Why A:** Standard (HDD) Azure Files supports SMB with AD DS identity-based authentication, so users keep signing in with their domain credentials. It is a pay-as-you-go storage account with no file server VMs.
**Why not the others:** B is object storage, not an SMB file share. C uses NFS, not SMB/AD DS auth, and premium shares are provisioned rather than consumption-based. D is a NoSQL key-value store.
**Exam signal:** "SMB + on-prem AD DS credentials + no file server VMs" → Azure Files with AD DS auth.

### Q44 — Correct answer: B

**Why B:** Azure Table Storage is a very low-cost, massively scalable key-value NoSQL store accessed via partition key and row key, suitable for simple fixed-schema records under 1 MB.
**Why not the others:** A is more capable and more expensive; multi-region writes are unnecessary here. C is a relational database with a much higher cost. D stores messages, not structured key-value records.
**Exam signal:** "simple key-value, fixed schema, pennies per GB, huge scale" → Table Storage.

### Q45 — Correct answer: C

**Why C:** Cosmos DB for NoSQL is a globally distributed, schema-flexible document database. Enabling multi-region writes allows every region to accept writes with low latency, using a conflict-resolution policy.
**Why not the others:** A and B are relational and single-write-region by default. D is object storage without low-latency document writes or multi-region write semantics.
**Exam signal:** "global + flexible JSON + multi-region writes + single-digit ms" → Cosmos DB.

### Q46 — Correct answer: C

**Why C:** Session consistency guarantees read-your-own-writes within a session (and monotonic reads), is the default and most widely used level, and works with single-write or multi-region write accounts across regions with low latency.
**Why not the others:** A is the strictest level with the highest latency and global linearizability — more than "read your own writes" requires. B is also stricter than needed and has higher latency. D does not guarantee read-your-writes.
**Exam signal:** "read your own writes within a session + default/most used" → Session.

### Q47 — Correct answer: A

**Why A:** Azure Data Factory is the code-free cloud ETL/ELT service with 100+ connectors (SQL Server, Oracle, SAP, Salesforce, files), scheduled triggers, mapping data flows, and an SSIS integration runtime for SSIS packages.
**Why not the others:** B is a database. C is real-time stream processing. D syncs file servers with Azure Files.
**Exam signal:** "100+ sources, SSIS, code-free, scheduled" → Data Factory.

### Q48 — Correct answer: B

**Why B:** Azure Stream Analytics consumes from Event Hubs (or IoT Hub) and runs SQL-like queries with windowing (tumbling/sliding/session) over streaming data, raising outputs to Power BI, alerts, Storage, and more in near real time.
**Why not the others:** A is batch/pipeline orchestration, not sub-second stream processing. C queries data at rest. D with nightly jobs is batch.
**Exam signal:** "streaming + SQL-like windows + near real time" → Stream Analytics.

### Q49 — Correct answer: A

**Why A:** Azure Synapse Analytics dedicated SQL pools are provisioned MPP data warehouses using T-SQL, isolated from operational databases and managed by the platform.
**Why not the others:** B queries files in the lake on demand (serverless, pay per query) — not a provisioned MPP warehouse with dedicated compute. C is a NoSQL database. D is an OLTP database, not an MPP warehouse.
**Exam signal:** "provisioned MPP data warehouse + T-SQL" → Synapse dedicated SQL pool.

### Q50 — Correct answer: B

**Why B:** Azure Databricks is a managed Spark platform with notebooks, Delta Lake, MLflow/ML capabilities, and support for Python/Scala/SQL/R, designed for collaborative lakehouse workloads.
**Why not the others:** A is pipeline/data movement with limited Spark. C is a T-SQL warehouse, not a Spark/ML notebook platform. D is stream processing.
**Exam signal:** "Spark + Delta Lake + notebooks + ML" → Azure Databricks.
---

## Domain 3 — Business continuity

### Q51 — Correct answer: D

**Why D:** Azure VM backup supports file/folder-level recovery from a recovery point. You mount the recovery point and copy only the deleted folder back, leaving the rest of the VM untouched.
**Why not the others:** A restores a whole new VM (slower, more resources) and requires manual copying. C is for regional failover, not item recovery. B overwrites the whole VM and would lose newer changes.
**Exam signal:** "restore a single file/folder from a VM backup" → file recovery from the Recovery Services vault.

### Q52 — Correct answer: A

**Why A:** Container soft delete protects deleted containers and their blobs for a configurable retention period (up to 365 days). Blob soft delete does the same for individual blobs. No extra infrastructure is needed.
**Why not the others:** B involves scheduled copies. C replicates the deletion. D prevents deliberate deletion but does not protect against a delete that is allowed.
**Exam signal:** "deleted container, recover for N days" → container soft delete.

### Q53 — Correct answer: C

**Why C:** Multi-user authorization (MUA) for Azure Backup uses a Resource Guard as an additional authorization resource. When the Resource Guard is in a partner tenant/subscription, destructive operations such as disabling soft delete, changing policies, or deleting backups require approval from that tenant, even if the subscription Owner is compromised.
**Why not the others:** A approval happens inside the same tenant and can be bypassed by a compromised admin. B protects against accidental deletion, not a malicious privileged admin. D is not a security boundary against Owner.
**Exam signal:** "compromised admin must not be able to delete backups; separate security team/tenant" → MUA + Resource Guard.

### Q54 — Correct answer: D

**Why D:** Azure Site Recovery replicates on-premises VMware/Hyper-V/physical servers to Azure and uses recovery plans to group machines, define start order, and run scripts. Test failover validates DR without affecting production.
**Why not the others:** A backs up to Azure but does not orchestrate regional failover of VMware VMs with ordered startup. C is a one-time migration, not ongoing DR. B is storage replication, not app-consistent VM DR.
**Exam signal:** "on-prem VMware DR to Azure + ordered startup + scripts + test failover" → ASR + recovery plans.

### Q55 — Correct answer: A

**Why A:** Azure Site Recovery Azure-to-Azure replicates VMs asynchronously to a secondary region (RPO typically seconds–minutes), requires no guest OS agents, and recovery plans orchestrate failover within the RTO.
**Why not the others:** B daily backups give an RPO far worse than 15 minutes and slower RTO. C protects only against a zone failure within East US. D is file synchronization, not VM DR.
**Exam signal:** "Azure VMs → another region, no agents, RPO/RTO minutes" → ASR Azure-to-Azure.

### Q56 — Correct answer: C

**Why C:** A planned failover shuts down the source VMs cleanly, replicates final changes, and fails over with zero data loss — designed for planned maintenance or migration.
**Why not the others:** A does not fail over production. B is for unexpected outages and may lose data. D breaks replication and results in downtime/data loss.
**Exam signal:** "planned move, zero data loss, shortest downtime" → planned failover.

### Q57 — Correct answer: D

**Why D:** Test failover brings up test VMs in an isolated network so production remains unaffected and replication continues. You then validate, optionally run test scripts, and clean up the test failover.
**Why not the others:** A disrupts production and causes an outage. C is a real failover. B tests backups, not the ASR recovery plan.
**Exam signal:** "validate DR without impacting production" → test failover into an isolated VNet.

### Q58 — Correct answer: A

**Why A:** Auto-failover groups provide automatic/manual regional failover and a stable read-write listener endpoint, so application connection strings never change. Supported for Azure SQL Database and Managed Instance.
**Why not the others:** B and C are backup features and do not provide automatic regional failover. D requires manual failover and manual connection string changes — and is what the listener in A solves.
**Exam signal:** "automatic regional failover + unchanged connection string" → auto-failover group with listener.

### Q59 — Correct answer: C

**Why C:** Distributing VMs across availability zones protects against a datacenter failure. A zone-redundant Standard Load Balancer (or a zone-spanning VMSS) keeps serving from the surviving zones.
**Why not the others:** A protects against host/rack failure, not datacenter failure. B leaves a single-zone failure domain. D gives regional DR, not continuous in-region availability, and does not meet "continue serving with minimal disruption".
**Exam signal:** "survive datacenter failure in-region" → availability zones + zone-redundant LB.

### Q60 — Correct answer: A

**Why A:** Availability sets spread VMs across fault domains (separate physical racks/hosts) and update domains (separate maintenance batches), which is the right option when zones are not available.
**Why not the others:** B isn't offered. C does not control placement. D places VMs on dedicated hosts, which doesn't by itself guarantee separate fault/update domains.
**Exam signal:** "no zones available, separate racks, staggered maintenance" → availability set.

### Q61 — Correct answer: A

**Why A:** A Virtual Machine Scale Set spreads instances across zones and uses autoscale rules (CPU or metrics) to add/remove instances automatically. It fits stateless containerized workloads.
**Why not the others:** B is manual and a single point of failure. C requires custom scripts and offers no zone resiliency. D has no autoscaling and fixed container counts.
**Exam signal:** "identical stateless VMs, autoscale 2→200, zone failure" → VMSS across zones.

### Q62 — Correct answer: A

**Why A:** Azure Database for PostgreSQL Flexible Server zone-redundant HA provisions a standby in a different availability zone with automatic failover. The application uses the same connection endpoint.
**Why not the others:** B's same-zone HA does not survive a zone failure. C and D are backup/DR features, not automatic in-region HA.
**Exam signal:** "zone failure + automatic failover + PostgreSQL Flexible Server" → zone-redundant HA.

### Q63 — Correct answer: C

**Why C:** Standard SMB Azure file shares support geo-redundant storage (GRS), which asynchronously replicates data to the paired region. During a regional outage, you initiate a storage account failover and the secondary becomes the new primary.
**Why not the others:** A and B keep data in one region. D: Azure Files does not support read access to the secondary region (RA-GRS/RA-GZRS read access is not supported); such an account is treated as GRS — and the requirement is failover, not read from secondary.
**Exam signal:** "Azure Files + regional replication + planned failover" → GRS (or GZRS if zone redundancy is also wanted). RA-GRS read access is a classic trap for Azure Files.

### Q64 — Correct answer: B

**Why B:** Cosmos DB multi-region writes let every region accept writes. If a region fails, the remaining regions continue to accept reads and writes. A conflict-resolution policy (for example last-writer-wins or custom) resolves write conflicts.
**Why not the others:** A requires failover of the write region and does not accept writes in every region. C is backup, not availability. D with strong consistency is single-write-region only.
**Exam signal:** "writes accepted in every region, no manual failover" → multi-region writes.

### Q65 — Correct answer: A

**Why A:** Azure Backup for blobs uses a Backup vault and backup policy to create vaulted backups stored in the vault, independent of the source account, retained as defined and restorable to the source or a new account.
**Why not the others:** B protects against deletion/overwrite but is not a separate vaulted backup with policy-based retention. C copies data but deletions may propagate and it is not a backup with retention policies. D prevents account deletion only.
**Exam signal:** "vaulted backup of blobs, kept 90 days, restore to new account" → Backup vault + blob backup policy.

### Q66 — Correct answer: B

**Why B:** Azure File Sync keeps the authoritative share in Azure while caching files on the on-prem server. Cloud tiering keeps only recently used files local, and if the office goes offline, users can access the same files from Azure Files.
**Why not the others:** A would replace the local server and depends on internet for all access. C is backup, not continuous access to the live share from Azure during an outage. D is a copy command with no sync, tiering, or local caching behavior.
**Exam signal:** "local LAN speed + cloud access during site outage + reduce local footprint" → Azure File Sync + cloud tiering.

### Q67 — Correct answer: A

**Why A:** Zone redundancy configures a standby replica in a different availability zone with synchronous replication and automatic recovery, giving no data loss for a zone failure. General Purpose supports enabling zone redundancy; Business Critical is zone-redundant by default.
**Why not the others:** B addresses regional failure, not a single zone with no regional copy. C and D are backup retention features and do not provide automatic zone failover.
**Exam signal:** "single-region + survive a zone failure + RPO 0" → zone redundancy.
---

## Domain 4 — Infrastructure

### Q68 — Correct answer: D

**Why D:** Azure App Service (Windows) is a managed PaaS web hosting platform. Existing .NET Framework/IIS apps generally deploy with no code changes, and deployment slots (Standard tier or higher) allow a staging slot with the same settings to be swapped into production with no downtime.
**Why not the others:** A gives control but requires OS/IIS patching and custom zero-downtime setup. C is event-driven serverless compute, not IIS web hosting. B runs containers and lacks built-in slots/swap.
**Exam signal:** "existing IIS/.NET app + managed platform + staging swap" → App Service + deployment slots.

### Q69 — Correct answer: D

**Why D:** Azure Batch is built for large-scale parallel batch jobs. Pools can use low-priority (spot) nodes for major cost savings, autoscale formulas adjust nodes, and independent tasks can be retried if a node is preempted. No cluster to manage.
**Why not the others:** A is over-engineered for a nightly batch job and costs more. C cannot run thousands of parallel tasks cost-effectively. B is not suited to thousands of CPU-heavy 3-hour tasks and Premium instances would be costly.
**Exam signal:** "thousands of independent tasks + interruption tolerant + lowest cost" → Azure Batch with low-priority nodes.

### Q70 — Correct answer: A

**Why A:** Consumption plan bills per execution and scales to zero. Event Grid delivers a blob-created event to the function within seconds without polling, and each 2–4 minute run is within the default timeout (5 min, up to 10 min).
**Why not the others:** B pays for always-ready instances and polls instead of reacting to events. C is for large-scale batch pools, not sporadic single tasks. D runs continuously and bills the plan 24/7 even when idle.
**Exam signal:** "sporadic + pay per execution + blob event" → Functions Consumption + Event Grid trigger.

### Q71 — Correct answer: C

**Why C:** The Premium plan supports virtual network integration, pre-warmed/always-ready instances to eliminate cold starts, and a minimum instance count for continuous workloads. It has no execution timeout like Consumption.
**Why not the others:** A has cold starts, a time limit, and lacks full VNet integration (limited networking features). B supports VNet but still scales to zero with cold starts and has no always-ready instances. D does not support the needed runtime/scale features.
**Exam signal:** "no cold start + private VNet + continuous" → Functions Premium.

### Q72 — Correct answer: C

**Why C:** AKS is managed Kubernetes. It provides the full Kubernetes API, custom operators/CRDs, multiple node pools (including GPU), and namespaces/identity for team isolation.
**Why not the others:** A runs single containers/groups with no orchestration. B abstracts Kubernetes and does not expose the full API or operators. D is a web app hosting platform, not a Kubernetes service.
**Exam signal:** "full Kubernetes API + operators + node pools + GPU" → AKS.

### Q73 — Correct answer: A

**Why A:** Azure Container Apps is a serverless container platform built on Kubernetes with KEDA-based scale-to-zero/scale-on-events, revisions with traffic splitting, Dapr support, and no clusters or nodes to manage.
**Why not the others:** B gives full Kubernetes but the team must manage clusters/nodes and add-ons. C has no built-in autoscaling, revisions, or Dapr. D is IaaS and requires managing the VM orchestration yourself.
**Exam signal:** "microservices + scale to zero + revisions/traffic split + Dapr + no cluster ops" → Container Apps.

### Q74 — Correct answer: D

**Why D:** Azure Container Instances runs containers on-demand without orchestration, bills per second, and is suited to independent, short-lived jobs. Each document can be a container run.
**Why not the others:** A builds images rather than running long-lived jobs at scale. C requires managing a cluster and nodes. B is web hosting with a limited number of slots; it is not a batch execution mechanism.
**Exam signal:** "short-lived independent container jobs, no orchestration, per-second billing" → ACI.

### Q75 — Correct answer: A

**Why A:** Web App for Containers is the App Service feature for hosting containerized web apps with built-in custom domains/TLS, autoscaling, deployment slots, and Easy Auth — no Kubernetes management.
**Why not the others:** B lacks built-in slots, autoscaling, and integrated auth. C exposes K8s complexity that isn't needed. D is for event-driven functions, not a full web app with slots.
**Exam signal:** "containerized web app + PaaS features + no K8s" → App Service Web App for Containers.

### Q76 — Correct answer: D

**Why D:** Azure Dedicated Host provides single-tenant physical servers in Azure. No other customer's VMs run on the host, and you can bring your own Windows Server licenses and images.
**Why not the others:** A is normal multi-tenant hardware with placement separation. C runs on shared multi-tenant nodes unless you additionally use Dedicated Hosts. B is a managed web platform, not dedicated physical hardware.
**Exam signal:** "single-tenant physical host + BYOL + hardware isolation" → Azure Dedicated Host.

### Q77 — Correct answer: D

**Why D:** Service Bus queues support sessions (FIFO ordering per session), duplicate detection, dead-letter queues for poison messages, and transactional receive/complete. Premium adds dedicated capacity and larger messages.
**Why not the others:** A has no sessions/transactions/filters and limited duplicate handling. C is a partitioned event stream, not a queue with per-customer ordered sessions and DLQ. B is for event routing/notifications, not transactional queue processing.
**Exam signal:** "ordered per customer + duplicate detection + dead-letter + transactions" → Service Bus queues with sessions.

### Q78 — Correct answer: A

**Why A:** Event Hubs is a partitioned, append-only event stream designed for high throughput. Consumer groups let independent consumers read the same stream at their own pace, retention lets them replay recent data, and a partition key (device ID) preserves per-device ordering.
**Why not the others:** B has ordering sessions but is not designed for 100k events/sec with independent replay. C is a simple queue without consumer groups or replay. D is low-volume event routing with retries, not stream retention/replay.
**Exam signal:** "huge event volume + independent consumers + replay + per-key ordering" → Event Hubs with partition key and consumer groups.

### Q79 — Correct answer: D

**Why D:** Event Grid system topics publish storage events such as BlobCreated. Each event subscription delivers a copy to its own handler, with filtering, retries, and near-real-time push delivery — no polling.
**Why not the others:** A polls. C gives one competing consumer per message, not a copy for each service. B is for high-volume telemetry streams; consumers would still pull and it isn't the native storage-event mechanism.
**Exam signal:** "react to blob created + multiple independent handlers + no polling" → Event Grid.

### Q80 — Correct answer: A

**Why A:** Queue Storage is the cheapest queue option, supports 50,000 small messages/day easily, and requires no new service because the storage account already exists.
**Why not the others:** B is more capable but far more expensive for simple decoupling. C is for high-throughput event streaming and costs much more. D is for hybrid connectivity, not queuing.
**Exam signal:** "simple, cheap, no ordering/transactions, existing storage account" → Queue Storage.

### Q81 — Correct answer: C

**Why C:** API Management is an API gateway with subscriptions/keys, products, rate limits and quotas, JWT validation, caching, request/response transformation, and a developer portal — all without modifying backends.
**Why not the others:** A is a global edge/CDN/WAF, not an API productization gateway. B does WAF/path routing but lacks API subscriptions, developer portal, and quota products. D is layer-4 load balancing.
**Exam signal:** "API facade + per-partner quotas + developer portal + JWT validation" → API Management.

### Q82 — Correct answer: A

**Why A:** Azure App Configuration stores non-secret settings with labels (per environment), feature flags managed through Feature Manager, and Key Vault references for secrets. Apps read settings through the App Configuration provider using managed identity, so developers never see secret values.
**Why not the others:** B is possible for secrets but is not meant for non-secret settings and flags. C is local to each app, has no central labels/flags, and Key Vault references still work only in app settings; it doesn't provide centralized feature management. D is raw storage, not a configuration management service.
**Exam signal:** "central config + labels per environment + feature flags + Key Vault references" → Azure App Configuration.

### Q83 — Correct answer: B

**Why B:** Azure Managed Redis (or Azure Cache for Redis) is a distributed in-memory data store that supports session state, sorted sets for leaderboards, replication for node failures, persistence, and private connectivity to a VNet (private endpoint for Managed Redis, or VNet injection on classic Premium tiers).
**Why not the others:** A breaks as soon as a VM fails or users lose affinity. C caches public HTTP content at the edge, not shared session/leaderboard state. D is durable object storage, not a low-latency data structure store.
**Exam signal:** "shared session state + sorted sets + survives cache node failure + VNet" → Azure Cache for Redis / Azure Managed Redis.

### Q84 — Correct answer: B

**Why B:** Deployment Stacks manage the lifecycle of a Bicep/ARM deployment. Deny-settings block out-of-band changes to managed resources, and deletion protection prevents removal of the stack or its resources; redeploying is idempotent.
**Why not the others:** A's Complete mode deletes resources not in the template and does not deny portal edits. C is manual and lacks enforcement. D gives only a resource-group delete lock and doesn't manage the deployment lifecycle or deny out-of-band changes to individual resources.
**Exam signal:** "deny outside changes + prevent deletion + managed deployment lifecycle" → Deployment Stacks.

### Q85 — Correct answer: A

**Why A:** Front Door Premium is a single global L7 entry point with latency-based routing, health probes, WAF with managed rules, path-based routing (route `/api/*` to the API app), and Private Link origins for private connectivity to the apps.
**Why not the others:** B uses three+ components and lacks private origin connectivity without extra setup. C is regional and cannot survive the loss of East US or serve European users locally. D is layer-4 only (no path routing/WAF) and cross-region standard LB doesn't serve App Service backends this way.
**Exam signal:** "global HTTP + WAF managed rules + path routing + private origins + fewest components" → Front Door Premium.

### Q86 — Correct answer: A

**Why A:** Application Gateway v2 is a regional layer-7 load balancer that supports path-based routing, TLS termination, WAF with managed rules, and deployment inside a VNet.
**Why not the others:** B is global and requires origin exposure; it isn't an in-VNet regional gateway. C is layer 4 with no path routing or TLS termination. D is DNS-based and cannot inspect paths or terminate TLS.
**Exam signal:** "regional + path-based + TLS termination + WAF + inside VNet" → Application Gateway v2 with WAF.

### Q87 — Correct answer: B

**Why B:** SQL Server Always On listeners on Azure VMs typically use an internal Standard Load Balancer. The listener IP is the internal frontend, and floating IP (direct server return) lets the primary replica receive the traffic. A health probe checks the listener port.
**Why not the others:** A exposes SQL publicly, which the requirement forbids. C is HTTP(S)-oriented layer-7. D is DNS-based and not used for SQL AG listener ports.
**Exam signal:** "SQL AG listener + private + always route to primary" → internal Standard LB + floating IP + probe.

### Q88 — Correct answer: C

**Why C:** Traffic Manager is a DNS-based global traffic router. Performance routing sends clients to the lowest-latency healthy endpoint, health probes remove unhealthy ones, and it works for any TCP/UDP endpoint across Azure and on-premises without proxying or TLS termination.
**Why not the others:** A is HTTP(S)-only. B is regional and layer-7 HTTP(S). D is regional and not a DNS-based global traffic router.
**Exam signal:** "global + non-HTTP + DNS-based + endpoints in Azure and on-prem" → Traffic Manager.

### Q89 — Correct answer: C

**Why C:** NAT Gateway provides scalable, dynamic SNAT for all VMs in a subnet, with no inbound exposure and no manual outbound rule port allocation. It is the recommended outbound solution for SNAT exhaustion.
**Why not the others:** A still requires manually allocating outbound ports per backend and adding frontend IPs. B exposes each VM and adds management. D is an inbound layer-7 reverse proxy, not an outbound SNAT service.
**Exam signal:** "outbound SNAT exhaustion + scalable + no manual ports" → NAT Gateway.

### Q90 — Correct answer: B

**Why B:** A service endpoint extends the VNet identity to the storage account over the Azure backbone. The storage firewall can then allow only that subnet. The storage account keeps a public endpoint but traffic from the subnet uses the backbone; there is no private IP and no extra charge.
**Why not the others:** A gives a private IP and costs per endpoint/hour, which the stem says isn't needed. C is not how PaaS access is restricted. D blocks traffic rather than allowing it.
**Exam signal:** "one subnet only + no private IP + no extra cost + Azure backbone" → service endpoint + firewall rule.

### Q91 — Correct answer: B

**Why B:** Private endpoints give the storage account a private IP in the VNet and allow public access to be disabled. Linking the Private DNS zones to the VNets resolves the `privatelink.*` names, and DNS forwarding lets on-premises clients resolve them over ExpressRoute. SQL Managed Instance is deployed in a VNet and is accessed via its private endpoint/private IP. Together these provide no-public-endpoint access.
**Why not the others:** A leaves public endpoints and doesn't provide private IPs for PaaS. C is a firewall, not a private connectivity/DNS design. D is not how storage/SQL private access is exposed; public endpoints would remain.
**Exam signal:** "no public endpoints + private IPs + on-prem over ExpressRoute + DNS works" → private endpoints + Private DNS + forwarding.

### Q92 — Correct answer: A

**Why A:** Spokes are only peered to the hub, so each spoke needs a UDR that sends the other spoke's prefix to the firewall's private IP. The firewall NIC must have IP forwarding enabled, and peering settings must allow forwarded traffic. The firewall inspects and routes the packets.
**Why not the others:** B is for PaaS services, not spoke-to-spoke routing. C gives gateway access, not spoke-to-spoke transit. D sends traffic to the internet, which will not reach the other spoke.
**Exam signal:** "hub firewall + spoke-to-spoke via firewall + peering non-transitive" → UDR to firewall private IP + allow forwarded traffic + IP forwarding.

### Q93 — Correct answer: A

**Why A:** ExpressRoute provides a dedicated private circuit through a connectivity provider with high bandwidth, predictable latency, and enterprise SLAs; traffic does not traverse the public internet. A 4–6 week lead time is typical.
**Why not the others:** B uses the public internet and offers no deterministic latency/SLA. C is a remote-access service. D is per-user client VPN over the internet.
**Exam signal:** "private circuit + deterministic + 10 Gbps + SLA" → ExpressRoute.

### Q94 — Correct answer: B

**Why B:** A Site-to-Site VPN Gateway over IPsec uses the existing internet connection and firewall, can be deployed quickly, and is the lowest-cost option for a small branch.
**Why not the others:** A takes weeks and is costly for a small branch. C is more complex and costly than needed. D requires client software/certificates on every machine and isn't site-to-site.
**Exam signal:** "branch office + internet + IPsec + days + lowest cost" → Site-to-Site VPN.

### Q95 — Correct answer: A

**Why A:** Azure Bastion provides browser-based RDP/SSH over HTTPS (443) without public IPs on VMs and without exposing RDP/SSH to the internet. It requires a dedicated AzureBastionSubnet and should be deployed in each VNet where VMs are accessed (or use a shared hub with peering).
**Why not the others:** B exposes RDP/SSH and needs public IPs. C temporarily opens RDP to the internet, violating the requirement. D exposes RDP/SSH on the firewall's public IP.
**Exam signal:** "browser RDP/SSH + no public IPs + no inbound 3389/22" → Azure Bastion.

### Q96 — Correct answer: A

**Why A:** NSG outbound rules can allow the Storage service tag and deny Internet with appropriate priorities. A Storage service endpoint on the subnet routes Storage traffic over the Microsoft backbone. No appliances are needed, and it's free.
**Why not the others:** B and C require firewall/NVA deployment and management. D does not block outbound internet traffic.
**Exam signal:** "block internet egress except Storage + no appliances + lowest cost" → NSG rules + service endpoint.

### Q97 — Correct answer: B

**Why B:** At 50 Mbps, 250 TB would take well over a year even at full utilization, so AzCopy over the link cannot meet two weeks. Azure Data Box is the offline transfer service for large datasets; data is encrypted on the device and uploaded to Azure on return.
**Why not the others:** A is infeasible within the timeframe. C syncs file shares and still depends on the same link. D is a client VPN, not bulk transfer.
**Exam signal:** "huge dataset + limited bandwidth + deadline" → Azure Data Box.

### Q98 — Correct answer: B

**Why B:** Managed Instance link continuously replicates from SQL Server 2019/2022 to Azure SQL Managed Instance and supports a short cutover, keeping the on-premises database online until the last moment.
**Why not the others:** A requires export/import downtime and is slower for 6 TB. C replicates the whole VM to Azure but doesn't produce a managed PaaS instance with a low-downtime database cutover. D copies backup files offline; any changes made after the backup was taken would be lost, and restoring 6 TB during the cutover would exceed the few-minute downtime window.
**Exam signal:** "low downtime + continuous replication + SQL Server to Managed Instance" → Managed Instance link.

### Q99 — Correct answer: A

**Why A:** Rehosting to Azure VMs with Azure Migrate is the fastest, lowest-risk path with minimal change. It fits the hard datacenter deadline and allows modernization later.
**Why not the others:** B and C take longer and add risk/scope. D does not meet the deadline: the servers must leave the datacenter.
**Exam signal:** "fastest, lowest risk, no modernization, deadline" → rehost with Azure Migrate.

### Q100 — Correct answer: C

**Why C:** The App Service Migration Assistant and Azure Migrate's web app assessment/migration tooling assess on-premises ASP.NET and Java web apps for readiness, detect unsupported dependencies, and guide migration to App Service.
**Why not the others:** A migrates servers/VMs. B migrates databases. D replicates servers for DR, not an App Service readiness/migration assessment.
**Exam signal:** "assess and move web apps to App Service" → App Service migration tooling.

---

## Part 2 — Gap-Fill, Multi-Format & Case Study 1 (Q101–Q125)

### Q101 — Correct answer: B

**Why B:** Microsoft Entra ID Protection (included in Entra ID P2) evaluates sign-in risk and user risk in real time. Integrating sign-in risk (require MFA) and user risk (require secure password change) into Conditional Access automates remediation with minimal admin effort.
**Why not the others:** A is reactive alerting, not automated prevention. C annoys users without targeting risk. D requires building/maintaining custom KQL and Logic Apps.
**Exam signal:** "high-risk sign-in → MFA; high-risk user → password change" → Entra ID Protection + Conditional Access (P2).

### Q102 — Correct answer: B

**Why B:** Virtual Network (VNet) flow logs are the current supported flow-logging mechanism in Azure Network Watcher (NSG flow logs are retiring in September 2027 and new creation is blocked). VNet flow logs store flow records in Azure Storage and feed Traffic Analytics.
**Why not the others:** A uses deprecated NSG flow logs. C only logs Bastion sessions, not VNet IP flows. D adds expensive NVAs across every subnet.
**Exam signal:** "IP traffic flow logging + Traffic Analytics + current supported" → VNet flow logs.

### Q103 — Correct answer: B

**Why B:** Azure Monitor Agent (AMA) is the current unified monitoring agent (replacing the retired MMA/Log Analytics agent). Data Collection Rules (DCRs) let you route different event/performance streams from the same VM to different destinations (Sentinel vs separate Log Analytics workspace).
**Why not the others:** A uses the retired MMA agent. C uses legacy diagnostics extensions. D captures subscription control-plane events, not guest OS Security Events/Syslog.
**Exam signal:** "current agent + Azure & Arc VMs + route different logs to different workspaces" → AMA + DCRs.

### Q104 — Correct answer: B

**Why B:** Microsoft Defender for Cloud provides Cloud Security Posture Management (CSPM), Secure Score, prioritized security recommendations, and built-in regulatory compliance dashboards (PCI-DSS, ISO 27001, CIS, etc.) across subscriptions.
**Why not the others:** A lacks regulatory compliance frameworks and full CSPM. C only audits tags. D is for periodic user access attestation.
**Exam signal:** "Secure Score + CSPM + PCI-DSS/ISO 27001 compliance across subscriptions" → Microsoft Defender for Cloud.

### Q105 — Correct answers: A, B

**Why A & B:** Microsoft Purview Data Map & Unified Catalog scan multi-cloud/Azure sources (ADLS Gen2, Azure SQL, Amazon S3), automatically classify sensitive data (PII/PCI), and provide a business glossary. Purview Information Protection applies sensitivity labels to discovered assets.
**Why not the others:** C tags Azure resources, not column/file-level data classification. D manages HSM keys. E monitors network connectivity.
**Exam signal:** "multi-cloud data catalog + auto-classify PII + glossary + sensitivity labels" → Microsoft Purview.

### Q106 — Correct answer: B

**Why B:** Azure Data Lake Storage Gen2 (Standard GPv2 with hierarchical namespace enabled) provides true directories, atomic directory renames (critical for Spark/Databricks), and fine-grained POSIX ACLs combined with Azure RBAC.
**Why not the others:** A simulates folders with flat prefixes (slow renames, no POSIX ACLs). C and D are key-value and queue services, not analytics file systems.
**Exam signal:** "Spark/Databricks + atomic directory renames + POSIX ACLs" → ADLS Gen2 (hierarchical namespace).

### Q107 — Correct answer: B

**Why B:** `/playerId` has millions of distinct values (high cardinality) and matches the query filter, avoiding hot partitions. Autoscale provisioned throughput automatically scales RU/s down to 10% of max during idle overnight hours and scales up instantly for 100,000 events/sec peaks.
**Why not the others:** A uses a date key (creates a hot partition for "today"). C has only 5 values (extreme hot partitions) and Serverless has lower burst/storage limits unsuitable for sustained 100k/sec peaks. D adds unnecessary latency/cost with Strong consistency.
**Exam signal:** "high-cardinality query filter + huge spiky throughput" → high-cardinality partition key + Autoscale.

### Q108 — Correct answer: B

**Why B:** Azure Database for PostgreSQL Flexible Server is the managed PaaS PostgreSQL service supporting PostgreSQL 16, extensions like `pgvector`, automated backups, and zone-redundant HA.
**Why not the others:** A requires managing OS/DB patching and replication. C is T-SQL (not PostgreSQL). D is a NoSQL key-value store.
**Exam signal:** "PostgreSQL 16 + pgvector + zone-redundant HA + minimal ops" → PostgreSQL Flexible Server.

### Q109 — Correct answer: B

**Why B:** Microsoft Fabric unifies OneLake (single copy of Delta/Parquet data), Lakehouse/Warehouse, Spark, and Power BI DirectLake mode—eliminating separate ETL copies and data imports.
**Why not the others:** A, C, and D do not provide a unified SaaS lakehouse + DirectLake analytics platform.
**Exam signal:** "single copy in OneLake + Spark/Warehouse + Power BI DirectLake" → Microsoft Fabric.

### Q110 — Correct answer: B

**Why B:** Synapse serverless SQL pool queries Parquet/Delta files directly in ADLS Gen2 using T-SQL and bills purely per TB of data processed, with zero cluster cost when idle.
**Why not the others:** A and D incur continuous provisioned compute charges. C is an OLTP database requiring data loading.
**Exam signal:** "ad-hoc T-SQL over Parquet in ADLS Gen2 + pay per TB + zero idle cost" → Synapse serverless SQL pool.

### Q111 — Correct answer: B

**Why B:** Serial dependencies multiply: $0.9995 \times 0.9999 = 0.99940005 \approx 99.94\%$. (In contrast, two independent active-active regional stacks behind Front Door calculate parallel availability first, raising composite availability.)
**Why not the others:** A and D confuse serial multiplication with min/max. C applies the parallel redundancy formula to a serial single-region stack.
**Exam signal:** "composite SLA of two serial components" → multiply the SLAs.

### Q112 — Correct answer: B

**Why B:** Microsoft Azure Backup Server (MABS) supports application-aware Hyper-V/VMware/SQL backups with a local disk cache for fast short-term restores before tiering to a Recovery Services vault.
**Why not the others:** A (MARS agent) only backs up files/folders and system state—not application-aware Hyper-V VMs or SQL. C and D are not application-aware VM/SQL backup solutions.
**Exam signal:** "on-prem Hyper-V/SQL + app-aware + local disk cache" → MABS (or DPM).

### Q113 — Correct answer: B

**Why B:** Azure Backup for AKS uses the Backup extension and a Backup vault to back up both Kubernetes cluster state and persistent volume snapshots, enabling restore to the same or another AKS cluster.
**Why not the others:** A replicates VMs, not Kubernetes cluster state/PVs cleanly. C only protects blobs. D is monitoring, not backup.
**Exam signal:** "backup AKS cluster state + persistent volumes to Backup vault" → Azure Backup for AKS.

### Q114 — Correct answer: B (No)

**Why B (No):** Azure SQL auto-failover groups use **asynchronous** cross-region replication. While they provide unchanged connection strings via the read-write listener, they **cannot guarantee RPO = 0** during an unexpected regional outage.
**Exam signal:** "Azure SQL PaaS + cross-region + RPO = 0" → No (cross-region SQL PaaS replication is async; RPO = 0 is in-region zone redundancy).

### Q115 — Correct answer: B

**Why B:** Azure Virtual Network Manager (AVNM) centrally automates hub-and-spoke/mesh topologies across subscriptions and provides **Security Admin Rules**, which are evaluated *before* NSGs and cannot be overridden by spoke NSG owners.
**Why not the others:** A requires manual peering and allows spoke owners to override NSGs. C is DNS routing. D is remote VM access.
**Exam signal:** "50 VNets across subscriptions + topology automation + rules that override NSGs" → AVNM + Security Admin Rules.

### Q116 — Correct answer: B

**Why B:** Azure Functions Flex Consumption supports native VNet integration, scales to zero when idle (serverless billing), and supports configuring always-ready instances per trigger group (e.g. HTTP) to eliminate cold starts.
**Why not the others:** A (classic Consumption) lacks full VNet integration and always-ready instances. C has no VNet/Functions runtime. D is for parallel compute jobs.
**Exam signal:** "Functions + VNet + scale-to-zero + always-ready HTTP instances" → Flex Consumption.

### Q117 — Correct answer: B

**Why B:** Azure Logic Apps Standard runs single-tenant, supports VNet integration for private backends, runs both stateful and stateless workflows, and includes 400+ connectors.
**Why not the others:** A is multi-tenant without native VNet integration. C lacks the 400+ low-code connectors. D is ETL, not app workflow integration.
**Exam signal:** "low-code + 400+ connectors + single-tenant + VNet" → Logic Apps Standard.

### Q118 — Correct answer: C

**Why C:** Azure Container Registry Premium is the only tier that supports geo-replication (for local low-latency pulls in East US and West Europe) and Private Link / private endpoints.
**Why not the others:** A and B lack geo-replication and private endpoints. D is a public registry.
**Exam signal:** "ACR + geo-replication + private endpoints" → ACR Premium.

### Q119 — Correct answer: B

**Why B:** Azure Virtual WAN with secured virtual hubs is built for large-scale global branch-to-branch and branch-to-VNet any-to-any transit across ExpressRoute and S2S VPN, with integrated Azure Firewall.
**Why not the others:** A does not scale to 80 branches + any-to-any transit. C is non-transitive and has no branch connectivity. D is regional L7 HTTP load balancing.
**Exam signal:** "many global branches + ER/VPN + any-to-any + secured hub" → Azure Virtual WAN.

### Q120 — Correct answer: A (2 → 3 → 1 → 4)

**Why A:** First create the Private Endpoint and disable public access (2), link the `privatelink.blob.core.windows.net` Private DNS zone to the hub VNet (3), deploy the Azure DNS Private Resolver inbound endpoint in the hub VNet (1), and finally configure on-premises conditional forwarding to that inbound endpoint IP (4).
**Exam signal:** "on-prem → Private Endpoint DNS without custom VMs" → Private Endpoint + Private DNS link + DNS Private Resolver + on-prem conditional forwarder.

### Q121 (Case Study 1) — Correct answer: B

**Why B:** R1 forbids password hashes in the cloud → Pass-through Authentication (PTA) validates passwords on-prem without storing hashes in Entra ID. Customers self-registering with email/Google → Microsoft Entra External ID (external tenant).
**Why not the others:** A and D store password hashes in the cloud (PHS). C uses Entra DS (for legacy apps, not employee auth) and AD FS for customers.

### Q122 (Case Study 1) — Correct answer: B (No)

**Why B (No):** Azure SQL Database General Purpose does **not** support SQL Server Agent jobs. To satisfy R2 (SQL Agent jobs + no OS patching), the correct target is **Azure SQL Managed Instance**.

### Q123 (Case Study 1) — Correct answer: A

**Why A:** R2 requires lowest cost for 10-year audit PDFs rarely read after 90 days + WORM immutability → Blob Storage with a lifecycle rule moving blobs to the Archive tier after 90 days and a time-based retention immutability policy.
**Why not the others:** B is expensive and a ReadOnly resource lock does not provide blob-level WORM compliance. C keeps data in Hot tier (expensive) with no immutability. D is block storage for VMs.

### Q124 (Case Study 1) — Correct answer: C

**Why C:** R3 requires active-active global HTTP routing across East US and West Europe with automatic failover and L7 WAF → Azure Front Door Premium with WAF and health probes.
**Why not the others:** A is regional L4. B is regional and single-region. D is for RDP/SSH access.

### Q125 (Case Study 1) — Correct answers: A, B

**Why A & B:** R4 (enforce allowed regions and `CostCenter` tag across all current and future subscriptions) → Azure Policy initiative at the root Management Group scope. R3 (volumetric L3/L4 DDoS mitigation on public IPs) → Azure DDoS Protection.
**Why not the others:** C misses future subscriptions. D is cost recommendations, not enforcement. E is DNS routing, not DDoS mitigation.

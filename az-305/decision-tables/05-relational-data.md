# 05 — Relational Data Storage

**Day 5 · Domain 2:** Storing relational data · database service tier & compute tier · scalability · data protection.

## 1. Which relational service?

| Requirement / signal | Recommend | Why |
|----------------------|-----------|-----|
| Cloud-native app, single database or many small tenant DBs, minimal ops | **Azure SQL Database** | Fully managed PaaS, built-in HA, PITR, automatic tuning |
| Many tenant DBs with unpredictable/fluctuating usage | Azure SQL Database **elastic pool** | Shares compute/storage across DBs, cost-efficient for SaaS |
| Lift-and-shift SQL Server; needs SQL Agent, cross-DB queries, CLR, linked servers, Service Broker | **Azure SQL Managed Instance** | Near 100% SQL Server compatibility, instance-scoped features, VNet-injected |
| Needs OS-level access, specific SQL/Windows version, third-party agents, unsupported features, or failover cluster control | **SQL Server on Azure VM** | Full IaaS control; you manage OS, patching, HA (Always On) |
| Open-source RDBMS, managed, with extensions / read replicas / HA | **Azure Database for PostgreSQL / MySQL Flexible Server** | Managed community engines; zone-redundant HA; geo-redundant backups |
| Specific engine (MariaDB, Oracle, Db2) not offered as managed PaaS | Database on Azure VM / vendor marketplace | You manage it |
| Massive scale, multi-region writes, global distribution, no rigid schema | (Not relational) Cosmos DB — see table 06 | |

**Tie-breakers**
- "Minimize code changes migrating from on-prem SQL Server, but move to PaaS where possible" → **Managed Instance** (not SQL Database, not SQL on VM).
- "No administrative effort / autoscale / scale to zero in idle hours" → **Azure SQL Database serverless**.
- "Full SQL Server feature set with OS access / bring-your-own license on existing VMs" → **SQL on VM**.

## 2. Azure SQL Database — tier selection

| Requirement | Tier / option |
|-------------|---------------|
| Dev/test, small DB, occasional use, pauses when idle | **Serverless** (General Purpose or Hyperscale) with auto-pause |
| Predictable, simple, small-to-medium workloads; bundled DTUs; least planning | **DTU** model (Basic/Standard/Premium) |
| General production OLTP, compute/storage independently scalable | **General Purpose vCore** (provisioned or serverless) |
| Low latency, in-memory OLTP, local SSD, built-in readable secondary | **Business Critical** (zone-redundant by default) |
| Very large DB (up to 100 TB), fast scale-out, many read replicas | **Hyperscale** (named replicas, rapid scale-out) |
| Existing SQL Server licenses to reuse | **vCore + Azure Hybrid Benefit** | AHB licensing ratio differs by tier (e.g., Business Critical needs more licensed cores per vCore than General Purpose) — check the current AHB rules before quoting a number |
| Cost-sensitive, can tolerate interruptions | Spot? (not for SQL DB) — use serverless/hyperscale or elastic pool; reserved capacity for 1–3 years |

**Trap:** DTU = bundled, simple, smaller cap; vCore = choose compute + storage + hardware. "Hyperscale" is not the cheapest; "Business Critical" is the most expensive per vCore but adds local SSD + readable secondary.

## 3. Managed Instance tiers (quick recall)

| Tier | Use when |
|------|----------|
| General Purpose | Most lift-and-shift workloads; remote premium SSD storage |
| Business Critical | Low latency, local SSD, in-memory OLTP, built-in readable secondary |
| Next-gen General Purpose | Newer GP architecture (zonal redundancy options, better perf) — verify current availability |

## 4. Scalability levers

| Need | Lever |
|------|-------|
| More read throughput for reporting | Business Critical readable secondary / Hyperscale named replicas / active geo-replication readable secondary |
| Many DBs with spiky usage | Elastic pool |
| Handle signup-day spikes then release resources | Serverless auto-scale (vCore range) + auto-pause |
| Shared nothing across many DBs | Sharding: Elastic Database tools (SQL DB), Citus (PostgreSQL), app-level sharding |
| Cross-region reads/writes | Active geo-replication / failover groups |
| App connection storms | Connection pooling (built into SQL drivers; PgBouncer for PostgreSQL) |

## 5. Data protection & security

| Requirement | Feature |
|-------------|---------|
| Encrypt data at rest with Microsoft-managed key | **TDE** with service-managed key (on by default) |
| Encrypt at rest with your own key | TDE + customer-managed key in Key Vault |
| Protect data from DBAs / high-privilege administrators; encrypted in client, ciphertext in DB | **Always Encrypted** (client driver holds keys) |
| Hide sensitive columns from non-admin users in results | Dynamic Data Masking |
| Row-level filtering per tenant/user | Row-Level Security (security policy) |
| Tamper-evident auditing of DB changes | Ledger tables / SQL Database ledger |
| Long-term backup retention 1–10 years | **LTR (long-term retention)** |
| Point-in-time restore | Automated backups, 7–35 days (default 7) |
| Geo-redundant backup copies | Geo-redundant backup storage (AGS) — default for newly created DBs in many regions; verify |
| Compliance assessment & threat detection | Microsoft Defender for SQL, Purview classification, auditing to Storage/Log Analytics |
| Network isolation | Private endpoint / VNet firewall rules / deny public network access |

**Restore decision:** "restore to any point within 35 days" → PITR; "retain weekly backups for 10 years" → LTR; "keep an immutable copy of data for compliance" → Azure Backup for SQL in VM / long-term backup with vault immutability.

## 6. One-line answers

- **ERP app needing SQL Agent + linked servers, minimal changes →** SQL Managed Instance.
- **New SaaS with 500 small tenant DBs →** SQL Database + elastic pool.
- **Intermittent dev DB, pay nothing when idle →** serverless with auto-pause.
- **Isolate DB from the internet →** private endpoint + disable public access (or MI in a VNet).
- **Readable secondary included →** Business Critical (or Hyperscale named replicas).

## Add your own rows

| Requirement | Answer | Why |
|-------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — Azure SQL Database service tiers, SQL Managed Instance, Azure Database for PostgreSQL/MySQL Flexible Server, TDE/Always Encrypted docs. Verify current tier limits and licensing benefit ratios before exam day.

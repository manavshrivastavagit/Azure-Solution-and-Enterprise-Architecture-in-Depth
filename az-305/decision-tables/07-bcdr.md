# 07 — Backup, Disaster Recovery & High Availability

**Day 7 · Domain 3:** Recovery for Azure and hybrid workloads meeting RTO/RPO · backup & recovery for compute, databases, unstructured data · HA for compute, relational data, semi-structured/unstructured data.

## 0. Frame the question first

| Term | Meaning | Typical lever |
|------|---------|---------------|
| **RTO** | Maximum acceptable downtime | Failover speed: automatic vs orchestrated; DNS TTL; recovery plans |
| **RPO** | Maximum acceptable data loss | Backup frequency vs replication mode (sync = ~0, async = seconds) |
| **HA** | Survive a failure *inside* a region (zone/hardware) | Availability zones, replicas, auto-failover |
| **DR** | Survive loss of a whole region | Geo-replication, secondary region, backups, ASR |
| **Backup** | Point-in-time copies, long retention, restore | Azure Backup, vaults, policies |

## 1. Which vault?

| Workload | Vault / solution |
|----------|------------------|
| Azure VMs, SQL Server on VMs, SAP HANA on VMs, Azure Files, on-prem via MARS/MABS/DPM | **Recovery Services vault** |
| Azure Blobs, Managed Disks (operational backup), PostgreSQL/MySQL Flexible Server, AKS | **Backup vault** (newer data-protection platform) |
| Long-term/immutable compliance copies | Vault immutability + soft delete + multi-user authorization (Resource Guard) + optional cross-region restore |
| On-prem servers/files | Microsoft Azure Recovery Services (MARS) agent, MABS or DPM → Recovery Services vault |

**One-liner:** "VMs and SQL in VMs → Recovery Services vault; blobs, disks, AKS, PostgreSQL/MySQL → Backup vault."

## 2. Backup vs replication by workload

| Workload | Backup option | HA in-region | DR across region |
|----------|---------------|--------------|------------------|
| Azure VM (single) / VMSS | Azure Backup (agentless snapshot; app-consistent via extension) | Availability zone (or availability set) | **Azure Site Recovery** Azure→Azure; or recreate from backup (higher RTO) |
| Azure VM (multi-tier app) | Azure Backup for data | Zones + Load Balancer | **ASR + recovery plans** with ordered groups, test failover |
| Azure SQL Database | Built-in automated backups (PITR 7–35 d) + LTR (up to 10 y) | Zone-redundant (BC default; GP/Hyperscale configurable) + BC readable secondary | **Auto-failover group** (or active geo-replication) |
| Azure SQL Managed Instance | Built-in backups + LTR | Zone redundancy in supported regions | **Failover group** |
| SQL Server on VM | Azure Backup (workload extension) / native backups to blob | Always On Availability Group across zones | Always On AG across regions / ASR |
| PostgreSQL / MySQL Flexible Server | Built-in backups (geo-redundant optional) + long-term retention | Zone-redundant HA (standby in another zone) | Geo-redundant backup / read replicas |
| Blob Storage | Azure Backup (operational + vaulted) / soft delete / versioning | ZRS / GZRS | GRS/GZRS or object replication (async) to another region/account |
| Azure Files | Azure Backup share snapshots; share snapshots; Azure File Sync | ZRS (or cached on-prem via File Sync) | GRS/GZRS for standard shares; cloud tiering with File Sync |
| Cosmos DB | Periodic or continuous backup (PITR) | Multi-region replication | Multi-region writes/reads + conflict resolution |
| AKS | Backup extension / Velero-type tools | Zones + multi-node pools | Multi-region active-active with Front Door/Traffic Manager |

## 3. RPO/RTO implies the solution

| Implied requirement | Recommended |
|---------------------|-------------|
| RPO ≈ 0, RTO minutes, same region | Synchronous replication / zone redundancy (SQL BC readable secondary, Flexible Server zone-redundant HA, storage ZRS) |
| RPO seconds–minutes, RTO under an hour, region loss | Active geo-replication / auto-failover group, Cosmos DB multi-region, GRS/GZRS storage, ASR |
| RPO hours, RTO hours–days, cost-sensitive | Azure Backup (daily) + restore runbooks; recreate infrastructure from IaC |
| Retain backups 7–10 years for audit | Azure Backup long-term retention / LTR policies; immutable vault (WORM) |
| Protect backups from a malicious admin/insider | Vault immutability + soft delete + **multi-user authorization (Resource Guard)**; separate subscription for vaults |
| No public IP on VMs but need admin recovery access | Azure Bastion (not a BCDR control, but a common security requirement) |
| File server on-prem to survive site outage | Azure File Sync with cloud endpoint in Azure (cloud tiering) |
| On-prem VMware/Hyper-V VMs to Azure DR | Azure Site Recovery (physical/VMware/Hyper-V replication) |

**Traps**
- **Availability set vs zone:** availability sets protect against rack/host failure within a datacenter (99.95%); zones protect against datacenter failure (99.99%). The exam wants zones for "datacenter failure" and sets only when zones are unavailable or for latency-coupled VMs.
- **Backup is not DR:** georedundant backup storage doesn't give you an RTO of minutes; active geo-replication does.
- **Storage redundancy:** ZRS survives a zone failure, not a region loss; GRS/GZRS is asynchronous (RPO minutes); RA-GRS gives read access to secondary, not failover.
- **Azure SQL failover groups** need a secondary server in a different region; the listener endpoints stay stable during failover. **Geo-replication and failover groups are asynchronous** — no Azure SQL Database PaaS option gives zero RPO across regions. "Zero data loss across regions" points to SQL Server on Azure VMs with a synchronous-commit Always On availability group (only where latency permits), or to keeping RPO ≈ 0 inside one region via zones.
- **Azure Site Recovery** replication is asynchronous and needs a target region/VNet; recovery plans are what give ordered multi-tier failover.
- **Azure Files does not support RA-GRS/RA-GZRS read access.** Standard SMB shares support GRS/GZRS for regional DR, but the secondary is used only after a storage account failover; premium/SSD shares are LRS/ZRS only (no geo-redundancy).

## 4. Service-level targets worth knowing (verify current)

| Target | Typical |
|--------|---------|
| Single VM with Premium SSD / managed disk (zone or set) | 99.9% (single instance); 99.95% with availability set; 99.99% with zones |
| Availability Zones across services | 99.99% |
| Azure SQL DB Business Critical | Zone-redundant by default |
| Azure Backup | 99.9% for vault operations (SLA not a data-protection guarantee — immutability/soft delete are) |
| **Composite SLA** | Serial dependencies multiply ($SLA_{\text{total}} = SLA_1 \times SLA_2$); parallel active-active redundancy raises availability ($1 - (1 - SLA)^n$) |

## Add your own rows

| RTO / RPO / constraint | Answer | Why |
|------------------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — Azure Backup (Recovery Services vs Backup vault), Azure Site Recovery, Azure SQL high availability and failover groups, storage redundancy, Cosmos DB backup docs. Verify current SKU/replication support.

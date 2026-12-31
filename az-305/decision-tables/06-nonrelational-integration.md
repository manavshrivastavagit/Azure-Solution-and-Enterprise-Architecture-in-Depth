# 06 — Non-Relational Data, Integration & Analysis

**Day 6 · Domain 2:** Semi-structured/unstructured storage · balance features, performance, cost · protection & durability · data integration · data analysis.

## 1. Which store?

| Data / signal | Service | Notes |
|---------------|---------|-------|
| Unstructured objects: images, video, docs, backups, big data landing | **Blob Storage** | Hot/Cool/Cold/Archive tiers; lifecycle; immutable option; blob index tags |
| Hierarchical big-data lake with folder-level permissions | **ADLS Gen2** | Blob with hierarchical namespace + POSIX ACLs; used by Synapse/Databricks/Fabric |
| SMB file share for VMs/apps; lift-and-shift file server | **Azure Files** | Identity-based auth; File Sync caches on-prem Windows Servers |
| High-performance NFS/SMB for SAP, HPC, media, latency-critical | **Azure NetApp Files** | Enterprise file service, extreme performance |
| Global, multi-model, low-latency NoSQL; schema-free; multi-region writes | **Cosmos DB** | Consistency levels + RU/s + partition key are the design levers |
| Simple key-value with fixed schema, pennies per GB, huge scale | **Table Storage** (or Cosmos DB for Table) | Cheap, no complex queries/joins |
| Lightweight messages between components | **Queue Storage** | See table 09 for Queue vs Service Bus vs Event Hubs |
| VM disks | **Managed Disks** (Standard HDD/SSD, Premium SSD, Premium SSD v2, Ultra) | Block storage only, attached to VMs |
| Offline ingestion of TB–PB data | **Azure Data Box** | Physical shipping; bypasses slow links |

## 2. Blob Storage access tiers

| Tier | Storage cost | Access cost | Min duration / penalty | Use |
|------|--------------|-------------|------------------------|-----|
| **Hot** | Highest | Lowest | None | Actively used data |
| **Cool** | Lower | Higher | 30 days early-deletion penalty | Infrequently read, still online (monthly) |
| **Cold** | Lower still | Higher | 90 days early-deletion penalty | Rarely read (quarterly) |
| **Archive** | Lowest | Highest + rehydration hours | 180 days early-deletion penalty | Long-term backup/compliance; offline until rehydrated |

- **Lifecycle management policy** moves blobs between tiers or deletes them by rule (e.g., `daysAfterModificationGreaterThan`).
- **Archive rehydration** can take hours (priority rehydration faster); not suitable when the app needs instant reads.
- **Last access time tracking** enables policies based on when a blob was last read.
- Redundancy codes: **LRS** (3 copies, one region), **ZRS** (3 zones, one region), **GRS** (LRS + async copy to paired region), **GZRS** (ZRS + paired region), **RA-GRS / RA-GZRS** (read access to secondary endpoint).

## 3. Protecting and governing data

| Requirement | Feature |
|-------------|---------|
| Recover deleted or overwritten blobs | Blob **soft delete** + **versioning**; container soft delete |
| Protect data from modification/deletion for a retention period (WORM) | **Immutable storage** (time-based retention or legal hold) |
| Recover a deleted file share / restore a share | Azure Files **share snapshots** + soft delete; Azure Backup for Azure Files |
| Replicate blobs asynchronously to another account/region | **Object replication** (source + destination accounts; requires versioning) |
| Avoid exposing storage account key to an app | User delegation / service **SAS** (scoped, short expiry, stored access policy) or Entra ID RBAC data roles + managed identity; disable shared key access |
| Encrypt with your own key | Customer-managed key (Key Vault) for storage account; infrastructure encryption (double encryption) where required |
| Keep data inside a VNet | Private endpoint + Private DNS, or service endpoint + firewall rules |

## 4. Cosmos DB — the five decisions

| Decision | Options | Pick when |
|----------|---------|-----------|
| **API** | NoSQL (Core), MongoDB, PostgreSQL, Cassandra, Gremlin, Table | New apps → NoSQL; migrate existing MongoDB/Cassandra/Gremlin → matching API |
| **Consistency** | Strong → Bounded Staleness → Session (default) → Consistent Prefix → Eventual | Strong = linearizable, higher latency, single-write region only; Session = sticky, most apps; Eventual = lowest latency, global reads. Bounded Staleness = lag bounded by K versions or T time |
| **Partition key** | e.g., `/tenantId`, `/userId` | High cardinality + even distribution; avoid hot partitions; key cannot be changed later |
| **Throughput** | Manual RU/s, autoscale, serverless | Predictable → manual/autoscale; spiky dev/test → serverless; RU/s per container or database |
| **Writes** | Single-write region vs multi-region writes | Multi-region writes (active-active) needs conflict resolution (last-writer-wins with timestamp, or custom) |

Backups: periodic (default) or continuous (PITR, up to 30 days); restore to a new account. Synapse Link for analytical queries without affecting transactional RU/s.

## 5. Data integration and analysis

| Requirement | Service |
|-------------|---------|
| Code-free ETL/ELT across 100+ on-prem/cloud sources, SSIS packages | **Azure Data Factory** |
| Cloud-native SQL data warehouse, MPP | **Azure Synapse Analytics** dedicated SQL pool (or Snowflake/other); serverless SQL to query lake files |
| Spark jobs, notebooks, ML, lakehouse | **Azure Databricks** (or Fabric Data Engineering / Synapse Spark) |
| Unified SaaS analytics: lake, warehouse, Spark, Power BI, real-time | **Microsoft Fabric** (OneLake) |
| Real-time stream processing from Event Hubs/IoT Hub | **Azure Stream Analytics** |
| High-volume event ingestion | **Event Hubs**; IoT device management → **IoT Hub** |
| On-prem to cloud migrating databases | Azure Database Migration Service (DMS) / Data Migration Assistant |
| Bulk offline data transfer | **Data Box**; repeated batches → AzCopy, Storage Mover |
| Enterprise BI & dashboards | Power BI (embedded vs Service) |
| Orchestrate data movement on a schedule or event | ADF triggers / Synapse pipelines / Fabric Data Factory |

**Choosing between them for the exam:** "No code, connectors to on-prem SQL and SAP, schedule-driven" → Data Factory. "Petabyte warehouse with existing SQL skills" → Synapse dedicated SQL pool or Fabric Warehouse. "Spark, notebook-based data science" → Databricks. "Real-time telemetry from millions of devices with SQL-like stream queries" → Event Hubs + Stream Analytics. "Query CSV/Parquet in the lake without loading" → Synapse serverless SQL.

## 6. One-line answers

- **Cheapest storage for compliance logs never read →** Blob Archive + lifecycle + immutable policy.
- **Global multi-region write NoSQL with low latency →** Cosmos DB multi-region writes + Session/Eventual consistency.
- **SMB lift-and-shift with on-prem identity →** Azure Files + AD DS auth (+ Azure File Sync for local caching).
- **NFS for SAP/HPC →** Azure NetApp Files.
- **Open JSON with a flexible schema, high-throughput key lookups →** Cosmos DB NoSQL; simple flat key-value → Table Storage.

## Add your own rows

| Requirement | Answer | Why |
|-------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — Blob Storage access tiers, lifecycle management, immutability, Cosmos DB consistency levels, Azure Data Factory, Synapse, Databricks, Fabric, Stream Analytics docs.

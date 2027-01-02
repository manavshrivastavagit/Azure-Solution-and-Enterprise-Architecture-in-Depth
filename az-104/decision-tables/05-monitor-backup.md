# 05 — Monitoring, Backup & Recovery (AZ-104)

**Days 8–9 · Domain 5 (10–15%):** Interpret metrics · configure log settings · query and analyze logs · alert rules, action groups, alert processing rules · Azure Monitor Insights · Network Watcher and Connection Monitor · Recovery Services vault · Backup vault · backup policies · backup and restore · Site Recovery · failover · backup reports and alerts.

## 1. Azure Monitor data types and where they live

| Data | What it is | Retention | Where to use it |
|------|-----------|-----------|-----------------|
| **Metrics** | Numeric time-series (CPU %, requests, latency) | Platform metrics: **93 days** | Metrics Explorer, metric alerts, autoscale rules, workbooks |
| **Activity log** | Subscription-level control-plane events (who changed/deleted what) | 90 days in portal; export for longer | Activity log alerts (e.g., "VM deleted", service health), Export |
| **Resource logs** | Service-specific logs (e.g., Key Vault audit, VNet flow logs, App Service HTTP logs) | Depends on destination | Diagnostic settings → Log Analytics / Storage / Event Hubs / partner (note: NSG flow logs retiring Sep 2027; use **VNet flow logs**) |
| **Log Analytics** | Workspace where logs are queried with **KQL** | Default 30 days, configurable up to **730 days**; archive tier for longer | Log queries, log alerts, Sentinel, workbooks |
| **Application Insights** | App-level telemetry (requests, dependencies, exceptions, traces) | Backed by Log Analytics workspace | App performance, availability tests, failures |
| **VM insights / Container insights** | Guest performance + dependency maps | Via DCR to Log Analytics | VM/Container monitoring |

**Diagnostic settings:** configured per resource (or category in some services); common destinations:
- **Log Analytics workspace** — query/alert
- **Storage account** — cheap long-term archive
- **Event Hubs** — stream to external SIEM/partner
- **Partner integration**

**Trap:** enabling diagnostic settings on one storage account does not enable them for all accounts — use Azure Policy `DeployIfNotExists` for at-scale. The activity log is NOT a resource log; route it via the subscription's diagnostic setting.

## 2. KQL quick reference

| Need | Query snippet |
|------|---------------|
| Last 24 h events | `AzureActivity \| where TimeGenerated > ago(24h)` |
| Count by category | `AzureActivity \| summarize Count=count() by CategoryValue` |
| Filter + project | `StorageBlobLogs \| where OperationName == "PutBlob" \| project TimeGenerated, AccountName, CallerIpAddress` |
| Time chart | `Perf \| where ObjectName == "Processor" \| summarize AvgCPU=avg(CounterValue) by bin(TimeGenerated, 5m), Computer \| render timechart` |
| Top N | `... \| top 10 by Count desc` |
| Order | `... \| sort by TimeGenerated desc` |
| Distinct | `... \| distinct Computer` |
| Heartbeat/last seen | `Heartbeat \| summarize LastSeen=max(TimeGenerated) by Computer` |
| Join tables | `TableA \| join kind=Inner (TableB) on Computer` |

## 3. Alerts: which type, and what fires it

| Alert type | Fires on | Typical use |
|------------|----------|-------------|
| **Metric alert** | Threshold on a metric (static or dynamic), multi-dimensional, multiple resources | CPU > 80%, disk latency, failed requests |
| **Log search alert** | A KQL query returns results meeting a threshold (number of results, or metric measurement e.g., count > 5) over a frequency/window | "Event ID 4625 appears 10 times in 5 minutes", heartbeat missing |
| **Activity log alert** | Activity log event matching subscription/RG/resource + category/level/operation | "Who deleted the VM?", service health events |
| **Smart detection** | Application Insights anomaly | Failure rate spike |
| **Resource Health / Service Health alerts** | Platform/region issue | Outage notifications |

### Alert components

| Component | Purpose |
|-----------|---------|
| **Action group** | Who gets told and what happens: email, SMS, voice, Azure mobile app push, Logic App, Azure Function, Automation Runbook, Event Hubs, webhook, ITSM connector, ARM role email |
| **Alert processing rule** | Applies at subscription/RG/resource/alert-rule scope; **suppress** alerts (maintenance window) or **override** the action group (route to different recipients) |
| **Alert rule** (metric) | Target resource/scope, condition (threshold, aggregation, period, frequency), severity, action group |
| **Log alert rule** | Query, evaluation frequency, time window, threshold, action group; stateful vs stateless |
| **Auto-resolve** | Metric alerts resolve automatically; log alerts can auto-resolve with stateful |

**Trap:** an alert fires but nobody is notified → check the alert rule has an action group attached, the action group email/SMS is verified, and no alert processing rule is suppressing it. Azure Monitor only sends to the action group — there is no implicit email.

## 4. Insights and tools

| Tool | What it shows |
|------|---------------|
| **VM insights** | Guest CPU/memory/disk, processes, dependency map (needs Azure Monitor Agent + DCR) |
| **Container insights** | AKS/Container Apps node, pod, container metrics/logs |
| **Application Insights** | Request rates, response times, failure rates, dependency calls, transaction search, availability tests, live metrics |
| **Network insights** | Network topology, health, metrics for NSG/LB/App GW |
| **Storage insights** | Capacity, transactions, latency, availability |
| **Azure Monitor Workbooks** | Interactive reports/dashboards |
| **Azure Advisor** | Recommendations across cost/security/reliability/operational excellence/performance |
| **Azure Service Health** | Personal/general service issues, planned maintenance, health advisories |
| **Resource Health** | Is this specific resource healthy? |

## 5. Backup: which vault and what it protects

| Vault | Protects |
|-------|----------|
| **Recovery Services vault** | Azure VMs, SQL Server in Azure VMs, SAP HANA in Azure VMs, Azure Files (shares), on-prem servers/files (MARS agent, MABS, DPM), SQL on-prem? (via MABS/DPM) |
| **Backup vault** | Azure Blobs (vaulted backup), Managed Disks (operational backup), PostgreSQL/MySQL Flexible Server, **AKS** (cluster state + persistent volumes) |

**Signals:** "back up an Azure VM" → Recovery Services vault; "back up a storage account's blobs" → Backup vault; "back up a PostgreSQL Flexible Server" → Backup vault.

### Vault settings

| Requirement | Setting |
|-------------|---------|
| Vault copies should live in another region | Vault redundancy: Geo-redundant storage (GRS) / Geo-redundant with cross-region restore |
| Protect backups from accidental/malicious deletion | **Soft delete** (always on; 14-day default retention), **immutability** (can't delete before expiry), **multi-user authorization (Resource Guard)** |
| Restore VM in the paired region during regional outage | Enable **cross-region restore** (requires GRS vault) |
| Encrypt backup data with your own key | Customer-managed key + managed identity (in supported regions) |
| Monitor backups centrally | Backup Center; Azure Monitor alerts for backup jobs; Backup reports |

## 6. Azure VM backup & restore — how it works

| Step | Detail |
|------|--------|
| Policy | Backup frequency (daily/weekly), time + timezone, **instant restore** snapshot retention (1–35 days? default 2 days), daily/weekly/monthly/yearly retention; supports Azure VMs and SQL in VM (Full/Incremental/Log backup) |
| Enable backup | VM → Backup → choose/create Recovery Services vault + policy; creates a backup extension and snapshot RG? (uses instant restore location) |
| First backup | Full copy; subsequent are incremental (differentially? Azure Backup uses incremental snapshots after first full) |
| Restore options | Create new VM · Restore disk(s) · Replace existing VM · Restore files/folders (mount recovery point; file-level restore) |
| Cross-region restore | If enabled, choose secondary region recovery point |
| Azure Files backup | Snapshot-based; restore whole share or individual files |
| On-demand backup | Run backup now (via portal/CLI) before risky change |
| Monitoring | Backup jobs in vault/Backup Center; configure email notifications (vault alerts); diagnostic settings → Log Analytics for reports |

**Traps:** deleting a VM does not delete its backup/recovery points (keep or stop backup separately). "Stop backup" offers delete backup data or retain. Azure Backup for VM needs the VM agent/extension healthy. Backups go to a vault in a resource group you choose; the vault and VM can be in different RGs but same subscription/region? (recovery services vault must be in the same region? For VMs, vault and VM can be in different regions? Azure Backup supports cross-region? Keep simple: vault in same region as VM for standard backup; cross-region restore copies from paired region).

## 7. Azure Site Recovery (ASR) for Azure VMs

| Concept | Detail |
|---------|--------|
| What it does | Continuous async replication of Azure VMs to a secondary region; orchestrated failover |
| Prerequisites | Source VNet + target VNet in target region (can auto-create); cache storage account in source region; replication policy; VM sizes in target region available |
| Replication policy | Recovery point retention, app-consistent snapshot frequency, RPO (e.g., 30 s? verify), multi-VM consistency |
| Replication health | Azure Site Recovery → replicated items → replication health / errors (e.g., VHD not found, disk not supported) |
| **Test failover** | Non-disruptive test into an isolated VNet; no impact on production; recommended before cutover; then cleanup test failover |
| **Planned failover** | Expected outage; **zero data loss**; shuts down source VMs first; direction source → target; then Commit |
| **Unplanned failover** | Disaster; choose recovery point: latest / latest processed / app-consistent; creates VMs in target; then Commit |
| **Commit** | Deletes old recovery points after failover; completes the failover |
| **Re-protect** | After failover, replicates back to the original (or new) region for failback |
| Recovery plan | Groups machines into ordered steps (web → app → db), adds scripts/runbooks, manual actions, pause; used for failover/test/planned failover |
| Alerts | Site Recovery jobs, replication health; configure email notifications (vault alerts); Azure Monitor |

**Planned vs unplanned one-liner:** planned = zero data loss, source shut down cleanly, for planned maintenance/migration; unplanned = source may be lost, pick a recovery point, accept data loss within RPO.

## 8. Backup reports and alerts

| Need | How |
|------|-----|
| Email when a backup job fails | Vault → Monitoring → Alerts / Backup alerts: configure notification email and severity (Critical/Warning/Information) |
| Central job and policy status | Backup Center (multi-vault/subscription) |
| Historical reports (usage, costs, compliance) | Backup reports via diagnostic settings to Log Analytics / Storage; Power BI template |
| Alert rules on Backup metrics/logs | Azure Monitor alerts for Backup vault/RSV metrics or Log Analytics |
| Report on "which VMs aren't backed up" | Azure Resource Graph / Backup Center / Policy (`AuditIfNotExists` for backup) |

## 9. Update management and maintenance

| Task | Tool |
|------|------|
| Patch Azure and Arc-enabled VMs on a schedule | **Azure Update Manager** (maintenance configurations, schedules, automatic patching, assessment) |
| One-time check for missing updates | Update Manager → Check for updates |
| Get cost/security/performance recommendations | Azure Advisor |
| Assess security posture | Microsoft Defender for Cloud |

## 10. One-line answers

| Scenario | Answer |
|----------|--------|
| Alert when CPU stays above 80% for 10 minutes | Metric alert rule + action group |
| Alert when a storage account is deleted | Activity log alert (operation Delete) + action group |
| Alert on a log event count from Log Analytics | Log search alert (scheduled query) |
| Suppress alerts during a maintenance window | Alert processing rule with suppression |
| Alert must call a Logic App / runbook / webhook | Action group action |
| Back up Azure VM to another region | Recovery Services vault with GRS + cross-region restore; use Backup or ASR depending on RTO |
| RTO minutes for region failure, RPO seconds | Azure Site Recovery (or SQL failover group / app-level active-active) |
| Zero data loss move of VMs to another region | ASR **planned failover** |
| Test DR without affecting production | ASR **test failover** |
| Back up Azure Blob blobs | Backup vault |
| Prevent backup deletion by a compromised admin | Vault immutability + soft delete + multi-user authorization |
| Monitor end-to-end connectivity continuously | Network Watcher **Connection Monitor** |
| One-time check why a packet is blocked | Network Watcher **IP flow verify** |

## Add your own rows

| Requirement | Answer | Why |
|-------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — Azure Monitor, Log Analytics, alerts/action groups/alert processing rules, VM insights, Azure Backup (vault types, policies, restore, reports), Azure Site Recovery (failover types, recovery plans), Update Manager docs. Verify current workload support (Backup vault) and default retention values.

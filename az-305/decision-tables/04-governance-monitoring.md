# 04 — Governance, Logging & Monitoring

**Day 4 · Domain 1:** Management groups/subscriptions/resource groups/tags · compliance · identity governance · logging solutions · routing logs · monitoring solutions.

## 1. Hierarchy: where does each control attach?

| Scope | Use it for | Watch out |
|-------|-----------|-----------|
| **Management group** | Policy/RBAC inheritance across many subscriptions; cost grouping; org structure | All subscriptions sit under one root MG; each MG has exactly one parent |
| **Subscription** | Billing, scale/quota boundaries, environment separation, region/sovereignty | Limits (vCPUs per region, etc.) are per subscription/region |
| **Resource group** | Lifecycle and management boundary; deploy/delete together; shared tags/RBAC | Not a security boundary; resources can't span RGs; RG location stores metadata |
| **Resource** | Resource-specific locks, RBAC, policy, diagnostics | Child resources inherit from parent |

| Requirement | Recommendation |
|-------------|----------------|
| Enforce allowed regions for all future subscriptions | Azure Policy (`Allowed locations`) at management group or root MG, or a landing zone policy set |
| Recommend a resource grouping strategy | Group by **workload/lifecycle** (one RG per app/environment), not by resource type |
| Cost allocation by department | Dot-separated **tag** taxonomy (e.g., `Dept`, `Env`, `CostCenter`, `Owner`) + policy requiring tags + Cost Management grouped by tag; tag inheritance policy from RG/subscription |
| Prevent deletion of a production storage account | **Resource lock** (`CanNotDelete`) + RBAC least privilege; locks apply to control plane, not data-plane writes |
| Prove regulatory compliance to auditors | Microsoft Purview Compliance Manager / Defender for Cloud regulatory compliance + built-in policy initiatives (ISO 27001, NIST, CIS) |

## 2. Azure Policy — effects decision table

| Effect | What it does | Typical scenario |
|--------|--------------|------------------|
| **Deny** | Blocks non-compliant create/update | Allowed locations, allowed SKUs, require tag |
| **Audit / AuditIfNotExists** | Flags non-compliance without blocking | Find storage accounts with public blob access |
| **Append** | Adds properties at create/update (e.g., specific TLS version) | Enable encryption settings |
| **Modify** | Adds/updates tags or other properties (supports remediation) | Inherit `CostCenter` from RG; add tag to existing resources |
| **DeployIfNotExists** | Deploys a related resource/template when missing | Enable diagnostic settings to Log Analytics; deploy Defender for SQL |
| **DenyAction** | Blocks specific actions (e.g., delete) | Protect critical resources against deletion except via maintenance window |
| **Disabled** | No effect | Testing |

| Concept | Meaning |
|---------|---------|
| **Initiative (policy set)** | Group of policies tracked as one compliance unit (e.g., "Require tags", regulatory standard) |
| **Exemption** | Time-bound or permanent waiver (Waiver vs Mitigated) for a scope/resource |
| **Remediation task** | Applies modify/deployIfNotExists effects to existing resources |
| **Template Spec** | Versioned reusable ARM template stored in an RG, deployable by others |
| **Deployment Stack** | ARM/Bicep deployment with lifecycle management (deny outside changes, protected resources) |
| **Landing zone** | Pre-configured subscription with identity, network, policy, logging baselines (platform vs application) |

**Traps:** locks are for accidental deletion, not a security boundary (Owner can remove locks). Policy remediates only `modify`/`deployIfNotExists` resources; `deny` doesn't fix existing ones. Azure Blueprints are legacy — use Template Specs/Deployment Stacks + landing zones.

## 3. Logging & monitoring: what goes where

| Data | Source | Destination options |
|------|--------|---------------------|
| **Metrics** | Platform metrics (default, 93 days), custom metrics | Azure Monitor metrics explorer, metric alerts, autoscale, exported via diagnostic settings to Log Analytics/Event Hubs/Storage |
| **Activity log** | Control-plane operations on subscription (who did what, when) | Portal, export via diagnostic setting to Log Analytics / Storage / Event Hubs |
| **Resource logs** | Service-level logs (Key Vault audit, VNet flow logs, App Service HTTP logs) via **diagnostic settings** | Log Analytics, Storage, Event Hubs, partner |
| **VM / guest logs & metrics** | Azure Monitor Agent (AMA) + **Data Collection Rules (DCR)** (replaces retired MMA) | Log Analytics, VM Insights, Sentinel |
| **Application traces** | Application Insights (workspace-based) | Log Analytics |
| **Network logs** | **VNet flow logs** (replaces retiring NSG flow logs — Sep 2027), Network Watcher | Storage, Log Analytics (Traffic Analytics), Sentinel |

| Requirement | Recommend |
|-------------|-----------|
| Query logs across subscriptions with one workspace, RBAC at resource/workspace level | Central Log Analytics workspace + Azure Monitor |
| Send security events to a third-party SIEM | Diagnostic settings → **Event Hubs** |
| Keep logs 7 years, immutable, low cost | Diagnostic settings → **Storage account** with immutability policy (+ Log Analytics for active queries / archive tier) |
| Native SIEM/SOAR on Azure logs | **Microsoft Sentinel** on a Log Analytics workspace |
| Alert when CPU > 80% | Metric alert + action group |
| Alert when a specific event appears in logs | Log search alert (scheduled query) |
| Detect a deleted VM/key vault | Activity log alert |
| Dashboard across subscriptions | Azure Monitor Workbooks / Managed Grafana |
| Code-level performance and failures | Application Insights (Profiler, transaction search, availability tests) |
| Monitor Kubernetes | Container Insights (via DCR) |
| Notify with email/SMS/push, run Logic App, call webhook, run Function | **Action group** |
| Suspend notifications during maintenance | Alert processing rule |

**Trap:** a diagnostic setting is per resource — to turn it on automatically for new resources use a `DeployIfNotExists` policy. Audit logs are not application logs; "who deleted the VM?" → activity log, "why did the request fail?" → resource/application logs.

## 4. Data retention defaults worth knowing

| Log/Data | Retention |
|----------|-----------|
| Platform metrics | 93 days |
| Log Analytics interactive retention | Configurable up to 730 days; longer via workspace data retention/archive tier |
| Activity Log (native) | 90 days for portal/CLI retrieval; export for longer |
| Storage diagnostics | As long as the storage policy keeps them |
| Application Insights | Backed by Log Analytics retention |

## 5. One-line answers to memorize

- **Central governance across subscriptions** → management groups + Azure Policy at MG scope.
- **Least-data default** → diagnostic settings route to Log Analytics; 7-year immutable copy → Storage.
- **Turn on diagnostics for existing resources** → remediation task on a `DeployIfNotExists` initiative.
- **Tag enforcement** → Policy (deny missing tags / modify inheritance) + Cost Management views by tag.

## Add your own rows

| Requirement | Answer | Why |
|-------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — Azure Monitor, Log Analytics, Azure Policy, management groups, Cost Management docs. Retention values verified in general docs; confirm before exam day.

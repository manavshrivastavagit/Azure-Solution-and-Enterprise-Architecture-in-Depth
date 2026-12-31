# 03 — Compute, VMSS, Containers, App Service & ARM/Bicep (AZ-104)

**Days 5–6 · Domain 3 (20–25%):** Automate deployment with ARM/Bicep · create and configure VMs · VMSS · containers (ACR, ACI, Container Apps) · App Service.

## 1. ARM template vs Bicep — read-it-fast reference

| ARM template (JSON) | Bicep | Notes |
|----------------------|-------|-------|
| `$schema`, `contentVersion` | (implicit) | Required in every ARM template |
| `parameters` | `param name type` | Types: `string`, `int`, `bool`, `object`, `array`, `securestring`, `secureObject` |
| `variables` | `var` | Computed at deployment start |
| `functions` | `func` | User-defined functions |
| `resources` | `resource symbol 'Type@apiVersion' = { ... }` | `name`, `location`, `sku`, `kind`, `properties`, `identity`, `tags` |
| `outputs` | `output name type = value` | Return values after deployment |
| `dependsOn` | Implicit via symbolic reference (or explicit `dependsOn`) | Deployment order |
| `copy` loops | `[for x in items: { ... }]` | Multiple resources/properties |
| `condition` | `if (cond, {...}, null)` or `if` on resource/module | Conditional deployment |
| `targetScope` (deployment) | `targetScope = 'resourceGroup' \| 'subscription' \| 'managementGroup' \| 'tenant'` | Default resourceGroup |
| `Microsoft.Resources/deployments` (nested/linked) | `module name './file.bicep' = { ... }` | Reuse |
| `reference(resourceId(...))` | Direct symbolic reference `st.outputs.endpoint` | Access properties |

**Decorators / constraints:** `@secure()`, `@allowed([...])`, `@minLength(n)`, `@maxLength(n)`, `@minValue`, `@maxValue`, `@description('...')`.

| Task | Command / tool |
|------|----------------|
| Validate template locally | `az deployment group validate` / `Test-AzResourceGroupDeployment` / Bicep linter |
| Preview changes | `az deployment group what-if` / `New-AzResourceGroupDeployment -WhatIf` |
| Deploy RG-scoped | `az deployment group create -g rg -f main.bicep -p params.json` / `New-AzResourceGroupDeployment` |
| Deploy subscription-scoped | `az deployment sub create -l region -f main.bicep` |
| Export existing RG to ARM template | Portal → Resource group → Export template; `az group export -n rg` (not all resources/types supported) |
| Convert ARM JSON → Bicep | `az bicep decompile --file template.json` (or VS Code: Decompile to Bicep) |
| Compile Bicep → ARM JSON | `az bicep build --file main.bicep` |
| Incremental vs Complete mode | Default **Incremental**; **Complete** deletes resources in the RG not in the template (only for RG deployments; beware). `--mode Complete` |

**Traps:** ARM JSON keys are case-insensitive but spelling matters for resource providers/types; parameter `securestring` values are not logged; `defaultValue` makes a parameter optional; `allowedValues` rejects other inputs at deployment time; exporting a template is not automatic for every resource; `Complete` mode is a destructive exam favorite.

## 2. Creating a VM — the choices that get tested

| Decision | Options | Pick when |
|----------|---------|-----------|
| Image | Windows Server / Linux distros / Marketplace / custom image / Shared Image Gallery | Existing on-prem images → Azure Compute Gallery |
| Size / series | **B** burstable (dev/test, low average CPU) · **D** general purpose · **E** memory-optimized · **F** compute-optimized · **N** GPU · **H** HPC · **M** large memory | Match workload; constrained vCPU sizes available for database workloads |
| Availability | Availability zone · Availability set · none (single VM, dev/test) · **VMSS** for identical autoscaled VMs | Zone = datacenter failure; set = rack/host failure (FD/UD) |
| OS disk | Managed disk type: Standard HDD/SSD, Premium SSD, Premium SSD v2, Ultra | Premium SSD default for production; Ultra for low-latency high-IOPS |
| Ephemeral OS disk | Uses local VM storage; no persisted OS disk | Stateless / VMSS / recreated on failure |
| Data disks | Add managed disks; attach existing; caching None/ReadOnly/ReadWrite | Premium SSD v2/Ultra do **not** support host caching |
| Authentication | SSH public key (Linux) / password (Windows/Linux) | Prefer SSH keys; passwordless |
| Networking | New/existing VNet, subnet, public IP (Standard static/zone-redundant or None), NSG | No public IP → Bastion or JIT |
| Management | Boot diagnostics, managed identity, auto-shutdown, Azure Backup, Update Manager | "Auto-shutdown dev VMs at 7 PM" → auto-shutdown |
| Encryption | **Encryption at host** (VM host-level: temp disk, caches, data in transit to storage; supported VM sizes) vs **Azure Disk Encryption** (guest OS-level BitLocker/DM-Crypt; Key Vault) | "Encrypt VM temp disk and cache and data in transit" → encryption at host |

### VM disks quick table

| Disk type | Redundancy | Use |
|-----------|-----------|-----|
| Standard HDD | LRS / ZRS? (LRS standard) | Backup, low-impact |
| Standard SSD | LRS | Dev/test |
| Premium SSD | LRS / ZRS | Production VMs |
| Premium SSD v2 | LRS | High performance, granular IOPS/size, no caching |
| Ultra Disk | LRS (zone-specific, no host caching) | Extreme IOPS/latency, SAP HANA, databases |

### Moving a VM

| Move | How |
|------|-----|
| Resource group or subscription (same region) | Move to another RG/subscription; all dependent resources (disk, NIC, IP, NSG) must move together; remove locks first; check move support |
| Another region | **Azure Resource Mover**, or backup/restore, or site recovery, or re-deploy from IaC (AzCopy disks) |
| Another zone | Not a simple move — recreate/redeploy |

## 3. VMSS vs Availability Sets vs Zones

| Feature | Availability Set | Availability Zone | VM Scale Sets |
|---------|------------------|-------------------|---------------|
| Protects against | Host/rack failure within a DC | Entire datacenter failure | Host + zone + scale |
| VMs | Single VMs grouped | Single VMs or VMSS across zones | Identical VMs (Uniform) or mix (Flexible) |
| SLA | 99.95% | 99.99% | Depends on deployment (zones) |
| Scales automatically | No | No (unless VMSS) | Yes — autoscale rules on metric/schedule |
| Upgrade model | Manual | — | Manual / Automatic / Rolling (with zones/health probes) |
| Flexible vs Uniform | — | — | Uniform = single instance type, model; Flexible = multiple types, handled like a group |

**VMSS autoscale:** based on CPU/memory/queue metrics or schedule; default profile; scale-in may evict instances; configure cooldown; use manual instance count for fixed size.

## 4. Containers: ACR, ACI, Container Apps

| Service | What it is | Key exam points |
|---------|-----------|-----------------|
| **Azure Container Registry** | Private registry for container images | SKUs **Basic / Standard / Premium**; Premium adds private endpoint/network rules, geo-replication, content trust (signed images), CMK encryption; `az acr build` builds image in Azure (no local Docker needed); ACR Tasks; admin user disabled by default? (use Entra RBAC `AcrPull`/`AcrPush`); authentication via managed identity/SP |
| **Azure Container Instances (ACI)** | Simplest serverless containers | Single container/pod/container group; fast start; per-second billing; restart policies (Always, OnFailure, Never); VNet injection for private IP; **no built-in autoscaling**, no orchestration; mount Azure Files/secret volumes; choose for burst/one-off |
| **Azure Container Apps** | Managed Kubernetes-based serverless container platform | Environments, **revisions** (immutable snapshots, traffic splitting), **scale rules** (HTTP, KEDA scalers like queue length, CPU/memory), min/max replicas including 0, ingress (external/internal), Dapr, custom domain + certificate (managed), secrets; choose for microservices without AKS administration |

**Signals:** "no orchestrator", "run a job/burst", "simple container app with a public endpoint" → ACI; "microservices, scale to zero, traffic split across revisions" → Container Apps; "full Kubernetes, custom operators" → AKS (conceptually — the exam mostly tests ACI/Container Apps for AZ-104); "store and build images privately" → ACR.

## 5. App Service

| Decision | Options / facts |
|----------|-----------------|
| **Plan tier** | Free/Shared (dev/test, no SLA) · Basic (dev/test, custom domains, manual scale) · Standard (production, autoscale, slots, backups) · Premium (more scale, slots, VNet integration, zone redundancy) · Isolated / App Service Environment v3 (dedicated, private inbound, high scale) |
| **Scaling** | Scale **up** (bigger plan tier) vs scale **out** (instances); autoscale (metric/time rules) needs Standard or higher; manual instance count |
| **Deployment slots** | Standard+; staging slot → swap; slot-specific settings (connection strings, app settings); warm-up; "swap with preview"; no downtime production deploys |
| **Custom domain + TLS** | Verify domain (CNAME/A; apex/TXT/ALias), map to app; TLS: **App Service Managed Certificate** (free, covers custom subdomain; non-exportable; apex not supported? use A record/alias) or upload PFX / reference Key Vault certificate; enforce HTTPS; minimum TLS version; IP-based vs SNI-based SSL (SNI is free/default) |
| **Backup** | Standard+; backup configuration + content (not linked databases) to a storage account/SAS; restore options |
| **Networking** | **Access restrictions** (inbound allow/deny by IP/service tag/HTTP header) · **Private endpoint** (inbound private IP) · **VNet integration** (outbound to resources in VNet; DNS settings apply) · hybrid connections (hybrid Connections to on-prem without VPN? relay-based) · App Service Environment for full VNet injection |
| **Auth** | Easy Auth (built-in auth for Entra ID, Google, Facebook, etc.) |
| **App settings / connection strings** | Slot settings; Key Vault references for secrets; App Configuration references |
| **Always On** | Keeps app warm (required for continuous WebJobs) |
| **Deployment options** | Portal/zip push, Local Git, GitHub Actions, Azure DevOps, Run From Package, containers |
| **Backup / DR** | App Service backup (config + content) or code in IaC; deployment slots for staged rollback; zone redundancy (Premium/Isolated) |

**Signals:** "zero-downtime deployment, swap staging to production" → deployment slot; "same app, different config in staging" → slot setting; "32 apps on one VM? " → plan; "needs a private IP only reachable from VNet" → private endpoint / App Service Environment; "outbound API call to a VNet-locked storage" → VNet integration.

## 6. One-line answers

- **ARM/Bicep parameter must not be stored in logs** → `securestring` / `@secure()`.
- **Deployment deletes resources not in the template** → Complete mode.
- **Convert an existing ARM template to Bicep** → `az bicep decompile`.
- **VM needs temp disk and cache encrypted in addition to data disks** → encryption at host.
- **VM must survive a datacenter outage, not just a host failure** → availability zone (or VMSS across zones).
- **New container image pushed → automatically run/build** → ACR Tasks.
- **Microservices with scale-to-zero and traffic split** → Azure Container Apps.
- **Staging URL for QA that does not affect production** → deployment slot.
- **App Service must call an internal VM without public IP** → VNet integration.

## Add your own rows

| Requirement | Answer | Why |
|-------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — ARM templates, Bicep, VM sizes/disks/encryption at host, availability sets/zones, VMSS, ACR, ACI, Container Apps, App Service plans/slots/custom domains/networking docs. Verify current SKU capabilities (App Service tier minimums, ACR features).

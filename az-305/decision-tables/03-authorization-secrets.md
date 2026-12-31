# 03 — Authorization, Secrets & On-Premises Access

**Day 3 · Domain 1:** Authorize access to Azure resources · authorize access to on-premises resources · manage secrets, certificates, and keys.

## 1. Entra roles vs Azure RBAC vs Azure Policy

| Tool | Controls | Example | Scope |
|------|----------|---------|-------|
| **Microsoft Entra ID roles** | Directory objects and directory-level admin | Global Administrator, User Administrator, Application Administrator | Tenant |
| **Azure RBAC** | Control-plane actions on Azure resources | Owner, Contributor, Reader, Virtual Machine Contributor, Storage Blob Data Reader | MG → subscription → RG → resource |
| **Azure Policy** | What resources may look like / be deployed | Allowed locations, require tag, inherit tag | MG → subscription → RG |
| **Key Vault access** | Data-plane access to secrets/keys/certs | Key Vault Secrets User / Key Vault Administrator (RBAC) or access policy | Vault / individual secret |

**Traps:** Global Administrator can elevate to User Access Administrator and then grant Azure RBAC, but does not by default have access to all Azure resources. Reader at MG + Storage Blob Data Contributor at account = can manage? — data-plane roles are separate from control-plane roles.

## 2. Azure RBAC choices

| Requirement | Recommend |
|-------------|-----------|
| Broad read access to everything in subscription for auditors | Reader at subscription scope (or custom role) |
| Manage VMs but not networking | Virtual Machine Contributor |
| Manage everything but not grant access | Contributor |
| Grant access to others | User Access Administrator (or Owner) |
| Narrow permission set not covered by built-ins | Custom role (JSON role definition: Actions, NotActions, DataActions, AssignableScopes) |
| Grant only to resources with a specific tag or naming pattern | RBAC **conditions (ABAC)** on role assignment, e.g., `@Resource[Microsoft.Storage/storageAccounts/blobServices/containers:name] ...` or tag-based conditions |
| Time-bound, approval-based, just-in-time admin | **PIM** eligible assignment (Azure RBAC and Entra roles) |
| Users must request access package with approval + expiry | **Entitlement management** |
| Recurring attestation that access is still needed | **Access reviews** |
| Deny inherited permissions at a child scope | Deny assignment (usually via Azure Blueprints/managed apps); know it exists |

**Least-privilege ordering:** built-in role at narrowest scope → custom role → PIM-eligible custom role. Avoid Owner at subscription.

## 3. On-premises resource authorization

| Requirement | Recommend |
|-------------|-----------|
| On-prem AD users access Azure resources | Sync identities (Entra Connect/Cloud Sync); join devices or use Entra Domain Services |
| Legacy app needs LDAP or Kerberos against a domain in Azure | Microsoft Entra Domain Services |
| SMB file share needs AD identity auth | Azure Files identity-based auth: on-prem AD DS (with line-of-sight) or Entra Domain Services; Entra Kerberos for hybrid-joined clients |
| No public RDP/SSH exposed to the internet | Azure Bastion (managed, browser/TLS) + NSG/JIT |
| On-prem servers need Azure management/backup/policy | Azure Arc-enabled servers |
| On-prem SQL Server needs cloud management | Azure Arc-enabled SQL Server |
| Identity-aware access to on-prem web app | Application Proxy |

## 4. Secrets, keys & certificates

| Asset / requirement | Service | Notes |
|---------------------|---------|-------|
| App secrets, connection strings, API keys | **Key Vault** (secrets) | Versioned; reference from App Service/Functions/App Configuration; rotate via latest version |
| Encryption keys for your own apps, CMK for Azure services | Key Vault (keys) | Software-protected vs HSM-protected (Premium SKU); RSA/EC; auto-rotation policy |
| TLS certificates | Key Vault (certificates) | Import or issue via integrated CA (e.g., DigiCert/GlobalSign); auto-renew |
| Single-tenant, dedicated hardware module; FIPS 140-2/3 Level 3 compliance | **Managed HSM** | Highest compliance; not just a Key Vault tier |
| Encryption at rest for storage/SQL/Cosmos with customer-managed keys | Key Vault key (or Managed HSM) + managed identity | CMK can be in same region or cross-region as supported |
| App config/feature flags that are not secret | **App Configuration** | Use Key Vault references for the secret values |
| Key Vault access design | Azure RBAC (recommended) vs vault access policies (legacy) | RBAC roles: Key Vault Secrets User / Secrets Officer / Administrator; choose one model, not mixed |

**Decision guardrails**
- Default: **Key Vault (Standard) + RBAC + managed identity + private endpoint**; turn on soft delete (always on) and purge protection.
- Regulated workload demanding dedicated single-tenant HSM: **Managed HSM**.
- "No secrets in the app and no code changes": managed identity + Key Vault reference.

## 5. Identity governance quick map

| Need | Feature |
|------|---------|
| Time-bound admin access with approval | PIM |
| Access packages for partners/employees with expiry | Entitlement management |
| Recurring access attestation | Access reviews |
| Automate joiner/mover/leaver (e.g., deactivate account after 30 days) | Lifecycle workflows |
| Ask users to re-register MFA on a schedule | Conditional Access auth strength / registration campaigns |
| Emergency break-glass accounts | 2+ cloud-only accounts, excluded from CA, long unique passwords, monitored |

## Add your own rows

| Requirement | Answer | Why |
|-------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — Azure RBAC, Microsoft Entra PIM/ID Governance, Key Vault, Managed HSM, Entra Domain Services docs. Verify current role names and licence SKUs.

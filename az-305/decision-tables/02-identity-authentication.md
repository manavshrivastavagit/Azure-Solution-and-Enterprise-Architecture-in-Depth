# 02 — Identity & Authentication

**Day 2 · Domain 1:** Recommend an authentication solution · Recommend an identity management solution.
**Stems ask:** "Which authentication method should you recommend?" · "How should external partners sign in?" · "How should the app authenticate to Azure without secrets?"

## 1. Which identity type?

| User population | Recommendation | Why |
|-----------------|----------------|-----|
| Employees / internal users | Microsoft Entra ID (workforce tenant) | Core directory, Conditional Access, MFA, SSO |
| Partner / supplier users | **B2B collaboration** (guest users, Entra External ID) | They sign in with their own identity; you govern access with access packages |
| Consumer / customer-facing app | **Microsoft Entra External ID (External tenants)** | Branded sign-up/sign-in for customers; B2C legacy is the older equivalent |
| On-prem AD users needing cloud apps | Entra Connect Sync / Cloud Sync to Entra ID | Hybrid identity |
| Legacy apps needing LDAP / Kerberos / domain join | **Microsoft Entra Domain Services** | Managed domain in Azure; one-way sync from Entra ID; no on-prem DC extension |
| On-prem web apps to publish without exposing firewall | **Microsoft Entra Application Proxy** | Outbound connector only; SSO (header-based, SAML, password, etc.) |
| Workloads / apps accessing Azure resources | **Managed identity** (preferred) > service principal with certificate > workload identity federation | No stored secrets; federated creds for GitHub/K8s |

## 2. Hybrid authentication method (on-prem AD + Entra)

| Method | Where the password is checked | Key traits | Pick when |
|--------|-------------------------------|------------|-----------|
| **Password hash synchronization (PHS)** | Entra ID (hash of hash synced) | Simplest; works with Cloud Sync (lightweight); supports leaked-credential detection | Default; "minimize on-prem components" |
| **Pass-through authentication (PTA)** | On-prem AD via PTA agents | Password never stored in cloud; needs 1–3 lightweight agents; no inbound ports | Security policy forbids syncing password hashes, no AD FS wanted |
| **Federation with AD FS** | On-prem AD FS | Most components (AD FS farm, WAP, certs); third-party MFA, complex claims, smart card | Must use existing third-party MFA/claims or on-prem smart-card enforcement |
| Cloud Sync vs Connect Sync | — | Cloud Sync: lightweight, no SQL, simpler; Connect Sync: advanced transformations, multi-forest writeback scenarios, Exchange hybrid writeback | Simplicity → Cloud Sync; complex multi-forest/writeback → Connect Sync |

**Traps:** PTA needs outbound connections only. Federation adds on-prem servers and certificates — the "least administrative effort" answer is almost never AD FS.

## 3. Authentication strength (for a given sign-in scenario)

| Requirement | Recommend |
|-------------|-----------|
| MFA for everyone, all cloud apps | Conditional Access policy with MFA grant control (P1) |
| Block legacy auth / block countries / require compliant device | Conditional Access (device/platform/location conditions + grant controls) |
| Risk-based (sign-in risk, user risk) | Entra ID P2 (Identity Protection) |
| Phishing-resistant for admins | Passkeys / FIDO2 security keys, certificate-based auth (CBA) |
| Temporary access for a new admin or recovery | Temporary Access Pass (TAP) |
| No MFA fatigue, passwordless | Authenticator app / FIDO2 keys / Windows Hello for Business |
| Restrict admin roles just-in-time | PIM eligible assignments + approval + MFA |

## 4. App authentication to Azure resources

| Requirement | Recommend |
|-------------|-----------|
| Azure VM / App Service / Function accessing Key Vault, Storage, SQL | **Managed identity** + Azure RBAC role assignment |
| Different identities per environment or workload shared across resources | User-assigned managed identity (system-assigned for single-resource lifecycle) |
| Code running outside Azure (GitHub Actions, other cloud) | Workload identity federation / OIDC — no stored secret |
| Multitenant SaaS app | Entra ID app registration, multi-tenant; permissions/consent |
| Third-party SaaS → your tenant | Service principal + app role / OAuth 2.0 client credentials |

**Trap:** managed identities only work for Azure-hosted resources that support them. For anything else → service principal with certificate (not secret) or workload identity federation.

## 5. Quick "pick one" drill

| Scenario | Answer |
|----------|--------|
| Partner company needs access to 3 apps; you want access reviews | B2B collaboration + entitlement management (access packages) |
| A legacy on-prem app needs LDAP, cannot be modified | Microsoft Entra Domain Services |
| App Service must read secrets from Key Vault with zero secrets in code or config | System-assigned managed identity + RBAC "Key Vault Secrets User" |
| Only users on compliant, managed devices may use Office 365 | Conditional Access: grant → require device compliant / domain joined |
| External customers sign up with email and a social account | Microsoft Entra External ID |

## Add your own rows

| Requirement | Answer | Why |
|-------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — Microsoft Entra ID documentation, AZ-305 study guide (identity, governance, monitoring skill group). Verify pricing/feature licensing (P1/P2) on Microsoft Learn.

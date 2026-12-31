# 01 — Identity & Governance (AZ-104)

**Days 1–2 · Domain 1 (20–25%):** Manage Azure identities and governance.

## 1. Microsoft Entra ID editions — what unlocks what

| Feature | Free | P1 | P2 |
|---------|------|----|----|
| Users/groups, SSPR for cloud-only users, basic SSO, security defaults | ✅ | ✅ | ✅ |
| Group-based licensing, dynamic groups, SSPR with on-prem writeback | ❌ | ✅ | ✅ |
| Conditional Access, MFA via CA, self-service group management | ❌ | ✅ | ✅ |
| PIM (Entra roles + Azure RBAC), Identity Protection (risk policies), Access Reviews | ❌ | ❌ | ✅ |

**Signals:** "risk-based Conditional Access" → P2; "eligible assignment/approval for admin role" → PIM → P2; "dynamic group by department" → P1; "password reset written back to on-prem AD" → P1 + Entra Connect.

## 2. Users, groups, licenses

| Task | How |
|------|-----|
| Create cloud user | Entra admin center → Users → New user (or `New-MgUser` / Graph API) |
| Bulk create/update | CSV bulk import (portal) |
| Invite external partner | **B2B invitation** (guest user) or entitlement management access package |
| Let customers sign up themselves | External tenant / self-service sign-up |
| Group type | **Security** (resource access) vs **Microsoft 365** (mail, Teams, shared mailbox — needs email-enabled) |
| Membership type | **Assigned** (manual) vs **Dynamic User/Device** (attribute rule, P1) |
| License assignment | Direct (per user) or **group-based** (P1; remove conflicting service plans) |
| Delete user | Soft delete by default; 30-day recycle bin; permanently delete after |
| Restore deleted user | Entra ID → Deleted users → Restore |
| SSPR | Enable for None / Selected group / All; choose authentication methods (e.g., mobile app notification, email, phone, security questions) and number required (1 or 2 for users; admins always need 2 and have a separate admin policy); require registration at sign-in; optional password writeback to on-prem AD (Entra Connect + P1) |

**Traps**
- Dynamic group rules use attributes like `user.department -eq "Sales"` — you can't manually add/remove members.
- A guest user's UserType is `Guest`; they authenticate with their home tenant but are represented in yours.
- Deleting a group removes group-based licenses; deleted users stay recoverable for 30 days.

## 3. Azure RBAC

| Concept | Detail |
|---------|--------|
| **Role definition** | JSON: `actions`, `notActions`, `dataActions`, `notDataActions`, `assignableScopes` |
| **Role assignment** | Role + security principal + scope |
| **Scope hierarchy** | Management group → subscription → resource group → resource (permissions inherit down) |
| **Effective permissions** | Union of all role assignments along the scope chain; **deny assignments** override allows |
| **Custom role** | Create JSON / portal; dataActions vs actions; AssignableScopes limits where it can be assigned |
| **ABAC conditions** | Optional condition on a role assignment for particular resource attributes (e.g., tags, blob container name) |

### Built-in roles you must recognize

| Role | Can do | Cannot do |
|------|--------|-----------|
| **Owner** | Everything incl. assign roles | — |
| **Contributor** | Create/manage all resources | Grant access; manage permissions |
| **Reader** | View resources | Change anything |
| **User Access Administrator** | Assign roles/access | Manage resources (unless also other role) |
| **Virtual Machine Contributor** | Manage VMs | Manage the virtual network/RBAC |
| **Storage Account Contributor** | Manage storage accounts (control plane) | Read/write blob data (need data-plane role) |
| **Storage Blob Data Contributor** | Read/write/delete blob data via Entra | Manage account settings |
| **Storage Blob Data Reader** | Read blobs via Entra | Write |
| **Key Vault Secrets User** | Read secret values (data plane) | Manage vault |
| **Backup Contributor / Backup Operator / Backup Reader** | Manage vault/backups, run backups, view | Varies by role |
| **Monitoring Contributor / Reader** | Manage monitoring settings / view | — |
| **Network Contributor** | Manage VNets, NSGs, LBs, etc. | Root/role assignments |
| **DNS Zone Contributor** | Manage DNS zones and record sets | — |

**Trap:** A **Reader + Storage Blob Data Reader** assignment lets a user view the account and read blobs; **Contributor alone cannot read blob data** unless the data-plane role is also assigned. Azure RBAC roles ≠ Entra directory roles (Global Administrator does not automatically read all blobs; User Access Administrator can grant itself access).

**Interpreting an access assignment question:** list the assignments, remove ones outside their scope, merge the ones inside, check for deny assignments, then answer "what can the user do?".

## 4. Subscriptions, management groups

| Concept | Use |
|---------|-----|
| **Tenant** | One Entra instance; owns subscriptions |
| **Management group** | Organize subscriptions into a hierarchy for policy + RBAC inheritance + cost roll-up |
| **Subscription** | Billing + scale/quota boundary; trust boundary in some designs |
| **Resource group** | Lifecycle boundary; everything in it shares a deployment lifecycle; each resource in exactly one RG; RG has a location (metadata) |
| **Resource** | Leaf; inherits from RG/subscription/MG |

- Root management group sits above all. Moving a subscription between MGs changes inherited policies/RBAC.
- A subscription trusts only one tenant at a time.
- **Transfer billing ownership** vs **subscription move** — billing transfer can change the associated tenant/directory.

## 5. Azure Policy

| Effect | Behavior |
|--------|----------|
| **Deny** | Blocks create/update of non-compliant resource |
| **Audit** | Allows but marks non-compliant |
| **Append** | Adds fields to the request (e.g., default tag/SKU) |
| **Modify** | Adds/changes/removes tags or other properties; supports remediation |
| **DeployIfNotExists** | Deploys a linked resource/template when a condition is not met; supports remediation |
| **AuditIfNotExists** | Flags missing related resource |
| **DenyAction** | Blocks a specific action (e.g., delete) |
| **Disabled** | No effect |

| Task | Where / how |
|------|-------------|
| Assign built-in policy | Policy → Definitions → Assign; choose scope, parameters, enforcement mode, exemptions |
| Group policies | **Initiative** (policy set) → assign as one |
| Fix existing non-compliant resources | **Remediation task** (for modify/deployIfNotExists) |
| Exempt a resource | **Exemption** (waiver or mitigated) with expiry |
| View compliance | Policy → Compliance; per-resource compliance details |
| Policy vs RBAC | RBAC = *who can do what*; Policy = *what resources can look like / be deployed*; together they guard both |

**Order of evaluation:** RBAC first (can the caller do it?), then Azure Policy (is the result allowed?). Existing resources are not retroactively denied by a new deny policy — they show non-compliant; use remediation for modify/deployIfNotExists.

## 6. Locks, tags, cost

| Need | Feature | Key fact |
|------|---------|----------|
| Prevent accidental deletion | **CanNotDelete** lock | Inherited to child resources; removable by Owner/User Access Administrator |
| Prevent any change | **ReadOnly** lock | Can break operations (e.g., cannot write logs); use carefully |
| Locks scope | Subscription, RG, resource | Apply or remove at any level; most restrictive inherited lock wins |
| Organize for billing | **Tags** (name/value pairs; max ~50 per resource; not all resource types support tags) | NOT inherited by default — use Policy `Modify` to inherit from RG/subscription; tags on RGs don't roll up to resources for cost views |
| Budget alert | **Budgets** (cost or usage) | Alerts at thresholds based on actual cost or forecast; send to action group, can trigger automation |
| Unexpected spend / anomalies | Cost alerts (budget, credit, quota), Azure Advisor cost recommendations, Cost Analysis | Advisor flags idle VMs, right-sizing, reserved instance opportunities |
| Restrict locations | Policy `Allowed locations` | Evaluate at MG/sub scope for all new resources |
| Require tags | Policy `Require a tag` / `Inherit a tag` initiative built-ins | Audit first, then Deny; remediate existing with Modify |

## 7. One-line answers

- **Dynamic group by department** → Security group with dynamic membership rule (P1).
- **Admin role activated only for 4 hours with approval** → PIM eligible assignment (P2).
- **Contributor can't read blobs** → add Storage Blob Data Reader/Contributor at container/account scope.
- **Lock that prevents deletion but allows changes** → CanNotDelete.
- **Block a region for all subscriptions** → Policy Allowed locations at MG scope.
- **Alert finance at 80% of actual and forecast budget** → Budget with two alert thresholds.

## Add your own rows

| Requirement | Answer | Why |
|-------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — Entra ID editions, SSPR, dynamic groups, Azure RBAC, Azure Policy, resource locks, tags, Cost Management, budgets docs. Verify defaults/limits on current docs.

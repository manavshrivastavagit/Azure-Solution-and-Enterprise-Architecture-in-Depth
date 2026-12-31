# 02 — Storage (AZ-104)

**Days 3–4 · Domain 2 (15–20%):** Configure access to storage · create and manage storage accounts · configure Azure Files and Azure Blob Storage.

## 1. Storage account type / SKU

| Requirement | Account / SKU | Redundancy options |
|-------------|---------------|--------------------|
| General-purpose v2: Blob, Files, Queues, Tables | **Standard GPv2** | LRS, ZRS, GRS, RA-GRS, GZRS, RA-GZRS |
| High-performance block blobs / data lake | **Premium Block Blobs** | LRS, ZRS |
| Premium SMB/NFS file shares | **Premium File Shares** (`FileStorage`) | LRS, ZRS |
| Premium page blobs (VHDs for VMs) | **Premium Page Blobs** | LRS only |
| Legacy Blob-only | BlockBlobStorage / BlobStorage (legacy) | varies; not the default choice |

**Signals:** "lowest latency block blobs" → Premium Block Blobs; "NFS v4.1 share" → Premium File Shares; "archive tier on a GPv2 account" → yes, account-level tiering; "all redundancy options" → Standard GPv2.

## 2. Redundancy decision table

| Code | Copies | Scope | Survives zone failure | Survives region failure | Read from secondary |
|------|--------|-------|----------------------|-------------------------|---------------------|
| **LRS** | 3 | Single datacenter in one region | ❌ | ❌ | ❌ |
| **ZRS** | 3 | Three availability zones in one region | ✅ | ❌ | ❌ |
| **GRS** | 6 (3 LRS + async copy) | Two paired regions | ❌ (primary LRS) | ✅ | ❌ |
| **RA-GRS** | 6 | Same as GRS + secondary read endpoint | ❌ | ✅ | ✅ read-only |
| **GZRS** | 6 (ZRS + async copy) | Zones in primary + paired region | ✅ | ✅ | ❌ |
| **RA-GZRS** | 6 | Same as GZRS + secondary read endpoint | ✅ | ✅ | ✅ read-only |

- Secondary is always **asynchronous** (RPO minutes); the secondary endpoint is `<account>-secondary.<service>.core.windows.net`.
- Not every SKU supports every option (see §1); ZRS availability depends on region (some regions only offer it at creation; converting LRS→ZRS/GZRS possible with constraints).
- **Azure Files exception:** Azure Files does **not** support read access to the secondary region (RA-GRS/RA-GZRS). Standard SMB shares support LRS/ZRS/GRS/GZRS only; if the account is set to RA-GRS the share is treated/billed as GRS. To use the secondary copy you must initiate a storage account failover. Premium/SSD shares support only LRS/ZRS (no geo-redundancy).
- **Object replication** gives async copies of specific containers to another account (different region/account allowed); requires **versioning + change feed** on source and destination.

## 3. Access methods

| Method | Scope | Revocable? | Notes |
|--------|-------|-----------|-------|
| **Account access keys** | Entire account (control + data plane, full rights) | Only by rotating/regenerating | Give to trusted services only; store in Key Vault; 2 keys for rotation; can disable shared-key access |
| **Service SAS** | One service (blob, file, queue, table) | Yes, if tied to a stored access policy | Signed with account key; can be ad-hoc or policy-backed |
| **Account SAS** | One or more services | No | Signed with account key; grants full account-level scope |
| **User delegation SAS** | Blob storage only | Yes, by revoking user delegation key | **Entra ID–backed, most secure**; maximum 7 days validity |
| **Stored access policy** | Container / queue / table | Yes (edit/delete policy revokes) | Up to 5 policies per container/queue/table; a SAS must reference it; allows rotation without regenerating SAS |
| **Entra ID + RBAC data roles** | Data plane | Yes (role assignment) | Requires `Storage Blob Data Reader/Contributor/Owner`, etc.; requires "authorization by Entra ID" on the account |

**Signals:** "must be revocable without rotating account keys" → stored access policy; "clients authenticate with their Entra identity" → user delegation SAS or RBAC; "shared key access not allowed" → disable shared key + use Entra/SAS user delegation.

## 4. Securing storage accounts

| Requirement | Setting |
|-------------|---------|
| Restrict network access to selected VNets/subnets | Firewalls and virtual networks → allow selected networks + **service endpoint** on the subnet (add the VNet/subnet rule) or use **private endpoint** |
| Restrict to specific public IPs | Firewall → allow list IP ranges |
| Let trusted Azure services (e.g., Azure Backup) bypass restrictions | "Allow Azure services on the trusted services list" exception |
| Completely disable anonymous blob access | **Allow Blob anonymous access = Disabled** (account setting; containers then default private) |
| Require HTTPS only | **Secure transfer required = Enabled** |
| Minimum TLS version | Set TLS 1.2 (or 1.3 where supported) |
| Encrypt with a customer-managed key | Key Vault key + managed identity on the storage account; enable SSI (infrastructure encryption) for double encryption |
| Identity-based access to Azure Files over SMB | Configure with **AD DS** (on-prem AD), **Microsoft Entra Domain Services**, or **Microsoft Entra Kerberos** (hybrid-joined clients) |

## 5. Blob data management

| Need | Feature |
|------|---------|
| Move blobs to cheaper storage as they age / delete expired | **Lifecycle management policy** (rule filters: prefix, blob type, index tag; base blob/snapshot/version actions; days after creation/modification/last access) |
| Recover deleted blobs/containers | **Soft delete** (blob + container) — retention 1–365 days; restore in portal/CLI |
| Protect against overwrite | **Blob versioning** (previous versions kept; requires account setting) |
| Keep immutable copies | Snapshots; **immutable containers** (time-based retention or legal hold) |
| Point-in-time read-only copy of a blob | **Snapshot** |
| Backup the whole account | Azure Backup for blobs (vaulted + operational) |
| Default tier for new blobs | Account **default access tier** Hot or Cool; per-blob tier Hot/Cool/Cold/Archive |
| Fast query by key | Blob index tags |

| Tier | Online? | Early deletion penalty | Use |
|------|---------|------------------------|-----|
| Hot | Yes | None | Frequent access |
| Cool | Yes | 30 days | Infrequent (monthly) |
| Cold | Yes | 90 days | Rare (quarterly) |
| Archive | **No** — rehydrate hours | 180 days | Long-term archive/backup |

## 6. Azure Files

| Need | Feature / setting |
|------|-------------------|
| Create share | Portal/CLI `az storage share-rm create`, choose tier (transaction-optimized, hot, cool for standard; provisioned for premium) |
| Recover a deleted/overwritten file | **Share snapshots** (read-only; max 200) + **soft delete for shares** |
| Restore a whole share | Backup (Recovery Services vault) or restore snapshot / copy |
| Cache share on-premises Windows Server | **Azure File Sync** (storage sync service → sync group → cloud endpoint + server endpoint; cloud tiering, registered server) |
| Restrict access to private network | Private endpoint + Private DNS zone; firewall |
| SMB port | TCP 445 (don't block outbound 445 to Azure Files; on-prem may need ISP check) |
| Auth for SMB | Storage account key (lift-and-shift), AD DS, Entra Domain Services, Entra Kerberos |

## 7. Tools: AzCopy vs Storage Explorer vs others

| Tool | What it is | Exam signals |
|------|-----------|--------------|
| **AzCopy** | CLI copy/sync for blobs and files | "scripted", "automate", `azcopy copy`, `azcopy sync`, `--recursive`, `--dry-run`, `azcopy login` (Entra) or SAS URL |
| **Azure Storage Explorer** | Desktop GUI | "GUI", "browse/upload", connect with SAS/account key/Entra |
| **Azure Storage Mover** | Managed migration service for files/objects | "large-scale migration from on-prem" |
| **Azure File Sync** | Ongoing hybrid sync + cloud tiering | "local access and performance, central cloud copy" |
| **Azurite** | Local storage emulator | Dev/test queues, tables, blobs |

## 8. Quick "pick one" drill

| Scenario | Answer |
|----------|--------|
| 7-year immutable audit logs, cheapest | Blob Archive tier + lifecycle + immutability policy |
| Allow a partner to upload one blob until Friday, without sharing keys | Service SAS with expiry (or stored access policy-backed SAS) |
| Regenerate keys monthly with zero downtime | Two access keys; update apps to the secondary key, regenerate the primary, swap |
| Restrict storage account to a subnet in another VNet with no public exposure | Private endpoint + Private DNS zone |
| Storage must be readable from a secondary region during a primary outage | RA-GRS / RA-GZRS and use the secondary endpoint |
| Replicate specific containers to another account asynchronously | Object replication |
| On-prem file server needs local performance + cloud backup | Azure File Sync |

## Add your own rows

| Requirement | Answer | Why |
|-------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — Azure Storage account overview, redundancy, SAS, access control, security guide, blob lifecycle/versioning/soft delete, Azure Files, AzCopy, object replication docs. Verify current limits/defaults.

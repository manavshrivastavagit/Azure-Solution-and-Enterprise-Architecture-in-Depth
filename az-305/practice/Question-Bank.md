# Question Bank — AZ-305 (125 Original Exam-Style Questions)

> **Read this first:** these 125 questions are **original**, written to the published AZ-305 skills outline (17 Apr 2026 update) and validated against Microsoft Learn documentation (Jan 2027). They are **not** leaked live exam items — Microsoft's candidate agreement makes real exam content confidential, so brain-dump "actual questions" are both unreliable and unsafe to rely on. Q1–Q100 form the core domain bank; **Q101–Q125** fill remaining syllabus gaps, multi-format items (Choose two, Yes/No, Ordering), and a full 5-question Case Study.
>
> **How to use:** answer all 100 without notes (target: 90 minutes), score with [`Answer-Key.md`](./Answer-Key.md), log every miss in [`../../TRACKER.md`](../../TRACKER.md). Read [`Exam-Patterns.md`](./Exam-Patterns.md) before your first attempt and [`Cheat-Sheet.md`](./Cheat-Sheet.md) in the last 48 hours.
>
> **Distribution:** Domain 1 = Q1–Q28 (28) · Domain 2 = Q29–Q50 (22) · Domain 3 = Q51–Q67 (17) · Domain 4 = Q68–Q100 (33).

---

## Domain 1 — Design identity, governance, and monitoring solutions (Q1–Q28)

### Q1

A law firm works with 200 partner companies that each have their own Microsoft Entra ID tenant. The firm must give 400 external consultants access to three internal web apps. Consultants must sign in with their existing corporate credentials, must not have local passwords in the firm's tenant, and every sign-in must require MFA. You need to recommend an identity solution that minimizes administrative effort.

**What should you recommend?**
- A. Create cloud-only user accounts for each consultant and enforce MFA with Conditional Access.
- B. Deploy Active Directory Federation Services (AD FS) and federate with each partner company.
- C. Create a separate Microsoft Entra External ID tenant for the consultants and migrate the apps to it.
- D. Use Microsoft Entra B2B collaboration to invite the consultants as guest users, and enforce MFA with a Conditional Access policy.

### Q2

Contoso has an on-premises Active Directory Domain Services (AD DS) forest synchronized to Microsoft Entra ID. A security policy forbids storing any form of password hash in the cloud. The network team will not open any inbound ports from the internet to the corporate network. You need to recommend a hybrid authentication method that meets both requirements with the fewest on-premises components.

**Which authentication method should you recommend?**
- A. Password hash synchronization (PHS)
- B. Microsoft Entra Domain Services
- C. Federation with AD FS
- D. Pass-through authentication (PTA)

### Q3

Fabrikam has a single on-premises AD DS forest and Microsoft Entra ID. The company wants to synchronize users and groups to Entra ID using the lightest possible component: no SQL Server database, no Windows Server running Entra Connect Sync, and no advanced attribute transformations. You need to recommend a synchronization solution.

**What should you recommend?**
- A. Microsoft Entra Connect Sync on a Windows Server VM
- B. Microsoft Entra Application Proxy
- C. Microsoft Entra Domain Services
- D. Microsoft Entra Cloud Sync

### Q4

A hospital runs a legacy clinical application on Windows Server. The application authenticates staff by using Kerberos and queries an LDAP directory. The vendor will not modify the application. The hospital wants to retire its on-premises domain controllers and does not want to deploy new ones in Azure. You need to recommend a directory solution for the application.

**What should you recommend?**
- A. Microsoft Entra ID as the LDAP and Kerberos provider for the application
- B. Microsoft Entra Connect Sync with password writeback
- C. Microsoft Entra External ID
- D. Microsoft Entra Domain Services

### Q5

A workload consists of two Azure Functions, an App Service app, and an AKS cluster. All four must read the same secrets from Azure Key Vault. The identity must be managed centrally, and if one of the resources is deleted and recreated, the others must continue to use the same identity and permissions without reconfiguration. You need to recommend an identity solution that avoids storing credentials in code.

**What should you recommend?**
- A. A system-assigned managed identity on each resource
- B. A service principal with a certificate exported to each resource
- C. A service principal with a client secret stored in each app's configuration
- D. One user-assigned managed identity assigned to all four resources, with an RBAC role assignment on the vault

### Q6

A company builds its containers with GitHub Actions. The workflow must deploy Azure resources by using an app registration. The security team forbids storing client secrets or certificates in GitHub. You need to recommend how the workflow authenticates to Azure.

**What should you recommend?**
- A. A user-assigned managed identity assigned to the GitHub runner
- B. A service principal with a client secret stored as a GitHub encrypted secret
- C. A multitenant app registration with a client secret rotated every 30 days
- D. Federated credentials for workload identity federation (OpenID Connect) on the app registration

### Q7

A retailer is building a customer-facing loyalty portal. Millions of consumers will sign up themselves with an email address or a Google/Facebook account. The portal must support branded sign-up and sign-in pages, and customers must not appear as guest users in the retailer's workforce tenant. You need to recommend the identity service for the customer sign-in experience.

**What should you recommend?**
- A. Microsoft Entra B2B collaboration with guest invitations
- B. On-premises AD DS exposed through Application Proxy
- C. Microsoft Entra Domain Services
- D. Microsoft Entra External ID with an external tenant

### Q8

An independent software vendor (ISV) offers a SaaS project-tracking application. Customers from many different Microsoft Entra tenants must be able to sign in to the ISV's app after their own administrator grants consent. The ISV must not configure a separate app registration for every customer. You need to recommend an app registration approach.

**What should you recommend?**
- A. A single-tenant app registration in the ISV's tenant
- B. A multitenant app registration that allows only personal Microsoft accounts
- C. A multitenant app registration with app roles and delegated permissions
- D. A separate app registration per customer tenant

### Q9

A bank requires administrators to use phishing-resistant authentication for the Azure portal and Microsoft 365. Administrators attend from shared Windows 11 workstations and must be able to authenticate without a password. You need to recommend the authentication method.

**What should you recommend?**
- A. SMS one-time passcodes
- B. Voice call verification
- C. Security questions
- D. Passkeys (FIDO2 security keys) enforced through a Conditional Access authentication strength policy

### Q10

A company has an on-premises intranet website that uses Windows Integrated Authentication with Kerberos. Remote users must access the site through their browser over HTTPS without a VPN, and the network team will not allow inbound ports through the firewall. The application must not be modified. You need to recommend a publishing solution.

**What should you recommend?**
- A. Microsoft Entra Application Proxy with Kerberos constrained delegation (KCD)
- B. Azure Application Gateway with a public frontend IP address
- C. Azure VPN Gateway with point-to-site connections
- D. Azure Front Door with a private endpoint origin

### Q11

A development team must be able to create, start, stop, restart, and delete virtual machines in one resource group. The team must not be able to change virtual networks, storage accounts, role assignments, or anything in other resource groups. You need to recommend the least-privileged RBAC role and scope.

**What should you recommend?**
- A. Contributor at the resource group scope
- B. Owner at the resource group scope
- C. Virtual Machine Contributor at the resource group scope
- D. User Access Administrator at the subscription scope

### Q12

Auditors from an external firm must be able to view all resources and their configuration across 30 subscriptions in a single management group. They must not be able to modify any resource or role assignment. The solution should require the least ongoing administration as new subscriptions are added. You need to recommend an access design.

**What should you recommend?**
- A. Assign the Reader role to the auditors' group at the management group scope
- B. Assign the Reader role at each subscription scope and update the list monthly
- C. Assign the Contributor role at the management group scope
- D. Assign the Owner role at each subscription scope

### Q13

An App Service web app authenticates to Azure Key Vault by using a managed identity. The app only needs to read secret values from one vault. The vault uses Azure RBAC for access control. You need to recommend the least-privileged role assignment.

**What should you recommend?**
- A. Key Vault Contributor at the vault scope
- B. Key Vault Administrator at the vault scope
- C. Key Vault Secrets User at the vault scope
- D. Key Vault Secrets Officer at the vault scope

### Q14

A company's cloud administrators must be able to activate the Azure RBAC Owner role only when needed. Activation must require approval by a manager, MFA, and a business justification, and the assignment must expire after four hours. Administrators must not hold standing Owner access. You need to recommend a solution.

**What should you recommend?**
- A. Permanent active Owner assignments to a group, protected by Conditional Access
- B. Privileged Identity Management (PIM) eligible assignments for the Owner role with approval, MFA, justification, and four-hour maximum duration
- C. An access review that removes Owner assignments every week
- D. A custom RBAC role that grants Owner permissions for one day

### Q15

A professional services firm wants contractors to request a time-limited package that includes access to three Azure subscriptions, a SharePoint site, and a finance app. Requests must be approved by the contractor's engagement manager, and the access must expire automatically at the end of the engagement. You need to recommend a Microsoft Entra ID Governance feature.

**What should you recommend?**
- A. Microsoft Entra Privileged Identity Management (PIM)
- B. Microsoft Entra access reviews
- C. Microsoft Entra entitlement management access packages
- D. Microsoft Entra Conditional Access

### Q16

A regulated bank must store the root encryption keys used for customer-managed keys in a single-tenant hardware security module. Compliance requires FIPS 140-2 Level 3 validated hardware that is dedicated to the bank. You need to recommend the Azure service.

**What should you recommend?**
- A. Azure Key Vault, Standard tier
- B. Azure Key Vault, Premium tier
- C. Azure Managed HSM
- D. Azure App Configuration with customer-managed keys

### Q17

A team deploys an App Service web app. The app must read a database connection string from Key Vault. Developers must not be able to see the secret value in the portal or in deployment logs, and the secret must not appear in source control. You need to recommend how the app should consume the secret with the least administrative effort.

**What should you recommend?**
- A. Store the connection string in an app setting as plain text and restrict portal access.
- B. Configure a Key Vault reference in the app's configuration and use the app's managed identity to retrieve the secret.
- C. Store the connection string in the ARM template parameters file and mark the parameter type as string.
- D. Export the secret to each developer's local machine and have the app read it from a file.

### Q18

A web application authenticates to Azure Blob Storage with a managed identity. The app must read and write blobs in a single container and must not be able to manage the storage account or access other data-plane resources. Account keys must not be used. You need to recommend the least-privileged role assignment.

**What should you recommend?**
- A. Storage Account Contributor at the storage account scope
- B. Storage Blob Data Contributor at the container scope
- C. Storage Blob Data Reader at the storage account scope
- D. Reader at the storage account scope

### Q19

A company has 40 subscriptions and expects to add 10 more each year. Every current and future subscription must enforce the same allowed Azure regions and the same required tags. You must minimize administrative effort and avoid manual configuration of each new subscription.

**What should you recommend?**
- A. Assign an Azure Policy initiative that enforces allowed regions and required tags at the root management group scope.
- B. Assign the policies individually at each subscription scope and update the assignments when a subscription is added.
- C. Assign an Azure RBAC role that denies deployment outside the approved regions.
- D. Create a budget alert in each subscription that notifies the cloud team when a resource is created in the wrong region.

### Q20

An organization has an existing Azure Policy that requires a CostCenter tag on all storage accounts. The policy uses the Deny effect. Four hundred existing storage accounts were created before the policy existed and do not have the tag. The platform team must add the tag automatically to the existing accounts without deleting and recreating them. You need to recommend an approach.

**What should you recommend?**
- A. Change the policy effect to Audit and ask each application team to tag its accounts.
- B. Use an Azure Policy with the Modify effect (for example, inherit a tag from the resource group), create a remediation task, and update the policy assignment.
- C. Apply a CanNotDelete lock to each storage account and add the tag manually.
- D. Export each storage account's ARM template, add the tag, and redeploy the template.

### Q21

A production resource group contains a SQL managed instance, a storage account, and several VMs. Administrators must continue to be able to change settings and deploy related resources into the resource group, but no one may delete the resource group or its existing resources by accident. You need to recommend a protection mechanism.

**What should you recommend?**
- A. A ReadOnly lock on the resource group
- B. A CanNotDelete lock on the resource group
- C. Removing the Contributor role from all administrators
- D. Enabling soft delete on every resource in the resource group

### Q22

A government agency must retain Azure activity logs and resource diagnostic logs for seven years. The total volume is about 500 GB. Auditors need the logs to be immutable for seven years, but the agency will not query or alert on the archived copy. You need to recommend the lowest-cost logging design that meets the requirements.

**What should you recommend?**
- A. Send all logs to a Log Analytics workspace and set the retention period to seven years.
- B. Enable Microsoft Sentinel and retain the data in its workspace for seven years.
- C. Stream all logs to Event Hubs and archive them with a downstream consumer.
- D. Configure diagnostic settings to send the logs to an Azure Storage account, and apply a time-based retention policy to make the blobs immutable.

### Q23

A company's on-premises SIEM can ingest logs only from a specific Azure Event Hubs namespace. A compliance rule requires Azure platform logs to reach the SIEM within two minutes and forbids storing them in a Log Analytics workspace first. You need to recommend a log routing solution.

**What should you recommend?**
- A. Configure diagnostic settings on the Azure resources to send platform logs directly to the designated Event Hubs namespace.
- B. Configure diagnostic settings to send the logs to a storage account, and have the SIEM poll the storage account.
- C. Send the logs to a Log Analytics workspace and let the SIEM query the workspace through the Log Analytics API.
- D. Send the logs to a Log Analytics workspace and add a data export rule that forwards them to the Event Hubs namespace.

### Q24

A company has 10 Azure subscriptions. A central operations team must query logs from all subscriptions in a single Log Analytics workspace. Application teams must be able to view logs only for the resources they own, using their existing Azure RBAC permissions on those resources. You need to recommend the workspace access configuration that minimizes the number of workspaces.

**What should you recommend?**
- A. One Log Analytics workspace per subscription, with workspace-level read access for each application team.
- B. One Log Analytics workspace for the entire company, configured to use resource or workspace permissions so teams can query by using their resource permissions.
- C. One Log Analytics workspace for the central team and one per application team.
- D. One Log Analytics workspace with Contributor access for every employee.

### Q25

The security team must be notified whenever any administrator deletes a virtual machine, key vault, or storage account in a subscription. The alert must fire on the control-plane operation itself, regardless of whether the deleted resource had monitoring agents. You need to recommend the alert type.

**What should you recommend?**
- A. A metric alert on each resource's availability metric
- B. An activity log alert at the subscription scope that matches the delete operations
- C. A log search alert that queries a custom table filled by the resources' diagnostic settings
- D. An Application Insights smart detection alert

### Q26

A monitoring team forwards Windows security event logs from 200 VMs to a Log Analytics workspace. The security team must be notified when Event ID 4625 (failed logon) occurs more than 10 times on any single VM within five minutes. You need to recommend an alert design.

**What should you recommend?**
- A. A metric alert for each VM based on the CPU percentage metric
- B. An activity log alert on the subscription's Administrative category
- C. A log search alert that runs a KQL query against the event data, groups by computer, and triggers when the count exceeds 10
- D. A service health alert for Azure Active Directory

### Q27

A team has 15 Azure Monitor alert rules for its production workloads. Every alert must notify the on-call engineers by SMS and email the shared operations mailbox. The team wants to change phone numbers and email addresses in one place, without editing each alert rule. You need to recommend a solution.

**What should you recommend?**
- A. A separate action group for each alert rule
- B. One action group that contains the email and SMS actions, referenced by every alert rule
- C. A diagnostic setting on each monitored resource
- D. A data collection rule for each alert rule

### Q28

A company wants to be alerted when its monthly Azure spend for a subscription reaches 80% and when the forecasted spend for the month is projected to exceed 100% of the budget. Finance must receive both alerts by email, and the alerts should apply to the whole subscription. You need to recommend a cost management feature.

**What should you recommend?**
- A. Azure Advisor cost recommendations with a weekly email digest
- B. An Azure Budget on the subscription with two alert conditions (actual cost at 80% and forecasted cost at 100%) that notify an action group or email recipients
- C. A resource tag named Budget with a policy that denies spending above 100%
- D. A metric alert on each resource's transaction count
---

## Domain 2 — Design data storage solutions (Q29–Q50)

### Q29

A logistics company is migrating a SQL Server 2019 instance to Azure. The booking application's stored procedures join tables across three databases on the same instance by using three-part names, and 40 SQL Server Agent jobs run nightly invoicing. The company will not rewrite the database code, does not want to patch the operating system or SQL Server, and wants to minimize administrative effort. You need to recommend the target database service.

**What should you recommend?**
- A. Azure SQL Database single databases in an elastic pool
- B. Azure SQL Database Hyperscale
- C. SQL Server 2019 on Azure virtual machines
- D. Azure SQL Managed Instance

### Q30

An independent software vendor requires a SQL Server deployment on Azure that allows it to install a third-party antivirus driver, access the Windows registry, use a specific SQL Server cumulative update, and run custom OS-level monitoring agents. The vendor does not need a managed PaaS database. You need to recommend a deployment option.

**What should you recommend?**
- A. Azure SQL Managed Instance
- B. Azure SQL Database Business Critical
- C. SQL Server on Azure virtual machines
- D. Azure Database for PostgreSQL Flexible Server

### Q31

A SaaS company hosts 300 small tenant databases on Azure SQL Database. Each database experiences unpredictable, spiky usage, and most databases are idle at the same time. The company wants to share compute and storage resources across the databases and minimize cost. You need to recommend a deployment model.

**What should you recommend?**
- A. 300 standalone databases, each on a General Purpose vCore tier
- B. 300 databases on a single SQL Server on Azure VM
- C. One Azure SQL Managed Instance with 300 databases
- D. An elastic pool containing the tenant databases

### Q32

A development team uses an Azure SQL Database for testing only from 08:00 to 18:00 on weekdays. The database is idle outside those hours and on weekends. The team wants the database to pause automatically when idle to reduce compute cost, while keeping storage and connection compatibility. You need to recommend a configuration.

**What should you recommend?**
- A. Provisioned General Purpose vCore
- B. DTU model at the Premium service objective
- C. Business Critical tier with an auto-failover group
- D. Serverless compute tier with auto-pause enabled

### Q33

A trading platform runs a latency-sensitive OLTP workload on Azure SQL Database. It requires in-memory OLTP, local solid-state storage, and a built-in readable secondary replica for reporting queries. The reporting workload must not affect the primary's performance. You need to recommend the service tier.

**What should you recommend?**
- A. General Purpose vCore
- B. Basic DTU
- C. Serverless General Purpose
- D. Business Critical

### Q34

A telemetry company is moving a single relational database that has grown to 80 TB to Azure SQL Database. The database must support rapid scale-out for growing workloads and multiple named read replicas for separate read-heavy applications. The company wants a fully managed PaaS database. You need to recommend the service tier.

**What should you recommend?**
- A. Azure SQL Database Hyperscale with named replicas
- B. Azure SQL Database Business Critical
- C. Azure SQL Database General Purpose with an elastic pool
- D. Azure SQL Managed Instance Business Critical

### Q35

An application stores patient records in Azure SQL Database. A regulation requires that sensitive columns remain encrypted at all times on the database server, and database administrators must never be able to view plaintext values even when running ad-hoc queries. The encryption keys must be held only by the client application. You need to recommend a data protection feature.

**What should you recommend?**
- A. Transparent Data Encryption (TDE) with a customer-managed key
- B. Row-Level Security
- C. Dynamic Data Masking
- D. Always Encrypted with customer-managed column master keys

### Q36

A helpdesk portal lets support agents query customer records in an Azure SQL Database. Agents must see the last four digits of credit card numbers and masked values for email addresses, while the finance team's queries must return full values. The application code should not change. You need to recommend a feature.

**What should you recommend?**
- A. Always Encrypted
- B. Row-Level Security only
- C. Transparent Data Encryption
- D. Dynamic Data Masking with a role-based unmask permission for the finance team

### Q37

An operator accidentally deleted rows from an Azure SQL Database at 10:15. The database is in the General Purpose tier. The team must restore the database to its state at 10:10 the same day while keeping the existing database name and server. You need to recommend a recovery option.

**What should you recommend?**
- A. Restore from a long-term retention backup
- B. Geo-restore from the paired region
- C. Point-in-time restore (PITR)
- D. Restore a database snapshot

### Q38

An application connects to a single Azure SQL Database in East US. The company requires the database to fail over automatically to West US during a regional outage, and application connection strings must not change after failover. The company also needs a read-only listener endpoint for reporting. You need to recommend a solution.

**What should you recommend?**
- A. Active geo-replication with manual failover
- B. An auto-failover group with a read-write listener and a read-only listener
- C. Long-term retention with geo-redundant backup storage
- D. Zone-redundant Azure SQL Database in East US only

### Q39

A regulatory archive must retain scanned contracts for seven years. The only requirement is that the files be stored immutably and retrievable if an auditor requests them, with at least several hours allowed for retrieval. The company wants the lowest storage cost. You need to recommend a Blob Storage design.

**What should you recommend?**
- A. Hot tier with blob snapshots
- B. Cool tier with versioning and a 30-day lifecycle rule
- C. Archive tier with an immutability policy and a lifecycle rule to move blobs to Archive
- D. Locally redundant storage with a ReadOnly resource lock

### Q40

Marketing staff occasionally overwrite the wrong image in an Azure Blob Storage container. The company must automatically keep the prior version of every blob so that any overwritten blob can be restored without anyone taking manual snapshots first.

**What should you enable?**
- A. Blob snapshots scheduled by a script
- B. Blob versioning
- C. Container soft delete only
- D. Read-access geo-redundant storage (RA-GRS)

### Q41

A company runs SAP HANA on Azure VMs and needs a shared file service for database backups and scale-out. The workload requires NFS v4.1, sub-millisecond latency, high throughput, and automatic snapshots. You need to recommend an Azure storage service.

**What should you recommend?**
- A. Standard Azure Files SMB shares
- B. Azure Blob Storage with the Hot tier
- C. Azure Managed Disks
- D. Azure NetApp Files

### Q42

A manufacturing company has Windows file servers in 12 branch offices with a 20 TB on-premises file footprint. Users need local file share performance, and the company wants to centralize the files in Azure while keeping only frequently used files cached on-premises. Changes made in any branch must be visible to all other branches. You need to recommend a solution.

**What should you recommend?**
- A. Azure Files with premium file shares, mounted from each branch over SMB
- B. Azure File Sync with a cloud endpoint in an Azure file share, a sync group, and server endpoints on each branch file server with cloud tiering enabled
- C. Azure Blob Storage mounted as a drive letter on each branch server
- D. Azure NetApp Files with a volume mapped to each branch office

### Q43

A company wants to move an on-premises Windows Server 2022 SMB file share to Azure without running file server VMs. Employees must continue to access files by using their on-premises AD DS credentials over SMB, and the company wants a consumption-based storage account. You need to recommend a solution.

**What should you recommend?**
- A. Azure Files with a Standard general-purpose v2 storage account and identity-based authentication configured for AD DS
- B. Azure Blob Storage with a private container
- C. Azure Files with a Premium file share and NFS v4.1
- D. Azure Table Storage

### Q44

An application stores millions of small key-value records that are looked up by a partition key and row key. The schema is fixed and simple, records are under 1 MB, and the company wants a very low-cost, highly scalable storage option with REST access. You need to recommend the store.

**What should you recommend?**
- A. Azure Cosmos DB for NoSQL with multi-region writes
- B. Azure Table Storage
- C. Azure SQL Database Business Critical
- D. Azure Queue Storage

### Q45

A global retailer is building an IoT platform that stores device state as JSON documents. Devices in North America, Europe, and Asia must be able to write and read their own region with single-digit-millisecond latency, and the data model changes frequently. The platform must support writes in multiple regions at the same time. You need to recommend a data store.

**What should you recommend?**
- A. Azure SQL Managed Instance
- B. Azure Database for PostgreSQL Flexible Server
- C. Azure Cosmos DB for NoSQL with multi-region writes enabled
- D. Azure Blob Storage with geo-redundant storage

### Q46

An application uses Azure Cosmos DB for NoSQL with a single write region. A business requirement states that within a single client session, a user must always be able to read their own writes back, with the lowest possible latency while preserving the ability to read data from any region. The team wants the most commonly used consistency level that satisfies this.

**Which consistency level should you recommend?**
- A. Strong
- B. Bounded staleness
- C. Session
- D. Eventual

### Q47

A company must copy data from 25 sources — including SQL Server, Oracle, SAP, Salesforce, and flat files — into Azure on a schedule. The data movement must be built without writing code, must support SSIS package execution, and must be centralized in the cloud. You need to recommend a data integration service.

**What should you recommend?**
- A. Azure Data Factory
- B. Azure SQL Managed Instance
- C. Azure Stream Analytics
- D. Azure File Sync

### Q48

A utility company receives 200,000 sensor readings per second. It must detect anomalies in near real time by using SQL-like queries with sliding windows, raise alerts to an Operations team, and write aggregated results to Power BI. You need to recommend a stream processing solution.

**What should you recommend?**
- A. Azure Data Factory with tumbling window triggers
- B. Azure Stream Analytics consuming from Event Hubs
- C. Azure Synapse Analytics serverless SQL pools
- D. Azure Databricks with nightly batch jobs

### Q49

A company has a 60 TB relational data warehouse in T-SQL. It wants a managed, massively parallel processing (MPP) engine with dedicated, provisioned compute and workloads isolated from its operational databases. The data engineers want to keep using T-SQL. You need to recommend an analytics service.

**What should you recommend?**
- A. Azure Synapse Analytics dedicated SQL pool
- B. Azure Synapse Analytics serverless SQL pool
- C. Azure Cosmos DB for NoSQL
- D. Azure SQL Database Hyperscale

### Q50

A data science team wants to run Apache Spark notebooks, use Delta Lake tables, build machine-learning pipelines, and collaborate in a shared lakehouse. They prefer a managed Spark platform with minimal cluster administration and the ability to use multiple languages (PySpark, SQL, Scala). You need to recommend an analytics platform.

**What should you recommend?**
- A. Azure Data Factory mapping data flows
- B. Azure Databricks
- C. Azure Synapse Analytics dedicated SQL pool
- D. Azure Stream Analytics
---

## Domain 3 — Design business continuity solutions (Q51–Q67)

### Q51

A VM is protected by Azure Backup in a Recovery Services vault. A user deleted a single folder inside the VM 12 hours ago. The team must restore only that folder and its files to their original location without restoring the whole VM and without overwriting newer data elsewhere on the disks. You need to recommend the restore option.

**What should you recommend?**
- A. Create a new VM from the latest recovery point and copy the folder across the network
- B. Restore the entire VM over the existing VM
- C. Perform an Azure Site Recovery test failover of the VM
- D. Use file/folder recovery from the recovery point to restore the items to the original or an alternate location

### Q52

A storage administrator accidentally deletes an entire Blob container that holds 50,000 blobs. The container and all its blobs must be recoverable for 30 days after deletion with minimal configuration and no manual copies. You need to recommend the protection features that should be enabled.

**What should you recommend?**
- A. Blob container soft delete with a 30-day retention period (plus blob soft delete for blobs deleted individually)
- B. Blob snapshots created every hour
- C. Read-access geo-redundant storage only
- D. An Azure Policy that denies container deletion

### Q53

A company uses Azure Backup to protect VMs in its Azure subscription. The security team is concerned that a compromised subscription Owner could change backup policies or delete backups. A security operations team in a separate partner tenant must approve any destructive backup operation before it can proceed. You need to recommend a solution.

**What should you recommend?**
- A. Require approval in PIM for the subscription Owner role
- B. Enable soft delete on the Recovery Services vault only
- C. Configure multi-user authorization (MUA) for the Recovery Services vault by using a Resource Guard in the partner tenant as the approver
- D. Store the vault in a separate resource group with a CanNotDelete lock

### Q54

A company wants to use Azure as its disaster-recovery site for 80 on-premises VMware VMs that run a three-tier line-of-business application. The recovery must preserve the start order (database, application, web) and support scripted steps. The company needs to run non-disruptive DR tests every quarter. You need to recommend a solution.

**What should you recommend?**
- A. Azure Backup with the Microsoft Azure Recovery Services (MARS) agent on each VM
- B. Azure Blob Storage with geo-redundant storage for backups
- C. Azure Migrate: Server Migration to move the VMs to Azure
- D. Azure Site Recovery replication with recovery plans that group machines and run scripts in order

### Q55

VMs running in East US must be able to start in West US within one hour of a regional outage. The maximum acceptable data loss is 15 minutes. The application cannot be modified, and the company wants to avoid installing backup agents inside the guest OS. You need to recommend a solution.

**What should you recommend?**
- A. Azure Site Recovery Azure-to-Azure replication with a recovery plan
- B. Azure Backup daily backups restored to West US
- C. Availability zones in East US
- D. Azure File Sync with a server endpoint in West US

### Q56

A company must move its production Azure VMs from North Europe to West Europe during a planned weekend maintenance window. The business requires zero data loss and the shortest possible downtime. You need to recommend the Site Recovery failover type.

**What should you recommend?**
- A. Test failover
- B. Unplanned failover from the latest recovered point
- C. Planned failover
- D. Disable replication and create VMs from the latest backup

### Q57

A DR team must validate that its Azure Site Recovery recovery plan works for a three-tier application. The test must not affect the production VMs, their network connectivity, or their replication. You need to recommend the validation approach.

**What should you recommend?**
- A. Run an unplanned failover of the production VMs to the target region, then fail back
- B. Use Azure Backup instant restore on the production VMs
- C. Run a planned failover during business hours
- D. Run a test failover into an isolated virtual network and verify the application, then clean up the test failover

### Q58

An application uses Azure SQL Database in West Europe. The business requires automatic regional failover to a secondary region, and application connection strings must remain unchanged after failover. The company wants the failover explained to auditors as a fully managed PaaS capability.

**What should you recommend?**
- A. An auto-failover group with a read-write listener endpoint
- B. Long-term retention policies
- C. Zone-redundant backup storage only
- D. Active geo-replication configured with manual failover and manual connection string updates

### Q59

A stateless web tier runs on six virtual machines behind a single internal load balancer in a region that supports availability zones. The business requires the web tier to survive the failure of an entire datacenter and continue serving requests with minimal disruption. You need to recommend an infrastructure design.

**What should you recommend?**
- A. Deploy all six VMs in a single availability set behind the load balancer
- B. Deploy all six VMs in one zone and rely on Azure Backup
- C. Deploy the VMs across three availability zones behind a zone-redundant Standard Load Balancer (or use a zone-spanning VMSS)
- D. Use Azure Site Recovery to replicate the VMs to another region

### Q60

A company plans to deploy two domain controller VMs in a region that does not support availability zones. The VMs must be placed on separate physical servers and in separate maintenance batches so that a hardware failure or planned host update affects at most one domain controller at a time. You need to recommend a placement option.

**What should you recommend?**
- A. An availability set with multiple fault domains and update domains
- B. A single availability zone
- C. Two separate resource groups but the same host
- D. Azure Dedicated Hosts in one host group

### Q61

A batch-processing API runs in containers on 20 stateless Linux VMs. Demand varies from 2 to 200 requests per second. The solution must automatically add and remove VM instances based on CPU usage and must tolerate the loss of a zone. You need to recommend a compute option.

**What should you recommend?**
- A. A Virtual Machine Scale Set spread across availability zones with autoscale rules
- B. A single large VM with a manual increase in size during peak hours
- C. Azure Virtual Machines in an availability set with a scheduled script to add VMs
- D. Azure Container Instances with a fixed container count

### Q62

A company runs Azure Database for PostgreSQL Flexible Server in the East US region. The database must survive the failure of an availability zone within the region with automatic failover to a standby and minimal application changes. You need to recommend a high-availability configuration.

**What should you recommend?**
- A. Zone-redundant high availability in the primary region
- B. Same-zone high availability
- C. Geo-redundant backup only
- D. Daily logical dumps to Azure Blob Storage

### Q63

A standard Azure Files SMB share holds 8 TB of engineering documents. The data must be replicated to a second Azure region so that, if the primary region fails, administrators can initiate a storage account failover and continue using the share from the new primary region. The share is not latency-sensitive, and the company does not need zone redundancy inside the primary region. It wants the lowest-cost option that provides regional replication. You need to recommend the redundancy option.

**What should you recommend?**
- A. Locally redundant storage (LRS)
- B. Zone-redundant storage (ZRS)
- C. Geo-redundant storage (GRS)
- D. Geo-redundant storage with read access to the secondary region (RA-GRS)

### Q64

A globally distributed application uses Azure Cosmos DB for NoSQL. Both the application tier and database are deployed in three regions. The company requires that writes be accepted in every region and that the application keeps working if one region fails, without a manual failover step. You need to recommend a Cosmos DB configuration.

**What should you recommend?**
- A. A single write region with read replicas in the other regions
- B. Multi-region writes enabled on the account, with a conflict-resolution policy
- C. Periodic backups copied to the other regions
- D. Strong consistency with a single write region

### Q65

A company stores 40 TB of blobs in an Azure storage account. A security incident must not be able to permanently destroy the data: the company wants periodic, vaulted backups stored separately from the source account, kept for 90 days, and restorable to the source account or a new account. You need to recommend a solution.

**What should you recommend?**
- A. An Azure Backup Backup vault with a blob backup policy for the storage account
- B. Blob versioning and container soft delete only
- C. Object replication to a second storage account in the same region
- D. A CanNotDelete lock on the storage account

### Q66

A company has a 4 TB file share on an on-premises Windows Server 2022. Users must keep accessing files from the local server at LAN speed. If the office loses power or connectivity for several days, the same files must remain accessible from Azure during the outage. The company wants the on-premises footprint reduced by keeping only recently used files locally. You need to recommend a solution.

**What should you recommend?**
- A. Azure Files with private endpoint, mounted directly by every user over the internet
- B. Azure File Sync with an Azure file share cloud endpoint, a sync group, the on-premises server registered with server endpoint and cloud tiering enabled
- C. Azure Backup of the file server to a Recovery Services vault
- D. Azure Blob Storage with AzCopy synchronization

### Q67

A business-critical Azure SQL Database in the General Purpose tier must survive the failure of a single availability zone inside its region with no data loss and automatic recovery. The database is not replicated to another region. You need to recommend a configuration.

**What should you recommend?**
- A. Enable zone redundancy for the database (or move to a tier that is zone-redundant by default)
- B. Configure an auto-failover group to a second region
- C. Increase the backup retention period to 35 days
- D. Enable long-term retention
---

## Domain 4 — Design infrastructure solutions (Q68–Q100)

### Q68

A company runs a .NET Framework 4.8 web application on IIS in its datacenter. The application uses Windows authentication and reads configuration from web.config. The company wants to move to a managed platform with minimal code changes and minimal administrative effort, while keeping the option to deploy a staging instance with the same settings and swap it into production without downtime. You need to recommend a compute service.

**What should you recommend?**
- A. Azure Virtual Machines running IIS
- B. Azure Container Instances
- C. Azure Functions on the Consumption plan
- D. Azure App Service (Windows) with deployment slots

### Q69

A research company runs a nightly Monte Carlo simulation that requires thousands of CPU cores for about three hours. The job is made of thousands of independent tasks, runs only after market close, and can tolerate individual nodes being interrupted. Cost is the main constraint. The company does not want to manage a long-running cluster. You need to recommend a compute solution.

**What should you recommend?**
- A. Azure Kubernetes Service with a dedicated GPU node pool
- B. Azure Functions on the Premium plan with one always-ready instance
- C. A single large Azure VM with Premium SSD disks
- D. Azure Batch pools that use low-priority (spot) compute nodes with an autoscale formula

### Q70

An application uploads product images to Blob Storage infrequently. Each upload must trigger an image-resizing task that runs for two to four minutes. The workload is sporadic, latency of up to one minute during cold starts is acceptable, and the company wants to pay only when the task executes. You need to recommend a compute and trigger design.

**What should you recommend?**
- A. Azure Functions on the Consumption plan triggered by an Event Grid blob-created event
- B. Azure Functions on the Premium plan with two always-ready instances, triggered by a timer every minute
- C. An Azure Batch pool with a fixed number of dedicated nodes
- D. A WebJob on a Standard App Service plan that runs continuously

### Q71

A company deploys Azure Functions that process messages from a queue. The functions must access an Azure SQL Managed Instance on a private virtual network, must never incur cold-start delays, and must run continuously during business hours with predictable scaling. You need to recommend a hosting plan.

**What should you recommend?**
- A. Consumption plan
- B. Flex Consumption plan
- C. Premium plan with a minimum instance count and virtual network integration
- D. Free App Service plan

### Q72

A platform team needs to run 40 microservices in containers. Several services use custom Kubernetes operators and custom resource definitions. The team requires full access to the Kubernetes API, multiple node pools with different VM sizes (including GPU nodes), and workload isolation between teams. You need to recommend a container platform.

**What should you recommend?**
- A. Azure Container Instances
- B. Azure Container Apps
- C. Azure Kubernetes Service (AKS)
- D. Azure App Service for Containers

### Q73

An online retailer is decomposing a monolith into containerized microservices. The services must scale to zero when idle, scale automatically based on queue length, support revisions with traffic splitting for canary releases, and optionally use Dapr for service-to-service communication. The team does not want to manage Kubernetes clusters or nodes. You need to recommend a container solution.

**What should you recommend?**
- A. Azure Container Apps
- B. Azure Kubernetes Service with cluster autoscaler
- C. Azure Container Instances
- D. Virtual Machine Scale Sets running Docker

### Q74

A company receives a batch of 200 independent documents every night at 02:00. Each document is processed by the same small container image, takes about 90 seconds, and does not need coordination with the other jobs. The jobs can be restarted if interrupted, and the company wants per-second billing with no orchestration platform. You need to recommend a compute solution.

**What should you recommend?**
- A. Azure Container Registry tasks
- B. Azure App Service with 200 deployment slots
- C. Azure Kubernetes Service with three nodes
- D. Azure Container Instances

### Q75

A team has an existing containerized ASP.NET Core web application. The team wants to host it as a PaaS web app with custom domains and TLS, autoscaling, deployment slots for zero-downtime releases, and integrated authentication. It does not need Kubernetes APIs. You need to recommend a hosting option.

**What should you recommend?**
- A. Azure App Service Web App for Containers
- B. Azure Container Instances in a virtual network
- C. Azure Kubernetes Service with an ingress controller
- D. Azure Functions on the Consumption plan

### Q76

A company must run a workload on single-tenant physical servers in an Azure datacenter to satisfy licensing and compliance requirements. It needs to bring its own Windows Server licenses and Windows Server 2012 R2 images, and it must know that no other customer's VMs share the hardware. You need to recommend an Azure compute option.

**What should you recommend?**
- A. Azure Virtual Machines in an availability set
- B. Azure App Service Premium v3
- C. Azure Kubernetes Service with dedicated node pools
- D. Azure Dedicated Host

### Q77

A payment service publishes order messages to a queue. Requirements: messages for the same customer must be processed in the exact order they were sent; duplicate messages must be detected; a message that repeatedly fails processing must be moved to a separate queue for manual investigation; and the processor must be able to receive and complete a batch of messages transactionally. You need to recommend a messaging service.

**What should you recommend?**
- A. Azure Queue Storage
- B. Azure Event Grid custom topics
- C. Azure Event Hubs with a single partition
- D. Azure Service Bus queues with sessions, duplicate detection, and dead-lettering

### Q78

A telemetry platform ingests 100,000 events per second from 50,000 devices. Five independent downstream consumers each need to read the full stream at their own pace and be able to replay the last three days of data. Events for a device must be processed in order. You need to recommend a data ingestion service.

**What should you recommend?**
- A. Azure Event Hubs with consumer groups, a device ID partition key, and multi-day retention
- B. Azure Service Bus queues with sessions
- C. Azure Queue Storage
- D. Azure Event Grid with a system topic

### Q79

Three independent services must each react within seconds whenever a new blob is added to a storage account. The services must not poll the storage account, and each service must receive its own copy of the event. You need to recommend an event-routing solution.

**What should you recommend?**
- A. An Azure Functions timer trigger that checks for new blobs every 30 seconds
- B. An Event Hubs namespace with three consumer groups
- C. A Service Bus queue that the three services read from
- D. An Event Grid system topic for the storage account with three event subscriptions

### Q80

A web tier must hand off incoming jobs to a worker tier. The volume is about 50,000 messages per day, each under 32 KB. Ordering and transactions are not required. The company already has a Standard general-purpose v2 storage account and wants the lowest-cost decoupling option with minimal new services. You need to recommend a queuing technology.

**What should you recommend?**
- A. Azure Queue Storage
- B. Azure Service Bus Premium
- C. Azure Event Hubs Dedicated
- D. Azure Relay Hybrid Connections

### Q81

A company exposes 25 internal APIs to partners. It needs per-partner rate limits and quotas, subscription keys for developers, JWT validation at the gateway, response caching, request transformation, and a developer portal where partners can discover APIs. The backends must not be modified. You need to recommend a service.

**What should you recommend?**
- A. Azure Front Door Standard
- B. Azure Application Gateway with WAF
- C. Azure API Management
- D. Azure Load Balancer with inbound NAT rules

### Q82

A company is moving static settings out of source code for a fleet of .NET and Java apps. The apps need environment-specific values (labels), feature flags that can be toggled without redeploying, and references to secrets that live in Key Vault. Developers must not be able to read secret values from the configuration store. You need to recommend a service.

**What should you recommend?**
- A. Azure App Configuration with labels, feature flags, and Key Vault references
- B. Azure Key Vault to store all non-secret settings and flags
- C. Environment variables in App Service deployment slots
- D. Azure Table Storage

### Q83

A web application runs on six Virtual Machines behind a load balancer. All six instances must share user session state and must access a real-time ranked leaderboard implemented with sorted sets. The cache must persist data and survive the failure of a cache node, and it must be reachable from the VNet. You need to recommend a caching solution.

**What should you recommend?**
- A. An in-memory cache on each VM with sticky sessions
- B. Azure Managed Redis (or Azure Cache for Redis) with a VNet and a replicated tier
- C. Azure Front Door caching
- D. Azure Blob Storage

### Q84

A platform team deploys 30 Azure resources for each application environment by using Bicep files. Audit findings show that staff make out-of-band portal changes, and that some resources are accidentally deleted outside the deployment. The team wants deployments that deny changes outside the stack and protect deployed resources from deletion, while remaining idempotent. You need to recommend a feature.

**What should you recommend?**
- A. Bicep files deployed with Azure Resource Manager in Complete mode
- B. Deployment Stacks with deny-settings and deletion protection
- C. Export the deployment as an ARM template and redeploy monthly
- D. Template Specs with a CanNotDelete lock on the resource group

### Q85

An online bank runs its web app on App Service in East US and West Europe. Both regions serve traffic. Users must be routed to the closest healthy region, requests for `/api/*` must go to a separate API app, every request must pass a WAF with Microsoft-managed rules, and traffic must fail over automatically if a region fails. The bank wants the fewest components to operate and needs private connectivity to the origin apps.

**What should you recommend?**
- A. Azure Front Door Premium with a WAF policy and a route for `/api/*`
- B. Azure Traffic Manager with performance routing to an Application Gateway in each region
- C. One Application Gateway in East US with both regions in its backend pool
- D. A Standard Load Balancer with a cross-region public frontend

### Q86

A regional web application runs on VM Scale Sets in two separate server pools. Requests must be routed by URL path: `/images/*` to the image pool and `/video/*` to the video pool. TLS must terminate at the gateway, and a WAF with managed rules must inspect requests. The solution must be located in a single region inside the company's VNet. You need to recommend a load-balancing solution.

**What should you recommend?**
- A. Azure Application Gateway v2 with path-based routing and WAF
- B. Azure Front Door Standard
- C. Azure Load Balancer with two frontend IP addresses
- D. Azure Traffic Manager with priority routing

### Q87

A three-tier application runs SQL Server Always On availability groups on Azure VMs. The SQL listener must accept connections only from the application subnet on TCP port 1433, and clients must always be routed to the current primary replica. You need to recommend a load-balancing solution.

**What should you recommend?**
- A. A public Azure Standard Load Balancer with a floating IP rule and a health probe
- B. An internal Azure Standard Load Balancer with a floating IP (direct server return) rule and a health probe
- C. Azure Application Gateway with a multi-site listener
- D. Azure Traffic Manager with performance routing

### Q88

A company exposes a custom TCP service on port 9000 from two Azure regions. Clients resolve a DNS name and must be directed to the healthy endpoint with the lowest latency. Endpoints include Azure VMs and an on-premises server. The solution must not terminate TLS or inspect application data. You need to recommend a traffic-routing solution.

**What should you recommend?**
- A. Azure Front Door
- B. Azure Application Gateway
- C. Azure Traffic Manager with performance routing and health probes
- D. A public Standard Load Balancer

### Q89

VMs in a subnet make many outbound calls to external APIs through a public Standard Load Balancer. Some connections fail with SNAT port exhaustion. The platform team wants outbound internet access for the subnet with dynamic, scalable source NAT, no inbound exposure for the VMs, and no manual port allocation per VM. You need to recommend a solution.

**What should you recommend?**
- A. Add more public frontend IP addresses and outbound rules to the load balancer
- B. Assign a Standard public IP address to every VM
- C. Associate a NAT Gateway with the subnet
- D. Deploy Azure Application Gateway and route all egress through it

### Q90

An application runs on VMs in a specific subnet of a VNet and accesses a storage account in the same region. The storage account must accept traffic only from that subnet. The company does not need a private IP address for the storage account, wants no extra cost, and wants traffic to use the Microsoft backbone instead of the internet. You need to recommend a network restriction.

**What should you recommend?**
- A. A private endpoint for the storage account with a private DNS zone
- B. A service endpoint for Microsoft.Storage on the subnet, plus a storage firewall rule allowing that subnet
- C. A site-to-site VPN between the VNet and the storage account
- D. An NSG on the subnet that denies traffic to the storage service tag

### Q91

Compliance requires that an Azure SQL Managed Instance and a storage account have no public endpoints. They must be accessed over private IP addresses from Azure VNets and from on-premises networks connected by ExpressRoute. Name resolution must work for both Azure and on-premises clients. You need to recommend a connectivity solution.

**What should you recommend?**
- A. Service endpoints on every subnet
- B. Private endpoints in a VNet for the storage account, a Virtual Network link to the appropriate Private DNS zones, DNS forwarding for on-premises clients, and public network access disabled
- C. Azure Firewall with application rules
- D. An ExpressRoute Microsoft peering connection with route filters

### Q92

A hub VNet contains an Azure Firewall. Two spoke VNets are peered to the hub. A VM in Spoke1 must reach a VM in Spoke2, and all traffic between spokes must pass through the Azure Firewall for inspection. No VNet-to-VNet peering exists between the spokes. You need to recommend the configuration required on the spoke subnets.

**What should you recommend?**
- A. A user-defined route on each spoke subnet that sends the other spoke's address space to the firewall's private IP, plus peering settings that allow forwarded traffic and IP forwarding enabled on the firewall
- B. A service endpoint for the other spoke on both subnets
- C. Enabling gateway transit on the spoke peerings
- D. A route with next hop Internet on both spoke subnets

### Q93

A company must connect its on-premises datacenter to Azure with dedicated private connectivity. The workload needs deterministic latency, 10 Gbps of bandwidth, and an enterprise SLA, and traffic must not traverse the public internet. Connectivity must be operational within four to six weeks. You need to recommend the primary connectivity option.

**What should you recommend?**
- A. An Azure ExpressRoute circuit through a connectivity provider
- B. A Site-to-Site VPN Gateway over the internet
- C. Azure Bastion
- D. A point-to-site VPN for each user

### Q94

A small branch office needs encrypted connectivity to an Azure VNet within the next three days. The office has a standard internet connection and a firewall that supports IPsec. The company wants the lowest-cost option and expects to use ExpressRoute for its main offices later. You need to recommend a connectivity solution for the branch office.

**What should you recommend?**
- A. An ExpressRoute circuit for the branch office
- B. A Site-to-Site VPN connection using a VPN Gateway and a local network gateway
- C. Azure Virtual WAN secured hub with ExpressRoute
- D. A point-to-site VPN with certificates for every computer in the branch

### Q95

Administrators must connect to 30 Azure VMs by using RDP and SSH. None of the VMs may have public IP addresses, and the company will not allow inbound RDP or SSH ports from the internet to the VMs. Administrators should use a browser over HTTPS from any device. You need to recommend a solution.

**What should you recommend?**
- A. Azure Bastion deployed to a dedicated AzureBastionSubnet in each VNet that contains VMs
- B. A jumpbox VM with a public IP address and an NSG that allows RDP from the administrators' home IPs
- C. Just-in-time VM access that opens port 3389 to each administrator's current public IP
- D. Azure Firewall DNAT rules for port 3389 and 22 on each VM

### Q96

An application subnet must be blocked from reaching the internet outbound, except that it must be allowed to reach Azure Storage over the Microsoft backbone. The company does not want to deploy firewalls or virtual appliances, and it wants the lowest-cost, simplest solution. You need to recommend a network control configuration.

**What should you recommend?**
- A. An NSG on the application subnet with an outbound rule allowing the Storage service tag and a higher-priority outbound rule denying Internet, combined with a Storage service endpoint on the subnet
- B. An Azure Firewall in a hub VNet with FQDN rules for blob storage
- C. A user-defined route with next hop VirtualAppliance to a third-party NVA
- D. A private endpoint for storage and no outbound rules

### Q97

A company must transfer 250 TB of archived engineering files from its datacenter to Azure Blob Storage. The available internet link is 50 Mbps and is heavily used during business hours. The migration must finish within two weeks, and the data must be encrypted at rest in Azure. You need to recommend a data transfer solution.

**What should you recommend?**
- A. AzCopy over the existing 50 Mbps link, running continuously
- B. Azure Data Box, shipped to the datacenter and then returned to Microsoft for upload to Azure
- C. Azure File Sync with cloud tiering
- D. A point-to-site VPN for the engineering team

### Q98

A company is migrating a 6 TB SQL Server 2019 database to Azure SQL Managed Instance. The business allows a cutover downtime of only a few minutes. The database must remain fully operational on-premises until cutover, with changes continuously replicated to the managed instance. You need to recommend the migration mechanism.

**What should you recommend?**
- A. Export a BACPAC file and import it during the maintenance window
- B. Azure SQL Managed Instance link for continuous replication, followed by a short cutover
- C. Azure Site Recovery replication of the SQL Server VM
- D. Azure Data Box to copy the database backup files, then restore them during cutover

### Q99

A company is moving 60 on-premises application servers to Azure within eight weeks because its datacenter lease expires. The applications are not being modernized this year. The company wants the fastest, lowest-risk migration path with minimal changes to the applications. You need to recommend a migration strategy.

**What should you recommend?**
- A. Rehost the servers to Azure virtual machines by using Azure Migrate
- B. Refactor the applications into microservices and containers before moving
- C. Replatform every application to a PaaS service
- D. Retain the applications on-premises and retire the servers

### Q100

A company plans to migrate 15 on-premises ASP.NET and Java web applications to Azure App Service. Before migrating, it must assess whether the apps can move without code changes and detect unsupported dependencies. The company wants a guided migration with minimal effort. You need to recommend the migration tool.

**What should you recommend?**
- A. Azure Migrate: Server Migration
- B. Azure Database Migration Service
- C. Azure Migrate App Service migration tooling (App Service Migration Assistant / Azure Migrate web app assessment and migration)
- D. Azure Site Recovery

---

## Part 2 — Gap-Fill, Multi-Format & Case Study (Q101–Q125)

### Domain 1 Gap-Fill (Q101–Q105)

### Q101

A company has Microsoft Entra ID P2 licenses for all 5,000 employees. Security requires that any sign-in detected as high-risk (such as from an anonymous IP or impossible travel) must automatically require MFA before access is granted, and any user account flagged as high-risk must be forced to perform a secure password change. You need to recommend a solution with minimal administrative effort.

**What should you recommend?**
- A. Configure Azure Monitor activity log alerts to notify administrators when suspicious sign-ins occur
- B. Configure Microsoft Entra ID Protection sign-in risk and user risk policies in Conditional Access
- C. Require all users to re-register MFA every 24 hours using Conditional Access sign-in frequency
- D. Deploy a custom Log Analytics KQL query that disables user accounts via a Logic App

### Q102

A security team needs to capture IP traffic flow metadata across 12 virtual networks for lateral movement analysis and Traffic Analytics visualization. The solution must use Microsoft's current supported flow-logging mechanism and avoid deprecated features. You need to recommend a logging solution.

**What should you recommend?**
- A. Enable NSG flow logs on every subnet's network security group and send them to Log Analytics
- B. Enable Virtual Network (VNet) flow logs via Azure Network Watcher, store them in an Azure Storage account, and enable Traffic Analytics
- C. Enable Azure Bastion diagnostic logs on all 12 virtual networks
- D. Deploy network virtual appliances in every subnet to capture packet headers

### Q103

A company manages 300 Windows and Linux VMs across Azure and on-premises (via Azure Arc). Different teams need Windows Security Events sent to Microsoft Sentinel and IIS/Syslog performance counters sent to a separate central Log Analytics workspace. The solution must use the current supported monitoring agent and avoid legacy agents. You need to recommend a collection architecture.

**What should you recommend?**
- A. Install the Log Analytics agent (MMA) on all VMs and configure workspace-level data sources
- B. Install the Azure Monitor Agent (AMA) on all VMs and create Data Collection Rules (DCRs) targeting each destination
- C. Enable Azure Diagnostics extension (WAD/LAD) and forward logs through Event Hubs
- D. Configure Activity Log diagnostic settings at the subscription level

### Q104

An enterprise needs continuous visibility into its security posture across 20 Azure subscriptions, including a quantified security score, prioritized misconfiguration remediation, and compliance tracking against PCI-DSS and ISO 27001. You need to recommend a governance and security posture solution.

**What should you recommend?**
- A. Azure Advisor Security recommendations only
- B. Microsoft Defender for Cloud (Cloud Security Posture Management and Regulatory Compliance standards)
- C. Azure Policy with only the Audit effect on resource tags
- D. Microsoft Entra Access Reviews

### Q105 (Choose two)

A data governance team must discover, classify, and label sensitive customer data (PII and credit card numbers) across Azure Data Lake Storage Gen2, Azure SQL Database, and Amazon S3, and provide a searchable business glossary for data analysts. **Which two capabilities or components should you recommend?** *(Choose two.)*

- A. Microsoft Purview Data Map and Unified Catalog for automated scanning, classification, and glossary
- B. Microsoft Purview Information Protection sensitivity labels applied to discovered assets
- C. Azure Policy Modify tasks on storage accounts
- D. Azure Key Vault Managed HSM
- E. Azure Network Watcher Connection Monitor

---

### Domain 2 Gap-Fill (Q106–Q110)

### Q106

A data engineering team is building a big data analytics lake on Azure. Workloads using Apache Spark and Azure Databricks require atomic directory renames, hierarchical directory structures, and fine-grained POSIX-style Access Control Lists (ACLs) at the folder and file level in addition to Azure RBAC. You need to recommend a storage solution.

**What should you recommend?**
- A. Standard GPv2 storage account with flat Blob Storage (hierarchical namespace disabled)
- B. Azure Data Lake Storage Gen2 (Standard GPv2 storage account with hierarchical namespace enabled)
- C. Azure Table Storage
- D. Azure Queue Storage

### Q107

A gaming company is designing a Cosmos DB for NoSQL container to store player telemetry events (100,000 events/sec at peak, near-zero overnight, average item size 4 KB). Queries always filter by `playerId`, and there are millions of distinct players. The team wants to avoid hot partitions and minimize cost during idle hours without manual scaling. You need to recommend the partition key and throughput model.

**What should you recommend?**
- A. Partition key `/eventDate` with Provisioned throughput
- B. Partition key `/playerId` with Autoscale provisioned throughput
- C. Partition key `/gameRegion` (5 values) with Serverless throughput
- D. Partition key `/playerId` with Strong consistency

### Q108

A company is migrating an on-premises PostgreSQL 16 application that uses vector similarity search (`pgvector`) and requires zone-redundant high availability, automated backups, and minimal operational overhead. You need to recommend a database service.

**What should you recommend?**
- A. PostgreSQL installed on two Azure VMs with manual streaming replication
- B. Azure Database for PostgreSQL Flexible Server with zone-redundant HA
- C. Azure SQL Database General Purpose
- D. Azure Cosmos DB for Table

### Q109

An organization wants a unified SaaS analytics platform where data engineers, data scientists, and Power BI analysts work from a single copy of Parquet/Delta data in OneLake—eliminating separate ETL copies between a data lake, Spark, a T-SQL warehouse, and Power BI import models. You need to recommend a platform.

**What should you recommend?**
- A. Azure Data Box + Azure File Sync
- B. Microsoft Fabric (OneLake, Lakehouse/Warehouse, and Power BI DirectLake)
- C. Azure SQL Managed Instance + Azure Cache for Redis
- D. Azure Batch + Azure Table Storage

### Q110

Analysts need to run ad-hoc T-SQL queries directly over 5 TB of Parquet files stored in Azure Data Lake Storage Gen2 a few times per week. They must pay only per TB of data processed, with zero provisioned cluster cost when idle. You need to recommend a query engine.

**What should you recommend?**
- A. Azure Synapse Analytics dedicated SQL pool
- B. Azure Synapse Analytics serverless SQL pool
- C. Azure SQL Database Business Critical
- D. Azure HDInsight Hadoop cluster running 24/7

---

### Domain 3 Gap-Fill (Q111–Q114)

### Q111

An architecture consists of an Azure App Service Web App (SLA 99.95%) calling an Azure SQL Database (SLA 99.99%) synchronously in a single region. Management asks if deploying the Web App and SQL Database in an active-active dual-region setup (with Azure Front Door, SLA 99.99%, routing to both independent regional stacks) improves or lowers the composite availability compared to the single-region serial stack. **What is the approximate composite SLA of the single-region serial stack?**

- A. 99.99% (determined by the highest component)
- B. 99.94% ($0.9995 \times 0.9999 \approx 0.9994$)
- C. 99.99995% (determined by parallel redundancy)
- D. 99.95% (determined by the lowest component)

### Q112

A company has 40 on-premises Hyper-V VMs and 5 SQL Server instances that must be backed up to Azure with application-consistent snapshots, granular item recovery, and a local disk cache for fast recent restores before vaulting to Azure. You need to recommend an on-premises backup component.

**What should you recommend?**
- A. Microsoft Azure Recovery Services (MARS) agent installed on the Hyper-V hosts
- B. Microsoft Azure Backup Server (MABS) connected to an Azure Recovery Services vault
- C. AzCopy scheduled via Windows Task Scheduler to Blob Storage
- D. Azure Backup vault for Blobs

### Q113

A platform team runs stateful workloads on Azure Kubernetes Service (AKS) using Azure Disks as persistent volumes. Compliance requires daily backups of both Kubernetes cluster state (deployments, configmaps) and persistent volume snapshots, stored in a Backup vault and restorable to another AKS cluster. You need to recommend a solution.

**What should you recommend?**
- A. Azure Site Recovery Azure-to-Azure on the underlying VMSS nodes
- B. Azure Backup for AKS using the Backup extension and a Backup vault
- C. Blob soft delete on the AKS node resource group
- D. Container Insights in Azure Monitor

### Q114 (Yes/No — Does this meet the goal?)

A financial application uses Azure SQL Database Business Critical in East US. Business requirements state that **in the event of a complete East US regional outage, the application must fail over to West US with zero data loss (RPO = 0) and unchanged connection strings**.

**Proposed solution:** Configure an Azure SQL auto-failover group between East US and West US and point the application to the failover group read-write listener endpoint.

**Does this solution meet the goal?**
- A. Yes
- B. No

---

### Domain 4 Gap-Fill (Q115–Q120)

### Q115

A central networking team manages 50 spoke VNets across 18 subscriptions connected to a central hub VNet. The team needs to automate hub-and-spoke topology creation and enforce mandatory security rules (blocking high-risk ports like 22/3389 from the internet) that **cannot be overridden** by spoke subscription owners' NSGs. You need to recommend a service.

**What should you recommend?**
- A. Manual VNet peering + NSGs in each spoke resource group
- B. Azure Virtual Network Manager (AVNM) with connectivity configurations and Security Admin Rules
- C. Azure Traffic Manager with priority routing
- D. Azure Bastion Standard in one spoke VNet

### Q116

A team is building an event-driven Python API and queue processor on Azure Functions. It must connect privately to an Azure SQL Database over a VNet, scale to zero when idle to minimize cost, and keep 2 warm instances for the HTTP trigger to avoid cold starts. You need to recommend a hosting plan.

**What should you recommend?**
- A. Azure Functions Consumption plan (classic)
- B. Azure Functions Flex Consumption plan with VNet integration and always-ready HTTP instances
- C. Azure App Service Free (F1) tier
- D. Azure Batch low-priority pool

### Q117

An integration team needs a low-code workflow engine with 400+ built-in connectors (SAP, Salesforce, ServiceNow, SQL) that runs inside a VNet for private backend access, supports both stateful and stateless workflows, and deploys as a single-tenant resource via CI/CD. You need to recommend a service.

**What should you recommend?**
- A. Azure Logic Apps Consumption (multi-tenant)
- B. Azure Logic Apps Standard (single-tenant) with VNet integration
- C. Azure Durable Functions without connectors
- D. Azure Data Factory mapping data flows

### Q118

A global microservices team runs AKS clusters in East US and West Europe. Both clusters must pull container images locally with low latency, and the container registry must block public internet access using private endpoints. You need to recommend a registry tier and configuration.

**What should you recommend?**
- A. Azure Container Registry Basic tier
- B. Azure Container Registry Standard tier
- C. Azure Container Registry Premium tier with geo-replication and Private Link (private endpoints)
- D. Docker Hub public repository

### Q119

A retail enterprise has 80 branch offices across North America and Europe, 12 Azure VNets across 3 regions, and both ExpressRoute circuits and Site-to-Site VPNs. Branches must communicate with each other and with Azure VNets (any-to-any) through a managed global transit hub with integrated Azure Firewall security. You need to recommend a networking architecture.

**What should you recommend?**
- A. Point-to-Site VPN from every branch to every VNet
- B. Azure Virtual WAN with secured virtual hubs
- C. Manual full-mesh VNet peering without gateways
- D. Azure Application Gateway v2 in each branch

### Q120 (Ordering / Drag-and-drop)

You are configuring private, hybrid DNS resolution so that **on-premises clients over ExpressRoute** can resolve the private IP of an Azure Storage account that uses a **Private Endpoint** (`privatelink.blob.core.windows.net`) without deploying custom DNS forwarder VMs.

**Put the following four steps in the correct dependency order:**
1. Deploy an **Azure DNS Private Resolver** with an inbound endpoint in the hub VNet.
2. Create a **Private Endpoint** for the Storage account and disable public network access.
3. Link the **`privatelink.blob.core.windows.net` Private DNS zone** to the hub VNet.
4. Configure **conditional forwarding** on the on-premises DNS servers for `blob.core.windows.net` to the DNS Private Resolver's inbound endpoint IP.

- A. 2 → 3 → 1 → 4
- B. 4 → 1 → 3 → 2
- C. 1 → 4 → 2 → 3
- D. 3 → 4 → 2 → 1

---

### Case Study 1 — Fabrikam Global Retail (Q121–Q125)

**Company Overview**
Fabrikam Global Retail operates an e-commerce platform and 120 physical stores across North America and Europe. It is migrating from on-premises datacenters to Azure.

**Existing Environment**
- **Identity:** On-premises AD DS (`fabrikam.local`). Company policy strictly prohibits storing password hashes in the cloud.
- **Applications:** A customer-facing e-commerce web app (HTTP/HTTPS, REST APIs, Redis session state) and an internal store-inventory SQL Server 2019 database using SQL Server Agent jobs.
- **Data:** Product images and 10-year financial audit PDFs (must be WORM-immutable, rarely read after 90 days).

**Planned Changes & Requirements**
1. **R1 (Identity):** Employees must sign in with corporate AD DS credentials; no password hashes in Entra ID. Customers must self-register with email or Google accounts.
2. **R2 (Data & Protection):** Migrate the inventory SQL database with SQL Agent jobs and **no OS patching**. Store 10-year audit PDFs at lowest cost with WORM immutability.
3. **R3 (Continuity):** The e-commerce web tier must be active-active across East US and West Europe, survive a full region outage with automatic traffic failover, and mitigate volumetric L3/L4 DDoS attacks on public IPs.
4. **R4 (Governance):** All current and future Azure subscriptions must enforce allowed regions (`eastus`, `westeurope`) and require a `CostCenter` tag.

---

### Q121 (Case Study 1)

You need to satisfy **R1** (employees with no password hashes in cloud; customers self-registering with email/Google). **What should you recommend?**

- A. Password Hash Synchronization (PHS) for employees; Microsoft Entra B2B guests for customers
- B. Pass-through Authentication (PTA) for employees; Microsoft Entra External ID (external tenant) for customers
- C. AD FS for customers; Microsoft Entra Domain Services for employees
- D. Cloud Sync with PHS for employees; AD DS local accounts for customers

### Q122 (Case Study 1 — Yes/No)

To satisfy **R2** (SQL Agent jobs + no OS patching), an architect proposes migrating the store-inventory database to **Azure SQL Database General Purpose**.

**Does this solution meet the goal?**
- A. Yes
- B. No

### Q123 (Case Study 1)

To satisfy **R2** for the 10-year financial audit PDFs at lowest cost with WORM immutability, **what should you recommend?**

- A. Azure Blob Storage with lifecycle management to Archive tier after 90 days and a time-based retention immutability policy
- B. Azure Files Premium with a ReadOnly resource lock
- C. Azure Blob Storage Hot tier with GRS and no immutability policy
- D. Azure Managed Disks (Ultra Disk) snapshots

### Q124 (Case Study 1)

To satisfy **R3** (active-active global HTTP e-commerce across East US and West Europe with automatic regional failover and L7 WAF), **which global entry point should you recommend?**

- A. Azure Load Balancer (Standard)
- B. Azure Application Gateway v2 in East US only
- C. Azure Front Door Premium with WAF and health probes
- D. Azure Bastion

### Q125 (Case Study 1 — Choose two)

To satisfy **R4** (enforce allowed regions and `CostCenter` tag across all current and future subscriptions) and **R3** (volumetric L3/L4 DDoS protection on public IPs), **which two services should you include?** *(Choose two.)*

- A. Azure Policy initiative assigned at the root Management Group scope
- B. Azure DDoS Protection (Network Protection or IP Protection)
- C. Azure Policy assigned manually per resource group
- D. Azure Advisor Cost recommendations
- E. Azure Traffic Manager

# 01 — AWS → Azure Translation Table

**Use on:** Day 1 (seed it) and every following day (add rows as you learn them).
**Purpose:** convert what you already know from AWS SAA into Azure answers, and flag where the reflex is wrong.

## Service map

| AWS | Azure equivalent | Gotcha the exam exploits |
|-----|------------------|--------------------------|
| IAM users / roles / policies | Microsoft Entra ID (identities) + Azure RBAC (resource permissions) | Two separate systems; Entra directory roles ≠ Azure RBAC roles |
| IAM SCPs / AWS Organizations | Management groups + Azure Policy | Policy evaluates resources; effects include deny, audit, append, modify, deployIfNotExists |
| IAM Identity Center (SSO) | Entra ID enterprise apps / SSO, Conditional Access | External ID for customers/partners; B2B vs B2C |
| KMS / Secrets Manager / ACM | Key Vault (keys, secrets, certificates); Managed HSM for dedicated FIPS 140-2/3 L3 | RBAC vs legacy access policies; Key Vault references avoid secrets in config |
| VPC, subnets, route tables | VNet, subnets, system routes + UDR | Peering is non-transitive; hub-spoke transit needs Firewall/NVA + UDR |
| Security groups / NACLs | NSGs + Azure Firewall (FQDN, threat intel, DNAT) | NSGs are stateful; effective rules = NSG on NIC + NSG on subnet |
| Internet Gateway / NAT Gateway | Public IP + NAT Gateway (or Azure Firewall egress) | Standard LB outbound rules are legacy; NAT Gateway is the outbound default |
| ALB / NLB | Application Gateway (L7) / Load Balancer (L4) | Plus Front Door (global L7) and Traffic Manager (global DNS) |
| CloudFront / Route 53 | Front Door + Azure DNS + Traffic Manager | Traffic Manager is DNS-only; Front Door is a proxy with WAF/caching |
| Direct Connect / Site-to-Site VPN | ExpressRoute / VPN Gateway (or Virtual WAN) | ExpressRoute is not encrypted by default; VPN is the cheap failover |
| VPC endpoints (gateway/interface) | Service Endpoints / Private Endpoints (+ Private DNS) | Service Endpoint keeps the public endpoint; Private Endpoint needs DNS |
| S3 (storage classes, lifecycle) | Blob Storage (Hot/Cool/Cold/Archive, lifecycle) | Archive rehydration hours + early deletion penalty |
| EFS / FSx (Windows) | Azure Files / Azure NetApp Files (+ Azure File Sync) | Identity-based SMB auth needs AD DS / Entra DS / Entra Kerberos |
| EBS / instance store | Managed Disks (Premium SSD, Premium SSD v2, Ultra) | Host caching vs disk tier; zone redundancy of disks |
| RDS / Aurora | Azure SQL family (DB, MI, VM), PostgreSQL/MySQL Flexible Server | SQL DB vs Managed Instance vs SQL on VM; failover groups |
| DynamoDB | Cosmos DB (NoSQL API) | Consistency levels, RU/s, partition key, multi-region writes |
| ElastiCache | Azure Managed Redis / Azure Cache for Redis | Enterprise tiers for active-active geo-replication |
| Lambda | Azure Functions (Consumption, Flex Consumption, Premium) | Cold starts → Premium; long/stateful → Durable Functions |
| ECS / Fargate | Azure Container Apps (or ACI for one-off containers) | AKS when full Kubernetes control is required |
| EKS | AKS | Node pools, CNI, upgrade control, cluster autoscaler |
| SQS / SNS | Queue Storage or Service Bus queues / Service Bus topics | Ordering, filters, transactions, DLQ → Service Bus |
| EventBridge / Kinesis | Event Grid / Event Hubs | Discrete events vs high-volume partitioned streams |
| Step Functions | Logic Apps / Durable Functions | 400+ connectors → Logic Apps; code-first orchestrations → Durable Functions |
| API Gateway | API Management | Policies, products/subscriptions, self-hosted gateway |
| AppConfig / Parameter Store | App Configuration + Key Vault references | Labels per environment, feature flags |
| CloudWatch / X-Ray | Azure Monitor + Application Insights + Log Analytics | Metrics vs logs; diagnostic settings destinations |
| CloudTrail | Activity Log (export to Log Analytics/Storage) | Activity log retention is limited; export for long-term |
| CloudFormation / CDK | ARM templates / Bicep / Deployment Stacks | Deployment Stacks add lifecycle + deny outside changes |
| AWS Backup / Elastic Disaster Recovery | Azure Backup / Azure Site Recovery | Vault type differs by workload; immutability + soft delete |
| AWS Well-Architected / MAP | Microsoft CAF + Azure Well-Architected Framework | CAF phases; landing zones before migration; 6 Rs |
| Savings Plans / RIs / BYOL | Reservations / Savings Plans / Azure Hybrid Benefit | AHB is the Windows Server / SQL Server licensing lever |
| GuardDuty / Security Hub / Config | Microsoft Defender for Cloud | Secure score, regulatory compliance, recommendations |

## The five Azure reflexes that differ from AWS

1. **"Who are you?" ≠ "What can you do?"** — Entra ID authenticates; Azure RBAC authorizes Azure resources.
2. **Guardrails are inherited from the top** — management group → subscription → RG → resource; Azure Policy denies/appends/modifies at any scope above.
3. **Hybrid identity is a design decision** — PHS vs PTA vs federation; Cloud Sync vs Connect Sync; Entra Domain Services for legacy LDAP/Kerberos.
4. **Cost is often a licensing or tier question** — Azure Hybrid Benefit, DTU vs vCore, serverless auto-pause, Blob Archive, Basic vs Standard/Premium SKUs.
5. **The load balancer is a family, not one service** — Front Door, Application Gateway, Traffic Manager, Load Balancer (+ service built-ins).

## Add your own rows

| AWS | Azure | Gotcha |
|-----|-------|--------|
|  |  |  |
|  |  |  |
|  |  |  |

> Sources: Microsoft Learn AZ-305 study guide; Azure product documentation. Service names change — verify current names on Microsoft Learn.

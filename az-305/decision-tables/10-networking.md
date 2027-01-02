# 10 — Networking

**Day 10 · Domain 4:** Internet connectivity · on-premises connectivity · network performance · network security · load balancing and routing.

## 1. Load balancing: pick the right service

| Service | Layer | Scope | Protocol | Key capabilities | Use when |
|---------|-------|-------|----------|------------------|----------|
| **Azure Front Door** | L7 | Global | HTTP(S) | Anycast, latency-based routing, caching, WAF, TLS offload, URL rewrite, health probes, Private Link origins (Premium) | Global HTTP(S) app across regions, CDN + WAF + failover |
| **Application Gateway** | L7 | Regional | HTTP(S), WebSocket | Path/host routing, TLS termination & end-to-end TLS, WAF, autoscale, zone redundancy, VNet internal/external, rewrite/header rules | Regional web apps, path-based routing, WAF inside a VNet |
| **Traffic Manager** | DNS (L7-ish) | Global | Any (via DNS) | Priority, weighted, performance, geographic, multivalue, subnet routing; endpoint health probes | Global failover/routing for non-HTTP or non-proxyable endpoints; DNS-level steering |
| **Azure Load Balancer** | L4 | Regional | TCP/UDP | Public/internal, Standard SKU zone-redundant, health probes, HA ports, floating IP | VM/VMSS tiers, non-HTTP protocols, internal app tiers, SQL Always On listener |
| **Service built-ins** | varies | varies | HTTP(S) | App Service/Functions built-in LB and autoscale; AKS ingress (e.g., Application Gateway for Containers) | You already chose the PaaS |

**Reading the stem**
- "Global HTTP(S), cache static content, WAF, fail over between two regions" → **Front Door**.
- "Regional web app, path-based routing, TLS termination inside a VNet" → **Application Gateway**.
- "Direct users to the nearest healthy endpoint using DNS; endpoints include on-prem and other clouds" → **Traffic Manager**.
- "Internal L4 load balancing for database/VM tiers" → **Internal Load Balancer**.
- "Non-HTTP (e.g., SQL on port 1433) across regions" → Traffic Manager or active geo-replication, not Front Door.
- Combination: Front Door (global) → Application Gateway (regional, WAF/VNet) → Load Balancer (L4 tier) is a common answer.

## 2. Private access to PaaS: Service Endpoint vs Private Endpoint

| Factor | Service Endpoint | Private Endpoint (Private Link) |
|--------|------------------|--------------------------------|
| Where the traffic goes | From subnet to service over Microsoft backbone; service keeps its public IP | Private IP from a VNet subnet to the service (NIC with private IP) |
| Public exposure | Service still reachable publicly unless firewall denies | Public access can be disabled entirely |
| DNS | No DNS change (uses service public name) | Needs **Private DNS zone** (`privatelink.*`) linked to the VNet, or custom DNS forwarding |
| Cost | No extra charge | Hourly per endpoint + data processed |
| Direction | Subnet → service | Any VNet/on-prem (via VPN/ER) → service |
| Common exam signal | "Restrict Storage to a specific subnet, lowest cost" | "No public internet exposure", "on-prem must access over private IP", "DB not reachable from internet" |

**NSG rules for Private Endpoints:** NSG applies on the subnet where the private endpoint lives (and nsg support for private endpoints); remember network policies may need enabling on the subnet for private endpoints.

## 3. Hybrid connectivity: VPN vs ExpressRoute vs Virtual WAN

| Factor | Site-to-Site VPN | ExpressRoute | Virtual WAN |
|--------|------------------|--------------|-------------|
| Path | Public internet | Dedicated private circuit via connectivity provider | Managed hub-and-spoke for VPN/ER/peering |
| SLA / bandwidth | Lower cost, internet-dependent bandwidth | Guaranteed bandwidth, higher SLA, deterministic latency | Combines both into managed hubs |
| Encryption | IPsec/IKE by default | Not encrypted by default; use ExpressRoute Direct/MACsec or IPsec over ER | Depends on underlying |
| Setup effort | Hours, no provider | Weeks/months, carrier coordination | Managed; branches connect to hubs |
| Address space | Uses local network gateway | Uses peering (private/Microsoft) + gateway | Hub address spaces, many branch links |
| Pick when | Quick, budget, backup for ER | High bandwidth, predictable, compliance, main connectivity | Many branches/sites, any-to-any, global transit, secured hubs with Azure Firewall |

**Decision phrases**
- "Must be encrypted in transit, lowest cost, quick to set up" → **Site-to-Site VPN**.
- "Deterministic latency, dedicated bandwidth, not encrypted by default but requires encryption" → **ExpressRoute** + IPsec over ER / MACsec.
- "Active-active high availability for on-prem connectivity" → two gateways/two connections; ExpressRoute + VPN as failover.
- "Point-to-site for remote laptops" → VPN Gateway with Entra ID/certificate/RADIUS auth (or Global Secure Access/Virtual WAN P2S).
- "Transit between 50 branch offices and 20 VNets globally" → **Virtual WAN**.
- "Dynamic routing with a firewall NVA in a VNet" → Azure Route Server.

## 4. Routing & topology

| Requirement | Design |
|-------------|--------|
| Non-overlapping? Plan VNets/subnets with non-overlapping IP ranges | Peering cannot be updated → plan address space |
| Spoke VNets must reach each other | Spoke-to-spoke via **Azure Firewall/NVA in hub** + UDRs (peering is non-transitive) |
| Share VPN/ER gateway from hub to spokes | **Gateway transit** on hub peering; use remote gateway on spokes |
| Force all internet egress through firewall | **UDR** 0.0.0.0/0 → virtual appliance (firewall private IP) + allow forwarding; firewall SNAT |
| Inspect on-prem ↔ Azure traffic | Route on-prem subnets via UDR to firewall in hub; BGP propagation from gateway |
| Presence of asymmetric routing | Ensure return path symmetric; use UDR with both directions or route server |
| Name resolution across hub-spoke and on-prem | Private DNS zones linked to VNets; **Azure DNS Private Resolver** (inbound/outbound endpoints) + forwarding rules |
| DNS for internet/private zones | Azure DNS public zones; Azure Private DNS zones; don't confuse with custom DNS servers on VNet |

**System routes vs UDR vs BGP:** system routes are default; UDR overrides system routes (but not 0.0.0.0/0 to internet by default? it does override via next hop); BGP routes learned from VPN/ER gateway/Virtual WAN propagate and can be overridden by UDR. Service tags can be used in UDRs and NSGs.

## 5. Network security: which control?

| Requirement | Control |
|-------------|---------|
| Allow/deny traffic by IP/port/protocol within a subnet | **NSG** (stateful; inbound + outbound; default rules; priority 100–4096) |
| Group VMs by role and reference in NSG rules | **Application Security Group (ASG)** |
| Inspect outbound FQDN / threat intel / DNAT / centralized egress | **Azure Firewall** (Standard/Premium; Premium adds IDPS/TLS inspection/URL filtering) |
| Block SQL injection / OWASP attacks at the edge | **WAF** on Front Door or Application Gateway (OWASP managed rules, custom rules, bot protection) |
| DDoS protection beyond platform | **Azure DDoS Protection** (**Network Protection** for VNets/up to 100 public IPs vs **IP Protection** per-IP; adaptive tuning, attack telemetry, cost protection) |
| Multi-VNet topology & mandatory org rules | **Azure Virtual Network Manager (AVNM)** (hub-and-spoke/mesh at scale + **Security Admin Rules** evaluated before NSGs) |
| No public IP on VMs; browser RDP/SSH | **Azure Bastion** |
| Admin access without opening ports, per-VM | Defender for Cloud **JIT VM access** |
| Enforce TLS and certificate standards for in-flight traffic | App Gateway/Front Door TLS policy + end-to-end TLS; API Management |
| Limit egress to Microsoft service tags only | NSG service tags / Azure Firewall rules / service endpoints |
| Block a compromised IP in NSG but it has many rules | Service tags / ASGs / Firewall Manager; check effective security rules |

**NSG note:** rules evaluated by priority within inbound/outbound after default rules; subnet NSG and NIC NSG both apply (effective rules = union, most restrictive wins). NSG is stateful: return traffic of an allowed connection is allowed automatically.

## 6. Performance levers

| Need | Lever |
|------|-------|
| Lower latency from many regions | Front Door anycast + point of presence; Traffic Manager performance routing |
| Higher VPN/ER throughput | Gateway SKUs (zone-redundant, high-performance), ExpressRoute FastPath, multiple connections |
| Accelerated VM networking | Accelerated networking; proximity placement groups (same datacenter, not zone-aware) |
| Cache static content | Front Door caching / CDN |
| Isolate big-data/analytics network | Azure NetApp Files, InfiniBand HPC SKUs, placement groups |
| Reduce cross-region traffic | Co-locate compute/data in a region; Private Link; replication for reads (eventual consistency acceptable?) |

## 7. One-line answers

- **Global HTTP, 2 regions, WAF, caching** → Front Door.
- **No public exposure for a storage account** → Private endpoint + Private DNS zone (+ disable public network access).
- **Force all internet egress through Azure Firewall while subnets are in spokes** → UDR 0.0.0.0/0 → firewall private IP in hub + peering + allow forwarding.
- **Encrypt ExpressRoute traffic** → IPsec over ExpressRoute or ExpressRoute Direct + MACsec.
- **Internal SQL listener + two VMs** → Internal Standard Load Balancer + floating IP + Always On.

## Add your own rows

| Requirement | Answer | Why |
|-------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — Azure load balancing options / decision tree, Application Gateway, Front Door, Traffic Manager, Load Balancer, Private Link, Service Endpoints, ExpressRoute, VPN Gateway, Virtual WAN, Azure Firewall, UDR docs.

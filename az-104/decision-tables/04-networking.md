# 04 — Virtual Networking (AZ-104)

**Days 7–8 · Domain 4 (15–20%):** VNets and subnets · peering · public IPs · UDRs · troubleshoot connectivity · NSGs and ASGs · effective security rules · Bastion · service endpoints · private endpoints · DNS and load balancing.

## 1. VNet and subnet essentials

| Concept | Fact |
|---------|------|
| Address space | Private RFC1918 or public; cannot overlap with peered VNets or on-prem if connected |
| Reserved per subnet | **5 addresses**: first 4 (network, gateway, two DNS) + last (broadcast). A /24 gives 251 usable IPs |
| Minimum subnet | /29 is the smallest practical IPv4 subnet (Azure reserves 5) |
| Subnet delegation | Allows PaaS services (e.g., App Service Environment, Container Apps, SQL MI) to use the subnet |
| Service endpoints | Enabled on the subnet; restrict PaaS to this subnet |
| Private endpoints | Private IP in a subnet for a PaaS resource; needs Private DNS; can be placed in a dedicated subnet |
| DNS servers | Azure-provided (168.63.129.16) or custom DNS servers set at VNet level |

## 2. NSG rules and effective security

| Item | Detail |
|------|--------|
| Rule fields | Name, priority (100–4096, lower = evaluated first), source/destination (IP, service tag, ASG), protocol, port(s), direction (Inbound/Outbound), action (Allow/Deny) |
| Default inbound rules | 65000 Allow VNet→VNet; 65001 Allow Azure Load Balancer; 65500 Deny all |
| Default outbound rules | 65000 Allow VNet→VNet; 65001 Allow Internet; 65500 Deny all |
| Stateful | Return traffic for an allowed flow is automatically allowed |
| Where attached | Subnet and/or NIC; both apply for a VM (effective rules = combination, evaluated by priority) |
| Service tags | Internet, VirtualNetwork, AzureLoadBalancer, Storage, Sql, AzureCloud, etc. — use instead of IPs |
| ASG | Application Security Groups group NICs/VMs by role; reference ASG as source/destination in NSG rules |
| Effective security rules | Portal → VM/NIC → Effective security rules (or Network Watcher) shows combined NSG rules |
| Evaluation | First matching priority wins; if no match, default rule 65500 deny |

**Classic exam scenarios**
- Web tier accepts 443 from Internet only; app tier accepts only from web ASG; db tier accepts 1433 only from app ASG.
- "Traffic between VMs works even though NSG denies?" → check which NSG applies where; default VNet allow; NSG can't block Azure Load Balancer health probes unless port blocked and default 65001 rule removed/overridden.
- "VM can't be reached from internet" → check NSG on subnet and NIC, public IP, guest firewall, route table.
- NSGs can't block traffic from the Azure Fabric (DHCP, DNS gateway) — that's expected.

## 3. Peering

| Fact | Detail |
|------|--------|
| Types | Regional VNet peering and Global VNet peering (different regions) |
| Requirements | Non-overlapping address spaces; you can't add/remove address space later while peered (sync needed) |
| Options | Allow virtual network access; Allow forwarded traffic; Allow gateway transit (hub); Use remote gateways (spoke) |
| Transit | **Non-transitive**: A↔B and B↔C peering does NOT let A reach C. Use hub firewall/NVA with UDRs or Virtual WAN hub for transit |
| Gateway sharing | Hub VNet with VPN/ER gateway + gateway transit → spokes with "use remote gateways" share the gateway |
| Pricing | Ingress free; egress across peering charged |

## 4. Public IP addresses

| SKU | Facts |
|-----|-------|
| **Standard** | Static assignment only; zone-redundant or zonal or regional; **secure by default** (inbound blocked until NSG allows); required for Standard Load Balancer; supports 3 availability zones |
| **Basic** | Dynamic or static; open by default; being retired — don't choose for new designs |
| IPv6 | Dual-stack supported; IPv6 addresses are public by default; IPv6 not supported in all SKUs |

**Trap:** SKUs must match between Load Balancer and its public IP (Standard LB → Standard public IP).

## 5. User-defined routes (UDR)

| Next-hop type | Meaning |
|---------------|---------|
| **VirtualNetworkGateway** | Route via VPN/ExpressRoute gateway |
| **VirtualNetwork** | Stay in the VNet |
| **Internet** | Default internet path |
| **VirtualAppliance** | Send to an NVA/firewall private IP (enable IP forwarding on the NVA) |
| **None** | Drop the traffic |

- Route selection: longest prefix match first; if equal, **UDR > BGP > system route**.
- UDRs override system routes (e.g., force 0.0.0.0/0 to firewall for egress inspection).
- Force traffic to an NVA: route table on subnet, UDR to NVA private IP; NVA NIC needs **IP forwarding** enabled and the NVA itself must allow/forward.
- Symmetric routing matters: if inbound goes via firewall, outbound must too, or return traffic gets dropped.

## 6. Name resolution (DNS)

| Need | Service |
|------|---------|
| Host a public domain for your app | **Azure DNS public zone** + record sets (A, AAAA, CNAME, MX, TXT, SRV, NS, SOA, CAA, PTR) |
| Point a custom domain at App Service/LB without a static IP (apex record) | **Alias record** to the Azure resource (A/AAAA/CNAME alias) |
| Resolve private endpoint names inside VNet | **Azure Private DNS zone** linked to VNet (e.g., `privatelink.blob.core.windows.net`) |
| Auto-register VM IPs in private DNS | Private DNS zone + VNet link with auto-registration |
| Resolve Azure private names from on-prem and vice versa | **Azure DNS Private Resolver** (inbound/outbound endpoints + forwarding rules) or custom DNS servers |
| Custom DNS servers in a VNet | Set VNet DNS servers; make sure they can resolve Azure/private names |

## 7. Azure Bastion

| Fact | Detail |
|------|--------|
| What it does | Managed browser-based RDP/SSH over TLS (HTTPS 443); VMs need **no public IP** |
| Subnet | Dedicated `AzureBastionSubnet` — **/26 or larger** (at least /26) in the same VNet |
| SKUs | Basic, Standard (host scaling, custom ports, shareable links, peering support), Premium (private-only deployments, session recording) |
| Needs | NSG rules on Bastion subnet for 443 inbound from Internet, 443 to Internet? and 22/3389 to VNet (if NSG applied) — Bastion can connect to VMs by private IP |
| Contrast | Just-in-Time VM access (Defender for Cloud) opens NSG temporarily for the user's IP — different from Bastion |

## 8. Service endpoints vs private endpoints

| Factor | Service Endpoint | Private Endpoint |
|--------|------------------|------------------|
| Configuration | Enable on subnet; add VNet/subnet rule in PaaS firewall | Create private endpoint in subnet for the PaaS resource; link a **Private DNS zone** |
| Traffic path | Over Microsoft backbone to the service's public endpoint | Private IP inside VNet |
| Public exposure | Service still has public endpoint | Can set public network access = Disabled |
| Cost | Free | Hourly per endpoint + data |
| Use when | Restrict to a subnet cheaply | Regulatory/zero-public-exposure, on-prem access via VPN/ER, granular private access |
| NSG | Applies to subnet normally | NSGs apply to private endpoints when private endpoint network policies are enabled on the subnet |

**Trap:** creating a private endpoint alone doesn't make `mystorage.blob.core.windows.net` resolve privately — you need the Private DNS zone linked to the VNet (or custom DNS forwarding).

## 9. Load balancing: LB vs App Gateway vs Front Door vs Traffic Manager

| Service | Layer | Scope | Protocol | Key features / use |
|---------|-------|-------|----------|--------------------|
| **Azure Load Balancer** | L4 | Regional | TCP/UDP | Public or internal; Standard SKU (zone-redundant, secure by default, HA ports, outbound rules, HTTPS probes); backend pools (VMs/VMSS/NIC IPs); health probes; load-balancing rules; session persistence (None/Client IP/Client IP and protocol); floating IP; **no TLS termination or L7 routing** |
| **Application Gateway** | L7 | Regional | HTTP(S), WebSocket | URL path/host-based routing, TLS termination/end-to-end, WAF, cookie affinity, autoscaling (v2), zone redundancy, internal or public |
| **Front Door** | L7 | Global | HTTP(S) | Anycast, latency-based routing, caching, WAF, failover across regions, TLS offload |
| **Traffic Manager** | DNS | Global | Any | DNS routing methods: priority, weighted, performance, geographic, multivalue, subnet; no proxy/TLS termination; health probes |

**Signals**
- "Internal load balancing on port 1433 for SQL AG; floating IP" → Standard Load Balancer (internal) + floating IP.
- "Same URL, route /images to one pool and /video to another, terminate TLS" → Application Gateway.
- "Global web app across two regions with failover and WAF" → Front Door.
- "Route users to nearest healthy region by DNS; endpoints in Azure and on-prem" → Traffic Manager.
- "Non-HTTP protocol across regions" → Traffic Manager (or geo-replication), not Front Door.

### Load balancer components & troubleshooting

| Component | Notes |
|-----------|-------|
| Frontend IP | Public (Standard public IP) or private (internal LB) |
| Backend pool | VMs, VMSS, NIC IPs; update on scale |
| Health probe | TCP, HTTP, HTTPS (Standard); if probe fails, instance removed from rotation — check NSG/guest firewall allows probe port from AzureLoadBalancer service tag |
| Load-balancing rule | Frontend IP + port + protocol → backend pool + port; floating IP for HA; session persistence; idle timeout |
| Inbound NAT rule | Forward a port on the frontend to a specific backend VM port (e.g., RDP to one VM behind a public LB) |
| Outbound rule | Standard LB SNAT for internet egress; prefer **NAT Gateway** for outbound |

## 10. Network Watcher & troubleshooting tools

| Tool | Use |
|------|-----|
| **IP flow verify** | Tests whether a packet to/from a VM is allowed/allowed and which NSG rule decided |
| **Next hop** | Check the route/next-hop type for a destination |
| **Effective security rules** | Combined NSG rules for a VM/NIC |
| **Connection troubleshoot** | One-time connectivity test (VM to endpoint, TCP/ICMP) with point of failure (NSG, route, DNS?) |
| **Connection Monitor** | Continuous connectivity monitoring with alerts; supports VM-to-VM, VM-to-endpoint, on-prem via Arc |
| **Packet capture** | Capture network traffic on a VM (via extension) |
| **Topology** | Visualize VNet resources and relationships |
| **NSG diagnostic** | Trace NSG rule evaluation for a flow |
| **Network Watcher** | Regional service; enable per region; most tools live here |

## 11. VPN & ExpressRoute quick recall (admin level)

| Item | Key facts |
|------|-----------|
| Site-to-Site VPN | VPN Gateway (in a GatewaySubnet) + local network gateway + connection; IPsec/IKE; SKUs (Basic/VpnGw1–5, zone-redundant variants); route-based recommended; active-active for HA; BGP optional |
| Point-to-Site VPN | Certificate, Entra ID, or RADIUS auth; address pool; Azure VPN Client; protocol IKEv2/SSTP/OpenVPN |
| GatewaySubnet | Name must be exactly `GatewaySubnet` — required for both VPN and ExpressRoute gateways |
| ExpressRoute | Private circuit + ExpressRoute gateway in GatewaySubnet; private/Microsoft peering; not encrypted by default |
| Coexistence | ExpressRoute + VPN gateway can coexist for failover in the same VNet? (needs separate gateway instances/SKUs; classic design: ER primary, VPN backup) |
| Virtual WAN | Managed hub-and-spoke for VPN/ER/peering; secured virtual hubs |

## 12. Quick "pick one" drill

| Scenario | Answer |
|----------|--------|
| Only allow RDP/SSH to VMs from the Azure portal over 443, no public IPs | Azure Bastion |
| Block a single IP from reaching a subnet while allowing the rest | NSG inbound Deny rule with higher priority (lower number) |
| Force all outbound traffic from a subnet through a firewall VM | UDR 0.0.0.0/0 → VirtualAppliance (firewall private IP) + IP forwarding enabled |
| Restrict a storage account to one subnet without private IPs or extra cost | Service endpoint + storage firewall rule |
| Storage account must be unreachable from the internet, accessed from on-prem over VPN | Private endpoint + Private DNS + disable public network access |
| Same web app served from two regions with the lowest latency and health-based failover | Azure Front Door |
| Internal app tier needs port 8080 load balanced across 4 VMs | Internal Standard Load Balancer |
| You need to know why a VM's outbound packet is dropped | IP flow verify / Next hop |

## Add your own rows

| Requirement | Answer | Why |
|-------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — Azure virtual network concepts, NSGs, VNet peering, public IP SKUs, UDR, Azure DNS, Private Link, Bastion, Load Balancer, Application Gateway, Traffic Manager, Front Door, Network Watcher, VPN Gateway, ExpressRoute docs. Verify current service limits/SKU features.

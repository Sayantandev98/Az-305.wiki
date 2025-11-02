# Azure Networking - Complete
---

## 📋 Reference by Category

### **1. CORE INFRASTRUCTURE**

**Virtual Networks (VNets)**
- Your private network in Azure (RFC 1918: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16)
- Contains subnets, CIDR planning is critical
- **When:** Every Azure resource needs one
- **Key:** Plan non-overlapping address spaces (consider on-prem, peerings, future growth)

**Subnets**
- Subdivisions of VNets
- Each gets its own NSG and route table
- Reserved IPs: first 4 + last 1 in each subnet
- **Special subnets:** GatewaySubnet, AzureFirewallSubnet, AzureBastionSubnet

**Network Interfaces (NICs)**
- Attach VMs to subnets
- Can have multiple IP configs (private + public)
- Apply NSGs here or at subnet level
- **Troubleshooting:** Check effective routes and effective NSG rules here

**Peerings**
- Connect VNets (same region or global)
- Low latency, Microsoft backbone, no gateway needed
- **NOT transitive** (Hub-Spoke requires gateway transit or NVA)
- **Cost:** Ingress/egress charges for cross-region

---

### **2. ROUTING & TRAFFIC CONTROL**

**Route Tables (User-Defined Routes - UDRs)**
- Override Azure's default system routes
- Force traffic through firewall/NVA
- Common: `0.0.0.0/0` → firewall private IP
- **Associate with:** Subnets (not NICs directly)

**NAT Gateways**
- Outbound internet connectivity for private subnets
- Prevents SNAT port exhaustion
- Up to 64,000 simultaneous connections per IP
- **Use when:** You need consistent outbound IP or high connection count

**Network Watcher**
- Diagnostic toolkit
  - **IP Flow Verify:** Is traffic allowed/denied?
  - **Next Hop:** Where is traffic going?
  - **Packet Capture:** On specific VMs
  - **Connection Monitor:** End-to-end latency/availability
  - **Topology:** Visual map of resources
- **Enable once per region per subscription**

**Traffic Collectors**
- Part of Network Watcher
- Aggregates NSG Flow Logs v2
- Powers Traffic Analytics
- **Use for:** Security analysis, compliance, optimization

---

### **3. SECURITY**

**Network Security Groups (NSGs)**
- Stateful firewall rules (5-tuple: src IP, src port, dst IP, dst port, protocol)
- Default rules: allow VNet-to-VNet, deny Internet inbound
- **Service Tags:** `Internet`, `VirtualNetwork`, `AzureLoadBalancer`, `Storage.EastUS`
- **Application Security Groups (ASGs):** Group VMs logically instead of IPs
- **Best practice:** Deny by default, explicit allow

**Azure Firewall**
- Fully managed, stateful firewall as a service
- Lives in AzureFirewallSubnet (/26 minimum)
- **Standard:** Network/Application/DNAT rules, Threat Intel
- **Premium:** TLS inspection, IDPS, URL filtering, web categories
- **Forced tunneling:** Route internet traffic to on-prem
- **Cost:** ~$1/hr + $0.016/GB processed

**DDoS Protection Plans**
- **Basic:** Free, automatic L3/L4 protection
- **Standard:** $2,944/mo, adaptive tuning, mitigation reports, WAF integration
- **Attach to VNets** with public IPs
- **Cost analysis:** Break-even at ~30 public IPs

---

### **4. LOAD BALANCING**

**Load Balancers**
- Layer 4 (TCP/UDP)
- **Basic (retired):** Use Standard
- **Standard:** 
  - Zone redundant
  - Multiple frontend IPs
  - HA Ports (all ports)
  - Outbound rules (SNAT)
- **Types:** Public (internet) or Internal (VNet)
- **Health probes:** HTTP, HTTPS, TCP
- **Use when:** Non-HTTP apps, AKS, HA pairs

**Application Gateways**
- Layer 7 (HTTP/HTTPS)
- **Features:**
  - Path/host-based routing
  - SSL offload & end-to-end TLS
  - Web Application Firewall (WAF)
  - Autoscaling (v2)
  - Private Link support
- **v2 SKUs:** Standard_v2, WAF_v2 (preferred)
- **Use when:** Web apps needing WAF, URL routing, cookie affinity

**Comparison:**
| Feature | Load Balancer | App Gateway | Front Door |
|---------|--------------|-------------|------------|
| Layer | 4 | 7 | 7 |
| Protocol | TCP/UDP | HTTP(S) | HTTP(S) |
| Scope | Regional | Regional | Global |
| WAF | No | Yes | Yes |
| SSL offload | No | Yes | Yes |
| Price | Low | Medium | High |

---

### **5. HYBRID CONNECTIVITY**

**Virtual Network Gateways**
- Two types: **VPN** or **ExpressRoute**
- Lives in GatewaySubnet (/27 or larger recommended)
- **VPN SKUs:** Basic, VpnGw1-5, VpnGw1AZ-5AZ (zone-redundant)
  - Max throughput: up to 10 Gbps (VpnGw5)
  - BGP support (not on Basic)
- **ExpressRoute SKUs:** Standard, Premium, ErGw1-3AZ
  - Premium: global reach, more routes, geo-redundant
- **Active-active:** Two tunnels for HA

**Local Network Gateways**
- Represents on-premises VPN device
- Define: public IP + on-prem address spaces
- Used with VPN Gateway for Site-to-Site

**Connections**
- Links gateways to:
  - Local network gateway (S2S VPN)
  - Another VNet gateway (VNet-to-VNet)
  - ExpressRoute circuit
- Specify shared key (VPN) or authorization key (ER)

**ExpressRoute Circuits**
- Private connection via connectivity provider
- **Peering types:**
  - Private: Access VNets
  - Microsoft: Access M365, Dynamics, Azure PaaS public IPs
- **SKUs:** Local, Standard, Premium
- **Bandwidth:** 50 Mbps - 100 Gbps
- **Cost:** Port fee + data transfer (unlimited or metered)

**Virtual WANs**
- Managed hub-and-spoke networking
- **Use when:** 
  - 10+ branch sites
  - SD-WAN integration (Cisco, VMware, etc.)
  - Global transit architecture
- **Hubs:** Managed by Microsoft, built-in routing
- **Types:** Basic (VPN only), Standard (VPN + ER + Azure Firewall)

---

### **6. DNS**

**DNS Zones (Public)**
- Host your domain's public DNS records
- Nameservers: ns1-1.azure-dns.com, etc.
- **Use:** Delegate your domain to Azure DNS

**Private DNS Zones**
- Internal name resolution within VNets
- Auto-registration for VMs (optional)
- **Link to VNets** for resolution
- **Use:** Private endpoints, internal apps

**DNS Private Resolvers**
- Managed DNS forwarder with endpoints
- **Inbound:** On-prem queries Azure DNS
- **Outbound:** Azure queries on-prem DNS (conditional forwarding)
- **Replaces:** Custom DNS VMs
- **Cost:** $0.50/hr per endpoint + queries

---

### **7. PRIVATE ACCESS**

**Private Link / Private Endpoints**
- Access PaaS over private IP (no public internet)
- Supported: Storage, SQL, CosmosDB, Key Vault, App Service, etc.
- **Private Endpoint:**
  - Creates NIC in your subnet
  - Private DNS zone (privatelink.blob.core.windows.net)
- **Private Link Service:** Expose your own app via Standard LB

**Key Steps:**
1. Create private endpoint in VNet
2. Create private DNS zone (`privatelink.<service>.windows.net`)
3. Link DNS zone to VNets
4. A record auto-created: `mystorageaccount.privatelink.blob.core.windows.net`

---

### **8. PUBLIC IPs**

**Public IP Addresses**
- **SKUs:** Basic (dynamic/static), Standard (static, zone-redundant)
- **Tiers:** Regional or Global (for cross-region LB)
- **Use:** VMs, LBs, App Gateways, VPN/ER Gateways, Firewalls
- **Standard required for:** Standard LB, NAT Gateway, zone-redundant scenarios

**Public IP Prefixes**
- Reserve contiguous block (/28 to /31)
- Simplifies firewall allow-listing
- Use with NAT Gateway or outbound rules
- **Cost:** Same as individual IPs

---

### **9. MONITORING**

**Azure Monitor**
- Centralized metrics and logs
- **Network-specific:**
  - Diagnostic logs: Firewall, App Gateway, NSG Flow Logs, VPN/ER
  - Metrics: Bandwidth, health probe status, SNAT ports
- **Log Analytics:** Query with KQL
- **Alerts:** Budget, availability, security

**NSG Flow Logs**
- Track all traffic allowed/denied by NSGs
- **v2:** Traffic Analytics (geo map, top talkers, malicious IPs)
- **Requires:** Storage account + Network Watcher
- **Retention:** Configure in storage

---

### **10. SPECIALTY**

**Mobile Networks**
- Azure Private 5G Core
- Deploy private cellular networks
- **Use case:** Manufacturing, logistics, remote sites
- **Ignore unless:** You have specific edge/5G requirements

---

## 🏗️ Common Architecture Patterns

### **Pattern 1: Hub-and-Spoke (Traditional)**
```
Hub VNet (10.0.0.0/16)
├─ AzureFirewallSubnet (10.0.1.0/26) → Azure Firewall
├─ GatewaySubnet (10.0.2.0/27) → VPN/ER Gateway
└─ AzureBastionSubnet (10.0.3.0/26) → Bastion

Spoke VNet 1 (10.1.0.0/16) ←peering→ Hub
Spoke VNet 2 (10.2.0.0/16) ←peering→ Hub

UDR in spokes: 0.0.0.0/0 → Firewall
```

**When:** Traditional enterprise, full control, <50 VNets

---

### **Pattern 2: Virtual WAN**
```
Virtual WAN (managed)
└─ Hub (per region, managed routing)
   ├─ VPN Gateway
   ├─ ExpressRoute Gateway
   ├─ Azure Firewall
   └─ Spoke VNets (connected)
```

**When:** Branch-heavy, SD-WAN, 50+ sites, global transit

---

### **Pattern 3: App Delivery Stack**
```
Internet
  ↓
Azure Front Door (global, WAF, CDN)
  ↓
Application Gateway (regional, WAF, path routing)
  ↓
Azure Firewall (egress control)
  ↓
Internal LB → Backend VMs/AKS
```

---

## ⚙️ Step-by-Step Common Tasks

### **Task: Connect On-Prem via VPN**
1. Create VNet with GatewaySubnet
2. Create Virtual Network Gateway (VPN type)
3. Create Local Network Gateway (on-prem IP + address spaces)
4. Create Connection (link gateways, set shared key)
5. Configure on-prem device (download config from portal)
6. Test with Network Watcher Connection Troubleshoot

### **Task: Enable Private Endpoint for Storage**
1. Create storage account
2. Create private endpoint → select storage, sub-resource (blob/file)
3. Create private DNS zone: `privatelink.blob.core.windows.net`
4. Link DNS zone to VNets
5. Disable public access on storage account
6. Test: `nslookup mystorageaccount.blob.core.windows.net` → should return 10.x.x.x

### **Task: Deploy Hub Firewall with Forced Tunneling**
1. Create hub VNet with AzureFirewallSubnet
2. Deploy Azure Firewall (Standard/Premium)
3. Create route table:
   - Route: `0.0.0.0/0` → Virtual Appliance (firewall private IP)
4. Associate route table with spoke subnets
5. Configure firewall rules (Network/Application)
6. Enable diagnostic logs → Log Analytics

---

## 💡 Decision Trees

### **Which Load Balancer?**
- **Non-HTTP app** → Load Balancer
- **HTTP with WAF** → Application Gateway
- **Multi-region HTTP** → Front Door → App Gateway
- **Internal microservices** → Internal Load Balancer or Service Mesh

### **VPN vs ExpressRoute?**
| Criterion | VPN | ExpressRoute |
|-----------|-----|--------------|
| Bandwidth | Up to 10 Gbps | Up to 100 Gbps |
| Latency | Internet-based | Predictable, low |
| Cost | Low (~$100-500/mo) | High ($500-20k+/mo) |
| Setup time | Hours | Weeks-months |
| SLA | 99.95% (VpnGw2+) | 99.95% (Premium) |
| **Use VPN if:** Budget-conscious, <1 Gbps, flexible | **Use ER if:** Mission-critical, >1 Gbps, compliance |

### **Custom Hub vs Virtual WAN?**
| Factor | Custom Hub | Virtual WAN |
|--------|------------|-------------|
| Control | Full | Limited |
| Complexity | High | Low |
| Branch sites | <10 | 10+ |
| SD-WAN integration | Manual | Native |
| Cost | Lower (DIY) | Higher (managed) |

---

## 🚨 Common Gotchas & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| Can't reach VM from internet | NSG blocks port | Add inbound rule for port (RDP=3389, SSH=22, HTTP=80) |
| Private endpoint doesn't resolve | DNS not configured | Create & link private DNS zone to VNet |
| SNAT port exhaustion | Too many outbound connections | Add NAT Gateway or Public IP Prefix |
| VNet peering traffic not flowing | No UDR or NSG blocks | Check effective routes & NSG rules on NICs |
| Gateway subnet too small | Insufficient space for gateway scale | Recreate with /27 or larger |
| Azure Firewall denies traffic | No application rule | Add rule or enable firewall logs to see denials |

---

## 🛠️ Quick CLI Commands

```bash
# Create VNet
az network vnet create -g MyRG -n MyVNet --address-prefix 10.0.0.0/16 \
  --subnet-name default --subnet-prefix 10.0.1.0/24

# Create NSG rule
az network nsg rule create -g MyRG --nsg-name MyNSG -n AllowHTTP \
  --priority 100 --direction Inbound --access Allow \
  --protocol Tcp --destination-port-range 80

# Create route table
az network route-table create -g MyRG -n MyRouteTable
az network route-table route create -g MyRG --route-table-name MyRouteTable \
  -n ToFirewall --address-prefix 0.0.0.0/0 --next-hop-type VirtualAppliance \
  --next-hop-ip-address 10.0.1.4

# Peer VNets
az network vnet peering create -g MyRG -n HubToSpoke \
  --vnet-name HubVNet --remote-vnet SpokeVNet --allow-forwarded-traffic

# Diagnose with Network Watcher
az network watcher test-ip-flow --vm MyVM -g MyRG \
  --direction Inbound --protocol TCP --local 10.0.1.4:80 --remote 1.2.3.4:12345
```

---
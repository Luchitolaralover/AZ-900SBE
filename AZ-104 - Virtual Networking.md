---
title: "AZ-104 - Virtual Networking"
date: 2026-04-23
tags:
  - az-104
  - domain-4
  - networking
  - vnet
  - nsg
  - dns
status: not-started
weight: 10-15%
difficulty: high
aliases:
  - Virtual Networking
  - Azure Networking
---

# Virtual Networking (10-15%)

> [!info] Dominio 4 del AZ-104
> VNets, subnets, NSGs, routing, DNS, VPN, ExpressRoute y load balancing.

## 1. Virtual Networks (VNets)

### Address Space
- Private IP ranges (RFC 1918):
  - `10.0.0.0/8`
  - `172.16.0.0/12`
  - `192.168.0.0/16`

### Subnets
- Minimum: `/29` (8 IPs)
- Azure reserves **5 IPs** por subnet:
  - `.0` Network address
  - `.1` Default gateway
  - `.2, .3` Azure DNS
  - `.255` Broadcast

> [!example] Create VNet
> ```bash
> az network vnet create \
>   --resource-group myRG \
>   --name myVNet \
>   --address-prefix 10.0.0.0/16 \
>   --subnet-name default \
>   --subnet-prefix 10.0.1.0/24
> ```

## 2. Network Security Groups (NSGs)

### Reglas de NSG

| Priority | Direction | Action | Protocol | Source | Destination | Port |
|----------|-----------|--------|----------|--------|-------------|------|
| 100 | Inbound | Allow | TCP | Internet | * | 80 |
| 110 | Inbound | Allow | TCP | Internet | * | 443 |
| 200 | Inbound | Deny | * | * | * | * |

**Default Rules:**
- **AllowVNetInBound** (65000): Traffic dentro de VNet
- **AllowAzureLoadBalancerInBound** (65001): Azure LB health probes
- **DenyAllInbound** (65500): Deny resto de inbound

> [!tip] NSG Best Practices
> - Use **service tags** (Internet, VirtualNetwork, AzureLoadBalancer)
> - Assign NSG a **subnet** en vez de NIC individual
> - Lower priority number = higher precedence

```bash
# Create NSG rule
az network nsg rule create \
  --resource-group myRG \
  --nsg-name myNSG \
  --name AllowHTTP \
  --priority 100 \
  --source-address-prefixes Internet \
  --destination-port-ranges 80 \
  --protocol Tcp \
  --access Allow
```

## 3. VNet Peering

Conecta VNets para comunicación privada.

### Tipos de Peering
- **VNet Peering**: Misma región
- **Global VNet Peering**: Cross-region

**Características:**
- Low latency, high bandwidth
- Tráfico permanece en Azure backbone
- No transitive routing (requires NVA o VPN Gateway)

```mermaid
graph LR
    A[VNet A] <-->|Peering| B[VNet B]
    B <-->|Peering| C[VNet C]
    A -.->|No direct| C
    
    style A fill:#007bff
    style B fill:#28a745
    style C fill:#dc3545
```

> [!warning] Transitive Routing
> Si VNet A peer con B, y B peer con C, A NO puede acceder C directamente.

```bash
az network vnet peering create \
  --resource-group myRG \
  --name AtoB \
  --vnet-name VNetA \
  --remote-vnet VNetB \
  --allow-vnet-access
```

## 4. Azure DNS

### Public DNS Zones
- Hosting de dominios públicos
- Name servers: `ns1-XX.azure-dns.com`

### Private DNS Zones
- Resolución DNS dentro de VNets
- Auto-registration de VMs

```bash
# Create private DNS zone
az network private-dns zone create \
  --resource-group myRG \
  --name contoso.internal

# Link to VNet
az network private-dns link vnet create \
  --resource-group myRG \
  --zone-name contoso.internal \
  --name myLink \
  --virtual-network myVNet \
  --registration-enabled true
```

## 5. Load Balancing

### Azure Load Balancer

#### SKUs
| Feature | Basic | Standard |
|---------|-------|----------|
| **Backend pool size** | 300 | 1000 |
| **Health probes** | HTTP, TCP | HTTP, HTTPS, TCP |
| **Availability Zones** | ❌ | ✅ |
| **SLA** | None | 99.99% |

#### Load Balancer Types
- **Public LB**: Internet-facing
- **Internal LB**: Private traffic within VNet

> [!example] Create Load Balancer
> ```bash
> az network lb create \
>   --resource-group myRG \
>   --name myLB \
>   --sku Standard \
>   --public-ip-address myPublicIP \
>   --frontend-ip-name myFrontEnd \
>   --backend-pool-name myBackEndPool
> ```

### Azure Application Gateway
- **Layer 7** load balancer (HTTP/HTTPS)
- URL-based routing
- SSL termination
- Web Application Firewall (WAF)

### Azure Traffic Manager
- **DNS-based** global load balancing
- Cross-region failover

**Routing Methods:**
- **Priority**: Failover
- **Weighted**: Traffic distribution
- **Performance**: Lowest latency
- **Geographic**: Compliance/latency
- **Multivalue**: Multiple IPs
- **Subnet**: Source IP-based

## 6. VPN Gateway

### Site-to-Site VPN
Conecta on-premises network a Azure VNet.

**Requirements:**
- VPN Gateway en Azure
- VPN device on-premises con public IP
- IPsec/IKE tunnel

### Point-to-Site VPN
Conecta client computers individuales a Azure VNet.

**Authentication:**
- Azure certificates
- Entra ID
- RADIUS

> [!example] Create VPN Gateway
> ```bash
> az network vnet-gateway create \
>   --resource-group myRG \
>   --name myVPNGateway \
>   --vnet myVNet \
>   --gateway-type Vpn \
>   --vpn-type RouteBased \
>   --sku VpnGw1 \
>   --public-ip-address myGatewayIP
> ```

### VPN Gateway SKUs

| SKU | Tunnels | Throughput | BGP |
|-----|---------|------------|-----|
| **Basic** | 10 | 100 Mbps | ❌ |
| **VpnGw1** | 30 | 650 Mbps | ✅ |
| **VpnGw2** | 30 | 1 Gbps | ✅ |
| **VpnGw3** | 30 | 1.25 Gbps | ✅ |

## 7. Azure ExpressRoute

Private connection a Azure (NO va por Internet).

**Benefits:**
- Predictable performance
- Lower latency
- Higher security
- Up to **100 Gbps**

### ExpressRoute Peering
- **Private peering**: Acceso a VNets
- **Microsoft peering**: Acceso a M365, Dynamics 365

```mermaid
graph LR
    A[On-Premises] -->|ExpressRoute| B[Microsoft Edge]
    B --> C[Azure VNets]
    B --> D[Microsoft 365]
    
    style A fill:#6c757d
    style B fill:#dc3545
    style C fill:#007bff
    style D fill:#28a745
```

## 8. User-Defined Routes (UDR)

Override default Azure routing.

```bash
az network route-table create \
  --resource-group myRG \
  --name myRouteTable

az network route-table route create \
  --resource-group myRG \
  --route-table-name myRouteTable \
  --name ToFirewall \
  --address-prefix 0.0.0.0/0 \
  --next-hop-type VirtualAppliance \
  --next-hop-ip-address 10.0.1.4
```

### Next Hop Types
- **VirtualAppliance**: NVA (firewall, router)
- **VirtualNetworkGateway**: VPN/ExpressRoute Gateway
- **Internet**: Default route
- **None**: Drop traffic

## 9. Service Endpoints & Private Link

### Service Endpoints
- Extiende VNet a Azure PaaS services
- Traffic permanece en Azure backbone
- Service-level security (no private IP)

### Private Link
- Asigna **private IP** al PaaS service
- Acceso via private endpoint
- Better security que Service Endpoints

| Feature | Service Endpoint | Private Link |
|---------|------------------|--------------|
| **Private IP** | ❌ | ✅ |
| **Cross-region** | ❌ | ✅ |
| **On-premises** | ❌ | ✅ |
| **Cost** | Free | Paid |

## 10. Network Watcher

Monitoring y diagnostics tool.

**Features:**
- **IP Flow Verify**: Check if NSG blocks traffic
- **Next Hop**: Troubleshoot routing
- **Connection Monitor**: End-to-end monitoring
- **Packet Capture**: Network trace
- **NSG Flow Logs**: Traffic analytics

```bash
# IP Flow Verify
az network watcher test-ip-flow \
  --resource-group myRG \
  --vm myVM \
  --direction Inbound \
  --protocol TCP \
  --local 10.0.1.4:80 \
  --remote 203.0.113.5:12345
```

## Labs Prácticos

### Lab 1: VNet y Subnets
1. Crear VNet con 3 subnets
2. Configurar NSG para web tier
3. Deploy VM en cada subnet
4. Test connectivity

### Lab 2: VNet Peering
1. Crear 2 VNets en diferentes regions
2. Configure Global VNet Peering
3. Test connectivity entre VMs
4. Verificar no-transitive routing

### Lab 3: VPN Gateway
1. Crear VPN Gateway
2. Configure Point-to-Site VPN
3. Conectar desde client
4. Acceder recursos privados

### Lab 4: Load Balancer
1. Crear Standard Load Balancer
2. Backend pool con 2 VMs
3. Health probe en port 80
4. Test load distribution

## Comandos Esenciales

### Azure CLI
```bash
# VNet
az network vnet create --name myVNet --address-prefix 10.0.0.0/16
az network vnet subnet create --vnet-name myVNet --name default --address-prefix 10.0.1.0/24

# NSG
az network nsg create --name myNSG
az network nsg rule create --nsg-name myNSG --name AllowHTTP --priority 100

# Peering
az network vnet peering create --name AtoB --vnet-name VNetA --remote-vnet VNetB

# Load Balancer
az network lb create --name myLB --sku Standard
az network lb probe create --lb-name myLB --name healthProbe --protocol tcp --port 80
```

## Preguntas de Examen Comunes

> [!question] Escenario 1
> VM en subnet A no puede comunicarse con VM en subnet B (mismo VNet).
> **Solución**: Check NSG rules en ambas subnets. Default debería permitir VNet-to-VNet.

> [!question] Escenario 2
> Necesitas conectar on-premises a Azure sin usar Internet.
> **Solución**: ExpressRoute para private connection.

> [!question] Escenario 3
> Storage account debe ser accesible solo desde VNet específica.
> **Solución**: Service Endpoint o Private Link en storage account.

## Checklist de Estudio

- [ ] Crear VNets con múltiples subnets
- [ ] Configurar NSG rules (allow/deny)
- [ ] Setup VNet Peering (same/cross region)
- [ ] Configurar Azure DNS zones
- [ ] Deploy Load Balancer con backend pool
- [ ] Crear VPN Gateway (S2S o P2S)
- [ ] Configurar UDRs
- [ ] Setup Service Endpoint
- [ ] Usar Network Watcher para troubleshooting

---

**Siguiente dominio**: [[AZ-104 - Monitoring and Maintenance]]
**Dominio anterior**: [[AZ-104 - Compute]]

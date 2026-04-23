---
title: "AZ-104 - Compute"
date: 2026-04-23
tags:
  - az-104
  - domain-3
  - compute
  - virtual-machines
  - containers
  - app-service
status: not-started
weight: 25-30%
difficulty: high
aliases:
  - Compute Resources
  - Azure VMs
---

# Compute (25-30%)

> [!info] Dominio 3 del AZ-104 - EL MÁS IMPORTANTE
> Virtual Machines, containers, App Service, scaling. El dominio con mayor peso en el examen.

## 1. Virtual Machines (VMs)

### VM Sizes y Series

| Series | Use Case | Example |
|--------|----------|---------|
| **B-series** | Burstable, low CPU | Dev/test |
| **D-series** | General purpose | Web servers |
| **E-series** | Memory optimized | Databases |
| **F-series** | Compute optimized | Batch processing |
| **N-series** | GPU | ML, rendering |

### Availability Options

#### Availability Sets
- Fault Domains (FD): Rack físico (max 3)
- Update Domains (UD): Planned maintenance (max 20)
- SLA: **99.95%**

```mermaid
graph TD
    A[Availability Set] --> B[FD 0]
    A --> C[FD 1]
    A --> D[FD 2]
    B --> E[UD 0: VM1]
    B --> F[UD 1: VM2]
    C --> G[UD 0: VM3]
    C --> H[UD 1: VM4]
```

#### Availability Zones
- Datacenters físicamente separados
- SLA: **99.99%**
- Mejor que Availability Sets

#### Virtual Machine Scale Sets (VMSS)
- Auto-scaling hasta **1000 instances**
- Load balancer integrado
- SLA: **99.95%** (single zone) / **99.99%** (multi-zone)

> [!example] Create VMSS
> ```bash
> az vmss create \
>   --resource-group myRG \
>   --name myVMSS \
>   --image Ubuntu2204 \
>   --instance-count 3 \
>   --vm-sku Standard_B2s \
>   --load-balancer myLB
> ```

### VM Disks

#### Disk Types

| Type | IOPS | Throughput | Use Case |
|------|------|------------|----------|
| **Ultra Disk** | 160K | 4000 MB/s | Mission-critical |
| **Premium SSD v2** | 80K | 1200 MB/s | Production |
| **Premium SSD** | 20K | 900 MB/s | Production |
| **Standard SSD** | 6K | 750 MB/s | Dev/test |
| **Standard HDD** | 2K | 500 MB/s | Backup |

#### Disk Caching
- **None**: Write-heavy workloads
- **ReadOnly**: Read-heavy workloads (default para data disks)
- **ReadWrite**: Balanced (default para OS disk)

### VM Extensions
Scripts automáticos post-deployment:
- Custom Script Extension
- Desired State Configuration (DSC)
- Azure Monitor Agent
- Antimalware extension

> [!example] Custom Script Extension
> ```bash
> az vm extension set \
>   --resource-group myRG \
>   --vm-name myVM \
>   --name customScript \
>   --publisher Microsoft.Azure.Extensions \
>   --settings '{"fileUris": ["https://raw.github.com/script.sh"],"commandToExecute": "./script.sh"}'
> ```

## 2. Azure App Service

### App Service Plans

| Tier | Features | Use Case |
|------|----------|----------|
| **Free (F1)** | Shared, 60 min/day | Testing |
| **Shared (D1)** | Shared, 240 min/day | Small apps |
| **Basic (B1-B3)** | Dedicated, manual scale | Dev/test |
| **Standard (S1-S3)** | Auto-scale, slots, backups | Production |
| **Premium (P1v3-P3v3)** | Advanced scaling, VNet | Enterprise |
| **Isolated (I1v2-I3v2)** | Dedicated VNet (ASE) | Compliance |

### Deployment Slots
- **Staging environments** con URL propia
- **Swap** sin downtime
- Testing en producción con traffic routing

```bash
# Create slot
az webapp deployment slot create \
  --name myWebApp \
  --resource-group myRG \
  --slot staging

# Swap slots
az webapp deployment slot swap \
  --name myWebApp \
  --resource-group myRG \
  --slot staging \
  --target-slot production
```

### App Service Authentication
- Built-in auth con Entra ID, Google, Facebook, Twitter
- **Easy Auth**: Sin código adicional

## 3. Azure Container Instances (ACI)

Containers sin orchestration.

```bash
az container create \
  --resource-group myRG \
  --name mycontainer \
  --image nginx \
  --cpu 1 \
  --memory 1 \
  --ports 80 \
  --dns-name-label myapp
```

**Características:**
- Fast startup (seconds)
- Billing por segundo
- Ideal para batch jobs, dev/test

## 4. Azure Kubernetes Service (AKS)

Managed Kubernetes.

### Componentes Clave
- **Node pools**: Grupos de VMs con mismo config
- **System node pool**: Pods del sistema (CoreDNS, metrics-server)
- **User node pools**: Tu aplicación

```bash
az aks create \
  --resource-group myRG \
  --name myAKS \
  --node-count 3 \
  --node-vm-size Standard_D2s_v3 \
  --enable-managed-identity \
  --generate-ssh-keys
```

### AKS Scaling
- **Horizontal Pod Autoscaler (HPA)**: Scale pods
- **Cluster Autoscaler**: Scale nodes
- **Virtual nodes**: Serverless burst con ACI

## 5. VM Management

### Azure Bastion
- Acceso RDP/SSH via browser
- Sin IP pública en VMs
- SLA: 99.95%

### Update Management
- Programar Windows/Linux updates
- Compliance dashboard
- Pre/post scripts

### Azure Automation
- Runbooks (PowerShell, Python)
- State Configuration (DSC)
- Start/Stop VMs en schedule

> [!example] Start VM con Automation
> ```powershell
> param([string]$ResourceGroupName, [string]$VMName)
> 
> Connect-AzAccount -Identity
> Start-AzVM -ResourceGroupName $ResourceGroupName -Name $VMName
> ```

## 6. Backup y Disaster Recovery

### VM Backup
- Application-consistent snapshots
- File-level recovery
- Cross-region restore

### Azure Site Recovery (ASR)
- Replicación continua a secondary region
- **RPO**: 5 minutes
- **RTO**: Minutes to hours
- Failover testing sin impacto

```mermaid
graph LR
    A[Primary Region] -->|Replicate| B[Secondary Region]
    A -.->|Failover| B
    B -.->|Failback| A
    
    style A fill:#007bff
    style B fill:#28a745
```

## Labs Prácticos

### Lab 1: VM Deployment
1. Crear VM con Azure CLI
2. Configurar NSG para HTTP/HTTPS
3. Instalar web server con Custom Script Extension
4. Configurar backup policy

### Lab 2: VMSS Auto-scaling
1. Crear VMSS con 2 instances
2. Configurar autoscale rule (CPU >70% → scale out)
3. Generar carga con stress test
4. Verificar auto-scaling

### Lab 3: App Service Deployment
1. Crear App Service con Standard tier
2. Deploy código desde GitHub
3. Crear staging slot
4. Swap slots a production

### Lab 4: AKS Deployment
1. Crear AKS cluster
2. Deploy sample app con kubectl
3. Expose con LoadBalancer service
4. Scale replicas

## Comandos Esenciales

### Azure CLI
```bash
# VM
az vm create --resource-group myRG --name myVM --image Ubuntu2204 --size Standard_B2s
az vm start --resource-group myRG --name myVM
az vm deallocate --resource-group myRG --name myVM

# VMSS
az vmss create --resource-group myRG --name myVMSS --instance-count 3
az vmss scale --resource-group myRG --name myVMSS --new-capacity 5

# App Service
az webapp create --resource-group myRG --plan myPlan --name myWebApp
az webapp deployment source config --name myWebApp --repo-url https://github.com/repo

# AKS
az aks create --resource-group myRG --name myAKS --node-count 2
az aks get-credentials --resource-group myRG --name myAKS
```

### PowerShell
```powershell
# VM
New-AzVM -ResourceGroupName myRG -Name myVM -Image Ubuntu2204 -Size Standard_B2s
Start-AzVM -ResourceGroupName myRG -Name myVM
Stop-AzVM -ResourceGroupName myRG -Name myVM -Force

# VMSS
New-AzVmss -ResourceGroupName myRG -VMScaleSetName myVMSS -InstanceCount 3
Update-AzVmss -ResourceGroupName myRG -VMScaleSetName myVMSS -SkuCapacity 5
```

## Preguntas de Examen Comunes

> [!question] Escenario 1
> Necesitas 99.99% SLA para VMs. ¿Qué configuración?
> **Solución**: Deploy VMs en Availability Zones (multiple zones).

> [!question] Escenario 2
> Web app necesita testing antes de production. Sin downtime.
> **Solución**: App Service deployment slots con swap.

> [!question] Escenario 3
> Batch job que corre cada noche por 2 horas. ¿Solución más económica?
> **Solución**: Azure Container Instances (billing por segundo).

## Checklist de Estudio

- [ ] Crear VMs con diferentes sizes
- [ ] Configurar Availability Sets y Zones
- [ ] Deploy VMSS con autoscaling
- [ ] Gestionar VM disks (attach, detach, resize)
- [ ] Usar VM extensions
- [ ] Deploy App Service con deployment slots
- [ ] Crear ACI containers
- [ ] Deploy AKS cluster básico
- [ ] Configurar Azure Bastion
- [ ] Setup VM backup y ASR

---

**Siguiente dominio**: [[AZ-104 - Virtual Networking]]
**Dominio anterior**: [[AZ-104 - Storage]]

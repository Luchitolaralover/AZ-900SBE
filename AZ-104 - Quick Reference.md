---
title: "AZ-104 - Quick Reference"
date: 2026-04-23
tags:
  - az-104
  - quick-reference
  - cheat-sheet
aliases:
  - AZ-104 Cheat Sheet
  - Referencia Rápida
---

# AZ-104 Quick Reference

> [!tip] Guía de Referencia Rápida
> Comandos esenciales, conceptos clave y shortcuts para el examen AZ-104.

## Comandos Azure CLI Esenciales

### Identity & RBAC
```bash
# List roles
az role definition list --name "Virtual Machine Contributor"

# Assign role
az role assignment create \
  --assignee user@contoso.com \
  --role Contributor \
  --scope /subscriptions/{sub-id}/resourceGroups/myRG

# Create custom role
az role definition create --role-definition role.json

# List role assignments
az role assignment list --assignee user@contoso.com
```

### Resource Groups
```bash
# Create RG
az group create --name myRG --location eastus

# List RGs
az group list --output table

# Delete RG
az group delete --name myRG --yes --no-wait

# Apply lock
az lock create --name preventDelete --lock-type CanNotDelete --resource-group myRG
```

### Storage
```bash
# Create storage account
az storage account create \
  --name mystorageacct \
  --resource-group myRG \
  --location eastus \
  --sku Standard_LRS

# Create container
az storage container create \
  --name mycontainer \
  --account-name mystorageacct

# Upload blob
az storage blob upload \
  --account-name mystorageacct \
  --container-name mycontainer \
  --name myblob.txt \
  --file ./myfile.txt

# Generate SAS token
az storage blob generate-sas \
  --account-name mystorageacct \
  --container-name mycontainer \
  --name myblob.txt \
  --permissions r \
  --expiry 2026-12-31T23:59:00Z
```

### Virtual Machines
```bash
# Create VM
az vm create \
  --resource-group myRG \
  --name myVM \
  --image Ubuntu2204 \
  --size Standard_B2s \
  --admin-username azureuser \
  --generate-ssh-keys

# Start/Stop/Restart VM
az vm start --resource-group myRG --name myVM
az vm stop --resource-group myRG --name myVM
az vm restart --resource-group myRG --name myVM

# Deallocate VM (stop billing)
az vm deallocate --resource-group myRG --name myVM

# Resize VM
az vm resize --resource-group myRG --name myVM --size Standard_D2s_v3

# Attach data disk
az vm disk attach \
  --resource-group myRG \
  --vm-name myVM \
  --name myDataDisk \
  --size-gb 128 \
  --sku Premium_LRS \
  --new
```

### VMSS
```bash
# Create VMSS
az vmss create \
  --resource-group myRG \
  --name myVMSS \
  --image Ubuntu2204 \
  --instance-count 3 \
  --vm-sku Standard_B2s

# Scale VMSS
az vmss scale --resource-group myRG --name myVMSS --new-capacity 5

# Update instances
az vmss update-instances --resource-group myRG --name myVMSS --instance-ids "*"
```

### Networking
```bash
# Create VNet
az network vnet create \
  --resource-group myRG \
  --name myVNet \
  --address-prefix 10.0.0.0/16 \
  --subnet-name default \
  --subnet-prefix 10.0.1.0/24

# Create NSG
az network nsg create --resource-group myRG --name myNSG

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

# Create VNet peering
az network vnet peering create \
  --resource-group myRG \
  --name AtoB \
  --vnet-name VNetA \
  --remote-vnet VNetB \
  --allow-vnet-access

# Create Load Balancer
az network lb create \
  --resource-group myRG \
  --name myLB \
  --sku Standard \
  --public-ip-address myPublicIP
```

### Monitoring
```bash
# Create Log Analytics workspace
az monitor log-analytics workspace create \
  --resource-group myRG \
  --workspace-name myWorkspace

# Create metric alert
az monitor metrics alert create \
  --name HighCPU \
  --resource-group myRG \
  --scopes /subscriptions/{sub-id}/resourceGroups/myRG/providers/Microsoft.Compute/virtualMachines/myVM \
  --condition "avg Percentage CPU > 80" \
  --window-size 5m

# Create action group
az monitor action-group create \
  --name myActionGroup \
  --resource-group myRG \
  --short-name myAG
```

### Backup
```bash
# Create Recovery Services vault
az backup vault create \
  --resource-group myRG \
  --name myVault \
  --location eastus

# Enable VM backup
az backup protection enable-for-vm \
  --resource-group myRG \
  --vault-name myVault \
  --vm myVM \
  --policy-name DefaultPolicy

# Trigger backup
az backup protection backup-now \
  --resource-group myRG \
  --vault-name myVault \
  --container-name myVM \
  --item-name myVM
```

## Comandos PowerShell Esenciales

### VMs
```powershell
# Create VM
New-AzVM -ResourceGroupName myRG -Name myVM -Image Ubuntu2204 -Size Standard_B2s

# Start/Stop VM
Start-AzVM -ResourceGroupName myRG -Name myVM
Stop-AzVM -ResourceGroupName myRG -Name myVM -Force

# Get VM status
Get-AzVM -ResourceGroupName myRG -Name myVM -Status
```

### Storage
```powershell
# Create storage account
New-AzStorageAccount -ResourceGroupName myRG -Name mystorageacct -SkuName Standard_LRS -Location eastus

# Get storage context
$ctx = (Get-AzStorageAccount -ResourceGroupName myRG -Name mystorageacct).Context

# Create container
New-AzStorageContainer -Name mycontainer -Context $ctx

# Upload blob
Set-AzStorageBlobContent -File "myfile.txt" -Container mycontainer -Blob "myblob.txt" -Context $ctx
```

### Networking
```powershell
# Create VNet
New-AzVirtualNetwork -ResourceGroupName myRG -Name myVNet -AddressPrefix 10.0.0.0/16 -Location eastus

# Create NSG
New-AzNetworkSecurityGroup -ResourceGroupName myRG -Name myNSG -Location eastus
```

## KQL Queries Útiles

### Performance Monitoring
```kusto
// CPU usage by computer
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Processor" and CounterName == "% Processor Time"
| summarize avg(CounterValue) by Computer
| where avg_CounterValue > 80

// Memory usage
Perf
| where ObjectName == "Memory" and CounterName == "Available MBytes"
| summarize avg(CounterValue) by Computer

// Disk performance
Perf
| where ObjectName == "LogicalDisk" and CounterName == "% Free Space"
| where InstanceName !in ("_Total", "HarddiskVolume1")
| summarize avg(CounterValue) by Computer, InstanceName
```

### Activity Logs
```kusto
// Failed operations
AzureActivity
| where ActivityStatus == "Failed"
| summarize count() by OperationName, Caller
| top 10 by count_

// Resource deletions
AzureActivity
| where OperationName == "Delete Virtual Machine"
| project TimeGenerated, Caller, ResourceGroup, ResourceId

// Failed login attempts
SecurityEvent
| where EventID == 4625
| summarize FailedAttempts = count() by Account, Computer
| where FailedAttempts > 5
```

## SLAs de Azure

| Service | Configuration | SLA |
|---------|---------------|-----|
| **VM** | Single instance (Premium SSD) | 99.9% |
| **VM** | Availability Set | 99.95% |
| **VM** | Availability Zones (2+ zones) | 99.99% |
| **VMSS** | Single zone | 99.95% |
| **VMSS** | Multi-zone | 99.99% |
| **Storage** | LRS | 99.9% |
| **Storage** | ZRS, GRS, RA-GRS | 99.99% |
| **Load Balancer** | Standard | 99.99% |
| **VPN Gateway** | Basic/Standard | 99.9% |
| **VPN Gateway** | HighPerformance | 99.95% |
| **App Service** | Basic/Standard | 99.95% |

## Límites Importantes

| Resource | Limit |
|----------|-------|
| Resource Groups per subscription | 980 |
| Resources per Resource Group | 800 |
| VMs per Availability Set | 200 (FD) / 20 (UD) |
| VMSS instances | 1000 |
| VNet peerings per VNet | 500 |
| Subnets per VNet | 3000 |
| NSG rules | 1000 |
| Storage account capacity | 5 PiB |
| Blobs per container | Unlimited |
| VM data disks (Standard_D2s_v3) | 8 |

## Storage Redundancy

| Type | Copies | Durability | Use Case |
|------|--------|------------|----------|
| **LRS** | 3 (single datacenter) | 11 nines | Dev/test |
| **ZRS** | 3 (3 zones) | 12 nines | Production |
| **GRS** | 6 (2 regions) | 16 nines | DR required |
| **RA-GRS** | 6 (2 regions, read secondary) | 16 nines | Global read |

## NSG Default Rules

| Priority | Name | Direction | Action | Source | Destination |
|----------|------|-----------|--------|--------|-------------|
| 65000 | AllowVNetInBound | Inbound | Allow | VirtualNetwork | VirtualNetwork |
| 65001 | AllowAzureLoadBalancerInBound | Inbound | Allow | AzureLoadBalancer | * |
| 65500 | DenyAllInbound | Inbound | Deny | * | * |

## VM Sizes Reference

| Series | Use Case | Features |
|--------|----------|----------|
| **A** | Entry-level | Dev/test |
| **B** | Burstable | Low CPU baseline |
| **D** | General purpose | Balanced CPU:RAM |
| **E** | Memory optimized | High RAM |
| **F** | Compute optimized | High CPU:RAM |
| **L** | Storage optimized | High disk throughput |
| **M** | Large memory | Up to 4 TB RAM |
| **N** | GPU | ML, rendering |

## Backup RPO/RTO

| Type | RPO | RTO |
|------|-----|-----|
| **Azure Backup (VM)** | 24h | Hours |
| **Azure Backup (SQL)** | 15min | Hours |
| **Azure Site Recovery** | 5min | Minutes-Hours |
| **Storage snapshots** | Manual | Seconds |

## Exam Tips

> [!tip] Consejos Clave
> 1. **Least Privilege**: Siempre elige el rol con menos permisos
> 2. **Cost Optimization**: Prefiere reserved instances, spot VMs cuando aplique
> 3. **High Availability**: Multi-zone deployment para SLA 99.99%
> 4. **Security**: Usa Managed Identity sobre storage keys
> 5. **Monitoring**: Always enable diagnostics y logs

## Referencias Rápidas

- [[AZ-104-Home|AZ-104 Home]]
- [[AZ-104 - Identity and Governance]]
- [[AZ-104 - Storage]]
- [[AZ-104 - Compute]]
- [[AZ-104 - Virtual Networking]]
- [[AZ-104 - Monitoring and Maintenance]]

---

**Última actualización**: 2026-04-23

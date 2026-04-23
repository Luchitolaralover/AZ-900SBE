---
title: "AZ-104 - Practice Labs"
date: 2026-04-23
tags:
  - az-104
  - labs
  - hands-on
  - practice
---

# AZ-104 Practice Labs

> [!success] Aprende Haciendo
> Colección de labs prácticos para dominar cada dominio del AZ-104.

## Configuración del Entorno

### Azure Free Tier
- $200 crédito por 30 días
- 12 meses de servicios gratis
- [Crear cuenta gratuita](https://azure.microsoft.com/free)

### Herramientas Necesarias

- [ ] Azure Portal access
- [ ] Azure CLI instalado
  ```bash
  # Windows
  winget install Microsoft.AzureCLI
  
  # Verify
  az version
  ```
- [ ] PowerShell 7+ con Az module
  ```powershell
  Install-Module -Name Az -AllowClobber -Scope CurrentUser
  ```
- [ ] VS Code con extensión Azure

---

## Labs por Dominio

### 🔐 Identity and Governance

#### Lab 01: Entra ID Management
**Duración**: 45 min | **Dificultad**: ⭐⭐

**Objetivos:**
- Crear usuarios y grupos
- Configure SSPR
- Setup MFA

**Pasos:**
1. Crear 3 usuarios con diferentes roles
2. Crear security group y dynamic group
3. Configure self-service password reset
4. Enable MFA para admin users

**Validación:**
- [ ] Usuarios pueden reset password
- [ ] Dynamic group auto-populate
- [ ] MFA funciona correctamente

[Guía detallada](#)

---

#### Lab 02: RBAC Implementation
**Duración**: 60 min | **Dificultad**: ⭐⭐⭐

**Objetivos:**
- Asignar built-in roles
- Crear custom role
- Test permissions

**Scenario:**
Tu compañía necesita:
- Developers: Start/Stop VMs (no delete)
- Operations: Full VM management
- Readers: Read-only access

**Pasos:**
1. Create resource group "production-rg"
2. Assign Reader role a user A
3. Assign Contributor role a user B en RG scope
4. Create custom role "VM Operator" (start/stop only)
5. Test permissions con cada user

**Commands:**
```bash
# Create custom role JSON
cat > vm-operator-role.json <<EOF
{
  "Name": "Virtual Machine Operator",
  "IsCustom": true,
  "Description": "Can start and stop VMs but not delete",
  "Actions": [
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/powerOff/action",
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Compute/virtualMachines/deallocate/action"
  ],
  "NotActions": [],
  "AssignableScopes": [
    "/subscriptions/YOUR_SUBSCRIPTION_ID"
  ]
}
EOF

# Create role
az role definition create --role-definition vm-operator-role.json

# Assign role
az role assignment create \
  --assignee user@contoso.com \
  --role "Virtual Machine Operator" \
  --scope /subscriptions/{sub-id}/resourceGroups/production-rg
```

**Validación:**
- [ ] User A can only read
- [ ] User B can create/delete
- [ ] Custom role user can start/stop but not delete

---

#### Lab 03: Azure Policy Enforcement
**Duración**: 60 min | **Dificultad**: ⭐⭐⭐

**Objetivos:**
- Create Azure Policy
- Assign policy to scope
- Test compliance

**Scenario:**
Enforce que todos los recursos tengan tags "CostCenter" y "Environment".

**Policy Definition:**
```json
{
  "if": {
    "anyOf": [
      {
        "field": "tags['CostCenter']",
        "exists": "false"
      },
      {
        "field": "tags['Environment']",
        "exists": "false"
      }
    ]
  },
  "then": {
    "effect": "deny"
  }
}
```

**Pasos:**
1. Create policy definition
2. Assign policy a subscription
3. Try crear resource sin tags (debe fallar)
4. Create resource con tags correctos (debe funcionar)
5. Review compliance dashboard

**Validación:**
- [ ] Resources sin tags son denied
- [ ] Compliance dashboard muestra 100%

---

### 💾 Storage

#### Lab 04: Storage Account Configuration
**Duración**: 45 min | **Dificultad**: ⭐⭐

**Objectives:**
- Create storage accounts con different redundancy
- Upload blobs
- Configure access tiers

**Pasos:**
```bash
# Create storage account con ZRS
az storage account create \
  --name storagezrs$RANDOM \
  --resource-group lab-rg \
  --location eastus \
  --sku Standard_ZRS \
  --kind StorageV2

# Get connection string
az storage account show-connection-string \
  --name storagezrs$RANDOM \
  --resource-group lab-rg

# Create container
az storage container create \
  --name documents \
  --account-name storagezrs$RANDOM \
  --public-access off

# Upload blob
echo "Test content" > test.txt
az storage blob upload \
  --account-name storagezrs$RANDOM \
  --container-name documents \
  --name test.txt \
  --file test.txt

# Set blob tier to Cool
az storage blob set-tier \
  --account-name storagezrs$RANDOM \
  --container-name documents \
  --name test.txt \
  --tier Cool
```

**Validación:**
- [ ] Storage account creada con ZRS
- [ ] Blob uploaded successfully
- [ ] Blob tier = Cool

---

#### Lab 05: Lifecycle Management
**Duración**: 45 min | **Dificultad**: ⭐⭐⭐

**Scenario:**
Automatizar movimiento de blobs:
- Hot → Cool después de 30 días
- Cool → Archive después de 90 días
- Delete después de 365 días

**Lifecycle Policy:**
```json
{
  "rules": [
    {
      "enabled": true,
      "name": "archival-policy",
      "type": "Lifecycle",
      "definition": {
        "actions": {
          "baseBlob": {
            "tierToCool": {
              "daysAfterModificationGreaterThan": 30
            },
            "tierToArchive": {
              "daysAfterModificationGreaterThan": 90
            },
            "delete": {
              "daysAfterModificationGreaterThan": 365
            }
          }
        },
        "filters": {
          "blobTypes": ["blockBlob"],
          "prefixMatch": ["logs/"]
        }
      }
    }
  ]
}
```

**Pasos:**
1. Create storage account
2. Upload varios blobs en "logs/" prefix
3. Apply lifecycle policy
4. Verify policy en portal

---

#### Lab 06: Azure File Share
**Duración**: 60 min | **Dificultad**: ⭐⭐

**Objectives:**
- Create Azure File Share
- Mount en Windows y Linux
- Configure Azure File Sync (opcional)

**Windows Mount:**
```powershell
$storageAcct = "mystorageacct"
$fileShare = "myshare"
$storageKey = "STORAGE_KEY"

$connectTestResult = Test-NetConnection `
  -ComputerName "$storageAcct.file.core.windows.net" `
  -Port 445

if ($connectTestResult.TcpTestSucceeded) {
    cmd.exe /C "cmdkey /add:`"$storageAcct.file.core.windows.net`" /user:`"Azure\$storageAcct`" /pass:`"$storageKey`""
    
    New-PSDrive -Name Z -PSProvider FileSystem `
      -Root "\\$storageAcct.file.core.windows.net\$fileShare" `
      -Persist
}
```

**Linux Mount:**
```bash
# Install cifs-utils
sudo apt-get install cifs-utils

# Create mount point
sudo mkdir /mnt/myshare

# Mount
sudo mount -t cifs \
  //mystorageacct.file.core.windows.net/myshare \
  /mnt/myshare \
  -o vers=3.0,username=mystorageacct,password=STORAGE_KEY,dir_mode=0777,file_mode=0777
```

**Validación:**
- [ ] Share mounted en Windows
- [ ] Share mounted en Linux
- [ ] Files accessible desde ambos

---

### 💻 Compute

#### Lab 07: VM Deployment y Management
**Duración**: 60 min | **Dificultad**: ⭐⭐

**Objectives:**
- Deploy VM con Azure CLI
- Configure NSG
- Install web server con custom script extension

**Pasos:**
```bash
# Create resource group
az group create --name vm-lab-rg --location eastus

# Create VNet
az network vnet create \
  --resource-group vm-lab-rg \
  --name vm-vnet \
  --address-prefix 10.0.0.0/16 \
  --subnet-name default \
  --subnet-prefix 10.0.1.0/24

# Create NSG rule for HTTP
az network nsg rule create \
  --resource-group vm-lab-rg \
  --nsg-name vm-lab-rgNSG \
  --name AllowHTTP \
  --priority 100 \
  --source-address-prefixes Internet \
  --destination-port-ranges 80 \
  --protocol Tcp \
  --access Allow

# Create VM
az vm create \
  --resource-group vm-lab-rg \
  --name web-vm \
  --image Ubuntu2204 \
  --size Standard_B2s \
  --admin-username azureuser \
  --generate-ssh-keys \
  --public-ip-sku Standard

# Install nginx with custom script extension
az vm extension set \
  --resource-group vm-lab-rg \
  --vm-name web-vm \
  --name customScript \
  --publisher Microsoft.Azure.Extensions \
  --settings '{"commandToExecute":"apt-get update && apt-get install -y nginx"}'

# Get public IP
az vm show -d \
  --resource-group vm-lab-rg \
  --name web-vm \
  --query publicIps -o tsv
```

**Validación:**
- [ ] VM running
- [ ] NSG permite HTTP
- [ ] Nginx accesible vía browser

---

#### Lab 08: VMSS con Auto-scaling
**Duración**: 75 min | **Dificultad**: ⭐⭐⭐

**Objectives:**
- Deploy VMSS
- Configure autoscale rules
- Test scaling

**Autoscale Rule:**
- Scale OUT cuando CPU >70% por 5 min
- Scale IN cuando CPU <30% por 5 min
- Min instances: 2
- Max instances: 10

```bash
# Create VMSS
az vmss create \
  --resource-group vmss-lab-rg \
  --name web-vmss \
  --image Ubuntu2204 \
  --instance-count 2 \
  --vm-sku Standard_B2s \
  --load-balancer vmss-lb \
  --vnet-name vmss-vnet \
  --subnet default \
  --admin-username azureuser \
  --generate-ssh-keys

# Configure autoscale
az monitor autoscale create \
  --resource-group vmss-lab-rg \
  --resource web-vmss \
  --resource-type Microsoft.Compute/virtualMachineScaleSets \
  --name vmss-autoscale \
  --min-count 2 \
  --max-count 10 \
  --count 2

# Scale out rule
az monitor autoscale rule create \
  --resource-group vmss-lab-rg \
  --autoscale-name vmss-autoscale \
  --condition "Percentage CPU > 70 avg 5m" \
  --scale out 1

# Scale in rule
az monitor autoscale rule create \
  --resource-group vmss-lab-rg \
  --autoscale-name vmss-autoscale \
  --condition "Percentage CPU < 30 avg 5m" \
  --scale in 1
```

**Generar carga (stress test):**
```bash
# SSH to instances y ejecutar
sudo apt-get update && sudo apt-get install -y stress
stress --cpu 4 --timeout 600s
```

**Validación:**
- [ ] VMSS scale out cuando CPU >70%
- [ ] VMSS scale in cuando CPU <30%
- [ ] Load balancer distribuye traffic

---

#### Lab 09: App Service Deployment Slots
**Duración**: 60 min | **Dificultad**: ⭐⭐

**Scenario:**
Deploy app to staging, test, then swap to production sin downtime.

**Pasos:**
```bash
# Create App Service Plan
az appservice plan create \
  --name myAppServicePlan \
  --resource-group app-lab-rg \
  --sku S1 \
  --is-linux

# Create Web App
az webapp create \
  --name mywebapp$RANDOM \
  --resource-group app-lab-rg \
  --plan myAppServicePlan \
  --runtime "NODE:18-lts"

# Create staging slot
az webapp deployment slot create \
  --name mywebapp$RANDOM \
  --resource-group app-lab-rg \
  --slot staging

# Deploy to staging from GitHub
az webapp deployment source config \
  --name mywebapp$RANDOM \
  --resource-group app-lab-rg \
  --slot staging \
  --repo-url https://github.com/Azure-Samples/nodejs-docs-hello-world \
  --branch main \
  --manual-integration

# Wait and test staging
# Then swap to production
az webapp deployment slot swap \
  --name mywebapp$RANDOM \
  --resource-group app-lab-rg \
  --slot staging \
  --target-slot production
```

**Validación:**
- [ ] App deployed to staging
- [ ] Staging URL functional
- [ ] Swap to production sin downtime

---

### 🌐 Virtual Networking

#### Lab 10: VNet Peering
**Duración**: 60 min | **Dificultad**: ⭐⭐⭐

**Topology:**
```
VNet-A (10.1.0.0/16) <--> VNet-B (10.2.0.0/16)
   |                         |
VM-A (10.1.1.4)          VM-B (10.2.1.4)
```

**Objectives:**
- Create 2 VNets
- Deploy VM en cada VNet
- Configure peering
- Test connectivity

**Validación:**
- [ ] VM-A can ping VM-B
- [ ] VM-B can ping VM-A
- [ ] Peering status = Connected

[Comandos completos en [[Templates/Lab Notes Template]]]

---

#### Lab 11: Load Balancer
**Duración**: 75 min | **Dificultad**: ⭐⭐⭐

**Topology:**
```
Internet --> Load Balancer --> Backend Pool
                                  |
                          +-------+-------+
                          |               |
                       Web-VM1         Web-VM2
```

**Health Probe:**
- Protocol: HTTP
- Port: 80
- Path: /health

**Load Balancing Rule:**
- Frontend: Port 80
- Backend: Port 80
- Protocol: TCP

[Implementación completa en template]

---

### 📊 Monitoring and Maintenance

#### Lab 12: Log Analytics y KQL
**Duración**: 60 min | **Dificultad**: ⭐⭐⭐

**Objectives:**
- Create Log Analytics workspace
- Enable diagnostics en VM
- Write KQL queries
- Create alert

**KQL Queries para practicar:**

```kusto
// CPU usage >80%
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Processor" and CounterName == "% Processor Time"
| where CounterValue > 80
| summarize avg(CounterValue) by Computer
| render timechart

// Failed operations
AzureActivity
| where ActivityStatus == "Failed"
| summarize count() by OperationName, ResourceGroup
| top 10 by count_

// Memory usage trend
Perf
| where ObjectName == "Memory" and CounterName == "Available MBytes"
| summarize avg(CounterValue) by bin(TimeGenerated, 5m), Computer
| render timechart
```

**Alert Rule:**
Trigger cuando avg CPU >80% por 10 min.

---

#### Lab 13: VM Backup y Restore
**Duración**: 60 min | **Dificultad**: ⭐⭐

**Objectives:**
- Create Recovery Services Vault
- Configure backup policy
- Backup VM
- Restore file

**Backup Policy:**
```yaml
Schedule: Daily at 2:00 AM UTC
Retention:
  Daily: 7 days
  Weekly: 4 weeks (Sunday)
  Monthly: 6 months (First Sunday)
```

**Restore Scenarios:**
1. File-level restore (single file)
2. Disk restore (create new VM)
3. Replace existing VM

---

#### Lab 14: Azure Site Recovery
**Duración**: 90 min | **Dificultad**: ⭐⭐⭐⭐

**Scenario:**
DR setup de VM en East US → replication a West US.

**Objectives:**
- Configure ASR
- Enable replication
- Test failover (sin impacto a prod)
- Failback después de test

**RPO Target:** 5 minutes
**RTO Target:** <1 hour

---

## Labs Complejos (Final Week)

### 🏗️ Lab 15: Multi-Tier Application
**Duración**: 3-4 horas | **Dificultad**: ⭐⭐⭐⭐⭐

**Architecture:**
```
        Internet
           |
    Application Gateway (WAF)
           |
    +------+------+
    |             |
App Service   Internal LB
(Frontend)        |
                  +--+--+
                  |     |
               VM1    VM2 (Backend API)
                  |
              Azure SQL DB
                  |
            Blob Storage
```

**Requirements:**
- **Security**: NSG, private endpoints, WAF
- **HA**: Multi-zone deployment
- **Monitoring**: Log Analytics, Application Insights
- **Backup**: VM backup, SQL backup
- **Cost**: Tags para tracking

**Todos los componentes deben estar integrados.**

---

### 🔧 Lab 16: Troubleshooting Scenario
**Duración**: 2 hours | **Dificultad**: ⭐⭐⭐⭐

**Scenarios:**
1. VM can't access internet (NSG issue)
2. Storage account inaccessible (firewall)
3. High CPU alerts (autoscale not working)
4. Failed deployments (RBAC permissions)

**Tools:**
- Network Watcher
- Activity Logs
- Metrics Explorer
- Resource Health

---

## Cleanup Scripts

> [!danger] Importante
> Siempre limpia recursos después de labs para evitar cargos.

```bash
# Delete all resource groups starting with "lab-"
az group list --query "[?starts_with(name, 'lab-')].name" -o tsv | \
  xargs -I {} az group delete --name {} --yes --no-wait

# Verify deletion
az group list --query "[?starts_with(name, 'lab-')]" -o table
```

---

## Recursos Adicionales

- [[Templates/Lab Notes Template]] - Template para documentar labs
- [[AZ-104 - Quick Reference]] - Comandos para copiar/pegar
- [Azure Quickstart Templates](https://azure.microsoft.com/resources/templates/) - ARM templates

---

**Pro Tip**: Usa una suscripción dedicada para labs y configura budget alert a $50 para evitar sorpresas.

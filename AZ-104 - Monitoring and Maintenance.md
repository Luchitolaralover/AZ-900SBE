---
title: "AZ-104 - Monitoring and Maintenance"
date: 2026-04-23
tags:
  - az-104
  - domain-5
  - monitoring
  - azure-monitor
  - backup
  - disaster-recovery
status: not-started
weight: 20-25%
difficulty: medium
aliases:
  - Monitoring and Maintenance
  - Azure Monitor
---

# Monitoring and Maintenance (20-25%)

> [!info] Dominio 5 del AZ-104
> Azure Monitor, Log Analytics, alerts, backup, disaster recovery y resource management.

## 1. Azure Monitor

### Arquitectura

```mermaid
graph TB
    A[Azure Resources] --> B[Azure Monitor]
    B --> C[Metrics]
    B --> D[Logs]
    C --> E[Metric Alerts]
    D --> F[Log Analytics]
    F --> G[Kusto Queries]
    E --> H[Action Groups]
    G --> H
    
    style B fill:#007bff,stroke:#0056b3,color:#fff
    style F fill:#28a745,stroke:#1e7e34,color:#fff
```

### Metrics vs Logs

| Feature | Metrics | Logs |
|---------|---------|------|
| **Data type** | Numeric time-series | Text/structured data |
| **Latency** | Near real-time (1 min) | Minutes |
| **Retention** | 93 days | Configurable (up to 2 years) |
| **Query** | Simple filtering | Kusto Query Language (KQL) |
| **Cost** | Free (platform metrics) | Paid per GB ingested |

## 2. Log Analytics Workspace

### Kusto Query Language (KQL)

#### Queries Esenciales

```kusto
// Top 10 errores
AzureActivity
| where Level == "Error"
| summarize count() by OperationName
| top 10 by count_

// CPU usage >80%
Perf
| where ObjectName == "Processor" and CounterName == "% Processor Time"
| where CounterValue > 80
| project TimeGenerated, Computer, CounterValue

// Failed login attempts
SecurityEvent
| where EventID == 4625
| summarize FailedAttempts = count() by Account, Computer
| where FailedAttempts > 5
```

> [!tip] KQL Operators
> - `where`: Filtrar rows
> - `project`: Seleccionar columns
> - `summarize`: Agregar data
> - `extend`: Add computed columns
> - `join`: Combinar tables

### Diagnostic Settings
Configurar qué logs/metrics enviar a Log Analytics.

```bash
az monitor diagnostic-settings create \
  --resource /subscriptions/{sub-id}/resourceGroups/myRG/providers/Microsoft.Compute/virtualMachines/myVM \
  --name myDiagnostics \
  --workspace /subscriptions/{sub-id}/resourcegroups/myRG/providers/microsoft.operationalinsights/workspaces/myWorkspace \
  --logs '[{"category": "Administrative","enabled": true}]' \
  --metrics '[{"category": "AllMetrics","enabled": true}]'
```

## 3. Alerts

### Alert Types

#### Metric Alerts
Based on numeric thresholds.

```bash
az monitor metrics alert create \
  --name HighCPU \
  --resource-group myRG \
  --scopes /subscriptions/{sub-id}/resourceGroups/myRG/providers/Microsoft.Compute/virtualMachines/myVM \
  --condition "avg Percentage CPU > 80" \
  --window-size 5m \
  --evaluation-frequency 1m
```

#### Log Alerts
Based on KQL query results.

```kusto
AzureActivity
| where Level == "Error"
| summarize count() by bin(TimeGenerated, 5m)
| where count_ > 10
```

#### Activity Log Alerts
Based on Azure Activity Log events (create, delete, etc.)

### Action Groups
Define qué hacer cuando alert triggers:
- **Email/SMS**: Notificaciones
- **Webhook**: Integración externa
- **Logic App**: Workflow automation
- **Azure Function**: Custom code
- **ITSM**: ServiceNow, etc.

> [!example] Create Action Group
> ```bash
> az monitor action-group create \
>   --name myActionGroup \
>   --resource-group myRG \
>   --short-name myAG \
>   --email-receiver admin email=admin@contoso.com \
>   --sms-receiver oncall countrycode=1 phonenumber=5551234567
> ```

## 4. Application Insights

APM (Application Performance Monitoring) para apps.

**Features:**
- Request/response times
- Dependency tracking
- Exception monitoring
- Custom events/metrics
- Live metrics stream

### Availability Tests
Ping tests desde múltiples regiones.

```bash
az monitor app-insights component create \
  --app myApp \
  --location eastus \
  --resource-group myRG \
  --application-type web
```

## 5. Azure Backup

### Backup Types

| Type | RPO | RTO | Use Case |
|------|-----|-----|----------|
| **VM Backup** | 24h | Hours | IaaS VMs |
| **Azure Files Backup** | 24h | Minutes | File shares |
| **SQL in VM Backup** | 15min | Hours | Databases |
| **Azure Disk Backup** | 1h | Hours | Managed disks |

### Recovery Services Vault

#### Backup Policy Components
- **Schedule**: Daily/weekly/monthly
- **Retention**: How long to keep backups
- **Instant restore**: Snapshot retention (1-5 days)

> [!example] Backup Policy
> ```yaml
> Schedule:
>   Frequency: Daily
>   Time: 02:00 UTC
> Retention:
>   Daily: 7 days
>   Weekly: 4 weeks (Sunday)
>   Monthly: 12 months (First Sunday)
>   Yearly: 5 years (First Sunday of January)
> ```

#### Backup VM
```bash
az backup protection enable-for-vm \
  --resource-group myRG \
  --vault-name myVault \
  --vm myVM \
  --policy-name DefaultPolicy
```

### Restore Options
- **Create new VM**: Deploy nueva VM desde backup
- **Replace existing**: Replace disks de VM existente
- **Restore disks**: Download VHDs
- **File-level restore**: Mount backup y copiar archivos específicos

## 6. Azure Site Recovery (ASR)

Disaster recovery solution.

### Replication Scenarios
- **Azure to Azure**: VM replication entre regions
- **On-premises to Azure**: VMware, Hyper-V, Physical servers
- **On-premises to on-premises**: Secondary datacenter

```mermaid
graph LR
    A[Primary Site] -->|Continuous Replication| B[Recovery Site]
    A -.->|Failover| B
    B -.->|Failback| A
    
    style A fill:#007bff
    style B fill:#28a745
```

### Recovery Plans
Orchestrate failover de múltiples VMs.

**Components:**
- **Groups**: VMs con dependencies
- **Pre/post scripts**: Automation antes/después de failover
- **Manual actions**: Steps requiriendo intervención

> [!tip] Testing
> Realiza **test failover** sin impacto en producción para validar DR plan.

## 7. Update Management

Gestionar OS updates para VMs.

### Update Classifications
- **Critical**: Security fixes urgentes
- **Security**: Patches de seguridad
- **Updates**: Bug fixes
- **Feature Packs**: Nuevas features
- **Service Packs**: Cumulative updates

### Maintenance Windows
Schedule updates en horarios específicos:

```yaml
Maintenance Window:
  Name: Weekend Updates
  Schedule: Every Saturday 02:00 UTC
  Duration: 4 hours
  Reboot: IfRequired
```

> [!warning] Reboot Behavior
> - **Never reboot**: Sin reinicio (puede dejar updates incompletos)
> - **Reboot if required**: Reinicia si update lo requiere
> - **Always reboot**: Siempre reinicia

## 8. Azure Advisor

Personalized recommendations para:
- **Cost**: Reduce gastos (resize VMs, reserved instances)
- **Security**: Security posture improvements
- **Reliability**: High availability recommendations
- **Performance**: Optimize resource performance
- **Operational Excellence**: Best practices

```bash
az advisor recommendation list \
  --category Cost \
  --resource-group myRG
```

## 9. Azure Service Health

### Componentes

#### Azure Status
Global status de todos los Azure services.

#### Service Health
Personalized view de services que usas.

**Event Types:**
- **Service issues**: Outages, degradation
- **Planned maintenance**: Scheduled events
- **Health advisories**: Changes impactando workloads
- **Security advisories**: Security incidents

#### Resource Health
Health de recursos específicos (VMs, storage, etc.)

> [!example] Create Service Health Alert
> ```bash
> az monitor activity-log alert create \
>   --name ServiceHealthAlert \
>   --resource-group myRG \
>   --condition category=ServiceHealth \
>   --action-group myActionGroup
> ```

## 10. Cost Management

### Azure Cost Management + Billing

#### Cost Analysis
- Filter por resource group, service, tags
- Group por daily/monthly/custom
- Forecast spending

#### Budgets
Alertas cuando spending excede threshold.

```bash
az consumption budget create \
  --budget-name myBudget \
  --amount 1000 \
  --time-grain Monthly \
  --category Cost \
  --notifications \
    threshold=80 \
    operator=GreaterThan \
    contact-emails="admin@contoso.com"
```

### Cost Optimization Strategies

> [!tip] Ahorro de Costos
> 1. **Reserved Instances**: 40-70% discount (1-3 años)
> 2. **Azure Hybrid Benefit**: Usa on-prem licenses
> 3. **Spot VMs**: Up to 90% discount (workloads tolerantes a interrupciones)
> 4. **Auto-shutdown**: Deallocate VMs en off-hours
> 5. **Right-sizing**: Resize VMs over-provisioned

## 11. Resource Tags para Billing

```yaml
CostCenter: IT
Project: WebApp-Migration
Environment: Production
Owner: john@contoso.com
BillingContact: finance@contoso.com
```

Use tags en Cost Analysis para chargeback/showback.

## 12. Azure Resource Manager (ARM)

### ARM Templates
Infrastructure as Code (IaC).

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2021-04-01",
      "name": "[parameters('storageAccountName')]",
      "location": "[parameters('location')]",
      "sku": {
        "name": "Standard_LRS"
      },
      "kind": "StorageV2"
    }
  ]
}
```

### Bicep
Simplified ARM template language.

```bicep
param storageAccountName string
param location string = resourceGroup().location

resource storageAccount 'Microsoft.Storage/storageAccounts@2021-04-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}
```

## Labs Prácticos

### Lab 1: Log Analytics
1. Crear Log Analytics Workspace
2. Enable diagnostics en VM
3. Escribir KQL query para CPU >80%
4. Create metric alert

### Lab 2: Backup y Recovery
1. Crear Recovery Services Vault
2. Configure backup policy (daily, 7 days retention)
3. Backup VM
4. Restore file desde backup

### Lab 3: Azure Site Recovery
1. Setup ASR entre 2 regions
2. Enable replication para VM
3. Create recovery plan
4. Test failover (no production impact)

### Lab 4: Cost Management
1. Analyze costs por resource group
2. Create budget con alert at 80%
3. Apply tags para cost tracking
4. Review Advisor cost recommendations

## Comandos Esenciales

### Azure CLI
```bash
# Log Analytics
az monitor log-analytics workspace create --name myWorkspace --resource-group myRG

# Alerts
az monitor metrics alert create --name HighCPU --resource-group myRG
az monitor action-group create --name myActionGroup --resource-group myRG

# Backup
az backup vault create --name myVault --resource-group myRG
az backup protection enable-for-vm --vault-name myVault --vm myVM

# Cost
az consumption budget create --budget-name myBudget --amount 1000
```

### KQL Queries
```kusto
// VM performance
Perf
| where TimeGenerated > ago(1h)
| summarize avg(CounterValue) by Computer, CounterName

// Failed deployments
AzureActivity
| where OperationName == "Create Deployment" and ActivityStatus == "Failed"
| project TimeGenerated, Caller, ResourceGroup, ResourceId

// Security alerts
SecurityAlert
| where TimeGenerated > ago(24h)
| summarize count() by AlertSeverity
```

## Preguntas de Examen Comunes

> [!question] Escenario 1
> Necesitas alertar cuando una VM tiene CPU >90% por 10 minutos.
> **Solución**: Metric alert con condition "avg Percentage CPU > 90", window 10min.

> [!question] Escenario 2
> App crítica necesita RPO de 5 minutos y RTO de 1 hora.
> **Solución**: Azure Site Recovery (RPO 5min) con recovery plan.

> [!question] Escenario 3
> Identificar qué resource group está generando más costos.
> **Solución**: Cost Analysis, group by Resource Group.

## Checklist de Estudio

- [ ] Crear Log Analytics Workspace
- [ ] Escribir KQL queries básicas
- [ ] Configurar metric y log alerts
- [ ] Setup Action Groups
- [ ] Enable Application Insights
- [ ] Configure VM backup
- [ ] Realizar restore test
- [ ] Setup Azure Site Recovery
- [ ] Configurar Update Management
- [ ] Analizar costs con Cost Management
- [ ] Create budgets con alerts
- [ ] Review Azure Advisor recommendations

---

**Dominio anterior**: [[AZ-104 - Virtual Networking]]
**Volver al inicio**: [[AZ-104-Home]]

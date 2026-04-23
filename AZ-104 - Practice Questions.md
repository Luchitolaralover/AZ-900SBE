---
title: "AZ-104 - Practice Questions"
date: 2026-04-23
tags:
  - az-104
  - practice-question
  - exam-prep
domain: "All"
total_questions: 20
correct_answers: 0
last_attempt: 
---

# AZ-104 Practice Questions

> [!info] Banco de Preguntas
> Preguntas estilo examen para practicar cada dominio del AZ-104.
> Actualiza `correct_answers` y `last_attempt` después de cada sesión.

## Identity and Governance

### Pregunta 1: RBAC Scope

**Scenario:**
Necesitas que un desarrollador pueda iniciar y detener VMs en el resource group "production-rg" pero NO eliminarlas ni crear nuevas.

**¿Qué debes hacer?**
- A) Asignar el rol Contributor a nivel de resource group
- B) Asignar el rol Reader a nivel de resource group
- C) Crear un custom role con permissions específicas y asignarlo al resource group
- D) Asignar el rol Virtual Machine Contributor a nivel de subscription

> [!success]- Respuesta Correcta
> **Respuesta: C**
> 
> **Explicación:**
> - **A** es incorrecto: Contributor permite crear y eliminar VMs
> - **B** es incorrecto: Reader solo permite lectura, no start/stop
> - **C** es correcto: Custom role con actions específicas (start/stop pero no delete)
> - **D** es incorrecto: Scope demasiado amplio (toda la subscription)
> 
> **Custom role JSON:**
> ```json
> {
>   "Actions": [
>     "Microsoft.Compute/virtualMachines/start/action",
>     "Microsoft.Compute/virtualMachines/powerOff/action",
>     "Microsoft.Compute/virtualMachines/read",
>     "Microsoft.Compute/virtualMachines/deallocate/action"
>   ]
> }
> ```
> 
> **Referencias:**
> - [[AZ-104 - Identity and Governance#2. Role-Based Access Control (RBAC)]]
> - [Custom roles documentation](https://learn.microsoft.com/azure/role-based-access-control/custom-roles)

---

### Pregunta 2: Azure Policy

**Scenario:**
Tu compañía requiere que todos los recursos en la subscription tengan el tag "CostCenter". Los recursos sin este tag NO deben poder ser creados.

**¿Qué Azure Policy effect debes usar?**
- A) Audit
- B) AuditIfNotExists
- C) Deny
- D) Append

> [!success]- Respuesta Correcta
> **Respuesta: C**
> 
> **Explicación:**
> - **A** es incorrecto: Audit solo registra non-compliance, no bloquea
> - **B** es incorrecto: AuditIfNotExists verifica recursos relacionados
> - **C** es correcto: Deny bloquea la creación de recursos sin el tag
> - **D** es incorrecto: Append agrega valores pero no bloquea
> 
> **Policy definition:**
> ```json
> {
>   "if": {
>     "field": "tags['CostCenter']",
>     "exists": "false"
>   },
>   "then": {
>     "effect": "deny"
>   }
> }
> ```
> 
> **Referencias:**
> - [[AZ-104 - Identity and Governance#3. Azure Policy]]

---

### Pregunta 3: Management Groups

**Scenario:**
Tu organización tiene 10 subscriptions. Necesitas aplicar una Azure Policy a TODAS las subscriptions sin tener que asignarla individualmente.

**¿Qué debes hacer?**
- A) Aplicar la policy a cada subscription manualmente
- B) Crear un Management Group, mover todas las subscriptions y aplicar policy al MG
- C) Usar Azure Automation para aplicar policy
- D) Aplicar policy al nivel de Resource Group

> [!success]- Respuesta Correcta
> **Respuesta: B**
> 
> **Explicación:**
> Management Groups permiten **herencia** de policies. Al aplicar a nivel de MG, todas las subscriptions heredan automáticamente.
> 
> **Jerarquía:**
> ```
> Root MG
>   └─ Corporate MG (Policy aquí)
>        ├─ Subscription 1 (hereda policy)
>        ├─ Subscription 2 (hereda policy)
>        └─ ...
> ```
> 
> **Referencias:**
> - [[AZ-104 - Identity and Governance#4. Management Groups]]

---

## Storage

### Pregunta 4: Storage Redundancy

**Scenario:**
Necesitas almacenar datos críticos con 99.99999999999999% (16 nines) durability y capacidad de leer desde región secundaria durante una interrupción.

**¿Qué tipo de redundancy debes usar?**
- A) LRS (Locally Redundant Storage)
- B) ZRS (Zone-Redundant Storage)
- C) GRS (Geo-Redundant Storage)
- D) RA-GRS (Read-Access Geo-Redundant Storage)

> [!success]- Respuesta Correcta
> **Respuesta: D**
> 
> **Explicación:**
> - **A** es incorrecto: LRS solo 11 nines, una sola datacenter
> - **B** es incorrecto: ZRS solo 12 nines, no geo-redundant
> - **C** es incorrecto: GRS tiene 16 nines PERO no permite lectura en secondary durante operación normal
> - **D** es correcto: RA-GRS tiene 16 nines Y permite **read access** a secondary region
> 
> **Tabla comparativa:**
> | Type | Durability | Read Secondary |
> |------|------------|----------------|
> | LRS | 11 nines | ❌ |
> | ZRS | 12 nines | ❌ |
> | GRS | 16 nines | ❌ (solo en failover) |
> | RA-GRS | 16 nines | ✅ |
> 
> **Referencias:**
> - [[AZ-104 - Storage#1. Storage Accounts]]

---

### Pregunta 5: Blob Access Tiers

**Scenario:**
Tienes logs de aplicación que:
- Se acceden frecuentemente durante 30 días
- Después se acceden ocasionalmente hasta 90 días
- Después casi nunca se acceden pero deben retenerse 7 años por compliance

**¿Qué estrategia de access tiers debes implementar?**
- A) Mantener todo en Hot tier
- B) Usar lifecycle policy: Hot → Cool (30d) → Archive (90d)
- C) Usar lifecycle policy: Hot → Archive (30d)
- D) Mantener todo en Archive tier

> [!success]- Respuesta Correcta
> **Respuesta: B**
> 
> **Explicación:**
> Lifecycle policy automatiza el movimiento entre tiers basado en edad:
> 
> ```json
> {
>   "rules": [{
>     "name": "log-lifecycle",
>     "type": "Lifecycle",
>     "definition": {
>       "actions": {
>         "baseBlob": {
>           "tierToCool": {
>             "daysAfterModificationGreaterThan": 30
>           },
>           "tierToArchive": {
>             "daysAfterModificationGreaterThan": 90
>           }
>         }
>       }
>     }
>   }]
> }
> ```
> 
> **Cost savings:**
> - Hot: $0.0184/GB
> - Cool: $0.01/GB (46% cheaper)
> - Archive: $0.002/GB (89% cheaper)
> 
> **Referencias:**
> - [[AZ-104 - Storage#2. Blob Storage]]

---

### Pregunta 6: SAS Tokens

**Scenario:**
Una aplicación externa necesita acceso temporal (24 horas) para subir archivos a un blob container específico. NO debe tener acceso a otros containers ni poder eliminar blobs.

**¿Qué tipo de SAS debes generar?**
- A) Account SAS con full permissions
- B) Service SAS con write permissions, 24h expiry, scope al container
- C) User delegation SAS con delete permissions
- D) Shared Key authentication

> [!success]- Respuesta Correcta
> **Respuesta: B**
> 
> **Explicación:**
> - **A** es incorrecto: Account SAS es demasiado amplio
> - **B** es correcto: Service SAS permite granular permissions al container
> - **C** es incorrecto: No necesitas delete permissions
> - **D** es incorrecto: Shared Key da acceso completo
> 
> **Generar SAS:**
> ```bash
> az storage blob generate-sas \
>   --account-name mystorageacct \
>   --container-name uploads \
>   --name * \
>   --permissions w \
>   --expiry 2026-04-24T23:59:00Z
> ```
> 
> **Referencias:**
> - [[AZ-104 - Storage#2. Blob Storage]]

---

## Compute

### Pregunta 7: VM Availability

**Scenario:**
Necesitas desplegar VMs con un SLA de 99.99% uptime.

**¿Qué configuración cumple este requisito?**
- A) Single VM con Premium SSD
- B) 2 VMs en Availability Set
- C) 2 VMs en diferentes Availability Zones
- D) 2 VMs en misma zona

> [!success]- Respuesta Correcta
> **Respuesta: C**
> 
> **Explicación:**
> **SLA comparison:**
> | Configuration | SLA |
> |---------------|-----|
> | Single VM (Premium SSD) | 99.9% |
> | Availability Set | 99.95% |
> | Availability Zones (2+) | **99.99%** ✅ |
> 
> Availability Zones son datacenters físicamente separados dentro de una región.
> 
> **Deploy en multiple zones:**
> ```bash
> az vm create \
>   --name vm1 \
>   --zone 1 \
>   --resource-group myRG
> 
> az vm create \
>   --name vm2 \
>   --zone 2 \
>   --resource-group myRG
> ```
> 
> **Referencias:**
> - [[AZ-104 - Compute#1. Virtual Machines (VMs)]]

---

### Pregunta 8: VMSS Autoscaling

**Scenario:**
Tu VMSS tiene autoscale rule que escala OUT cuando CPU >70%. Las instancias actuales tienen CPU al 75% consistentemente pero el VMSS NO está escalando.

**¿Qué puede estar causando el problema?**
- A) La evaluación frequency es muy alta
- B) No hay suficiente capacity en la región
- C) El scale out cooldown period aún no ha expirado
- D) El VMSS está al máximo de instances configurado

> [!success]- Respuesta Correcta
> **Respuesta: D** (más probable) o **C**
> 
> **Explicación:**
> Verificar:
> 1. **Max instances**: Si VMSS llegó al límite, no puede escalar más
>    ```bash
>    az vmss show --name myVMSS --resource-group myRG \
>      --query sku.capacity
>    ```
> 2. **Cooldown period**: Después de scaling event, hay un cooldown (default 5 min)
> 3. **Quotas**: Verificar subscription quotas
> 
> **Troubleshooting:**
> ```bash
> # Ver autoscale events
> az monitor activity-log list \
>   --resource-group myRG \
>   --offset 1h
> ```
> 
> **Referencias:**
> - [[AZ-104 - Compute#1. Virtual Machines (VMs)]]

---

### Pregunta 9: App Service Deployment Slots

**Scenario:**
Necesitas desplegar una nueva versión de tu web app con testing en producción antes de roll-out completo. Quieres enviar 10% del traffic a la nueva versión.

**¿Qué feature de App Service debes usar?**
- A) Blue-Green deployment con swap
- B) Deployment slots con traffic routing percentage
- C) A/B testing con Application Gateway
- D) Canary deployment con Azure DevOps

> [!success]- Respuesta Correcta
> **Respuesta: B**
> 
> **Explicación:**
> Deployment slots permiten **traffic splitting**:
> 
> ```bash
> # Configure 10% traffic to staging slot
> az webapp traffic-routing set \
>   --resource-group myRG \
>   --name myWebApp \
>   --distribution staging=10
> ```
> 
> **Traffic flow:**
> ```
> Users --> 90% --> Production slot
>       --> 10% --> Staging slot (new version)
> ```
> 
> Si new version funciona bien, aumentar % gradualmente o hacer full swap.
> 
> **Referencias:**
> - [[AZ-104 - Compute#2. Azure App Service]]

---

## Virtual Networking

### Pregunta 10: NSG Rules

**Scenario:**
Tienes un NSG con las siguientes rules:
- Priority 100: Allow HTTP from Internet
- Priority 200: Allow HTTPS from Internet
- Priority 300: Deny all from Internet

Un usuario reporta que NO puede acceder tu web app via HTTPS.

**¿Cuál es el problema?**
- A) Priority 300 está bloqueando HTTPS
- B) Falta regla para allow outbound
- C) NSG no está asociado a la subnet
- D) La regla HTTPS tiene un typo en el port number

> [!success]- Respuesta Correcta
> **Respuesta: Probablemente D** (verificar port 443)
> 
> **Explicación:**
> NSG rules se evalúan por **priority** (lower number = higher priority).
> 
> **Orden de evaluación:**
> 1. Priority 100 (Allow HTTP) ✅
> 2. Priority 200 (Allow HTTPS) ← **DEBERÍA funcionar**
> 3. Priority 300 (Deny all) ← Solo aplica si no match anteriores
> 
> **Troubleshooting:**
> ```bash
> # Verify NSG rules
> az network nsg rule list \
>   --resource-group myRG \
>   --nsg-name myNSG \
>   --output table
> 
> # Check if port is 443
> # Check if source is "Internet" or "*"
> 
> # Use IP Flow Verify
> az network watcher test-ip-flow \
>   --resource-group myRG \
>   --vm myVM \
>   --direction Inbound \
>   --protocol TCP \
>   --local 10.0.1.4:443 \
>   --remote 203.0.113.5:12345
> ```
> 
> **Referencias:**
> - [[AZ-104 - Virtual Networking#2. Network Security Groups (NSGs)]]

---

### Pregunta 11: VNet Peering

**Scenario:**
Tienes 3 VNets:
- VNet-A peered con VNet-B
- VNet-B peered con VNet-C

Una VM en VNet-A NO puede comunicarse con VM en VNet-C.

**¿Por qué?**
- A) Peering no está configurado correctamente
- B) NSG está bloqueando el traffic
- C) VNet peering NO es transitive
- D) Falta una route table

> [!success]- Respuesta Correcta
> **Respuesta: C**
> 
> **Explicación:**
> **VNet peering NO es transitive** por defecto.
> 
> ```
> VNet-A <--peering--> VNet-B <--peering--> VNet-C
>   ❌ NO direct communication ❌
> ```
> 
> **Soluciones:**
> 1. **Peer directamente**: VNet-A ↔ VNet-C
> 2. **Hub-spoke con NVA**: VNet-B como hub con firewall/router
> 3. **VPN Gateway**: Transit via gateway
> 
> **Hub-spoke topology:**
> ```
>      VNet-Hub (B)
>       |       |
>    VNet-A  VNet-C
> ```
> 
> **Referencias:**
> - [[AZ-104 - Virtual Networking#3. VNet Peering]]

---

### Pregunta 12: Load Balancer Health Probe

**Scenario:**
Tienes un Standard Load Balancer con 2 VMs en backend pool. Health probe configurado en port 80, path "/health". LB no envía traffic a las VMs.

**¿Qué debes verificar?**
- A) Las VMs tienen web server en port 80
- B) Las VMs tienen endpoint "/health" que retorna HTTP 200
- C) NSG permite traffic desde AzureLoadBalancer service tag
- D) Todas las anteriores

> [!success]- Respuesta Correcta
> **Respuesta: D** - Todas las anteriores
> 
> **Explicación:**
> **Health probe requirements:**
> 1. ✅ Web server listening en port 80
> 2. ✅ Endpoint /health accesible
> 3. ✅ Retorna HTTP 200 OK
> 4. ✅ NSG permite **AzureLoadBalancer** service tag
> 
> **Troubleshooting checklist:**
> ```bash
> # Dentro de la VM, verificar:
> curl http://localhost/health
> # Debe retornar 200
> 
> # Verificar NSG tiene regla:
> az network nsg rule list \
>   --resource-group myRG \
>   --nsg-name myNSG \
>   | grep AzureLoadBalancer
> 
> # Ver health probe status
> az network lb show \
>   --resource-group myRG \
>   --name myLB \
>   --query "backendAddressPools[].backendIPConfigurations[].id"
> ```
> 
> **Referencias:**
> - [[AZ-104 - Virtual Networking#5. Load Balancing]]

---

## Monitoring and Maintenance

### Pregunta 13: KQL Query

**Scenario:**
Necesitas una KQL query que muestre todos los eventos de Azure Activity Log donde una VM fue **eliminada** en los últimos 7 días.

**¿Qué query usarías?**
- A) 
  ```kusto
  AzureActivity
  | where OperationName == "Delete Virtual Machine"
  | where TimeGenerated > ago(7d)
  ```
- B)
  ```kusto
  AzureActivity
  | where ActivityStatus == "Deleted"
  | where TimeGenerated > ago(7d)
  ```
- C)
  ```kusto
  Perf
  | where ObjectName == "Virtual Machine"
  | where TimeGenerated > ago(7d)
  ```
- D)
  ```kusto
  AzureDiagnostics
  | where ResourceType == "VM"
  ```

> [!success]- Respuesta Correcta
> **Respuesta: A**
> 
> **Explicación:**
> - **A** es correcto: Filtra por OperationName exacto
> - **B** es incorrecto: ActivityStatus no es "Deleted", puede ser "Succeeded" o "Failed"
> - **C** es incorrecto: Perf table es para performance metrics, no activity
> - **D** es incorrecto: No filtra por operación ni tiempo
> 
> **Query completa con más detalle:**
> ```kusto
> AzureActivity
> | where OperationName == "Delete Virtual Machine"
> | where TimeGenerated > ago(7d)
> | project TimeGenerated, Caller, ResourceGroup, ResourceId, ActivityStatus
> | order by TimeGenerated desc
> ```
> 
> **Referencias:**
> - [[AZ-104 - Monitoring and Maintenance#2. Log Analytics Workspace]]

---

### Pregunta 14: Alert Action Groups

**Scenario:**
Necesitas configurar una alert que cuando CPU >80% envíe email AL equipo de ops Y trigger un Azure Function para auto-remediation.

**¿Cómo lo implementas?**
- A) Crear 2 alerts separadas, una para email y otra para function
- B) Crear 1 action group con 2 actions (email + Azure Function)
- C) Usar Logic App para orquestar
- D) Configurar webhook manual

> [!success]- Respuesta Correcta
> **Respuesta: B**
> 
> **Explicación:**
> Un **Action Group** puede tener múltiples actions:
> 
> ```bash
> az monitor action-group create \
>   --name cpu-alert-ag \
>   --resource-group myRG \
>   --short-name cpuag \
>   --email-receiver ops-team email=ops@contoso.com \
>   --azure-function-receiver auto-remediate \
>     function-app-resource-id=/subscriptions/.../functionApp \
>     function-name=ScaleOut
> 
> # Luego asociar a alert
> az monitor metrics alert create \
>   --name HighCPU \
>   --resource-group myRG \
>   --scopes /subscriptions/.../virtualMachines/myVM \
>   --condition "avg Percentage CPU > 80" \
>   --action cpu-alert-ag
> ```
> 
> **Referencias:**
> - [[AZ-104 - Monitoring and Maintenance#3. Alerts]]

---

### Pregunta 15: Backup RPO

**Scenario:**
Tu aplicación crítica tiene requirement de **RPO = 15 minutos**.

**¿Qué Azure backup solution cumple este requirement?**
- A) Azure Backup para VMs (scheduled daily)
- B) Azure Site Recovery (ASR)
- C) Storage account snapshots (manual)
- D) Azure Backup para SQL in Azure VM

> [!success]- Respuesta Correcta
> **Respuesta: B o D**
> 
> **Explicación:**
> **RPO comparison:**
> | Solution | RPO | RTO |
> |----------|-----|-----|
> | Azure Backup (VM) | 24 hours | Hours |
> | Azure Backup (SQL) | **15 minutes** ✅ | Hours |
> | Azure Site Recovery | **5 minutes** ✅ | Minutes |
> | Snapshots | Manual | Seconds |
> 
> - **B (ASR)** es correcto: RPO de 5 minutos (mejor que requirement)
> - **D (SQL Backup)** es correcto: Transaction log backup cada 15 min
> 
> **Implementación ASR:**
> ```bash
> az backup protection enable-for-vm \
>   --resource-group myRG \
>   --vault-name myVault \
>   --vm myVM \
>   --policy-name EnhancedPolicy
> ```
> 
> **Referencias:**
> - [[AZ-104 - Monitoring and Maintenance#6. Azure Site Recovery (ASR)]]

---

## Resumen de Performance

> [!info] Tracking
> Después de completar estas preguntas, actualiza:
> 
> ```yaml
> total_questions: 15
> correct_answers: {{TU_SCORE}}
> last_attempt: {{FECHA}}
> ```
> 
> Y revisa en [[Practice Questions Tracker.base]]

## Áreas para Mejorar

Basado en tus respuestas incorrectas, enfócate en:

- [ ] RBAC custom roles → [[AZ-104 - Identity and Governance]]
- [ ] Storage redundancy → [[AZ-104 - Storage]]
- [ ] VM availability → [[AZ-104 - Compute]]
- [ ] NSG troubleshooting → [[AZ-104 - Virtual Networking]]
- [ ] KQL queries → [[AZ-104 - Monitoring and Maintenance]]

---

**Next steps:**
1. Review dominios con <80% accuracy
2. Hacer labs prácticos de áreas débiles
3. Repetir questions en 3 días (spaced repetition)

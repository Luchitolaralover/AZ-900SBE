---
title: "AZ-900 - Plan de Estudio de 4 Semanas"
date: 2026-04-23
tags:
  - az-900
  - study-plan
  - planning
exam_date: 2026-05-23
current_week: 1
current_day: 1
---

# 📅 Plan de Estudio AZ-900 - 4 Semanas

> [!success] Plan Probado y Aprobado
> Este plan asume 1-1.5 horas diarias. Miles han aprobado con esta metodología.

---

## 📊 Visión General

| Semana | Dominio | Peso del Examen | Horas Totales | Meta |
|--------|---------|-----------------|---------------|------|
| **1** | ☁️ Cloud Concepts | 25-30% | 7-10 horas | 80%+ accuracy |
| **2** | 🏗️ Azure Architecture | 25-30% | 8-12 horas | 80%+ accuracy |
| **3** | ⚙️ Management & Governance | 15-20% | 6-8 horas | 80%+ accuracy |
| **4** | 💰 Pricing & Support + Repaso | 25-30% | 8-10 horas | 85%+ simulacro |

**Total**: 29-40 horas de estudio

---

## 📖 Metodología Diaria

### Estructura de Sesión (1-1.5 horas)

```mermaid
graph LR
    A[📚 Teoría<br/>40 min] --> B[🎥 Videos<br/>Opcional 15 min]
    B --> C[❓ Preguntas<br/>20 min]
    C --> D[✅ Update<br/>Progress 5 min]
    
    style A fill:#007bff,color:#fff
    style C fill:#dc3545,color:#fff
    style D fill:#28a745,color:#fff
```

### Checklist Diario

```markdown
## Checklist de Hoy

- [ ] Leer teoría del día (40 min)
- [ ] Ver video Microsoft Learn (15 min) - Opcional
- [ ] Responder 20 preguntas (20 min)
- [ ] Actualizar `last_review` en nota
- [ ] Actualizar accuracy en Practice Questions
- [ ] Marcar día como completo en este plan
```

---

## 🗓️ SEMANA 1: Cloud Concepts (25-30%)

> [!info] Objetivo de la Semana
> Dominar los fundamentos de cloud computing y el modelo de Azure.

### 📅 Día 1: Introducción y Beneficios de Cloud

**Tiempo**: 1 hora

**Contenido a estudiar**:
- ¿Qué es Cloud Computing?
- Beneficios clave:
  - High Availability
  - Scalability
  - Elasticity
  - Agility
  - Geo-distribution
  - Disaster Recovery

**Recursos**:
- 📖 Lee: [[AZ-900 - Cloud Concepts#¿Qué es Cloud Computing?]]
- 📖 Lee: [[AZ-900 - Cloud Concepts#Beneficios de Cloud]]
- 🎥 Video: [Microsoft Learn - Cloud Concepts](https://learn.microsoft.com/training/modules/describe-cloud-concepts/)

**Práctica**:
- ❓ 20 preguntas sobre beneficios de cloud
- Pregunta clave: "¿Qué es High Availability?"

**Actualizar**:
```yaml
# En AZ-900 - Cloud Concepts.md
status: in-progress
last_review: 2026-04-23
review_count: 1
```

---

### 📅 Día 2: CapEx vs OpEx y Consumption Model

**Tiempo**: 1 hora

**Contenido**:
- CapEx (Capital Expenditure) vs OpEx (Operational Expenditure)
- Consumption-based model
- Pay-as-you-go pricing

**Conceptos clave**:
- CapEx = Gastos upfront (comprar servidores)
- OpEx = Gastos mensuales (cloud subscription)
- Cloud = CapEx → OpEx transformation

**Recursos**:
- 📖 Lee: [[AZ-900 - Cloud Concepts#Consumption-based Model]]
- 📖 Lee: [[AZ-900 - Cloud Concepts#CapEx vs OpEx]]

**Práctica**:
- ❓ 20 preguntas sobre pricing models
- Pregunta clave: "¿Qué modelo reduce costos iniciales?"

**Ejemplo de pregunta**:
> Tu compañía quiere reducir gastos de capital (CapEx) y mover a gastos operativos (OpEx). ¿Qué solución?
> **Respuesta**: Migrar a Azure (cloud = OpEx)

---

### 📅 Día 3: IaaS vs PaaS vs SaaS

**Tiempo**: 1.5 horas (IMPORTANTE)

**Contenido**:
- IaaS (Infrastructure as a Service)
- PaaS (Platform as a Service)
- SaaS (Software as a Service)
- Ejemplos de cada uno en Azure

**Tabla comparativa**:

| Modelo | Control | Ejemplos Azure | Cuándo usar |
|--------|---------|----------------|-------------|
| **IaaS** | Máximo | VMs, VNet, Storage | Lift-and-shift, control total |
| **PaaS** | Medio | App Service, SQL DB, Functions | Desarrollo rápido, no manejar infra |
| **SaaS** | Mínimo | Microsoft 365, Dynamics 365 | Apps ready-to-use |

**Recursos**:
- 📖 Lee: [[AZ-900 - Cloud Concepts#Modelos de Servicio (SPI)]]
- 🎥 Video: Busca "IaaS PaaS SaaS ejemplos" en YouTube

**Práctica**:
- ❓ 30 preguntas sobre service models (más difícil)
- Crea tu propia tabla comparativa

**Ejercicio mental**:
Para cada servicio, pregúntate: "¿Manejo el OS? ¿Manejo la infra?"
- Si manejo OS → IaaS
- Si no manejo OS → PaaS
- Si es app lista → SaaS

---

### 📅 Día 4: Shared Responsibility Model

**Tiempo**: 1 hora

**Contenido**:
- ¿Qué gestiona Microsoft vs qué gestionas tú?
- Responsabilidad por modelo (IaaS, PaaS, SaaS)

**Diagrama mental**:
```
SaaS: Microsoft maneja TODO excepto datos/usuarios
PaaS: Microsoft maneja infra, tú manejas app/datos
IaaS: Microsoft maneja hardware, tú manejas OS/app/datos
On-Prem: Tú manejas TODO
```

**Recursos**:
- 📖 Lee: [[AZ-900 - Cloud Concepts#Shared Responsibility Model]]
- 🎥 [Shared Responsibility Model Video](https://learn.microsoft.com/training/)

**Práctica**:
- ❓ 20 preguntas sobre responsabilidad
- Pregunta clave: "¿Quién es responsable de OS en PaaS?" (Microsoft)

---

### 📅 Día 5: Public, Private, Hybrid Cloud

**Tiempo**: 1 hora

**Contenido**:
- Public Cloud (Azure, AWS, GCP)
- Private Cloud (On-premises, Azure Stack)
- Hybrid Cloud (Mix de ambos)
- Multi-cloud

**Cuándo usar cada uno**:

| Tipo | Ventaja | Desventaja | Ejemplo |
|------|---------|------------|---------|
| **Public** | Económico, escalable | Menos control | Startups, apps web |
| **Private** | Control total, compliance | Caro, complejo | Bancos, gobierno |
| **Hybrid** | Lo mejor de ambos | Complejo de gestionar | Grandes empresas |

**Recursos**:
- 📖 Lee: [[AZ-900 - Cloud Concepts#Modelos de Cloud]]
- 📖 Lee: [[AZ-900 - Cloud Concepts#Tipos de Cloud Deployment]]

**Práctica**:
- ❓ 20 preguntas sobre deployment models

---

### 📅 Día 6: Repaso y Conexiones

**Tiempo**: 1 hora

**Contenido**:
- Re-leer [[AZ-900 - Cloud Concepts]] completo
- Crear mapa mental de conexiones
- Identificar dudas

**Actividades**:
1. **Sin mirar notas**, explica:
   - Los 6 beneficios de cloud
   - IaaS vs PaaS vs SaaS con ejemplos
   - Shared Responsibility Model

2. **Crear flashcards**:
   - Q: ¿Qué es Elasticity?
   - A: Auto-scaling automático según demanda

3. **Actualizar**:
   ```yaml
   status: completed  # Si te sientes confiado
   review_count: 2
   ```

**Práctica**:
- ❓ 30 preguntas mixtas de toda la semana

---

### 📅 Día 7: Examen Semanal #1

**Tiempo**: 1.5 horas

**Actividad**:
1. **Examen simulado** de Cloud Concepts (50 preguntas, 45 min)
2. **Revisar** respuestas incorrectas (30 min)
3. **Re-estudiar** conceptos fallados (15 min)

**Meta**: 80%+ (40/50 correctas)

**Si <80%**:
- Identifica conceptos débiles
- Re-lee esas secciones
- Posterga Semana 2 por 2-3 días

**Si ≥80%**:
- ✅ Cloud Concepts completado
- Listo para Semana 2

**Actualizar**:
```yaml
# En Practice Questions
domain: Cloud Concepts
total_questions: 50
correct_answers: 42
accuracy: 84%
```

---

## 🗓️ SEMANA 2: Azure Architecture & Services (25-30%)

> [!info] Objetivo de la Semana
> Conocer los servicios principales de Azure en profundidad.

### 📅 Día 8: Compute Services (Parte 1)

**Tiempo**: 1.5 horas

**Contenido**:
- Virtual Machines (VMs)
- Virtual Machine Scale Sets (VMSS)
- Availability Sets
- Availability Zones

**Conceptos clave**:
- VM = IaaS, control total del OS
- VMSS = Auto-scaling de VMs
- Availability Set = 99.95% SLA
- Availability Zones = 99.99% SLA (mejor)

**Recursos**:
- 📖 Lee: [[AZ-900 - Azure Architecture#Compute Services]]
- 🎥 Video: [Azure VMs Overview](https://learn.microsoft.com/training/)

**Práctica**:
- ❓ 25 preguntas sobre VMs
- Lab opcional: Crear una VM en Azure Portal (15 min)

---

### 📅 Día 9: Compute Services (Parte 2)

**Tiempo**: 1.5 horas

**Contenido**:
- Azure App Service
- Azure Functions (serverless)
- Azure Container Instances (ACI)
- Azure Kubernetes Service (AKS)

**Tabla comparativa**:

| Servicio | Tipo | Cuándo usar |
|----------|------|-------------|
| **VMs** | IaaS | Control total, lift-and-shift |
| **App Service** | PaaS | Web apps, APIs |
| **Functions** | PaaS/Serverless | Event-driven, microservicios |
| **Containers** | IaaS/PaaS | Portabilidad, microservicios |

**Recursos**:
- 📖 Lee: [[AZ-900 - Azure Architecture#App Service]]
- 📖 Lee: [[AZ-900 - Azure Architecture#Serverless]]

**Práctica**:
- ❓ 25 preguntas sobre compute services

---

### 📅 Día 10: Storage Services

**Tiempo**: 1.5 horas

**Contenido**:
- Storage Accounts
- Blob Storage (Hot, Cool, Archive)
- Azure Files
- Azure Queue Storage
- Azure Table Storage

**Conceptos clave**:
- **Blob**: Archivos no estructurados (imágenes, videos, backups)
- **Files**: File shares (SMB protocol)
- **Queue**: Mensajería async
- **Table**: NoSQL key-value store

**Tiers de Blob**:
- **Hot**: Acceso frecuente, más caro
- **Cool**: Acceso ocasional, 30+ días
- **Archive**: Raramente, 180+ días, más barato

**Redundancy**:
- LRS (Locally Redundant): 11 nines, single datacenter
- ZRS (Zone Redundant): 12 nines, 3 zonas
- GRS (Geo-Redundant): 16 nines, 2 regiones
- RA-GRS: GRS + read access en secondary

**Recursos**:
- 📖 Lee: [[AZ-900 - Azure Architecture#Storage Services]]
- Lab opcional: Crear storage account y upload blob

**Práctica**:
- ❓ 30 preguntas sobre storage (importante)

---

### 📅 Día 11: Networking Services

**Tiempo**: 1 hora

**Contenido**:
- Virtual Networks (VNet)
- VPN Gateway
- ExpressRoute
- Azure DNS
- Load Balancer

**Conceptos clave**:
- **VNet**: Red privada en Azure
- **VPN Gateway**: Conecta on-premises a Azure via Internet
- **ExpressRoute**: Conexión privada (NO va por Internet)
- **Load Balancer**: Distribuye tráfico entre VMs

**Diferencia clave**:
- VPN = Sobre Internet, más barato
- ExpressRoute = Privado, más caro, más seguro

**Recursos**:
- 📖 Lee: [[AZ-900 - Azure Architecture#Networking]]

**Práctica**:
- ❓ 20 preguntas sobre networking

---

### 📅 Día 12: Databases & Analytics

**Tiempo**: 1 hora

**Contenido**:
- Azure SQL Database
- Azure Cosmos DB
- Azure Database for MySQL/PostgreSQL
- Azure Synapse Analytics
- Azure HDInsight

**Cuándo usar cada uno**:

| Database | Tipo | Cuándo usar |
|----------|------|-------------|
| **SQL Database** | Relational | Apps tradicionales SQL |
| **Cosmos DB** | NoSQL | Global distribution, low latency |
| **MySQL/PostgreSQL** | Open-source | Apps con MySQL/PostgreSQL |
| **Synapse** | Data Warehouse | Analytics, Big Data |

**Recursos**:
- 📖 Lee: [[AZ-900 - Azure Architecture#Databases]]

**Práctica**:
- ❓ 20 preguntas sobre databases

---

### 📅 Día 13: Identity & Security

**Tiempo**: 1 hora

**Contenido**:
- Microsoft Entra ID (Azure AD)
- Multi-Factor Authentication (MFA)
- Conditional Access
- Azure Key Vault
- Azure Security Center
- Azure Sentinel

**Conceptos clave**:
- **Entra ID**: Identity provider (SSO, MFA)
- **MFA**: Autenticación de 2+ factores
- **Key Vault**: Almacenar secretos, keys, certificates
- **Security Center**: Posture management, recommendations
- **Sentinel**: SIEM (Security Information and Event Management)

**Recursos**:
- 📖 Lee: [[AZ-900 - Azure Architecture#Identity Services]]
- 📖 Lee: [[AZ-900 - Azure Architecture#Security Services]]

**Práctica**:
- ❓ 25 preguntas sobre security

---

### 📅 Día 14: Repaso y Examen Semanal #2

**Tiempo**: 2 horas

**Actividades**:
1. **Re-leer** [[AZ-900 - Azure Architecture]] completo (45 min)
2. **Crear tabla** de servicios:
   - Compute: VMs, App Service, Functions, Containers
   - Storage: Blob, Files, Queue, Table
   - Network: VNet, VPN, ExpressRoute
   - Database: SQL, Cosmos DB
   - Identity: Entra ID, MFA
   - Security: Key Vault, Security Center

3. **Examen simulado** (50 preguntas, 45 min)

**Meta**: 80%+ (40/50)

**Si <80%**:
- Revisa servicios que confundes
- Crea comparativas (ej: VPN vs ExpressRoute)

---

## 🗓️ SEMANA 3: Management & Governance (15-20%)

> [!info] Objetivo de la Semana
> Herramientas de gestión y gobernanza de Azure.

### 📅 Día 15: Herramientas de Gestión

**Tiempo**: 1 hora

**Contenido**:
- Azure Portal
- Azure CLI
- Azure PowerShell
- Azure Cloud Shell
- Azure Mobile App

**Cuándo usar cada una**:

| Herramienta | Cuándo usar |
|-------------|-------------|
| **Portal** | Tareas visuales, learning |
| **CLI** | Scripts bash, automation, cross-platform |
| **PowerShell** | Scripts, automation, Windows environments |
| **Cloud Shell** | CLI/PowerShell en browser, no install needed |
| **Mobile App** | Monitoring on-the-go |

**Recursos**:
- 📖 Lee: [[AZ-900 - Management#Herramientas de Gestión]]

**Práctica**:
- ❓ 15 preguntas sobre management tools

---

### 📅 Día 16: Azure Resource Manager (ARM)

**Tiempo**: 1 hora

**Contenido**:
- ¿Qué es ARM?
- ARM Templates (IaC)
- Resource Groups
- Management Groups
- Subscriptions

**Jerarquía de Azure**:
```
Management Groups
    ↓
Subscriptions
    ↓
Resource Groups
    ↓
Resources (VMs, Storage, etc.)
```

**Conceptos clave**:
- **Resource Group**: Contenedor lógico de recursos
- **Subscription**: Límite de billing y acceso
- **Management Group**: Organiza múltiples subscriptions
- **ARM Template**: JSON para deploy infra (IaC)

**Recursos**:
- 📖 Lee: [[AZ-900 - Management#Azure Resource Manager (ARM)]]

**Práctica**:
- ❓ 20 preguntas sobre ARM

---

### 📅 Día 17: RBAC, Policies, Locks

**Tiempo**: 1.5 horas (IMPORTANTE)

**Contenido**:
- Role-Based Access Control (RBAC)
- Azure Policy
- Resource Locks
- Tags

**RBAC Roles**:
- **Owner**: Acceso total + puede asignar roles
- **Contributor**: Puede crear/gestionar recursos (no asignar roles)
- **Reader**: Solo lectura
- **User Access Administrator**: Solo gestionar acceso

**Azure Policy**:
- **Audit**: Registra non-compliance
- **Deny**: Bloquea creación/modificación
- **Append**: Agrega valores
- **DeployIfNotExists**: Auto-deploy recursos

**Resource Locks**:
- **ReadOnly**: No modificar ni eliminar
- **CanNotDelete**: Puede modificar pero no eliminar

**Recursos**:
- 📖 Lee: [[AZ-900 - Management#RBAC]]
- 📖 Lee: [[AZ-900 - Management#Azure Policy]]

**Práctica**:
- ❓ 30 preguntas sobre governance (más difícil)

---

### 📅 Día 18: Monitoring & Advisors

**Tiempo**: 1 hora

**Contenido**:
- Azure Monitor
- Azure Service Health
- Azure Advisor
- Application Insights (mención)

**Conceptos clave**:
- **Azure Monitor**: Metrics, logs, alerts
- **Service Health**: Estado de servicios Azure
- **Advisor**: Recommendations (cost, security, reliability, performance)

**Azure Advisor Pilares**:
1. Cost Optimization
2. Security
3. Reliability
4. Operational Excellence
5. Performance

**Recursos**:
- 📖 Lee: [[AZ-900 - Management#Monitoring]]

**Práctica**:
- ❓ 20 preguntas sobre monitoring

---

### 📅 Día 19-20: Repaso Management

**Tiempo**: 2 horas

**Actividades**:
1. Re-leer [[AZ-900 - Management]] completo
2. Crear mapa mental de herramientas
3. Practicar diferencias:
   - RBAC vs Azure Policy
   - ReadOnly Lock vs CanNotDelete Lock
   - Azure Monitor vs Service Health

**Examen semanal** (40 preguntas, 40 min)

**Meta**: 80%+

---

### 📅 Día 21: Descanso

**Actividad**: NO estudiar intenso

- Light review de flashcards
- Ver video resumen de AZ-900
- Relajarse

---

## 🗓️ SEMANA 4: Pricing, Support & Repaso Final (25-30%)

> [!info] Objetivo de la Semana
> Dominar costos, SLAs, support y preparación final.

### 📅 Día 22: Pricing & Cost Management

**Tiempo**: 1.5 horas

**Contenido**:
- Factores que afectan precio
- Azure Pricing Calculator
- Total Cost of Ownership (TCO) Calculator
- Azure Cost Management + Billing
- Tags para cost tracking

**Factores de precio**:
1. **Resource type**: Cada servicio diferente precio
2. **Region**: Precios varían por ubicación
3. **Tier**: Standard vs Premium
4. **Usage meters**: Basado en consumo (CPU hours, storage GB, bandwidth)
5. **Bandwidth**: Ingress gratis, Egress cobra

**Herramientas**:
- **Pricing Calculator**: Estimar costos ANTES de crear recursos
- **TCO Calculator**: Comparar on-prem vs Azure
- **Cost Management**: Ver gastos reales, budgets, alerts

**Recursos**:
- 📖 Lee: [[AZ-900 - Pricing Support#Pricing]]
- 🔗 [Pricing Calculator](https://azure.microsoft.com/pricing/calculator/)
- 🔗 [TCO Calculator](https://azure.microsoft.com/pricing/tco/calculator/)

**Práctica**:
- ❓ 25 preguntas sobre pricing
- Ejercicio: Estimar costo de VM + Storage en Pricing Calculator

---

### 📅 Día 23: SLAs & Service Credits

**Tiempo**: 1 hora

**Contenido**:
- ¿Qué es un SLA?
- SLAs de servicios Azure
- Composite SLA (cálculo)
- Service Credits
- Cómo mejorar SLA

**SLAs comunes**:

| Servicio | Configuración | SLA |
|----------|---------------|-----|
| VM | Single instance (Premium SSD) | 99.9% |
| VM | Availability Set | 99.95% |
| VM | Availability Zones (2+) | 99.99% |
| SQL Database | Single database | 99.99% |
| Storage | LRS | 99.9% |
| Storage | GRS | 99.99% |

**Composite SLA** (cálculo):
Si tienes 2 servicios:
- Service A: 99.9% SLA
- Service B: 99.95% SLA

Composite SLA = 99.9% × 99.95% = 99.85%

**Service Credits**:
Si Azure no cumple SLA, recibes crédito:
- <99.9%: 10% crédito
- <99%: 25% crédito
- <95%: 100% crédito

**Cómo mejorar SLA**:
1. Usar Availability Zones
2. Redundancia (GRS vs LRS)
3. Multiple instances
4. Load Balancer

**Recursos**:
- 📖 Lee: [[AZ-900 - Pricing Support#SLAs]]

**Práctica**:
- ❓ 20 preguntas sobre SLAs
- Ejercicio: Calcular composite SLA de 3 servicios

---

### 📅 Día 24: Support Plans

**Tiempo**: 1 hora

**Contenido**:
- Azure Support Plans
- Azure Support tickets
- Knowledge Center
- Azure Community

**Support Plans**:

| Plan | Costo | Response Time | Support Scope |
|------|-------|---------------|---------------|
| **Basic** | Gratis | No tickets | Billing, subscription |
| **Developer** | $29/mes | <8h business hours | Dev/test |
| **Standard** | $100/mes | <1h critical | Production workloads |
| **Professional Direct** | $1000/mes | <1h critical + TAM | Enterprise, mission-critical |

**Severity Levels**:
- **A (Critical)**: Production down
- **B (High)**: Moderate impact
- **C (Minimal)**: General guidance

**Recursos**:
- 📖 Lee: [[AZ-900 - Pricing Support#Support]]

**Práctica**:
- ❓ 20 preguntas sobre support

---

### 📅 Día 25: Repaso de Pricing & Support

**Tiempo**: 1 hora

**Actividades**:
1. Re-leer [[AZ-900 - Pricing Support]]
2. Memorizar:
   - Support plans y precios
   - SLAs de servicios principales
   - Factores de pricing

**Examen parcial** (30 preguntas, 30 min)

**Meta**: 80%+

---

### 📅 Día 26: EXAMEN SIMULADO COMPLETO #1

**Tiempo**: 2 horas

**Actividad**:
1. **Examen simulado COMPLETO** (60 preguntas, 60 min)
   - Mezcla de los 4 dominios
   - Condiciones de examen real (sin pausas)
   - No usar notas

2. **Revisar TODAS las respuestas** (60 min)
   - Incluso las correctas
   - Leer explicaciones
   - Anotar conceptos débiles

**Meta**: 750/1000 (75%)

**Si <750**:
- Identifica dominio más débil
- Re-estudia ese dominio por 2-3 días más
- Posterga examen real

**Si ≥750**:
- ✅ Estás en buen camino
- Continúa con repaso

---

### 📅 Día 27: Repaso de Áreas Débiles

**Tiempo**: 2 horas

**Actividades**:
1. **Analizar simulacro**:
   - ¿Qué dominio tuve <80%?
   - ¿Qué tipo de preguntas fallé?

2. **Re-estudiar**:
   - Lee notas de dominios débiles
   - Responde 30 preguntas extra de esos dominios

3. **Crear flashcards**:
   - Conceptos que confundes
   - Comparativas (IaaS vs PaaS, VPN vs ExpressRoute, etc.)

**Recursos**:
- Abre [[AZ-900 Practice Questions Tracker.base]]
- Identifica temas con <80% accuracy
- Re-lee esas secciones

---

### 📅 Día 28: EXAMEN SIMULADO COMPLETO #2

**Tiempo**: 2 horas

**Actividad**:
Igual que Día 26, pero diferentes preguntas.

**Meta**: 800/1000 (80%)

**Si ≥800**:
- ✅ ¡Estás listo para el examen real!

**Si <800**:
- Considera postponer examen 3-5 días
- Re-estudia dominios débiles

---

### 📅 Día 29: Repaso Ligero

**Tiempo**: 1 hora

**Actividades**:
- Review [[AZ-900 - Quick Reference]] completo
- Repasar flashcards
- Leer lista de servicios Azure
- NO estudiar intenso
- Relajarse

**Checklist pre-examen**:
- [ ] Confirmar fecha/hora del examen
- [ ] ID válida preparada
- [ ] Si es online: Test de cámara/mic/internet
- [ ] Ambiente tranquilo sin distracciones
- [ ] Dormir bien (8 horas)

---

### 📅 Día 30: DÍA DEL EXAMEN 🎉

**Mañana del examen**:
- ✅ Desayunar bien
- ✅ Llegar 15 min antes (online) / 30 min antes (presencial)
- ✅ Revisar [[AZ-900 - Quick Reference]] por 10 minutos
- ✅ Respirar profundo
- ✅ Confiar en tu preparación

**Durante el examen**:
1. Lee TODAS las opciones antes de responder
2. Marca preguntas dudosas para revisar después
3. Gestiona el tiempo (60 min / 40-60 preguntas = 1 min/pregunta)
4. Si no sabes, elimina opciones incorrectas y adivina (no penaliza)

**Después del examen**:
- Recibes resultado inmediato
- Score report muestra % por dominio
- ¡Celebra! 🎉

---

## 📊 Tracking de Progreso

### Actualiza Semanalmente

Después de cada semana, actualiza:

```yaml
# En AZ-900 Home
current_week: 2  # Incrementa
```

Y en cada dominio:
```yaml
# Cuando completes un dominio
status: completed
```

### Usa las Bases

- [[AZ-900 Progress Tracker.base]] → Progreso general
- [[AZ-900 Review Schedule.base]] → Qué repasar
- [[AZ-900 Practice Questions Tracker.base]] → Tu accuracy

---

## 🎯 Métricas de Éxito

### Estás listo cuando:

- [ ] Los 4 dominios: `status: completed`
- [ ] Accuracy >80% en preguntas de CADA dominio
- [ ] Simulacro completo #1: ≥75%
- [ ] Simulacro completo #2: ≥80%
- [ ] Puedes explicar sin notas:
  - [ ] IaaS vs PaaS vs SaaS
  - [ ] Los 6 beneficios de cloud
  - [ ] Shared Responsibility Model
  - [ ] 5 compute services
  - [ ] 4 storage services
  - [ ] VPN vs ExpressRoute
  - [ ] RBAC roles principales
  - [ ] Support plans
  - [ ] Cómo calcular composite SLA

---

## 💡 Tips para el Éxito

### Tip #1: Consistencia
1 hora diaria durante 28 días > 7 horas un día.

### Tip #2: Active Recall
No re-leas pasivamente. Cierra las notas y explica en voz alta.

### Tip #3: Spaced Repetition
Usa [[AZ-900 Review Schedule.base]] para repasar en intervalos óptimos.

### Tip #4: Practice Questions
La clave del AZ-900 es práctica. Mínimo 300 preguntas en total.

### Tip #5: No Memorizices, Entiende
El examen evalúa **comprensión**, no memorización.

### Tip #6: Azure Portal (Opcional)
15 minutos explorando Azure Portal valen más que 2 horas leyendo.

---

## 🆘 Si Te Atrasas

### Opción 1: Plan de 3 Semanas
Estudia 1.5-2 horas diarias:
- Semana 1: Cloud Concepts + Architecture
- Semana 2: Management + Pricing
- Semana 3: Repaso intensivo + simulacros

### Opción 2: Plan de 2 Semanas (Intensivo)
Solo si tienes experiencia con cloud:
- 2-3 horas diarias
- Enfoque en practice questions
- No recomendado para principiantes

### Opción 3: Postpone el Examen
Si no alcanzas 80% en simulacros, postpone 1-2 semanas.
No pierdas $99 + confianza.

---

## 🎉 Después de Aprobar

1. **Celebra** 🎉
2. **Actualiza LinkedIn** con tu certificación
3. **Descansa** 1-2 semanas
4. **Decide**: ¿AZ-104 next? (recomendado)
5. **Vuelve a este vault** cuando empieces AZ-104

---

## 📚 Recursos Adicionales

### Gratis
- [Microsoft Learn AZ-900](https://learn.microsoft.com/certifications/exams/az-900)
- [Azure Free Account](https://azure.microsoft.com/free) - $200 crédito
- [AZ-900 Study Guide PDF](https://learn.microsoft.com/certifications/resources/study-guides/az-900)

### Pagos (Opcional)
- Whizlabs Practice Tests ($15) - 300+ preguntas
- Udemy AZ-900 Course (~$15 en sale)
- Microsoft Official Practice Test ($99)

---

**Plan creado**: 2026-04-23
**Última actualización**: 2026-04-23
**Versión**: 1.0

*¡Éxito en tu certificación AZ-900! Nos vemos en AZ-104. 🚀*

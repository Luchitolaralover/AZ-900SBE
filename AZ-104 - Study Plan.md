---
title: "AZ-104 - Plan de Estudio"
date: 2026-04-23
tags:
  - az-104
  - study-plan
  - planning
exam_date: 
study_start: 2026-04-23
---

# Plan de Estudio AZ-104

> [!success] Sistema de Aprendizaje Estructurado
> Plan de 8 semanas para aprobar el AZ-104 con enfoque práctico y teórico balanceado.

## Metodología de Estudio

### Ciclo de Aprendizaje
```mermaid
graph LR
    A[Leer Teoría] --> B[Ver Videos]
    B --> C[Hacer Labs]
    C --> D[Preguntas Práctica]
    D --> E[Repaso Espaciado]
    E --> F[Evaluación]
    F -.->|Repasar débiles| A
    
    style A fill:#007bff
    style C fill:#28a745
    style E fill:#ffc107
    style F fill:#dc3545
```

### Reglas de Estudio

> [!tip] Reglas para Máximo Aprovechamiento
> 1. **2 horas diarias** mínimo (1h teoría, 1h práctica)
> 2. **Labs hands-on** cada día (usa free tier)
> 3. **Repaso espaciado** con [[Review Schedule.base]]
> 4. **Preguntas diarias** mínimo 20 preguntas
> 5. **Descanso** 1 día a la semana

## Cronograma de 8 Semanas

### Semana 1: Identity and Governance
**Objetivo**: Dominar Entra ID, RBAC y Azure Policy

- [ ] **Día 1-2**: Entra ID (usuarios, grupos, SSPR)
  - Leer: [[AZ-104 - Identity and Governance#1. Microsoft Entra ID (Azure AD)]]
  - Lab: Crear usuarios, grupos dinámicos, configure SSPR
  - Preguntas: 20 sobre Entra ID

- [ ] **Día 3-4**: RBAC
  - Leer: [[AZ-104 - Identity and Governance#2. Role-Based Access Control (RBAC)]]
  - Lab: Asignar built-in roles, crear custom role
  - Preguntas: 20 sobre RBAC

- [ ] **Día 5**: Azure Policy y Management Groups
  - Leer: [[AZ-104 - Identity and Governance#3. Azure Policy]]
  - Lab: Crear policy para enforce tags
  - Preguntas: 20 sobre policies

- [ ] **Día 6**: Subscriptions y Resource Groups
  - Leer: [[AZ-104 - Identity and Governance#5. Subscriptions]]
  - Lab: Crear management groups hierarchy, apply locks
  - Preguntas: 20 preguntas mixtas

- [ ] **Día 7**: Repaso y evaluación semanal
  - Review flashcards
  - Examen simulado dominio 1 (30 preguntas)
  - Identificar áreas débiles

**Meta semanal**: 80%+ en preguntas de Identity & Governance

---

### Semana 2: Storage
**Objetivo**: Storage accounts, blob, files, backup

- [ ] **Día 1-2**: Storage Accounts
  - Leer: [[AZ-104 - Storage#1. Storage Accounts]]
  - Lab: Crear storage con diferentes SKUs, configure redundancy
  - Preguntas: 20 sobre storage accounts

- [ ] **Día 3-4**: Blob Storage
  - Leer: [[AZ-104 - Storage#2. Blob Storage]]
  - Lab: Upload blobs, configure access tiers, lifecycle policy
  - Preguntas: 20 sobre blobs

- [ ] **Día 5**: Azure Files
  - Leer: [[AZ-104 - Storage#3. Azure Files]]
  - Lab: Crear file share, montar en Windows/Linux, File Sync
  - Preguntas: 20 sobre Azure Files

- [ ] **Día 6**: Backup
  - Leer: [[AZ-104 - Storage#5. Azure Backup]]
  - Lab: Configure VM backup, restore file
  - Preguntas: 20 sobre backup

- [ ] **Día 7**: Repaso semanal
  - Examen simulado dominio 2 (30 preguntas)
  - Review dominio 1 (repaso espaciado)

**Meta semanal**: 80%+ en Storage

---

### Semana 3-4: Compute (EL MÁS IMPORTANTE)
**Objetivo**: VMs, VMSS, App Service, containers

#### Semana 3

- [ ] **Día 1-2**: Virtual Machines
  - Leer: [[AZ-104 - Compute#1. Virtual Machines (VMs)]]
  - Lab: Crear VM, configure availability set, attach disks
  - Preguntas: 25 sobre VMs

- [ ] **Día 3-4**: VMSS
  - Leer: [[AZ-104 - Compute#1. Virtual Machines (VMs)|VMSS section]]
  - Lab: Deploy VMSS con autoscaling, test scaling
  - Preguntas: 25 sobre VMSS

- [ ] **Día 5**: VM Extensions y Management
  - Leer: [[AZ-104 - Compute#5. VM Management]]
  - Lab: Custom script extension, Azure Bastion
  - Preguntas: 20 sobre VM management

- [ ] **Día 6-7**: Repaso y labs adicionales
  - Lab complejo: Multi-tier app con VMs
  - Examen simulado parcial (40 preguntas)

#### Semana 4

- [ ] **Día 1-2**: App Service
  - Leer: [[AZ-104 - Compute#2. Azure App Service]]
  - Lab: Deploy web app, configure deployment slots, swap
  - Preguntas: 25 sobre App Service

- [ ] **Día 3**: Containers (ACI y AKS básico)
  - Leer: [[AZ-104 - Compute#3. Azure Container Instances (ACI)]]
  - Lab: Deploy container en ACI, básico de AKS
  - Preguntas: 20 sobre containers

- [ ] **Día 4**: Backup y DR
  - Leer: [[AZ-104 - Compute#6. Backup y Disaster Recovery]]
  - Lab: Configure ASR, test failover
  - Preguntas: 20 sobre DR

- [ ] **Día 5-7**: Repaso intensivo Compute
  - Labs complejos combinados
  - Examen simulado dominio 3 (50 preguntas)
  - Review dominios 1-2

**Meta semanal**: 85%+ en Compute (dominio más pesado)

---

### Semana 5: Virtual Networking
**Objetivo**: VNets, NSGs, load balancing, VPN

- [ ] **Día 1-2**: VNets y Subnets
  - Leer: [[AZ-104 - Virtual Networking#1. Virtual Networks (VNets)]]
  - Lab: Crear VNets con múltiples subnets, NSG rules
  - Preguntas: 25 sobre VNets

- [ ] **Día 3**: VNet Peering y DNS
  - Leer: [[AZ-104 - Virtual Networking#3. VNet Peering]]
  - Lab: Global peering, private DNS zones
  - Preguntas: 20 sobre peering

- [ ] **Día 4**: Load Balancing
  - Leer: [[AZ-104 - Virtual Networking#5. Load Balancing]]
  - Lab: Azure LB, Application Gateway
  - Preguntas: 20 sobre load balancing

- [ ] **Día 5**: VPN y ExpressRoute
  - Leer: [[AZ-104 - Virtual Networking#6. VPN Gateway]]
  - Lab: Configure P2S VPN
  - Preguntas: 20 sobre connectivity

- [ ] **Día 6**: Network Watcher
  - Leer: [[AZ-104 - Virtual Networking#10. Network Watcher]]
  - Lab: Troubleshooting con IP Flow Verify, NSG flow logs
  - Preguntas: 20 sobre monitoring

- [ ] **Día 7**: Repaso semanal
  - Examen simulado dominio 4 (30 preguntas)
  - Review dominios anteriores

**Meta semanal**: 80%+ en Networking

---

### Semana 6: Monitoring and Maintenance
**Objetivo**: Azure Monitor, backup, cost management

- [ ] **Día 1-2**: Azure Monitor y Log Analytics
  - Leer: [[AZ-104 - Monitoring and Maintenance#1. Azure Monitor]]
  - Lab: Crear workspace, escribir KQL queries
  - Preguntas: 25 sobre monitoring

- [ ] **Día 3**: Alerts y Action Groups
  - Leer: [[AZ-104 - Monitoring and Maintenance#3. Alerts]]
  - Lab: Metric alerts, log alerts, configure action groups
  - Preguntas: 20 sobre alerts

- [ ] **Día 4**: Application Insights
  - Leer: [[AZ-104 - Monitoring and Maintenance#4. Application Insights]]
  - Lab: Enable App Insights, availability tests
  - Preguntas: 20 sobre App Insights

- [ ] **Día 5**: Cost Management
  - Leer: [[AZ-104 - Monitoring and Maintenance#10. Cost Management]]
  - Lab: Cost analysis, create budgets, review Advisor
  - Preguntas: 20 sobre costs

- [ ] **Día 6**: Update Management
  - Leer: [[AZ-104 - Monitoring and Maintenance#7. Update Management]]
  - Lab: Configure update management
  - Preguntas: 20 sobre maintenance

- [ ] **Día 7**: Repaso semanal
  - Examen simulado dominio 5 (40 preguntas)
  - Review débiles

**Meta semanal**: 80%+ en Monitoring

---

### Semana 7: Práctica Intensiva
**Objetivo**: Labs complejos y simulacros completos

- [ ] **Día 1**: Lab Multi-Tier Application
  - Frontend (App Service) + Backend (VMs) + Database + Storage
  - Networking (VNet, NSG, LB)
  - Monitoring (Log Analytics, alerts)

- [ ] **Día 2**: Lab Disaster Recovery
  - Configure ASR para multi-VM app
  - Test failover y failback
  - Backup policies

- [ ] **Día 3**: Lab Security Hardening
  - RBAC granular
  - Azure Policy enforcement
  - Private endpoints
  - NSG hardening

- [ ] **Día 4**: Examen Simulado Completo #1
  - 60 preguntas, 120 minutos
  - Evaluar performance por dominio
  - Identificar gaps

- [ ] **Día 5**: Review Errores Simulacro #1
  - Estudiar cada respuesta incorrecta
  - Labs adicionales en áreas débiles

- [ ] **Día 6**: Examen Simulado Completo #2
  - 60 preguntas, diferentes
  - Target: 75%+

- [ ] **Día 7**: Review y Descanso
  - Light review de flashcards
  - No study intenso

**Meta semanal**: 75%+ en simulacros completos

---

### Semana 8: Repaso Final
**Objetivo**: Consolidar conocimientos y máxima confianza

- [ ] **Día 1-2**: Repaso por Dominio
  - Review [[AZ-104 - Quick Reference]]
  - Flashcards de todos los dominios
  - Focus en áreas <75%

- [ ] **Día 3**: PowerShell y Azure CLI
  - Memorizar comandos esenciales
  - Practice con CLI/PowerShell

- [ ] **Día 4**: Examen Simulado Completo #3
  - 60 preguntas
  - Target: 80%+

- [ ] **Día 5**: KQL Queries y Troubleshooting
  - Practice KQL queries comunes
  - Troubleshooting scenarios

- [ ] **Día 6**: Examen Simulado Completo #4
  - 60 preguntas
  - Target: 85%+

- [ ] **Día 7**: Día antes del examen
  - Light review
  - [[AZ-104 - Quick Reference]] completo
  - Dormir bien
  - **NO** estudiar intenso

**Meta semanal**: 85%+ consistente en simulacros

---

## Recursos de Estudio

### Microsoft Learn (Gratis)
- [AZ-104 Learning Path](https://learn.microsoft.com/en-us/certifications/exams/az-104)
- Módulos interactivos con labs sandbox

### Microsoft Docs
- [Azure Documentation](https://docs.microsoft.com/azure)
- Referencia oficial

### Practice Questions
- [[AZ-104 - Practice Questions]]
- [[Practice Questions Tracker.base|Question Tracker]]

### Labs
- [[AZ-104 - Practice Labs]]
- Azure Free Tier (12 meses gratis)
- Azure Sandbox de Microsoft Learn

### Videos (Opcional)
- John Savill YouTube (deep technical)
- Microsoft Virtual Training Days

---

## Tracking de Progreso

### Bases de Obsidian
- [[Study Progress Tracker.base]] - Progreso por dominio
- [[Practice Questions Tracker.base]] - Análisis de preguntas
- [[Review Schedule.base]] - Sistema de repaso espaciado

### Métricas Clave

> [!info] Indicadores de Preparación
> - [ ] 80%+ en preguntas de CADA dominio
> - [ ] 85%+ en simulacros completos
> - [ ] Todos los labs prácticos completados
> - [ ] <5% de áreas débiles sin revisar
> - [ ] Comandos CLI/PowerShell memorizados

## Sistema de Repaso Espaciado

### Intervalos de Repaso
- **1er repaso**: 1 día después
- **2do repaso**: 3 días después
- **3er repaso**: 7 días después
- **4to repaso**: 14 días después
- **5to repaso**: 30 días después

Usa [[Review Schedule.base]] para tracking automático.

### Flashcards
Crear flashcards para:
- Comandos CLI/PowerShell
- SLAs y límites
- Diferencias entre servicios (LB vs App Gateway, etc.)
- Troubleshooting steps

---

## Checklist Pre-Examen

> [!success] 48 Horas Antes
> - [ ] Confirmar fecha/hora del examen
> - [ ] Test de equipo (cámara, mic, internet)
> - [ ] ID válida preparada
> - [ ] Review [[AZ-104 - Quick Reference]] completo
> - [ ] Last practice test >85%

> [!warning] Día del Examen
> - [ ] Dormir bien (7-8 horas)
> - [ ] Desayunar bien
> - [ ] Llegar 15 min antes (online) / 30 min antes (presencial)
> - [ ] Ambiente tranquilo (sin distracciones)
> - [ ] Botella de agua
> - [ ] **Respirar y confiar en tu preparación**

---

## Notas de Motivación

> [!quote] Recuerda
> El AZ-104 NO es un examen de memorización. Es un examen de **entendimiento profundo** y **aplicación práctica**.
> 
> Si puedes hacer los labs sin mirar documentación, estás listo.

**Consistency > Intensity**

8 semanas de 2 horas diarias = 112 horas de estudio
+ Labs hands-on = **Aprobación garantizada**

---

**Plan creado**: 2026-04-23
**Exam target date**: {{EXAM_DATE}}
**Current week**: Week 0 (Pre-study)

Actualiza este documento semanalmente con tu progreso.

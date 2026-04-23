---
title: "AZ-900 - Cloud Concepts"
date: 2026-04-23
tags:
  - az-900
  - domain-1
  - cloud-fundamentals
status: not-started
weight: "25-30%"
difficulty: easy
last_review: 
review_count: 0
aliases:
  - Conceptos de Nube
  - Cloud Concepts
---

# Cloud Concepts

> [!info] Dominio 1 - 25-30% del examen
> Incluye: Beneficios cloud, modelos de servicio, tipos de cloud

## ¿Qué es Cloud Computing?

Entrega de servicios de computación bajo demanda a través de internet con **pago por uso**.

## Beneficios de Cloud

> [!tip] High Availability (Alta Disponibilidad)
> Los servicios en cloud ofrecen uptime garantizado con redundancia geográfica.

> [!tip] Scalability (Escalabilidad)
> Escalar recursos vertical u horizontalmente según demanda.

> [!tip] Elasticity (Elasticidad)
> Auto-escalado automático para adaptarse a la carga.

> [!tip] Agility (Agilidad)
> Desplegar recursos en minutos, no semanas.

> [!tip] Geo-distribution (Distribución Geográfica)
> Datos en múltiples regiones para baja latencia y compliance.

> [!tip] Disaster Recovery (Recuperación ante Desastres)
> Backup y failover automático.

## Modelos de Cloud

| Modelo | Descripción | Ejemplo |
|--------|-------------|---------|
| **Public Cloud** | Recursos compartidos públicamente | Azure, AWS, GCP |
| **Private Cloud** | Infra dedicada a una organización | Azure Stack |
| **Hybrid Cloud** | Mix de on-prem + cloud | Azure Arc |
| **Multi-cloud** | Múltiples proveedores cloud | Azure + AWS |

## Modelos de Servicio (SPI)

```mermaid
graph TD
    A[On-Premise] --> B[IAAS]
    B --> C[PAAS]
    C --> D[SAAS]
    A["Todo lo manejas tú"]
    B["Infraestructura\n(VMs, Red, Storage)"]
    C["Plataforma\n(Runtime, DB, DevOps)"]
    D["Software\n(Aplicaciones готовы)"]
```

### IaaS - Infrastructure as a Service
- **Control total** sobre infraestructura
- Ej: Azure Virtual Machines, VNet, Storage
- Similar a on-prem pero gestionado por provider

### PaaS - Platform as a Service
- **No manejas infra**, solo tu código
- Ej: Azure App Service, Azure SQL, Functions
- Ideal para desarrollo rápido

### SaaS - Software as a Service
- **Aplicaciones listas para usar**
- Ej: Microsoft 365, Dynamics 365, Teams
- Pago por suscripción

## Tipos de Cloud Deployment

| Tipo | Uso |
|------|-----|
| **Public** | Recursos públicos en data centers compartidos |
| **Private** | Data centers dedicados, mayor control |
| **Hybrid** | Combina flexibilidad cloud con control on-prem |
| **Community** | Compartido entre organizaciones con mismos requisitos |

## Shared Responsibility Model

```mermaid
graph TB
    A[On-Premise] --> B[Responsabilidad del Cliente]
    B --> C[Responsabilidad Compartida]
    C --> D[IaaS]
    D --> E[Paas]
    E --> F[Saas]
    A -.->|100% cliente| A
    F -.->|100% provider| F
```

> [!warning] Importante
> A mayor abstracción (SaaS), menos control pero menos responsabilidad para ti.

## Consumption-based Model

Cloud funciona como **Utility Model**:
- Pagas solo lo que usas
- Sin costos iniciales (CapEx → OpEx)
- OpEx = Gastos operativos

> [!question] CapEx vs OpEx
> - **CapEx**: Gastos de capital upfront (hardware, edificios)
> - **OpEx**: Gastos operativos según se usan (cloud, servicios)

## Conceptos Clave

- [[Cloud Benefits]]: Disponibilidad, escalabilidad, elasticidad, agilidad
- [[Cloud Deployment Models]]: Public, Private, Hybrid
- [[Service Models]]: IaaS, PaaS, SaaS
- [[Shared Responsibility]]: Quién es responsable de qué

## Links Relacionados

- [[Home]] - Volver al inicio
- [[AZ-900 - Azure Architecture]] - Siguiente dominio
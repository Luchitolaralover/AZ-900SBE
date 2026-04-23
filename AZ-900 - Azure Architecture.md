---
title: "AZ-900 - Azure Architecture"
date: 2026-04-23
tags:
  - az-900
  - domain-2
  - azure-architecture
status: not-started
weight: "25-30%"
difficulty: medium
last_review: 
review_count: 0
aliases:
  - Arquitectura Azure
  - Azure Architecture
---

# Azure Architecture

> [!info] Dominio 2 - 25-30% del examen
> Incluye: Regiones, recursos, servicios core

## Regiones y Availability Zones

### Regions (Regiones)
- **Ubicaciones geográficas** con múltiples data centers
- Cada región tiene **mínimo 3 Availability Zones**
- Low latency connectivity entre zonas

### Availability Zones
Protección contra fallos físicos mediante:
- Data centers **físicamente separados**
- **Red独立** entre zonas
- Uptime de 99.99% SLA

> [!tip] Escenario
> Si una zona falla, tus recursos pueden fail-over a otra automáticamente.

## Recursos de Azure

### Hierarchy de Azure

```mermaid
graph TD
    A[Management Groups] --> B[Subscriptions]
    B --> C[Resource Groups]
    C --> D[Resources]
    A -.->|Límite| B
    B -.->|Facturación| C
    C -.->|Contenedor| D
```

**Jerarquía:**
1. **Management Groups** → Organizar múltiples suscripciones
2. **Subscriptions** → Límites de facturación/recursos
3. **Resource Groups** → Contenedor lógico de recursos
4. **Resources** → Servicios individuales (VMs, Storage, etc.)

> [!note] Resource Groups
> - Todos los recursos deben estar en **un solo grupo**
> - El grupo puede contener recursos de **diferentes regiones**
> - Eliminar RG = elimina todos los recursos dentro

## Servicios Core de Azure

### Compute (Computación)

| Servicio | Descripción | Cuándo usarlo |
|----------|-------------|---------------|
| **Azure Virtual Machines** | IaaS - VMs Windows/Linux | Servidores custom |
| **Azure App Service** | PaaS - Hosting web | Apps web/.NET/Python |
| **Azure Functions** | Serverless | Funciones event-driven |
| **Azure Kubernetes Service (AKS)** | Contenedores orquestados | Microservicios |

### Networking (Redes)

| Servicio | Descripción |
|----------|-------------|
| **Azure Virtual Network (VNet)** | Red privada virtual |
| **Azure Load Balancer** | Balanceador L4 (TCP/UDP) |
| **Azure Application Gateway** | Balanceador L7 con WAF |
| **Azure VPN Gateway** | Conexión VPN site-to-site |
| **Azure ExpressRoute** | Conexión dedicada privada |
| **Azure DNS** | Servicio de DNS |

### Storage

| Servicio | Uso |
|----------|-----|
| **Azure Blob Storage** | Archivos no estructurados (imágenes, videos) |
| **Azure Files** | File shares SMB/NFS |
| **Azure Queue Storage** | Colas de mensajes |
| **Azure Table Storage** | NoSQL key-value |
| **Azure Disk Storage** | Discos para VMs |

### Databases

| Servicio | Tipo |
|----------|------|
| **Azure SQL** | Relational (SQL Server managed) |
| **Azure Cosmos DB** | NoSQL globally distributed |
| **Azure Database for MySQL/PostgreSQL** | Open-source databases |
| **Azure Cache for Redis** | In-memory cache |

### AI & Analytics

| Servicio | Descripción |
|----------|-------------|
| **Azure AI Services** | Cognitive Services (vision, language) |
| **Azure Machine Learning** | ML studio |
| **Azure Synapse Analytics** | Enterprise data warehouse |
| **Azure Databricks** | Apache Spark analytics |

## Azure Resource Manager (ARM)

### ¿Qué es ARM?
Modelo de **despliegue y gestión** declarativo.

```mermaid
graph LR
    A[Plantilla ARM] --> B[ARM]
    B --> C[Infraestructura Azure]
    C --> D[Recursos Provisionados]
```

**Beneficios:**
- **Idempotente**: Mismo resultado cada vez
- **Repeatable**: Despliegue consistente
- **Declarative**: Describes qué, no cómo

## Azure Marketplace

Tienda de soluciones **pre-configuradas**:
- Imágenes de VMs
- Appliances virtuales (firewalls, etc.)
- Aplicaciones SaaS
- Containers

## Links Relacionados

- [[Home]] - Volver al inicio
- [[AZ-900 - Cloud Concepts]] - Dominio anterior
- [[AZ-900 - Management]] - Siguiente dominio
---
title: "AZ-900 - Quick Reference"
date: 2026-04-23
tags:
  - quick-reference
  - cheatsheet
aliases:
  - Cheat Sheet
---

# Quick Reference - AZ-900

> [!abstract] Todo lo esencial en un solo lugar

## Modelos de Servicio

| Modelo | Control | Ejemplos Azure |
|--------|---------|---------------|
| **IaaS** | Infra (VMs, Red, Storage) | VMs, VNet |
| **PaaS** | Código y datos | App Service, SQL |
| **SaaS** | Nada (listo para usar) | M365, Teams |

## Shared Responsibility

```
On-Prem   ─────────────────────────────────────────────►  Cloud
100% cliente ◄─────────────────── 100% provider

[On-Prem] [IaaS] [PaaS] [SaaS] [Cloud (100% MS)]
```

## Jerarquía Azure

```
Management Groups
    └── Subscriptions
        └── Resource Groups
            └── Resources
```

## Regiones y Zonas

- **Region**: Área geográfica (min 3 AZ)
- **Availability Zone**: Data centers separados
- **Region Pair**: Par de regiones para DR (ej: East US ↔ West US)

## Servicios Core

### Compute
- **VMs** - IaaS
- **App Service** - PaaS web
- **Functions** - Serverless
- **AKS** - Containers

### Networking
- **VNet** - Redes privadas
- **Load Balancer** - L4
- **App Gateway** - L7 + WAF
- **ExpressRoute** - Conexión privada

### Storage
- **Blob** - Archivos/imágenes
- **Files** - File shares SMB
- **Queue** - Mensajería
- **Disk** - Discos VMs

### Databases
- **SQL** - Relational
- **Cosmos DB** - NoSQL global
- **MySQL/PostgreSQL** - Open source
- **Redis Cache** - In-memory

## Herramientas de Gestión

| Herramienta | Uso |
|-------------|-----|
| **Portal** | GUI web |
| **CLI** | Scripts bash |
| **PowerShell** | Scripts Windows |
| **ARM Templates** | Infrastructure as Code |

## RBAC Roles Principales

| Rol | Permisos |
|-----|----------|
| **Owner** | Todo + delegar |
| **Contributor** | Todo (no delegar) |
| **Reader** | Solo lectura |
| **User Access Admin** | Gestionar permisos |

## Azure Policy Effects

- **Deny** - Bloquea
- **Audit** - Registra
- **Append** - Agrega datos

## SLA Quick

| Servicio | SLA |
|----------|-----|
| Single VM | 99.9% |
| Multi-VM | 99.95% |
| Storage ZRS | 99.99% |
| SQL | 99.99% |

## Support Plans

| Plan | Tiempo |
|------|--------|
| **Basic** | Gratis |
| **Developer** | < 8 hrs |
| **Pro-Direct** | < 1 hr |
| **Premier** | < 1 hr + TAM |

## Pricing Calculator

Usa **before** deploy para estimar:
- Region selection
- Resource type
- Usage meters
- Tier selection

## TCO Calculator

Compara: on-prem vs Azure
Incluye: facilities, power, hardware, labor, licenses

## Links

- [[Home]] - Inicio
- [[AZ-900 - Cloud Concepts]] - Dominio 1
- [[AZ-900 - Azure Architecture]] - Dominio 2
- [[AZ-900 - Management]] - Dominio 3
- [[AZ-900 - Pricing Support]] - Dominio 4
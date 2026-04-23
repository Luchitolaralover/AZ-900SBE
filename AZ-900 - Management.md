---
title: "AZ-900 - Management"
date: 2026-04-23
tags:
  - az-900
  - domain-3
  - management
  - governance
status: not-started
weight: "15-20%"
difficulty: medium
last_review: 
review_count: 0
aliases:
  - Gestión Azure
  - Management and Governance
---

# Management

> [!info] Dominio 3 - 15-20% del examen
> Incluye: Azure Portal, CLI, PowerShell, ARM, RBAC, Policies

## Herramientas de Gestión

### Azure Portal
- GUI web para **todas** las operaciones
- Ideal para **tareas visuales** y aprende
- Limitado para automatización

### Azure CLI
- Interfaz de **línea de comandos** cross-platform
- Scripts bash para automatización
- `az vm create`, `az storage account create`

### Azure PowerShell
- Cmdlets de PowerShell para Azure
- Ideal para entornos **Windows**
- `New-AzVm`, `Get-AzResource`

### Azure Mobile App
- Gestionar Azure desde **iOS/Android**
- Monitoreo y alertas
- Operaciones básicas

> [!tip] Elección de herramienta
> - **Portal**: Learning, visual, primero
> - **CLI/PowerShell**: Automatización, scripts
> - **Mobile**: Monitoreo rápido

## Azure Resource Manager (ARM)

### Beneficios Clave

```mermaid
graph LR
    A[ARM] --> B[Estado Consistente]
    A --> C[Declarative Templates]
    A --> D[Dependency Tracking]
    A --> E[Role-based Access]
```

- ✅ Estado consistente entre despliegues
- ✅ Plantillas reutilizables (Infrastructure as Code)
- ✅ Tracking de dependencias
- ✅ Control de acceso integrado (RBAC)
- ✅ Tags para organización

### Azure Resource Manager Templates

Plantillas JSON declarativas:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2021-09-01",
      "name": "mystorageaccount",
      "location": "eastus",
      "sku": { "name": "Standard_LRS" }
    }
  ]
}
```

## Azure Advisor

**Best practices advisor** personalizado:

- **Security**: Recomendaciones de seguridad
- **High Availability**: Alta disponibilidad
- **Performance**: Optimización de rendimiento
- **Cost**: Reducción de costos
- **Operational Excellence**: Excelencia operativa

> [!note] Gratis y automático
> Azure Advisor analiza tus recursos y sugiere mejoras sin costo adicional.

## Role-Based Access Control (RBAC)

### Conceptos de RBAC

```mermaid
graph TD
    A[Security Principal] --> B[Role Definition]
    A --> C[Scope]
    B --> D[Permissions]
    C --> D
    B -->|Asignado a| A
```

**Security Principals:**
- **User**: Cuenta individual
- **Group**: Grupo de usuarios
- **Service Principal**: Aplicación/servicio
- **Managed Identity**: Identidad Azure

### Built-in Roles Comunes

| Rol | Descripción |
|-----|-------------|
| **Owner** | Control total + delegar |
| **Contributor** | Crear/gestionar (no delegar) |
| **Reader** | Solo lectura |
| **User Access Administrator** | Gestionar acceso |

### Scope Jerárquico

```
Management Group
    └── Subscription
        └── Resource Group
            └── Resource
```

Permisos se **heredan** hacia abajo (Less → More specific)

> [!warning] Principio de Mínimo Privilegio
> Asigna solo los permisos **mínimos necesarios** para完成任务.

## Azure Policy

**Reglas de cumplimiento** a nivel de recursos:

```mermaid
graph TD
    A[Azure Policy] --> B[Evaluación]
    B --> C[¿Cumple?]
    C -->|Sí| D[Permitir]
    C -->|No| E[Bloquear o Remediar]
```

**Tipos de effect:**
- **Deny**: Bloquea creación si no cumple
- **Audit**: Solo registra si no cumple
- **Append**: Agrega info adicional

**Iniciativas:**
Grupo de políticas (como "ISO 27001 compliance")

## Azure Resource Locks

Protección contra **eliminación/modificación accidental**:

| Tipo | Efecto |
|------|--------|
| **Read-only** | No se puede modificar ni eliminar |
| **CanNotDelete** | No se puede eliminar |

> [!tip] Aplicar a recursos críticos
> Bloquea recursos de producción para prevenir accidentes.

## Links Relacionados

- [[Home]] - Volver al inicio
- [[AZ-900 - Azure Architecture]] - Dominio anterior
- [[AZ-900 - Pricing Support]] - Siguiente dominio
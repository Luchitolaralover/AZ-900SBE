---
title: "AZ-104 - Identity and Governance"
date: 2026-04-23
tags:
  - az-104
  - domain-1
  - identity
  - governance
  - entra-id
  - rbac
status: not-started
weight: 20-25%
difficulty: medium
aliases:
  - Identity and Governance
  - Entra ID
---

# Identity and Governance (20-25%)

> [!info] Dominio 1 del AZ-104
> Gestión de identidades, usuarios, grupos, RBAC, Azure Policy y governance.

## Contenido del Dominio

### 1. Microsoft Entra ID (Azure AD)

#### Usuarios y Grupos
- **User accounts**: Cloud, synchronized, guest users
- **Group types**: Security groups, Microsoft 365 groups
- **Dynamic groups**: Reglas basadas en atributos
- **Administrative units**: Delegación de administración

> [!example] Crear usuario con Azure CLI
> ```bash
> az ad user create \
>   --display-name "John Doe" \
>   --user-principal-name john@contoso.com \
>   --password "ComplexP@ssw0rd!"
> ```

#### Self-Service Password Reset (SSPR)
- Configuración de métodos de autenticación
- Políticas de reset
- Writeback a AD on-premises

### 2. Role-Based Access Control (RBAC)

#### Built-in Roles
| Role | Descripción | Scope |
|------|-------------|-------|
| **Owner** | Acceso total + puede asignar roles | Todos los recursos |
| **Contributor** | Crear/gestionar recursos (no asignar roles) | Todos los recursos |
| **Reader** | Solo lectura | Todos los recursos |
| **User Access Administrator** | Gestionar acceso sin gestionar recursos | Access management |

#### Custom Roles
```json
{
  "Name": "Virtual Machine Operator",
  "IsCustom": true,
  "Description": "Can start and stop VMs",
  "Actions": [
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/powerOff/action",
    "Microsoft.Compute/virtualMachines/read"
  ],
  "NotActions": [],
  "AssignableScopes": [
    "/subscriptions/{subscription-id}"
  ]
}
```

> [!tip] Principio de Least Privilege
> Siempre asigna el rol con los **mínimos permisos** necesarios.

### 3. Azure Policy

#### ¿Qué es Azure Policy?
Servicio para **crear, asignar y gestionar políticas** que aplican reglas y efectos sobre recursos.

#### Policy Effects
- **Deny**: Bloquea la creación/modificación
- **Audit**: Registra compliance sin bloquear
- **Append**: Agrega valores a recursos
- **Modify**: Modifica propiedades específicas
- **DeployIfNotExists**: Despliega recurso si no existe
- **AuditIfNotExists**: Audita si recurso relacionado no existe

> [!example] Policy: Require tag on resources
> ```json
> {
>   "if": {
>     "field": "tags['Environment']",
>     "exists": "false"
>   },
>   "then": {
>     "effect": "deny"
>   }
> }
> ```

#### Policy Initiatives
Agrupación de múltiples policies para objetivos específicos.

### 4. Management Groups

```mermaid
graph TD
    A[Root Management Group] --> B[Production MG]
    A --> C[Development MG]
    B --> D[Subscription Prod-1]
    B --> E[Subscription Prod-2]
    C --> F[Subscription Dev-1]
    
    style A fill:#dc3545,stroke:#c82333,color:#fff
    style B fill:#007bff,stroke:#0056b3,color:#fff
    style C fill:#007bff,stroke:#0056b3,color:#fff
```

**Características:**
- Hasta **6 niveles** de profundidad
- Herencia de políticas y RBAC
- Una suscripción solo puede estar en un MG

### 5. Subscriptions

#### Límites de Subscription
- **Billing boundary**: Facturación separada
- **Access control boundary**: Políticas de acceso
- **Resource limits**: Límites de cuota

> [!warning] Límites Comunes
> - 980 Resource Groups por subscription
> - 800 instances por Resource Group
> - 50 Azure Policies por subscription

### 6. Resource Groups

#### Características Clave
- Contenedor lógico para recursos relacionados
- **Lifecycle management**: Eliminar RG = eliminar todos los recursos
- **RBAC scope**: Asignar permisos a nivel de RG
- **Tags**: Organización y billing

> [!example] Crear Resource Group
> ```bash
> az group create \
>   --name myResourceGroup \
>   --location eastus \
>   --tags Environment=Production CostCenter=IT
> ```

### 7. Resource Locks

#### Tipos de Locks
| Lock Type | Operaciones Permitidas |
|-----------|------------------------|
| **ReadOnly** | Solo lectura (no modificar/eliminar) |
| **CanNotDelete** | Leer y modificar (no eliminar) |

```bash
# Apply CanNotDelete lock
az lock create \
  --name preventDelete \
  --resource-group myRG \
  --lock-type CanNotDelete
```

> [!danger] Importante
> Los locks se heredan. Un lock en RG afecta todos los recursos dentro.

### 8. Tags

#### Best Practices para Tags
```yaml
Environment: Production
CostCenter: IT
Owner: john@contoso.com
Project: WebApp-Migration
Compliance: PCI-DSS
```

> [!tip] Tag Policies
> Usa Azure Policy para **enforce** tags obligatorios en recursos.

## Labs Prácticos

### Lab 1: Configurar RBAC
1. Crear custom role para VM operations
2. Asignar role a user en Resource Group
3. Verificar permisos efectivos

### Lab 2: Implementar Azure Policy
1. Crear policy para require tags
2. Asignar policy a subscription
3. Intentar crear recurso sin tag (debe fallar)
4. Verificar compliance en portal

### Lab 3: Management Groups Hierarchy
1. Crear estructura de Management Groups
2. Aplicar policy a nivel de MG
3. Verificar herencia en subscriptions

## Comandos Esenciales

### Azure CLI
```bash
# RBAC
az role assignment create --assignee user@contoso.com --role Contributor --scope /subscriptions/{sub-id}
az role definition list --name "Virtual Machine Contributor"

# Azure Policy
az policy assignment create --policy {policy-id} --name requireTags
az policy state list --resource-group myRG

# Resource Locks
az lock create --name myLock --lock-type CanNotDelete --resource-group myRG
az lock list --resource-group myRG
```

### PowerShell
```powershell
# RBAC
New-AzRoleAssignment -SignInName user@contoso.com -RoleDefinitionName Contributor -Scope /subscriptions/{sub-id}
Get-AzRoleDefinition -Name "Virtual Machine Contributor"

# Resource Groups
New-AzResourceGroup -Name myRG -Location eastus -Tag @{Environment="Production"}
Get-AzResourceGroup -Name myRG
```

## Preguntas de Examen Comunes

> [!question] Escenario 1
> Necesitas permitir que un usuario inicie y detenga VMs pero no las elimine.
> **Solución**: Crear custom role con actions start/stop, asignar a user.

> [!question] Escenario 2
> Todos los recursos deben tener tag "CostCenter". ¿Cómo enforcearlo?
> **Solución**: Azure Policy con effect "Deny" si tag no existe.

> [!question] Escenario 3
> ¿Cuál es el scope mínimo para asignar RBAC a un usuario sobre una VM?
> **Solución**: A nivel de la VM específica (no necesita ser RG o subscription).

## Recursos Adicionales

- [[AZ-104 - RBAC Cheat Sheet]]
- [[AZ-104 - Policy Examples]]
- [[AZ-900 - Management|Conceptos fundamentales de Management (AZ-900)]]

## Checklist de Estudio

- [ ] Crear y gestionar usuarios/grupos en Entra ID
- [ ] Configurar SSPR
- [ ] Entender diferencias entre built-in roles
- [ ] Crear custom RBAC roles
- [ ] Implementar Azure Policies
- [ ] Crear Management Groups hierarchy
- [ ] Aplicar Resource Locks
- [ ] Gestionar tags con policies

---

**Siguiente dominio**: [[AZ-104 - Storage]]
**Dominio anterior**: [[AZ-104-Home]]

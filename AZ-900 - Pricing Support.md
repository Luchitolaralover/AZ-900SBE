---
title: "AZ-900 - Pricing Support"
date: 2026-04-23
tags:
  - az-900
  - domain-4
  - pricing
  - support
status: not-started
weight: "25-30%"
difficulty: easy
last_review: 
review_count: 0
aliases:
  - Precios y Soporte
  - Pricing and Support
---

# Pricing & Support

> [!info] Dominio 4 - 25-30% del examen
> Incluye: Calculator, TCO, SLA, Support plans

## Azure Pricing Calculator

Herramienta web para **estimar costos** antes de crear recursos.

### Cómo funciona
1. Selecciona servicio (VM, Storage, etc.)
2. Configura opciones (región, tier, tráfico)
3. Agrega más servicios
4. Revisa estimado mensual/anual

> [!tip] Usa siempre
> Calcula costos **antes** de desplegar recursos de producción.

### Factores que afectan precio

| Factor | Impacto |
|--------|---------|
| **Resource type** | Cada servicio tiene pricing diferente |
| **Region** | Precios varían por ubicación |
| **Usage meters** | Basado en consumo real |
| **Tier** | Blobs tiers (Hot/Cool/Archive) |
| **Traffic** | Ingress = gratis, Egress = cobra |

## Total Cost of Ownership (TCO) Calculator

Compara costos **on-premises vs Azure**:

```mermaid
graph LR
    A[TCO Calculator] --> B[Ingresa costos On-Prem]
    B --> C[Compara con Azure]
    C --> D[Reporte de ahorro]
```

**Costs a considerar:**
- Data center facilities
- Electricity/cooling
- Hardware servers
- IT labor
- Software licenses

> [!success] Resultado
> Típicamente Azure ahorra **30-50%** vs on-premises.

## Cost Management en Azure

### Cost Analysis
- Ver gastos por **suscripción, resource group, servicio**
- Gráficos y exportación
- Filtros por tiempo, recurso, tag

### Budget Alerts
- Crear presupuestos con **umbrales**
- Alertas cuando se acerca al límite
- Acciones automáticas opcionales

### Tags (Etiquetas)

```yaml
Ejemplos de tags útiles:
  Environment: Production | Dev | QA
  Department: Marketing | Engineering
  Owner: email@company.com
  CostCenter: CC-12345
```

> [!warning] Tags ≠ RBAC
> Tags son para **organización y costos**, no para permisos de acceso.

## Service Level Agreements (SLAs)

### ¿Qué es un SLA?
**Contrato** entre Microsoft y tú con garantías de uptime.

### SLA de Servicios Populares

| Servicio | SLA % | Downtime/mes |
|----------|-------|--------------|
| **Virtual Machines (Single)** | 99.9% | ~43 min |
| **Virtual Machines (Multi-instance)** | 99.95% | ~21 min |
| **Blob Storage (ZRS)** | 99.99% | ~4.3 min |
| **Azure SQL** | 99.99% | ~4.3 min |
| **App Service** | 99.95% | ~21 min |

### Calculadora de SLA Compuesta

```mermaid
graph LR
    A[Service A: 99.9%] --> C[SLA Compuesta]
    B[Service B: 99.95%] --> C
    C --> D[Downtime real]
    D --> E[Menor que SLA individual]
```

> [!question] Importante
> Cuantos más servicios, **menor** es el SLA compuesto.

### Mejorar SLA
- Usar **Availability Zones** → 99.99%
- Multi-region deployment
- Auto-scaling y geo-redundancy

## Azure Support Plans

| Plan | Costo | Response Time | Uso |
|------|-------|---------------|-----|
| **Basic** | Gratis | N/A | Learning |
| **Developer** | $29/mes | < 8hrs | Dev/test |
| **Professional Direct** | $100/mes | < 1hr critical | Production |
| **Premier** | Custom | < 1hr + TAM | Enterprise |

> [!tip] Recomendación
> - Learning: **Basic**
> - Dev: **Developer**
> - Production: **Professional Direct** mínimo

## Azure Service Health

### Componentes

```mermaid
graph TD
    A[Azure Service Health] --> B[Service Health]
    A --> C[Resource Health]
    A --> D[Incident History]
```

| Componente | Descripción |
|------------|-------------|
| **Azure Status** | Status global de Azure |
| **Service Health** | Afectaciones en tus servicios |
| **Resource Health** | Salud de recursos específicos |
| **Incident History** | Historial de outages |

### Configurar Alertas
- **Alertas de Service Health**: Recibe emails/SMS cuando Azure tiene issues
- **Alertas de Resource Health**: Cuando tus recursos tienen problemas

## Trust Center

Portal de **compliance y seguridad**:
- Certificaciones (ISO, SOC, GDPR, HIPAA)
- Documentación de seguridad
- Herramientas de compliance

## Links Relacionados

- [[Home]] - Volver al inicio
- [[AZ-900 - Management]] - Dominio anterior
- [[AZ-900 - Quick Reference]] - Referencia rápida
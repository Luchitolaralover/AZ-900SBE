---
title: "AZ-900 - Practice Questions"
date: 2026-04-23
tags:
  - practice
  - questions
aliases:
  - Preguntas de Práctica
---

# Practice Questions

> [!example] Prepárate para el examen
> Responde estas preguntas mentalmente antes de ver la respuesta.

---

## Cloud Concepts

### Q1: ¿Cuál es la ventaja principal del cloud computing sobre on-premises?

> [!success]+ Respuesta
> Pago por uso (consumption-based model) - solo pagas lo que usas, sin CapEx.

### Q2: ¿Qué modelo de cloud tiene máxima flexibilidad y control?

> [!success]+ Respuesta
> **Hybrid Cloud** - combina beneficios de on-premises y cloud público.

### Q3: En un modelo IaaS, ¿quién es responsable del sistema operativo?

> [!success]+ Respuesta
> **El cliente** - IaaS solo provee infraestructura (VMs, red, storage).

---

## Azure Architecture

### Q4: ¿Qué define un "Region" en Azure?

> [!success]+ Respuesta
> Ubicación geográfica con múltiples Availability Zones (mínimo 3).

### Q5: ¿Un Resource Group puede contener recursos de diferentes regiones?

> [!success]+ Respuesta
> **Sí** - los recursos dentro de un RG pueden estar en regiones diferentes.

### Q6: ¿Cuál es el orden jerárquico correcto?

> [!success]+ Respuesta
> Management Groups → Subscriptions → Resource Groups → Resources

---

## Management

### Q7: ¿Cuál herramienta usarías para automatizar despliegues repetibles?

> [!success]+ Respuesta
> **Azure Resource Manager (ARM) Templates** - deployment declarativo idempotente.

### Q8: ¿En qué se diferencian RBAC y Azure Policy?

> [!success]+ Respuesta
> RBAC = Quién tiene acceso a qué | Policy = Qué reglas deben cumplir los recursos.

### Q9: ¿Qué hace el efecto "Deny" en Azure Policy?

> [!success]+ Respuesta
> **Bloquea la creación** de recursos que no cumplan con la política definida.

---

## Pricing & Support

### Q10: ¿Qué herramienta usarías para estimar costos antes de crear recursos?

> [!success]+ Respuesta
> **Azure Pricing Calculator** - estimación precisa de costos mensuales.

### Q11: Si un servicio tiene SLA de 99.99%, ¿cuánto downtime máximo por mes?

> [!success]+ Respuesta
> Aproximadamente **4.3 minutos** por mes.

### Q12: ¿Qué support plan incluye un TAM (Technical Account Manager)?

> [!success]+ Respuesta
> **Premier Support** - plan enterprise con advisor dedicado.

---

## Tips para el Examen

> [!warning] Consejos importantes
> - Lee cada pregunta **dos veces** antes de responder
> - Busca palabras clave: "más económico", "más seguro", "compliance"
> - En preguntas de SLA, calcula: 100% - SLA% = downtime anual, luego divide por 12
> - Recuerda que **ingress es gratis**, egress (datos salientes) tiene costo

## Links

- [[Home]] - Inicio
- [[AZ-900 - Quick Reference]] - Referencia rápida
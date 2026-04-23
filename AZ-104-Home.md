---
title: "AZ-104: Microsoft Azure Administrator"
date: 2026-04-23
tags:
  - exam
  - azure
  - az-104
  - certification
  - administrator
status: in-progress
exam_date: 
study_start: 2026-04-23
aliases:
  - AZ-104 Home
  - Azure Administrator
---

# AZ-104: Microsoft Azure Administrator

> [!success] Tu Segundo Cerebro para AZ-104
> Sistema de aprendizaje estructurado para dominar Azure Administration. Conecta conceptos, practica y revisa sistemáticamente.

## Información del Examen

| Detalle | Información |
|---------|-------------|
| **Código** | AZ-104 |
| **Duración** | 120-180 minutos |
| **Preguntas** | 40-60 preguntas |
| **Puntaje mínimo** | 700/1000 |
| **Formato** | Multiple choice, case studies, labs |
| **Costo** | $165 USD |

## Dominios del Examen AZ-104

| % | Dominio | Nota |
|---|---------|------|
| 20-25% | [[AZ-104 - Identity and Governance\|Identity and Governance]] | Gestión de identidades, RBAC, subscripciones |
| 15-20% | [[AZ-104 - Storage\|Storage]] | Storage accounts, blob, files, backup |
| 25-30% | [[AZ-104 - Compute\|Compute]] | VMs, containers, App Services |
| 10-15% | [[AZ-104 - Virtual Networking\|Virtual Networking]] | VNets, NSGs, routing, DNS |
| 20-25% | [[AZ-104 - Monitoring and Maintenance\|Monitoring and Maintenance]] | Azure Monitor, backup, disaster recovery |

## Rutas de Aprendizaje

```mermaid
graph TB
    A[Identity & Governance] --> F[EXAMEN AZ-104]
    B[Storage] --> F
    C[Compute] --> F
    D[Virtual Networking] --> F
    E[Monitoring] --> F
    
    A --> C
    D --> C
    B --> C
    C --> E
    
    style F fill:#28a745,stroke:#1e7e34,color:#fff
    style A fill:#007bff,stroke:#0056b3,color:#fff
    style B fill:#007bff,stroke:#0056b3,color:#fff
    style C fill:#007bff,stroke:#0056b3,color:#fff
    style D fill:#007bff,stroke:#0056b3,color:#fff
    style E fill:#007bff,stroke:#0056b3,color:#fff
```

## Recursos de Estudio

### Documentación Oficial
- [[AZ-104 - Quick Reference]] - Referencia rápida de comandos y conceptos
- [[AZ-104 - Practice Labs]] - Laboratorios prácticos
- [[AZ-104 - Practice Questions]] - Banco de preguntas de práctica

### Bases de Seguimiento
- [[Study Progress Tracker.base|Study Progress Tracker]] - Seguimiento de tu progreso por dominio
- [[Practice Questions Tracker.base|Practice Questions Tracker]] - Análisis de preguntas de práctica
- [[Review Schedule.base|Review Schedule]] - Sistema de repaso espaciado

## Plan de Estudio Recomendado

> [!tip] Enfoque Estratégico
> 1. **Semana 1-2**: Identity and Governance (fundamentos críticos)
> 2. **Semana 3-4**: Compute (núcleo del examen)
> 3. **Semana 5**: Storage y Virtual Networking
> 4. **Semana 6-7**: Monitoring y labs prácticos
> 5. **Semana 8**: Repaso y práctica intensiva

## Diferencias Clave: AZ-900 vs AZ-104

| Aspecto | AZ-900 | AZ-104 |
|---------|--------|--------|
| **Nivel** | Fundamentals | Administrator |
| **Enfoque** | Conceptual | Hands-on |
| **Labs** | Opcionales | Obligatorios |
| **Profundidad** | Básica | Técnica |
| **PowerShell/CLI** | Mínimo | Esencial |

> [!warning] Lo que necesitas dominar
> - **Azure CLI** y **PowerShell** comandos
> - **ARM Templates** y deployment
> - **Troubleshooting** en producción
> - **Cost optimization** práctico
> - **Security best practices**

## Conocimientos Previos de AZ-900

Ya dominas estos conceptos del [[Home|AZ-900]]:
- ✅ [[AZ-900 - Cloud Concepts|Cloud Concepts]]
- ✅ [[AZ-900 - Azure Architecture|Azure Architecture basics]]
- ✅ [[AZ-900 - Management|Management fundamentals]]
- ✅ [[AZ-900 - Pricing Support|Pricing models]]

## Recursos Adicionales

- [Microsoft Learn AZ-104](https://learn.microsoft.com/en-us/certifications/exams/az-104)
- [Azure Portal](https://portal.azure.com)
- [[AZ-104 - Cheat Sheet]] - Comandos y shortcuts esenciales
- [[AZ-104 - Common Scenarios]] - Escenarios frecuentes del examen

---

> [!quote] Consejo
> El AZ-104 requiere práctica hands-on. Usa tu Azure Free Tier para practicar cada concepto.

**Última actualización**: {{date}}

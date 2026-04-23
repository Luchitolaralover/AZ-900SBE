---
title: "Lab - {{LAB_TITLE}}"
date: {{DATE}}
tags:
  - lab
  - az-104
  - hands-on
  - {{DOMAIN_TAG}}
domain: "{{DOMAIN}}"
lab_completed: false
difficulty: medium
time_spent: 
---

# Lab: {{LAB_TITLE}}

> [!info] Lab Information
> **Dominio**: [[{{DOMAIN_LINK}}]]
> **Dificultad**: {{DIFFICULTY}}
> **Tiempo estimado**: {{ESTIMATED_TIME}}

## Objetivos

Al completar este lab, podrás:
- [ ] {{OBJECTIVE_1}}
- [ ] {{OBJECTIVE_2}}
- [ ] {{OBJECTIVE_3}}

## Prerrequisitos

- [ ] Azure subscription activa
- [ ] Azure CLI o PowerShell instalado
- [ ] Conocimientos básicos de {{PREREQUISITE_TOPIC}}

## Recursos Necesarios

| Recurso | Tipo | SKU/Size | Región |
|---------|------|----------|--------|
| {{RESOURCE_1}} | {{TYPE}} | {{SKU}} | {{REGION}} |
| {{RESOURCE_2}} | {{TYPE}} | {{SKU}} | {{REGION}} |

## Pasos del Lab

### Paso 1: {{STEP_1_TITLE}}

**Objetivo**: {{STEP_OBJECTIVE}}

```bash
# Azure CLI
{{CLI_COMMAND}}
```

```powershell
# PowerShell
{{POWERSHELL_COMMAND}}
```

**Resultado esperado:**
{{EXPECTED_RESULT}}

**Verificación:**
```bash
{{VERIFICATION_COMMAND}}
```

---

### Paso 2: {{STEP_2_TITLE}}

**Objetivo**: {{STEP_OBJECTIVE}}

**Desde Azure Portal:**
1. {{PORTAL_STEP_1}}
2. {{PORTAL_STEP_2}}
3. {{PORTAL_STEP_3}}

**Resultado esperado:**
{{EXPECTED_RESULT}}

---

### Paso 3: {{STEP_3_TITLE}}

**Objetivo**: {{STEP_OBJECTIVE}}

```bash
{{COMMAND}}
```

---

## Validación Final

> [!success] Checklist de Validación
> - [ ] {{VALIDATION_1}}
> - [ ] {{VALIDATION_2}}
> - [ ] {{VALIDATION_3}}

## Troubleshooting

### Problema 1: {{COMMON_ISSUE}}

**Síntoma**: {{SYMPTOM}}

**Solución**:
```bash
{{FIX_COMMAND}}
```

---

## Limpieza (Clean-up)

> [!danger] IMPORTANTE
> No olvides eliminar los recursos para evitar cargos innecesarios.

```bash
# Eliminar Resource Group completo
az group delete --name {{RESOURCE_GROUP}} --yes --no-wait
```

## Costos Estimados

- Costo por hora: ${{HOURLY_COST}}
- Costo total del lab: ${{TOTAL_COST}}

## Notas y Aprendizajes

### Lo que aprendí:
- {{LEARNING_1}}
- {{LEARNING_2}}

### Errores cometidos:
- {{ERROR_1}}
- {{ERROR_2}}

### Para investigar más:
- [ ] {{TOPIC_TO_RESEARCH_1}}
- [ ] {{TOPIC_TO_RESEARCH_2}}

## Referencias

- [[{{RELATED_THEORY_NOTE}}]]
- [Documentación oficial]({{DOCS_URL}})
- [Microsoft Learn módulo]({{LEARN_URL}})

---

**Lab completado**: {{COMPLETION_DATE}}
**Tiempo dedicado**: {{TIME_SPENT}}

---
title: "Guía de Uso del Vault AZ-104"
date: 2026-04-23
tags:
  - guia
  - howto
---

# Cómo Usar Este Segundo Cerebro para AZ-104

> [!success] Bienvenido a tu sistema de aprendizaje mejorado
> Esta guía te ayudará a aprovechar al máximo todas las features de este vault.

## Estructura del Vault

```
AZ900-Brain/
├── Home.md                          # Tu AZ-900 original
├── AZ-104-Home.md                   # 🆕 Inicio AZ-104
├── AZ-104 - Study Plan.md           # 🆕 Plan de 8 semanas
├── AZ-104 - Quick Reference.md      # 🆕 Cheat sheet
├── AZ-104 - Practice Labs.md        # 🆕 Labs prácticos
├── AZ-104 - Practice Questions.md   # 🆕 Banco de preguntas
│
├── Dominios AZ-104/
│   ├── AZ-104 - Identity and Governance.md    # 🆕 20-25%
│   ├── AZ-104 - Storage.md                    # 🆕 15-20%
│   ├── AZ-104 - Compute.md                    # 🆕 25-30% ⭐
│   ├── AZ-104 - Virtual Networking.md         # 🆕 10-15%
│   └── AZ-104 - Monitoring and Maintenance.md # 🆕 20-25%
│
├── Bases (Tracking)/
│   ├── Study Progress Tracker.base            # 🆕 Progreso por dominio
│   ├── Practice Questions Tracker.base        # 🆕 Análisis de preguntas
│   └── Review Schedule.base                   # 🆕 Repaso espaciado
│
└── Templates/
    ├── Practice Question Template.md          # 🆕 Para nuevas preguntas
    └── Lab Notes Template.md                  # 🆕 Para documentar labs
```

---

## Flujo de Trabajo Recomendado

### 1️⃣ Inicio de Semana

**Lunes por la mañana:**

1. Abre [[AZ-104 - Study Plan]] y verifica objetivos de la semana
2. Abre [[Study Progress Tracker.base]] para ver tu progreso general
3. Marca el dominio de la semana como "in-progress"

```yaml
# En el frontmatter del dominio, actualiza:
status: in-progress
study_start_date: 2026-04-23
```

---

### 2️⃣ Sesión de Estudio Diaria (2 horas)

#### Hora 1: Teoría

1. **Lee la nota del dominio** (ej: [[AZ-104 - Compute]])
2. **Toma notas adicionales** en la misma nota o crea sub-notas
3. **Conecta conceptos** con wikilinks `[[concepto relacionado]]`
4. **Resalta lo importante** con callouts:

```markdown
> [!important] Concepto Clave
> VMSS puede escalar hasta 1000 instances

> [!tip] Pro Tip
> Usa Azure CLI en vez de portal para practicar comandos
```

#### Hora 2: Práctica

1. **Abre [[AZ-104 - Practice Labs]]**
2. **Selecciona lab** del dominio actual
3. **Documenta el lab** usando [[Templates/Lab Notes Template]]
4. **Captura errores y soluciones** en la nota del lab

---

### 3️⃣ Después de Estudiar

#### Actualiza tu progreso:

```yaml
# En el frontmatter del dominio:
last_review: 2026-04-23
review_count: 1  # Incrementa cada vez que repasas
```

#### Practica preguntas:

1. Abre [[AZ-104 - Practice Questions]]
2. Responde 20 preguntas del dominio
3. **Actualiza el frontmatter:**

```yaml
total_questions: 20
correct_answers: 16  # Tu score
last_attempt: 2026-04-23
```

4. [[Practice Questions Tracker.base]] actualizará automáticamente tu accuracy

---

### 4️⃣ Fin de Semana

**Domingo (Repaso semanal):**

1. Abre [[Review Schedule.base]]
2. Revisa temas marcados como "🔴 Urgente" o "⚠️ Vencido"
3. Re-lee esas notas y actualiza `last_review` date
4. Haz un examen simulado del dominio (30-50 preguntas)
5. Actualiza status del dominio a "completed" si logras >80%

```yaml
status: completed
```

---

## Cómo Usar las Bases (.base files)

### Study Progress Tracker

**Propósito**: Ver progreso general por dominio

**Cómo usar:**
1. Abre `Study Progress Tracker.base` en Obsidian
2. Verás 3 vistas:
   - **Progreso por Dominio**: Tabla con % completion
   - **Vista de Tarjetas**: Dominios no completados
   - **Pendientes**: Lista rápida

**La base se actualiza automáticamente** cuando cambias el `status` en el frontmatter de cada dominio.

**Estados posibles:**
- `not-started` ⏸️
- `in-progress` 🔄
- `completed` ✅

---

### Practice Questions Tracker

**Propósito**: Identificar áreas débiles en preguntas

**Cómo usar:**
1. Después de responder preguntas, actualiza el archivo de preguntas
2. Abre `Practice Questions Tracker.base`
3. Verás 3 vistas:
   - **Análisis de Preguntas**: Accuracy por tema
   - **Requieren Repaso**: Temas <70% accuracy
   - **Por Dominio**: Agrupado por dominio

**Acciones basadas en accuracy:**
- 🟢 >80%: Excelente, continúa
- 🟡 60-80%: Necesita más práctica
- 🔴 <60%: ⚠️ Revisar teoría y hacer más labs

---

### Review Schedule

**Propósito**: Sistema de repaso espaciado (Spaced Repetition)

**Cómo funciona:**
La base rastrea automáticamente:
- Días desde última modificación
- Número de repasos (`review_count`)
- Próxima fecha de repaso

**Intervalos de repaso:**
1. 1er repaso: 1 día después
2. 2do repaso: 3 días después
3. 3er repaso: 7 días después
4. 4to repaso: 14 días después
5. 5to+ repaso: 30 días después

**Niveles de dominio:**
- 🆕 Nuevo: review_count = 0
- 📚 Aprendiendo: review_count = 1-2
- ⭐ Avanzado: review_count = 3-4
- 🏆 Maestro: review_count >= 5

**Cómo usar:**
1. Abre `Review Schedule.base`
2. Vista "Requieren Repaso URGENTE" muestra temas >14 días sin revisar
3. Repasa esos temas
4. **IMPORTANTE**: Actualiza `last_review` date en el frontmatter:

```yaml
last_review: 2026-04-23
review_count: 2  # Incrementa +1
```

---

## Técnicas de Estudio con Obsidian

### Método Cornell en Obsidian

Usa callouts para organizar notas:

```markdown
# Tema: VNet Peering

> [!question] Preguntas
> - ¿Es transitive?
> - ¿Funciona cross-region?

> [!note] Notas
> - Peering NO es transitive
> - Global peering permite cross-region
> - Costo por GB transferido

> [!summary] Resumen
> VNet peering conecta VNets pero no es transitive. 
> Usa hub-spoke para connectivity transitiva.
```

---

### Feynman Technique

Después de estudiar un concepto:

1. **Explícalo con tus palabras** en una nota
2. **Identifica gaps** donde no puedes explicar
3. **Re-estudia esos gaps**
4. **Simplifica** la explicación

Ejemplo:

```markdown
# Mi Explicación: ¿Qué es RBAC?

RBAC = Role-Based Access Control

Es como dar llaves diferentes a personas en una oficina:
- Llave maestra (Owner) → Acceso total
- Llave de oficina (Contributor) → Puede trabajar pero no dar llaves
- Llave de lectura (Reader) → Solo puede ver, no tocar

En Azure, asignas "llaves" (roles) a usuarios en diferentes "puertas" (scopes):
- Subscription (toda la oficina)
- Resource Group (un piso)
- Resource (una habitación específica)

🤔 Gap encontrado: ¿Qué pasa si un usuario tiene 2 roles diferentes?
→ Investigar: Azure usa "effective permissions" (unión de permissions)
```

---

### Active Recall con Flashcards

Crea flashcards inline en tus notas:

```markdown
## Flashcards

Q: ¿Cuál es el SLA de VM en Availability Zones?
A: 99.99%

Q: ¿Cuántas copias hace LRS?
A: 3 copias en un solo datacenter

Q: ¿Comando para crear VM con Azure CLI?
A: `az vm create --resource-group myRG --name myVM --image Ubuntu2204`
```

Luego, repasa cubriendo las respuestas.

---

### Mapas Mentales con Canvas

Obsidian tiene Canvas feature para mapas visuales.

**Cómo crear:**
1. Click derecho en file explorer → New Canvas
2. Arrastra notas al canvas
3. Conecta con flechas

**Ejemplo: Mapa de Networking**
```
        VNet
         |
    +----+----+
    |         |
  Subnet   Subnet
    |         |
   NSG      NSG
    |
   VM
```

---

## Tips para Máximo Aprovechamiento

### 1. Usa Quick Switcher (Ctrl+O / Cmd+O)

No navegues por folders. Usa Quick Switcher:
- Presiona `Ctrl+O`
- Escribe "compute"
- Enter

Mucho más rápido.

---

### 2. Links Bidireccionales

Cada vez que menciones un concepto relacionado, crea wikilink:

```markdown
Las VMs pueden usar [[Managed Identities]] para acceder a 
[[Azure Key Vault]] sin passwords.
```

Luego, en la nota de Managed Identities, verás backlinks automáticos.

---

### 3. Tags para Búsqueda

Usa tags consistentemente:

```yaml
tags:
  - az-104
  - compute
  - hands-on  # Para labs
  - needs-review  # Para temas que necesitas repasar
```

Luego busca: `tag:#needs-review` para ver todos.

---

### 4. Daily Notes para Journal

Crea daily note (Ctrl+Shift+D) para journaling:

```markdown
# 2026-04-23

## Hoy estudié:
- [[AZ-104 - Compute]] - VM sizes y availability options
- Lab: Deploy VMSS con autoscaling ✅

## Aprendizajes:
- VMSS autoscale tiene cooldown period (5 min default)
- Availability Zones dan mejor SLA que Availability Sets

## Preguntas para investigar:
- [ ] ¿Cómo funciona el billing de VMSS? ¿Pagas por instancias stopped?

## Próxima sesión:
- Continuar con App Service deployment slots
```

---

### 5. Graph View para Connections

Abre Graph View (Ctrl+G) para visualizar conexiones entre notas.

**Útil para:**
- Ver qué temas están aislados (necesitan más links)
- Encontrar clusters de conceptos relacionados
- Identificar dominios con pocas conexiones

---

## Checklist de Uso Diario

Copia esto en tu daily note:

```markdown
## Checklist de Estudio AZ-104

- [ ] Review [[Study Progress Tracker.base]] - ¿En qué dominio estoy?
- [ ] Leer teoría del dominio actual (1 hora)
- [ ] Hacer lab práctico (1 hora)
- [ ] Responder 20 practice questions
- [ ] Actualizar `last_review` date en nota estudiada
- [ ] Actualizar accuracy en Practice Questions Tracker
- [ ] Review [[Review Schedule.base]] - ¿Hay temas vencidos?
```

---

## Recursos Externos Recomendados

### Microsoft Learn (Gratis)
- [AZ-104 Learning Path](https://learn.microsoft.com/certifications/exams/az-104)
- Labs sandbox gratuitos

### YouTube
- **John Savill**: Deep dives técnicos
- **Adam Marczak**: Azure fundamentals claros

### Practice Tests
- **Whizlabs**: $20, 300+ questions
- **MeasureUp**: Oficial Microsoft, $99

### Azure Sandbox
- [Azure Free Account](https://azure.microsoft.com/free): $200 crédito + 12 meses gratis

---

## Troubleshooting

### "La base no muestra datos"

**Problema**: Abres `.base` file y no ves datos.

**Solución**:
1. Verifica que los archivos tienen los tags correctos en frontmatter
2. Verifica que los property names coinciden con los de la base
3. Reload Obsidian (Ctrl+R)

---

### "Los wikilinks están rotos"

**Problema**: `[[Link]]` aparece gris/roto.

**Solución**:
1. Click en el link roto
2. Obsidian preguntará "Create note?"
3. Click "Create"

O cambia el link al nombre exacto del archivo.

---

### "Las fórmulas en Base no funcionan"

**Problema**: Formula muestra error o valores vacíos.

**Solución**:
1. Verifica YAML syntax (quotes correctos)
2. Verifica que properties existen en el frontmatter
3. Para Durations, usa `.days` / `.hours` (no puedes usar `.round()` directo)

Ejemplo correcto:
```yaml
formulas:
  days_old: '(today() - file.mtime).days'  # ✅
  # NO: '(today() - file.mtime).round(0)'  # ❌
```

---

## Próximos Pasos

1. **Lee esta guía completa** ✅ (acabas de hacerlo)
2. **Abre [[AZ-104-Home]]** y familiarízate con la estructura
3. **Review [[AZ-104 - Study Plan]]** y marca tu semana actual
4. **Comienza con Identity and Governance** (primer dominio)
5. **Haz tu primer lab** de [[AZ-104 - Practice Labs]]
6. **Actualiza las bases** después de estudiar

---

## Recursos de Ayuda

Si necesitas ayuda con:
- **Obsidian syntax**: [Obsidian Help](https://help.obsidian.md)
- **Bases syntax**: [Obsidian Bases Documentation](https://help.obsidian.md/bases/syntax)
- **AZ-104 content**: [Microsoft Learn](https://learn.microsoft.com)

---

> [!quote] Recuerda
> **Consistency over intensity.**
> 
> 2 horas diarias por 8 semanas = Aprobación garantizada del AZ-104.
> 
> Este vault es tu companion. Úsalo, mejóralo, hazlo tuyo.

**¡Buena suerte en tu preparación! 🚀**

---

**Creado**: 2026-04-23
**Vault version**: 2.0 (AZ-104 Edition)

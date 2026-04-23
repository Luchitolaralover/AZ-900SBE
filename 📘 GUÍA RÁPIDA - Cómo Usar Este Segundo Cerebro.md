---
title: "Guía Rápida - Cómo Funciona Tu Segundo Cerebro"
date: 2026-04-23
tags:
  - guia
  - tutorial
  - obsidian
---

# 📘 Guía Rápida de 10 Minutos

> [!success] Aprende a usar este sistema
> Lee esta guía UNA VEZ y entenderás cómo funciona todo.

---

## 🎯 ¿Qué es un "Segundo Cerebro"?

Es un sistema digital que:
- **Almacena** todo lo que aprendes
- **Conecta** conceptos automáticamente
- **Te recuerda** qué repasar y cuándo
- **Rastrea** tu progreso sin esfuerzo

**En otras palabras**: Tu cerebro para PENSAR, Obsidian para RECORDAR.

---

## 📁 Estructura Simple

Tu vault tiene 3 tipos de archivos:

### 1. 📄 Notas de Contenido (`.md`)
Son notas normales con teoría, ejemplos, comandos.

**Ejemplo**: `AZ-900 - Cloud Concepts.md`

### 2. 📊 Bases de Datos (`.base`)
Son dashboards automáticos que muestran tu progreso.

**Ejemplo**: `AZ-900 Progress Tracker.base`

### 3. 📋 Templates (plantillas)
Formatos reutilizables para crear nuevas notas.

---

## 🧩 Concepto Clave #1: Frontmatter (YAML)

Todas las notas tienen un "header" especial al inicio:

```yaml
---
title: "Mi Nota"
date: 2026-04-23
tags:
  - az-900
  - dominio-1
status: in-progress      ← Este dato es leído por las Bases
last_review: 2026-04-23  ← Este también
review_count: 1          ← Este también
---
```

**¿Por qué importa?**
Las **Bases** leen estos datos y generan dashboards automáticos.

**Cuando cambias**:
```yaml
status: completed  ← De "in-progress" a "completed"
```

La base detecta automáticamente que completaste ese dominio. ✅

---

## 🧩 Concepto Clave #2: Wikilinks

Los enlaces internos se escriben así:

```markdown
[[AZ-900 - Cloud Concepts]]
```

**Beneficios**:
- ✅ Click para ir directamente
- ✅ Obsidian rastrea todas las conexiones
- ✅ Graph View muestra relaciones visuales
- ✅ Si cambias el nombre del archivo, los links se actualizan solos

**Tipos de wikilinks**:

```markdown
[[Nota]]                    Link normal
[[Nota|Alias]]             Link con texto custom
[[Nota#Sección]]           Link a sección específica
![[Nota]]                  Embed (incluye contenido de la nota)
```

---

## 🧩 Concepto Clave #3: Callouts

Son bloques destacados para información importante:

```markdown
> [!tip] Consejo
> Estudia 1 hora diaria, no 7 horas el domingo.

> [!warning] Importante
> Actualiza tu progreso después de estudiar.

> [!question] Pregunta Frecuente
> ¿Necesito Azure account para estudiar AZ-900?
> No es obligatorio, pero ayuda.

> [!success] Éxito
> ¡Completaste el dominio!
```

**Resultado visual**:
Obsidian los renderiza con colores e iconos.

---

## 🧩 Concepto Clave #4: Las Bases (Dashboards)

### ¿Qué hacen?

Las bases SON hojas de cálculo automáticas que:
1. Leen el frontmatter de tus notas
2. Filtran por criterios (ej: `tags: az-900`)
3. Muestran tablas, gráficas, métricas

### Ejemplo práctico:

Tienes esta nota:
```yaml
---
title: "AZ-900 - Cloud Concepts"
tags:
  - az-900
  - dominio-1
status: completed
difficulty: easy
---
```

Y tienes esta base:
```yaml
# AZ-900 Progress Tracker.base
filters:
  - file.hasTag("az-900")

views:
  - type: table
    order:
      - title
      - status
      - difficulty
```

**Resultado**: La base MUESTRA automáticamente:

| Title | Status | Difficulty |
|-------|--------|------------|
| AZ-900 - Cloud Concepts | completed | easy |

### Las 3 bases de AZ-900:

1. **AZ-900 Progress Tracker.base**
   - Muestra % de completitud por dominio
   - Estados: not-started → in-progress → completed

2. **AZ-900 Review Schedule.base**
   - Te dice QUÉ repasar hoy
   - Sistema de repaso espaciado

3. **AZ-900 Practice Questions Tracker.base**
   - Tu accuracy (% correctas) por tema
   - Identifica áreas débiles

---

## 🔄 Workflow Completo (Paso a Paso)

### Día 1: Primer estudio

#### 1. Abre la nota del dominio
```
Ctrl+O → escribe "Cloud Concepts" → Enter
```

#### 2. Lee 30-45 minutos
Lee la teoría, toma notas mentales.

#### 3. Actualiza el frontmatter
Scroll al inicio de la nota y cambia:

```yaml
status: in-progress       # De "not-started" a "in-progress"
last_review: 2026-04-23  # Hoy
review_count: 1          # Primera vez que lo lees
```

Guarda (`Ctrl+S`).

#### 4. Responde preguntas
Abre `AZ-900 - Practice Questions.md` y responde 20 preguntas del dominio.

#### 5. Actualiza accuracy
En el frontmatter de Practice Questions:

```yaml
total_questions: 20
correct_answers: 16     # Tu score
last_attempt: 2026-04-23
```

#### 6. Verifica progreso
Abre `AZ-900 Progress Tracker.base` y verás:
- Cloud Concepts: 🔄 in-progress
- Tu accuracy: 80% (16/20)

---

### Día 4: Primer repaso

#### 1. Abre Review Schedule base
```
Ctrl+O → "Review Schedule" → Enter
```

#### 2. Verás algo como:
| Tema | Días sin revisar | Próximo repaso | Estado |
|------|------------------|----------------|--------|
| Cloud Concepts | 3 días | Hoy | 🟡 Pronto |

#### 3. Repasa Cloud Concepts
Re-lee la nota por 20 minutos.

#### 4. Actualiza frontmatter
```yaml
last_review: 2026-04-26   # Nueva fecha
review_count: 2           # Incrementa +1
```

#### 5. Review Schedule se actualiza solo
Próximo repaso: 7 días después.

---

### Día 28: Completaste un dominio

#### 1. Todas las secciones leídas
Ya leíste todo el dominio múltiples veces.

#### 2. Accuracy >80% en preguntas
En Practice Questions: 85% correctas.

#### 3. Marca como completed
```yaml
status: completed
```

#### 4. Progress Tracker muestra
- Cloud Concepts: ✅ completed
- Progreso general: 25%

---

## 🎓 Atajos de Obsidian Esenciales

| Atajo | Qué hace | Cuándo usar |
|-------|----------|-------------|
| **Ctrl+O** | Quick Switcher | Abrir notas rápido |
| **Ctrl+N** | Nueva nota | Crear apuntes |
| **Ctrl+E** | Toggle preview | Ver nota renderizada |
| **Ctrl+G** | Graph View | Ver conexiones |
| **Ctrl+F** | Buscar en nota | Buscar palabra |
| **Ctrl+Shift+F** | Buscar en vault | Buscar global |
| **Alt+←** | Back | Volver a nota anterior |
| **Ctrl+Click** | Abrir link en nueva pestaña | Mantener nota actual |

---

## 💡 Tips Pro

### Tip #1: Usa Quick Switcher SIEMPRE
NO navegues por folders. Usa `Ctrl+O`.

**Ejemplo**:
```
Ctrl+O → "cloud" → Enter
```
Abre `AZ-900 - Cloud Concepts` en 2 segundos.

---

### Tip #2: Crea notas de dudas
Mientras estudias, si tienes una duda:

```
Ctrl+N → "Duda - IaaS vs PaaS" → Enter
```

Escribe tu duda:
```markdown
# Duda - IaaS vs PaaS

¿Si uso Azure App Service, es IaaS o PaaS?

**Respuesta**: PaaS porque no manejo la infra.

Referencias: [[AZ-900 - Cloud Concepts#PaaS]]
```

Luego linkea desde tu nota principal:
```markdown
Tenía dudas sobre esto: [[Duda - IaaS vs PaaS]]
```

---

### Tip #3: Embeds para resumir
Si quieres incluir contenido de otra nota:

```markdown
# Mi Resumen de Cloud Concepts

![[AZ-900 - Cloud Concepts#Beneficios de Cloud]]
```

Esto **incluye** la sección completa en tu resumen.

---

### Tip #4: Tags para búsquedas
Agrega tags útiles:

```yaml
tags:
  - az-900
  - needs-review      ← Para temas difíciles
  - important         ← Conceptos clave
  - confused          ← No entiendo aún
```

Luego busca:
```
Ctrl+Shift+F → "tag:#needs-review"
```

Verás todas las notas que necesitas repasar.

---

### Tip #5: Graph View para ver gaps
```
Ctrl+G → Abre Graph View
```

**Interpretación**:
- **Nodos aislados** (sin conexiones) = Temas que no relacionas con nada
- **Clusters densos** = Conceptos bien conectados
- **Nodos pequeños** = Notas con poco contenido

**Acción**: Crea más wikilinks para conectar conceptos.

---

## 🔄 Sistema de Repaso Espaciado

### ¿Qué es?
Técnica científica para recordar a largo plazo.

### ¿Cómo funciona?
Repasas cada tema con intervalos crecientes:

```
Estudio inicial
    ↓
1 día después (Repaso 1)
    ↓
3 días después (Repaso 2)
    ↓
7 días después (Repaso 3)
    ↓
14 días después (Repaso 4)
    ↓
30 días después (Repaso 5)
```

### ¿Cómo lo implemento?
La base `Review Schedule` lo hace AUTOMÁTICO.

Solo:
1. Actualiza `last_review` después de cada repaso
2. Incrementa `review_count`
3. La base calcula próximo repaso

---

## 📊 Entendiendo tu Progreso

### Progress Tracker

Abre: `AZ-900 Progress Tracker.base`

**Vista "Progreso por Dominio"**:
| Dominio | Estado | % Completado | Días estudiando |
|---------|--------|--------------|-----------------|
| Cloud Concepts | 🔄 | 50% | 5 |
| Architecture | ⏸️ | 0% | 0 |

**¿Qué significa?**
- 🔄 = Estudiando ahora
- ⏸️ = No empezado
- ✅ = Completado

**% Completado**:
- `not-started` = 0%
- `in-progress` = 50%
- `completed` = 100%

---

### Practice Questions Tracker

Abre: `AZ-900 Practice Questions Tracker.base`

**Vista "Análisis de Preguntas"**:
| Tema | Total | Correctas | % Precisión | Estado |
|------|-------|-----------|-------------|--------|
| Cloud Concepts | 40 | 32 | 80% | 🟢 |
| Pricing | 20 | 12 | 60% | 🔴 |

**¿Qué significa?**
- 🟢 >80% = Excelente
- 🟡 60-80% = Necesita más práctica
- 🔴 <60% = ⚠️ Revisar teoría

**Acción**: Si ves 🔴, re-lee ese dominio.

---

### Review Schedule

Abre: `AZ-900 Review Schedule.base`

**Vista "Requieren Repaso URGENTE"**:
| Tema | Días sin revisar | Próximo repaso | Nivel |
|------|------------------|----------------|-------|
| Cloud Concepts | 15 días | Vencido | 📚 Aprendiendo |

**Estados**:
- 🟢 Reciente: <7 días
- 🟡 Pronto: 7-14 días
- 🔴 Urgente: >14 días

**Niveles de dominio**:
- 🆕 Nuevo: 0 repasos
- 📚 Aprendiendo: 1-2 repasos
- ⭐ Avanzado: 3-4 repasos
- 🏆 Maestro: 5+ repasos

---

## 🆘 Troubleshooting

### "No veo datos en las Bases"

**Causa**: Frontmatter incorrecto o tags faltantes.

**Solución**:
1. Abre la nota del dominio
2. Verifica que el frontmatter tiene:
   ```yaml
   tags:
     - az-900
   status: in-progress
   ```
3. Guarda (`Ctrl+S`)
4. Reload Obsidian (`Ctrl+R`)

---

### "Los wikilinks están rotos"

**Causa**: Archivo no existe o nombre incorrecto.

**Solución**:
- Click en link roto
- Obsidian pregunta "Create?"
- Click "Create" para crear la nota

O cambia el link al nombre exacto del archivo.

---

### "Las fórmulas en Base dan error"

**Causa**: Syntax error en YAML.

**Ejemplo incorrecto**:
```yaml
formulas:
  days_old: (today() - file.mtime).round(0)  # ❌ Error
```

**Ejemplo correcto**:
```yaml
formulas:
  days_old: '(today() - file.mtime).days'  # ✅ Correcto
```

**Regla**: Usa `.days`, `.hours`, etc. para Durations.

---

## 🎯 Checklist de Dominio del Sistema

Antes de empezar a estudiar, verifica que entiendes:

- [ ] Sé dónde está el frontmatter (entre `---` al inicio)
- [ ] Sé cómo crear wikilinks: `[[nombre]]`
- [ ] Entiendo que las Bases leen el frontmatter
- [ ] Sé usar Quick Switcher (`Ctrl+O`)
- [ ] Sé actualizar `status`, `last_review`, `review_count`
- [ ] Sé abrir las 3 bases de AZ-900
- [ ] Entiendo el sistema de repaso espaciado

Si marcaste todo ✅, **estás listo para empezar**.

---

## 🚀 Siguiente Paso

**Ahora que entiendes el sistema:**

👉 Ve a [[AZ-900 🏠 Home]] y empieza el Día 1.

---

## 📚 Resumen de 30 Segundos

1. **Frontmatter** = Datos que las Bases leen
2. **Wikilinks** `[[esto]]` = Navegación rápida
3. **Bases** `.base` = Dashboards automáticos
4. **Actualiza** `status`, `last_review`, `review_count` después de estudiar
5. **Quick Switcher** `Ctrl+O` = Tu mejor amigo
6. **Repaso espaciado** = Automático con Review Schedule

**Eso es todo. Ahora a estudiar.**

---

*Tiempo de lectura: 10 minutos*
*Retorno: Dominio completo del sistema*

**¡Vamos!** 🚀

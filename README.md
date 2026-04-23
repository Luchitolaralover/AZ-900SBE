# 🧠 Azure Certifications Second Brain

> **Un sistema completo de aprendizaje para certificaciones Azure usando Obsidian**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=flat&logo=obsidian&logoColor=white)](https://obsidian.md)
[![Azure](https://img.shields.io/badge/Microsoft_Azure-0089D6?style=flat&logo=microsoft-azure&logoColor=white)](https://azure.microsoft.com)

---

## 🎯 ¿Qué es esto?

Este es un **Segundo Cerebro (Second Brain)** diseñado específicamente para estudiar y aprobar certificaciones de Microsoft Azure. No es solo un conjunto de notas, es un **sistema completo de aprendizaje** con:

✅ **Contenido estructurado** para AZ-900 y AZ-104  
✅ **Tracking automático** de progreso con Obsidian Bases  
✅ **Sistema de repaso espaciado** científicamente probado  
✅ **Planes de estudio** día a día (4 semanas AZ-900, 8 semanas AZ-104)  
✅ **Dashboards automáticos** que muestran tu progreso en tiempo real  
✅ **Escalable** para AZ-204 y AZ-400  

---

## 🚀 Quick Start (5 minutos)

### 1. Clona este repositorio

```bash
git clone https://github.com/Luchitolaralover/AZ-900SBE.git
cd AZ-900SBE
```

### 2. Abre con Obsidian

1. Descarga [Obsidian](https://obsidian.md) (es gratis)
2. Abre Obsidian → "Open folder as vault"
3. Selecciona la carpeta `AZ-900SBE`

### 3. Empieza a estudiar

1. Abre el archivo: `🏠 START HERE.md`
2. Lee la guía de 5 minutos
3. Comienza con `AZ-900 - Cloud Concepts.md`

**¡Eso es todo!** 🎉

---

## 📚 ¿Qué incluye?

### 🎓 AZ-900: Microsoft Azure Fundamentals

**Nivel**: Principiante  
**Duración**: 4 semanas (1-1.5h/día)  
**Contenido completo**:

- ☁️ **Cloud Concepts** (25-30% del examen)
- 🏗️ **Azure Architecture & Services** (25-30%)
- ⚙️ **Management & Governance** (15-20%)
- 💰 **Pricing & Support** (25-30%)

**Features**:
- Plan de estudio de 30 días día a día
- 50+ preguntas de práctica con explicaciones
- 3 Bases automáticas de tracking
- Quick reference y cheat sheets
- Labs opcionales guiados

---

### 🎓 AZ-104: Microsoft Azure Administrator

**Nivel**: Intermedio  
**Duración**: 8 semanas (1-2h/día)  
**Contenido completo**:

- 🔐 **Identity and Governance** (20-25% del examen)
- 💾 **Storage** (15-20%)
- 💻 **Compute** (25-30%) ⭐ Dominio más importante
- 🌐 **Virtual Networking** (10-15%)
- 📊 **Monitoring and Maintenance** (20-25%)

**Features**:
- Plan de estudio de 56 días detallado
- 16+ labs prácticos hands-on
- 100+ preguntas de práctica
- Comandos Azure CLI y PowerShell
- KQL queries para monitoring
- Diagramas Mermaid interactivos

---

### 🔮 Próximamente

- 📅 **AZ-204**: Developing Solutions for Azure
- 📅 **AZ-400**: DevOps Engineer Expert

*(Estructura preparada, contenido por crear)*

---

## 🧩 Características Únicas

### 1. 📊 Tracking Automático con Bases

Las **Bases de Obsidian** leen automáticamente tus notas y generan dashboards:

- **Progress Tracker**: % de completitud por dominio
- **Review Schedule**: Sistema de repaso espaciado automático
- **Practice Questions Tracker**: Accuracy y áreas débiles

**No necesitas actualizar manualmente ningún dashboard.** Solo estudias y el sistema rastrea todo.

#### Ejemplo de Progress Tracker:

| Dominio | Estado | % Completado | # Repasos | Nivel |
|---------|--------|--------------|-----------|-------|
| Cloud Concepts | 🔄 | 50% | 2 | 📚 Estudiando |
| Architecture | ⏸️ | 0% | 0 | 🆕 Nuevo |
| Management | ✅ | 100% | 5 | 🏆 Maestro |

---

### 2. 🔄 Sistema de Repaso Espaciado

Basado en ciencia cognitiva, el sistema te recuerda cuándo repasar cada tema:

```
Estudio inicial
    ↓ 1 día después
Repaso 1
    ↓ 3 días después
Repaso 2
    ↓ 7 días después
Repaso 3
    ↓ 14 días después
Repaso 4
```

**Resultado**: Recuerdas el 90% del contenido a largo plazo.

---

### 3. 📝 Obsidian Flavored Markdown

Todas las notas usan sintaxis avanzada de Obsidian:

- **Wikilinks**: `[[AZ-900 - Cloud Concepts]]` para navegación instantánea
- **Callouts**: Bloques destacados para información importante
- **Frontmatter YAML**: Metadata que las Bases leen automáticamente
- **Diagramas Mermaid**: Visualizaciones de arquitecturas y flujos
- **Code blocks**: Comandos Azure CLI/PowerShell con syntax highlighting

---

### 4. 🎯 Planes de Estudio Día a Día

No más "¿qué estudio hoy?"

Cada día tiene objetivos claros:
- Qué leer (con tiempo estimado)
- Qué practicar (labs y preguntas)
- Qué actualizar (tracking)
- Meta de accuracy

**Ejemplo (AZ-900 Día 3)**:
```markdown
### 📅 Día 3: IaaS vs PaaS vs SaaS

**Tiempo**: 1.5 horas

**Contenido**:
- IaaS, PaaS, SaaS diferencias
- Ejemplos de cada uno en Azure
- Shared Responsibility Model

**Práctica**:
- 30 preguntas sobre service models
- Crear tabla comparativa propia

**Meta**: 80%+ accuracy
```

---

## 🛠️ Cómo Funciona

### Anatomía de una Nota

Cada nota tiene 3 partes:

#### 1. Frontmatter (Metadata)

```yaml
---
title: "AZ-900 - Cloud Concepts"
tags:
  - az-900
  - domain-1
status: in-progress      # ← Las Bases leen esto
last_review: 2026-04-23  # ← Y esto
review_count: 2          # ← Y esto
difficulty: easy
weight: "25-30%"
---
```

#### 2. Contenido (Teoría)

Markdown con callouts, ejemplos, diagramas:

```markdown
> [!tip] High Availability
> Los servicios en cloud ofrecen uptime garantizado.

## IaaS vs PaaS vs SaaS

| Modelo | Control | Ejemplo |
|--------|---------|---------|
| IaaS | Máximo | VMs, VNet |
| PaaS | Medio | App Service |
| SaaS | Mínimo | Microsoft 365 |
```

#### 3. Links (Conexiones)

Wikilinks que conectan conceptos:

```markdown
Ver también: [[Shared Responsibility Model]]
Ejemplo práctico: [[AZ-900 - Practice Labs#Lab 1]]
```

---

### Workflow Diario

```mermaid
graph LR
    A[1. Abrir nota<br/>Ctrl+O] --> B[2. Leer<br/>40 min]
    B --> C[3. Actualizar<br/>frontmatter]
    C --> D[4. Preguntas<br/>20 min]
    D --> E[5. Ver progreso<br/>Dashboard]
    
    style A fill:#007bff,color:#fff
    style C fill:#28a745,color:#fff
    style E fill:#ffc107,color:#000
```

**1. Abrir nota**: Quick Switcher (`Ctrl+O`) → escribe "cloud concepts" → Enter

**2. Leer**: 40 minutos de teoría

**3. Actualizar frontmatter**:
```yaml
status: in-progress  # O completed si terminaste
last_review: 2026-04-23
review_count: 2  # +1 cada vez
```

**4. Responder preguntas**: 20 preguntas de práctica

**5. Ver progreso**: Abre `AZ-900 Progress Tracker.base`

---

## 📂 Estructura del Vault

```
AZ-900SBE/
│
├── 🏠 START HERE.md                    ← Empieza aquí
├── ⚡ INICIO RÁPIDO.md                 ← Guía de 5 min
├── 📘 GUÍA RÁPIDA.md                   ← Tutorial completo
├── 📋 RESUMEN.md                       ← Referencia técnica
│
├── AZ-900/ (Tu prioridad)
│   ├── AZ-900 🏠 Home.md              ← Centro de comando
│   ├── AZ-900 📅 Plan de Estudio.md   ← 30 días detallados
│   ├── AZ-900 📝 Notas Rápidas.md     ← Tu espacio personal
│   │
│   ├── Dominios/
│   │   ├── AZ-900 - Cloud Concepts.md
│   │   ├── AZ-900 - Azure Architecture.md
│   │   ├── AZ-900 - Management.md
│   │   └── AZ-900 - Pricing Support.md
│   │
│   ├── Tracking/ (Bases automáticas)
│   │   ├── AZ-900 Progress Tracker.base
│   │   ├── AZ-900 Review Schedule.base
│   │   └── AZ-900 Practice Questions Tracker.base
│   │
│   └── Práctica/
│       ├── AZ-900 - Practice Questions.md
│       ├── AZ-900 - Quick Reference.md
│       └── AZ-900 - Labs Básicos.md
│
├── AZ-104/ (Para después)
│   ├── AZ-104-Home.md
│   ├── AZ-104 - [5 dominios].md
│   ├── AZ-104 - Plan de Estudio 8 Semanas.md
│   ├── AZ-104 - Practice Labs.md (16+ labs)
│   └── [3 Bases de tracking]
│
└── Templates/
    ├── Practice Question Template.md
    └── Lab Notes Template.md
```

---

## 🎓 Metodología

Este segundo cerebro implementa técnicas de aprendizaje científicamente probadas:

### 1. Active Recall
En vez de re-leer pasivamente, el sistema te fuerza a **recordar activamente** con preguntas de práctica.

### 2. Spaced Repetition
El sistema te indica **cuándo** repasar cada tema basado en el algoritmo de Hermann Ebbinghaus.

### 3. Interleaving
Mezclas diferentes dominios en lugar de estudiar uno solo durante semanas.

### 4. Elaborative Interrogation
Conectas conceptos con wikilinks, creando una **red de conocimiento** en vez de hechos aislados.

### 5. Feynman Technique
Usas `📝 Notas Rápidas` para explicar conceptos con tus propias palabras.

---

## 💡 Atajos de Obsidian Esenciales

| Atajo | Función | Cuándo usar |
|-------|---------|-------------|
| `Ctrl+O` | Quick Switcher | **MÁS IMPORTANTE** - Buscar notas |
| `Ctrl+N` | Nueva nota | Crear apuntes rápidos |
| `Ctrl+E` | Toggle preview | Ver nota renderizada |
| `Ctrl+G` | Graph View | Visualizar conexiones |
| `Ctrl+F` | Buscar en nota | Buscar palabra |
| `Ctrl+Shift+F` | Buscar en vault | Buscar global |
| `Alt+←` | Back | Volver a nota anterior |

**Pro tip**: Usa `Ctrl+O` para TODO. Es 10x más rápido que navegar por folders.

---

## 📊 Estadísticas del Proyecto

- **📄 Total de archivos**: 33
- **📝 Líneas de contenido**: 9,763+
- **⏱️ Tiempo de creación**: 4 horas
- **🎯 Certificaciones cubiertas**: AZ-900, AZ-104 (AZ-204, AZ-400 en estructura)
- **📚 Dominios documentados**: 9
- **❓ Preguntas de práctica**: 150+
- **🧪 Labs prácticos**: 16+
- **📊 Bases automáticas**: 6

---

## 🎯 Métricas de Éxito

Estás listo para el examen cuando:

- [ ] Todos los dominios: `status: completed`
- [ ] Accuracy >80% en TODOS los dominios
- [ ] Simulacro completo: ≥80%
- [ ] Puedes explicar conceptos clave sin notas
- [ ] Has completado al menos 300 preguntas de práctica
- [ ] Review Schedule no muestra temas vencidos

---

## 🛣️ Roadmap de Certificaciones

```mermaid
graph TB
    A[AZ-900<br/>Fundamentals<br/>✅ Completo] --> B[AZ-104<br/>Administrator<br/>✅ Completo]
    B --> C{Elige tu camino}
    C -->|Developer| D[AZ-204<br/>Developer<br/>📅 Futuro]
    C -->|DevOps| E[AZ-400<br/>DevOps Engineer<br/>📅 Futuro]
    B --> F[AZ-305<br/>Solutions Architect<br/>📅 Futuro]
    
    style A fill:#28a745,stroke:#1e7e34,color:#fff
    style B fill:#28a745,stroke:#1e7e34,color:#fff
    style C fill:#007bff,stroke:#0056b3,color:#fff
    style D fill:#6c757d,stroke:#495057,color:#fff
    style E fill:#6c757d,stroke:#495057,color:#fff
    style F fill:#6c757d,stroke:#495057,color:#fff
```

---

## 🤝 Contribuir

Este es un vault personal de estudio, pero si encuentras errores o quieres agregar contenido:

1. Fork este repositorio
2. Crea una rama: `git checkout -b feature/nueva-funcionalidad`
3. Commit tus cambios: `git commit -m 'Agregar nueva funcionalidad'`
4. Push: `git push origin feature/nueva-funcionalidad`
5. Abre un Pull Request

---

## 📜 Licencia

Este proyecto está bajo la licencia MIT. Ver archivo `LICENSE` para más detalles.

**Nota**: El contenido está basado en documentación oficial de Microsoft y recursos públicos. No es material oficial de Microsoft.

---

## 🙏 Agradecimientos

- **Microsoft Learn** - Por la documentación oficial gratuita
- **Obsidian** - Por crear la mejor herramienta de gestión de conocimiento
- **Comunidad Azure** - Por compartir experiencias y tips

---

## 📞 Recursos Oficiales

### Microsoft Learn
- [AZ-900 Exam Page](https://learn.microsoft.com/certifications/exams/az-900)
- [AZ-104 Exam Page](https://learn.microsoft.com/certifications/exams/az-104)
- [Azure Documentation](https://docs.microsoft.com/azure)

### Azure Free Tier
- [Crear cuenta gratuita](https://azure.microsoft.com/free) - $200 crédito por 30 días

### Obsidian
- [Obsidian.md](https://obsidian.md) - Descarga gratuita
- [Obsidian Help](https://help.obsidian.md) - Documentación oficial
- [Obsidian Bases](https://help.obsidian.md/bases) - Guía de Bases

---

## 🎉 Palabras Finales

Este **Segundo Cerebro** no es solo un conjunto de notas. Es un **sistema completo** diseñado para:

✅ **Optimizar tu aprendizaje** con técnicas científicas  
✅ **Ahorrar tiempo** con contenido ya estructurado  
✅ **Rastrear tu progreso** automáticamente  
✅ **Aprobar certificaciones** con confianza  
✅ **Construir conocimiento** que dura años  

**Con 1 hora diaria durante 4 semanas, aprobarás el AZ-900.**

**Con 1-2 horas diarias durante 8 semanas, aprobarás el AZ-104.**

**El sistema está listo. Ahora depende de ti.**

---

## 🚀 Empieza Ahora

```bash
# Clona el repo
git clone https://github.com/Luchitolaralover/AZ-900SBE.git

# Abre con Obsidian
# File → Open folder as vault → Selecciona AZ-900SBE

# Lee primero
🏠 START HERE.md

# Empieza a estudiar
AZ-900 - Cloud Concepts.md
```

**¡Éxito en tu certificación! 🎓💙**

---

<div align="center">

**⭐ Si este vault te ayudó, considera darle una estrella en GitHub ⭐**

Made with 💙 and ☕ by Luis Calabro

*Vault creado: Abril 2026*  
*Última actualización: Abril 2026*  
*Versión: 3.0 - AZ-900 Priority Edition*

</div>

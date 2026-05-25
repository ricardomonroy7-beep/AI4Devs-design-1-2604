# PLAN DE ACCIÓN — Actividad LTI (Módulo 4 · AI4Devs)

> **Documento de orquestación.** Es la fuente de verdad del trabajo. Cualquier agente o ventana
> nueva debe leer **primero** este archivo y `_work/99_progress.md` antes de actuar.
> **Autor:** RMA · **Branch de trabajo:** `solved_design_1_RMA` · **Repo:** `AI4Devs_design-1-2604`

---

## 0. Resumen de decisiones (fijadas)

| Decisión | Valor |
|---|---|
| Enfoque | **Híbrido**: los agentes usan el contexto del repo (specboot / standards / agentes), pero la **entrega es solo** `LTI-RMA.md` + `prompts.md` |
| Diagramas | **Mermaid** en todo |
| C4 | **flowchart-emulado** (subgraphs + `classDef`) por fiabilidad de render en GitHub; C4 nativo solo como prueba opcional |
| Componente C4 a profundidad | **Screening / Matching Engine** (motor de cribado asistido por IA) |
| Idioma entregable | `LTI-RMA.md` en **inglés** + **resumen ejecutivo en español** |
| Idioma `prompts.md` | **Español** |
| Git | **Manual** (el usuario hace branch, commit, push, PR). Ningún agente ejecuta git |
| Ruta entrega | `AI4Devs-design-1-2604/LTI-RMA.md` y `AI4Devs-design-1-2604/prompts.md` |

---

## 1. Contexto identificado del repo (para los agentes)

- **Dominio:** LTI = ATS (Applicant Tracking System) — *Leadership · Technology · Impact*.
- **Backend (plantilla specboot):** Node + Express + **Prisma** + **PostgreSQL** + Jest, bajo **Clean Architecture / DDD** (capas Domain / Application / Presentation). Ref: `docs/backend-standards.md`.
- **Frontend:** React + **Create React App** (no Vite) + Bootstrap + Cypress. Ref: `docs/frontend-standards.md`.
- **Andamiaje agéntico ya montado:** `ai-specs/agents/` (backend, frontend, **product-strategy-analyst**), `ai-specs/skills/`, comandos OpenSpec (`/enrich-us`, `/ff`, `/apply`, `/verify`, `/adversarial-review`, `/archive`, `/commit`). OpenSpec **no** inicializado todavía.
- **⚠ Placeholders:** `docs/data-model.md`, `docs/api-spec.yml`, `docs/development_guide.md` traen el ATS LTI de ejemplo de specboot. Úsalos como **semilla**, no como verdad fijada; el modelo real lo definimos nosotros.
- **Naturaleza del módulo:** es de **diseño**. Solo artefactos (no implementación). La stack arriba solo importa para que el modelo de datos y los diagramas sean **coherentes** con ella.

---

## 2. Arquitectura de ejecución y routing de modelos (eficiencia de tokens)

| Rol | Herramienta / modelo | Para qué |
|---|---|---|
| **Orquestador / Revisor (O)** | **Este chat — Opus 4.7 adaptativo** | Plan, decisiones, revisión de cada sección contra rúbrica, resumen en español, curaduría de `prompts.md`, investigación web puntual |
| **Arquitecto (CC-Opus)** | **Claude Code · Opus** | Tareas de **arquitectura y razonamiento alto**: diseño de alto nivel (Fase 4) y C4 del Screening Engine (Fase 5). Delega lo mecánico a subagentes Haiku |
| **Redactor (CC-Sonnet)** | **Claude Code · Sonnet** | **Complejidad media**: PRD, sección 1 (overview/Lean Canvas), casos de uso (Fase 2), modelo de datos (Fase 3) |
| **Subagentes (sub-Haiku)** | **Haiku** (delegados por CC-Opus) | **Mecánico**: generar/validar sintaxis Mermaid, tablas de atributos tipados, diccionario de datos, lint markdown, ensamblado/concatenación, verificación de TOC |
| **Fallback** | **Cursor** | Solo si se acaban los tokens de sesión y quedan tareas atómicas pendientes |
| **Usuario (U)** | Manual | Git (branch/commit/push/PR), validación visual de render en GitHub, pegar prompts en `prompts.md`, decisiones de negocio |

**Regla de delegación para CC-Opus:** cuando una tarea sea de *transformación de texto a sintaxis* (Mermaid, tablas, lint), **delega a un subagente Haiku** y limita tu propio razonamiento Opus a diseño y revisión. Esto está marcado por tarea abajo con `→ sub-Haiku`.

---

## 3. Sistema de contexto compartido

Como se trabaja con varias ventanas/agentes, el estado vive **en archivos del repo** (no en la memoria de un chat). Estructura de trabajo dentro de `AI4Devs-design-1-2604/LTI-RMA/`:

```
AI4Devs-design-1-2604/LTI-RMA/
├── LTI-RMA.md            ← ENTREGABLE final (EN + resumen ES)
├── prompts.md            ← ENTREGABLE (ES)
└── _work/                ← scratch, NO va al PR (borrar o gitignore al final)
    ├── 00_PLAN.md        ← este plan
    ├── 01_context.md     ← contexto compartido condensado (todos lo leen primero)
    ├── 02_research_prd.md← investigación de mercado + PRD
    ├── 99_progress.md    ← bitácora de tareas (handoff entre agentes)
    ├── s1_overview.md
    ├── s2_usecases.md
    ├── s3_datamodel.md
    ├── s4_highlevel.md
    └── s5_c4.md
```
Nota: sistema propuesto por Orquestador, se debe cruzar con los repositorios que actualmente viven en la carpeta `AI4Devs-design-1-2604/`

**Protocolo de arranque de cada sesión/agente** (pegar como primer mensaje):

```
Lee, en este orden y sin actuar todavía:
1) AI4Devs-design-1-2604/_work/00_PLAN.md  (plan maestro)
2) AI4Devs-design-1-2604/_work/01_context.md  (contexto y convenciones)
3) AI4Devs-design-1-2604/_work/99_progress.md  (qué está hecho y qué sigue)
Además, para coherencia técnica, ten presentes: docs/backend-standards.md,
docs/frontend-standards.md y docs/data-model.md (placeholder, solo semilla).
Cuando termines, indícame qué tareas atómicas completaste y actualiza 99_progress.md.
Confirma que entendiste y dime la primera tarea que vas a ejecutar.
```

**Disciplina de bitácora:** al terminar cualquier tarea, el agente añade una fila a `99_progress.md` (ID, estado, modelo, archivo de salida, notas). Así el siguiente agente sabe dónde retomar sin releer todo.

**Convenciones para todos los agentes:**
- Idioma: contenido de `LTI-RMA.md` y archivos `s*_*.md` en **inglés**; `prompts.md` en **español**.
- Diagramas: **Mermaid** dentro de bloques ```` ```mermaid ````.
- Coherencia: nombres de entidades/servicios **idénticos** en todas las secciones (casos de uso ↔ modelo de datos ↔ arquitectura ↔ C4).
- Tipos en modelo de datos: usar tipos compatibles con **Prisma/PostgreSQL** (`String`, `Int`, `Boolean`, `DateTime`, `Decimal`, `Enum`, `Json`, etc.).

---

## 4. Mapa rúbrica → fase → entrega

| # | Requisito de la actividad | Fase | Sección en `LTI-RMA.md` |
|---|---|---|---|
| 1 | Descripción de LTI, valor añadido, ventajas competitivas, funciones + **Lean Canvas** | 1 | §1 Overview & §2 Lean Canvas |
| 2 | **3 casos de uso** principales con diagrama cada uno | 2 | §3 Use Cases |
| 3 | **Modelo de datos** (entidades, atributos nombre+tipo, relaciones) | 3 | §4 Data Model |
| 4 | **Diseño de alto nivel** explicado + diagrama | 4 | §5 High-Level Design |
| 5 | **Diagrama C4** a profundidad en un componente | 5 | §6 C4 — Screening Engine |
| — | `prompts.md` (ES) | 7 | archivo aparte |

---

## 5. Fases y tareas atómicas

> Formato: `ID` · **Quién** · *Qué* · → salida. Las tareas marcadas `→ sub-Haiku` las delega CC-Opus.

### FASE 0 — Preparación (Usuario + O)
- `T0.1` **U** · Confirmar/crear branch `solved_design_1_RMA` activa; crear `AI4Devs-design-1-2604/` y `AI4Devs-design-1-2604/_work/`. *(manual)*
- `T0.2` **U** · Guardar este plan como `_work/00_PLAN.md`.
- `T0.3` **O** · Generar `_work/01_context.md` desde la plantilla del Anexo A. → `01_context.md`
- `T0.4` **U** · Crear `_work/99_progress.md` con la plantilla del Anexo B.

### FASE 1 — Investigación + PRD + Overview + Lean Canvas → §1–§2 (O + CC-Sonnet)
- `T1.1` **O** · Investigación de mercado: 4–6 ATS de referencia (p. ej. Greenhouse, Lever, Workday Recruiting, Ashby, Recruitee) + tabla comparativa de features y huecos de mercado. → `02_research_prd.md`
- `T1.2` **CC-Sonnet** · Redactar **PRD condensado** (problema, objetivos medibles, user stories top, requisitos funcionales y no funcionales, métricas de éxito). → `02_research_prd.md`
- `T1.3` **CC-Sonnet** · Redactar §1 (EN): descripción breve de LTI, propuesta de valor, ventajas competitivas, funciones principales. → `s1_overview.md`
- `T1.4` **CC-Sonnet** · **Lean Canvas**: tabla de los 9 bloques + diagrama Mermaid en `flowchart` tipo rejilla (Problem, Solution, UVP, Unfair Advantage, Customer Segments, Key Metrics, Channels, Cost, Revenue). → append `s1_overview.md` `→ sub-Haiku` (formato tabla + sintaxis)
- `T1.5` **O** · Revisión §1–§2 contra rúbrica y coherencia con PRD.

### FASE 2 — Casos de uso → §3 (CC-Sonnet + sub-Haiku + O)
- `T2.1` **CC-Sonnet** · Definir actores (Recruiter, Hiring Manager, Candidate, Admin, AI System) y **elegir los 3 casos de uso principales**. Recomendados: (1) *Publish job & receive applications*; (2) *AI-assisted candidate screening & matching*; (3) *Recruiter–Hiring Manager collaboration & evaluation*. → `s2_usecases.md`
- `T2.2` **CC-Sonnet** · Para cada caso: actor, precondición, flujo principal, flujos alternativos, postcondición (EN). → `s2_usecases.md`
- `T2.3` **sub-Haiku** · 3 diagramas Mermaid de casos de uso. *(Mermaid no tiene tipo "use case" nativo → usar `flowchart LR` con nodos actor `([Actor])` y casos de uso en nodos estadio `(["Use case"])`; relaciones `include`/`extend` como etiquetas de arista.)* → append `s2_usecases.md`
- `T2.4` **O** · Revisión: `include`/`extend` correctos (error típico del módulo), actores bien vinculados, nombres coherentes con §1.

### FASE 3 — Modelo de datos → §4 (CC-Sonnet + sub-Haiku + O)
- `T3.1` **CC-Sonnet** · Derivar entidades del dominio desde los casos de uso (semilla: `docs/data-model.md`). Núcleo sugerido: `Company`, `User`, `Candidate`, `JobPosting`, `Application`, `Resume`, `PipelineStage`, `Interview`, `Evaluation`, `MatchResult`, `Skill`, `Notification`, `AuditLog`. → `s3_datamodel.md`
- `T3.2` **CC-Sonnet** · Por entidad: atributos con **nombre + tipo** (tipos Prisma/PostgreSQL), PK/FK, y relaciones con cardinalidad (1:N, N:M). → `s3_datamodel.md`
- `T3.3` **sub-Haiku** · Mermaid `erDiagram` con entidades, atributos tipados y relaciones (cardinalidad + verbo). → append `s3_datamodel.md`
- `T3.4` **sub-Haiku** · Diccionario de datos (tabla: entidad · atributo · tipo · descripción). → append `s3_datamodel.md`
- `T3.5` **O** · Revisión: normalización razonable, FKs correctas, coherencia con casos de uso y con Prisma/PostgreSQL.

### FASE 4 — Diseño de alto nivel → §5 (CC-Opus + sub-Haiku + O)
- `T4.1` **CC-Opus** · Definir arquitectura de alto nivel aplicando los **5 pasos del módulo** (principios → dominio → capas → núcleo → buenas prácticas) sobre **Clean Architecture/DDD**: distribución de componentes (React/CRA, API Express, capa de dominio, Prisma/PostgreSQL), servicios (Auth, **Screening/IA**, Notifications), sistemas externos (proveedor LLM/embeddings, email, almacenamiento de CVs, SSO), y patrones de comunicación (REST + eventos/colas si aplica). → `s4_highlevel.md`
- `T4.2` **sub-Haiku** · Diagrama Mermaid `flowchart` del sistema (Usuarios → Frontend → API → Servicios → DB(s) + sistemas externos), estilo similar al ejemplo del módulo. → append `s4_highlevel.md`
- `T4.3` **CC-Opus** · Mini-ADR de decisiones clave (monolito modular vs microservicios; por qué Clean Arch; dónde vive la IA). → append `s4_highlevel.md`
- `T4.4` **O** · Revisión de coherencia con stack del repo y con el modelo de datos.

### FASE 5 — C4 a profundidad: Screening Engine → §6 (CC-Opus + sub-Haiku + U + O) — **crítica**
- `T5.1` **CC-Opus** · Narrar los 4 niveles C4 (Context, Container, Component, Code) **breves para encuadrar**, y **profundizar a nivel Component** dentro del contenedor *Screening Service*. Componentes sugeridos: `Resume Parser`, `Embedding/Vectorizer`, `Job–Candidate Matcher/Scorer`, `Ranking & Filtering`, `Explainability/Bias Check`, `LLM Gateway` (adaptador a proveedor externo), `Results Repository` (Prisma), `Feedback Loop Ingester`, `API Controller`. Responsabilidades, dependencias, tecnologías y flujo de datos. → `s5_c4.md`
- `T5.2` **CC-Opus** · Escribir el C4 en Mermaid **como `flowchart TB` con subgraphs + `classDef`** (Person, System Boundary, Container, Component, External System con estilos distintos). *Método primario por fiabilidad en GitHub.* → append `s5_c4.md` `→ sub-Haiku` (sintaxis)
- `T5.3` **sub-Haiku** · Validar sintaxis de **todos** los bloques Mermaid del documento + lint markdown.
- `T5.4` **U** · **Validación visual en GitHub**: push a `solved_design_1_RMA`, abrir el `.md` en la vista renderizada de GitHub y confirmar que **todos** los Mermaid (incl. C4) renderizan limpio. Si se intentó el C4 nativo y falla, quedarse con la versión `flowchart`-C4. *(manual)*
- `T5.5` **O** · Revisión final del C4: niveles correctos, profundidad real en el componente elegido, coherencia con §5.

### FASE 6 — Ensamblado del entregable (sub-Haiku + O)
- `T6.1` **sub-Haiku** · Concatenar `s1..s5` en `LTI-RMA.md` con portada (título, autor RMA, módulo, fecha), TOC y numeración de secciones consistente (EN). → `LTI-RMA.md`
- `T6.2` **O** · Redactar **"Resumen ejecutivo (Español)"** al inicio del documento. → `LTI-RMA.md`
- `T6.3` **O** · QA final contra el checklist de rúbrica (sección 4 de este plan).
- `T6.4` **sub-Haiku** · Lint final, verificar enlaces del TOC, limpiar formato. → `LTI-RMA.md`

### FASE 7 — `prompts.md` en español (O + U)
- `T7.1` **O** · Crear estructura de `prompts.md` (Anexo C): por fase, lista ordenada de prompts + modelo/herramienta usado en cada uno.
- `T7.2` **U** *(continuo)* · Pegar los prompts **reales** usados en cada fase, incluido el prompt que generó este plan y los de Claude Code.
- `T7.3` **O** · Consolidar y generar el **meta-prompt final (DRASTIC)**, documentando explícitamente que fue asistido por IA.

### FASE 8 — Entrega (Usuario, manual)
- `T8.1` **U** · Actualizar el repo base antes de publicar (sync upstream) para evitar conflictos.
- `T8.2` **U** · Quitar/ignorar `_work/` del commit (entrega = `LTI-RMA.md` + `prompts.md`).
- `T8.3` **U** · Commit descriptivo en `solved_design_1_RMA` → push.
- `T8.4` **U** · Abrir Pull Request (incluir iniciales **RMA** en el título; pegar prompt consolidado en la descripción si aplica).

---

## 6. Checklist de rúbrica (QA final, Fase 6)

- [ ] Descripción breve de LTI + valor añadido + ventajas competitivas + funciones principales.
- [ ] Lean Canvas presente y legible (9 bloques).
- [ ] Exactamente **3** casos de uso, cada uno con su diagrama Mermaid.
- [ ] Modelo de datos con entidades, **atributos (nombre + tipo)** y relaciones; diagrama `erDiagram`.
- [ ] Diseño de alto nivel **explicado + diagrama**.
- [ ] Diagrama **C4** con profundidad en el **Screening Engine**.
- [ ] Todos los Mermaid **renderizan en GitHub** (validado por U).
- [ ] Documento en **inglés** + **resumen en español**.
- [ ] `prompts.md` (ES) con todos los prompts + modelo usado + meta-prompt final.
- [ ] Nombres coherentes entre secciones; entrega = solo `.md` + `prompts.md`.

---

## Anexo A — Plantilla `01_context.md`

```markdown
# Contexto compartido — LTI-RMA
- Producto: LTI, ATS asistido por IA. Diferenciador: screening/matching inteligente y colaboración en tiempo real.
- Stack (coherencia): Backend Express + Prisma + PostgreSQL (Clean Arch/DDD). Frontend React + CRA + Bootstrap.
- Entrega: AI4Devs-design-1-2604/LTI-RMA.md (EN + resumen ES) y AI4Devs-design-1-2604/prompts.md (ES).
- Diagramas: Mermaid. C4 = flowchart TB + subgraphs + classDef (no C4 nativo).
- Convenciones de nombres (mantener idénticos en todas las secciones):
  Entidades: Company, User, Candidate, JobPosting, Application, Resume, PipelineStage,
  Interview, Evaluation, MatchResult, Skill, Notification, AuditLog.
  Servicios: Auth Service, Screening Service, Notification Service, API Gateway.
- Reglas: contenido del entregable en inglés; tipos Prisma/PostgreSQL; nada de implementación.
```

## Anexo B — Plantilla `99_progress.md`

```markdown
# Bitácora de tareas — LTI-RMA
| ID | Tarea | Estado | Modelo/Herramienta | Salida | Notas |
|----|-------|--------|--------------------|--------|-------|
| T0.1 | Branch + carpetas | ☐ | U |  |  |
| T1.1 | Investigación mercado | ☐ | O |  |  |
| ... |  | ☐ |  |  |  |
Estados: ☐ pendiente · ◐ en curso · ✔ hecho
```

## Anexo C — Esqueleto `prompts.md` (ES)

```markdown
# Prompts — LTI-RMA (Módulo 4)

## Fase 0 · Plan y contexto
1. [Claude chat · Opus 4.7] <prompt que generó el plan>
...

## Fase 1 · Investigación / PRD / Overview / Lean Canvas
...

## Fase 2 · Casos de uso
...

## Fase 3 · Modelo de datos
...

## Fase 4 · Diseño de alto nivel
...

## Fase 5 · C4 — Screening Engine
...

## Meta-prompt final (DRASTIC, asistido por IA)
<prompt consolidado>  ← se documenta que fue generado/refinado con IA
```

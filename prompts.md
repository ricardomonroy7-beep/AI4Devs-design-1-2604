# Prompts — LTI-RMA (Módulo 4 · AI4Devs)

> **Autor:** RMA · **Branch:** `solved_design_1_RMA`
> Este archivo documenta todos los prompts usados para producir [LTI-RMA.md](./LTI-RMA.md). Está escrito en español por convención del entregable. Los prompts internos en inglés se muestran tal cual fueron ejecutados.
> Convención de cabecera por prompt: **modelo / herramienta · objetivo · salida**.

---

## Fase 0 · Plan maestro y contexto

### P0.1 — Generación del plan de acción (meta-prompt fundacional)

**Modelo:** Claude (chat web) · **Objetivo:** generar `work/PLAN_DE_ACCION_LTI-RMA.md` como fuente de verdad de toda la actividad · **Salida:** plan maestro con fases, routing de modelos, rúbrica.

```
#
ERES UN SOFTWARE DEVELOPER SENIOR Y ARQUITECTO DE SISTEMAS SENIOR. VAMOS A REALIZAR LA ACTIVIDAD DEL MODULO 4 DE AI4DEVS. ESTE CHAT ES PARA ORGANIZAR EL TRABAJO A REALIZAR.

#
SOLICITUDES:
    CREA EL PLAN GENERAL DE ACCION PARA COMPLETAR LA ACTIVIDAD DE LIDR, DEBE INCLUIR LOS PASOS A SEGUIR DE PARTE DEL USUARIO, LAS ACTIVIDADES REALIZADAS POR LA IA/AGENTE Y LOS OUTPUTS ESPERADOS HASTA EL .MD FINAL A SUBIR
    NO NECESARIAMENTE SE VA A REALIZAR TODO EN UN SOLO CHAT O AGENTE, SE PUEDES USAR VARIOS Y MULTIPLES HERRAMIENTAS, YA SEA ORQUESTANDO O HACIENDO "MANUALMENTE", TU DECIDE LO QUE ME CONVENGA

#
CONSTRAINTS:
    IDENTIFICA EL STACK Y EL CONTENIDO YA PRESENTE EN LA CARPETA.
    ORGANIZA TAREAS ATOMICAS (PEQUEÑAS PARA QUE LAS PUEDA REALIZAR LA IA CORRECTAMENTE) DENTRO DE CADA SECCION A TRABAJAR
    REALIZAME LAS PREGUNTAS NECESARIAS SI TE FALTA INFORMACION O CONTEXTO ANTES DE CREAR EL PLAN DE TRABAJO, NO SUPONGAS NADA.

#
PROCEDIMENTO QUE SE APRENDIO EN LA TEORIA DEL MODULO DEL MASTER PARA LA ACTIVIDAD Y SE DESEA APLICAR:

DEFINIR PRD

INSPIRACION DEL MERCADO

DEFINIR CASOS DE USO
    DIAGRAMAS UML

MODELADO DE DATOS
    ENTIDADES EN MODELOS DE DATOS
    DIAGRAMAS MERMAID

DISEÑO DE SISTEMA Y ARQUITECTURA DE ALTO NIVEL
    ARQUITECTURA DE SOFTWARE, DISTRIBUCION DE COMPONENTES, INTEGRACION DE SISTEMAS EXTERNOS, PATRONES DE COMUNICACION
    CLEAN ARQUITECTURE

PASOS PARA ARQUITECTURA
    COMPRENDER PRINCIPIOS
    ANALIZAR DOMINIO
    DISEÑAR CAPAS
    IMPLEMENTAR EL NUCLEO
    ADOPTAR BUENAS PRACTICAS

#
SOLICITUD DIRECTA DE LA ACTIVIDAD:

    DESCRIPCION BREVE DEL SOFTWARE LTI, FUNCIONES PRINCIPALES, INCLUYENDO LEAN CANVAS
    DESCRIPCION DE 3 CASOS DE USO PRINCIPALES, CON DIAGRAMAS MERMAID ASOCIADOS
    MODELO DE DATOS CON ENTIDADES, ATRIBUTOS Y RELACIONES
    DISEÑO DEL SISTEMA A ALTO NIVEL, INCLUYENDO DIAGRAMA MERMAID
    DIAGRAMA C4 CON PROFUNDIDAD A UN SOLO COMPONENTE
```

### P0.2 — Arranque en Claude Code (EJECUCION DEL PLAN)

**Modelo:** Claude Code · Opus 4.7 · **Objetivo:** leer el plan maestro y comenzar la ejecución en la ventana de Claude Code · **Salida:** plan de ejecución operativo en `~/.claude/plans/...`.

```
MASTER AI4DEVS\M.4\AI4Devs-design-1-2604\work\PLAN_DE_ACCION_LTI-RMA.md"
READ IT. AND LETS GET TO IT. WE ARE NOT BUILDING SOFTWARE, SO DONT FOLLOW SDD STRAIGHT AHEAD,
YOUR GUIDE IS "PLAN DE ACCION LTI RMA", MAKE SURE TO REMEMBER ITS YOUR BASE.
```

### P0.3 — Generación del contexto compartido

**Modelo:** Claude Code · Opus 4.7 · **Objetivo:** crear `work/01_context.md` desde el Anexo A del plan maestro, añadiendo decisiones de chat (entrega en raíz, modelo de datos re-derivado, todo se ejecuta en esta ventana) · **Salida:** [work/01_context.md](./work/01_context.md).

```
Crea work/01_context.md a partir del Anexo A del plan maestro. Refleja además
las tres decisiones cerradas en este chat:
1) Entrega en raíz de AI4Devs-design-1-2604/ (no en subcarpeta).
2) Modelo de datos re-derivado desde cero desde los casos de uso
   (NO heredar docs/data-model.md, solo se mira como referencia tangencial).
3) Ejecución concentrada en esta ventana (Opus 4.7); fallback DRASTIC para Sonnet
   solo si se acaba el contexto.
Mantén entidades, servicios y actores canónicos para que las 5 secciones sean coherentes.
```

---

## Fase 1 · Investigación de mercado + PRD + Overview + Lean Canvas

### P1.1 — Investigación de mercado (WebSearch)

**Modelo:** Claude Code · Opus 4.7 + herramienta WebSearch · **Objetivo:** validar el panorama 2025–2026 de ATS de referencia y los huecos de mercado · **Salida:** insumo para [work/02_research_prd.md](./work/02_research_prd.md).

Búsqueda 1:
```
AI-native ATS 2026 comparison Greenhouse Lever Ashby Workday Recruiting
Eightfold Paradox features pricing
```

Búsqueda 2:
```
applicant tracking system market gaps 2026 AI screening matching
collaboration HR pain points
```

### P1.2 — Redacción del PRD condensado y de la investigación

**Modelo:** Claude Code · Opus 4.7 · **Objetivo:** consolidar la investigación + redactar PRD (problema, objetivos medibles, user stories top, FR/NFR, métricas) · **Salida:** [work/02_research_prd.md](./work/02_research_prd.md).

```
Con base en los resultados de WebSearch que acabamos de recibir, redacta
work/02_research_prd.md con cuatro bloques:
1) Market context (tamaño, crecimiento, % de adopción IA).
2) Competitive landscape — tabla comparativa con 6 ATS (sweet spot, ángulo IA,
   fortaleza, debilidad).
3) Market gaps identificados (5 puntos máximo).
4) PRD condensado: problem statement, vision, goals medibles, primary user roles,
   top user stories, FR (numerados FR-1..FR-13), NFR (numerados NFR-1..NFR-7),
   success metrics + counter-metrics, out-of-scope v1.
Cita las fuentes al final.
```

### P1.3 — §1 Overview + §2 Lean Canvas

**Modelo:** Claude Code · Opus 4.7 · **Objetivo:** redactar la sección §1 (descripción + valor + ventajas + funciones) y el Lean Canvas de 9 bloques con diagrama Mermaid · **Salida:** [work/s1_overview.md](./work/s1_overview.md).

```
Redacta work/s1_overview.md con dos partes:
PARTE 1 — §1 Overview (EN):
  - 1.1 What LTI is (un párrafo, claro y breve)
  - 1.2 The problem LTI solves (apoyado en el gap analysis del PRD)
  - 1.3 Added value (tabla pain→solution→outcome)
  - 1.4 Competitive advantages (5 puntos, cada uno con la razón técnica)
  - 1.5 Main functions v1 (lista corta de capacidades, usando los nombres
    canónicos de entidades del contexto compartido)
PARTE 2 — §2 Lean Canvas:
  - 2.1 Tabla con los 9 bloques canónicos (numeración 1..9)
  - 2.2 Diagrama Mermaid flowchart TB con 3 subgraphs (rejilla del Lean Canvas)
    y classDef para que se vea homogéneo. Cada bloque conserva su número.
```

---

## Fase 2 · Casos de uso (§3)

### P2.1 — Selección de actores y 3 use cases + flujos + diagramas

**Modelo:** Claude Code · Opus 4.7 · **Objetivo:** redactar §3 con los 3 casos de uso principales, cada uno con especificación, flujo principal, flujos alternativos y diagrama Mermaid `flowchart LR` (con `include`/`extend` como etiquetas de arista) · **Salida:** [work/s2_usecases.md](./work/s2_usecases.md).

```
Redacta work/s2_usecases.md con:
- Tabla de actores (Recruiter, Hiring Manager, Candidate, Admin, AI System).
- UC-1 "Publish job & receive applications", UC-2 "AI-assisted candidate
  screening & matching", UC-3 "Recruiter ↔ Hiring Manager collaboration &
  evaluation".
- Para cada UC: summary · specification table (primary actor, secondary,
  preconditions, trigger, postconditions) · main flow numerado · alternative
  flows A1..A4 · diagrama Mermaid `flowchart LR` con actores como nodos `([])`
  y use cases como nodos `(["..."])`. Las relaciones `include`/`extend` van
  como etiquetas de arista, no como flechas especiales.
- Usa SIEMPRE los nombres de entidades del contexto compartido (Application,
  JobPosting, PipelineStage, MatchResult, Evaluation, Interview, etc.).
- Usa classDef para distinguir actores humanos vs AI System.
```

---

## Fase 3 · Modelo de datos (§4)

### P3.1 — Derivación de entidades + atributos tipados + ERD + diccionario

**Modelo:** Claude Code · Opus 4.7 · **Objetivo:** producir §4 con 13 entidades canónicas (más 3 tablas de unión), atributos tipados a Prisma/PostgreSQL, ERD Mermaid y diccionario de datos · **Salida:** [work/s3_datamodel.md](./work/s3_datamodel.md).

```
Re-deriva (NO heredes docs/data-model.md) un modelo de datos para LTI desde los
3 use cases. Entidades canónicas: Company, User, Candidate, JobPosting,
Application, Resume, PipelineStage, Interview, Evaluation, MatchResult, Skill,
Notification, AuditLog. Añade las 3 tablas de unión necesarias para las N:M
(CandidateSkill, JobPostingSkill, InterviewParticipant).

Por entidad incluye:
1) Propósito en 1-2 líneas.
2) Relaciones con cardinalidad (1:N, N:M) usando los nombres canónicos.

Después produce:
- Mermaid erDiagram con TODAS las entidades, atributos tipados (Int, String,
  Boolean, DateTime, Decimal, Enum, Json) y relaciones con verbo.
- Tabla de Enumerations con sus valores válidos.
- Diccionario de datos: tabla con entity · attribute · type · description para
  TODOS los atributos.
- Sección final con notas de integridad (tenant isolation, uniqueness,
  soft-delete vs immutable AuditLog, vector storage con pgvector, auditability).

Restricción: MatchResult debe llevar modelVersion, featureContributionsJson y
explanation NOT NULL. Es el contrato de explicabilidad que define §5/§6.
```

---

## Fase 4 · Diseño de alto nivel (§5)

### P4.1 — Arquitectura alto nivel + flowchart + mini-ADR

**Modelo:** Claude Code · Opus 4.7 · **Objetivo:** producir §5 aplicando los 5 pasos del módulo (principios → dominio → capas → núcleo → buenas prácticas), diagrama Mermaid del sistema y mini-ADRs de las decisiones de mayor impacto · **Salida:** [work/s4_highlevel.md](./work/s4_highlevel.md).

```
Redacta work/s4_highlevel.md aplicando los 5 pasos del módulo:
Step 1 — Principles (Clean Arch/DDD, modular monolith first, explainability
  as contract, event-driven solo donde importa, tenant safety, stateless API).
Step 2 — Domain (bounded contexts y agregados por contexto: Identity,
  Recruiting, Screening, Collaboration, Notifications, Audit).
Step 3 — Layers (Presentation / Application / Domain / Infrastructure con la
  regla de dependencias hacia adentro).
Step 4 — Core decisions (load-bearing): one Postgres con tenant by companyId +
  RLS; pgvector; LlmPort + EmbeddingPort; BullMQ on Redis; React+CRA+Bootstrap;
  S3-compatible para resumes.
Step 5 — Engineering practices (tests Jest/Cypress, CI/CD, observability,
  secretos, migraciones, feature flags).

Después añade:
- Diagrama Mermaid `flowchart LR` mostrando Users → Frontend (React/CRA) →
  API Gateway → Modular Monolith (6 servicios) → Workers (BullMQ) → Data
  (Postgres+pgvector, Redis, Object Storage) + sistemas externos. Usa classDef
  por capa.
- Mini-ADRs 1..5 (uno por decisión load-bearing): Status / Context / Decision /
  Consequences. Que el LLM viva detrás de ports debe ser ADR-2; explicabilidad
  como contrato debe ser ADR-5.
```

---

## Fase 5 · C4 — Screening / Matching Engine (§6)

### P5.1 — Narrativa C4 4 niveles + deep dive Component

**Modelo:** Claude Code · Opus 4.7 · **Objetivo:** producir los 4 niveles C4 con foco profundo en el componente Screening / Matching Engine · **Salida:** [work/s5_c4.md](./work/s5_c4.md).

```
Redacta work/s5_c4.md con los 4 niveles C4 dibujados como Mermaid
`flowchart TB` con classDef (NO uses C4 nativo de Mermaid — renderiza mal en
GitHub). Usa esta paleta de clases en TODOS los diagramas:
- person (azul), extSystem (rosa), boundary (gris dashed),
  container (naranja), component (morado), db (verde).

Estructura:
- §6.0 Style legend (tabla)
- §6.1 Level 1 — System Context: 4 actores + LTI System + 5 sistemas externos.
- §6.2 Level 2 — Containers: Frontend SPA, API Gateway, Modular Monolith
  (con sus 6 servicios), Worker Fleet, PG+pgvector, Redis, Object Storage,
  + sistemas externos. Marca el Screening Service con clase destacada.
- §6.3 Level 3 — Components (★ deep dive):
  Componentes obligatorios: API Controller, Screening Orchestrator,
  Resume Parser, Embedding/Vectorizer, Job-Candidate Matcher/Scorer,
  Ranking & Filtering, Explainability & Bias Check, LLM Gateway,
  Results Repository, Feedback Loop Ingester.
  Para cada uno: tabla con Responsibility · Key dependencies · Tech.
  Después: data flow numerado 1..10 de una pasada de scoring (trigger →
  orchestration → parse → embed → score → explain & bias → persist →
  rank → notify → feedback).
- §6.4 Level 4 — Code: NO dibujes diagrama de clases (fuera de alcance);
  describe ports, entities, handlers, adapters, tests en bullets cortos.
```

---

## Fase 6 · Ensamblado del entregable

### P6.1 — Concatenación + portada + TOC + Resumen Ejecutivo (ES)

**Modelo:** Claude Code · Opus 4.7 · **Objetivo:** ensamblar `s1..s5` en `LTI-RMA.md` con portada, Resumen Ejecutivo en español al inicio, y TOC numerado coherente · **Salida:** [LTI-RMA.md](./LTI-RMA.md).

```
Ensambla AI4Devs-design-1-2604/LTI-RMA.md con esta estructura:
1) Header (título, autor RMA, branch, fecha, status).
2) "Resumen Ejecutivo (Español)" — 3-4 párrafos densos cubriendo qué es LTI,
   problema, 5 ventajas competitivas, qué entrega cada sección, alcance v1
   y exclusiones. Lo demás del doc va en EN.
3) Table of Contents con anclas a §1..§6.
4) §1 Overview + §2 Lean Canvas (de s1_overview.md).
5) §3 Use Cases (de s2_usecases.md, los 3 UC con sus diagramas).
6) §4 Data Model (de s3_datamodel.md, incl. ERD y diccionario completos).
7) §5 High-Level Design (de s4_highlevel.md, incl. diagrama y los 5 ADRs).
8) §6 C4 — los 4 niveles con deep dive en Screening Engine
   (de s5_c4.md, los 3 diagramas y la tabla de componentes).
9) Appendix con las fuentes de la investigación.

Mantén coherencia exacta de nombres entre §3, §4, §5 y §6.
```

### P6.2 — QA contra la rúbrica

**Modelo:** Claude Code · Opus 4.7 · **Objetivo:** verificar el checklist de la rúbrica del plan maestro antes de cerrar Fase 6 · **Salida:** confirmación inline.

```
Recorre el checklist de la rúbrica (§6 del plan maestro) y marca cada bullet
contra el contenido actual de LTI-RMA.md. Si algo está incompleto, corrígelo.
No marques renderizado de Mermaid en GitHub — eso lo valida el usuario al
hacer push (T5.4 manual).
```

---

## Fase 7 · prompts.md

### P7.1 — Generación de este archivo

**Modelo:** Claude Code · Opus 4.7 · **Objetivo:** consolidar todos los prompts usados con su modelo + objetivo + salida, en español · **Salida:** este archivo.

---

## Plantilla DRASTIC para prompts derivados (Sonnet/otros)

> Plantilla corta y eficiente para reusar cuando se delegue una tarea atómica a otro modelo (p.ej. Sonnet en VS Code). Cubre los 7 ejes DRASTIC en una sola pantalla.

```
[D]irection  — Genera/edita <ARTEFACTO> en <RUTA>.
[R]esults    — Entregable concreto: <archivo / sección>. Criterio de éxito:
               <métrica binaria, p.ej. "Mermaid renderiza, sin errores de sintaxis">.
[A]udience   — Evaluador del Módulo 4 AI4Devs + equipo técnico del repo
               (Express/Prisma/PG · React/CRA/Bootstrap).
[S]tructure  — <Esqueleto numerado de la sección, encabezados y formato>.
[T]one       — Técnico, denso, breve. Sin marketing-speak.
[I]dentity   — Eres un arquitecto/redactor senior de software, no un tutor.
[C]ontext    — Lee primero: work/PLAN_DE_ACCION_LTI-RMA.md, work/01_context.md,
               work/99_progress.md. Convenciones: Mermaid en bloques ```mermaid```,
               C4 como flowchart TB + classDef (no C4 nativo), nombres canónicos
               de entidades/servicios/actores en TODAS las secciones, tipos
               compatibles con Prisma/PostgreSQL.
Restricciones — <constraints específicos por tarea>.
```

---

## Meta-prompt final (DRASTIC, asistido por IA)

> Este meta-prompt es el que dispararía la generación end-to-end de todo el entregable LTI-RMA en una sola pasada de un modelo capaz (Opus 4.7 o equivalente). Está documentado explícitamente como asistido por IA — cumple la regla de transparencia del módulo.

```
[D] Direction
Genera el entregable completo del Módulo 4 (AI4Devs) "Diseño de un sistema de
gestión de candidatos" para el producto LTI (un ATS asistido por IA). El
entregable consta de DOS archivos en la raíz de AI4Devs-design-1-2604/:
(1) LTI-RMA.md — documento de diseño completo, en inglés, con Resumen
Ejecutivo en español al inicio.
(2) prompts.md — todos los prompts usados en el proceso, en español.

[R] Results
LTI-RMA.md debe contener, en este orden y con esta numeración:
 §1 Overview (qué es LTI, problema, valor añadido, ventajas competitivas v1,
   funciones principales).
 §2 Lean Canvas (los 9 bloques canónicos en tabla + diagrama Mermaid
   `flowchart TB` en rejilla).
 §3 Use Cases (exactamente 3: Publish job & receive applications;
   AI-assisted candidate screening & matching; Recruiter ↔ Hiring Manager
   collaboration & evaluation). Cada UC: summary, spec table
   (actor, preconditions, trigger, postconditions), main flow, alternative
   flows, y un diagrama Mermaid `flowchart LR` con actores como `([])` y
   casos como `(["..."])`, con etiquetas `include` / `extend` en aristas.
 §4 Data Model: 13 entidades canónicas (Company, User, Candidate, JobPosting,
   Application, Resume, PipelineStage, Interview, Evaluation, MatchResult,
   Skill, Notification, AuditLog) + 3 tablas de unión (CandidateSkill,
   JobPostingSkill, InterviewParticipant). Tipos compatibles con Prisma /
   PostgreSQL. Incluir Mermaid `erDiagram` con TODAS las entidades, tabla
   de Enumerations, y diccionario de datos completo.
 §5 High-Level Design: aplicar los 5 pasos (principles → domain → layers →
   core decisions → engineering practices), diagrama Mermaid `flowchart LR`
   del sistema, y 5 mini-ADRs (Status / Context / Decision / Consequences).
 §6 C4 con deep dive en el Screening / Matching Engine: 4 niveles
   (Context, Container, Component, Code). Cada nivel como Mermaid
   `flowchart TB` + classDef (NO usar la sintaxis C4 nativa de Mermaid).
   En Level 3 listar los componentes (API Controller, Screening
   Orchestrator, Resume Parser, Embedding/Vectorizer, Matcher/Scorer,
   Ranking & Filtering, Explainability & Bias Check, LLM Gateway, Results
   Repository, Feedback Loop Ingester) con responsabilidades, dependencias,
   tecnología, y data flow numerado.

prompts.md debe documentar cada prompt usado con modelo, objetivo y archivo
de salida, en español; cerrar con esta misma plantilla DRASTIC como meta-prompt.

Criterios de éxito (binarios):
 - Todos los Mermaid renderizan en GitHub sin errores de sintaxis.
 - Nombres de entidades / servicios / actores idénticos entre §3, §4, §5, §6.
 - Cumple el checklist de rúbrica del módulo (descripción, Lean Canvas, 3 UC
   con diagrama, modelo con atributos tipados + ERD, high-level explicado +
   diagrama, C4 con deep dive, EN + resumen ES, prompts.md ES).

[A] Audience
Evaluador del Módulo 4 (AI4Devs) — perfil técnico senior, valora claridad,
densidad y coherencia. Lectores secundarios: equipo de ingeniería que
consumiría este diseño como base para implementación posterior.

[S] Structure
Markdown con encabezados jerárquicos numerados. Diagramas SIEMPRE dentro de
bloques ```mermaid```. Tablas con cabecera. Listas numeradas donde haya
secuencia. Sin emojis (salvo que el usuario los pida explícitamente).
Resumen Ejecutivo en español al inicio (3-4 párrafos). TOC con anclas a §1..§6.

[T] Tone
Técnico, denso, breve, decidido. Sin marketing. Si una decisión es
controvertida, dilo y explica el trade-off (formato ADR). Evita el "we will
see / it depends" — toma posición.

[I] Identity
Eres un product engineer + arquitecto senior con experiencia en ATS, SaaS
multi-tenant, Clean Architecture / DDD, e ingeniería de sistemas asistidos
por LLM. Has trabajado tanto con Greenhouse-class como con Ashby-class.

[C] Context
Stack del repo: Backend Express + Prisma + PostgreSQL (Clean Arch/DDD).
Frontend React + CRA + Bootstrap. Tests Jest + Cypress. La actividad es de
DISEÑO — no se entrega código, pero el diseño debe ser coherente con el stack.
Componente elegido para deep dive C4: Screening / Matching Engine.
Convenciones cerradas: Mermaid para todos los diagramas; C4 como flowchart TB
+ classDef; tipos Prisma/PG en el data model; entrega en raíz de
AI4Devs-design-1-2604/; modelo de datos re-derivado desde cero (no se hereda
docs/data-model.md).

[Restricciones]
- 100% de las decisiones de IA persistidas con modelVersion + features +
  rationale (explainability como contrato, ver ADR-5).
- Mermaid `flowchart` para C4 (NO `C4Context`, `C4Container`, etc.).
- Nombres canónicos sin variaciones entre secciones.
- Sin código de implementación.
- Sin emojis salvo petición explícita.
- Salida = solo `LTI-RMA.md` + `prompts.md` en la raíz. `work/` es scratch.

[Asistencia IA — transparencia]
Este meta-prompt y el documento que produce son explícitamente asistidos por
IA (Claude Opus 4.7 vía Claude Code + Claude chat para el plan maestro,
+ WebSearch para la investigación de mercado). La selección de decisiones
arquitectónicas y la curaduría editorial fueron humanas (RMA).
```

# LTI — Design Document

> **Module 4 · AI4Devs — Software Systems Analysis & Design**
> **Author:** RMA (Ricardo Monroy Acosta)
> **Branch:** `solved_design_1_RMA`
> **Date:** May 2026
> **Status:** Design v1 — for delivery

---

## Resumen Ejecutivo (Español)

**LTI** (*Leadership · Technology · Impact*) es un **ATS (Applicant Tracking System) nativo de IA** orientado a empresas en crecimiento de 50 a 2,000 empleados. Resuelve dos dolores que los ATS actuales no cubren bien al mismo tiempo: (1) los reclutadores pierden el 60% de su semana en *screening* manual de CVs, y (2) el *feedback* de los hiring managers se dispersa entre correo, Slack y hojas de cálculo, retrasando decisiones.

La propuesta de LTI tiene cinco ventajas competitivas:

1. **IA explicable por diseño.** Cada `MatchResult` lleva versión de modelo, contribución por feature y explicación en lenguaje natural — no es un *add-on* de dashboard sino el **contrato** del motor de cribado.
2. **Colaboración como flujo de primera clase.** Las transiciones de etapa y las evaluaciones son objetos persistidos con SLA y *audit trail*, no mensajes de chat.
3. **Despliegue rápido y opinado.** *Onboarding* guiado, plantillas de pipeline por defecto; productivo en menos de dos semanas, sin contrato de servicios profesionales.
4. **Cumplimiento listo de fábrica.** GDPR + EU AI Act: aislamiento multi-tenant, *right-to-delete*, `AuditLog` inmutable para toda decisión de IA.
5. **Resistente al ruido IA-vs-IA.** El *scoring* se apoya en grafo de habilidades + señales estructuradas + *work samples* y no solo en densidad de palabras clave.

El documento define:
- **§1 Overview** y **§2 Lean Canvas** — propuesta de valor, segmentos, modelo de negocio.
- **§3 Use Cases** — los tres casos de uso principales (publicar oferta y recibir solicitudes; cribado y *matching* asistido por IA; colaboración reclutador ↔ hiring manager y evaluación), cada uno con su diagrama.
- **§4 Data Model** — 13 entidades canónicas (más tres tablas de unión) con atributos tipados a **Prisma / PostgreSQL**, relaciones y diccionario de datos, alineado con el stack del repo (Express + Prisma + PostgreSQL · React + CRA + Bootstrap).
- **§5 High-Level Design** — arquitectura **modular monolith** con Clean Architecture / DDD; **pipeline asíncrono** (BullMQ + Redis) para el cribado de IA; vectores en **`pgvector`**; cinco *mini-ADR* documentando las decisiones de mayor impacto.
- **§6 C4** — los cuatro niveles del modelo C4 con foco profundo en el **componente Screening / Matching Engine** (Parser → Embedder → Matcher → Explainability/Bias → Ranking → Repository, con un **LLM Gateway** desacoplado).

Todos los diagramas usan **Mermaid** y se renderizan en GitHub. El nivel 3 del C4 se dibuja como `flowchart TB` con `classDef` (no C4 nativo) por fiabilidad de render. El alcance v1 es el cribado y la colaboración del proceso de selección; quedan fuera HRIS completo, LMS, ejecución de *background checks* y apps móviles nativas.

---

## Table of Contents

1. [Overview](#1--overview)
2. [Lean Canvas](#2--lean-canvas)
3. [Use Cases](#3--use-cases)
4. [Data Model](#4--data-model)
5. [High-Level Design](#5--high-level-design)
6. [C4 Model — Screening / Matching Engine](#6--c4-model--deep-dive-screening--matching-engine)

---

# 1 · Overview

## 1.1 What LTI is

**LTI** — *Leadership · Technology · Impact* — is an **AI-native Applicant Tracking System (ATS)** designed for growing companies (50–2,000 employees) that need to hire faster without sacrificing decision quality. LTI combines **explainable AI screening** with a **first-class recruiter ↔ hiring-manager collaboration loop**, deployable in days rather than months.

## 1.2 The problem LTI solves

Recruiters in mid-market companies spend an estimated 60% of their week on **manual resume screening** and **chasing hiring managers for feedback**. Existing platforms force a trade-off: enterprise tools (Greenhouse, Workday Recruiting) are powerful but slow to deploy and expensive to operate; lightweight tools (Recruitee, Workable) move fast but lack credible AI assistance and structured collaboration. LTI closes that gap.

## 1.3 Added value

| Pain today | What LTI delivers | Expected outcome |
|---|---|---|
| Recruiter screens 200 resumes manually per requisition | AI ranks top-K with natural-language explanation | −60% screening time |
| Hiring-manager feedback arrives days later, in email | Structured evaluation form, in-app notifications, audit trail | ≥ 85% feedback within 48 h |
| Black-box AI scores create bias-risk exposure | Every score persisted with model version + features + rationale | 100% auditable AI decisions |
| 3-month implementation projects | Opinionated defaults, guided setup wizard | Production-ready in < 2 weeks |
| Process leaks into Slack, email, shared drives | Single source of truth, pipeline view, role-aware notifications | One process, one place |

## 1.4 Competitive advantages

1. **Explainable AI by design.** Every `MatchResult` carries a human-readable explanation, the model version that produced it, and the feature contributions. This is the contract of the screening engine, not a dashboard add-on.
2. **Collaboration as a first-class workflow.** Recruiter ↔ Hiring Manager handoffs are explicit objects (`Evaluation`, `PipelineStage` transitions), not chat messages. Status, ownership, and SLAs are visible.
3. **Opinionated, fast deployment.** A guided setup imports your job board, infers your pipeline template, and provisions roles in under a day. No professional-services contract required.
4. **EU AI Act + GDPR posture out of the box.** Per-tenant data isolation, candidate right-to-delete, immutable `AuditLog` for AI decisions, configurable retention.
5. **AI-vs-AI hardened.** Scoring leans on **skills graph + structured signals + work-sample inputs** rather than keyword density, reducing reward for AI-optimized resumes.

## 1.5 Main functions (v1 scope)

- **Job lifecycle management** — create `JobPosting`, multi-channel distribution, track `Application`s.
- **AI-assisted screening & matching** — parse `Resume`, build a candidate profile, score against the `JobPosting`, persist `MatchResult` with explanation, run a bias check.
- **Pipeline & evaluations** — configurable `PipelineStage`s per requisition, structured `Evaluation`s per interview step.
- **Interview scheduling** — calendar integration, automated reminders.
- **Real-time collaboration** — in-app + email `Notification`s, threaded comments per `Application`, ownership badges.
- **Candidate portal** — self-serve status tracking, document upload, communication history.
- **Analytics dashboards** — time-to-hire, funnel conversion, source quality, recruiter load, fairness metrics.
- **Admin & compliance** — RBAC (Admin / Recruiter / Hiring Manager / Candidate), `AuditLog`, retention controls, SSO.

---

# 2 · Lean Canvas

## 2.1 The nine blocks

| # | Block | Content |
|---|---|---|
| 1 | **Problem** | Recruiters waste ~60% of their week on manual screening and chasing feedback. Hiring managers get scattered information across email/Slack. AI scoring without explanation creates bias and compliance risk. |
| 2 | **Customer Segments** | Primary: in-house Talent Acquisition teams at companies with 50–2,000 employees, especially tech, professional services, healthcare, retail HQ. Early adopters: Heads of Talent at series B–D startups (high hiring volume, low patience for enterprise tooling). |
| 3 | **Unique Value Proposition** | "Hire twice as fast with AI you can explain — and a collaboration loop your hiring managers will actually use." |
| 4 | **Solution** | AI-native ATS with: (a) explainable candidate ↔ job matching; (b) structured recruiter ↔ HM collaboration as first-class workflow; (c) opinionated, fast deployment; (d) compliance built in. |
| 5 | **Channels** | Direct outbound to Heads of Talent (LinkedIn, warm intros), content + SEO on "AI ATS / explainable AI hiring", marketplace listings (G2, Capterra), partnerships with HRIS vendors (BambooHR, HiBob), founder networks at series B–D startups. |
| 6 | **Revenue Streams** | SaaS subscription per active recruiter seat (tiered: Growth, Scale, Enterprise). Add-on: AI screening volume packs. Professional services capped (we want self-serve). |
| 7 | **Cost Structure** | Cloud infra (compute + Postgres + vector store), LLM/embedding API spend (largest variable cost), engineering & product, sales & marketing, compliance (SOC 2, ISO 27001, EU AI Act audits), customer success. |
| 8 | **Key Metrics** | North star: Qualified-hires-per-recruiter-month. Activation: time-to-first-shortlist. Engagement: feedback completion <48h. Retention: NRR ≥ 115%. Quality: bias-flag rate, candidate NPS ≥ +30. |
| 9 | **Unfair Advantage** | Explainability built into the data contract (not bolted on). Compliance posture (EU AI Act-ready) as a default — competitors retrofit it. Opinionated pipelines based on patterns from the founding team's recruiting experience. |

## 2.2 Lean Canvas — diagram

```mermaid
flowchart TB
    classDef block fill:#f7f7f7,stroke:#444,stroke-width:10px,color:#111

    subgraph Row1 [" "]
        direction LR
        P["1 · Problem<br/>• Manual screening (60% of week)<br/>• HM feedback scattered<br/>• Unexplained AI = bias risk"]:::block
        S["4 · Solution<br/>• Explainable AI screening<br/>• Structured collab loop<br/>• Fast deployment<br/>• Compliance built in"]:::block
        UVP["3 · UVP<br/>Hire 2× faster with AI you<br/>can explain — and a collab<br/>loop HMs will actually use"]:::block
        UA["9 · Unfair Advantage<br/>• Explainability in data contract<br/>• EU AI Act-ready by default<br/>• Opinionated pipelines"]:::block
        CS["2 · Customer Segments<br/>• TA teams, 50–2,000 employees<br/>• Tech, services, healthcare<br/>• Early: Heads of Talent at<br/>series B–D startups"]:::block
    end

    subgraph Row2 [" "]
        direction LR
        KM["8 · Key Metrics<br/>• Qualified hires / recruiter-month<br/>• Time-to-first-shortlist<br/>• Feedback <48h<br/>• NRR ≥ 115%"]:::block
        CH["5 · Channels<br/>• Direct outbound to Heads of Talent<br/>• Content / SEO on explainable AI<br/>• G2, Capterra<br/>• HRIS partnerships"]:::block
    end

    subgraph Row3 [" "]
        direction LR
        CST["7 · Cost Structure<br/>• Cloud infra + Postgres + vector store<br/>• LLM / embedding API spend<br/>• Eng + Product, S&M, Compliance"]:::block
        REV["6 · Revenue Streams<br/>• SaaS per recruiter seat (Growth/Scale/Enterprise)<br/>• AI screening volume packs<br/>• Capped professional services"]:::block
    end

    P -.-> S
    S -.-> UVP
    UVP -.-> UA
    UA -.-> CS
    KM -.-> CH
    CST -.-> REV
```

> Render note: GitHub-flavoured Mermaid does not have a native Lean Canvas block. This diagram preserves the 9-block layout in 3 visual rows (top: problem → solution → UVP → unfair → segments; middle: metrics + channels; bottom: cost + revenue). Each block keeps its canonical number for traceability.

---

# 3 · Use Cases

Three main use cases for LTI v1. Actor and entity names are kept identical to §4 (data model), §5 (high-level), and §6 (C4). Mermaid does not provide a native UML use-case diagram, so each case is drawn as `flowchart LR` with actor nodes `([Actor])` and use-case nodes `(["Use case"])`. `<<include>>` and `<<extend>>` relations are edge labels.

## Actors

| Actor | Role |
|---|---|
| **Recruiter** | Owns the requisition lifecycle: creates `JobPosting`s, runs AI screening, schedules `Interview`s, communicates with candidates. |
| **Hiring Manager** | Defines requirements, reviews AI shortlist, gives structured `Evaluation`s, decides on advancement and offers. |
| **Candidate** | Applies, uploads `Resume`, tracks `Application` status, communicates. |
| **Admin** | Manages `Company` settings, `User`s, integrations, RBAC, compliance and `AuditLog` access. |
| **AI System** | Non-human actor: parses resumes, generates embeddings, computes `MatchResult`s, runs bias / fairness checks, emits `Notification`s. |

## 3.1 UC-1 — Publish job & receive applications

### Summary
A **Recruiter** creates a `JobPosting` (drafted with input from a Hiring Manager), publishes it to one or more channels, and the system intakes `Application`s from `Candidate`s with attached `Resume`s.

### Specification
| Field | Value |
|---|---|
| **Primary actor** | Recruiter |
| **Secondary actors** | Hiring Manager, Candidate, AI System (background parsing) |
| **Preconditions** | Recruiter is authenticated; `Company` is active; a default `PipelineStage` template exists. |
| **Trigger** | Recruiter clicks "New job". |
| **Postconditions** | `JobPosting` is `PUBLISHED`; new `Application`s land in the first `PipelineStage`; `Resume`s are stored and parsed; `Notification`s sent to the Recruiter for each new application. |

### Main flow
1. Recruiter selects the requesting `Company` department and Hiring Manager.
2. Recruiter fills `JobPosting` details (title, description, location, employment type, salary range, required `Skill`s).
3. Recruiter picks a `PipelineStage` template (or customizes one).
4. Recruiter publishes; the system distributes to selected channels.
5. A Candidate sees the job, applies, uploads a `Resume`.
6. System creates the `Application` in the first `PipelineStage`.
7. System triggers UC-2 (AI screening) asynchronously.
8. Recruiter sees the application in the pipeline view with parsed candidate profile.

### Alternative flows
- **A1 — Draft & request review.** Recruiter saves as draft; Hiring Manager is notified to review before publishing.
- **A2 — Invalid resume format.** System rejects the upload, asks the Candidate to upload PDF or DOCX < 10 MB.
- **A3 — Duplicate candidate.** System detects an existing `Candidate` (by email) and links the new `Application` to that profile.
- **A4 — Closing the job.** Recruiter changes status to `CLOSED`; no new applications are accepted; existing `Application`s remain in the pipeline.

### Diagram
```mermaid
flowchart LR
    classDef actor fill:#e8f0fe,stroke:#1a73e8,stroke-width:2px,color:#111
    classDef uc fill:#f6f9ff,stroke:#5c6bc0,stroke-width:1px,color:#111
    classDef system fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#111

    R([Recruiter]):::actor
    HM([Hiring Manager]):::actor
    C([Candidate]):::actor
    AI([AI System]):::system

    UC1A(["Create JobPosting"]):::uc
    UC1B(["Define PipelineStages"]):::uc
    UC1C(["Publish to channels"]):::uc
    UC1D(["Submit Application + Resume"]):::uc
    UC1E(["Parse Resume"]):::uc
    UC1F(["Notify Recruiter"]):::uc

    R --> UC1A
    R --> UC1B
    R --> UC1C
    HM --> UC1A
    C --> UC1D

    UC1A -. "include" .-> UC1B
    UC1C -. "include" .-> UC1A
    UC1D -. "include" .-> UC1E
    UC1E --> AI
    UC1D -. "extend" .-> UC1F
    UC1F --> R
```

## 3.2 UC-2 — AI-assisted candidate screening & matching

### Summary
When an `Application` is submitted (or batch-imported), the **AI System** parses the `Resume`, generates embeddings, computes a `MatchResult` against the `JobPosting`, runs a bias check, and presents an explainable ranked shortlist to the **Recruiter** and **Hiring Manager**.

### Specification
| Field | Value |
|---|---|
| **Primary actor** | AI System |
| **Secondary actors** | Recruiter, Hiring Manager |
| **Preconditions** | `Application` exists; `Resume` is parsed; `JobPosting` has structured requirements (title, description, required `Skill`s). |
| **Trigger** | New `Application` created (event) OR Recruiter clicks "Re-score". |
| **Postconditions** | `MatchResult` is persisted with score, feature contributions, model version, and human-readable explanation. `Application.score` is updated. Bias-flag is set if applicable. An `AuditLog` entry is written. |

### Main flow
1. AI System pulls the parsed `Candidate` profile and the `JobPosting`.
2. Generates embeddings for both (skills, experience, requirements).
3. Computes similarity score (0–100) using the matcher model.
4. Generates a natural-language explanation referencing matched/missing `Skill`s and experience signals.
5. Runs a bias / fairness check on inputs and outputs; flags if any sensitive-attribute proxy is detected.
6. Persists `MatchResult` and updates `Application`.
7. Writes immutable `AuditLog` entry (model version, input hash, output, rationale).
8. Notifies the Recruiter when the daily / per-job batch is ready.
9. Recruiter reviews the ranked shortlist; can override the AI ranking with a documented reason.
10. Hiring Manager reviews the shortlist (top-K) with the explanation, then moves Applications to the next `PipelineStage` (UC-3).

### Alternative flows
- **A1 — Low confidence.** Score variance > threshold ⇒ AI flags as "needs human review" instead of returning a single rank.
- **A2 — Bias flag.** Bias check fails ⇒ score is hidden from the UI; an Admin-visible alert is raised; Recruiter sees the candidate without the AI score.
- **A3 — Missing data.** Resume parse failed ⇒ `MatchResult.status = INSUFFICIENT_DATA`; Recruiter prompted to ask the Candidate for a better-formatted CV.
- **A4 — Manual override.** Recruiter overrides ranking; `AuditLog` records the override with reason text.

### Diagram
```mermaid
flowchart LR
    classDef actor fill:#e8f0fe,stroke:#1a73e8,stroke-width:2px,color:#111
    classDef uc fill:#f6f9ff,stroke:#5c6bc0,stroke-width:1px,color:#111
    classDef system fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#111

    AI([AI System]):::system
    R([Recruiter]):::actor
    HM([Hiring Manager]):::actor

    UC2A(["Generate embeddings"]):::uc
    UC2B(["Compute match score"]):::uc
    UC2C(["Generate explanation"]):::uc
    UC2D(["Run bias check"]):::uc
    UC2E(["Persist MatchResult + AuditLog"]):::uc
    UC2F(["Review ranked shortlist"]):::uc
    UC2G(["Override ranking"]):::uc

    AI --> UC2A
    UC2A -. "include" .-> UC2B
    UC2B -. "include" .-> UC2C
    UC2B -. "include" .-> UC2D
    UC2C --> UC2E
    UC2D --> UC2E
    UC2E --> R
    UC2E --> HM
    R --> UC2F
    HM --> UC2F
    UC2F -. "extend" .-> UC2G
```

## 3.3 UC-3 — Recruiter ↔ Hiring Manager collaboration & evaluation

### Summary
The **Recruiter** and **Hiring Manager** collaborate on an `Application` through structured stages: scheduling `Interview`s, capturing `Evaluation`s, and moving the application across `PipelineStage`s until a decision (hire / reject / hold) is reached.

### Specification
| Field | Value |
|---|---|
| **Primary actors** | Recruiter, Hiring Manager |
| **Secondary actors** | Candidate, AI System (notifications), Admin (compliance) |
| **Preconditions** | `Application` is past initial screening; `PipelineStage`s are defined for the `JobPosting`. |
| **Trigger** | Recruiter or Hiring Manager moves the `Application` to a stage requiring an action (e.g. *Technical Interview*). |
| **Postconditions** | `Interview` is scheduled; `Evaluation`s are captured per interview step; `Application.currentStage` is updated; `Notification`s sent; `AuditLog` entry written for the decision. |

### Main flow
1. Recruiter promotes the `Application` to the next `PipelineStage` (e.g. *Phone Screen*).
2. System creates an `Interview` slot proposal; integrates with the Hiring Manager's calendar.
3. Hiring Manager confirms slot; Candidate receives invitation.
4. After the interview, Hiring Manager fills the structured `Evaluation` (scorecard with criteria + numeric scores + free text).
5. System updates the `Application` and `MatchResult` aggregate.
6. Recruiter reviews the `Evaluation`s; advances the `Application` to the next `PipelineStage` or rejects it with reason.
7. When the `Application` reaches the final stage, the Hiring Manager makes the hire decision; Recruiter triggers the offer flow (out of scope v1 beyond `OFFER_EXTENDED` status).
8. System writes an `AuditLog` entry for each decision.
9. Candidate is notified of every status change through the portal.

### Alternative flows
- **A1 — Hiring Manager unavailable.** Recruiter assigns a delegate; delegation logged in `AuditLog`.
- **A2 — Reject with reason.** Recruiter must select a reason code (`SKILLS_MISMATCH`, `CULTURE`, `COMP`, `WITHDREW`, ...). Free-text comment optional.
- **A3 — Re-open application.** Within 30 days of rejection, an Admin or Recruiter can re-open an `Application`; an `AuditLog` entry records the action.
- **A4 — Conflicting evaluations.** Two `Evaluation`s with diverging scores ⇒ system flags the `Application` for a tie-breaker step.

### Diagram
```mermaid
flowchart LR
    classDef actor fill:#e8f0fe,stroke:#1a73e8,stroke-width:2px,color:#111
    classDef uc fill:#f6f9ff,stroke:#5c6bc0,stroke-width:1px,color:#111
    classDef system fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#111

    R([Recruiter]):::actor
    HM([Hiring Manager]):::actor
    C([Candidate]):::actor
    AI([AI System]):::system

    UC3A(["Move Application across PipelineStage"]):::uc
    UC3B(["Schedule Interview"]):::uc
    UC3C(["Capture Evaluation"]):::uc
    UC3D(["Notify stakeholders"]):::uc
    UC3E(["Reject with reason"]):::uc
    UC3F(["Make hire decision"]):::uc

    R --> UC3A
    HM --> UC3A
    UC3A -. "include" .-> UC3B
    UC3B --> C
    HM --> UC3C
    UC3C -. "include" .-> UC3A
    UC3A -. "extend" .-> UC3E
    UC3A -. "extend" .-> UC3F
    HM --> UC3F
    UC3A -. "include" .-> UC3D
    UC3D --> AI
    AI --> R
    AI --> HM
    AI --> C
```

---

# 4 · Data Model

Domain re-derived from the three use cases (UC-1, UC-2, UC-3). Names match those used in §3, §5, and §6. Types are **Prisma / PostgreSQL** compatible: `String, Int, Boolean, DateTime, Decimal, Enum, Json, Bytes`. Three junction tables (`CandidateSkill`, `JobPostingSkill`, `InterviewParticipant`) implement the N:M relations.

## 4.1 Entities — purpose & relationships

- **Company** — multi-tenant root. 1:N → `User`, `JobPosting`.
- **User** — internal user (Admin / Recruiter / Hiring Manager). N:1 → `Company`. 1:N → `Evaluation`, `JobPosting` (creator/HM), `AuditLog`, `Notification`. N:M → `Interview` via `InterviewParticipant`.
- **Candidate** — external applicant. 1:N → `Resume`, `Application`, `Notification`. N:M → `Skill` via `CandidateSkill`.
- **JobPosting** — a requisition. N:1 → `Company`, `User`. 1:N → `PipelineStage`, `Application`. N:M → `Skill` via `JobPostingSkill`.
- **Application** — a `Candidate`'s attempt at a `JobPosting`. Unique by `(jobPostingId, candidateId)`. N:1 → `JobPosting`, `Candidate`, `Resume`, `PipelineStage`. 1:N → `Interview`, `Evaluation`, `MatchResult`.
- **Resume** — file + parsed profile. N:1 → `Candidate`. 0..1:N → `Application`.
- **PipelineStage** — ordered step per `JobPosting`. N:1 → `JobPosting`. 1:N → `Application`, `Interview`.
- **Interview** — scheduled event. N:1 → `Application`, `PipelineStage`. 1:N → `Evaluation`. N:M → `User` via `InterviewParticipant`.
- **Evaluation** — structured scorecard. N:1 → `Application`, `User` (evaluator). 0..1:1 → `Interview`.
- **MatchResult** — AI screening output (re-score history kept). N:1 → `Application`, `User` (optional override actor). Carries `modelVersion`, `featureContributionsJson`, `explanation`, `biasFlag` — the explainability contract.
- **Skill** — normalized catalog. N:M → `Candidate`, `JobPosting`.
- **Notification** — outbound (in-app or email). N:1 → `User`?, `Candidate`?. Exactly one recipient is set.
- **AuditLog** — append-only ledger. N:1 → `User`? (nullable for `AI_SYSTEM` / `SYSTEM`). Polymorphic via `(entityType, entityId)`.

## 4.2 Entity Relationship Diagram

```mermaid
erDiagram
    Company {
        Int id PK
        String name
        String slug UK
        String plan
        DateTime createdAt
        DateTime updatedAt
    }
    User {
        Int id PK
        Int companyId FK
        String email UK
        String firstName
        String lastName
        Enum role
        String passwordHash
        Boolean isActive
        DateTime lastLoginAt
        DateTime createdAt
    }
    Candidate {
        Int id PK
        String email UK
        String firstName
        String lastName
        String phone
        String locationCity
        String locationCountry
        String linkedinUrl
        Json profileEmbedding
        DateTime createdAt
        DateTime updatedAt
    }
    JobPosting {
        Int id PK
        Int companyId FK
        Int createdById FK
        Int hiringManagerId FK
        String title
        String description
        String location
        Enum employmentType
        Enum status
        Decimal salaryMin
        Decimal salaryMax
        String currency
        DateTime applicationDeadline
        DateTime publishedAt
        DateTime createdAt
        DateTime updatedAt
    }
    PipelineStage {
        Int id PK
        Int jobPostingId FK
        String name
        Int orderIndex
        Enum type
        Int slaHours
    }
    Application {
        Int id PK
        Int jobPostingId FK
        Int candidateId FK
        Int resumeId FK
        Int currentStageId FK
        Enum status
        DateTime appliedAt
        DateTime lastUpdatedAt
    }
    Resume {
        Int id PK
        Int candidateId FK
        String filePath
        String fileType
        Int fileSizeBytes
        Json parsedJson
        DateTime uploadedAt
    }
    Interview {
        Int id PK
        Int applicationId FK
        Int pipelineStageId FK
        DateTime scheduledAt
        Int durationMin
        Enum modality
        String location
        String meetingUrl
        Enum status
        DateTime createdAt
    }
    Evaluation {
        Int id PK
        Int applicationId FK
        Int interviewId FK
        Int evaluatorId FK
        Json criteriaScoresJson
        Decimal overallScore
        Enum recommendation
        String comments
        DateTime submittedAt
    }
    MatchResult {
        Int id PK
        Int applicationId FK
        String modelVersion
        Decimal score
        String explanation
        Json featureContributionsJson
        Boolean biasFlag
        String biasNotes
        Enum status
        DateTime computedAt
        Int overriddenById FK
    }
    Skill {
        Int id PK
        String name UK
        String normalizedName
        Enum category
    }
    Notification {
        Int id PK
        Int recipientUserId FK
        Int recipientCandidateId FK
        Enum type
        Json payloadJson
        Enum channel
        Enum status
        DateTime createdAt
        DateTime sentAt
        DateTime readAt
    }
    AuditLog {
        Int id PK
        Enum actorType
        Int actorUserId FK
        String action
        String entityType
        Int entityId
        Json beforeJson
        Json afterJson
        String modelVersion
        String reason
        DateTime createdAt
    }
    CandidateSkill {
        Int candidateId PK
        Int skillId PK
        Enum proficiency
        Decimal yearsExperience
    }
    JobPostingSkill {
        Int jobPostingId PK
        Int skillId PK
        Enum requirement
        Enum minProficiency
    }
    InterviewParticipant {
        Int interviewId PK
        Int userId PK
        Enum role
    }

    Company ||--o{ User : "employs"
    Company ||--o{ JobPosting : "publishes"
    User ||--o{ JobPosting : "creates"
    User ||--o{ Evaluation : "submits"
    User ||--o{ AuditLog : "performs"
    User ||--o{ Notification : "receives"
    User ||--o{ MatchResult : "overrides"

    Candidate ||--o{ Resume : "uploads"
    Candidate ||--o{ Application : "submits"
    Candidate ||--o{ Notification : "receives"
    Candidate ||--o{ CandidateSkill : "has"
    Skill ||--o{ CandidateSkill : "linked_in"
    Skill ||--o{ JobPostingSkill : "required_in"

    JobPosting ||--o{ PipelineStage : "defines"
    JobPosting ||--o{ Application : "receives"
    JobPosting ||--o{ JobPostingSkill : "requires"

    Application ||--o{ Interview : "schedules"
    Application ||--o{ Evaluation : "collects"
    Application ||--o{ MatchResult : "scored_by"
    Application }o--|| PipelineStage : "currently_at"
    Application }o--|| Resume : "submitted_with"

    Interview ||--o{ Evaluation : "produces"
    Interview ||--o{ InterviewParticipant : "has"
    User ||--o{ InterviewParticipant : "participates_in"
    PipelineStage ||--o{ Interview : "hosts"
```

## 4.3 Enumerations

| Enum | Values |
|---|---|
| `User.role` | `ADMIN`, `RECRUITER`, `HIRING_MANAGER` |
| `JobPosting.status` | `DRAFT`, `PUBLISHED`, `CLOSED` |
| `JobPosting.employmentType` | `FULL_TIME`, `PART_TIME`, `CONTRACT`, `INTERNSHIP` |
| `PipelineStage.type` | `SCREENING`, `PHONE_INTERVIEW`, `TECH_INTERVIEW`, `ONSITE`, `OFFER`, `CUSTOM` |
| `Application.status` | `NEW`, `IN_REVIEW`, `REJECTED`, `OFFER_EXTENDED`, `HIRED`, `WITHDRAWN` |
| `Interview.modality` | `IN_PERSON`, `VIDEO`, `PHONE` |
| `Interview.status` | `SCHEDULED`, `COMPLETED`, `NO_SHOW`, `CANCELLED` |
| `Evaluation.recommendation` | `STRONG_YES`, `YES`, `NO_HIRE`, `STRONG_NO` |
| `MatchResult.status` | `OK`, `INSUFFICIENT_DATA`, `BIAS_FLAGGED`, `OVERRIDDEN` |
| `Skill.category` | `TECHNICAL`, `SOFT`, `LANGUAGE`, `CERTIFICATION`, `OTHER` |
| `CandidateSkill.proficiency` / `JobPostingSkill.minProficiency` | `BEGINNER`, `INTERMEDIATE`, `ADVANCED`, `EXPERT` |
| `JobPostingSkill.requirement` | `REQUIRED`, `NICE_TO_HAVE` |
| `InterviewParticipant.role` | `INTERVIEWER`, `OBSERVER` |
| `Notification.type` | `NEW_APPLICATION`, `SHORTLIST_READY`, `INTERVIEW_SCHEDULED`, `EVALUATION_REQUESTED`, `STATUS_CHANGE`, `BIAS_ALERT` |
| `Notification.channel` | `IN_APP`, `EMAIL` |
| `Notification.status` | `PENDING`, `SENT`, `READ`, `FAILED` |
| `AuditLog.actorType` | `USER`, `AI_SYSTEM`, `SYSTEM` |

## 4.4 Data dictionary

| Entity | Attribute | Type | Description |
|---|---|---|---|
| Company | id | Int (PK, auto) | Primary key |
| Company | name | String(120) | Company legal name |
| Company | slug | String(80) UK | URL-safe tenant identifier |
| Company | plan | String(40) | Subscription plan (`GROWTH`, `SCALE`, `ENTERPRISE`) |
| Company | createdAt | DateTime | Creation timestamp |
| Company | updatedAt | DateTime | Last update timestamp |
| User | id | Int (PK, auto) | Primary key |
| User | companyId | Int (FK) | Owner tenant |
| User | email | String(255) UK | Login email, unique globally |
| User | firstName | String(80) | Given name |
| User | lastName | String(80) | Family name |
| User | role | Enum | `ADMIN` / `RECRUITER` / `HIRING_MANAGER` |
| User | passwordHash | String(255) | Argon2id hash (or SSO marker) |
| User | isActive | Boolean | Soft-disable flag |
| User | lastLoginAt | DateTime? | Most recent successful login |
| User | createdAt | DateTime | Creation timestamp |
| Candidate | id | Int (PK, auto) | Primary key |
| Candidate | email | String(255) UK | Unique candidate identity |
| Candidate | firstName | String(80) | Given name |
| Candidate | lastName | String(80) | Family name |
| Candidate | phone | String(30)? | Optional contact |
| Candidate | locationCity | String(120)? | City |
| Candidate | locationCountry | String(80)? | ISO country name |
| Candidate | linkedinUrl | String(255)? | LinkedIn profile URL |
| Candidate | profileEmbedding | Json? | Vector reference (id + dim) used by screening |
| Candidate | createdAt | DateTime | Created |
| Candidate | updatedAt | DateTime | Updated |
| JobPosting | id | Int (PK, auto) | Primary key |
| JobPosting | companyId | Int (FK) | Owning tenant |
| JobPosting | createdById | Int (FK→User) | Recruiter who created it |
| JobPosting | hiringManagerId | Int (FK→User)? | Owning hiring manager |
| JobPosting | title | String(160) | Job title |
| JobPosting | description | String | Long description (Markdown) |
| JobPosting | location | String(160) | Free-text location |
| JobPosting | employmentType | Enum | `FULL_TIME` / `PART_TIME` / `CONTRACT` / `INTERNSHIP` |
| JobPosting | status | Enum | `DRAFT` / `PUBLISHED` / `CLOSED` |
| JobPosting | salaryMin | Decimal(12,2)? | Lower bound, optional |
| JobPosting | salaryMax | Decimal(12,2)? | Upper bound, optional |
| JobPosting | currency | String(3) | ISO-4217 currency code |
| JobPosting | applicationDeadline | DateTime? | Optional cut-off date |
| JobPosting | publishedAt | DateTime? | When status became `PUBLISHED` |
| JobPosting | createdAt | DateTime | Created |
| JobPosting | updatedAt | DateTime | Updated |
| PipelineStage | id | Int (PK, auto) | Primary key |
| PipelineStage | jobPostingId | Int (FK) | Parent requisition |
| PipelineStage | name | String(80) | Display name |
| PipelineStage | orderIndex | Int | Position in the pipeline |
| PipelineStage | type | Enum | Stage category |
| PipelineStage | slaHours | Int? | Target time-in-stage in hours |
| Application | id | Int (PK, auto) | Primary key |
| Application | jobPostingId | Int (FK) | Targeted requisition |
| Application | candidateId | Int (FK) | Applicant |
| Application | resumeId | Int (FK→Resume)? | Resume submitted with the application |
| Application | currentStageId | Int (FK→PipelineStage) | Current pipeline location |
| Application | status | Enum | High-level outcome state |
| Application | appliedAt | DateTime | Submission timestamp |
| Application | lastUpdatedAt | DateTime | Last mutation |
| Resume | id | Int (PK, auto) | Primary key |
| Resume | candidateId | Int (FK) | Owner candidate |
| Resume | filePath | String(500) | Storage path (S3/blob) |
| Resume | fileType | String(50) | MIME type (`application/pdf` / `...docx`) |
| Resume | fileSizeBytes | Int | File size |
| Resume | parsedJson | Json | Structured profile extracted by parser |
| Resume | uploadedAt | DateTime | Upload timestamp |
| Interview | id | Int (PK, auto) | Primary key |
| Interview | applicationId | Int (FK) | Parent application |
| Interview | pipelineStageId | Int (FK) | Stage at which interview occurs |
| Interview | scheduledAt | DateTime | When |
| Interview | durationMin | Int | Duration in minutes |
| Interview | modality | Enum | `IN_PERSON` / `VIDEO` / `PHONE` |
| Interview | location | String(160)? | Address (in-person) |
| Interview | meetingUrl | String(500)? | Video link |
| Interview | status | Enum | Scheduling state |
| Interview | createdAt | DateTime | Created |
| Evaluation | id | Int (PK, auto) | Primary key |
| Evaluation | applicationId | Int (FK) | Application being evaluated |
| Evaluation | interviewId | Int (FK→Interview)? | Related interview, if any |
| Evaluation | evaluatorId | Int (FK→User) | Who evaluated |
| Evaluation | criteriaScoresJson | Json | Structured scorecard payload |
| Evaluation | overallScore | Decimal(5,2) | 0–100 aggregate |
| Evaluation | recommendation | Enum | `STRONG_YES` … `STRONG_NO` |
| Evaluation | comments | String? | Free text |
| Evaluation | submittedAt | DateTime | Submission timestamp |
| MatchResult | id | Int (PK, auto) | Primary key |
| MatchResult | applicationId | Int (FK) | Application scored |
| MatchResult | modelVersion | String(60) | Model identifier (e.g. `screening-v3.1`) |
| MatchResult | score | Decimal(5,2) | 0–100 fit score |
| MatchResult | explanation | String | Natural-language rationale |
| MatchResult | featureContributionsJson | Json | Per-feature contribution map |
| MatchResult | biasFlag | Boolean | True if bias check failed |
| MatchResult | biasNotes | String? | Reason text from bias check |
| MatchResult | status | Enum | `OK` / `INSUFFICIENT_DATA` / `BIAS_FLAGGED` / `OVERRIDDEN` |
| MatchResult | computedAt | DateTime | Scoring timestamp |
| MatchResult | overriddenById | Int (FK→User)? | User who overrode the AI ranking |
| Skill | id | Int (PK, auto) | Primary key |
| Skill | name | String(120) UK | Display name |
| Skill | normalizedName | String(120) | Lowercased, deduped form |
| Skill | category | Enum | Skill family |
| CandidateSkill | candidateId | Int (PK, FK) | Composite PK part 1 |
| CandidateSkill | skillId | Int (PK, FK) | Composite PK part 2 |
| CandidateSkill | proficiency | Enum | Self/assessed level |
| CandidateSkill | yearsExperience | Decimal(4,1)? | Optional declared experience |
| JobPostingSkill | jobPostingId | Int (PK, FK) | Composite PK part 1 |
| JobPostingSkill | skillId | Int (PK, FK) | Composite PK part 2 |
| JobPostingSkill | requirement | Enum | `REQUIRED` / `NICE_TO_HAVE` |
| JobPostingSkill | minProficiency | Enum | Minimum accepted level |
| InterviewParticipant | interviewId | Int (PK, FK) | Composite PK part 1 |
| InterviewParticipant | userId | Int (PK, FK) | Composite PK part 2 |
| InterviewParticipant | role | Enum | `INTERVIEWER` / `OBSERVER` |
| Notification | id | Int (PK, auto) | Primary key |
| Notification | recipientUserId | Int (FK→User)? | Recipient if internal |
| Notification | recipientCandidateId | Int (FK→Candidate)? | Recipient if candidate |
| Notification | type | Enum | Notification kind |
| Notification | payloadJson | Json | Templated payload (subject, body, links) |
| Notification | channel | Enum | `IN_APP` / `EMAIL` |
| Notification | status | Enum | `PENDING` / `SENT` / `READ` / `FAILED` |
| Notification | createdAt | DateTime | Created |
| Notification | sentAt | DateTime? | Sent timestamp |
| Notification | readAt | DateTime? | Read timestamp (in-app) |
| AuditLog | id | Int (PK, auto) | Primary key |
| AuditLog | actorType | Enum | `USER` / `AI_SYSTEM` / `SYSTEM` |
| AuditLog | actorUserId | Int (FK→User)? | Acting user, if `USER` |
| AuditLog | action | String(80) | Verb (e.g. `MATCH_COMPUTED`, `OVERRIDE_RANKING`) |
| AuditLog | entityType | String(60) | Target entity name |
| AuditLog | entityId | Int | Target entity primary key |
| AuditLog | beforeJson | Json? | Pre-state snapshot |
| AuditLog | afterJson | Json? | Post-state snapshot |
| AuditLog | modelVersion | String(60)? | For AI actions |
| AuditLog | reason | String? | Free-text justification |
| AuditLog | createdAt | DateTime | Immutable timestamp |

## 4.5 Notes on integrity & non-functional choices

- **Tenant isolation.** Every row except `Skill` and `AuditLog` carries (directly or transitively) a `companyId` lineage. Postgres row-level security policies (or application-level guard) enforce per-tenant scoping.
- **Uniqueness.** `(jobPostingId, candidateId)` is unique on `Application` to prevent duplicate applications. `User.email` and `Candidate.email` are globally unique within their entity.
- **Soft delete vs. immutability.** `User`, `JobPosting`, `Application` use `isActive` / `status` for soft-delete semantics. `AuditLog` is append-only — never updated, never deleted.
- **Vector storage.** `Candidate.profileEmbedding` and the parallel embedding for `JobPosting` are stored as `Json` references to a vector index (e.g. `pgvector` extension on the same Postgres) — kept here as `Json` to remain Prisma-portable.
- **Auditability.** Every AI scoring decision writes one `AuditLog` row (`action='MATCH_COMPUTED'`) plus one row per override (`action='OVERRIDE_RANKING'`). Required for EU AI Act / GDPR posture.

---

# 5 · High-Level Design

Architecture derived in five steps (principles → domain → layers → core → practices), aligned with the repo's Clean Architecture / DDD stack (Express + Prisma + PostgreSQL on the back, React + CRA + Bootstrap on the front).

## 5.1 Design principles (the five-step lens)

### Step 1 — Principles
- **Clean Architecture / DDD** — domain at the center, framework and infrastructure as adapters at the edges.
- **Modular monolith first** — one deployable, clear module boundaries (`identity`, `recruiting`, `screening`, `collaboration`, `notifications`, `audit`). Split into services later only if a module's scale demands it.
- **Explainability as a contract** — every AI output ships with model version + features + rationale. Non-explainable score = bug.
- **Event-driven where it matters** — the screening pipeline is async (job queue + workers), the rest is synchronous REST.
- **Tenant safety by default** — every domain object carries (directly or transitively) a `companyId`; one row-level guard in the data access layer.
- **Stateless application tier** — sessions and rate-limit state live in Redis; the API can scale horizontally.

### Step 2 — Domain (Bounded Contexts)

| Context | Aggregates (root in bold) | Notes |
|---|---|---|
| Identity & Access | **Company**, **User** | Auth, RBAC, SSO. |
| Recruiting | **JobPosting** (with `PipelineStage`, `JobPostingSkill`), **Candidate** (with `Resume`, `CandidateSkill`), **Application** | Core hiring lifecycle. |
| Screening (AI) | **MatchResult** | Owned by the Screening Service; reads `Application` / `JobPosting` / `Candidate`. |
| Collaboration | **Interview** (with `InterviewParticipant`), **Evaluation** | Scheduling, scorecards, decisions. |
| Notifications | **Notification** | Outbound channel adapter. |
| Audit & Compliance | **AuditLog** | Append-only ledger, queried by Admin. |

### Step 3 — Layers (per module)

Following Clean Architecture / DDD:

```
┌─────────────────────────────────────────────────────┐
│ Presentation       (Express routers, controllers,    │
│                     DTOs, validators)                │
├─────────────────────────────────────────────────────┤
│ Application        (use-case orchestrators, command/ │
│                     query handlers, event publishers)│
├─────────────────────────────────────────────────────┤
│ Domain             (entities, value objects, domain  │
│                     services, invariants, events)    │
├─────────────────────────────────────────────────────┤
│ Infrastructure     (Prisma repositories, external    │
│                     adapters: LLM, mail, storage)    │
└─────────────────────────────────────────────────────┘
```

Dependencies always point inward (Presentation → Application → Domain ← Infrastructure). The domain knows nothing about Express or Prisma.

### Step 4 — Core decisions (the load-bearing ones)

- **Single Postgres, schema-per-tenant? No.** One Postgres database, shared schema, `companyId` discriminator + RLS policy. Cheaper to operate; tenant isolation enforced at the data layer.
- **Vector storage = `pgvector` on the same Postgres.** Avoids a second data store in v1. Re-evaluate at >10M embeddings or sub-50 ms latency targets.
- **LLM/embeddings via a single gateway adapter.** Swappable provider (OpenAI / Anthropic / open-source via Ollama). The domain talks to `EmbeddingPort` and `LlmPort`, not to a vendor SDK.
- **Async screening = job queue (BullMQ on Redis).** New `Application` → publish event → worker computes `MatchResult`. The HTTP request never waits for the LLM.
- **Frontend = React (CRA) + Bootstrap, REST + WebSocket.** REST for CRUD, WebSocket (or SSE) for real-time pipeline updates and notification toasts.
- **Object storage for resumes = S3-compatible.** Only metadata + parsed JSON live in Postgres; the binary lives in object storage with signed URLs.

### Step 5 — Engineering practices

- **Tests:** Jest on the back (unit + integration with a test Postgres), Cypress on the front (E2E).
- **CI/CD:** lint → typecheck → test → build → deploy to staging on PR merge; manual promote to prod.
- **Observability:** structured logs (JSON), trace IDs propagated through the queue, metrics on screening latency, bias-flag rate, queue lag.
- **Secrets:** AWS Secrets Manager (or equivalent); never in env files committed to the repo.
- **Migrations:** Prisma Migrate; reviewed in PR; backward-compatible by default.
- **Feature flags:** simple DB-backed flag table; used to dark-ship new screening models.

## 5.2 High-level diagram

```mermaid
flowchart LR
    classDef user fill:#e8f0fe,stroke:#1a73e8,stroke-width:2px,color:#111
    classDef edge fill:#fff,stroke:#888,stroke-dasharray:3 3,color:#111
    classDef front fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#111
    classDef api fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#111
    classDef svc fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#111
    classDef data fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#111
    classDef ext fill:#fce4ec,stroke:#ad1457,stroke-width:2px,color:#111

    R([Recruiter]):::user
    HM([Hiring Manager]):::user
    C([Candidate]):::user
    A([Admin]):::user

    subgraph Browser["Browser / Device"]
        FE["Frontend SPA<br/>React + CRA + Bootstrap"]:::front
    end

    subgraph EdgeLayer["Edge"]
        GW["API Gateway<br/>(Nginx / CloudFront)"]:::edge
        WS["WebSocket / SSE channel"]:::edge
    end

    subgraph Application["Application tier — Modular Monolith (Express + TS)"]
        AUTH["Auth Service<br/>(Identity, RBAC, SSO)"]:::api
        REC["Recruiting Service<br/>(JobPostings, Applications,<br/>Pipeline, Candidates)"]:::api
        SCR["Screening Service<br/>(AI matching engine)"]:::svc
        COL["Collaboration Service<br/>(Interviews, Evaluations)"]:::api
        NTF["Notification Service<br/>(in-app + email)"]:::api
        AUD["Audit Service<br/>(append-only ledger)"]:::api
    end

    subgraph Workers["Background workers"]
        Q[["Job Queue<br/>(BullMQ on Redis)"]]:::data
        W1["Resume Parser worker"]:::svc
        W2["Match/Score worker"]:::svc
        W3["Bias-check worker"]:::svc
        W4["Email sender worker"]:::svc
    end

    subgraph Data["Data tier"]
        PG[("PostgreSQL 15<br/>+ pgvector")]:::data
        OBJ[("Object Storage<br/>S3-compatible")]:::data
        RDS[("Redis<br/>cache + sessions + queue")]:::data
    end

    subgraph External["External systems"]
        LLM[("LLM / Embeddings Provider<br/>(OpenAI / Anthropic / Ollama)")]:::ext
        MAIL[("Email Provider<br/>(SES / SendGrid)")]:::ext
        SSO[("SSO IdP<br/>(Google / Okta / Azure AD)")]:::ext
        CAL[("Calendar APIs<br/>(Google / Microsoft 365)")]:::ext
        JOB[("Job Boards<br/>(LinkedIn / Indeed / etc.)")]:::ext
    end

    R --> FE
    HM --> FE
    C --> FE
    A --> FE
    FE -->|HTTPS REST| GW
    FE <-->|WebSocket| WS
    GW --> AUTH
    GW --> REC
    GW --> SCR
    GW --> COL
    GW --> NTF
    GW --> AUD
    WS --> NTF

    AUTH --> PG
    REC --> PG
    SCR --> PG
    COL --> PG
    NTF --> PG
    AUD --> PG
    AUTH --> RDS
    REC --> RDS
    REC --> OBJ
    SCR --> OBJ
    REC --> Q
    SCR --> Q
    NTF --> Q

    Q --> W1
    Q --> W2
    Q --> W3
    Q --> W4
    W1 --> PG
    W1 --> OBJ
    W2 --> PG
    W2 --> LLM
    W3 --> PG
    W4 --> MAIL

    AUTH --> SSO
    COL --> CAL
    REC --> JOB
    NTF --> MAIL
    SCR -->|"audit event"| AUD
    W2 -->|"audit event"| AUD
```

### How to read it
- **Users** only ever touch the **Frontend SPA**.
- The **API Gateway** terminates TLS and routes by path to one of the application services.
- The **Application tier** is a **modular monolith** (Express + TS) with six logical services that share the same process and database but enforce module boundaries in code.
- **Asynchronous work** (resume parsing, AI scoring, bias checking, email delivery) goes through a **BullMQ queue on Redis** and is handled by dedicated workers. The HTTP request that submitted an `Application` returns in milliseconds; the score arrives later via WebSocket / `Notification`.
- **PostgreSQL with `pgvector`** is the single source of truth for both relational data and embeddings. Binary resume files live in **object storage**.
- **External systems** are reached through adapters, never directly from the domain layer.

## 5.3 Mini-ADRs — load-bearing decisions

### ADR-1 — Modular monolith over microservices in v1
**Status:** Accepted.
**Context:** Six logical services; team size is small; we need to ship quickly and iterate on domain boundaries.
**Decision:** Single deployable, modules separated in code (`/modules/<context>` with private internals exposed only via an Application-layer API).
**Consequences:** Lower operational cost; easier transactions; refactors don't cross network boundaries. Trade-off: noisy-neighbor risk inside the same process — mitigated by moving the screening workers out as a separate worker fleet from day one.

### ADR-2 — AI lives in its own bounded context (`Screening`), behind ports
**Status:** Accepted.
**Context:** LLM/embedding providers change fast (cost, quality, regulatory). We need vendor-portability and a clear test seam.
**Decision:** Define `EmbeddingPort` and `LlmPort` interfaces in the Screening domain layer. Vendor SDKs are infrastructure adapters. The Matcher / Scorer / Explainability / Bias-check components depend only on the ports.
**Consequences:** Vendor swap = adapter swap. Easier to unit-test with stubs. Mild overhead: one more layer of indirection.

### ADR-3 — Screening pipeline is asynchronous (queue + workers)
**Status:** Accepted.
**Context:** LLM calls take seconds, sometimes >10 s. Blocking the HTTP request is unacceptable.
**Decision:** Submit `Application` → emit `ApplicationCreated` event → BullMQ job → worker pulls, parses, embeds, scores, persists `MatchResult`, writes `AuditLog`, emits `MatchComputed` → Notification service pushes update to UI via WebSocket.
**Consequences:** Eventual consistency on the score (UI shows "Scoring…" then updates). Requires queue ops (DLQ, retries, idempotency by `applicationId + modelVersion`).

### ADR-4 — One Postgres, shared schema, tenant by `companyId` + RLS
**Status:** Accepted.
**Context:** Multi-tenant SaaS, mid-market scale (10k jobs × 1M candidates per tenant target).
**Decision:** Single database, single schema. Every tenant-scoped table carries `companyId`. Postgres Row-Level Security enforces isolation; application code sets `app.current_company_id` per request.
**Consequences:** Cheapest to operate at our scale. Cross-tenant analytics is straightforward. Migration to schema-per-tenant possible later if a customer demands data residency.

### ADR-5 — Explainability is part of the `MatchResult` contract
**Status:** Accepted.
**Context:** EU AI Act and customer trust. Black-box scores are a non-starter.
**Decision:** `MatchResult` cannot be persisted without `modelVersion`, `featureContributionsJson`, `explanation`. Repository-level invariant. AuditLog entry written in the same transaction.
**Consequences:** Slight write amplification. Forces all AI changes (new model, new feature) through the same contract — which is the point.

---

# 6 · C4 Model — Deep Dive: Screening / Matching Engine

The four C4 levels (Context → Container → Component → Code) are drawn with `flowchart TB` + `classDef` instead of the native Mermaid `C4` syntax. Reason: native C4 in Mermaid renders inconsistently on GitHub; `flowchart`-emulated C4 is stable. Levels 1–2 are kept brief to frame the deep dive. **Level 3 (Component) is the focus** and decomposes the `Screening Service` container into its internal components.

## Style legend (used in every diagram)

| Class | Meaning | Visual |
|---|---|---|
| `person` | Human actor | Blue fill, blue border |
| `extSystem` | External (third-party) system | Pink fill, pink border |
| `boundary` | LTI software system boundary | Dashed grey border |
| `container` | A deployable / runnable unit of LTI | Orange fill |
| `component` | A logical component inside a container | Purple fill |
| `db` | Data store | Green fill |

## 6.1 Level 1 — System Context

**Goal:** show LTI as a single box and its relationships with users and external systems.

```mermaid
flowchart TB
    classDef person fill:#e8f0fe,stroke:#1a73e8,stroke-width:2px,color:#111
    classDef extSystem fill:#fce4ec,stroke:#ad1457,stroke-width:2px,color:#111
    classDef boundary fill:#fafafa,stroke:#444,stroke-dasharray:6 4,color:#111

    R([Recruiter]):::person
    HM([Hiring Manager]):::person
    C([Candidate]):::person
    A([Admin]):::person

    subgraph LTI["LTI — AI-native ATS"]
        direction TB
        SYS["LTI Software System<br/>Job postings, AI screening,<br/>collaboration, evaluations,<br/>audit & compliance"]
    end
    class LTI boundary

    LLM[("LLM / Embeddings Provider<br/>OpenAI · Anthropic · Ollama")]:::extSystem
    MAIL[("Email Provider<br/>SES / SendGrid")]:::extSystem
    SSO[("SSO IdP<br/>Google / Okta / Azure AD")]:::extSystem
    CAL[("Calendar APIs<br/>Google / Microsoft 365")]:::extSystem
    JOB[("Job Boards<br/>LinkedIn / Indeed / etc.")]:::extSystem

    R -->|"creates jobs, reviews shortlists"| SYS
    HM -->|"reviews, evaluates, decides"| SYS
    C -->|"applies, tracks status"| SYS
    A -->|"configures, audits"| SYS

    SYS -->|"embeddings + LLM calls"| LLM
    SYS -->|"sends emails"| MAIL
    SYS -->|"authenticates users"| SSO
    SYS -->|"schedules interviews"| CAL
    SYS -->|"distributes job postings"| JOB
```

**Reading:** Four human actors interact with one LTI system; LTI integrates with five categories of external systems. Nothing else exists at this level — that's the C4 promise.

## 6.2 Level 2 — Containers

**Goal:** open the LTI box and show the runnable / deployable units.

```mermaid
flowchart TB
    classDef person fill:#e8f0fe,stroke:#1a73e8,stroke-width:2px,color:#111
    classDef container fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#111
    classDef screening fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#111
    classDef db fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#111
    classDef extSystem fill:#fce4ec,stroke:#ad1457,stroke-width:2px,color:#111
    classDef boundary fill:#fafafa,stroke:#444,stroke-dasharray:6 4,color:#111

    R([Recruiter / HM / Candidate / Admin]):::person

    subgraph LTI["LTI Software System"]
        direction TB
        FE["Frontend SPA<br/>[React + CRA + Bootstrap]<br/>Renders UI, opens WebSocket"]:::container
        GW["API Gateway<br/>[Nginx]<br/>TLS termination, path routing"]:::container

        subgraph MM["Modular Monolith (Express + TS)"]
            direction TB
            AUTH["Auth Service"]:::container
            REC["Recruiting Service"]:::container
            SCR["Screening Service<br/>★ Component-level deep dive below"]:::screening
            COL["Collaboration Service"]:::container
            NTF["Notification Service"]:::container
            AUD["Audit Service"]:::container
        end

        WRK["Worker Fleet<br/>[Node + BullMQ]<br/>Resume parsing, scoring,<br/>bias check, mail sending"]:::container

        PG[("PostgreSQL 15<br/>+ pgvector<br/>Relational data + embeddings")]:::db
        RDS[("Redis<br/>Sessions, cache, BullMQ queue")]:::db
        OBJ[("Object Storage<br/>S3-compatible<br/>Resume binaries")]:::db
    end
    class LTI boundary
    class MM boundary

    LLM[("LLM / Embeddings")]:::extSystem
    MAIL[("Email")]:::extSystem
    SSO[("SSO IdP")]:::extSystem
    CAL[("Calendar APIs")]:::extSystem
    JOB[("Job Boards")]:::extSystem

    R --> FE
    FE -->|"HTTPS"| GW
    FE <-.->|"WebSocket"| GW
    GW --> AUTH
    GW --> REC
    GW --> SCR
    GW --> COL
    GW --> NTF
    GW --> AUD

    AUTH --> PG
    REC --> PG
    SCR --> PG
    COL --> PG
    NTF --> PG
    AUD --> PG
    AUTH --> RDS
    REC --> RDS
    REC --> OBJ
    SCR --> OBJ
    REC -->|"enqueue"| RDS
    SCR -->|"enqueue"| RDS
    NTF -->|"enqueue"| RDS

    RDS -->|"dequeue"| WRK
    WRK --> PG
    WRK --> OBJ
    WRK --> LLM
    WRK --> MAIL

    AUTH --> SSO
    COL --> CAL
    REC --> JOB
    SCR -->|"audit event"| AUD
    WRK -->|"audit event"| AUD
```

**Reading:**
- **SPA** is the only thing users touch.
- The **Modular Monolith** holds six services (one process, six modules). The **Screening Service** is the deep-dive target.
- The **Worker Fleet** runs out-of-process consumers of the BullMQ queue.
- Data: **Postgres + `pgvector`** for relational and vector data; **Redis** for sessions / cache / queue; **Object Storage** for binary resume files.

## 6.3 Level 3 — Components — Screening / Matching Engine (deep dive)

**Goal:** open the `Screening Service` container and the `Worker Fleet` slice that runs screening jobs, and show the internal components and their collaborations.

### Component diagram

```mermaid
flowchart TB
    classDef container fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#111
    classDef component fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#111
    classDef port fill:#ede7f6,stroke:#4527a0,stroke-width:1px,stroke-dasharray:4 3,color:#111
    classDef db fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#111
    classDef extSystem fill:#fce4ec,stroke:#ad1457,stroke-width:2px,color:#111
    classDef boundary fill:#fafafa,stroke:#444,stroke-dasharray:6 4,color:#111

    REC["Recruiting Service<br/>[container]"]:::container
    AUD["Audit Service<br/>[container]"]:::container
    NTF["Notification Service<br/>[container]"]:::container
    Q["Job Queue (Redis / BullMQ)"]:::container

    subgraph ScreeningBoundary["Screening / Matching Engine — components"]
        direction TB

        API["API Controller<br/>[Express router]<br/>HTTP endpoints:<br/>POST /score · GET /matches/:appId<br/>POST /override"]:::component

        ORC["Screening Orchestrator<br/>[domain service]<br/>Sequences the screening pipeline,<br/>enforces explainability invariant"]:::component

        PARSE["Resume Parser<br/>[component]<br/>Extracts structured profile<br/>from PDF / DOCX"]:::component

        EMB["Embedding / Vectorizer<br/>[component]<br/>Generates vectors for<br/>Candidate profile and JobPosting"]:::component

        MATCH["Job–Candidate Matcher / Scorer<br/>[component]<br/>Computes 0–100 fit score<br/>+ feature contributions"]:::component

        RANK["Ranking & Filtering<br/>[component]<br/>Top-K shortlist per JobPosting,<br/>applies recruiter filters"]:::component

        EXPL["Explainability & Bias Check<br/>[component]<br/>Builds NL explanation,<br/>runs fairness tests, sets bias flag"]:::component

        LLMGW{{"LLM Gateway<br/>[infrastructure adapter]<br/>Implements LlmPort + EmbeddingPort,<br/>vendor-agnostic"}}:::port

        REPO["Results Repository<br/>[Prisma adapter]<br/>Persists MatchResult,<br/>updates Application.score"]:::component

        FB["Feedback Loop Ingester<br/>[component]<br/>Captures recruiter overrides<br/>and post-hire outcomes<br/>for offline retraining"]:::component
    end
    class ScreeningBoundary boundary

    PG[("PostgreSQL + pgvector")]:::db
    OBJ[("Object Storage<br/>(Resume files)")]:::db
    LLM[("LLM / Embeddings Provider")]:::extSystem

    REC -->|"enqueue ApplicationCreated /<br/>RescoreRequested"| Q
    Q -->|"job"| ORC
    REC -->|"GET / POST (sync)"| API
    API --> ORC

    ORC --> PARSE
    PARSE --> OBJ
    PARSE --> ORC

    ORC --> EMB
    EMB --> LLMGW
    LLMGW -->|"embeddings API"| LLM

    ORC --> MATCH
    MATCH --> LLMGW
    LLMGW -->|"chat / rerank API"| LLM
    MATCH --> EXPL

    EXPL --> LLMGW
    EXPL --> ORC

    ORC --> RANK
    RANK --> REPO
    RANK --> PG

    ORC --> REPO
    REPO --> PG

    ORC -->|"audit event<br/>(MATCH_COMPUTED)"| AUD
    REPO -->|"audit event<br/>(OVERRIDE_RANKING)"| AUD
    ORC -->|"emit MatchComputed"| NTF

    API --> FB
    FB --> PG
```

### Component responsibilities

| Component | Responsibility | Key dependencies | Tech |
|---|---|---|---|
| **API Controller** | Exposes HTTP endpoints (`POST /score`, `GET /matches/:appId`, `POST /override`). Authn/Authz, request validation, DTO mapping. | `Screening Orchestrator`, `Feedback Loop Ingester` | Express router + Zod validation |
| **Screening Orchestrator** | The pipeline conductor. Receives a job (event or HTTP), runs `Parser → Embedder → Matcher → Explainability/Bias → Ranking → Repository`. Owns the explainability invariant (no persist without `modelVersion + features + rationale`). | All components below | Plain TS domain service |
| **Resume Parser** | Reads a `Resume` binary from object storage, parses it into a structured profile (sections, skills, experience). | Object Storage, LLM Gateway (for hard cases) | Tesseract / `pdf-parse` / `mammoth`, fallback to LLM |
| **Embedding / Vectorizer** | Produces embedding vectors for the candidate profile and the `JobPosting` description + required `Skill`s. Caches by content hash. | LLM Gateway, Postgres (`pgvector`) | LLM Gateway (provider-agnostic) |
| **Job–Candidate Matcher / Scorer** | Computes the 0–100 fit score from embedding similarity + structured signals (skill overlap, seniority, location). Emits feature contributions. | Embedding, LLM Gateway | Custom scoring function + LLM rerank |
| **Ranking & Filtering** | Builds the top-K shortlist per `JobPosting`. Applies recruiter filters (location, seniority, must-have skills). | Repository | Pure function |
| **Explainability & Bias Check** | Generates the human-readable explanation from feature contributions. Runs bias / fairness tests (e.g., proxy-attribute detection, scoring parity checks). Sets `MatchResult.biasFlag`. | LLM Gateway, internal heuristics | LLM-assisted summarization + rule engine |
| **LLM Gateway** | Single adapter implementing `LlmPort` and `EmbeddingPort`. All vendor SDKs live here; the rest of the screening code never imports a vendor SDK. Handles retries, rate-limiting, timeouts, model-version pinning. | External LLM provider | Adapter pattern; pluggable provider |
| **Results Repository** | Persists `MatchResult` (with invariants), updates `Application.score`, writes the linked `AuditLog` entry in the same transaction. | Postgres | Prisma client |
| **Feedback Loop Ingester** | Captures signals to improve future models: recruiter overrides (`OVERRIDE_RANKING`), post-hire performance (when provided), explicit "thumbs up/down" on shortlists. Stores them for offline retraining (not v1 training in-place). | Postgres | Domain service |

### Data flow (a single screening pass)

1. **Trigger.** `Recruiting Service` enqueues `ApplicationCreated` (or a recruiter calls `POST /score`).
2. **Orchestration.** `Screening Orchestrator` picks up the job; loads the `Application`, `Candidate`, `Resume`, `JobPosting` (read-only).
3. **Parse.** `Resume Parser` pulls the binary from object storage and returns a structured profile.
4. **Embed.** `Embedding / Vectorizer` generates / fetches cached embeddings via the `LLM Gateway`.
5. **Score.** `Matcher` computes similarity + structured signals → numeric score + per-feature contributions.
6. **Explain & check.** `Explainability & Bias Check` generates an explanation and runs the fairness tests; flags if needed.
7. **Persist.** `Results Repository` writes `MatchResult` (with `modelVersion`, `featureContributionsJson`, `explanation`, `biasFlag`) and updates `Application.score`. Same transaction writes one `AuditLog` row (`action='MATCH_COMPUTED'`).
8. **Rank.** `Ranking & Filtering` recomputes the top-K for the parent `JobPosting`.
9. **Notify.** Orchestrator emits `MatchComputed` → `Notification Service` pushes it to the Recruiter via WebSocket.
10. **Feedback (later).** If the Recruiter overrides the AI ranking, `Feedback Loop Ingester` records the override and writes a second `AuditLog` row (`action='OVERRIDE_RANKING'`).

## 6.4 Level 4 — Code (brief)

A formal Level-4 class diagram is out of scope for this design document — Level 4 is best produced from the actual implementation. The shape it would take, however, is fully constrained by the contracts already established at Level 3:

- **Ports (domain layer)** — `LlmPort`, `EmbeddingPort`, `MatchResultRepositoryPort`, `ResumeStoragePort`. Pure interfaces, no framework dependency.
- **Domain entities** — `MatchResult` (aggregate root) with invariants: `modelVersion` and `featureContributions` and `explanation` are non-null; `status ∈ {OK, INSUFFICIENT_DATA, BIAS_FLAGGED, OVERRIDDEN}`.
- **Use-case handlers (application layer)** — `ScoreApplicationHandler`, `OverrideRankingHandler`, `IngestFeedbackHandler`. One handler per orchestration entry-point.
- **Adapters (infrastructure layer)** — `OpenAILlmAdapter`, `AnthropicLlmAdapter`, `OllamaLlmAdapter` (all implementing `LlmPort`); `PrismaMatchResultRepository`; `S3ResumeStorage`.
- **Tests** — handlers tested with stub adapters; repository tested via integration against a test Postgres; the orchestrator tested via a deterministic LLM stub that returns canned embeddings and explanations.

The Level-3 diagram and the explicit ports above mean a Level-4 diagram would simply mechanize what is already promised at Level 3 — there is no additional design decision hidden at the code level.

---

## Appendix — Sources consulted (market research, Phase 1)

- [10 Best ATS Ranked in 2026 — Pin](https://www.pin.com/blog/best-applicant-tracking-systems/)
- [Greenhouse vs Lever vs Ashby — index.dev](https://www.index.dev/blog/greenhouse-vs-lever-vs-ashby-ats-comparison)
- [Eightfold AI Review 2026 — IndustryLabs](https://www.industrylabs.ai/articles/eightfold-ai-review)
- [Workday vs Ashby — mokahr.io](https://www.mokahr.io/articles/en/compare/workday-vs-ashby)
- [SHRM State of AI in HR 2026](https://www.shrm.org/topics-tools/research/state-of-ai-hr-2026/full-report)
- [ATS Statistics 2026 — Tracker](https://www.tracker-rms.com/blog/applicant-tracking-system-statistics/)

---

*End of document. — RMA, May 2026.*

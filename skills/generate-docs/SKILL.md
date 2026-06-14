---
name: generate-docs
description: "Exhaustive file-by-file code analysis and per-feature documentation generation. Reads every business-logic file, builds feature/data-model/Kafka catalogs, detects stack and architecture, then writes all docs/ pages. Use from /generate-documentation-from-code."
risk: safe
---

# Generate Feature Docs

Exhaustive code analysis followed by structured `docs/` output in a single pass.

**100% file coverage is mandatory** — every catalogued file must be read before any doc is written.

---

## Phase 1 — Enumerate Business Logic Files

Recursively list every file under `src/` (or repo root if no `src/` exists). Build a flat inventory.

**Skip entire subtrees matching:**

| Category | Examples |
|----------|----------|
| Dependencies | `node_modules/`, `vendor/`, `.pnpm-store/`, `Pods/` |
| Build output | `dist/`, `build/`, `out/`, `target/`, `bin/`, `.next/`, `__pycache__/` |
| Virtual envs | `.venv/`, `venv/`, `.tox/` |
| Tooling cache | `coverage/`, `.nyc_output/`, `.cache/`, `tmp/` |
| VCS | `.git/` |

Unknown *application* folder names are not a skip reason — include them.

---

## Phase 2 — Read Every File

For each file in the inventory: read full content (chunk if > read limit). Extract with **mandatory `path#Lstart–Lend` anchors**:

- **Business purpose** — what problem this file solves
- **Business rules** — constraints, validations, invariants (anchored to enforcing lines)
- **Key operations** — public methods/handlers with signature and anchor
- **Dependencies** — other services, repos, external systems (with call-site line refs)
- **Integration points** — events, queues, HTTP calls, scheduled triggers

Unanchored facts → mark `TBD`. Unreadable files → note as `[UNREAD — reason]`.

If critical logic (stored procedures, batch jobs, ETL) is absent from the repo, request it, place under `/otherlogics/`, and re-analyze those files.

Report progress after each batch without pausing: `Phase: Analysis | Files: 24/48 | Domains found: UserManagement, OrderProcessing`

---

## Phase 3 — Build Catalogs (In-Memory, Not Written)

### 3a — Feature Catalog

Group files into named business domains (namespace/package first, folder second, primary entity last).

**Feature table:**
```
| Feature | Files (full paths) | Layer Coverage |
| UserManagement | src/core/UserService.go, src/domain/User.go | Application, Domain |
```

**Key Operations table:**
```
| Feature | Operation | Signature | Source Anchor | Description |
| UserMgmt | CreateUser | CreateUser(ctx, req) (User, error) | src/core/UserService.go#L34–L67 | Validates, hashes, persists |
```

### 3b — Application Purpose

```
What it does: [1–2 sentences]
Primary users: [who invokes/depends on this]
Core domains: [comma-separated list]
```

### 3c — Data Model Catalog

For each entity/model/DTO: name, owning feature, source file (`path#Lstart–Lend`), key fields (name/type/constraints: PK/FK/nullable/unique/indexed), relationships (cardinality + related entity), storage hint (relational, Cassandra, DynamoDB, in-memory, etc.).

If no persistent entities: note `Data Model Catalog: no persistent entities`.

### 3d — Messaging Catalog (skip if no messaging detected)

Scan for any event/queue/notification technology — Kafka, SQS, SNS, RabbitMQ, EventBridge, Azure Service Bus, Google Pub/Sub, NATS, etc.

Detection patterns to look for:
- **Kafka:** `@KafkaListener`, `KafkaTemplate`, `consumer.Poll`, `producer.Produce`, topic name constants
- **SQS/SNS:** `sqs.SendMessage`, `sns.Publish`, queue/topic ARN references, `@SqsListener`
- **RabbitMQ:** `@RabbitListener`, `rabbitTemplate.send`, exchange/queue/routing-key declarations
- **EventBridge / Azure SB / Pub/Sub:** SDK send/receive calls, subscription configs, event rule ARNs
- **Generic:** any config files (YAML, TOML, properties, env vars) declaring queue/topic/subscription names

For each channel: name/ARN/identifier, technology (Kafka/SQS/SNS/etc.), direction (PUBLISHES/SUBSCRIBES/BOTH), owning feature, triggering condition, message/event schema, consumer group or subscription ID (if applicable), source file(s).

```
| Channel | Technology | Direction | Owning Feature | Source File(s) |
| `topic.name` | Kafka | PUBLISHES | FeatureName | src/messaging/producer.go |
| `my-queue` | SQS | SUBSCRIBES | FeatureName | src/handlers/consumer.go |
```

### 3e — Technology Stack & Architecture

Locate manifest/config files:

| Stack | Key Files |
|-------|-----------|
| .NET/C# | `.sln`, `.csproj`, `Program.cs`, `Startup.cs` |
| Java/Spring | `pom.xml`, `build.gradle`, `application.yml` |
| Python | `requirements.txt`, `pyproject.toml`, `manage.py` |
| Node.js | `package.json`, `tsconfig.json`, `nest-cli.json` |
| Go | `go.mod`, `go.sum`, `main.go` |
| Ruby/Rails | `Gemfile`, `config/application.rb` |

Identify: language+runtime version, framework, ORM/data-access, build tools, frontend framework (if any), database type+version.

**Architecture pattern** — identify from indicators:

| Pattern | Indicators |
|---------|------------|
| Clean/Hexagonal | `Domain/`, `Application/`, `Infrastructure/`, `Ports/`, `Adapters/`; dependency inversion |
| DDD | Aggregates, value objects, domain events, `Domain/` layer |
| Layered/N-Tier | `Controllers/`, `Services/`, `Repositories/`, `Models/`; top-down deps |
| MVC/MVVM | Route→controller→view; view models or data-binding |
| Microservices | Multiple deployable services; inter-service messaging |
| Serverless | Lambda/Azure Function/Cloud Function handlers |
| Monolith | Single deployable; shared DB; all layers in one project |

Identify entrypoints (`main.go`, `Program.cs`, `main.ts`, `app.py`, `index.php`, etc.).

---

## Phase 4 — Bootstrap `docs/`

If `docs/` does not exist: create it plus minimal `docs/log.md`. Create `docs/features/` and `docs/flows/` (empty placeholder).

---

## Phase 5 — Write Feature Docs (`docs/features/<name>.md`)

Kebab-case filenames (`user-management.md`, `order-processing.md`). One file per feature.

**Page frontmatter:**
```yaml
---
title: <Feature Name>
category: feature
sources:
  - src/path/to/primary-file.go
created: YYYY-MM-DD
last_updated: YYYY-MM-DD
---
```

**Page sections (all mandatory — write `None identified.` if empty):**

````markdown
# <Feature Name>

## Purpose
[1–3 sentences: business problem, who uses it, why it exists]

## Files Analyzed
| File | Layer | Role |
|------|-------|------|
| [FileName.ext](../../path/to/FileName.ext) | Application/Domain/Infrastructure | Service/Repository/Entity/Controller |

## Business Rules
1. **[Rule name]:** [Description] (enforced in [`File.go#L42–L60`](../../src/File.go#L42-L60))

## Workflows
### <Workflow Name>
1. Step — `Class.method` — [path/file.ext#L45](../../path/file.ext#L45)

## Sequence Diagrams
> One diagram per non-trivial workflow.

```mermaid
sequenceDiagram
    accTitle: <Workflow Name>
    accDescr: <One-line description>
    actor Client
    participant ServiceA
    Client->>ServiceA: request()
    ServiceA-->>Client: response()
```

## Data Models
| Entity / DTO | Key Fields | Notes |
|---|---|---|
| `EntityName` | `id`, `status` | [Soft-delete, audit, etc.] |

## API Endpoints / Events
| Method | Path / Topic | Description |
|--------|-------------|-------------|
| `POST` | `/api/resource` | Create resource |
| Event | `resource.created` | Published on creation |

## Dependencies & Integrations
- **Internal:** [Other features/services]
- **External:** [Third-party APIs, queues, databases, caches]

## Security & Authorization
- [Auth mechanism, permission requirements, sensitive operation guards]

## Known Issues / Technical Debt
- [TODOs, missing validations, architectural concerns]

## Source file links
- [src/path/PrimaryService.go#L1–L200](../../src/path/PrimaryService.go#L1-L200)
````

**Source link rules:**
- Repo file paths in prose → always Markdown links relative to the writing file (e.g. `../../src/foo.go#L10`). Never bare monospace for linkable paths.
- For code inside a fence: add `**Source:** [file.go#L…](../../src/file.go#L…)` immediately above or below.
- **Source file links** at bottom: one bullet per distinct repo file cited anywhere in the doc.
- Unknown/inferred rules → mark `TBD`.

---

## Phase 6 — Write `docs/README.md`

Re-read all feature docs before writing.

```markdown
---
title: [Application Name]
category: overview
sources: [go.mod or pom.xml or package.json]
created: YYYY-MM-DD
last_updated: YYYY-MM-DD
---

# [Application Name]

[One paragraph: what it does and who uses it]

## Technology Stack
- **Backend:** [Language+Version / Framework+Version] — [manifest link]
- **Frontend:** [Framework+Version] *(if applicable)*
- **Database:** [Type+Version]
- **ORM / Data Access:** [Library]
- **Build:** [Tool]

## Application Purpose
[Restate from Phase 3b]

## Architecture Overview
[Identified pattern, primary layers, entrypoints, key boundaries — one short paragraph.
Link layer folders and entrypoints. Point cross-cutting detail to [cross-cuttings.md](cross-cuttings.md).]

## Feature Index
| Feature | Doc | Summary |
|---------|-----|---------|
| Feature Name | [name.md](features/name.md) | [One-line summary] |

## Core Business Domains
[Primary bounded contexts and how they relate]

## Key Workflows and User Journeys
[2–5 high-level cross-feature flows]

## Documentation
- [Feature Index](#feature-index)
- [Data Modeling](data-model.md)
- [Messaging](messaging.md) *(if applicable)*
- [Frontend Analysis](frontend/README.md)
- [Cross-Cutting Concerns](cross-cuttings.md)
```

Manifest/config files → Markdown links relative to `docs/README.md` (e.g. `../go.mod`).

---

## Phase 7 — Write `docs/data-model.md`

If no entities: single line `No persistent entities identified in this repository.`

Otherwise:

```markdown
---
title: Data Modeling
category: reference
sources: [entity source files]
created: YYYY-MM-DD
last_updated: YYYY-MM-DD
---

# Data Modeling

## Entity Relationship Overview

```mermaid
erDiagram
    accTitle: Entity Relationship Diagram
    accDescr: System-wide entity relationships
    EntityA {
        string id PK
        string fieldName
    }
    EntityB {
        string id PK
        string entityAId FK
    }
    EntityA ||--o{ EntityB : "has-many"
```

## Entity Reference

### `EntityName`
- **Owning feature:** [feature-name](features/feature-name.md)
- **Storage:** [table/collection + technology, e.g. `oauth_tokens` PostgreSQL]
- **Key fields:** `field` — `type` — [PK/FK/unique/nullable/indexed]
- **Relationships:** [plain-language description]
- **Source:** [src/path/Entity.go#Lxx–Lyy](../src/path/Entity.go#Lxx-Lyy)
```

ERD notation: `||--o{` one-to-many, `}o--||` many-to-one, `||--||` one-to-one, `}o--o{` many-to-many. Every entity in the catalog → both diagram and Entity Reference. Implied-only relationships → `TBD`.

---

## Phase 8 — Write `docs/messaging.md`

If no messaging detected: `No messaging or eventing usage identified in this repository.`

Otherwise:

```markdown
---
title: Messaging & Events
category: reference
sources: [producer/consumer/handler source files]
created: YYYY-MM-DD
last_updated: YYYY-MM-DD
---

# Messaging & Events

## Summary
| Channel | Technology | Direction | Owning Feature |
|---------|-----------|-----------|----------------|
| `topic.name` | Kafka | PUBLISHES | [FeatureName](features/name.md) |
| `my-queue` | SQS | SUBSCRIBES | [FeatureName](features/name.md) |

---

## Channel Details

### `topic.name` (Kafka)
- **Technology:** Kafka
- **Direction:** PUBLISHES
- **Owning feature:** [FeatureName](features/name.md)
- **Triggering condition:** [business condition — TBD if unclear]
- **Message schema:** `PayloadStruct` — [brief field summary]
- **Source:** [src/path/producer.go#L…](../src/path/producer.go#L…)

### `my-queue` (SQS)
- **Technology:** SQS
- **Direction:** SUBSCRIBES
- **Owning feature:** [FeatureName](features/name.md)
- **Subscription / consumer group:** [queue URL, subscription ARN, or group ID]
- **Handler:** [src/path/handler.go#L…](../src/path/handler.go#L…) — `HandleMessage()`
- **What it does:** [what happens when a message arrives]
- **Source:** [src/path/handler.go](../src/path/handler.go)
```

Every channel in the catalog → both Summary table and Channel Details. All source paths → Markdown links relative to `docs/messaging.md`.

---

## Phase 9 — Write `docs/frontend/README.md`

If no frontend: `No frontend identified in this repository.`

Otherwise document (links relative to `docs/frontend/README.md`):
- **Routing & Navigation:** router library, route defs, lazy loading, navigation guards
- **Auth & Role-Based UI:** auth flow, token storage/refresh, role-based rendering, session expiry
- **Forms & Validation:** form library, client+server validation rules, date/locale inputs
- **State & Data Fetching:** state management approach, fetching strategy (REST/GraphQL/tRPC), optimistic updates
- **Error & Loading UX:** loading patterns (skeletons/spinners), error boundaries, toast/notification conventions
- **Accessibility & i18n:** i18n library, ARIA conventions, keyboard navigation
- **UI Components:** component library, custom component patterns

---

## Phase 10 — Write `docs/cross-cuttings.md`

Document cross-cutting concerns (links relative to `docs/cross-cuttings.md`):
- **Error Handling & Validation:** HTTP/gRPC error semantics, global exception handlers, validation framework, Result/Either patterns
- **Auth & Authorization:** mechanism (JWT/OAuth2/session/mTLS), model (RBAC/ABAC), sensitive operation guards, token lifecycle
- **i18n / l10n:** library, supported locales, date/number formatting, locale detection
- **Auditing & Observability:** logging library+strategy, audit trail triggers/retention, metrics/tracing (OTel/Prometheus/Datadog), health checks
- **Data Integrity:** soft-delete strategy, unique constraints, lifecycle/state-machine rules, caching + N+1 avoidance
- **Performance & Caching:** caching layer (Redis/in-process/CDN), connection pooling, background jobs/schedulers

---

## GFM & Diagram Rules

- **Diagrams:** Mermaid only (no PlantUML, ASCII art, etc.).
- **Inline Mermaid:** first two lines inside the block must be `accTitle: …` and `accDescr: …`.
- **Large diagrams:** save as `docs/diagrams/<name>.mmd`; link from parent doc.
- **Heading levels:** never skip (h3 only under h2, etc.); blank line before/after headings, lists, fences.
- **Repo file paths in prose:** always Markdown inline links with paths relative to the file being written + optional `#L` / `#Lstart-end`. Never bare `` `path` `` for linkable paths. Code excerpts inside fences → add `**Source:** [file#L…](…)` above/below.
- **RAI footer:** every generated doc must end with:
  ```
  ---
  <small>Generated with an AI coding agent as directed by {USER_NAME_PLACEHOLDER}</small>
  ```

---

## Completion Criteria

- [ ] One `docs/features/<name>.md` per catalog feature; all mandatory sections present (write `None identified.` if empty)
- [ ] Every non-trivial workflow has a Mermaid `sequenceDiagram` with `accTitle`/`accDescr`
- [ ] Every feature doc ends with **Source file links** — one clickable link per distinct cited repo file
- [ ] `docs/README.md` written after re-reading all feature docs; includes Technology Stack, Architecture Overview, full Feature Index
- [ ] `docs/data-model.md` — `erDiagram` covering all entities, or "no entities" note
- [ ] `docs/messaging.md` — channel details, or "no messaging" note
- [ ] `docs/frontend/README.md` exists
- [ ] `docs/cross-cuttings.md` exists
- [ ] All inline repo file citations use relative Markdown links

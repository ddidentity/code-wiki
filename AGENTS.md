---
description: Apply when the user asks any question about how this service works, starts a question with "query: <prompt>", asks about a feature, asks to update/ingest documentation, asks to doc-resync or sync docs with code, runs /doc-resync, or asks to add a documentation page. Routes answers through docs/.
alwaysApply: false
---

# Documentation Knowledge Base

`docs/` is the **single source of truth** for service knowledge.

Follows [Andrej Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) pattern: a persistent, LLM-maintained markdown wiki between the agent and raw sources (here, the codebase). `AGENTS.md` is the schema; `docs/index.md` routes queries; `docs/log.md` records ingest, generate, and doc-resync history.

- **Routing catalog:** `docs/index.md` — read first; match prompt to Summary column
- **Change log:** `docs/log.md`
- **Overview:** `docs/README.md`

## Session Start (required)

1. Read `docs/index.md` (if missing, note ingest hasn't run yet)
2. Read last 5 entries of `docs/log.md`
3. Proceed with the requested operation

## Principles & Grounding

- All non-trivial claims must trace to a `sources[]` path. Otherwise: `> TODO-VERIFY: <what>`.
- Never speculate. Mark ambiguities `TODO-VERIFY`.
- Flag contradictions with `> CONTRADICTION:`, fix to match evidence, record in `docs/log.md`.
- File new knowledge into docs only with human approval after a query.
- Standard Markdown links only — no `[[wikilinks]]`.

## Directory Layout

```
docs/
├── README.md         ← service overview (category: overview)
├── index.md          ← AI routing catalog
├── log.md            ← append-only ops log
├── glossary.md       ← domain terms
├── data-model.md     ← entity relationships (category: reference)
├── cross-cuttings.md ← auth, logging, observability (category: reference)
├── messaging.md      ← event/queue channels — Kafka, SQS, SNS, etc. (category: reference; omit if none)
├── features/         ← one page per business feature (category: feature)
├── concepts/         ← optional shared mechanisms (category: concept)
├── flows/            ← optional end-to-end sequences (category: flow)
└── frontend/         ← frontend analysis if applicable (category: reference)
```

`AGENTS.md` — governance schema (this file; only copy outside `docs/` — install location depends on your AI IDE)

## Page Format

```yaml
---
title: <Human-readable title>
category: feature | concept | flow | reference | overview
sources:
  - src/path/to/file.go   # repo-relative, no leading ./
created: YYYY-MM-DD
last_updated: YYYY-MM-DD
---
```

Use `##` for top-level sections. Link docs and repo files with standard Markdown links.

## Index (`docs/index.md`)

Primary AI routing surface — three columns, one row per page:

```markdown
| Page | Category | Summary |
|------|----------|---------|
| [README.md](README.md) | overview | Service X: catalog, assessment, approval |
| [features/user-mgmt.md](features/user-mgmt.md) | feature | User create/update/delete; uniqueness rules |
```

Summary: one sentence, ~8–20 words, accurate to the page's scope. No multi-sentence summaries. Refresh during ingest when a page changes substantively. Split into secondary index files (`index-features.md`, etc.) only when >200 rows and user requests it.

## Operations

### Query

1. Pick page(s) from `docs/index.md` by Summary match.
2. Open linked pages; follow `sources[]` only if doc lacks detail or has `TODO-VERIFY`.
3. Synthesize from doc content. Offer a new page if useful — write only on explicit approval, then run ingest.

### Ingest

Updates **only** `docs/index.md`, `docs/glossary.md`, `docs/log.md`. Never rewrites feature/reference page bodies.

1. Scan `docs/` — read title + Purpose of each page.
2. Update index table: links, categories, summaries.
3. Update glossary for new/renamed terms.
4. Append to `log.md` (no `Commit:` line):
   ```
   ## [YYYY-MM-DD] ingest | <description>
   Index rows updated: N
   Glossary terms added/updated: N
   ```

Running the ingest command is approval — no extra confirmation needed.

### Doc-resync

**Trigger:** `/doc-resync`. Full procedure: [`@skills/doc-resync/SKILL.md`](skills/doc-resync/SKILL.md). For first-time docs or >50% of pages affected, use `/generate-documentation-from-code` instead. `lint` is deprecated — use doc-resync.

**Phase A — Scope:** scan `docs/log.md` bottom-to-top for the first `generate` or `doc-resync` entry with a `Commit:` line immediately below the heading → `base_commit`. Run `git rev-parse HEAD` → `head_commit`. If equal: skip to Phase D. Else: `git diff --name-only base_commit..head_commit` + `git log --oneline base_commit..head_commit`.

If no `Commit:` pointer: recommend `/generate-documentation-from-code`, or append a baseline entry:
```
## [YYYY-MM-DD] generate | Baseline sync pointer (retroactive)
Commit: <sha>
```

**Phase B — Route diff to pages:**

| Changed path pattern | Target doc |
|----------------------|------------|
| Matches any page's `sources[]` | That page |
| Schema DDL / migrations | `docs/data-model.md` |
| Kafka/SQS/SNS/MQ configs, topic/queue handlers | `docs/messaging.md` |
| Auth middleware, logging, shared infra | `docs/cross-cuttings.md` |
| New domain with no page | Add-page + ingest |

Escalate to `/generate-documentation-from-code` if >50% of indexed feature pages are affected.

**Phase C — Update content:** for each affected page: read diff hunks → update impacted sections only → bump `last_updated` → extend `sources[]` for new files. Follow grounding rules; use relative Markdown links for all repo file citations.

**Phase D — Catalog hygiene:** fix index gaps, summary drift, broken links, glossary gaps, unresolved `TODO-VERIFY`/`CONTRADICTION`. Run ingest if index or glossary changed.

**Phase E — Log:**
```
## [YYYY-MM-DD] doc-resync | <description>
Commit: <head_commit full sha>
Base: <base_commit full sha>
Changed files: N
Pages updated: <comma-separated paths, or "none (catalog only)">
```

### Add-page

Create the content page, then run **ingest**.

### Generate

After `/generate-documentation-from-code`: **wiki ingest is mandatory** (Step 2) so `docs/index.md`, `docs/glossary.md`, and `docs/log.md` exist and `docs/` is routable. Full generate records `Commit:`; ingest entries do not.

## Log Format

`docs/log.md` is append-only. Operations: `generate`, `doc-resync`, `ingest`, `add-page`, `query`, `explain`, `find`, `answer`, `trace`, `summarize`.

**Sync pointer rule:** `Commit:` on its own line immediately under the heading — `generate` and `doc-resync` entries only.

```
## [YYYY-MM-DD] generate | <description>
Commit: <full-40-char-sha>
Pages updated: all (initial)

## [YYYY-MM-DD] doc-resync | <description>
Commit: <full-40-char-sha>
Base: <previous-sha>
Changed files: N
Pages updated: features/x.md, messaging.md

## [YYYY-MM-DD] ingest | <description>
Index rows updated: N
Glossary terms added/updated: N
```

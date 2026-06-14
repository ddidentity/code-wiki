# Generate documentation from code

Run both steps in order. Do not skip Step 2.

## Step 1 — Analyze and write docs

Load and apply [`@skills/generate-docs/SKILL.md`](../skills/generate-docs/SKILL.md).

This performs exhaustive file-by-file analysis and writes all content pages under `docs/`:
`docs/README.md`, `docs/features/`, `docs/data-model.md`, `docs/messaging.md`, `docs/frontend/README.md`, `docs/cross-cuttings.md`.

**Do not build the wiki catalog in this step.**

## Step 2 — Ingest (wiki)

Follow [`.cursor/AGENTS.md`](../AGENTS.md) **Ingest**:

1. Read every page under `docs/` **except** `index.md`, `log.md`, and `glossary.md`.
2. Update or create **`docs/index.md`**, **`docs/glossary.md`**, and **`docs/log.md`** (summaries, terms, append-only log entry).

Ingest does **not** rewrite feature or reference page bodies. Running this command is ingest approval.

Append to `docs/log.md` (include sync pointer — ingest entries do **not** include `Commit:`):

```
## [YYYY-MM-DD] generate | Documentation from exhaustive code analysis
Commit: <full sha from git rev-parse HEAD>
Pages updated: all
```

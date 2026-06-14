# Cursor documentation tooling (simplified)

Portable toolkit that generates documentation from your codebase and keeps it in sync as code changes. It builds a structured wiki under `docs/`—features, data models, messaging, cross-cutting concerns—so the same knowledge base grounds AI during analysis, design, and new feature work, not just one-off doc generation.

This toolkit implements [Andrej Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) pattern for codebases. Karpathy's idea: instead of re-deriving answers from raw sources on every query (classic RAG), an LLM agent incrementally builds and maintains a persistent, interlinked markdown wiki—compiled once, kept current, and reused for every question. Here the **raw source** is your repo, the **wiki** is `docs/`, and the **schema** is `AGENTS.md` plus the skills and commands. **Generate** and **doc-resync** compile and update the wiki from code; **ingest** maintains the routing catalog; **query** answers from synthesized pages—so the wiki compounds as the codebase evolves.

## Commands

### First-time or full regeneration

```
/generate-documentation-from-code
```

| Step | What happens | Output |
|------|--------------|--------|
| **1 — Analyze & write** | Exhaustive code analysis; writes all content pages | `docs/README.md`, `docs/features/`, `docs/data-model.md`, `docs/messaging.md`, `docs/cross-cuttings.md`, `docs/frontend/README.md` |
| **2 — Ingest** | Updates routing catalog only | `docs/index.md`, `docs/glossary.md`, `docs/log.md` |

Full generate records `Commit:` in `docs/log.md` (sync pointer). Ingest entries do not.

### Incremental sync (after code commits)

```
/doc-resync
```

Diffs `base_commit..HEAD`, maps changes to pages via `sources[]`, updates affected pages, runs catalog hygiene, records a new `Commit:`.

| Command | Use when |
|---------|----------|
| `/generate-documentation-from-code` | First-time docs, major refactor, or >50% of pages affected |
| `/doc-resync` | Incremental sync after commits; docs already exist |

---

## Skills

| Skill | Purpose |
|-------|---------|
| [**generate-docs**](skills/generate-docs/SKILL.md) | Exhaustive file-by-file analysis + writes all `docs/` pages (features, README, data-model, messaging, frontend, cross-cuttings). |
| [**doc-resync**](skills/doc-resync/SKILL.md) | Incremental sync of `docs/` since last `Commit:` in `docs/log.md`. |

---

## Consumption

Copy or symlink into a consuming repo's `.cursor/`:

| ai-documentation-simplified path | Consuming repo path |
|-----------------------------------|---------------------|
| `commands/` | `.cursor/commands/` |
| `skills/` | `.cursor/skills/` |
| `AGENTS.md` | `.cursor/AGENTS.md` |

---

## Other references

| Path | Purpose |
|------|---------|
| [AGENTS.md](AGENTS.md) | Governance: wiki layout, page format, all operations (ingest/doc-resync/query/add-page), log format, Cursor rule trigger |
| [Karpathy — LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | Original idea file: persistent LLM-maintained wiki, ingest/query/lint operations, `index.md` + `log.md` |

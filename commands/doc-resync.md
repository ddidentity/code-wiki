# Doc resync

Sync `docs/` with code changes since the last synced commit in `docs/log.md`.

Use after merging feature work or on a schedule. For a full rewrite, use `/generate-documentation-from-code` instead.

## Step 1 — Resolve sync range

1. Read `docs/index.md` and the last 5 entries of `docs/log.md`.
2. Scan `docs/log.md` **bottom to top** for the first `generate` or `doc-resync` entry with a `Commit:` line — that SHA is `base_commit`.
3. If no `Commit:` pointer exists: run `/generate-documentation-from-code` (preferred), or append a baseline entry per `AGENTS.md` bootstrap rule, then continue.
4. `head_commit = git rev-parse HEAD`. If equal to `base_commit`, report docs are in sync and jump to Step 3.
5. Else: `git diff --name-only base_commit..head_commit` and `git log --oneline base_commit..head_commit`.

## Step 2 — Update affected doc pages

Follow [`@skills/doc-resync/SKILL.md`](../skills/doc-resync/SKILL.md) Phases B–C:

- Map changed files to pages via `sources[]` and the reference-page routing table.
- If >50% of feature pages are affected or a new domain appears, recommend `/generate-documentation-from-code` and stop.
- For each affected page: read diff hunks, update impacted sections, bump `last_updated`, extend `sources[]`.

## Step 3 — Ingest (if catalog changed)

If index summaries or glossary terms need refresh, run **Ingest** per `AGENTS.md` (no `Commit:` on ingest entries).

## Step 4 — Catalog hygiene

Run **Doc-resync** phase D per `AGENTS.md`: index gaps, broken links, glossary gaps, `TODO-VERIFY`/`CONTRADICTION` blocks.

## Step 5 — Log sync pointer

Append to `docs/log.md`:

```
## [YYYY-MM-DD] doc-resync | <short description>
Commit: <head_commit full sha>
Base: <base_commit full sha>
Changed files: N
Pages updated: <comma-separated doc paths, or "none (catalog only)">
```

Running this command is doc-resync approval. Do **not** add `Commit:` to ingest-only log entries.

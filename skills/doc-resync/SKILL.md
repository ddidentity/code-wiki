---
name: doc-resync
description: "Incrementally sync docs/ with code changes since the last synced commit in docs/log.md. Maps git diff to affected pages via sources[] frontmatter, updates content, runs catalog hygiene, and records Commit: in log."
risk: safe
---

# Doc Resync

Incrementally updates `docs/` to reflect code changes since the last synced commit in `docs/log.md`.

**Do not use for:** first-time documentation (run `/generate-documentation-from-code`) or when >50% of feature pages are affected (escalate to full generate).

---

## Phase A — Determine Scope

1. Read `docs/index.md` and the last 5 entries of `docs/log.md`.
2. Scan `docs/log.md` **bottom to top** — find the first `generate` or `doc-resync` entry with a `Commit:` line immediately below the heading. That SHA is `base_commit`.
3. If no `Commit:` pointer exists: recommend `/generate-documentation-from-code` (preferred), or append a baseline entry per `AGENTS.md` bootstrap rule and continue.
4. Run `git rev-parse HEAD` → `head_commit`.
5. If `base_commit == head_commit`: report "docs in sync"; skip to **Phase D**.
6. Else run:
   ```bash
   git diff --name-only base_commit..head_commit
   git log --oneline base_commit..head_commit
   ```

---

## Phase B — Map Diff to Doc Pages

For each changed file, match to doc pages via `sources[]` frontmatter first, then the routing table:

| Changed path pattern | Target doc(s) |
|---------------------|---------------|
| Exact or prefix match in any page's `sources[]` | That page |
| Cassandra migrations, schema DDL, `*.cql` | `docs/data-model.md` |
| Kafka/SQS/SNS/MQ configs, topic/queue handlers, `**/kafka/**`, `**/sqs/**`, `**/sns/**`, `messaging/**`, `events/**` | `docs/messaging.md` |
| Auth middleware, logging, observability, shared infra | `docs/cross-cuttings.md` |
| Main entry / stack config | `docs/README.md` |
| New domain with no matching page | Flag for **add-page** + ingest |

**Routing algorithm:** list all content pages under `docs/` (exclude `index.md`, `log.md`, `glossary.md`) → read each page's `sources[]` → match changed files → deduplicate.

**Escalation:** if `affected_pages` includes >50% of indexed feature pages, or a changed file introduces a new top-level domain with no page, **stop** and recommend `/generate-documentation-from-code`.

---

## Phase C — Update Content

For each page in `affected_pages`:

1. Run `git diff base_commit..head_commit -- <changed files routed to this page>` and read the hunks.
2. Read the current doc page in full.
3. Update only sections impacted by the diff: business rules, workflows, events, data model tables, dependencies/integrations.
4. Every non-trivial claim must trace to a path in `sources[]`. Use clickable Markdown links for repo file citations (relative paths + `#L` fragments).
5. Bump `last_updated` in frontmatter.
6. Add new changed files to `sources[]` if not already listed.

Do **not** rewrite unrelated sections or alter accurate existing content.

---

## Phase D — Catalog Hygiene

Run after content updates (or alone when docs are already in sync):

- **Index gaps:** page exists under `docs/` but missing from `docs/index.md`
- **Summary drift:** index summary no longer matches page Purpose/scope
- **Broken links:** Markdown links pointing to missing files
- **Glossary gaps:** domain terms used in docs without a `docs/glossary.md` entry
- **`TODO-VERIFY` / `CONTRADICTION`** unresolved blocks — fix or flag

If index or glossary changed, run **Ingest** per `AGENTS.md` (catalog only — ingest entries do **not** include `Commit:`).

---

## Phase E — Log Sync Pointer

Append to `docs/log.md`:

```
## [YYYY-MM-DD] doc-resync | <short description of what changed>
Commit: <head_commit full sha>
Base: <base_commit full sha>
Changed files: N
Pages updated: <comma-separated doc paths, or "none (catalog only)">
```

Only `generate` and `doc-resync` entries include `Commit:`. Ingest entries appended during this run do **not**.

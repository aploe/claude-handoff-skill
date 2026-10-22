---
name: handoff-list
description: List available handoff documents from the central index, filtered by project and status. Read-only — no side effects. Triggers on phrases like "list handoffs", "show open handoffs", "what handoffs do I have", "browse handoffs", "any pending handoffs".
argument-hint: "[--project=current|all|<name>] [--status=open|resumed|done|archived|all] [--limit=N]"
---

# Handoff List

Show available handoff docs filtered by project and status. Read-only — no writes.

## Args

```
/handoff:handoff-list [--project=current|all|<name>] [--status=open|resumed|done|archived|all] [--limit=N]
```

Defaults: `--project=current`, `--status=open`, `--limit=20`. Multiple statuses comma-separated: `--status=open,resumed`.

## Steps

### 1. Determine sources

Two sources, in priority order:

1. **Central INDEX** at `$HANDOFF_INDEX_PATH` or `~/.claude/handoffs/INDEX.md`. Parse the table. Rely on column ORDER (Date | Project | Slug | Status | Path), never on header text — an INDEX created by an older or localized variant may carry translated headers (e.g. Datum/Projekt/Pfad). If the file is missing or empty, fall through to source 2.
2. **Filesystem scan** (fallback): for `--project=current`, walk `<project-root>/.handoffs/*.md`. For `--project=all`, you need the INDEX — emit `"--project=all requires INDEX.md (the only cross-project source)."` and abort if it's missing.

Prefer the INDEX for speed and richer metadata. Use the FS scan only when the INDEX is unavailable.

### 2. Filter

- **By project:** match the `Project` column (INDEX) or the doc's containing project name (FS scan derives from the `.handoffs/` parent dir name).
- **By status:** filter on the `Status` column, comparing ONLY the first token of the cell (cells look like `done @ 2026-06-05 14:20 (verified on staging)` — annotations after the first token must never break parsing). `all` skips this filter.
- **By age (implicit):** sort newest first.

### 3. Output

Compact terminal-friendly table. Max ~100 chars per row; truncate slug if needed. Path in the rightmost column for easy copy-select.

```
Date              Project              Slug                          Status    Path
----------------------------------------------------------------------------------------
2026-05-23 15:30  my-app               auth-refactor                 open      /home/.../...
2026-05-22 21:00  docs-site            deploy-fix                    resumed   /home/.../...
2026-05-21 14:15  my-app               nav-redesign                  archived  /home/.../...

3 of 12 entries (filter: project=current, status=open, limit=20).
```

### 4. INDEX init (first run only)

If the INDEX file doesn't exist yet, create it with this header before listing:

```markdown
---
title: Handoff Index
description: Central catalog of all /handoff documents across projects
---

# Handoff Index

Central overview of handoff docs across all projects. Managed by the `handoff` plugin.

**Status values:** `open` → `resumed` → `done` → `archived` (stages may be skipped).
- `open` — newly written, not yet resumed.
- `resumed` — picked up by `/handoff:handoff-resume`.
- `done` — mission completed and verified (with a 1-line verification note in parentheses).
- `archived` — moved to the project's `archive/` subdir by `/handoff:handoff-archive`.

Status cell format: `<status> [@ YYYY-MM-DD HH:MM] [(annotation)]` — tools/filters match only the first token.

**Maintenance:**
- Written/updated exclusively by the skills.
- Manual editing is allowed, but keep the table structure intact (or `/handoff:handoff-list` will break).
- Column count must stay constant (5).

---

## Entries

| Date             | Project | Slug | Status | Path |
|------------------|---------|------|--------|------|
```

### 5. Tips line

Append a single helpful tip after the table:

- 0 results: `"Tip: try /handoff:handoff-list --status=all"`.
- Open handoffs older than 7 days: `"Tip: <N> open handoffs are older than 7 days. /handoff:handoff-archive to clean up."`.
- 5+ open in the current project: `"Tip: many open handoffs — close old ones with /handoff:handoff-resume <slug> then /handoff:handoff-archive --status=resumed."`.

## Edge cases

- **No INDEX, no `.handoffs/` dirs:** `"No handoffs found. Create one with /handoff:handoff-write."`
- **INDEX exists but malformed:** best-effort parse, warn `"INDEX partially unreadable — N entries skipped. Check manually: <path>."`
- **Path in INDEX no longer exists:** mark the row with `[missing]` in the status column; don't filter it out.

## Universal rules (apply to this skill)

- Paths absolute in output.
- Timestamps local time, `YYYY-MM-DD HH:MM` — obtain via `date '+%Y-%m-%d %H:%M'`, never estimate.
- Output language follows user's conversation language; column headers stay English (the INDEX file is English).

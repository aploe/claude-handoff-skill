# List Mode

**Goal:** Show available handoff docs, filtered by project and status. Quick read for the user, no side effects.

## Args

```
/handoff:handoff list [--project=current|all|<name>] [--status=open|resumed|archived|all] [--limit=N]
```

Defaults: `--project=current`, `--status=open`, `--limit=20`.

## Step-by-Step

### 1. Determine sources

Two sources, in priority order:

1. **Central INDEX** at `$HANDOFF_INDEX_PATH` or `~/.claude/handoffs/INDEX.md`. Parse the table. If the file is missing or empty, fall through to source 2.
2. **Filesystem scan** (fallback): for `--project=current`, walk `<project-root>/.handoffs/*.md`. For `--project=all`, you need a hint — emit `"--project=all requires INDEX.md (the only cross-project source)."` and abort if the INDEX is missing.

Prefer the INDEX for speed and richer metadata. Use FS scan only when needed.

### 2. Filter

- **By project:** match the `Project` column (INDEX) or the doc's containing project name (FS scan derives from the `.handoffs/` parent dir name).
- **By status:** filter on the `Status` column. `all` skips this filter.
- **By age (implicit):** sort newest first.

### 3. Output

Compact table, terminal-friendly. Max width 100 chars per row, truncate slug if needed.

```
Date              Project              Slug                          Status    Path
----------------------------------------------------------------------------------------
2026-05-23 15:30  my-app               auth-refactor                 open      /home/.../...
2026-05-22 21:00  docs-site            deploy-fix                    resumed   /home/.../...
2026-05-21 14:15  my-app               nav-redesign                  archived  /home/.../...

3 of 12 entries (filter: project=current, status=open, limit=20).
```

For each row, include the absolute path so the user can copy-paste it into `/handoff:handoff resume <path>` or into a different agent. Path is in the rightmost column to make terminal copy-select easier.

### 4. INDEX init template

If the INDEX file doesn't exist yet (first run), create it with:

```markdown
---
title: Handoff Index
description: Central catalog of all /handoff:handoff documents across projects
---

# Handoff Index

Central overview of handoff docs across all projects. Managed by the `handoff` plugin.

**Status values:**
- `open` — newly written, not yet resumed.
- `resumed` — picked up by `/handoff:handoff resume` (with a resume-timestamp).
- `archived` — moved to the project's `archive/` subdir by `/handoff:handoff archive`.

**Maintenance:**
- Written/updated exclusively by the skill.
- Manual editing is allowed, but keep the table structure intact (or `/handoff:handoff list` will break).
- Column count must stay constant (5).

---

## Entries

| Date             | Project | Slug | Status | Path |
|------------------|---------|------|--------|------|
```

### 5. Tips line

Append a single helpful tip after the table:

- If the filter showed 0 results: `"Tip: try /handoff:handoff list --status=all"`.
- If the filter showed open handoffs older than 7 days: `"Tip: <N> open handoffs are older than 7 days. /handoff:handoff archive if you want to clean up."`
- If 5+ open handoffs in the current project: `"Tip: many open handoffs — consider closing old ones with /handoff:handoff resume <slug> followed by /handoff:handoff archive --status=resumed."`

## Edge Cases

- **No INDEX, no .handoffs/ dirs:** output `"No handoffs found. The first one will be created via /handoff:handoff."`
- **INDEX exists but malformed** (someone edited it manually, headers off): best-effort parse, warn `"INDEX partially unreadable — N entries skipped. Check manually: <path>."`
- **Path in INDEX no longer exists** (doc was moved/deleted outside this skill): mark the row with `[missing]` in the status column, don't filter it out.

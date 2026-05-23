# Archive Mode

**Goal:** Move stale handoff docs into per-project `archive/` subdirs and update INDEX statuses. Reversible.

## Args

```
/handoff:handoff archive [--older-than=30d] [--status=resumed|open|all] [--project=current|all] [--dry-run]
```

Defaults: `--older-than=30d`, `--status=resumed`, `--project=current`, `--dry-run=false`.

The defaults match the most common housekeeping case: tidy up handoffs that have already been picked up and are over a month old. To archive open (un-resumed) handoffs, you must explicitly pass `--status=open`.

## Step-by-Step

### 1. Resolve candidates

Read the INDEX (preferred) or scan the FS. Apply all three filters: `--older-than` (against the `Date` column), `--status`, `--project`. Collect the matching rows.

`--older-than` formats: `Nd` (days), `Nw` (weeks), `Nm` (months, treated as 30d). Default: `30d`.

### 2. Plan moves

For each candidate doc at `<root>/.handoffs/<file>.md`:
- Target: `<root>/.handoffs/archive/<file>.md`. Create `archive/` if missing.
- INDEX status transition: current → `archived`.

### 3. Dry-run path

If `--dry-run` is passed, output the planned moves as a table:

```
Would archive (dry-run, no changes made):

  <root>/.handoffs/2026-04-12-1130-foo.md → archive/  (resumed, 42 days old)
  <root>/.handoffs/2026-04-15-1500-bar.md → archive/  (resumed, 39 days old)

2 candidates. Re-run without --dry-run to apply.
```

### 4. Execute moves (non-dry-run)

For each candidate:
1. `mv <source> <target>` via the Bash tool (real `mv`, not Write+Delete — preserves mtime).
2. Update the INDEX row: status → `archived`, append `archived @ YYYY-MM-DD HH:MM`.

If `mv` fails for one file, continue with the rest, collect errors, report all at the end.

### 5. Report

```
Archived: <N> handoff(s).
  ✅ 2026-04-12-1130-foo.md → archive/
  ✅ 2026-04-15-1500-bar.md → archive/
  ❌ 2026-04-20-0900-baz.md  (mv failed: <error>)

INDEX updated: <N> rows.

Undo: mv <root>/.handoffs/archive/<file>.md <root>/.handoffs/ and edit INDEX manually.
```

## Edge Cases

- **`--older-than=0d`**: allowed (archives even just-created docs). Useful for cleaning up an accidental write.
- **Cross-project archive (`--project=all`)**: never silent — list affected projects first, ask for confirmation (`y/n`). Always.
- **Source file missing** (already moved manually): skip with note, don't error.
- **Target file exists** in `archive/` (rare collision): append `-archive-N` suffix to the filename, log in the report.
- **No matches**: output `"No candidates for the current filters. Try --status=all or --older-than=0d."`

## Restoration

Not a separate mode (rare operation). Documented in the report output: the user runs `mv` manually and edits the INDEX. Building a `/handoff:handoff restore` mode would be over-engineering for the frequency.

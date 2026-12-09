# Resume Mode — Instructions

**Goal:** Pick up a handoff doc and orchestrate the bootstrap 5-step protocol so the user can verify state and approve continuation in one round-trip.

## Step-by-step

### 1. Resolve the doc path

Args: `/handoff:handoff-resume <path-or-slug-or-partial>`.

Resolution priority:
1. If the arg is an absolute path that exists → use directly.
2. If the arg looks like a slug (`[a-z0-9-]+`) → search `<current-project>/.handoffs/*<slug>*.md`, then `<current-project>/.handoffs/archive/*<slug>*.md`.
3. If still not found → grep the central INDEX file (`$HANDOFF_INDEX_PATH` or `~/.claude/handoffs/INDEX.md`) for slug matches; return absolute paths.
4. If multiple matches → list them and ask the user to pick (numbered).
5. If no matches → report `"No handoff found for '<arg>'. Available: /handoff:handoff-list"` and stop.

If the arg is omitted entirely, auto-pick the **most recent open** handoff in the current project. Confirm before proceeding: `"Most recent open handoff in this project: <slug> (from YYYY-MM-DD HH:MM). Resume? (y/n)"`.

### 2. Validate doc shape

Read the doc. Check:

- Starts with `<!-- HANDOFF-DOC v1 -->` marker. If missing or version > v1, warn: `"Unknown doc format (marker: '<found>'). Attempting to read anyway — content shown manually."` Don't abort.
- Has at least the minimum sections (1–4). If structurally broken, abort with `"Doc structure invalid: <missing sections>. Check manually: <path>."`

See `references/bootstrap.md` for the full set of validation rules.

### 3. Execute the bootstrap 5 steps

Run the protocol literally:

1. **Read the full doc** (already done in step 2).
2. **Verify the env snapshot** (Section 6):
   - If `Git Branch:` is set → run `git rev-parse --abbrev-ref HEAD`. Compare. On mismatch: collect, don't switch yet.
   - If `Working Directory:` is set → check `pwd`. On mismatch: collect.
   - If `Running Processes:` listed → for each, try to verify (`pgrep -f "..."`, `lsof -i :<port>`). Collect missing ones.
   - If `Skills / Tools to load:` listed → load each skill now (before step 3) and follow its conventions for the rest of the session; collect any that are missing.
   - If `Dirty Files:` count given → run `git status --short | wc -l`. Compare. Small differences are OK; flag only on large deltas.
3. **Read referenced artifacts** (Section 8):
   - For each path that exists locally → Read it.
   - For each URL → SKIP unless explicitly asked. Don't WebFetch random URLs as part of pickup.
   - For commit SHAs → run `git show --stat <sha>` if reachable.
4. **Present status to the user** (next step describes the format).
5. **Wait for user-go.** DO NOT begin executing the next step from Section 3 until the user explicitly confirms.

### 4. Status presentation format

Output in this shape (in the user's conversation language, ~8–15 lines):

```
Handoff loaded: <abs path>
Created: YYYY-MM-DD HH:MM · Status: <open|resumed|...>

📋 Mission: <Section 1, condensed>

✅ State: <Section 2 compressed to 1–3 lines>

➡️ Next step (Section 3): <verbatim>

⚠️ Risks (Section 7): <2–4 most important pitfalls, if any>

🔍 Env verification:
  - Branch: ok / mismatch (doc: <X>, current: <Y>)
  - Working Dir: ok / mismatch (...)
  - Processes: <ok-list> / missing: <list>
  - Skills: loaded <list> / missing: <list>
  - <other checks>

📚 Constraints (Section 4): <count> active, <N> of them from user quotes this session.

Should I begin with the next step? (yes/no/details)
```

- On `yes` → proceed with the next-step action. Re-read Section 4 constraints before each significant decision.
- On `no` → stop, ask what's needed.
- On `details` or unclear → present the full Section 4 quotes verbatim.

### 5. Mark index status

After the user confirms `yes` (not before — they might cancel), update the row in the INDEX:
- Set the status cell to `resumed @ YYYY-MM-DD HH:MM` (timestamp: run `date '+%Y-%m-%d %H:%M'` as its own command and paste the printed value literally into the edit (no inline command substitution); the same applies to `done @` below), preserving any existing annotation.

If the row is not in the INDEX (e.g., the doc was created manually or the INDEX was deleted), don't error — just note in user output: `"Note: no INDEX entry found for this handoff."`

### 6. Mark completion (end of session)

When the mission described in the handoff is finished within the resumed session (next step executed, verified, nothing left open), offer to close it out: `"Handoff mission complete — set INDEX status to 'done'? (y/n)"`. On yes, set the status cell to `done @ YYYY-MM-DD HH:MM (<1-line verification note, e.g. 'impl + tests green'>)`. Never mark `done` without the user's confirmation, and only on verified completion — not on hope. Cleaning up `done` docs is `/handoff:handoff-archive`'s job, not resume's.

## Discrepancy handling

If env verification surfaces mismatches, group them by severity:

- **Critical** (different branch, wrong CWD, missing required process): STOP, present diff, ask the user how to proceed (switch / cd / start process / abort).
- **Warning** (file count drift, unrelated dirty files): present, but allow continuation.
- **Info** (timestamps, minor env differences): present in details mode only.

Never silently auto-correct env mismatches. The user should always see them.

## Edge cases

- **Doc references files that no longer exist:** flag in env-verification step, but don't abort. The receiver might be operating in a fresh branch where they're meant to recreate.
- **Doc's "Original Agent" was not Claude Code:** still works — the bootstrap protocol is agent-agnostic. Just note: `"Original agent was <X>, I (Claude Code) am picking up."`
- **Doc was last resumed > 7 days ago:** flag as stale: `"⚠️ This handoff was last resumed N days ago. Content may be outdated. Verify current reality first."`
- **Two resume calls in the same session for different docs:** allowed but warn `"Already in resume mode for <other doc>. This session will be confused — sure that's intentional?"`

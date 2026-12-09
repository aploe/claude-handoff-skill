# Write Mode — Instructions

**Goal:** Produce a self-instructing handoff doc + index row, so any future agent (same Claude Code, fresh Codex/Cursor/Gemini, or you yourself days later) can pick the work up cleanly.

## Step-by-step

### 1. Resolve project root and target path

```
git rev-parse --show-toplevel
```

- If it succeeds → `<root>/.handoffs/` is the target dir.
- If it fails (non-git or run from a non-git path) → CWD is the target. Emit a single-line warning before writing, with the literal absolute CWD substituted in: `"No git repo detected — handoff will be written to <absolute-cwd>/.handoffs/. If this is not what you want, cd to the right directory and call /handoff:handoff-write again."`

Create `<target>/.handoffs/` if missing. If creating it inside a fresh git repo, also emit: `"Tip: if handoffs should not be tracked in git, add '.handoffs/' to .gitignore."` (emit once, never edit `.gitignore` automatically).

### 2. Determine depth (heuristic + override)

Parse args for `--depth=minimal|rich|exhaustive`. If present, use it. Otherwise compute:

```
turn_signal:     <20 turns → minimal,  20–80 → rich,  >80 or compaction-event → exhaustive
file_signal:     0–2 files → minimal,  3–10 → rich,   >10 → exhaustive
artifact_signal: external Plan/PRD/ADR/Issue refs detected → can downgrade exhaustive → rich
state_signal:    complex env (running ports, rebase in progress, multi-pod) → bumps to ≥rich
hint_signal:     args like "quick", "5 min", "short break" → forces minimal
```

```
depth = max(turn_signal, file_signal)
if artifact_signal and depth == exhaustive:  depth = rich
if state_signal:                              depth = max(depth, rich)
if hint_signal:                               depth = minimal
if user_override:                             depth = user_override   # last word
```

**File-count source:** prefer in-session tool-call tracking (count distinct file paths from this conversation's `Edit`/`Write`/`NotebookEdit` calls). Fall back to `git status --short | wc -l` only if tool-tracking yields zero AND git is available. Tool-tracking is more reliable because it ignores stale dirty files unrelated to the current mission.

### 3. Generate slug and filename

Per `references/template.md` → "Slug generation rules". Filename: `YYYY-MM-DD-HHMM-<slug>.md` in local time — get the timestamp by running `date '+%Y-%m-%d-%H%M'` as its own command and pasting the printed value literally; never estimate it.

### 4. Read memory (read-only, optional)

If the user has Claude Code memory files set up, harvest constraint-quotes relevant to the next step. **Skip silently** if these files don't exist — they are optional and user-specific.

Common locations (in order):

1. `~/.claude/CLAUDE.md` — durable user preferences and patterns.
2. `~/.claude/memory/long-term-memory.md` — if the user follows the multi-file memory convention.
3. `~/.claude/memory/project-memory.md` — if the current project is mentioned there.
4. `~/.claude/memory/recent-memory.md` — short-term context, filtered to entries that mention the current project or topic.
5. Project-local `CLAUDE.md` — project-specific guidance.

Filter rules:
- Only include quotes whose topic intersects the next step or the touched files.
- Max 5 memory quotes per doc (max 2 at depth=minimal).
- On conflict between in-session user statement and memory entry: in-session wins. Still cite the memory entry but mark it: `"Historical context, overridden in this session by: <session quote>."`
- Never write back. This skill is strictly read-only against memory.

### 5. Assemble the doc

Order, top to bottom:

1. **Bootstrap block** from `references/bootstrap.md` (literal, no edits).
2. **Heading** `# Handoff: <Mission Title>` derived from the mission line.
3. **Metadata line** with status=open, timestamp, project, agent+model, depth.
4. **Sections** per `references/template.md` selected by depth (see inclusion table there).

Section authoring rules:

- **Section 1 (Mission):** present tense, no implementation noise.
- **Section 2 (State):** every In-Progress bullet must say HOW FAR (e.g., "Auth refactor in `src/auth.ts:142` written, but tests not yet updated").
- **Section 3 (Next Step):** EXACTLY ONE action. If you cannot compress to one, you misunderstand the state — re-derive. The next step must include file path, line if relevant, command if relevant.
- **Section 4 (Constraints):** verbatim user quotes only. If you need to paraphrase, you are making it up.
- **Section 5 (Files):** prefer tool-use tracking. Show `git status` data only if it adds info (e.g., uncommitted vs committed marker).
- **Section 6 (Env):** absolute working directory. Skip lines that don't apply (no branch line if not git). List under `Skills / Tools to load` every project skill or toolbox this session used for the kind of work the next step does — a literal command in Section 3 tempts the receiver to skip the toolbox and its conventions.
- **Section 7 (Pitfalls):** only what was genuinely fought through this session. Don't pad.
- **Section 8 (References):** absolute paths or full URLs. No bare `#123` without context.
- **Section 9 (Open Questions):** only at exhaustive depth. If nothing genuinely open, write `"(nothing in this session)"` and keep the section.
- **Appendix (Gist):** only at exhaustive depth. 8–15 bullets, one per significant turn.

### 6. Redact secrets

Before write, scan the assembled doc for:
- API keys (long alnum strings near words "key", "token", "secret", "bearer", "Authorization")
- `.env`-style `KEY=value` lines
- Email addresses other than the user's own
- Phone numbers, full names other than user-mentioned colleagues
- Internal IP addresses (`10.*`, `192.168.*`, `172.16-31.*`)

Replace with `<REDACTED:<short-reason>>`. If you redact anything, mention it in user-facing output: `"Doc contained N redacted spots (reason: ...)."`

### 7. Write the doc

Write to `<target>/.handoffs/<filename>`. Use the Write tool, not `cat <<EOF`.

### 8. Update central INDEX

Resolve the index path:
- Use `$HANDOFF_INDEX_PATH` env var if set.
- Otherwise default to `~/.claude/handoffs/INDEX.md`.

Create the index file with the standard header if it doesn't exist yet (the init template lives in the `list` skill's SKILL.md — copy from there).

Append a single row:
```
| YYYY-MM-DD HH:MM | <project-name> | <slug> | open | [link](<absolute-path-to-doc>) |
```

`<project-name>` = basename of the resolved project root (the directory containing `.handoffs/`), e.g. `/home/user/projects/my-app` → `my-app`.

If the index write fails (path doesn't exist, no perms), don't silently swallow — emit a warning: `"⚠️ Doc written, but INDEX update failed: <error>. You'll need to add it manually."`

### 9. Report to user

5–8 lines max. Template:

```
Handoff written: <absolute-path>
Depth: <minimal|rich|exhaustive> (based on: <signals>)
Mission: <1 sentence>
Next step (Section 3): <1 sentence>
<Redaction note, only if relevant>
<Index sync status, only if interesting>

To pick up:
- Claude Code: /handoff:handoff-resume <path>
- Other agent: paste the path and say "read this and continue".
```

## Confirmation gates

Confirm with the user BEFORE writing only in these cases:
- Depth was bumped to `exhaustive` (potentially huge doc — user should know).
- `.handoffs/` doesn't exist yet in this repo (first-time setup deserves a heads-up).

In all other cases, write immediately and report. Friction-free for the common case.

## Edge cases

- **Empty session** (no real work done): refuse with `"No substantial work detected in this session — handoff would be empty. To write one anyway: /handoff:handoff-write --force <mission>."` Honor `--force`.
- **Compaction happened mid-session:** the conversation may not contain full early context. Note this in Section 1: `"⚠️ Note: this session experienced a compaction. Earlier steps are only available as a summary."`
- **User explicitly passes a secret in the last turn** (e.g., "the API key is sk-..."): redact in doc, but ALSO warn the user: `"Note: you shared a secret in this session. The doc is redacted, but check whether the secret should remain in your conversation history."`

---
name: resume
description: Resume work from a previously-written handoff document. Loads the doc, verifies env (git branch, processes, dirty files), reads referenced artifacts, then presents status and waits for user confirmation before any action. Triggers on phrases like "resume from handoff", "pick up where we left off", "load that handoff", "continue the handoff", or when the user pastes a path that looks like a handoff doc.
argument-hint: "<path-or-slug-or-partial>"
---

# Handoff Resume

Pick up a handoff doc and orchestrate the bootstrap 5-step protocol so the user can verify state and approve continuation in one round-trip.

This skill is Claude-Code-specific. Other agents (Codex, Cursor, Gemini, GPT) follow the bootstrap block embedded in the doc itself — no skill needed on the receiving end.

## Always do this first

Before any action, **read `references/instructions.md`**. It contains:
- Path/slug resolution priority
- Doc shape validation (version marker, minimum sections)
- The bootstrap 5-step execution flow
- Env verification logic (branch, processes, dirty files, paths)
- Status presentation format
- Discrepancy handling (critical / warning / info)
- INDEX update on confirmation
- Completion marking (`done`) at end of session

`references/bootstrap.md` is also available — used as a reference when validating an incoming doc's shape.

## Universal rules

1. **Never auto-correct env mismatches.** The user should always see them.
2. **Never begin executing the next step from the doc's Section 3 until the user explicitly confirms.** The bootstrap block exists to defeat the "let me get started for you" failure mode — honor it.
3. **Respect verbatim-quoted constraints in Section 4** before each significant decision. Re-read them; do not paraphrase.
4. **Redact secrets** that may surface during env verification (running-process env vars, etc.).
5. **Output language follows the user's conversation language.**
6. **Update INDEX status to `resumed` only AFTER the user confirms** — not on load. The user might cancel.

## Related sub-skills

- `/handoff:write` to create a new handoff.
- `/handoff:list` to find available handoffs if the arg is ambiguous.
- `/handoff:archive` to clean up stale ones after resume.

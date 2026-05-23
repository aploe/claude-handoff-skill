---
name: handoff
description: Write or resume an agent-agnostic handoff document so work can be picked up seamlessly across sessions or across different AI agents (Claude Code, Codex, Cursor, Gemini, GPT). Use `/handoff:handoff` to write (default), `/handoff:handoff resume <path>` to pick up, `/handoff:handoff list` to browse, `/handoff:handoff archive` to clean up. Triggers on phrases like "handoff this", "save state for next session", "I need to switch agents", "wrap this up for tomorrow", "let me hand this over", or when conversation context grows large and continuation in a new session is likely.
argument-hint: "[resume <path>|list|archive] [args] | <short mission summary for write mode>"
---

# Handoff — Agent-Agnostic Continuation Protocol

This skill writes self-instructing handoff documents that **any** LLM agent can pick up, even ones that don't know this skill exists. The doc itself carries the resume protocol in its bootstrap block.

## Sub-Mode Dispatcher

Parse the first token of arguments. Reserved tokens: `resume`, `list`, `archive`. Anything else (or no arg) is **write mode** with the args as mission hint.

| Invocation | Mode | Load reference |
|------------|------|----------------|
| `/handoff:handoff` or `/handoff:handoff <free text>` | **write** | `references/write.md` |
| `/handoff:handoff resume <path-or-slug>` | **resume** | `references/resume.md` |
| `/handoff:handoff list [--project=…] [--status=…]` | **list** | `references/list.md` |
| `/handoff:handoff archive [--older-than=…] [--dry-run]` | **archive** | `references/archive.md` |

**Always read the corresponding reference file BEFORE acting.** The reference file contains heuristics, formatting rules, and edge-case handling that this dispatcher intentionally omits.

When write or resume mode runs, also load `references/template.md` (canonical doc shape) and `references/bootstrap.md` (write injects it, resume verifies its presence).

## Universal Rules (apply to every mode)

1. **Paths use absolute form** in the central index and in user-facing output. Relative paths only inside the workspace `.handoffs/` directory.
2. **Timestamps are local time in `YYYY-MM-DD HH:MM` format**, no timezone suffix.
3. **Redact secrets aggressively** — API keys, tokens, passwords, bearer headers, `.env` values, PII. If detected in conversation history, replace with `<REDACTED:reason>` placeholder. Never write them into the doc, even if the user pasted them.
4. **Never duplicate content already in a Plan, PRD, ADR, Issue, commit message, or diff**. Reference by path/URL/SHA instead. Exception: critical user-quote constraints from Section 4 of the template — those are duplicated on purpose because the receiver needs them inline.
5. **No emojis in file content** unless the user has explicitly opted in. The template uses ✅/🔄/⏸️ status markers only — keep those, don't add more.
6. **Output language follows the user's conversation language** for the doc body and user-facing skill output. The bootstrap block stays English (it's the agent-to-agent protocol — keeping it monolingual maximizes pickup reliability across diverse LLMs).
7. **Two storage locations are touched:** workspace `<project-root>/.handoffs/` (the doc itself) and a central index file (default `~/.claude/handoffs/INDEX.md`, overridable via the `HANDOFF_INDEX_PATH` environment variable). Both must stay in sync; if one write fails, report the inconsistency to the user.

## Non-Negotiable Pre-Flight (write mode only)

Before writing the doc, the skill MUST:

1. Surface the chosen depth and the signals that led to it.
2. Surface the target file path.
3. Wait for user confirmation **only if** depth was overridden upward to `exhaustive` OR if the project has no `.handoffs/` directory yet (first-time creation in repo). Otherwise just write and report.

This avoids friction for the common case while gating the unusual cases.

## Versioning

Bootstrap block carries `<!-- HANDOFF-DOC v1 -->` marker. Future schema changes bump to v2; resume mode reads the version and dispatches accordingly. Current version: **v1**.

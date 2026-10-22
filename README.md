# Claude Code Handoff Plugin

> **Hand off your work between AI sessions and agents — without losing context.**

A Claude Code plugin that writes **self-instructing handoff documents** any LLM agent can pick up. Built for the messy reality of multi-agent workflows: jumping from Claude Code to Codex, from Cursor to Gemini, from today's session to next week's session — without re-explaining what you were doing, what you decided, and where you left off.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Plugin-D97757)](https://docs.claude.com/en/docs/claude-code)
[![Agent-Agnostic](https://img.shields.io/badge/Agent-Agnostic-success)](https://github.com/aploe/claude-handoff-skill)

---

## The Problem

You're deep in a coding session. The context window is filling up. You need to stop for the day, switch to Codex for a specific task, or hand the work to a teammate. A few hours later, a fresh agent stares at the codebase and has no idea:

- What you were trying to accomplish
- Which constraints you'd already agreed on
- What you'd already tried (and why it didn't work)
- Where exactly to put the cursor next

So you spend 20 minutes re-explaining. The fresh agent runs off in the wrong direction. You lose the thread.

## The Solution

`/handoff:handoff-write` produces a structured, self-instructing document the next agent reads first. The document carries its own pickup protocol — even agents that have never heard of this plugin understand exactly what to do.

```
You (Claude Code, session ending):
  /handoff:handoff-write

  → Handoff written: /repo/.handoffs/2026-05-23-1530-auth-refactor.md
  → Depth: rich (47 turns, 6 changed files, 1 running process)
  → Mission: Refactor auth middleware to use JWT
  → Next step (Section 3): Edit src/auth.ts:142 — replace validateToken...
  → To pick up: paste the path into any agent and say "read this and continue"

You (Codex CLI, next morning):
  > read /repo/.handoffs/2026-05-23-1530-auth-refactor.md and continue

  Codex: I've loaded the handoff. Mission: refactor auth to JWT.
         Verified env: branch matches, port-forward still running.
         Next step is editing src/auth.ts:142. One constraint from
         Section 4 — you said "no breaking changes for the v1 API".
         Should I begin?
```

That's the experience. **One document, any agent, no re-explanation.**

## Features

- 🔄 **Agent-agnostic** — the doc carries a literal "you are picking up work, here's how" protocol at the top. Works with Codex, Cursor, Gemini, GPT, ChatGPT, any LLM.
- 🎯 **Adaptive depth** — the skill measures conversation complexity (turns, file changes, env state) and picks `minimal` / `rich` / `exhaustive`. Override with `--depth=`.
- 🔐 **Secret redaction** — scans the doc for API keys, tokens, `.env` values, IPs before writing. Never leak credentials into a handoff.
- 📍 **One concrete next step** — every handoff names ONE action with file path and line number. No vague "continue the refactor".
- 💬 **Verbatim constraint quotes** — Section 4 preserves your exact words ("don't touch the legacy API"). The next agent can't paraphrase them into something else.
- 📊 **Project + central index** — handoffs live next to the code (`<repo>/.handoffs/`), with a central `INDEX.md` for cross-project browsing.
- 🔁 **Resume mode** — `/handoff:handoff-resume <path>` verifies env (branch, processes, dirty files) and presents status before any action.
- 📋 **List & archive** — browse open handoffs, archive old resumed ones, all reversible.
- 🌍 **Bootstrap stays English** — the agent-to-agent protocol is monolingual for maximum pickup reliability. Doc body follows your conversation language.

## Install

This plugin is distributed via the [**aploe-tools marketplace**](https://github.com/aploe/claude-plugins) — a small catalog repo that lists this and future plugins.

```shell
/plugin marketplace add aploe/claude-plugins
/plugin install handoff@aploe-tools
```

After install, four skills become available: `/handoff:handoff-write`, `/handoff:handoff-resume`, `/handoff:handoff-list`, `/handoff:handoff-archive`.

Claude Code invokes plugin skills with the plugin namespace (`/handoff:<skill>`). Some surfaces (VS Code slash menu, CLI inventory) list them by bare name, which is why every skill name carries the `handoff-` prefix — but the command you type is always the namespaced one.

### Verify

```shell
/handoff:handoff-list
```

You should see the central INDEX (empty on first run) and a tip about creating your first handoff.

## Skills

The plugin ships four skills, all prefixed `handoff-`. Each has its own description so Claude auto-invokes the right one from natural language (e.g., "save state for next session" → `handoff-write`; "load that handoff" → `handoff-resume`).

| Command | Purpose |
|---------|---------|
| `/handoff:handoff-write [mission text]` | **Write** a handoff document. Adaptive depth heuristics (`--depth=minimal|rich|exhaustive` to override). |
| `/handoff:handoff-resume <path-or-slug>` | **Resume** a handoff: load it, verify env, present status, wait for user-go. |
| `/handoff:handoff-list [--status=…] [--project=…]` | **List** available handoffs from the central index. |
| `/handoff:handoff-archive [--older-than=30d] [--dry-run]` | **Archive** stale handoffs into a per-project `archive/` subdir. |

## How It Works

### Architecture

```
your-repo/
  .handoffs/
    2026-05-23-1530-auth-refactor.md     ← the handoff doc
    archive/
      2026-04-...-old-stuff.md           ← archived handoffs

~/.claude/handoffs/INDEX.md              ← central index across all projects
                                           (override path with $HANDOFF_INDEX_PATH)
```

### What's in a handoff doc

Every doc begins with a **bootstrap block** — a literal prompt that tells the receiving LLM exactly what to do (read everything, verify env, confirm with user before acting). Then 4–9 sections:

1. **Mission** — what we're doing and why (1–3 sentences).
2. **Current State** — done / in-progress / blocked.
3. **Next Step** — ONE concrete action with file path and command.
4. **Decisions & Constraints** — verbatim user quotes the receiver must respect.
5. **Changed Files** — table with paths, lines, status.
6. **Env Snapshot** — branch, dirty files, running processes, test setup.
7. **Pitfalls & Learnings** — what almost went wrong this session.
8. **References** — pointers to plans, issues, ADRs, commits, related handoffs.
9. **Open Questions** *(exhaustive only)* — things the receiver should ask the user about.

Plus an optional **Conversation Gist appendix** for exhaustive depth.

### Adaptive depth

The skill picks depth from signals: conversation length, number of files touched (preferring in-session tool-use tracking over `git status`), whether external artifacts (Plans/PRDs/ADRs) are referenced, env complexity (running processes, rebase in progress), and user hints in args.

| Depth | Sections | When |
|-------|----------|------|
| `minimal` | 1–4 | Quick handoffs, short sessions, simple state. |
| `rich` | 1–8 | Most sessions. The default for non-trivial work. |
| `exhaustive` | 1–9 + Gist | Long sessions, complex state, post-compaction. |

Override: `/handoff:handoff-write --depth=exhaustive`.

## Why agent-agnostic matters

Most "session memory" tools assume the receiving agent knows their format. That breaks the moment you switch from Claude Code to Codex or Cursor. This plugin's handoff doc is **self-instructing**: the bootstrap block at the top is a literal prompt understandable by any LLM with reading comprehension. Codex doesn't need to install anything. The doc tells it what to do.

The trade-off: the doc is slightly larger (the bootstrap is ~25 lines). In exchange, the doc is portable across the entire LLM ecosystem.

## Configuration

| Env var | Purpose | Default |
|---------|---------|---------|
| `HANDOFF_INDEX_PATH` | Path to the central index file. | `~/.claude/handoffs/INDEX.md` |

Most users don't need to set anything.

## Comparison

| | This plugin | Stub-tier handoff skills | Conversation summary in chat |
|---|---|---|---|
| Works across agents | ✅ Yes (any LLM) | ⚠️ Often Claude-only | ❌ Locked to current chat |
| Self-instructing protocol | ✅ Bootstrap block | ❌ Free-form text | ❌ Free-form text |
| Adaptive depth | ✅ 3 levels + override | ❌ One size | ❌ Whatever Claude felt like |
| Verbatim constraints | ✅ Section 4, quoted | ⚠️ Paraphrased | ⚠️ Paraphrased |
| Env verification on pickup | ✅ Resume mode | ❌ Manual | ❌ Manual |
| Central index | ✅ Cross-project browse | ❌ Per-session only | ❌ Per-session only |
| Secret redaction | ✅ Pre-write scan | ⚠️ Varies | ❌ |
| Archive lifecycle | ✅ Reversible | ❌ | ❌ |

## FAQ

**Why the `handoff-` prefix in every skill name?**
Some Claude Code surfaces (e.g. the VS Code extension's slash menu) display plugin skills by their bare skill name, without the `<plugin-name>:` namespace. A skill named `list` then shows up as an anonymous `/list`. Carrying the prefix in the name itself (`handoff-list`) keeps the commands recognizable everywhere, regardless of how the surface renders namespaces. The four sub-skills live in one plugin because they share workspace + index state.

**Will the handoff file end up in my git repo?**
Only if you commit `.handoffs/`. The plugin doesn't auto-touch `.gitignore` — it just emits a one-line tip on first creation. Common practice: gitignore `.handoffs/` for personal docs, commit them for team handoffs.

**Does it integrate with my Claude Code memory?**
Yes, read-only. If you have `~/.claude/memory/long-term-memory.md` or `~/.claude/CLAUDE.md`, the skill harvests relevant quotes as constraints for Section 4. If you don't, it silently skips. No writes.

**What if the receiving agent ignores the bootstrap?**
The bootstrap is wording-tested to be hard to ignore (numbered MUST-steps, imperative verbs, explicit confirmation gate). If the receiver still skips, that's a model behavior issue — the structured sections are still readable as a status snapshot.

**Can I customize the template?**
The plugin's template lives in `references/template.md`. Fork and modify, but keep section numbers and headings stable — the bootstrap references them by name.

## Project Status

Active. Built for daily use across multiple projects and agents. Version 1.0, semver-tracked.

## Contributing

Issues and PRs welcome. Particularly interested in:
- Edge cases discovered when picking up handoffs in other agents (Codex, Cursor, Gemini behavior reports)
- New sub-modes that don't bloat the core
- Multilingual bootstrap variants (currently English-only by design)

## License

MIT — see [LICENSE](LICENSE).

## Related Reading

- [Claude Code Plugins documentation](https://code.claude.com/docs/en/plugins)
- [Claude Code Plugin Marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)
- [Agent Skills](https://code.claude.com/docs/en/skills)

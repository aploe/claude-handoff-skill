# Bootstrap Block (v1)

The **agent-agnostic resume protocol** that every handoff doc carries at the top. Inject the block below verbatim, before the `# Handoff: …` heading. Do not paraphrase — receiving agents may rely on this exact wording.

## Literal Block (inject verbatim)

```markdown
<!-- HANDOFF-DOC v1 — agent-agnostic resume protocol -->

> **You are reading a handoff document.** A previous agent has handed off its
> working state so you can continue seamlessly. This doc is not a memo — it is
> your input instruction.
>
> **MANDATORY steps BEFORE you do anything:**
>
> 1. **Read the entire doc** (including Section 4 "Decisions & Constraints"
>    and Section 7 "Pitfalls"). No action without full context.
> 2. **Verify the env snapshot** (Section 6): Are you in the right working
>    directory? Does the git branch match? Are the listed processes still
>    running? If not: STOP, report the discrepancy to the user.
> 3. **Read referenced artifacts** (Section 8) if critical context lives there.
> 4. **Confirm to the user in 3–5 lines**: mission understood, next step per
>    Section 3 is X, risks per Section 7 are Y. Ask explicitly:
>    "Should I begin with the next step?"
> 5. **Only act after user confirmation.** Respect verbatim-quoted constraints
>    in Section 4 — the previous agent did not add them for decoration.
>
> **If you are Claude Code with the `handoff` plugin:** Run
> `/handoff:handoff resume <path-to-this-doc>` — the skill orchestrates
> steps 1–4 automatically and marks the index status.
>
> **If you are a different agent** (Codex, Cursor, Gemini, GPT, …): You have
> no skills/slash-commands, but the 5 steps above are all you need. Treat them
> as your immediate TODO list.

---
```

## Why this exact wording

- **HTML comment with version marker** lets resume mode dispatch on schema. Agents that don't know the marker simply ignore it.
- **First line ("You are reading…")** forces the receiver to recognize the doc as an instruction, not passive reading material. Without this, agents have been observed to summarize the doc back to the user instead of acting on it.
- **Numbered MUST-steps with imperative verbs** map cleanly onto how LLMs build internal task lists.
- **Step 4 (confirm before action)** is the single most important line. It defeats the common "let me get started for you" failure mode where a fresh agent jumps to implementation and breaks something.
- **The two "If you are…" paragraphs at the end** are the agent-agnostic seam. The skill-aware path (`/handoff:handoff resume`) optimizes the experience for Claude Code without leaving other agents stranded.

## Do NOT modify per-doc

The bootstrap block is identical in every doc. Per-doc variation lives below the `---` separator (in the doc heading and sections). If you find yourself wanting to tweak the block for one specific handoff, you almost certainly want to add a Section 7 (Pitfalls) note instead.

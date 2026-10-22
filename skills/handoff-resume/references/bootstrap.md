# Bootstrap Block (v1) — reference copy

This is a reference copy of the bootstrap block. Resume mode uses it to **validate** that an incoming handoff doc has the expected protocol at the top. The write skill produces docs containing this literal block verbatim.

## Expected literal block

Every valid handoff doc begins with the HTML comment marker `<!-- HANDOFF-DOC v1 — agent-agnostic resume protocol -->` followed by a blockquote containing these MANDATORY numbered steps:

1. Read the entire doc (including Section 4 and Section 7).
2. Verify the env snapshot (Section 6).
3. Read referenced artifacts (Section 8).
4. Confirm to the user in 3–5 lines and ask "Should I begin with the next step?".
5. Only act after user confirmation; respect verbatim-quoted constraints in Section 4.

After the 5 steps, two paragraphs explain skill-aware vs. agnostic pickup:

- "If you are Claude Code with the `handoff` plugin": run `/handoff:handoff-resume <path-to-this-doc>`.
- "If you are a different agent": use the 5 steps as the immediate TODO list.

The block ends with `---` (the horizontal-rule separator), after which the doc heading begins.

## Validation rules used by resume

1. **Version marker present:** `<!-- HANDOFF-DOC v1` somewhere in the first 5 lines.
2. **Block uses blockquote (`>`)** for the numbered steps. If a doc has the steps as plain text, treat it as v0 / hand-written; warn but proceed.
3. **Version > 1:** warn `"Unknown doc format (marker: '<found>'). Attempting to read anyway."` Don't abort — the doc may still be useful.
4. **Block missing entirely:** the doc was likely written outside this plugin. Inform the user and offer to proceed with manual section parsing.

The full literal text is in the write skill's `references/bootstrap.md`. Resume does not need to inject the block; it only needs to recognize it.

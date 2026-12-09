# Doc Template (v1)

Canonical structure for the body of a handoff doc (everything **after** the bootstrap block).

Section headings stay in English regardless of user-conversation-language, because the bootstrap block references them by section number + English name. Body content within sections follows the user's conversation language.

## Sections and per-depth inclusion

| # | Section | minimal | rich | exhaustive |
|---|---------|---------|------|------------|
| 1 | Mission | ✅ | ✅ | ✅ |
| 2 | Current State | ✅ | ✅ | ✅ |
| 3 | Next Step | ✅ | ✅ | ✅ |
| 4 | Decisions & Constraints | ✅ | ✅ | ✅ |
| 5 | Changed Files | — | ✅ | ✅ |
| 6 | Env Snapshot | — | ✅ | ✅ |
| 7 | Pitfalls & Learnings | — | ✅ | ✅ |
| 8 | References | — | ✅ | ✅ |
| 9 | Open Questions (for user) | — | — | ✅ |
| A | Appendix: Conversation Gist | — | — | ✅ |

Always include all sections mandatory at the chosen depth, even if a section ends up empty. An empty section with a one-line "(nothing in this session)" note is better than a missing section — it tells the receiver the topic was considered, not forgotten.

## Skeleton

```markdown
# Handoff: <Mission Title>

> **Status:** open · **Created:** YYYY-MM-DD HH:MM · **Project:** <project-name>
> **Original Agent:** <agent-name + model-id> · **Depth:** <minimal|rich|exhaustive>

<!-- The status above is the state at creation time and is NOT kept up to date. Current status: INDEX.md (single source of truth). -->

## 1. Mission

<1–3 sentences: WHAT and WHY. No implementation details. Present tense — describe the running mission.>

## 2. Current State

- ✅ Done: <bullet points, what is complete>
- 🔄 In Progress: <started but not finished — per bullet: WHAT + HOW FAR>
- ⏸️ Blocked: <waiting — per bullet: WHAT + ON WHAT/WHOM>

## 3. Next Step

<ONE concrete action. Format: what to do, in which file (path:line), with which command. After reading this, the receiver should know exactly where to put their cursor.>

Example shape:
> Edit `src/handlers/auth.ts:142` — switch `validateToken` to use the new
> `JWTVerifier` class. Then run `npm test -- auth.test.ts` to confirm.

## 4. Decisions & Constraints

<Verbatim user quotes (in `>` blockquotes) for every decision the receiver MUST respect. Per block:>

**<Category/Topic>:**
> "<verbatim user quote>"
Reason: <short reason — why the user said this>
Constraint: <what this means for the receiver — what they MUST/MUST NOT do>

## 5. Changed Files

| File | Lines | Status | Note |
|------|-------|--------|------|
| <path/to/file.ext> | <14–28 or "new" or "deleted"> | <modified/created/deleted, committed/uncommitted> | <1 sentence: what changed + why, if not derivable from Section 3> |

<Source priority: 1) tool-use tracking from this session (Edit/Write calls), 2) `git status --short` if git is available. On discrepancy, show both with a "diff:" marker.>

## 6. Env Snapshot

- **Working Directory:** <absolute path>
- **Git Branch:** <branch-name>  (or omit if not git)
- **Dirty Files:** <count + 3 most important paths>  (or "Modified this session: N files" if not git)
- **Running Processes:** <e.g., "port-forward on :8080 (PID 12345)" — only genuinely relevant ones>
- **Test Setup:** <e.g., "local docker compose stack on :3000">
- **Skills / Tools to load:** <project skills, toolboxes or wrapper scripts the next step relies on, e.g. "project skill `site-ops` (WP-CLI wrapper, probe conventions)"; omit if none>
- **Notable Environment Vars:** <only if non-default and relevant to next step; REDACT secrets>

## 7. Pitfalls & Learnings

<What went wrong or almost went wrong in this session. Per entry: what was tried → why it didn't work → what worked instead. Format as markdown list or as small "If you do X, watch for Y" hints. Helps the receiver avoid traps that were already found.>

## 8. References

- **Plan/Spec:** <path to design doc, if any>
- **Issue/Ticket:** <#number or URL, if any>
- **ADR:** <path to ADR, if relevant>
- **Related Handoffs:** <paths to previous handoffs in this project, if any>
- **Commits:** <SHA(s) of relevant commits, if already committed>
- **External Docs:** <URLs to spec/doc/library pages the receiver should read>

## 9. Open Questions (for user, not agent)

<Only at depth=exhaustive. Things where the receiver should ask the user on uncertainty, instead of deciding alone. Format: question + why it's critical + current state of the discussion in the session.>

## Appendix: Conversation Gist

<Only at depth=exhaustive. 8–15 bullet points summarizing the most important turning points of the discussion. Goal: receiver understands HOW we got to the current state, not just WHAT the state is. Per bullet: 1 sentence + optional verbatim quote as anchor.>
```

Note: the HTML comment after the metadata lines IS part of the written doc — write it verbatim. It stops receivers from trusting a stale in-doc status (the INDEX is the single source of truth for current status).

## Slug generation rules

When the user provides `/handoff:handoff-write <free text>`, derive the slug from that text:
- Lowercase, kebab-case
- Strip stopwords (the/and/or/with/for/of/to and equivalent in user's language: der/die/das/und/oder/mit/für/le/la/les/et/de/du/à, etc.)
- Max 5 tokens, max 40 chars
- Strip non-`[a-z0-9-]` chars after kebab-conversion
- Examples: `"Fix for PDF export"` → `pdf-export-fix`; `"Skill rewrite handoff"` → `skill-rewrite-handoff`

When `/handoff:handoff-write` runs without args, derive the slug from the conversation's apparent mission. If ambiguous, prefix with `session-` and append the last 4 of unix timestamp: `session-9512`.

## Filename format

`YYYY-MM-DD-HHMM-<slug>.md`

Time in local time, no timezone. Resolution to the minute means collisions in normal use are impossible; if one happens (re-run within the same minute), append `-2`, `-3`, etc.

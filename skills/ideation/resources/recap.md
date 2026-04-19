# Ideation Recap

Summarizes the current state of the ideation space: focus, recent activity, open questions, and a suggested next action.

## Shared Dependencies

- `_index-maintenance.md` — path resolution contract

---

## Workflow

### Step 1 — Resolve paths

Read `.zettledeck/zettledeck-ideation/config.json`. Extract `atelierPath` and `chrysalisPath`.

If config does not exist, halt with:
> "Ideation module is not configured. Run `/zettledeck.init ideation` first."

### Step 2 — Determine scope

Two invocation forms:
- `/ideation recap` — use `activeFocus` from `session.json` (if set) as the scoped idea
- `/ideation recap {idea-name}` — use the provided name as scope; do NOT update `session.json`

Read `.zettledeck/zettledeck-ideation/session.json` for `activeFocus`. If the file doesn't exist, `activeFocus` is `null`.

For the explicit-name form, normalize to a slug but do not write back to `session.json`.

### Step 3 — Read the index

Read `{chrysalisPath}/index.md`. If it doesn't exist, surface:
> "No ideation index found. Run `/ideation setup` to initialize, then `/ideation jot` to start capturing."

Stop here.

Parse the table and compute:
- Count of rows with `Type: notion` and `Status: active` → `{active-notions}`
- Count of rows with `Type: idea` and `Status: active` → `{active-ideas}`
- Count of rows with `Status: shipped` or `Status: abandoned` → `{archived}`

### Step 4 — Load scoped idea context (if focus is set)

If a scope is set (either from `activeFocus` or explicit argument):

Verify `{chrysalisPath}/{slug}/` exists. If not, note "focused idea not found" and continue without idea context (don't halt).

If it exists, read:
- `{chrysalisPath}/{slug}/IDEA.md` — extract content after frontmatter
- `{chrysalisPath}/{slug}/open-questions.md` — extract bullet list items (lines starting with `-` or `*`)

### Step 5 — Read recent project-level activity

Look for `{chrysalisPath}/sessions/YYYY-MM-DD.md` (today, then yesterday). Read the most recent file found.

Extract the last 3 section headings (`## ...`) as recent activity events. If no session files exist, skip this section.

### Step 6 — Derive suggested next action

Based on what was read, produce one actionable suggestion:

| Condition | Suggestion |
|-----------|-----------|
| Focus set, open questions exist | "Answer an open question in **{idea-name}**" |
| Focus set, no open questions | "Add a note or develop **{idea-name}** further" |
| No focus set, active ideas exist | "Run `/ideation focus {oldest-active-idea}` to pick up where you left off" |
| No focus set, only notions exist | "Run `/ideation promote {oldest-notion}` to develop a notion into an idea" |
| Index is empty | "Run `/ideation jot` to capture your first notion" |

### Step 7 — Deliver the recap

```
## Ideation Recap — YYYY-MM-DD

**Focus**: {idea-name} | no focus set

**Space**: {active-notions} active notions · {active-ideas} active ideas · {archived} archived

**Recent activity**:
- {event 1}
- {event 2}
- {event 3}

**Open questions** ({idea-name}):
- {question}
- {question}

**Suggested next**: {suggestion}
```

Omit sections that have no content (e.g., omit "Open questions" if no focus is set or no questions exist; omit "Recent activity" if no session logs found).

If the index is empty and no session logs exist, deliver a minimal getting-started recap:

```
## Ideation Recap — YYYY-MM-DD

**Focus**: no focus set
**Space**: nothing here yet

**Suggested next**: Run `/ideation setup` to initialize, then `/ideation jot` to capture your first notion.
```

# Ideation Focus

Sets active focus to an idea — loads its context and scopes session logging.

## Shared Dependencies

- `_index-maintenance.md` — path resolution contract

---

## Workflow

### Step 1 — Resolve paths

Read `.zettledeck/zettledeck-ideation/config.json`. Extract `chrysalisPath`.

If config does not exist, halt with:
> "Ideation module is not configured. Run `/zettledeck.init ideation` first."

### Step 2 — Check for existing focus

Read `.zettledeck/zettledeck-ideation/session.json`.

Note the current `activeFocus` value (may be `null` or absent if no focus is set). Call this `{prior-focus}`.

If `session.json` does not exist, treat `activeFocus` as `null`.

### Step 3 — Verify the requested idea exists

Normalize `{idea-name}` to a slug (lowercase, spaces to hyphens). Check that `{chrysalisPath}/{slug}/` exists.

If not found, read `{chrysalisPath}/index.md` to get active ideas, then halt with:
> "No idea named `{idea-name}` found in `{chrysalisPath}/`. Active ideas: {comma-separated list of idea slugs with status active from index}"

If the index is also missing or empty:
> "No idea named `{idea-name}` found. Run `/ideation recap` to check your ideation space."

### Step 4 — Write closing entry for prior focus (if switching)

If `{prior-focus}` is not `null` and differs from `{slug}`:

Check if `{chrysalisPath}/{prior-focus}/sessions/` exists. If it does, append to `{chrysalisPath}/{prior-focus}/sessions/YYYY-MM-DD.md` (create if not present for today):

```markdown

## Focus closed — YYYY-MM-DD

Switched focus away to: {slug}
```

If the sessions folder doesn't exist for the prior idea, skip this step silently.

### Step 5 — Load idea context

Read `{chrysalisPath}/{slug}/IDEA.md` and `{chrysalisPath}/{slug}/open-questions.md` into context. These files are now active context for the conversation.

### Step 6 — Write project-level coordination log entry

Ensure `{chrysalisPath}/sessions/` exists — create it silently if not.

Append to `{chrysalisPath}/sessions/YYYY-MM-DD.md` (create if not present for today):

```markdown

## Focus — YYYY-MM-DD

Switched focus to: **{slug}**
Previous focus: {prior-focus | none}
```

### Step 7 — Update session.json

Write to `.zettledeck/zettledeck-ideation/session.json`:

```json
{
  "activeFocus": "{slug}",
  "focusSetAt": "YYYY-MM-DD"
}
```

### Step 8 — Confirm

Extract the first non-empty line after the frontmatter of `IDEA.md` as a one-line summary (typically the `# {idea-name}` heading or opening sentence).

Respond with:
> "Focus → **{idea-name}**"
> "{one-line summary from IDEA.md}"

If open questions exist, append:
> "{N} open question(s) waiting."

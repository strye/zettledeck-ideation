# Ideation Archive

Archives a completed or abandoned idea, moving it out of active Chrysalis into the archive folder.

## Shared Dependencies

- `_index-maintenance.md` — path resolution, index row format, drift detection contract

---

## Workflow

### Step 1 — Resolve paths

Read `.zettledeck/zettledeck-ideation/config.json`. Extract `chrysalisPath`.

If config does not exist, halt with:
> "Ideation module is not configured. Run `/zettledeck.init ideation` first."

### Step 2 — Verify the idea folder exists

Normalize the provided `{idea-name}` to its slug form (lowercase, spaces to hyphens) and check that `{chrysalisPath}/{slug}/` exists.

If not found, halt with:
> "No idea named `{idea-name}` found in `{chrysalisPath}/`. Run `/ideation recap` to see active ideas."

### Step 3 — Confirm closing status

Ask:
> "Archive **{idea-name}** as `shipped` (completed and released) or `abandoned` (dropped without shipping)?"

Wait for the user's choice. Accept `shipped`, `abandoned`, or unambiguous shorthands (`s`, `a`).

### Step 4 — Write closing session log entry

Check if `{chrysalisPath}/{slug}/sessions/` exists.

If it does, write a closing entry to `{chrysalisPath}/{slug}/sessions/YYYY-MM-DD.md`:
- If the file already exists for today, append to it
- If not, create it

Entry to append:

```markdown

## Archived — YYYY-MM-DD

Status: {shipped|abandoned}
```

If the `sessions/` folder does not exist, skip this step silently — do not create it just for the closing entry.

### Step 5 — Move the idea folder to archive

Ensure `{chrysalisPath}/archive/` exists — create it silently if not.

Move `{chrysalisPath}/{slug}/` to `{chrysalisPath}/archive/{slug}/`.

### Step 6 — Update the index

Find the idea's row in `{chrysalisPath}/index.md` and update:
- `Status` → `{shipped|abandoned}`
- `Modified` → today's date

If the row is not found, add a correction note to the project session log and proceed.

### Step 7 — Clear active focus if needed

Read `.zettledeck/zettledeck-ideation/session.json`.

If `activeFocus` matches `{slug}`, update the file:

```json
{
  "activeFocus": null,
  "focusSetAt": null
}
```

If `session.json` does not exist, skip this step.

### Step 8 — Confirm

Respond with:
> "Archived → `{chrysalisPath}/archive/{slug}/` · Status: **{shipped|abandoned}**"

If focus was cleared, append:
> " · Focus cleared."

# Ideation Promote

Moves a notion from Atelier into a new structured idea folder in Chrysalis.

## Shared Dependencies

- `_index-maintenance.md` — path resolution, index row formats, drift detection contract

---

## Workflow

### Step 1 — Resolve paths

Read `.zettledeck/zettledeck-ideation/config.json`. Extract `atelierPath` and `chrysalisPath`.

If config does not exist, halt with:
> "Ideation module is not configured. Run `/zettledeck.init ideation` first."

### Step 2 — Verify notion file exists

Check that `{atelierPath}/{notion-file}` exists. The user may pass the filename with or without the `.md` extension — normalize to include `.md` if missing.

If not found, halt with:
> "Could not find `{notion-file}` in `{atelierPath}/`. Check the filename and try again."

### Step 3 — Verify index exists

Check that `{chrysalisPath}/index.md` exists.

If not, halt with:
> "Run `/ideation setup` to initialize your ideation space before promoting notions."

### Step 4 — Confirm idea name

Suggest an idea name derived from the notion filename: replace hyphens with spaces, title-case each word, strip any numeric suffixes (e.g., `-2`).

**Example:** `what-if-we-used-events-instead.md` → suggested name: `What If We Used Events Instead`

Propose the name:
> "Promote to idea: **{suggested-name}**? (confirm or enter a different name)"

Wait for the user's response. Use their confirmed or provided name as `{idea-name}`. Convert it to a folder-safe slug for the directory name: lowercase, spaces to hyphens.

**Example:** `What If We Used Events Instead` → folder `what-if-we-used-events-instead/`

If the folder `{chrysalisPath}/{slug}/` already exists, ask:
> "A folder named `{slug}/` already exists in `{chrysalisPath}/`. Please provide a different name."

Wait for a new name before proceeding.

### Step 5 — Create idea folder structure

Create `{chrysalisPath}/{slug}/` and the following files:

**`{chrysalisPath}/{slug}/IDEA.md`**:

```markdown
---
created: YYYY-MM-DD
modified: YYYY-MM-DD
status: active
---

# {idea-name}

{notion file body content verbatim}
```

**`{chrysalisPath}/{slug}/open-questions.md`**:

```markdown
# Open Questions — {idea-name}

<!-- Add questions as they arise -->
```

### Step 6 — Move the notion file

Move `{atelierPath}/{notion-file}` to `{chrysalisPath}/{slug}/{notion-file}`.

This preserves the original capture as a source artifact inside the idea folder. It is no longer a top-level Atelier entry.

### Step 7 — Update the index

Make two changes to `{chrysalisPath}/index.md`:

1. Find the row for `[[{notion-name-without-extension}]]` and update its `Status` to `promoted`
2. Append a new idea row:

```
| [[{slug}/IDEA]] | idea | YYYY-MM-DD | YYYY-MM-DD | 1 | active | — |
```

Both dates are today.

If the notion's row is not found in the index (minor drift), add a correction note to the project session log and proceed — do not halt.

### Step 8 — Set active focus

Write to `.zettledeck/zettledeck-ideation/session.json`:

```json
{
  "activeFocus": "{slug}",
  "focusSetAt": "YYYY-MM-DD"
}
```

If `session.json` does not exist, create it.

### Step 9 — Confirm

Respond with:
> "Promoted → `{chrysalisPath}/{slug}/` · Focus set to **{idea-name}**"

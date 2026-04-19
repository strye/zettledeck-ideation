# Ideation Branch

Snapshots a notion into a new idea folder in Chrysalis while leaving the original notion in Atelier intact.

## Shared Dependencies

- `_index-maintenance.md` — path resolution, index row formats, drift detection contract

---

## Workflow

### Step 1 — Resolve paths

Read `.zettledeck/zettledeck-ideation/config.json`. Extract `atelierPath` and `chrysalisPath`.

If config does not exist, halt with:
> "Ideation module is not configured. Run `/zettledeck.init ideation` first."

### Step 2 — Verify notion file exists

Check that `{atelierPath}/{notion-file}` exists. Normalize to include `.md` if the user omitted the extension.

If not found, halt with:
> "Could not find `{notion-file}` in `{atelierPath}/`. Check the filename and try again."

### Step 3 — Verify index exists

Check that `{chrysalisPath}/index.md` exists.

If not, halt with:
> "Run `/ideation setup` to initialize your ideation space before branching notions."

### Step 4 — Confirm idea name

Suggest an idea name derived from the notion filename: replace hyphens with spaces, title-case each word.

**Example:** `distributed-systems-thought.md` → suggested name: `Distributed Systems Thought`

Propose the name:
> "Branch to new idea: **{suggested-name}**? (confirm or enter a different name)"

Wait for the user's response. Use their confirmed or provided name as `{idea-name}`. Convert to a folder slug: lowercase, spaces to hyphens.

If the folder `{chrysalisPath}/{slug}/` already exists, ask:
> "A folder named `{slug}/` already exists in `{chrysalisPath}/`. Please provide a different name."

### Step 5 — Create idea folder structure

Create `{chrysalisPath}/{slug}/` and the following files:

**`{chrysalisPath}/{slug}/IDEA.md`** (snapshot of notion content):

```markdown
---
created: YYYY-MM-DD
modified: YYYY-MM-DD
status: active
source-notion: {notion-filename-without-extension}
source-snapshot: true
---

# {idea-name}

{notion file body content verbatim}
```

**`{chrysalisPath}/{slug}/open-questions.md`**:

```markdown
# Open Questions — {idea-name}

<!-- Add questions as they arise -->
```

### Step 6 — Leave the notion file untouched

Do **not** move, copy, or modify `{atelierPath}/{notion-file}`. The original remains exactly as it was.

Do not change the notion's body content or its `status` frontmatter field.

Update only the notion file's `modified` frontmatter field to today's date (a touch counts as a modification).

### Step 7 — Update the index

Make two changes to `{chrysalisPath}/index.md`:

1. Find the notion's row and update its `Related` column: append `[[{slug}/IDEA]]` (pipe-separated if other related entries already exist). Leave `Status` as `active`.
2. Append a new idea row:

```
| [[{slug}/IDEA]] | idea | YYYY-MM-DD | YYYY-MM-DD | 1 | active | [[{notion-name-without-extension}]] |
```

The idea row's `Related` column pre-populated with a back-link to the source notion.

If the notion's row is not found in the index (minor drift), add a correction note to the project session log and add the row — do not halt.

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
> "Branched → `{chrysalisPath}/{slug}/` · Original notion kept in `{atelierPath}/` · Focus set to **{idea-name}**"

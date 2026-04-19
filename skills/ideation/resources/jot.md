# Ideation Jot

Quickly captures a notion in Atelier without interrupting flow.

## Shared Dependencies

- `_index-maintenance.md` — path resolution, index row format, drift detection contract

---

## Workflow

### Step 1 — Resolve paths

Read `.zettledeck/zettledeck-ideation/config.json`. Extract `atelierPath` and `chrysalisPath`.

If config does not exist, halt with:
> "Ideation module is not configured. Run `/zettledeck.init ideation` first."

### Step 2 — Verify index exists

Check that `{chrysalisPath}/index.md` exists.

If not, halt with:
> "Run `/ideation setup` to initialize your ideation space before capturing notions."

### Step 3 — Generate filename

Derive a filename from the user's text:
1. Lowercase the entire string
2. Strip all punctuation except hyphens
3. Replace spaces and underscores with hyphens
4. Collapse multiple hyphens into one
5. Truncate to 40 characters at a word boundary (don't cut mid-word)
6. Strip any trailing hyphens

**Examples:**
- `"An interesting idea about distributed systems"` → `an-interesting-idea-about-distributed`
- `"What if we used events instead?"` → `what-if-we-used-events-instead`
- `"TODO: check the API docs!"` → `todo-check-the-api-docs`

### Step 4 — Check for filename collision

Check if `{atelierPath}/{name}.md` already exists.

- If no collision: proceed to Step 5
- If collision: try `{name}-2.md`
  - If that also exists: try `{name}-3.md`
  - If that also exists: halt and prompt:
    > "Could not find a unique filename. Tried: `{name}.md`, `{name}-2.md`, `{name}-3.md`. What filename would you like to use?"

    Wait for the user to provide a filename. Do not create any file until confirmed.

Never overwrite an existing file.

### Step 5 — Create the notion file

Create `{atelierPath}/{name}.md` with this format:

```markdown
---
created: YYYY-MM-DD
modified: YYYY-MM-DD
status: active
---

{user's text verbatim}
```

Use today's date for both `created` and `modified`.

### Step 6 — Update the index

Append a new row to the table in `{chrysalisPath}/index.md`:

```
| [[{name}]] | notion | YYYY-MM-DD | YYYY-MM-DD | 1 | active | — |
```

Both dates are today. `Touches` starts at `1`.

### Step 7 — Confirm

Respond with a single confirmation line:
> "Captured → `{atelierPath}/{name}.md`"

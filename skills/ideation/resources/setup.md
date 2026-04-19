# Ideation Setup

Initializes the ideation structure for the current project, or rebuilds the index from disk.

## Shared Dependencies

- `_index-maintenance.md` — index table format, row formats, path resolution contract

---

## Workflow

### Step 1 — Resolve paths

Read `.zettledeck/zettledeck-ideation/config.json`. Extract `atelierPath` and `chrysalisPath`.

If the config file does not exist, halt with:
> "Ideation module is not configured. Run `/zettledeck.init ideation` first."

### Step 2 — Verify workspace folders

Check that `{atelierPath}/` and `{chrysalisPath}/` exist at the project root.

- If either is missing, warn the user:
  > "Warning: `{path}/` does not exist. You may want to create it before using ideation commands."
- Continue regardless — do not abort. The index can still be created.

### Step 3 — Check for existing index

Does `{chrysalisPath}/index.md` exist?

**If no → create fresh index** (go to Step 4a)

**If yes → notify user and offer choice** (go to Step 4b)

---

### Step 4a — Create fresh index

Create `{chrysalisPath}/index.md` with the empty table:

```markdown
# Ideation Index

| File | Type | Created | Modified | Touches | Status | Related |
|------|------|---------|----------|---------|--------|---------|
```

Confirm to the user:
> "`{chrysalisPath}/index.md` created. Your ideation registry is ready."
>
> "Next: use `/ideation jot` to capture your first notion, or `/ideation focus` to start working on an idea."

Done — stop here.

---

### Step 4b — Index already exists

Notify the user:
> "`{chrysalisPath}/index.md` already exists."

Offer two options:
- **[S]kip** — keep the existing index as-is
- **[R]eindex** — rebuild the index from disk (current index will be replaced)

Wait for the user's choice before proceeding.

**If Skip**: confirm "Index unchanged." and stop.

**If Reindex**: proceed to Step 5.

---

### Step 5 — Reindex from disk

Treat files on disk as truth. Scan and build rows:

**Scan Atelier for notions:**
- Glob `{atelierPath}/*.md`
- For each file, read frontmatter (`created`, `modified`, `status`)
- Build a notion row using the format in `_index-maintenance.md`
- If frontmatter fields are missing, use today's date for `created` and `modified`, status `active`

**Scan Chrysalis for ideas:**
- Glob `{chrysalisPath}/*/IDEA.md` (one level deep, exclude `archive/`)
- For each file, read frontmatter (`created`, `modified`, `status`)
- Build an idea row using the format in `_index-maintenance.md`
- If frontmatter fields are missing, use today's date for `created` and `modified`, status `active`

**Scan archived ideas (optional, include with status intact):**
- Glob `{chrysalisPath}/archive/*/IDEA.md`
- Build rows with their existing `status` (`shipped` or `abandoned`)

**Write the rebuilt index:**

```markdown
# Ideation Index

| File | Type | Created | Modified | Touches | Status | Related |
|------|------|---------|----------|---------|--------|---------|
{rows sorted by Created date, notions first then ideas}
```

Confirm to the user:
> "Reindexed `{chrysalisPath}/index.md` — found {N} notions and {N} ideas."

If no files were found:
> "Reindexed — no existing notions or ideas found. Index is empty and ready."

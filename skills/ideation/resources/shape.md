# Ideation Shape

Analytics views over the ideation space. All slices are read-only — no writes occur.

## Shared Dependencies

- `_index-maintenance.md` — path resolution contract

---

## Workflow

### Step 1 — Resolve paths

Read `.zettledeck/zettledeck-ideation/config.json`. Extract `atelierPath` and `chrysalisPath`.

If config does not exist, halt with:
> "Ideation module is not configured. Run `/zettledeck.init ideation` first."

### Step 2 — Parse the slice argument

The first argument determines the slice:

| Argument | Slice |
|----------|-------|
| `day` | Today's activity log |
| `notions` | All notions sorted by oldest touch |
| `idea {name}` | Full history for one idea |
| `all` | Full inventory summary |
| missing or unrecognized | Help menu |

Dispatch to the appropriate section below.

---

## Slice: `day`

Read `{chrysalisPath}/sessions/YYYY-MM-DD.md` using today's date.

If the file does not exist, output:
```
No activity today.
```

If it exists, display all session log entries in the order they appear in the file. Preserve section headings and bullet points exactly as written. Label the output:

```
## Ideation Activity — YYYY-MM-DD

{file contents}
```

---

## Slice: `notions`

Read `{chrysalisPath}/index.md`. If it does not exist, halt with:
> "No ideation index found. Run `/ideation setup` to initialize."

Filter to rows where `Type` is `notion`. If no notion rows exist, output:
```
No notions in the index yet. Run `/ideation jot` to capture one.
```

Otherwise, sort the filtered rows by `Modified` ascending (oldest-touched first).

Display as a table:

```
## Notions — oldest touched first

| Name | Created | Last Touched | Touches | Status |
|------|---------|--------------|---------|--------|
| [[{file}]] | {Created} | {Modified} | {Touches} | {Status} |
...
```

---

## Slice: `idea {name}`

Normalize `{name}` to a slug (lowercase, spaces to hyphens).

Verify `{chrysalisPath}/{slug}/` exists. If not, output:
> "No idea named `{name}` found. Run `/ideation shape all` to see all ideas."

Halt.

If it exists, read:
1. `{chrysalisPath}/{slug}/IDEA.md` — extract the first paragraph after frontmatter as the summary
2. `{chrysalisPath}/{slug}/open-questions.md` — extract all bullet list items (lines starting with `-` or `*`)
3. All session log files in `{chrysalisPath}/{slug}/sessions/` — glob `*.md`, sort chronologically by filename

Look up the idea's current `Status` in `{chrysalisPath}/index.md` (match on File column containing `{slug}/IDEA`).

Display:

```
## {idea-name} — Full History

**Status**: {status from index}

### Summary

{first paragraph from IDEA.md}

### Open Questions

- {question}
- {question}

### Session History

#### {session-filename-1}
{session file contents}

#### {session-filename-2}
{session file contents}
...
```

Omit "Open Questions" section if `open-questions.md` is empty or contains no bullet items.
Omit "Session History" section if no session files exist.

---

## Slice: `all`

Read `{chrysalisPath}/index.md`. If it does not exist, halt with:
> "No ideation index found. Run `/ideation setup` to initialize."

Compute the following from the index table:

| Metric | How |
|--------|-----|
| Active notions | Rows where `Type=notion` and `Status=active` |
| Promoted notions | Rows where `Type=notion` and `Status=promoted` |
| Active ideas | Rows where `Type=idea` and `Status=active` |
| Shipped ideas | Rows where `Type=idea` and `Status=shipped` |
| Abandoned ideas | Rows where `Type=idea` and `Status=abandoned` |
| Most recently touched | Row with highest (most recent) `Modified` date among all rows |
| Longest dormant | Row with lowest (oldest) `Modified` date among rows with `Status=active` |
| Dormant 30+ days | Count of active rows where `Modified` is more than 30 days before today |

Display:

```
## Ideation Space — YYYY-MM-DD

**Notions**: {N} active · {N} promoted
**Ideas**: {N} active · {N} shipped · {N} abandoned

**Most recent**: [[{name}]] — touched {Modified}
**Longest dormant**: [[{name}]] — last touched {Modified} ({N} days ago)
**Dormant 30+ days**: {N} items
```

If the index table is empty (no data rows), output:
```
## Ideation Space — YYYY-MM-DD

Nothing here yet. Run `/ideation jot` to capture your first notion.
```

Omit "Most recent", "Longest dormant", and "Dormant 30+ days" lines if there are no rows at all.
Omit "Longest dormant" if there are no active rows.

---

## Slice: missing or unknown argument

Display the shape help menu:

```
Ideation Shape — Analytics Views

  day                Today's session activity
  notions            All notions, oldest-touched first
  idea {name}        Full history for a single idea
  all                Full inventory summary

Usage:
  /ideation shape <slice> [name]

Examples:
  /ideation shape day
  /ideation shape notions
  /ideation shape idea my-big-concept
  /ideation shape all
```

---

## Error Handling

- Config missing: halt with setup instruction (Step 1)
- Index missing: halt with setup instruction (notions and all slices)
- Idea folder not found: surface name-not-found message with `shape all` suggestion
- All slices are read-only — no rollback or recovery needed beyond the above

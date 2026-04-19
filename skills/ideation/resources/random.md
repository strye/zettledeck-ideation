# Ideation Random

Surfaces a neglected notion or idea, weighted toward the least-recently-touched active entry.

## Shared Dependencies

- `_index-maintenance.md` — path resolution, index row format, drift detection contract

---

## Workflow

### Step 1 — Resolve paths

Read `.zettledeck/zettledeck-ideation/config.json`. Extract `atelierPath` and `chrysalisPath`.

If config does not exist, halt with:
> "Ideation module is not configured. Run `/zettledeck.init ideation` first."

### Step 2 — Read and filter the index

Read `{chrysalisPath}/index.md`. Parse the table rows.

Filter to entries where `Status` is `active`. Exclude `promoted`, `shipped`, and `abandoned`.

If no active entries exist:
> "Your ideation space has nothing active right now. Use `/ideation jot` to capture something new."

Stop here.

### Step 3 — Select the oldest-touched entry

Sort the active entries by `Modified` date ascending. Select the first entry — the one touched least recently.

If two entries share the same `Modified` date, prefer notions over ideas (notions tend to be older raw captures).

### Step 4 — Read the entry's content

- If `Type` is `notion`: read `{atelierPath}/{filename}.md`
- If `Type` is `idea`: read `{chrysalisPath}/{idea-slug}/IDEA.md`

If the file cannot be found (drift), note the discrepancy silently in the project session log and select the next oldest entry instead. Do not surface the error to the user unless all active entries are missing files.

### Step 5 — Display and offer actions

Show the content:

```
── Random ─────────────────────────────────────────
{file content}
───────────────────────────────────────────────────
Last touched: {Modified date} · Type: {notion|idea}
```

Then offer the action menu. Show only relevant options based on type:

**For a notion:**
> **[E]xplore** · **[N]ote** · **[P]romote** · **[B]ranch** · **[S]kip**

**For an idea:**
> **[E]xplore** · **[N]ote** · **[S]kip**

Wait for the user's choice.

### Step 6 — Handle the chosen action

**Skip**: Update the entry's `Modified` date in the index to today and increment `Touches` by 1. Respond:
> "Skipped. It'll surface less often now."

**Explore**: Load the full context for this entry. For a notion, display its full file. For an idea, load `IDEA.md`, `open-questions.md`, and the most recent session log entry. Then ask what the user wants to do next.

**Note**: Ask the user what they want to add, then append it to the file (for notions, append to the body; for ideas, append to `IDEA.md` under a `## Notes` section if one exists, or create it). Update `Modified` and increment `Touches` in the index.

**Promote** (notions only): Delegate to `promote.md` with the notion filename pre-filled.

**Branch** (notions only): Delegate to `branch.md` with the notion filename pre-filled.

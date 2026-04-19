# Index Maintenance Contract

Shared reference for all ideation lifecycle resource files. Every command that creates, modifies, or removes a notion or idea **must** follow this contract when updating `Chrysalis/index.md`.

---

## Index Table Format

```markdown
| File | Type | Created | Modified | Touches | Status | Related |
|------|------|---------|----------|---------|--------|---------|
```

### Column Definitions

| Column | Type | Description |
|--------|------|-------------|
| `File` | wikilink | `[[filename]]` for notions; `[[idea-name/IDEA]]` for ideas |
| `Type` | string | `notion` or `idea` |
| `Created` | ISO date | `YYYY-MM-DD` — set on creation, never changed |
| `Modified` | ISO date | `YYYY-MM-DD` — updated on every touch |
| `Touches` | integer | Count of times this entry has been accessed or modified; increment on each touch |
| `Status` | string | `active`, `promoted`, `shipped`, or `abandoned` |
| `Related` | wikilinks | Pipe-separated wikilinks (`[[a]] \| [[b]]`), or `—` if none |

---

## Row Formats

### Notion row

```
| [[{filename-without-extension}]] | notion | YYYY-MM-DD | YYYY-MM-DD | 1 | active | — |
```

- `File`: wikilink using the filename without `.md` extension
- `Touches`: starts at `1` on creation

### Idea row

```
| [[{idea-name}/IDEA]] | idea | YYYY-MM-DD | YYYY-MM-DD | 1 | active | — |
```

- `File`: wikilink pointing to `IDEA.md` inside the idea folder

---

## When to Update the Index

Update `index.md` **in the same assistant response** as the file operation — never defer it.

| Operation | Index change |
|-----------|-------------|
| `jot` — notion created | Append new notion row |
| `promote` — notion → idea | Update notion row `Status` to `promoted`; append new idea row |
| `branch` — notion → idea (copy) | Append new idea row; update notion's `Related` column with link to new idea |
| `random skip` | Update entry's `Modified` to today; increment `Touches` |
| `archive` — idea closed | Update idea row `Status` to `shipped` or `abandoned` |
| `focus` switch | No index change — session.json only |
| Any command that reads an entry | Increment `Touches`; update `Modified` if stale |

---

## Drift Detection and Correction

Run a lightweight drift check whenever reading the index as part of a command. Do not run a full scan — only check the entries you're about to read or write.

### Minor Drift — correct silently

Silently fix the entry and append a one-line note to today's project-level session log (`{chrysalisPath}/sessions/YYYY-MM-DD.md`). Do not surface to the user.

| Condition | Correction |
|-----------|-----------|
| Entry's `Modified` date doesn't match file frontmatter `modified` field | Update index row to match file |
| Index has an entry for a file that does not exist on disk | Remove the row |
| A file exists on disk with no index entry (notion in Atelier or IDEA.md in Chrysalis) | Add a new row derived from frontmatter |

**Session log note format** (append to project session log):
```
- Index drift corrected: {brief description} ({filename})
```

### Structural Anomaly — surface and wait

Do not auto-correct anomalies. Surface the issue to the user with a clear description and wait for direction before taking any action.

| Condition | Message to surface |
|-----------|-------------------|
| Idea folder exists but has no `IDEA.md` | "Idea folder `{name}/` exists in {chrysalisPath} but has no `IDEA.md`. It may be incomplete. What would you like to do?" |
| Notion marked `promoted` in index but file still exists in Atelier | "Notion `{file}` is marked `promoted` in the index but still exists in `{atelierPath}/`. The promote may have been interrupted. What would you like to do?" |
| Index references a file in a path that doesn't match current config | "Index entry `{file}` references a path inconsistent with current config (`{atelierPath}` / `{chrysalisPath}`). What would you like to do?" |

---

## Path Resolution

All paths are resolved from `.zettledeck/zettledeck-ideation/config.json` at the start of every command:

```json
{
  "atelierPath": "Atelier",
  "chrysalisPath": "Chrysalis"
}
```

Never hardcode `Atelier`, `Chrysalis`, or any folder name in resource files. Always read from config.

If config does not exist, halt with:
> "Ideation module is not configured. Run `/zettledeck.init ideation` to set up."

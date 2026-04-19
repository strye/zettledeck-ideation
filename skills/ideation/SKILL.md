---
name: ideation
description: Notion and idea lifecycle management — capture quick notions in Atelier, promote or branch them into structured ideas in Chrysalis, maintain the idea registry, manage focus, and recap ideation state
---

# Ideation

Manages the full lifecycle of notions and ideas across the Atelier and Chrysalis workspaces. Captures raw thoughts, escalates them to structured ideas, maintains the Chrysalis registry, and provides session continuity.

## Modes

| Mode | Description | Resource |
|------|-------------|----------|
| `setup` | Initialize ideation structure — create `Chrysalis/index.md` or reindex from disk | `resources/setup.md` |
| `jot` | Quickly capture a notion in Atelier without interrupting flow | `resources/jot.md` |
| `promote` | Move a notion from Atelier into a new structured idea folder in Chrysalis | `resources/promote.md` |
| `branch` | Snapshot a notion into a new idea folder while leaving the original intact | `resources/branch.md` |
| `random` | Surface a neglected notion or idea weighted toward the least-recently-touched | `resources/random.md` |
| `archive` | Archive a completed or abandoned idea with a closing status | `resources/archive.md` |
| `focus` | Set active focus to an idea — loads its context and scopes session logging | `resources/focus.md` |
| `recap` | Summarize current ideation state: focus, recent activity, open questions | `resources/recap.md` |
| `shape` | Analytics views: day, notions, idea {name}, all | `resources/shape.md` |
| `help` | Show this mode table | — |

## Invocation

```
/ideation setup                    → initialize index or reindex from disk
/ideation jot {text}               → capture a notion
/ideation promote {notion-file}    → move notion into a new idea folder
/ideation branch {notion-file}     → snapshot notion into a new idea folder
/ideation random                   → surface a neglected notion or idea
/ideation archive {idea-name}      → archive an idea as shipped or abandoned
/ideation focus {idea-name}        → set active focus to an idea
/ideation recap                    → current state summary
/ideation recap {idea-name}        → scoped recap without changing focus
/ideation shape day                → today's activity
/ideation shape notions            → all notions with touch dates
/ideation shape idea {name}        → full history of one idea
/ideation shape all                → full inventory summary
/ideation help                     → show this mode table
```

## Shared Dependencies

**Config** (written by `/zettledeck.init ideation`):
- `.zettledeck/zettledeck-ideation/config.json` — `atelierPath` and `chrysalisPath`

**Session state**:
- `.zettledeck/zettledeck-ideation/session.json` — `activeFocus`, `focusSetAt`

**Index reference**:
- `resources/_index-maintenance.md` — index write contract shared by all lifecycle modes

> **Note**: Resource files for `jot`, `promote`, `branch`, `random`, `archive`, `focus`, `recap`, and `shape` are implemented in FEAT-001 and FEAT-002. Only `setup` and `_index-maintenance` are part of this module's initial wiring (FEAT-003 + FEAT-002 spec 007).

**Tools needed**: Read, Write, Glob

## Mode Routing

1. If user invokes `/ideation` with no argument or `/ideation help`, display the mode table above.
2. Otherwise, identify the requested mode from the first argument.
3. Load the resource file for the requested mode from the `resources/` directory.
4. Pass any remaining arguments (notion filename, idea name, shape slice) to the mode logic.

## Help

If user says `/ideation` or `/ideation help`, respond with:

```
Ideation — Available Modes

  setup              Initialize index or reindex from disk
  jot                Capture a quick notion
  promote            Move a notion into a new idea folder
  branch             Snapshot a notion into a new idea folder
  random             Surface a neglected notion or idea
  archive            Archive an idea as shipped or abandoned
  focus              Set active idea focus
  recap              Current state summary
  shape              Analytics views (day / notions / idea / all)

Usage:
  /ideation <mode> [arguments]

Examples:
  /ideation setup
  /ideation jot "interesting thought about X"
  /ideation promote my-notion.md
  /ideation branch my-notion.md
  /ideation focus my-idea-name
  /ideation recap
  /ideation shape all

Run /ideation <mode> help for mode-specific help.
```

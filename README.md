# zettledeck-ideation

A ZettleDeck module that manages the full lifecycle of notions and ideas — from quick captures in Atelier through incubation in Chrysalis. Provides workspace scaffolding, an idea registry, and a suite of commands for capturing, escalating, and archiving ideas.

---

## What This Module Does

This module scaffolds two workspace folders and provides the `ideation` skill:

- **Atelier** — rapid capture space for notions, passing thoughts, and raw ideas
- **Chrysalis** — incubation space where ideas develop into structured artifacts with session logs and open questions

The skill manages the transition between these spaces and maintains a persistent registry (`index.md`) that tracks everything without manual upkeep.

---

## Skills & Modes

### `ideation`

| Mode | Description |
|------|-------------|
| `setup` | Initialize `Chrysalis/index.md` or reindex from disk |
| `jot` | Capture a quick notion in Atelier |
| `promote` | Move a notion into a new structured idea folder |
| `branch` | Snapshot a notion into a new idea folder (original stays in Atelier) |
| `random` | Surface a neglected notion or idea weighted by recency |
| `archive` | Archive a completed or abandoned idea |
| `focus` | Set active idea focus — scopes session logging and recap |
| `recap` | Current state summary: focus, recent activity, open questions |
| `shape` | Analytics views: `day`, `notions`, `idea {name}`, `all` |
| `help` | Show the mode table |

---

## Installation

### 1. Declare the module in your project's `zettledeck.yml`

```yaml
modules:
  - name: zettledeck-ideation
    repo: {org}/zettledeck-ideation
    ref: main
```

### 2. Install and wire up

```bash
zd install    # clones module, copies assets into .shared/
zd setup      # wires .shared/ into .claude/ and .kiro/ via symlinks
```

### 3. Initialize

```
/zettledeck.init ideation
```

This configures your Atelier and Chrysalis folder paths and writes `.zettledeck/zettledeck-ideation/config.json`.

### 4. Set up the registry

```
/ideation setup
```

Creates `Chrysalis/index.md` — the registry that all other commands read from and write to. Run this once after init.

---

## Configuration

Init asks two questions and writes `.zettledeck/zettledeck-ideation/config.json`:

| Key | Default | Description |
|-----|---------|-------------|
| `atelierPath` | `Atelier` | Where notions are captured |
| `chrysalisPath` | `Chrysalis` | Where idea folders and the registry live |

Customize if you prefer different folder names (e.g., `Capture` and `Ideas`).

---

## Quick Start

```
/ideation jot "an interesting idea about X"     → captures a notion
/ideation promote my-notion.md                  → moves it into a new idea folder
/ideation branch my-notion.md                   → snapshots it, original stays in Atelier
/ideation focus my-idea-name                    → scopes session to that idea
/ideation recap                                 → where things stand
/ideation random                                → surface something neglected
/ideation archive my-idea-name                  → close it as shipped or abandoned
/ideation shape all                             → full inventory at a glance
```

---

## Dependencies

- **`zettledeck-core`** — required; provides the workspace folder config system and `zd` composer
- No external CLI tools
- No MCP servers
- No providers

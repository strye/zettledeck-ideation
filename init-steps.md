---
module: ideation
order: 10
description: Configure Atelier and Chrysalis workspace folder paths for the ideation skill
---

## Configuration Convention

All ideation configuration is stored in `.zettledeck/zettledeck-ideation/config.json`. This file is the single source of truth for runtime paths used by the ideation skill.

After walking through each section below, write the final config file with all resolved values.

### Config file format

**File:** `.zettledeck/zettledeck-ideation/config.json`

```json
{
  "atelierPath": "Atelier",
  "chrysalisPath": "Chrysalis"
}
```

---

## Atelier Path

**What:** The directory where quick notions are captured. The `/ideation jot` command writes here. Corresponds to the `jots` workspace role.

**Config key:** `atelierPath`

**Default:** `Atelier`

### Questions to ask the user

1. Where should quick notions be captured?
   - `Atelier` (default)
   - Enter a custom path (e.g., `Capture`, `Inbox`)

### How to apply

1. Write the user's choice to `atelierPath` in `.zettledeck/zettledeck-ideation/config.json`
2. Verify the folder exists at the project root — create it if missing (the scaffolding step should have created it, but verify)

---

## Chrysalis Path

**What:** The directory where idea folders and the registry index live. The `/ideation promote`, `/ideation branch`, and session commands write here. Corresponds to the `ideation` workspace role.

**Config key:** `chrysalisPath`

**Default:** `Chrysalis`

### Questions to ask the user

1. Where should idea folders and the registry live?
   - `Chrysalis` (default)
   - Enter a custom path (e.g., `Ideas`, `Incubator`)

### How to apply

1. Write the user's choice to `chrysalisPath` in `.zettledeck/zettledeck-ideation/config.json`
2. Verify the folder exists at the project root — create it if missing

---

## Next Step

After writing the config, prompt the user:

> Run `/ideation setup` to initialize `{chrysalisPath}/index.md` — the registry that tracks all your notions and ideas. You'll need this before using any ideation commands.

---

## Workspace Folder Registration Check

**What:** Verify that the module's workspace folder entries are registered in core config. This is a read-only check — the `zd install` process should have handled this, but confirm it worked.

**No config changes — informational step only.**

### How to apply

1. Read `.zettledeck/core/config.json` and confirm entries exist for `role: "jots"` and `role: "ideation"` with `source: "ideation"`
2. If either entry is missing, inform the user that `zd install` may not have run correctly and suggest re-running `zd install` and `zd setup`

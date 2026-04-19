---
module: ideation
---

# Note Rules — Ideation

Rules for the note skill when operating within this module's workspace folders.

---

## Workspace Folders

| Role | Default Folder | Accept new notes? |
|------|----------------|-------------------|
| `jots` | `Atelier/` | Yes — notions, quick ideas, passing thoughts |
| `ideation` | `Chrysalis/` | Yes — idea artifacts and session logs, nested under `{idea-name}/` |

---

## Placement Rules

| docType | Role | Placement detail |
|---------|------|-----------------|
| `notion` | `jots` | Flat file in `Atelier/` — `Atelier/{name}.md` |
| `idea` | `ideation` | Folder in `Chrysalis/` — `Chrysalis/{idea-name}/IDEA.md` |
| `open-questions` | `ideation` | Nested in idea folder — `Chrysalis/{idea-name}/open-questions.md` |
| `session` | `ideation` | Nested in idea sessions folder — `Chrysalis/{idea-name}/sessions/YYYY-MM-DD.md` |
| `index` | `ideation` | Registry at root of Chrysalis — `Chrysalis/index.md` |

---

## Delegation Rules

When the note skill is asked to create a **structured idea artifact** (a new idea with a name, initial content, and open questions), delegate to `/ideation promote` or `/ideation branch` rather than creating the files directly. These commands handle folder structure, frontmatter, and index registration correctly.

When asked to create a **quick, unstructured capture**, use `/ideation jot` — it handles filename generation, frontmatter, and index registration.

If the user is simply writing a note inside an existing idea folder (adding a reflection, jotting a sub-thought), the note skill may create the file directly without delegating.

---

## Exclusions

The following note types do **not** belong in Atelier or Chrysalis:

- **Research notes** — go to the Tesseract workspace (or equivalent research folder)
- **Project plans and objectives** — go to the Reliquary vault under the appropriate docType
- **Diary entries** — go to the Praxis workspace (diary skill)
- **Correspondence drafts** — go to the Scriptorium workspace

If the note skill is asked to place one of these types and the `jots` or `ideation` role is selected, redirect to the appropriate workspace instead.

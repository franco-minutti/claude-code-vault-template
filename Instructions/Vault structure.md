---
type: instruction
updated: YYYY-MM-DD
tags: [instructions, structure]
---

# Vault structure

Where everything goes. Every new folder or note follows these rules. The current map is [[INDEX]].

## Three levels

1. **Root:** what serves the whole vault (`Instructions/`, `Templates/`, `Inbox/`, `Knowledge/`).
2. **Project:** one folder per project, with its own `CLAUDE.md`, a main note with the project's name, and a task note.
3. **Entity:** one note per concrete thing inside a project. It becomes a folder when it has three or more notes.

## Where each note goes

Ask in order and stop at the first that applies:

| Question | Destination |
| --- | --- |
| Does it tell Claude how to do something? | `Instructions/` |
| Is it a template to copy? | `Templates/` |
| Does it belong to one project? | That project's folder |
| Does it serve more than one project? | `Knowledge/<Topic>/` |
| Not sure? | `Inbox/`, and ask |

> [!tip] Project or Knowledge
> If the note would still be useful after the project disappeared, it goes in `Knowledge/`. If it only makes sense for that project, it goes in the project.

## Instructions and notes stay apart

- **Instruction:** says how something is done. Lives in `Instructions/` or a `CLAUDE.md`.
- **Note:** says what something is or what was decided. Lives in a project or in `Knowledge/`.
- A note carries no process steps, and an instruction stores no project data. If a document mixes both, split it and link the halves.

## When to create a folder

- **New project:** a root folder with its `CLAUDE.md`, main note and task note, plus a new section in INDEX.
- **New subfolder:** only when there are three or more notes of the same type.

Every new folder is added to INDEX in the same task.

## Names

- **Folders and notes:** sentence case, with spaces.
- **Note names are unique across the vault.** Obsidian resolves `[[links]]` by name, so task notes carry their project: `Tasks Example Project`.
- **A project's main note** has the same name as its folder.
- **`CLAUDE.md` files** are the exception: there is one per project, and they are never linked with `[[ ]]`.

## What is not stored

- PDFs and other heavy files. Extract what's useful into Markdown.
- Discarded drafts.
- Copies of the same note in two places. Link, don't duplicate.

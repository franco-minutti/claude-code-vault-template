---
type: index
updated: YYYY-MM-DD
tags: [index]
---

# INDEX

Map of the vault, so nobody has to read all of it. Each row says what is there and when to open it. If a folder is added or moved, this note is updated in the same task.

## Map

```
vault/
├─ CLAUDE.md            entry point for Claude
├─ INDEX.md             this map
├─ Instructions/        how work gets done
├─ Templates/           note templates
├─ Inbox/               loose notes
├─ Knowledge/           shared knowledge
├─ Example Project/     a project
└─ .claude/skills/      skills that point to instructions (hidden in Obsidian)
```

## Root

| Path | What it holds | When to open it |
| --- | --- | --- |
| `Instructions/` | One note per process. List below | Before doing the task it describes |
| `Templates/` | [[Project template]] | When creating a note of that type |
| `Inbox/` | [[Inbox]] and loose notes | When asked to file loose notes |
| `Knowledge/` | [[Knowledge]] and notes used by more than one project | When a task needs shared context |

## Instructions

| Note | What for |
| --- | --- |
| [[Vault structure]] | Where every new folder and note goes, and how they are named |
| [[Note format]] | Frontmatter, links, and how notes stay up to date |
| [[Process the inbox]] | How loose notes get classified and filed |
| [[Task management]] | How tasks are tracked inside the vault |

## Example Project

Entry: `Example Project/CLAUDE.md`.

| Path | What it holds | When to open it |
| --- | --- | --- |
| `Example Project/Example Project.md` | [[Example Project]]: what it is, status, decisions | Before any task in this project |
| `Example Project/Tasks Example Project.md` | [[Tasks Example Project]] | When planning or closing work |

## What to read for each task

| Task | Read, in this order |
| --- | --- |
| Create a folder or note | [[Vault structure]] → [[Note format]] |
| File loose notes | [[Process the inbox]] → `Inbox/` |
| Work on the example project | `Example Project/CLAUDE.md` → [[Example Project]] → [[Tasks Example Project]] |

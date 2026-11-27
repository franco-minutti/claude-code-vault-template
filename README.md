# Claude Code Vault Template

An Obsidian vault structure for working with Claude Code across several projects without losing context.

I keep one vault per area of work. Claude Code runs at the root of the vault, reads a small map first, and opens only the notes a task needs. The rules live inside the vault, so every session starts from the same context and follows the same process.

This repo is the empty structure. Nothing in it comes from a real project.

## Why

- **Context outlives the chat.** Decisions and findings get written into notes, so the next session (or the next person) doesn't start from zero.
- **The agent reads less and gets more right.** A `CLAUDE.md` and an `INDEX.md` tell Claude where things are, so it doesn't crawl the whole vault for every task.
- **Processes and facts don't mix.** Instructions (how to do something) live apart from notes (what is true, or what was decided). Changing a process never rewrites a decision, and the other way around.

## Structure

```
vault/
├─ CLAUDE.md            entry point for Claude: rules and the table of instructions
├─ INDEX.md             map of the vault: what is where, and when to open it
├─ Instructions/        one note per process
├─ Templates/           note templates to copy
├─ Inbox/               loose notes waiting to be filed
├─ Knowledge/           knowledge shared by more than one project
└─ Example Project/     one folder per project, with its own CLAUDE.md and task list
```

Three levels:

1. **Root:** what serves the whole vault.
2. **Project:** one folder per project, each with its own `CLAUDE.md`, a main note and a task note.
3. **Entity:** one note (or one folder, once it has three or more notes) per concrete thing inside a project.

## The rules that make it work

- **Notes are the source of truth.** If a decision only happened in the chat, it doesn't exist: write it down.
- **Never invent facts.** Data comes from the note that owns it. Anything unconfirmed is marked as "verify".
- **Read before you write.** If a human edited a note, keep their version and change only what the task needs.
- **Close the loop.** At the end of every task, update the affected notes without being asked.
- **Rules go where they belong.** A new working rule goes into the matching instruction, not into `CLAUDE.md`.

## How to use it

1. Clone or download this repo and open the folder as a vault in Obsidian.
2. Rename `Example Project/` to your first project and fill in its `CLAUDE.md`.
3. Run Claude Code from the vault root. It reads `CLAUDE.md` first.
4. Drop loose notes into `Inbox/` and ask Claude to "process the inbox".

## Adapting it

- Notes can be in any language. Keep note names unique across the vault: Obsidian resolves `[[links]]` by name.
- Write a new instruction the second time you catch yourself explaining the same process.
- Add a subfolder only when you have three or more notes of the same type.

## About

Made by [Franco Minutti](https://www.linkedin.com/in/franco-minutti-37aab820b), Bubble.io developer.

License: MIT.

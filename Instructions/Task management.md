---
type: instruction
updated: YYYY-MM-DD
tags: [instructions, tasks]
---

# Task management

Tasks live inside the vault, as Markdown checkboxes.

## Where they live

- **One task note per project**, for example [[Tasks Example Project]].
- **Undecided questions** go under "Open decisions" in the project's main note, not in tasks. A decision becomes a task once there is something to do about it.

## Format

```markdown
- [ ] Verb + what + for which note · [[Related note]] · due: YYYY-MM-DD
```

- Starts with a verb and fits in one work session. Bigger than that, split it.
- `due:` only when there is a real commitment.
- Always links the note that holds the context.

## Sections of a task note

| Section | What goes there |
| --- | --- |
| **Now** | In progress. Three at most |
| **Next** | What follows, in order |
| **Later** | Ideas with no date |
| **Waiting** | Blocked on someone or something else |
| **Done** | Closed tasks, with their date |

## Rules for Claude

- When a task is done, check it, add `(done: YYYY-MM-DD)` and move it to **Done**.
- If new work shows up mid-task, add it to **Next** or **Later** and say so in the chat.
- Never delete or reorder someone else's tasks unless asked.

---
type: instruction
updated: YYYY-MM-DD
tags: [instructions, format]
---

# Note format

People read and edit these notes in Obsidian. All of them follow this format.

## Frontmatter

```yaml
---
type: project
status: in progress
updated: YYYY-MM-DD
tags: [project]
---
```

| Field | Required | Values |
| --- | --- | --- |
| `type` | Yes | project, tasks, index, instruction, template, inbox, knowledge (add your own) |
| `updated` | Yes | Date of the last edit, `YYYY-MM-DD` |
| `status` | If the note tracks progress | Depends on the type |
| `tags` | Optional | Lowercase, hyphenated |

## Body

- One `#` heading, equal to the note's name.
- Internal links with `[[Note name]]`; with an alias, `[[Note name|text]]`.
- Callouts for warnings and tips: `> [!warning]`, `> [!tip]`, `> [!todo]`.
- Tables to compare, lists to enumerate, code blocks for anything meant to be copied.
- Unconfirmed data gets `> [!warning] Verify`.

## Keeping notes up to date

When any task is done, the affected notes are updated without being asked:

| What happened | What gets updated |
| --- | --- |
| A decision or a change | The project's main note |
| A task finished | The project's task note |
| A new working rule | The matching instruction |
| A folder added or moved | [[INDEX]] |

Also:

- Change `updated` in every edited note.
- If a human edited a note by hand, keep their version: read before writing, and don't rewrite what didn't change.

# Board policy

The `board-policy` skill as a worktree receives it: lym's policy, then this hub's rules.
lym rewrites this file whole at every heddle write; change an entry with `lym heddle set`, never this file.
`HEDDLE.md` lists every entry shown here by order and source, beside the other files heddle renders here.

## `.claude/skills/board-policy/SKILL.md`

Rendered at every worktree's anchor as the `board-policy` skill, which a session loads by that name.
It shows the file a repository meeting every entry's condition receives; `HEDDLE.md` marks an entry that carries one.

```markdown
---
name: board-policy
description: The policy for keeping the board on the operator's behalf — which `lym board policy` topic to print before filing a note, making or releasing a task, filing a bench or acting on the operator's word, and this hub's own rules after lym's. Used beside `ly:board`, which holds the commands.
---

<!-- rendered by lym heddle: change it with lym heddle set, never by hand -->

# LoomYard's own instructions

## What it covers

What a session keeping the board for the operator writes, and when; the `ly:board` skill holds the board commands.
A rule under "This repository's instructions" at the end of this skill is this hub's own and wins over one above it.

## Autonomy

`lym beam autonomy` prints the worktree's autonomy level and the table of what each level lets the orch decide.
Look the row of a step up in it and act on its cell at the level printed.
A rule that waits for the operator names its row.
For the hub's orch, the cell gives the steps the table gives it, reported where the table says so.
Any other session follows the rules at every level.

## The rules of each step

Each step's rules stand in one text that other sessions and agents read too.
Print it with its command before you take the step, and follow it:

- Filing, writing or curating a note, or writing the labels, waits or body of any entry: `lym board policy notes`.
- Making, promoting, bundling or releasing a task: `lym board policy tasks`,
  and `lym board entry-types` for its recipe, its profile and the tasks it waits on over shared paths.
- Filing a bench, spike, trial or measurement: `lym board policy benches`.
- Acting on the operator's word, or writing down a decision made in chat: `lym board policy operator-word`.
- Taking in the hub repository's issues: `lym board intake rules`.
- Serving a session the prime's `board` status-bar button opened: `lym board policy session`.

# This repository's instructions

## Nicknames

- Read "Sketch" (capital S) as the decision record: the approved record a Discussion writes, stored on the board for a discussed entry.
- Read "Merriam" as webster's long-lived master session, which forks one implementer per batch.
- Read "auto off" as `beam.autonomy` at its `halts` level, and "auto on" as its `full` level.
- Read "full auto" as auto on while the operator is away, the most automatic mode there is; never use it for `full` alone.
- Use every nickname in this list freely with the operator.
- Keep the formal names in code, files, verbs and specs.
```

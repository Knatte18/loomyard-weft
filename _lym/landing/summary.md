# Board: list a project's members, refuse removing one with open members

`lym board list` had no project filter and its `--text` listing no project column, and `get` on a project did not list its members.
No verb answered "what is in this project", and the project's `order` field is no full answer, since membership is set by each entry's `project` field.
This change adds those answers.

## What changes

- `lym board get <project>` adds a `members` key to its envelope.
  `members.open` holds the members not done and `members.done` the done ones, in README order, each as handle, slug, kind and status.
  Both arrays print empty for none, so an empty project reads as empty.
  A `get` on any other kind writes no `members` key.
- `lym board list --project <slug>` keeps only the entries whose `project` field is that slug, open and done, in JSON and in `--text`.
  `--project root` keeps the entries under no project, or whose project names no project on the board.
  A slug that names no project is refused.
  It combines with `--label` (AND).
  The `--text` listing adds the root row only when neither `--label` nor `--project` is given.
- `lym board list` JSON carries each entry's `project`, absent for an entry under no project.
  `--text` shows it as a `project <slug>` column, left out when no listed entry has a project.
- `lym board remove` refuses a project while an entry that is not done names it as its project.
  The refusal names each such member by handle and slug and says how to move it.
  A done member does not hold the removal back and keeps its `project` field.
  An upsert that changes a project's kind away from `project` is judged the same way.
- The `board` skill and the `boardcli` and `boardengine` package docs describe the new flag, column and `members` key.

## Design decisions

- Membership is read from each entry's `project` field, never from the project's `order` field, which is no full answer.
- `Board.ListMembersBrief` is the one membership query, shared by `get` and `list --project`.
  For `root` it counts an entry whose project names no project entry, so a done member of a removed project still shows up there.
- The removal check lives in `checkProjectRules` beside the other project rules, so both the remove and the upsert paths reach it.
  It judges the members the write leaves, not the stored ones.

## To check by hand

- A change of a project's kind by upsert while it has open members: the refusal should name them, as `remove` does.
  The check sits in `checkProjectRules` and is covered by the `boardengine` project tests, but the upsert path has not been run against a real board.
- `lym board get` on a project under a non-root beam, and `list --project root` on a board holding a done member of a removed project, were not run against a real board.

## Merge danger

**Door:** two-way
**Blast radius:** board

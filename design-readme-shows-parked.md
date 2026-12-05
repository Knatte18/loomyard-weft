# The board README shows a parked entry and its reason

`readme-shows-parked` · Task · bug, board

Depends on: [`orch-can-park`](design-orch-can-park.md), [`rename-jacquard-to-arras`](design-rename-jacquard-to-arras.md)

## Seen (operator, 2026-12-05)

Five python tasks carry `parked`, and `lym board list --text` shows it on each row, yet the board README rendered in Bolt shows nothing of it.
Reading the README, a parked task looks like any other draft or released task.

## Idea

The README shows a park on the entry's own row, with its reason, as `list --text` does,
and marks an entry parked by its project with that project's name.

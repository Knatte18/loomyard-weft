# Let the dobby file a recurring task each period

`dobby-recurring-tasks` · Task · enhancement, dobby, board

Depends on: [`fabric-pull-spins-after-rev-list`](design-fabric-pull-spins-after-rev-list.md), [`triage-intake-note-quiet`](design-triage-intake-note-quiet.md), [`all-hubs-view`](design-all-hubs-view.md)

## Seen

The dobby files no task on a schedule; the board-tidy agent runs now and then, but no other upkeep recurs.
`docs/research/harness-gap-survey.md` ranks the gap at about 400 to 600 lines.

## Idea

Let a hub define a recurring task that the dobby files once each period, such as weekly upkeep.
Build the support only: file no recurring task with it (operator, 2026-12-14).

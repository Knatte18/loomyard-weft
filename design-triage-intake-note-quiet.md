# Triage an intake pass notes together once the pass ends

`triage-intake-note-quiet` · Task · enhancement, board, dobby · starting · Worktree-Create

Depends on: [`fabric-pull-spins-after-rev-list`](design-fabric-pull-spins-after-rev-list.md)

## Seen

Under `beam.triage_cadence: immediate` each covered note goes to triage the moment it is filed.
An intake pass over the hub's GitHub issues files one note per issue, so under `immediate` each would be triaged on its own line,
and under `batch` the notes split across lines as the pass runs.
On 2026-12-14 a bug note the intake agent filed at 08:57:53Z, under `batch` with `beam.triage_quiet_min` 5,
reached no triage line in the next 40 minutes: it waited as if a run in flight had filed it.

## Idea

The hub runs `immediate`, so a note the operator, the orch or a run files is triaged at once (operator, 2026-12-14).
The notes an intake pass files are the exception:
they wait until the intake agent concludes, then go to triage together as one line, at once, under every cadence but `off`.
The same holds for a driver run or any other agent that files notes in a burst:
its notes go as one line once it ends.

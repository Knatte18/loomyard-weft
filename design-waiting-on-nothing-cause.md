# Trace why a running run shows waiting on nothing while nothing happens

`waiting-on-nothing-cause` · Task · bug, loom, cli · draft

Depends on: [`stale-overview-help-leftovers`](design-stale-overview-help-leftovers.md)

## Seen

The operator saw runs, such as T11 at Finalize on 2026-11-30, show "waiting on nothing" while nothing visibly happened, and often.
`checklist-waiting-on-nothing` (`cb55e0aa3`) reworded the fallback lines of `checklistWaitLine` in `internal/loomcli/checklist.go`,
but its landing says the cause of the observed case was not traced and the case is not shown fixed.
Its record asked for the line to show what `lym loom status` shows under `waiting`.

## Idea

Trace which state leaves `waitNote` empty for a running run that is waiting, such as a Finalize waiting on the parent lock or a gate slot,
and make the checklist line name that wait, from the same source `lym loom status` reads.

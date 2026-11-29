# Pause lift resumes only the stops the pause caused

The dobby counted any stop a run made while a `lym tender pause` covered it as that pause's hand-back,
so a lift silently resumed awaiting hand-offs, and blocks and failures the pause did not cause.

A lift now resumes a paused stop, or a failed or blocked one marked as a pause refusal.
Awaiting, cancelled and unmarked failed or blocked runs stay stopped.

`lym loom start` and `lym loom resume` now refuse a pause-covered run with the retryable envelope kind `paused`.
That includes a resume line a pause keeps out of a parked driver's pane.

## Design decisions

- The cause is a declared mark, never matched message text.
  `shedengine` gains a closed `RefusalKind` set (`internal/shedengine/refusal.go`) and a `refusal` field on the status.
  Batten's child spawn marks the `paused` envelope kind with `shedengine.RefusalPause`.
- Only the write of a failed step records `refusal`.
  A step's other transition writes, `Goto`, `Relaunch` and `WriteFailedStop` clear it.
  The hand-back rule also accepts a marked blocked status, though no current write produces one.
- A paused stop needs no mark.
- A stored hand-back the new rule rejects is dropped at the lift.
- A failure written without the mark, including one written before this change, stays stopped after a lift.

## To check by hand

- `DobbyRuns` (`internal/battencli/dobbyreads.go`) turns the status's `refusal` field into `RunView.PauseRefusal`.
  Check that the marked and unmarked rows in `internal/battencli/dobbyruns_integration_test.go` pin that read.
- A parked driver whose pane a pause holds is a second refusal route
  (`internal/loomcli/driverresume.go`, emitted from `start.go` and `resume.go`).
  Check that it carries the kind `paused`, so batten marks the stop it leaves.
- Check that the `## Merge danger` call below covers the new status field and the new envelope kind.
- No pause and lift against a live run was exercised by hand.

## Merge danger

**Door:** one-way
**Blast radius:** shed

The `refusal` status field and the `paused` envelope kind are read across builds,
and after a revert an older build keeps a stale `refusal` it does not know when it rewrites a status.

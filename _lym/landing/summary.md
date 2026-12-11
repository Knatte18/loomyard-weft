# Write only the waiter's own fields into run.json

A waiting run handle kept an in-memory `RunState` and saved it whole to `run.json` on each bookkeeping write, without ever re-reading the record.
Other processes change the same record under its lock: a stop sets `Outcome=stopped` and `Interrupted`, a set-aside sets `NoResume`, and the usage-limit hold appends `UsageLimitWaits`.
A whole-record save after any of those reverted it.
For example, a stop from another process followed by a hold notice in the waiting process rewrote the record as running with `Interrupted` false,
so a later start of the role no longer resumed the interrupted session; the same save cleared a set-aside and dropped the other process's usage-limit wait.

## What changes

- `Run.saveState` is replaced by `Run.updateState(change)`, which applies `change` to the record as read under its lock and then to the handle's copy.
  Every field `change` leaves alone keeps what the record holds.
  A failed write leaves both the record and the handle's copy as they were, so callers no longer restore a previous value by hand.
- Every former `saveState` caller now passes its own field change:
  the startup mark, the hold, dialog and edit-loop notice offsets, the API-continue and missing-outputs flags, the prompt offset after skill loading,
  the strand and session fields of the gate-resume relaunch, and the final outcome in `finalize`.
- `typePendingPrompt` read the record outside the lock and saved that copy with a new prompt offset; it now writes the prompt offset alone through `updateState`.
- Attach's `reconstruct` saved the scanned candidate's whole state to record the attaching pid; it now writes the pid alone over the record as it stands.

## Design decisions

- `updateState` also folds in any ended usage-limit wait an earlier failed write left out, and the handle stops holding it once the write succeeds.
  The whole-record save carried those waits through the handle's copy, and this keeps them reaching the record.
- `markStarted` still sets `Started` on the handle's copy when the write fails, as before: the provider is past its startup gates either way, and the startup diagnostics read that copy.
- The handle's copy takes only its own change, not the other process's fields.
  The fix is to stop reverting the record, and adopting another process's stop into a running `Wait` would change how that wait classifies its run.
- `finalize` still writes its terminal outcome over a stop another process recorded, as `Runner.StopStrand` documents; only the other fields now survive.

## Tests

`TestRun_RecordWritesKeepFieldsAnotherProcessWrote` in `internal/shuttleengine/stop_test.go` seeds a running record, has another writer record an interrupted stop, a set-aside and a usage-limit wait, and then runs one handle write per row:
the startup mark, the API-continue and missing-outputs flags, the hold, dialog and edit-loop notices, `finalize`, and attach's pid write.
Each row checks the writer's own field landed and the other writer's outcome, `Interrupted`, `NoResume` and wait are still in the record.
The deferred-prompt and gate-resume relaunch writes go through the same `updateState` and have no row of their own, since reaching them needs a send or a strand launch.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle

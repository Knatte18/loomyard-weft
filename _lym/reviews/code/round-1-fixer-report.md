---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer report, code round 1

## What changed

- **F1** (commit "beamcli: fix F1, F3"):
  `battenshed.StopEpisode` reads the child's state episode from batten's memory record.
  `arbiterHoldsChildStop` takes the stop's start and the arbiter-off time from it when it names the child's state,
  and falls back to the status file's mtime otherwise.
  The two unverified facts: the scratch dir and producer are `shedrun.ScratchDir(prime, slug)` and `battenrecipe.NameRunShed`,
  as `internal/battencli/dobbynotice.go` reads the same record;
  the record is read under its own lock file, as `RespawnCapReached` reads it.
- **F2** (commit "dobbyengine: fix F2"):
  `arbiterHoldsStop` asks only while batten runs and the run is not paused, cancelling or cancelled.
  The doc comment and the `doc.go` bullet say so.
  `TestRunWatch` gains a row for a paused run and one for a stopped batten.
- **F3** (commit "beamcli: fix F1, F3"):
  new `internal/beamcli/dobbyrunwatch_test.go`, `TestArbiterHoldsChildStop`, over a hubforge pair.
  The hubforge pair resolves and reads as eligible.
  The rows use a blocked stop at Plan-Write, which needs no escalation layout, where the review proposed an awaiting one.
- **Self-check** (commit "beamcli: fix stale episode"):
  a verdict recorded after batten's episode began now starts the stop anew.
- `_lym/landing/summary.md` updated for the changes above; `lym loom validate-description` passes.

Red checks, each run through the gate, failed as expected and were restored:

- Memory record ignored: `ARewriteInTheRecordedEpisodeKeepsTheParkMarker` read held.
- Park marker ignored: `AParkMarkerAfterTheStatusEndsTheHold` read held.
- F2 guard without the batten-state and paused conditions:
  `AHeldChildStopOfAPausedRunIsToldAtOnce` and `AHeldChildStopOfAStoppedBattenIsToldAtOnce` posted no line.
- Newer-verdict branch disabled: `AVerdictAfterTheRecordedEpisodeStartsANewStop` read not held.

## Self-check

- fix-consistency, MEDIUM, summary states the old start and arbiter-off behaviour: fixed.
- fix-consistency, LOW, summary omits the F2 narrowing and the new tests: fixed.
- fix-code-correctness, LOW, a same-state record of an earlier stop times a new stop: fixed.
- fix-proposal, MEDIUM, the same case: fixed.
  Batten's own notice still times such a stop from the earlier episode; no finding asks to change it.
- fix-affected-set, MEDIUM, summary not updated for F1: fixed.

## Disputed

## Deferred

## Rulings

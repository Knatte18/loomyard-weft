```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set against its surroundings.

1. **LOW**: `internal/runpusher/run.go` F15 (`readPauseHold` after the guard). Sibling docs still describe a single pause read before the guard.
   - `run.go:74` says `errPauseHolds` "ends an attempt before the guard and the push".
   - `run.go:242-243` says "Each push attempt reads the pause first, then runs the guard, then pushes. A pause holding the push ends the pusher before the guard and the push."
   - `internal/runpusher/doc.go:44` says "Each attempt reads the pause first, then runs the guard, then pushes."
   - Only `attemptPush`'s own doc (`run.go:635`) mentions the second read.

2. **LOW**: `internal/runpusher/run.go` F15, second read placement. A hold seen after a passing guard returns before `clearCheckStop`, so an earlier `CheckStop` survives a check that has now passed.
   - `runpusher/doc.go` says "A guard stop is written as a stop of the check, which holds the next start while a pause of the run stands."
   - `start.go:186` holds a start under a run pause "only while the entry records a stop of the pre-push check".
   - So after the Bolt hold lifts, a pause of the run can still hold the start on a stop the last check no longer reported. This rests on reading the code and docs; I did not run it.

3. **LOW**: F1 now rescues both sides, including one origin could still take. Several twins still say only the tips or branch origin cannot take are rescued:
   - `internal/runpusher/start.go:66`: "pushes that branch's tip to a rescue branch instead".
   - `internal/runpusher/targetreads.go:103`: "pushes the branch's tip to a rescue branch instead".
   - `internal/runpusher/run.go:66` and `doc.go:48`: "The guard pushed the tips origin cannot take".
   - `internal/pushledger/ledger.go:65`: "carry the tips of the target's branches origin cannot take".
   - `internal/fabriclayout/pushtypes.go:56` (`RescueBranchPrefix`): "carries the local tip of a pair's branch that origin cannot take". The `Rescue` type doc just below was reworded, this one was not.
   - `internal/fabricengine/rescue.go:1`: the file header says the same.
   - `internal/fabricengine/snapshotpushowed.go:184`: "pushes the branch's tip".

The other siblings I checked agree with the change: `PATTERN-pair-remote`, `PATTERN-owner-machine`, `loomcli/doc.go`, the `pusher` long help and the change description.

Throwaway repositories created: none.

Tool calls:
- grep for rescue and pause wording across the runpusher, pushledger, loomcli, fabriccore and PATTERN files and docs: my context did not show all the twin sentences.
- grep for pause in `run.go` and a span of `runpusher/doc.go`: my context lacked the package doc and the `Run` doc.

```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens over the amendment, meaning commits 510bd5f26 and d0aa245a4 and how merge a669bcb94 settled its conflicts, each traced against the goal points of the decision record.

**Per change:**
- **C1, d0aa245a4 (`internal/tendercli/cli_test.go`, deleted `stopped_integration_test.go`).** This moves the hub-backed test of the stopped-session notice into `TestPauseAndResume_WriteLiftAndRefuseOverTheHub`. It is forced by a traced change: it is the test of G2 and G3, already settled, put in a new place.
- **C2, merge a669bcb94 (`docs/research/README.md`, `docs/research/area-trial-sandboxes-round-3.md`).** The resolution keeps this branch's revive outcome line from 79617fc3e, which traces to G2 and G3, next to the parent's line about the replaced `lym` binary. It is forced by the merge of a traced change.
- **C3, 510bd5f26 (`internal/cleanupcli/cli.go`, `segments.go`, `cli_test.go`, `cleanup_integration_test.go`).** This makes the temp sweep an injectable `tempSweep`, keeps `Command()` on `sweepUserTemp`, and has the tests pass `sweepNoTemp`. It traces to no decision.

**Per decision (goal points under `## Goal`; the record has no `Added after Discussion` entries):**
- **G1, revive's guard stays as it is.** The settled remainder builds it. No amendment change touches it.
- **G2, the skip output names why and the way out.** Settled remainder; C1 relocates its test and C2 carries its outcome line.
- **G3, revive tells the run's parent through creel.** Settled remainder; C1 relocates its test.
- **G4, revive types nothing new into the pane.** The settled remainder builds it. No amendment change touches it.

No decision is left unbuilt, since the settled remainder carries every goal point and lies outside this round.

**Findings:**

1. **LOW, class `scope`.** Location: `internal/cleanupcli/segments.go:69-91`, `internal/cleanupcli/cli.go:17-23`, `internal/cleanupcli/cleanup_integration_test.go:58-63`.
   - Summary: commit 510bd5f26 changes the cleanup verb's production code and two of its tests, and that traces to no goal point of the decision record, which is only about `lym tender revive` and its skip notice.
   - No traced change forces it. The commit message says the failure came from a directory that another package's test (`TestAnOwnUserRunnerTakesRunsOverThePeerLink`) left in the shared temp root, not from anything this task changed.
   - No `Pattern-Departure:` trailer explains it.
   - Severity is LOW because `Command()` still sweeps the user's temp root (`cli.go:18`) and the temp segment's mapping of the report is unchanged (`segments.go:170-190`).
   - Evidence: `git log` body of 510bd5f26; the decision record's `## Goal`; diff piece `004-internal-cleanupcli.diff`.
   - Fix: either carry the cleanupcli test-hermeticity change as its own task, or keep it and name it in the change description as a change outside the task's subject, made to get the gate green.

No tool calls made; my inherited context held everything this lens needed.

```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I checked the tests of the diff against each behaviour it adds or fixes that broke before or guards something critical.

**Per critical behaviour, the test that pins it:**

1. **The run watch owes no line while the arbiter holds a halted child's stop, and tells the stop once the hold ends.**
   - Pinned by `TestRunWatch/AStopTheArbiterHoldsIsToldOnlyOnceTheHoldEnds` (`internal/dobbyengine/runwatch_test.go:161`).
   - This is the bug that was seen.
2. **A stop the arbiter settles by a resume is never told.**
   - Pinned by `TestRunWatch/AStopTheArbiterSettlesIsNeverTold` (`internal/dobbyengine/runwatch_test.go`, the new row after line 161).
3. **A hold that does not read holds nothing, so the stop is still told.**
   - Pinned by `TestRunWatch/AnArbiterHoldThatDoesNotReadHoldsNothing`.
   - This guards against a lost stop line.
4. **The Go driver posts nothing to the parent after an arbiter resume at an awaiting stop.**
   - Pinned by `TestGoDriver_Settle`, row "an awaiting stop the arbiter settles with a resume tells the parent nothing and the run finishes" (`internal/sheddriver/drive_test.go:658`, `wantNotifies: 0`).
5. **The hold rule itself (`battenshed.StopHold`), now exported.**
   - Still pinned through `TestNotice_EligibleStopHold` (`internal/battenshed/stophold_test.go:35`, package `battenshed`).
   - The diff changes no behaviour of the rule.
6. **The real reader `arbiterHoldsChildStop` gives `StopHold` the right facts:**
   - the status file's write time as `since`;
   - a park marker at or after `since` ending the hold;
   - a blocked or awaiting filter;
   - a pair that does not locate surfacing an error.
   - **None.** No test under `internal/` names `arbiterHoldsChildStop`, `runWatchDeps` or `modTimeIfPresent`.
   - The engine tests fake the seam (`internal/dobbyengine/runwatch_test.go:68`), and `TestNotice_EligibleStopHold` drives batten's own facts, not this reader's.

**Narrow tests:**
- The three new `TestRunWatch` cases are rows of the one existing table test, each a distinct behaviour. No merge is due.
- The rows the diff removes from `TestGoDriver_Settle` pinned delivery paths of the post the diff deletes, so nothing is loosened. No new narrow tests were added.
- The `wantNoNotice` and `orchRecorded` fields stay in use (`drive_test.go:576`, `:1099`).

**Findings:**

- **MEDIUM · design · `internal/beamcli/dobbyrunwatch.go:82` (`arbiterHoldsChildStop`).**
  The real reader of the arbiter's hold has no test, though it is the fix's own logic for the bug that broke before.
  - What it derives and nothing pins:
    - the child status file's modification time as the episode start;
    - the park marker's time, which ends the hold only when at or after that start;
    - the blocked-or-awaiting filter;
    - an error returned for a pair that does not locate.
  - A break here either brings back the seen bug (a line about a held stop reaches the orch) or holds a stop's line until the backstop.
  - Evidence: no `_test.go` under `internal/` references `arbiterHoldsChildStop`, `runWatchDeps` or `modTimeIfPresent` (grep). The only `ArbiterHolds` in tests is the fake at `internal/dobbyengine/runwatch_test.go:68`.
  - Fix: add a test in `internal/beamcli` that drives `arbiterHoldsChildStop` over a pair holding a real awaiting status file, with and without a park marker written after it.
    - Arbiter on and spawns left: held.
    - Park marker newer than the status file: not held.
    - A stale park marker older than the status file still holds.

Tool calls:
- One grep of `internal` test files for `arbiterHoldsChildStop`, `runWatchDeps`, `ArbiterHolds`, `modTimeIfPresent`, `StopHold` and `HoldReading`, plus `stophold_test.go`'s package line. My context showed the production code but not which tests reference these symbols.

I created no throwaway repositories.

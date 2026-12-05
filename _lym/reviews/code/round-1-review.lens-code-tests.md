```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: I checked each critical behaviour the diff adds or changes for a test that would fail if it broke.

**Critical behaviours and the tests that pin them**

1. **A run notice at `full` goes to a piecer, not the orch, and at `halts` no piecer starts.** Pinned by `TestPiecer_RunNotice`, rows `AtHaltsTheNoticeGoesToTheOrchAndNoPiecerStarts` and `ASettledVerdictRecordsThePiecersCallAsABatchedLymSettle` (`internal/dobbyengine/piecer_test.go`, diff 010:110-117).
2. **A settled verdict records a `settle` event with actor `piecer`, class `lym-settle`, delivered batched.** Pinned by `TestPiecer_RunNotice` through the `events` assertion with literal `"settle/piecer/lym-settle/batched"` (010:116, 181).
3. **An escalate, a missed deadline or an unreadable verdict sends the stop's own line on to the orch and records it as a wake.** Pinned by `TestPiecer_RunNotice` rows `AnEscalateSendsTheNoticeOnWithItsQuestion`, `APiecerPastItsDeadlineHandsTheStopOn` and `AVerbTheTableDidNotOpenHandsTheStopOn` (010:118-133). The last row also pins that `readPiecerVerdict` refuses a verb the table did not open.
4. **A stop whose run moved on is dropped at hand-on and never reaches the orch.** Pinned by `TestPiecer_RunNotice` row `AStopWhoseRunMovedOnIsDroppedAfterItsEscalate` (010:135-139).
5. **A stale stop is dropped before a piecer starts.** None. It is not critical: the check re-reads the child in the same tick, and a break only lets a redundant stop through. No finding.
6. **A chase of an operational stall goes to a piecer; no severe post goes while it works; the severe post counts from the hand-on.** Pinned by `TestPiecer_ChaseOfAnUnsettledHalt` (010:188-223).
7. **A halt handed to the orch, an agent's open question and a batten run's own stop never go to a piecer (`piecerTakesStall`).** None. This holds D1's "a stop the arbiter could not settle still goes to the orch, never to the piecer". `TestSevereHalts_StallChase` (`internal/dobbyengine/severe_test.go:289`) drives the halt and question chases at `full`, but it wires no `PiecerDeps`, so `offerPiecer` returns false before `piecerTakesStall` is ever asked. That test would still pass if the exclusion broke. Finding F1 below.
8. **A piecer in flight survives a dobby re-exec through `State.Piecers`.** Pinned in part: `TestPiecer_RunNotice` settles every piecer from the state record on a later tick (010:166-169), and `piecerStep` reads only the record. No separate restart test is needed.
9. **The new settlement rows, `piecer-start` and one per verb, answer `none`/`none`/`lym`/`none`.** Pinned by `TestDecide_ActionRows` (diff 013:73-78), with literal expectations. The rendered rows are held by `TestOverviewAutonomyTable_MatchesTheRenderer` through the overview block the diff updates.
10. **The config defaults `beam.piecer: haiku` and `beam.piecer_timeout_min: 10`.** Pinned by `config_test.go`'s `defaultsWith` (diff 010:51).
11. **Engine parity of the piecer's launch.** Pinned by the `internal/dobbyengine#PiecerSpec` producer row in `internal/shuttleparity/producers_test.go` (diff 012:9, 17-36).

**Loosened checks:** none. `config_test.go` and `stopclass_test.go` only gain fields or rows.

**Tautological expectations:** none. Every expected value is a literal.

**Narrow tests one broad test could hold:** none. `TestPiecer_ChaseOfAnUnsettledHalt` runs on the severe harness with a timed sequence the notice harness of `TestPiecer_RunNotice` cannot drive, so it is not mergeable as a row.

**Findings**

- **F1**
  - severity: MEDIUM
  - class: design
  - location: `internal/dobbyengine/piecer.go` (`piecerTakesStall`, `piecerStallKinds`, diff 009:207-209, 417-419)
  - summary: No test fails if the halt or question chase is given to a piecer. That exclusion keeps a cheap cold agent off a halt the arbiter could not settle and off a question asking for a content call; if it broke, a piecer could resume a run past an open decision and land wrong code.
  - fix: Add a halt-stall row and a question-stall row with `wirePiecer(t, h, AutonomyFull)` to `TestSevereHalts_StallChase` (`internal/dobbyengine/severe_test.go:289`), each asserting no piecer starts and the orch gets the chase line. Alternatively, make `TestPiecer_ChaseOfAnUnsettledHalt` a table with those two rows.
  - evidence: `internal/dobbyengine/severe_test.go:293-303` (halt and question chases at `full`, no piecer wired); diff 009:372 (`offerPiecer` returns false on a nil `Shuttle`).

Tool calls:
1. `grep` of `internal/dobbyengine/severe_test.go` for its test names and its halt and question chase cases. My context did not show which existing tests drive those stalls, or whether they wire a piecer.

I created no throwaway repositories.

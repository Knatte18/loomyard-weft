---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/tackler.go:159
    summary: settleExisting's verdict-on-disk branch stops attempt.StrandGUID, ignoring the in-flight marker's guid that the rest of the function prefers when the marker belongs to this attempt, so a re-run whose attempt record holds an empty or stale guid leaves the tackler's strand live
    fix: "In settleExisting (internal/sheddriver/tackler.go:158-160), choose the guid to stop inside the verdict branch: start from attempt.StrandGUID; call ReadTacklerMarker(c.deps.MarkerPath), and when it returns no error, found is true, marker.Attempt == attempt.Number and marker.StrandGUID is non-empty, use marker.StrandGUID instead. A marker read error falls back to attempt.StrandGUID and must not fail the call, so a verdict on disk still concludes as it does today. Pass that guid to both the StopStrand closure and stopAndConclude's guid argument. Add a row to TestTacklerCall_Rerun (internal/sheddriver/tackler_test.go) that writes the verdict on disk and a TacklerMarker{Attempt: 1, StrandGUID: \"marker-guid\"} like the existing marker rows do, expecting wantAttempt 1 and wantStopped [\"marker-guid\"]. Unverified: that the row fails against the current code; it should, since the current code stops \"old-guid\"."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/tackler.go:194
    summary: The two attach not-found branches (attachAndConclude at tackler.go:193-194 and concludeWait's re-attach at tackler.go:327-329) still read the verdict file through conclude with no stop, so a verdict that lands between the loop's verdict check and the attach is concluded with its strand left standing
    fix: "In attachAndConclude (internal/sheddriver/tackler.go:193-194) replace `return c.conclude(attempt)` with `return c.stopAndConclude(attempt, func() error { return c.deps.Shuttle.StopStrand(guid) }, guid)`, and in concludeWait's re-attach branch (tackler.go:327-329) replace `return c.conclude(attempt)` with `return c.stopAndConclude(attempt, stop, guid)` after first setting `stop = func() error { return c.deps.Shuttle.StopStrand(guid) }` there, so both not-found exits stop the attempt's strand the way every other verdict-reading exit does. StopStrand removes only a removable strand (internal/shuttleengine/stop.go:258-283) and, for a guid with no run record, returns after a reed probe that matches nothing, so a stop where no strand stands changes nothing. Update the TestTacklerCall_Rerun row \"attempt with no live run and no verdict reads hand-back missing\" to expect wantStopped [\"old-guid\"]. Unverified: that no test row other than that one changes its stop expectations."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/sheddriver/tackler_test.go:426
    summary: The diff removes TestTacklerCall_SpawnPath's exact count of run stops (runStops == wantStops) and replaces it with a no-live-strand check, which still catches a strand left open but no longer catches a strand stopped more than once; no commit carries a Loosened-Check trailer for the removal
    fix: "Restore an exact stop count in TestTacklerCall_SpawnPath (internal/sheddriver/tackler_test.go). Give agentFake back a `runStops int` field incremented in agentFakeRun.Stop beside the existing delete from live, and after the live assertion at tackler_test.go:429-431 add a check that `f.fake.runStops + len(f.fake.stoppedGUIDs) == tt.wantStarts`, reporting \"stops = %d; want %d, one per started strand\". Every started row starts one strand and every such call must end it once, and the start-error and refusal rows start none. Keep the live assertion. Unverified: that the new check fails when a verdict path stops twice; it should, since the sum would then be 2 against a wantStarts of 1."
---

### [LOW] settleExisting stops the attempt record's guid, not the marker's

**Location:** `internal/sheddriver/tackler.go:159`

**Issue:** The verdict-on-disk branch runs before the marker is read and always stops `attempt.StrandGUID`.
The rest of `settleExisting` (`tackler.go:165-169`) treats an owned marker's guid as authoritative.
The two differ when the attempt record holds no guid, as after a driver died between `Start` and `recordStartedTackler`, and a later re-attach's `extendDeadline` wrote the marker with the attached run's guid (`tackler.go:318`, `:330-331`, `:376`).
A re-run that then finds the verdict calls `StopStrand("")`, which matches no strand (`stop.go:166-168`, `:274-276`), and the tackler stays open: the bug this task fixes.
The path needs two crashes in a row, so the severity is LOW.

### [LOW] Attach not-found exits conclude a verdict without a stop

**Location:** `internal/sheddriver/tackler.go:194`

**Issue:** The board entry asks that the strand end once the verdict is read.
`attachAndConclude`'s not-found branch (`tackler.go:193-194`) and `concludeWait`'s re-attach not-found branch (`tackler.go:327-329`) still call `conclude` directly.
`conclude` reads the verdict file, so a verdict written in the gap after the loop's check concludes without a stop.
`AttachIfLive` reports not-found for a candidate that is not attachable (`attach.go:200-206`), such as one whose record a Wait already made terminal, while its idle strand may still stand.
The window is narrow, so the severity is LOW.

### [LOW] Exact stop count dropped from the spawn-path test

**Location:** `internal/sheddriver/tackler_test.go:426`

**Issue:** At the review base, `TestTacklerCall_SpawnPath` asserted `f.fake.runStops == tt.wantStops` on every row.
The diff deletes that field and its assertion and asserts only `len(f.fake.live) == 0` (`tackler_test.go:429-431`).
The new check catches a strand left open on every row, verdict and failure alike, but it passes when a path stops a strand twice, which the old count caught on the failure rows.
Commit f87aee563 carries no `Loosened-Check:` trailer, and the summary describes the new check as a replacement rather than a loosening.
A double stop is harmless at shuttle's stop verb, so the severity is LOW.

## Rejected

- No finding on `run.Stop` running after a finished Wait: `Run.Stop` leaves a terminal record unwritten (`stop.go:58-59`; `rundir.go:261` maps `errLeaveRunRecord` to nil) and then removes the strand, so the run's recorded `done` outcome stands and the strand ends, as the summary claims.
- No finding on a failed stop after a verdict going untested: keeping a valid verdict over a failed stop loses no data and corrupts no record, so under the rubric's test economy the single branch needs no test.
- No finding on the doc.go addition: it states the behaviour `stopAndConclude` implements and names no tooling.
- No scope finding: both goal points of the board entry trace to the diff, and every other hunk is a doc or test edit the traced change forces.

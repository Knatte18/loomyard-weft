```yaml
lens: fix-claims
outcome: reported
```

Task: check that the claims the fix added or rewrote hold against the code at this worktree's HEAD.

Two MEDIUM findings and one LOW. The other claims I checked hold.

1. **MEDIUM.** Changed text: the Constraints Fact on `internal/driftengine/checkmain.go`, "Its two callers read the branch point apart".
   - **Summary:** `CheckMainCapture` has four call sites in three packages, not two callers.
   - **Evidence:** the call sites are `internal/driftcli/cli.go:186` (`startMainCapture`), `internal/driftcli/cli.go:323` (`checkMainCapture`), `internal/loomcli/driftwiring.go:156`, and `internal/driftengine/baseline.go:219`. The last is the Drift-Baseline producer, which takes its branch point from the injected `d.BranchPoint` seam (`baseline.go:211`).
   - **What does hold:** there are two branch-point readers, `pairMergeBase` and `gitFacts`.
   - **Wording that would hold:** "Its callers take the branch point from two readers", and the Drift-Baseline seam should be named as fed by `pairMergeBase`.

2. **MEDIUM.** Changed text: D6's clear-paths line, "a clear that fails fails the goto after the move, with the way forward of running the same goto again, which finds the run paused and clears the mark".
   - **Summary:** the clear is defined as happening on "a goto out of a `DependencyAwait` row". A repeated goto starts from the target row, Plan-Write, so as worded it does not clear the mark.
   - **Merged and settled marking:** it also fails on the repeat. It fires only on "a goto from Dependency-Await to Plan-Write".
   - **Evidence:**
     - `shedengine.Goto` writes `CurrentProducer` as `req.Target` before `Admitted` runs (`internal/shedengine/goto.go:145-157`).
     - The only `GotoAdmitted` hook today, `internal/loomcli/gotoresume.go:12`, gets only the target and no source row.
     - The hook must therefore key on the committed park mark being present, not on the row being left.
   - **Result:** as written, the retry leaves a paused run still carrying its park mark, and it reads `Parked` again once unpaused.

3. **LOW.** Changed text: the new Constraints Fact on `internal/driftengine/verbs.go`, "`deferAdmitted` admits `lym drift defer` only at a blocked row: Drift-Await, a Drift-Baseline capture halt, or a defer halt of its listed rows".
   - **Summary:** the list leaves out a case. A blocked listed row is also admitted when drift's scope is on and `CheckBaseline` reports a fault.
   - **Evidence:** `internal/driftengine/verbs.go:85-93`.

**Claims that hold:**
- `shedengine.Goto` refuses a running run before the guard runs: line 117 comes before line 123 in `goto.go`.
- A goto leaves the run paused (`goto.go:147`), and `Admitted` runs after the write (`goto.go:154`).
- `deferAdmitted` keys Drift-Baseline on `CaptureHaltPrefix` (`verbs.go:79`).
- `gitFacts` serves both the detached child and a hand `lym drift capture` (`cli.go:182` and `cli.go:319`).
- `landingshed`'s allowlist holds no drift package (`seam_enforcement_test.go:22-46`), and `internal/driftcli` has no seam test.
- A yield persists nothing (`internal/shedengine/doc.go:20-21`). The respawn reset keys on the status file's mtime (`innerrun.go:444`, `innerrun.go:470`), so the claim that a yield or a park writes no status file holds.
- The dobby has both inputs the fix relies on: its record of spawned passes (`d.flights`) and `RunView.DriverLockHeld`.

Tool calls:
1. grep of `CheckMainCapture` callers, the tail of `landingshed`'s allowlist, two spans of `internal/driftcli/cli.go`, and uses of `CaptureHaltPrefix`. My context showed only part of the allowlist and none of the other three.
2. `internal/driftengine/baseline.go:195-220`, the respawn baseline lines of `innerrun.go`, and `baseline.go`'s branch-point seam. I needed the third caller's branch-point source and how the respawn baseline is defined, neither of which my context held.
3. The Yield lines of `internal/shedengine/doc.go` and the status writes in `shedengine`. I needed to confirm that a yield or a step start writes no status file, which my context did not show.

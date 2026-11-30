---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: design
    location: internal/loomshed/dependencyawait.go#showOverCap
    summary: "The over-cap Stuck is still lost to a crash. showOverCap commits the clear of realign_over_cap and only then returns the Stuck, while shed persists that Stuck after Call returns (internal/shedengine/run.go, step 5). A crash between the clear commit and shed's status write makes shed re-call the row, which finds the record merged with no over-cap reason and routes: on a clean gate with no amendment record it settles, clears ahead_of and is Done, so the parent never sees the report D7 says the Stuck names."
    fix: "In internal/loomshed/dependencyawait.go, stop clearing realign_over_cap in the pass that returns the over-cap Stuck. Add a tolerant key beside it on PlanAheadRecord (internal/loomshed/aheadcheck.go), such as `realign_over_cap_at`, set to the time the over-cap mark in reAlignPlan is written. Add a seam to DependencyAwaitDeps, such as `StuckSince func(row string, since time.Time) (bool, error)`, that reports whether the run's status history holds a Stuck entry of row whose `At` is after since. Wire it in dependencyAwaitDeps in internal/loomcli/aheadwiring.go over the run's shed status file (shedrun.StatusFile), and fill it in internal/testkit/envkit/envkit.go's FullEnv and internal/battencli's intentionallyNil map. In realign, when overCap is set, call StuckSince. When it reports false, return the over-cap Stuck again, keeping the reason; when it reports true, a resume follows a persisted Stuck, so clear the reason in its own p.mark commit and fall through to route. Add a TestDependencyAwait_Call_Stucks row whose first call returns the over-cap Stuck while StuckSince reports false, then whose second call returns the same Stuck rather than Done. Add a TestDependencyAwait_Call_ReAligns row in which StuckSince reports true and the call routes. Unverified: that shed's history entries keep every Stuck of the row unfolded with its `At` (appendOrFold in internal/shedengine was not read), and which run id the loomcli wiring reads the status file under; if a folded entry hides the Stuck, compare the latest entry of the row instead."
prior:
  - id: F1
    status: resolved
    answer: keptRealignedMark keeps the mark only when the committed record holds it and the plan amendment record holds every title; otherwise it clears the mark and step 6 runs again, and two ReAligns rows reach both cases.
  - id: F2
    status: open
    answer: The AlignTip, merged-mark, cancel and failed-clear cases now return the Stuck, but the crash window between the clear commit and shed's status write remains; carried as F1.
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
    answer: The undecodable record case is now a Halt naming the file's removal (the F9 design), and the subtest asserts that.
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
---

### [MEDIUM] The over-cap Stuck is cleared before shed persists it

**Location:** `internal/loomshed/dependencyawait.go#showOverCap`

**Issue:** The round-1 fix keeps the over-cap reason in `realign_over_cap` until a pass returns it.
That pass clears the reason in its own commit (`p.mark(... current.RealignOverCap = "")`) and only then returns `shedengine.Stuck`.
Shed writes the Stuck into the status file after `Call` returns, in one persist (`internal/shedengine/run.go`, steps 5 and 6).
Its comment there says a crash before that persist leaves `current_producer` on the row, so the next step calls the row again.
That call finds `Merged` set and no over-cap reason, so `realign` skips to `route`.
With a clean gate and no plan amendment record, `route` marks the record settled, clears `ahead_of` and returns Done.
The report's proposals are dropped with no human having seen the Stuck, against D7: "Over the cap ... ends the row Stuck for the parent", whose text names the report's path.
With gate findings the call is Stuck instead, but on the findings text, which does not name the report.
Prior F2 named this crash case.
The fix covers the AlignTip error, the merged-mark error, the ended context and the failed clear commit, but not the crash.

## Rejected

- Focus 1 (recording once): this is settled.
  `recordEntries` writes the mark to the working record, and the decision verb's commit carries it with the entries (`recordAheadAlignEntries` adds `PlanAheadRecordRel` to the pathspec).
  A crash before that commit leaves a working mark the committed record lacks, so `keptRealignedMark` clears it and the fixer runs again.
  A crash after the commit keeps the mark, since both records bear it out, so no entry is recorded twice.
  A refusal or error from the recording puts the mark back.
  The verb rolls back its own append when its commit fails (`amendment.afterFailedCommit`).
  A failed `mark` commit leaves only the working record changed, and the next pass either re-checks it against the committed record (realigned) or commits it with the next mark (merged, settled).
  The one remaining gap is the over-cap crash window above.
- Focus 2 (`fillRealignSeams` and `RunAheadAlign`): a missing merge record or task base is returned as the call's error.
  Its text names the record's path and the `lym loom goto --to Plan-Write` way forward, which shed writes to the status's error, and a test reaches it.
  When an attempt record does not decode, `RunAheadAlign` returns a Halt naming that file's removal, and `reAlignPlan` passes it on unchanged.
  The fixer gets `from_tip` = the merge record's `task_base`, the merge base with the local parent taken before the merge (`parentalign.go`), together with the rendered landing commits and the findings file.
  A merge record that does not decode reaches the operator as a bare `landingshed: decode merge record ...` error with no way forward.
  The after-plan row hits it on every resume, because the Realign seam runs before AlignTip, which would write the record anew.
  It would be a LOW finding, so the incremental rule bars raising it this round.
- Focus 3 (tests over real code): every criterion about recording, re-capture, fixer attempts and resume has a test that drives the owning module.
  - Recording: `TestRecordAheadAlignEntries_OverRealHub` and `TestDecisionVerb_AheadAlignLabel`.
  - Re-capture: `TestRecapture_OverRealHub` (detached and in process, with the local parent behind origin), `TestRecapture`, and the `TestCheckMainCapture` and `TestDefer` rows.
  - Fixer attempts: `TestRunAheadAlign`, including the untouched Parent-Align record.
  - Resume and re-entry: `TestDependencyAwait_Call_ReAligns` and `TestDependencyAwait_Call_Stucks`.
  The loomshed fixture is not a stand-in under PATTERN-test-stand-ins.
  The reasons its seams return are values the row passes on uninterpreted.
  The plan amendment record and the plan-ahead record are loomshed's own, written through `loomshed.AppendAmendment` and `UpdatePlanAhead`.
- The Stucks table has no unreadable-snapshot row, although the criterion's list names one.
  That Stuck is Ahead-Check's and keeps its existing tests, so this is no new BLOCKING defect.
- The criteria name Tier1, but the row, loop, parser and cap tests use tier 0.
  PATTERN-test-speed ("lowest that fits") is a listed constraint and wins over the criterion's tier, so this is not a finding.
- `TestDependencyAwait_Call_MergeThatDoesNotRun` was folded into the Stucks table's merge rows.
  The folded rows dropped its assertion that a merge refusal makes no commit and no SetAheadOf call, and no `Loosened-Check:` trailer covers that.
  This was not raised: it is not BLOCKING, and the hunk was settled in round 1.
- `_lym/landing/summary.md`'s "To check" still says no test drives the detached re-capture with the local parent behind origin or the in-process recording's commit.
  The round-1 fixes added `TestRecapture_OverRealHub` and `TestRecordAheadAlignEntries_OverRealHub`, which drive both.
  The summary is outside this round's changes file and the claim is not BLOCKING, so it was not raised.
- Merge danger `two-way` holds.
  The new plan-ahead keys are tolerant JSON, `discussionparser` does not check the `By` label, and nothing is pushed outward.

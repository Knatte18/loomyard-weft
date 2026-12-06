---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/hubreconcile/ensure_integration_test.go#TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove
    summary: "The dropped MidMerge row leaves the shell's use of MergeBlocked in moveBeamDefaultsToPrime unpinned; only the pure primeTakesBeamMove row remains, so breaking the read or the !midMerge guard fails no test and the walk would try a move commit into a mid-merge prime."
    fix: "Put the MidMerge row back as the first entry of the table in TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove: {name: \"MidMerge\", arrange: func(t *testing.T, h *hubforge.Hub, _ string) { markMergeRecord(t, h.PrimeRecords()) }} (markMergeRecord now returns nothing, so call it bare). Restore the test's doc line to open its list with 'a merge in progress'. Unverified: that the restored row fails once the !midMerge guard in beamdefaults.go:59-65 is broken."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/hubreconcile/ensure_integration_test.go#TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater
    summary: "No test fails if a failed run_settings carry stops leaving the build stamp stale in the walk: the diff removed EnsureFailingRunSettingsCarry and its walk, TestWalkOutcome pins only the method and carry_test only carryMovedRunSettings' return value; a stamp written over a failed carry leaves entries holding run_settings every later seed refuses."
    fix: "Restore the removed seam and step. In walk.go: re-add the walkHooks field afterRunSettingsCarrySave func() error with its two doc lines, make carryMovedRunSettings take hooks walkHooks again and pass hooks.afterRunSettingsCarrySave as RewriteEntrySettings' last argument in place of nil, and call it as carryMovedRunSettings(geom.BoardDir, fabricengine.BinaryLabel(), hooks) at walk.go:155. In carry_test.go pass walkHooks{} at both calls. In export_test.go re-add the errors import and EnsureFailingRunSettingsCarry(geom Geometry, opts Options) error returning ensure(geom, opts, walkHooks{afterRunSettingsCarrySave: func() error { return errors.New(\"the carry is made to fail\") }}). In TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater re-add, after assertStamped(t, geom, false, \"after a failed walk\") and before the final Ensure, the removed step: the const old run_settings, the EnsureFailingRunSettingsCarry call, the boardRunSettings == old check and assertStamped(t, geom, false, \"although the carry failed\"); restore its doc lines on the failed carry. Unverified: that the restored step fails once walk.go stops setting outcome.carrySkipped."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/hubreconcile/ensure_integration_test.go:1059
    summary: "Removing TestEnsure_UnpushedHubWideCommit leaves an unpushed hub-wide config commit's replay over a moved upstream, and the walk's stale stamp over a same-file upstream change, with no test; the change description calls it Bolt's own behaviour, but the Bolt replay tests found replay board entries and records pushes only, never a _lym/config commit."
    fix: "Restore TestEnsure_UnpushedHubWideCommit with its helpers (the unpushedHubWide type, arrangeUnpushedHubWide, moveUpstream and the boardkit import) as the diff removed them, placed before refusingSeam. In the ReplayedOverAnUpstreamMovedOnOtherPaths subtest drop the rerun Ensure and its two assertions (commit count and boardSyncs.count == 2), since TestEnsure_StaleWalk's second walk now pins the rerun's sync; arrangeUnpushedHubWide already removes the stamp, so the subtest goes straight to moveUpstream and the walk. Alternatively name an existing test that replays a _lym/config commit over a moved upstream and skips on a same-file change; none was found in internal/boardengine or internal/fabricengine. Unverified: that the trimmed subtest still fails once the replay breaks."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:67
    summary: "The board entry's tier1 target of 5 s is not met: the after runs take 11.73 s and 6.54 s, and the description names the floor as the serial template build in TestEnsure_WithoutANotifierOrAWorkingSeam plus TestEnsure_StaleWalk."
    fix: "Defer to the run's parent, who chooses one: accept the reached 6.54 s and 11.73 s against the 5 s bar, or keep the bar and have the serial test's template build moved off the parallel tests' critical path and TestEnsure_StaleWalk cut further. Unverified: that either candidate reaches 5 s; no candidate was measured."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/hubreconcile/ensure_crossmodule_integration_test.go#TestEnsure_MovesKeysAcrossModules
    summary: "Assertions removed from tests that exist at the base, with no Loosened-Check trailer and no other test holding them: a second walk after cross-module moves lands no board or pair commit; a walk with a refusing worktree seam still stamps the build; a current heddle overview stays out of the walk's board commit."
    fix: "Add a commit to the range whose message carries one Loosened-Check: trailer per dropped assertion, each naming it and the measured cause, the tier1 package times in the change description's Measurements table. For the cross-module case the cheaper repair is folding it back: at the end of TestEnsure_MovesKeysAcrossModules record commitCount of board and pairRecords, removeStamp(t, geom), run hubreconcile.Ensure(geom, hubreconcile.Options{}) and assert both counts unchanged; that one then needs no trailer. Unverified: that the folded assertion fails once a cross-module move stops being idempotent."
  - id: F6
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/hubreconcile/beamdefaults.go:66
    summary: "On a mid-merge prime the merged log line reports uncommitted false for a beam.yaml it never checked, since RecordsFileUncommitted is skipped when midMerge is true."
    fix: "In moveBeamDefaultsToPrime log the uncommitted attribute only when midMerge is false: build the attribute list with worktree, mid_merge and way_forward, append \"uncommitted\", uncommitted only when !midMerge, and pass the list to logger.Info."
---

### [MEDIUM] A mid-merge prime's beam move hold is pinned only as a pure decision

**Location:** `internal/hubreconcile/ensure_integration_test.go#TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove`
**Issue:** The removed `MidMerge` row was the only test that drove `moveBeamDefaultsToPrime` over a prime with a merge record.
`TestPrimeTakesBeamMove` checks the switch, not that the shell reads `f.MergeBlocked()` and skips `RecordsFileUncommitted` (`beamdefaults.go:50-65`).

### [MEDIUM] A failed run_settings carry's stale stamp has no walk-level test

**Location:** `internal/hubreconcile/ensure_integration_test.go#TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater`
**Issue:** `walk.go:154-155` sets `outcome.carrySkipped` from the carry's result.
No remaining test fails if that assignment goes, since `carry_test.go` checks the function's return and `decide_test.go` the method alone.
The account test's stale stamp has another cause, the held prime, so it does not isolate the carry.

### [MEDIUM] The unpushed hub-wide commit's replay lost its only test

**Location:** `internal/hubreconcile/ensure_integration_test.go:1059`
**Issue:** The change description's design note says the replay is Bolt's own behaviour, but the replay tests in `internal/boardengine` cover board entries and records pushes, not a config commit.
A replay that drops the walk's unpushed config commit loses data, and nothing now catches it.

### [MEDIUM] The 5 s tier1 target was missed

**Location:** `_lym/landing/summary.md:67`
**Issue:** The board entry sets "tier1 12 s; target 5 s".
The change description reports 11.73 s and 6.54 s after, under a higher load than the before runs, and says the target was not met.
Whether to accept that floor is the parent's call.

### [LOW] Removed assertions with no trailer and no other holder

**Location:** `internal/hubreconcile/ensure_crossmodule_integration_test.go#TestEnsure_MovesKeysAcrossModules`
**Issue:** `TestEnsure_StaleWalk`'s second walk has no cross-module fixture, `TestEnsure_WithoutANotifierOrAWorkingSeam` now ends stale by design, so its refusing seam no longer shows against a written stamp, and nothing checks the board commit's file list over a current overview.
None of the range's commits carries a `Loosened-Check:` trailer.

### [NIT] The merged hold log reports an unread fact

**Location:** `internal/hubreconcile/beamdefaults.go:66`
**Issue:** `uncommitted` keeps its `false` default when `midMerge` skips the check, so the log claims the prime's `beam.yaml` is clean.

## Rejected

- code-tests F3, `TestMissingAccountLetters` redundant with the tier1 account test: the board entry asks for the package's decisions to be tested as tier0 table rows, and the tier1 test stays for the commit order that only a live hub shows.
- code-tests F5, `TestPlanBeamMove`'s `RefusedAloneStays` row duplicating `beamdefaults_test.go`: the row tests `planBeamMove`'s report rule, the other test the shell's early return without opening the prime; the overlap is one tier0 row.
- code-affected-set F1, `boardengine.RewriteEntrySettings`'s now-dead `afterSave` parameter: F2's fix restores the one non-nil caller, so the parameter stays in use.
- Handler: `reinterpret_test.go`'s `reminderRewrite` as a stand-in for the slack module: no slack reinterpretation exists in production, and the function scripts the reinterpretation function type to test how this package applies one, as the package's existing `fakeRewrite` already does.

Focus notes: the extracted decisions keep the replaced behaviour on every path traced, the failed worktree commit, skipped steps and carries included, bar the NIT log value.
The change description gives two runs per tier on each side, with per-test times from `-v` showing the changed tests ran, and names no tooling in repository documents.
The `two-way` door and the `hubreconcile` blast radius fit a diff that changes one package's code and tests and two research outcome lines.

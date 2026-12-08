```yaml
lens: code-scope
outcome: reported
```

Task: map each change in the diff to the board entry's Expected goal points (code-scope lens).

**Decisions** (the record holds only the board entry's `## Goal`; no `Added after Discussion` entries):
- E1: compare content or hash against the snapshot, and blame the judge only for changes made while it was running, never across an idle wait or before the session opened.
- E2: the guard ignores lym's own config reconcile.
- E3: a goto onto Drift-Recheck takes a fresh snapshot and opens a fresh window.
- E4: a verb accepts the current state of a named path as the new baseline.
- E5: the reconcile and the dobby agree on the retired `beam.autonomy: true`.

**Per change:**
- C1, content against the snapshot's records head → E1. Covers the `Deps.RecordsFileAt` seam, the `recordsBase` fallback, the `recorded == absentHash` added case and the `hashBytes` split in `judgesnapshot.go`, `fabricengine.RecordsFileAt`, its wiring in `loomcli/driftwiring.go`, the doc lines in `driftengine/doc.go`, and the `judgesnapshot_test.go` row `CommittedChangeRestoredToTheSnapshotHeadIsNoChange`.
- C2, reconcile exemption → E2. Covers `RecordsCommit`, `reconciledPaths`, the `uncommitted` test in `recordsExempt`, `Deps.RecordsCommitsSince`, `fabricengine.RecordsCommitsSince`, the `hubreconcile.WorktreeCommitSubjectPrefix` constant (a forced named constant per PATTERN-code-conventions), `recordsCommitsSince` in the wiring, and the three reconcile rows in `judgesnapshot_test.go`.
- C3, modification-time window filter → E1. Covers `judgeAskSpans`, `judgeChanges` and `judgeChange` in `verifywindow.go`, `changedSince` in `verify.go`, `verifywindow_test.go`, and the `verify_test.go` rows changed to expect a pass. The `filelength_test.go` ratchet line and commits 5be9a6b24 and ba4c03abe are forced by C3.
- C4, fresh snapshot on goto → E3. Covers `ReopenJudgeWindow`, `reopenJudgeWindowAfterGoto` and the `gotoAdmitted` change in `loomcli/gotoresume.go`, the `SnapshotLost` doc, and the `verify_test.go` subtest `AGotoOntoTheRowTakesAFreshSnapshotAndWindow`. Pulling `driftRecordsCommit` out of `driftDeps` is forced by C4. Including Drift-Verify as a target goes beyond E3, which names only Drift-Recheck; see the finding below.
- C5, `lym drift amend --accept` → E4. Covers `acceptIntoJudgeSnapshot`, `fileOf`, `record`, the `Accept` form in `AmendRequest.Check`, `Amend` and `admitAmend`, `amendmentKindAccept`, `Amendment.Accepted`, the driftcli flag, help and doc, the way-forward text and the "restored or accepted" wording in `changedSince`, and the `amend_test.go` subtests. `driftengine.JudgeSnapshotDir` and the new `JudgeSnapshotDir` seam in `driftcli` `checkDeps` are forced by C5: `Amend` now reads the snapshot through driftcli's deps, which held no snapshot directory before.

**Per decision:**
- E1: C1 and C3.
- E2: C2.
- E3: C4.
- E4: C5.
- E5: no change. The existing code already makes them agree:
  - `dobbyengine/config.go:360` says a boolean `beam.autonomy` is refused with the level written in its place.
  - `dobbyengine/reinterpret.go:140` maps `"true"` to `beamsetting.AutonomyHalts`.
  - `hubreconcile/reinterpret.go:157` carries that rename into worktrees.

  This bears out the summary's claim, so E5 needs no change and gets no finding.

**Findings:**
1. NIT, `scope`, at `internal/loomcli/gotoresume.go:146`. The goto hook also sets the snapshot aside on a goto onto Drift-Verify, while the board entry's E3 asks this only for Drift-Recheck. The condition is `target != loomshed.NameDriftVerify && target != loomshed.NameDriftRecheck`, and the summary's "Design decisions" admits the widening ("The goto step covers Drift-Verify as well as Drift-Recheck"). It is the same guard over the same session, so the widening is harmless. Fix: either keep it and let the parent confirm it, or limit the check to `loomshed.NameDriftRecheck`.

No other change lacks a trace, and every decision is built.

Tool calls: none. Throwaway repositories created: none.

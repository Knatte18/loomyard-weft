```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

| Behaviour (broke before, or guards run state) | Test that would fail if it broke |
|---|---|
| A records path the snapshot did not record is judged against its content at the snapshot's records head (Case 2: content written back still flagged) | `TestJudgeSnapshot` row `CommittedChangeRestoredToTheSnapshotHeadIsNoChange` (`judgesnapshot_test.go:388`), engine only, behind a fake `RecordsFileAt` |
| Reconcile commits exempt a records path; another commit, or an uncommitted edit, takes the exemption away | `TestJudgeSnapshot` rows `ConfigReconcileCommitIsNoChange`, `PathAnotherCommitChangedBesideTheConfigReconcileIsNamed`, `EditAfterTheConfigReconcileCommitIsNamed` (`judgesnapshot_test.go:400-437`), engine only, behind a fake `RecordsCommitsSince` |
| Real seams behind the exemption and the head read: `fabricengine.RecordsCommitsSince` / `RecordsFileAt` (weft walk, root-relative paths, absent mapped to found=false) and `loomcli.recordsCommitsSince` subject-prefix marking | none |
| Window filter: before open, before the latest clean check, after a halt or an end, inside an idle ask span, the one-second grace, no file to date | `TestJudgeChange` (`verifywindow_test.go:406-470`); flow rows in `TestDriftVerify` (`AChangeDatedBeforeTheSessionOpenedIsNoJudgeEdit`, `AResumedRunsWindowStartsAtTheCheckThatFoundNothing`, `AChangeAfterAJudgeEndedWithoutRulingsIsNoJudgeEdit`, the no-live-chair row) |
| Idle spans read from the judge's own asks | `TestJudgeAskSpans` (`verifywindow_test.go:473-512`) |
| Idle spans fed into the guard through `judgeChanges(d.JudgeParent, …, mark.SpawnID)` (Case 1's 5.5-hour idle wait) | none at flow level; both halves pinned separately |
| A goto sets the snapshot aside, so the next pass takes a fresh one (Case 2's goto failure) | `TestDriftVerify/AGotoOntoTheRowTakesAFreshSnapshotAndWindow` (`verify_test.go:197-218`), engine `ReopenJudgeWindow` only |
| The goto hook: target filter for Drift-Verify/Drift-Recheck, and that `driftRecordsDeps` plus `driftRecordsCommit` is enough for `ReadRecords`/`WriteRecords` | none: `gotoresume_test.go` drives only `hook("Darn-Write")` |
| `--accept` takes a path into the snapshot, records the amendment, and the guard then passes | `TestAmend/accept takes a path's current state…` (`amend_test.go:316`) |
| "restored or accepted since the last check" listing | `TestDriftVerify` resume rows (`verify_test.go:93-97`, `:175`) |

The verify_test rows that changed from asserting a halt to asserting a pass each assert a pass, or the absence of the file in the halt. That is the board entry's Expected behaviour, and each name still states it, so none is a loosened check. The rows checked: no-live-chair, `AChangeDatedBeforeTheSessionOpenedIsNoJudgeEdit`, `AResumedRunsWindowStarts…`, `AChangeAfterAJudgeEndedWithoutRulingsIsNoJudgeEdit` and the c.go resume row. Their expected values are literals, so none is tautological.

**Findings**

1. MEDIUM · design · `internal/loomcli/driftwiring.go:337` (`recordsCommitsSince`) and `internal/fabricengine/checkoutstate.go:65-108`
   No test drives the real reconcile-exemption and head-read seams against a records repository.
   A wrong root for the paths `CommitDetail` returns, a reversed rev-list range, a broken subject-prefix match, or `ErrPathNotAtRevision` not mapped to found=false would bring Case 2 back (a re-halt on the reconcile's commit, or on content written back). Every engine test would still pass, since they all use fakes (`judgesnapshot_test.go:98-106`, `verify_test.go:9-10`).
   Fix: one broad test over a hermetic records repository. It commits a records path with the reconcile subject, `WorktreeCommitSubjectPrefix` + rev, and asserts that the loom seam marks it `ConfigReconcile` with the root-relative path. In the same test it asserts that `RecordsFileAt` returns found=false for an absent path.
   Evidence: my grep found no `_test.go` outside `driftengine` that names `RecordsCommitsSince`, `RecordsFileAt`, `WorktreeCommitSubjectPrefix` or `recordsCommitsSince`.
2. MEDIUM · design · `internal/loomcli/gotoresume.go:145-156`
   Nothing pins the goto hook's reopen. If the target filter breaks, the goto silently keeps the old snapshot, which is Case 2's failure. If the deps lack a seam, every goto onto a drift row fails after its move is written.
   `gotoresume_test.go:39-46` calls the hook only with `Darn-Write`, and `ReopenJudgeWindow` is tested only with the engine fixture's full deps (`verify_test.go:202`, `:213`).
   Fix: add a Drift-Recheck row to `TestGotoAdmitted_SetsAsideInterruptedRuns`, over a worktree whose committed scope record holds an open session. Assert `snapshot_lost` after the hook.
3. LOW · design · `internal/driftengine/verifywindow.go:279-290` (`judgeChanges`)
   No flow test runs an idle ask span through the guard. A break in the glue would bring Case 1 back unseen, for example a nil seat or the wrong spawn id passed: the edit made during the idle wait would halt again. `TestJudgeChange` takes `idle` as an argument, and `TestJudgeAskSpans` stops at the span list.
   Fix: add a row to the existing `TestDriftVerify` guard flow. Record an open judge ask, then edit a file dated inside it, and assert the pass.
4. LOW · consistency · `internal/driftengine/amend_test.go:154`
   The subtest is still named "…refused naming the three flags…". `Check` now names four forms (`amend.go:15`, `amendForms`), so the name no longer says what the test checks.
   Fix: rename it to "…naming every flag…", and assert that `--accept` is among the named forms.
5. LOW · design · `internal/driftengine/amend_test.go:343-363`
   The new refusal table's row `AtABlockedWriterRow` checks row admission, which the existing admission table "an amendment is admitted at a blocked writer row, Drift-Verify and Drift-Recheck only…" (`amend_test.go:383`) already drives per row and form.
   Fix: move that row into the admission table as an Accept form, and keep the session and path-form refusals where they are.

No throwaway repositories created.

Tool calls:
- grep for `_test.go` files naming the new seams, the reconcile prefix and the goto reopen, plus the `amend_test.go` subtest names: the manifest listed the diff's test hunks but not which other test files reach the new wiring, nor the existing subtest names next to the new ones.

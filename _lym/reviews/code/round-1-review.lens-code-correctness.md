```yaml
lens: code-correctness
outcome: reported
```

The code-correctness lens ran every function and branch the diff adds or changes. It found 1 BLOCKING-free set of findings: 3 MEDIUM and 3 LOW, all of class `design`.

**Function and branch cases**

- **`AmendRequest.Check`**
  - Accept together with Restore: refused, since two forms are held. Correct.
  - `Accept: [""]`: counts as a form, then `fileOf` refuses it. Correct.
- **`admitAmend`**
  - Accept at a blocked Darn-Write: refused, naming both drift rows. Correct.
  - Accept at Drift-Expect: the "only --restore" case catches it first. Correct.
- **`Amend` accept branch**
  - Session open, snapshot present, `records:_lym/config/beam.yaml`: the snapshot is updated and the amendment committed. Correct.
  - Records that differ from their commit: the snapshot is written first, then `WriteRecords` refuses. Not correct, see finding 2.
- **`acceptIntoJudgeSnapshot`**
  - No open session: refused. Snapshot gone: refused. Both correct.
  - `code: HEAD moved from "a" to "b"`: accepted as an absent path. Not correct, see finding 1.
  - `code: a.go was changed` (the halt line pasted whole): accepted as an absent path. Not correct, see finding 1.
  - `code:../x`: a path outside the checkout is recorded. Not correct, see finding 4.
  - `scratch:` with an empty `ScratchDir`: refused. Correct.
- **`JudgeSnapshot.record`**
  - Untracked path: its hash is updated, but the snapshot's copy is not. Not correct, see finding 5.
  - Committed-only records path: goes into `Changed`; the next check finds the content equal and names nothing. Correct.
  - Scratch path now absent: deleted from the scratch record. Correct.
- **`Changes` / `reconciledPaths`**
  - Records HEAD unchanged: the reconciled set is empty. Correct.
  - Only a reconcile commit touched the path and it has no uncommitted change: exempt. Correct.
  - Reconcile commit plus another commit on the same path: not exempt. Correct.
  - Reconcile commit, then an uncommitted edit: not exempt. Correct.
  - A merge commit's first-parent diff counts as "other", so the result is conservative. Correct.
- **`recordsBase`**
  - Empty snapshot head: every unrecorded path compares as absent, so a modified tracked path is named "changed", as before. Correct.
  - `RecordsFileAt` fails: the error is propagated and wrapped. Correct.
  - Path absent at the head: compares as absent. Correct.
- **`checkoutChanges`**
  - Committed change written back to the head's content: no change. Correct.
  - New untracked records path absent at the head: named "added" through `recorded == absentHash`. Correct.
  - The code side passes a nil base, so its behaviour is unchanged. Correct.
- **`fabricengine.RecordsCommitsSince` / `RecordsFileAt`**
  - Ancestry is valid: the list is newest first. Correct.
  - Path missing at the revision: found false. Invalid SHA: an error. Both correct.
- **`judgeAskSpans`**
  - Nil seat or empty spawn id: none. Correct.
  - Answered ask with a zero `AnsweredAt`: the span is empty, so nothing is dropped (conservative). Correct.
  - Timed-out ask with a zero `Deadline`: same. Correct.
  - A `ReadParentAsks` failure now fails the whole guard check. It is unwrapped, but acceptable.
- **`judgeChange`**
  - No path, or a stat error: named. Correct.
  - Stamps cut to the second at window start: never earlier than the real start, so no judge edit is lost. Correct.
  - One second of grace at the end: correct.
  - Idle-span bounds are strict: correct.
  - A judge edit whose file is touched again after the halt: dropped. Not correct, see finding 3.
- **`judgeChanges` / `changedSince` / `recordGuardHalt`**
  - Every change dropped: `CheckedAt` moves to now, the halt is cleared, and the pass goes on silently.
  - A change named earlier and now dropped is listed as "restored or accepted" although its content still differs. See finding 6.
- **`ReopenJudgeWindow`**
  - No scope, no open session, or snapshot already lost: no-op. Correct.
  - Open session: one commit sets `SnapshotLost`. Correct.
  - `rec.Mismatch`: returns nil and the goto reports success without setting the snapshot aside. See finding 6.
- **`reopenJudgeWindowAfterGoto` / `gotoAdmitted`**
  - Target other than a drift row: no-op.
  - Deps: `driftRecordsDeps` plus `CommitWithTrailers` cover every seam `ReadRecords` and `WriteRecords` need. Correct.
  - A park-mark error returns before the reopen runs. See finding 6.
- **Snapshot directory naming in `driftcli` vs `loomcli`**
  - `seedSlug` is the identity function, so both wirings name the same directory. Correct.
- **`hubreconcile` constant**
  - Same subject text as before; the weft commit goes through `Fabric.Commit` with the message unchanged. Correct.

**Findings**

1. **MEDIUM, design.** `internal/driftengine/judgesnapshot.go` `acceptIntoJudgeSnapshot` and `fileOf`, evidence at judgesnapshot.go:289-300 (diff 003 lines 289-301).
   - `--accept` takes any text after the label as a path. A moved HEAD (`code: HEAD moved from ...`), a typo, or the halt line pasted whole (`code: a.go was changed`, which the way forward invites with "the path as this message names it") is hashed as an absent file.
   - That absent hash is recorded in `Changed`, the amendment is committed, and the verb succeeds. The resume then re-halts with the same text and "restored or accepted since the last check: none".
   - That is the re-halt loop the task set out to end.
   - It also contradicts the doc's "A moved HEAD cannot be accepted": nothing refuses it.
   - Fix: refuse a spec whose path the current `Changes` does not name, or at least one that is not on disk and not recorded in the snapshot.

2. **MEDIUM, design.** `internal/driftengine/amend.go` `Amend` accept branch, evidence at amend.go:116-120 and recordsguard.go:157-178.
   - The snapshot file is rewritten before `WriteRecords` runs.
   - When the records differ from their commit, `WriteRecords` refuses. When the commit itself fails, `scope.json` already holds the uncommitted amendment.
   - Either way the verb reports failure, yet the accept has taken effect with no amendment recorded. A failed commit also leaves the records mismatched.
   - Fix: refuse on `records.Mismatch` before the snapshot write, or write the snapshot only after the commit succeeds.

3. **MEDIUM, design.** `internal/driftengine/verifywindow.go` `judgeChange`, evidence at verifywindow.go diff 004 lines 333-357 and verify.go `changedSince` lines 707-725.
   - A judge edit made inside the window is dropped for good once any other process later touches the same file: an editor save, a formatter, `touch`, a stash round-trip.
   - The touch can come after the halt, after the judge's end, or during an idle span. The modification time then falls outside the window, so `texts` is empty.
   - `recordGuardHalt` then moves `CheckedAt` to now and clears the halt. The judge's content change passes unseen although the file still differs from the snapshot.
   - The modification time dates the last write, not the change, so a change the judge made while running is lost.
   - Fix: keep naming a path that an earlier halt named until its content matches or is accepted, instead of dropping it again by time.

4. **LOW, design.** `internal/driftengine/judgesnapshot.go` `fileOf`, evidence at judgesnapshot.go diff 003 lines 309-321.
   - `rel` is joined unchecked, so `code:../x` or `records:/abs` records a path outside the checkout.
   - `checkoutChanges` then hashes that path on every check and names "code: ../x was changed" when a file outside the run changes.
   - Fix: refuse a `rel` that leaves its root, using `filepath.IsLocal`.

5. **LOW, design.** `internal/driftengine/judgesnapshot.go` `record`, evidence at judgesnapshot.go diff 003 lines 342-345 and `snapshotCheckout` copy at judgesnapshot.go:146-157.
   - Accepting an untracked path updates its hash but not the snapshot's untracked copy.
   - If that file changes again, the halt's way forward ("restore an untracked path from the snapshot's copy") restores the content from before the accept. The guard still names that content.

6. **LOW, design.** Three silent outcomes:
   - `verify.go` `changedSince` (verify.go:731-738): a change named earlier and now dropped by time is reported under "restored or accepted since the last check" while its content still differs.
   - `ReopenJudgeWindow` (verifywindow.go diff 004 line 372): on `rec.Mismatch` it returns nil, so `lym loom goto --to Drift-Recheck` reports success. After `--restore` and resume, the old snapshot is checked again, which is Case 2's failure.
   - `gotoAdmitted` (gotoresume.go diff 007 lines 134-137): a park-mark error skips the reopen. Its `ErrDecode` way forward is a goto to Ahead-Check, which never reopens the window.

Tool calls:
1. `judgesnapshot.go` `snapshotCheckout` and `lymWrittenRecords`: to check how snapshot maps and copies are recorded and whether the accept's own `scope.json` commit is exempt; my context lacked their bodies.
2. `seedSlug`, the snapshot-dir naming in the drift wiring, and the `JudgeSnapshotDir` users: to check that both wirings name the same directory; my context lacked `seedSlug`.
3. `driftcli/amend.go` RunE: to check that amend hands the engine `checkDeps`, which now carries `JudgeSnapshotDir`; my context lacked the verb body.
4. `fabricengine/commit.go`: to check that `Fabric.Commit` passes the message through unchanged, so the reconcile subject prefix holds on the weft commit.

I created no throwaway repositories.

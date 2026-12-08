---
round: 2
focus:
  - "internal/driftengine/judgesnapshot.go acceptIntoJudgeSnapshot and fileOf: does `lym drift amend --accept` refuse, writing nothing, a spec that names no change the judge guard finds now (a typo, a moved HEAD, the halt line pasted whole such as `code: a.go was changed`) and a path outside the checkout such as `code:../x`?"
  - "internal/driftengine/amend.go Amend, accept form: can the judge snapshot change while the amendment is not committed, either when the records differ from their newest drift-records commit or when the records commit fails? Check the order of the snapshot write against WriteRecords."
  - "internal/fabricengine: does a test over a real hermetic repository drive RecordsCommitsSince (paths weft-root-relative, the range since a head, newest first, the reconcile subject prefix) and RecordsFileAt (old content at a head, found=false for an absent path)?"
  - "internal/loomcli/driftwiring.go recordsCommitsSince: can a records commit whose subject opens with hubreconcile.WorktreeCommitSubjectPrefix exempt a path outside the worktree's config files, such as the decision record or expected.yaml?"
  - "internal/driftengine/verifywindow.go ReopenJudgeWindow and internal/loomcli/gotoresume.go gotoAdmitted: does a `lym loom goto` onto Drift-Recheck or Drift-Verify, over records that differ from their commit or after a park-mark error, report success while the judge's old snapshot stays in force?"
---

Each entry names a site where round 1 found a gating or closely related gap, for a fresh reviewer to settle against the diff as it now stands.

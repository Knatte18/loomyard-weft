---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    location: internal/driftengine/verify.go#changedSince
    summary: "internal/driftengine/verify.go grew from 1377 lines at the review base to 1384, past its PATTERN-file-length ratchet entry of 1374 in cmd/lym/filelength_test.go, so TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet fails"
    fix: "Bar: verify.go at or under 1374 lines (it is 1384 now, so cut at least 10), with its ratchet entry in cmd/lym/filelength_test.go equal to the new count. Verified candidate: move the method `func (p *DriftVerify) changedSince(snapshot JudgeSnapshot, mark SessionMark, returned bool) (string, error)` with its doc comment, verify.go lines 696 to 760 (about 64 lines), unchanged into internal/driftengine/verifywindow.go (package driftengine, 175 lines now, so well under the 1000-line cap), placing it after judgeChange. Add \"slices\" and \"strings\" to verifywindow.go's imports (fmt is already imported there) and drop any import verify.go no longer uses, checking with `go vet ./internal/driftengine`. Extend verifywindow.go's file header to say it also words the guard's halt over the changes the session could have made. Then set the `\"internal/driftengine/verify.go\"` entry of fileLengthRatchet to the file's new line count, as the test's own failure text reports it; never raise the entry. Confirm with `lym gate test ./cmd/lym -- -run TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`."
prior:
  - id: F1
    status: resolved
    answer: "acceptedJudgeSnapshot refuses a spec whose label and path the session's last guard halt did not name as changed, added or deleted. A typo, a moved HEAD (its halt text ends in a quoted SHA, never in ' was changed'), a pasted halt line and code:../x all fail that membership test before anything is written; the refusal table in amend_test.go covers the pasted line and the moved HEAD and asserts no commit and an unchanged snapshot. The rebuttal on filepath.IsLocal holds: no halt text names a path outside its checkout."
  - id: F2
    status: resolved
    answer: Amend refuses over records.Mismatch before reading the snapshot, builds the accepted snapshot in memory, and writes it only after WriteRecords returns nil; a failed records commit returns its error and leaves the snapshot as it was.
  - id: F3
    status: resolved
    answer: broadrecords_test.go drives RecordsCommitsSince and RecordsFileAt over a real pair (newest first, subjects, weft-root paths, old content at the head, found=false for an absent path); driftreconcile_integration_test.go drives the subject-prefix marking over a real records checkout.
  - id: F4
    status: resolved
  - id: F5
    status: resolved
    answer: ReopenJudgeWindow returns ErrRecordsDiffer over differing records and the goto hook wraps it with a way forward that can run (resume to the halt, --restore there, then the goto again). The fixer's reason for the reworded way forward is sound.
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
    answer: recordsCommitsSince now marks a commit as the reconcile's only when every path's directory equals configengine.ConfigDir(location.AnchorRel); hubreconcile commits only filepath.Join(anchorRel, ConfigFileRel(module)) files, all directly in that directory. The decision record and expected.yaml can no longer be exempted.
  - id: F9
    status: resolved
    answer: Both seams are now in DriftVerify's up-front list and the shedrecipe row's; the added lines are part of what pushed verify.go past its ratchet (this round's F1).
  - id: F10
    status: resolved
  - id: F11
    status: resolved
    answer: The new autonomy-fixture row dates a.go ten minutes into a 30-minute ask span and requires Done, so it runs the seat and spawn id through judgeChanges.
  - id: F12
    status: resolved
  - id: F13
    status: resolved
---

### [BLOCKING] verify.go grew past its file-length ratchet entry

**Location:** `internal/driftengine/verify.go#changedSince`

**Issue:** `PATTERN-file-length` lets a file on the ratchet list only shrink, its entry lowered as it does.
At the review base `internal/driftengine/verify.go` held 1377 lines.
Commits `afa82afff` and `556bb5070` cut it to 1374 and lowered the entry in `cmd/lym/filelength_test.go` to match.
The round-1 fix commit `08a45ed9e` then added the two seam checks (F9) and the left-out list (F4), bringing the file to 1384 lines, without cutting anything.
I ran `lym gate test ./cmd/lym -- -run TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` on this tree and it fails:
`internal/driftengine/verify.go: 1384 lines, past its ratchet entry of 1374`.
The file is now longer than at the base, so raising the entry is no fix either.

The rubric leaves a failing test to the verify gate, but the constraints section makes every violation of a listed constraint BLOCKING and says the constraint wins where the two conflict.
I followed the constraint.

## Focus answers

- `--accept` with a typo, a moved HEAD, a pasted halt line such as `code: a.go was changed`, or `code:../x` is refused before anything is written.
  `acceptedJudgeSnapshot` looks each spec up among the paths `haltedPaths` reads from the mark's `GuardHalt`, and a git-listed path is never `../x`.
  Not a defect.
- With `Amend`'s accept form, the snapshot cannot change unless the amendment is committed.
  It refuses on `records.Mismatch` up front, and `writeAcceptedJudgeSnapshot` runs only after `WriteRecords` returns nil.
  The reverse gap remains: the commit lands and the snapshot write then fails.
  That leaves an amendment the snapshot does not reflect, and a second `--accept` recovers from it.
  That is no corruption, so I raised nothing.
- `TestRecordsReadings_ListCommitsSinceARevisionAndReadAPathAtIt` drives both fabricengine readings over a real pair.
  `TestRecordsCommitsSince_MarksOnlyAReconcileCommitOfConfigFiles` drives the subject prefix.
- A commit carrying the reconcile subject by hand no longer exempts the decision record or `expected.yaml`: the config-directory check requires every path to sit directly in the worktree's config directory.
- A goto onto Drift-Verify or Drift-Recheck over differing records now fails with `ErrRecordsDiffer` and a runnable way forward.
  A park-mark error no longer skips the reopen, since the two errors are joined.
  `resumeJudgeSession` clears `CheckedAt`, `GuardHalt` and `EndedAt` when it retakes a set-aside snapshot, so the fresh window is not cut short by the old halt.

## Rejected

- The reconcile exemption still rests on a commit subject, so a session that commits config files by hand under `lym: reconcile config for build` would be exempted, and the package doc does not state this as a bound.
  This round is incremental and this is no BLOCKING defect, so it is not raised.
- The summary says the reconcile and the dobby already agree on the retired `beam.autonomy: true`.
  `dobbyengine/reinterpret.go` maps `true` to `halts`, and so does `hubreconcile`'s per-machine step.
  The claim holds, so the diff needs no change for that expectation.

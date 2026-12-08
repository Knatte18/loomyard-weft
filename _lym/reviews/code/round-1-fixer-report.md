---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed check against snapshot.Changes(d) needs Checkouts, RecordsChangedSince, RecordsCommitsSince and RecordsFileAt in the amend verb's deps, and driftcli's checkDeps wires none of them (internal/driftcli/wiring.go). The reconcile marking those seams need also lives in loomcli alone. The accept is admitted only at a Drift-Verify or Drift-Recheck halt, and the session mark's GuardHalt.Changes holds exactly the texts that halt named. So the accept now refuses a spec whose label and path the last guard halt did not name as changed, added or deleted. That refuses a typo, a moved HEAD and a pasted halt line, and it needs no new wiring. The proposed filepath.IsLocal check in fileOf was not added: a guard halt only names checkout-relative or scratch-relative paths, so the membership check already refuses code:../x or an absolute path, and the IsLocal branch could never be reached."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The refusal on mismatched records is in place as proposed, but the proposed wording's way forward (restore, then the goto again) cannot be carried out. A goto leaves the run paused (internal/shedengine/goto.go:155, :298), and admitAmend refuses lym drift amend at a row that is not blocked. The self-check found this. ReopenJudgeWindow now returns the sentinel ErrRecordsDiffer, and the goto hook words the way forward that works: lym loom resume, whose pass halts on the differing records, then the restore at that halt, then the same goto."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "The plain verify fixture has no parent seat. Once an ask of the spawn is held, parentAgreement adds the parent-agreement entry to the judge's table (verify.go parentAgreement and heldJudgeAsk), and a full pass then needs a parent seat that can post and answer. So the new row runs on the autonomy fixture. Its own flow records the judge's ask, which times out. The row edits a.go dated inside that ask's span, and a resume must still end Done."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Round 1 fixer-report

## Changes

Commits, in order:

- `41494ce42` — F1, F2, F7, F12 (`internal/driftengine/judgesnapshot.go`, `amend.go`, `amend_test.go`).
  - **F1 (fixed differently):** `acceptedJudgeSnapshot` refuses a spec whose `<label>:<path>` the session mark's last guard halt did not name, using `haltedPaths`. The halt texts are now built by `pathChangeText` with named verb constants, so the producer and the parser share one form. The doc line about a moved HEAD now says the spec must name a path the last halt named.
  - **F2:** the accept branch refuses over `records.Mismatch` before it reads the snapshot. The snapshot is computed without being written, and `writeAcceptedJudgeSnapshot` writes it only after `WriteRecords` returns nil.
  - **F7:** `writeAcceptedJudgeSnapshot` refreshes the snapshot's copy of an accepted untracked path, or removes the copy when the path is gone. The existing accept row now asserts the copy is gone.
  - **F12:** the subtest is renamed, and its flags now include `--accept`.
  - **New refusal rows:** over differing records, a pasted halt line and a moved HEAD. Each row also asserts that the snapshot is unchanged.
- `08a45ed9e` — F4, F9, F11 (`verify.go`, `verify_test.go`, `doc.go`, `shedrecipe/entries_drift.go` and its test, `testkit/envkit/envkit.go`, `battencli/wire_seams_test.go`).
  - **F4:** `changedSince` puts an earlier halt text that is still among the changes, but no longer the judge's, under "left out as another process's since the last check". The package doc's modification-time bound names a later write. The resume test now leaves d.go out by time and asserts the exact joined lead.
  - **F9:** `RecordsCommitsSince` and `RecordsFileAt` were added to Drift-Verify's `requireSeams` and to the recipe row's seam list. Three more places in the same set were extended:
    - envkit and the shedrecipe test deps now fill both seams;
    - the shedrecipe table has a nil row for each;
    - batten's `intentionallyNil` now lists both. `TestWire_EverySeamFilled` failed on the branch before this.
  - **F11 (fixed differently):** a new autonomy row: a resume's guard check leaves out a file written while the judge waited on its ask.
- `58445305a` — F5 (`verifywindow.go`, `verify_test.go`): `ReopenJudgeWindow` refuses over records that differ from their commit. The goto test asserts the refusal, restores the records and goes on.
- `06db9ff4c` — F6, F10 (`loomcli/gotoresume.go`, new `gotoresume_integration_test.go`).
  - **F6:** both steps run and their errors are joined.
  - **F10:** a tier 1 hub-pair test asserts that a goto onto Darn-Write keeps the snapshot, and that a goto onto Drift-Recheck sets it aside in the committed scope record. That second goto runs over an undecodable plan-ahead record, which also pins F6.
- `4c16136c6` — F13 (`fabricengine/checkoutstate.go`): `SHA` was dropped and `Subject` documented.
- `17bf3adfa` — F3 (new `fabricengine/broadrecords_test.go`, tier 1; reworked in `dc70fe5b7`, below). The test commits records paths in a pair's weft and asserts three things:
  - `RecordsCommitsSince` lists the commits newest first, with their subjects and weft-root-relative paths;
  - `RecordsFileAt` reads a path's old content at the revision;
  - a path absent at the revision reads as not found.
- `3da97c75c` — F8 (`loomcli/driftwiring.go`, new `driftreconcile_integration_test.go`, tier 1). `ConfigReconcile` now also needs every path of the commit to lie directly in `configengine.ConfigDir(location.AnchorRel)`. That accessor already exists, so no new constant was added. The test covers three commits:
  - a reconcile-subject commit of config files is marked;
  - a reconcile-subject commit of the decision record is not marked;
  - a config edit under another subject is not marked.
- `dc70fe5b7` — repair after the verify gate failed on two guard tests:
  - `TestEngineTests_StayWithinTheBuilderCallCap` found 67 fixture builder calls against a cap of 64. The three came from F3's test, which committed with `gitkit.CommitFile` directly. It now uses the package's shared `commitFile` helper, so it adds no builder call, and its subjects are that helper's `commit <path>`.
  - `TestEnforcement_FabricVocabulary` flagged a bare fabric token in F8's test. The variable and the file comment now name the records checkout.
  - Both guard tests pass, and so do the two tests I changed. F3's test was red-checked again: with the commit range reversed, the list came back empty.
- `2615cc2d7` — fix to F5 from the self-check (`verifywindow.go`, `verify_test.go`, `doc.go`, `loomcli/gotoresume.go`): `ErrRecordsDiffer`, the goto hook's way forward for it, and the package-doc line beside the goto's snapshot reset.

### Red-checks

Each test was run with its covered code broken. It failed as listed below, and passed again once the code was restored.

- **`TestAmend` accept rows:**
  - With the halted-path check disabled, `ForAHaltLinePastedWhole` and `ForAMovedHead` returned `Amend() = nil`.
  - With the mismatch refusal disabled, `OverRecordsThatDifferFromTheirCommit` got the records guard's refusal, which lacks the accept fragments. That fragment was then tightened to "so --accept would record nothing".
  - With the copy refresh skipped, the accept row's copy of u.txt was still there.
- **`TestDriftVerify/.../AResumeNamesWhatStillDiffers...` (F4):** with the left-out branch disabled, d.go was reported as "restored or accepted".
- **`TestDriftVerify/.../a resume's guard check leaves out a file written while the judge waited on its ask` (F11):** with `judgeChanges(nil, ...)` in `changedSince`, the resume halted naming a.go.
- **`TestEntries...` shedrecipe rows (F9):** with the two seams dropped from the recipe list, `VerifyNilRecordsCommitsSince` and `VerifyNilRecordsFileAt` returned `error = nil`.
- **`TestDriftVerify/.../AGotoOntoTheRowTakesAFreshSnapshotAndWindow` (F5):** with the mismatch folded back into the `nil` case, `ReopenJudgeWindow()` returned nil. Checked again after the self-check fix, against `ErrRecordsDiffer`.
- **`TestGotoAdmitted_SetsAsideTheJudgeSnapshotOnADriftCheckRow` (F6, F10):**
  - With the early return on a park-mark error restored, the snapshot stayed (lost false).
  - With the target filter cut to Drift-Verify alone, the snapshot also stayed.
- **`TestRecordsReadings_ListCommitsSinceARevisionAndReadAPathAtIt` (F3):**
  - With the commit range reversed, the list of commits came back empty.
  - With `ErrPathNotAtRevision` no longer mapped to not found, the absent path came back as an error.
- **`TestRecordsCommitsSince_MarksOnlyAReconcileCommitOfConfigFiles` (F8):** with the config-directory condition dropped, the decision-record commit was marked as the reconcile's.

### Gates

`lym gate test`, tier 0, passes on `./internal/driftengine`, `./internal/shedrecipe`, `./internal/battencli`, `./internal/testkit/envkit`, `./internal/loomcli` and `./internal/fabricengine`. The new tier 1 tests pass in `./internal/loomcli` and `./internal/fabricengine`. Comments lint clean against the merge base.

## Self-check

- **fix-code-correctness:** no findings.
- **fix-consistency:**
  - LOW: the goto wrapper's way forward contradicts F5's inner way forward. `fixed-differently`, in `2615cc2d7`: the wrapper now words the one working way forward for `ErrRecordsDiffer`.
  - LOW: the package doc did not mention F5's refusal beside the goto's snapshot reset. `fixed`, in `2615cc2d7`.
- **fix-proposal:** MEDIUM: F5's way forward cannot be carried out, since the goto leaves the run paused and amend is admitted only at a halt. `fixed-differently`, in `2615cc2d7`: the way forward is now resume, then the restore at its halt, then the goto. The same commit fixes both consistency findings, which share this cause.
- **fix-affected-set:** no findings, and no fixes left unchecked.

## Disputed

None.

## Deferred

None.

## Rulings

None.

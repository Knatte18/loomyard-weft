---
dispositions:
  - id: F1
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F1 (D5 still listed the run-level flow): D5's run-level bullet and its continuation line are gone.
  A sentence below the list says the run level has no flow, that every run-level outcome after the spawn is a `webstercore` row, and that the pre-spawn refusals stay in `TestRun_RefusesBeforeSpawn`.
  D2 lists the run level's outcomes after the Master spawn as a family.
- F6 (the bracket flows need barred stand-ins): D5's bracket narrows to begin-batch, `websterengine.RecheckFailedBatch` and accept-audit, and the parent-merge wedge bullet is gone.
  D6's bracket narrows to begin-batch, recover-batch's re-check path and accept-audit, with no record-batch and no secret-path guard.
  A D5 paragraph names each removed step, sends its choices to the D2 rows, and keeps its wiring in `recordbatch_git_test.go`, `recoverbatch_git_test.go` and `parentmerge_test.go` as standing fakes; moving one onto the rig is no new use of its stand-ins.
  D6 names `TestRecordBatchCmd_Envelope` and `TestRecordBatchCmd_SecretPaths` as the homes of record-batch's wiring and the guard.
  The D5 criterion keeps `TestParentMergeBetweenForkCommitAndRecordBatch` with unchanged expected values, and Q4 in the support log follows.
  The review's two unverified facts were read:
  accept-audit reads session transcripts only for a contract-file path (`internal/websterengine/contractevidence.go:167-182`), so D5 bounds the flow to findings that name no contract file;
  the secret-path guard through record-batch sits in `TestRecordBatchCmd_SecretPaths` (`internal/webstercli/secretpaths_test.go:21`), tier1 over `shuttlefake.Engine`.
- F7 (the kept pre-spawn test stands on deleted fakes): D3, D4, the Scope bullet, the fifth criterion and the one-rig criterion exempt what the tests kept as standing fakes build on, `newRunFixture` among them.
- The support log gains a Round 3 section.

No test changed, so no red-check applies.

## Self-check

- fix-way-forward, BLOCKING, and fix-claims 1, MEDIUM, and fix-consistency 1, MEDIUM (merged: the record, recover and parent-merge tests D5 keeps build on `fakeGit`, `fakeIndex` and their own fixture builders, which D3 and D4 still delete): fixed; D3's exemption names their builders (`newRecordFixtureOver`, `newRecoverFixtureOver`, `newBeginFixture`), and D4, Scope and both criteria exempt every test kept as a standing fake.
- fix-claims 2, LOW (`recordbatch_git_test.go` uses the hand-written `recordAudit`, not `shuttlefake`): fixed; D5 says the tests run on `recordAudit` and `shuttlefake`, and D3's stand-in list and the fifth criterion add `recordAudit`.
- fix-consistency 2, MEDIUM (D5 now keeps three flows against the added entry's "D5 keeps its other four flows"): fixed; D5 states it keeps three flows, the wedge leaving on the ground of the added entry 'Round-2 calls'. The added entry itself is the parent's and stays unchanged.
- fix-consistency 3, LOW (D2 lists no row for the prompt or spawn and attach): fixed; D5 sends only the choices D2 lists to rows and calls the prompt's wording no rule (D7).
- fix-consistency 4, LOW (the fifth criterion's closing exemption list missed the new exemption): fixed; it names the standing fakes D3, D5 and D6 keep.
- fix-proposal 1, MEDIUM (the engine's `TestRecordBatch_SecretFileFailsBatch` runs on `fakeGit`, and its rules have no home): fixed; D2 gains record-batch's secret-path outcome as a row family, and D6 sends the guard's choice there.
- fix-proposal 2, LOW (accept-audit's contract-file path has no named home): fixed; D5 names it among the steps in no flow and keeps `TestAcceptPendingAudit_ContractFiles` on `writesEngine` as its standing fake, and D3 and the fifth criterion add `writesEngine`.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

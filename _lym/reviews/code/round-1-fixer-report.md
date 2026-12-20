---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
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
---

# Code review round 1 — fixer report

## Changes

All commits sit on `7787449a9`.
The last gate calls over the changed packages passed tier0 and tier1.

- **F1** (`518e8d607`): two steps in `TestBracketFlow`, one for batches run out of number order and one for a subdirectory pane cwd.
  Red-checked: with the ancestry picks swapped, the accept-audit, `PlanReset(start)` and `PlanReset(last-batch-head)` assertions failed.
  With `suspect.go` resolving relative paths against the worktree root, the subdirectory step's acceptance and blob assertions failed.
- **F2** (`518e8d607`, `5f058bebe`): the reset flow's merge step runs standalone, and the re-check step drives a merge in progress.
  Red-checked: with `refuseMidMerge` removed from `reset.go` and `recheckbatch.go`, both steps failed.
  `5f058bebe` only spells the reset flow's git calls through the rig's new `git` helper.
- **F3** (`518e8d607`, `433336fb1`): a `ClassifyViolation` table step in `TestBracketFlow`; the second commit adds the row for another worktree's `_lym` link.
  Red-checked, one break per rule:
  without the enclosing-worktree skip the nested-worktree row failed;
  with the other-worktree claim dropped and the `_lym` directory out of the run directories, the prime-worktree and pair `_lym` rows failed;
  without the other-worktree `_lym` match the new row failed.
- **F4** (`b735e64de`): a failing-verify step in `TestVerifyGateFlow`, and `ReadVerifyGateReport` in `export_test.go`.
  Red-checked: with a surviving failure passing the gate the step failed, and with cold routing disabled its second arrival failed.
- **F6** (`7628790f3`): `webstercore.StepFabricAccept`, asked by `batchFabricReferenceEvidence`, with rows in `TestAuditRules`.
  Red-checked: without the dirty-tree case, the `DirtyTree` row and the engine's clean-tree accept-audit step failed.
- **F7** (`30faed15e`, `fe7a460b6`): `TestPersistentPreRunE_BatcherSelection` and `TestWebsterCLI_PairSlug` run on `newCLIRig`.
  The first keeps its assertions.
  The second expects the rig's pair slug, with a `Loosened-Check` trailer;
  red-checked: with `originPairSlug` returning "" for a pair, its `PairWorktree` row failed.
- **F8** (`edc3ee33c`): the tented step requires `no broker` in the report-head refusal.
  Red-checked: with the broker check removed, the step failed on the runner's own error.
- **F9** (`fbc1bff0d`, `1cd218923`): the stale test headers, `gitfake_test.go` included.
- **F10** (`63e185f2f`): the inventory row names `runlevel_test.go`.

`518e8d607` also adds `webRig.git` and routes the rig's and the bracket flow's git calls through it.
The new steps otherwise took the package over its cap on fixture builder call sites (169 over 160), and the cap is unchanged.

## Gate repair

The round's verify run failed before any test ran:
the farm on `septim` ran an older `lym` build than this hub, a gap the parent says follows a landing and closes by itself.
No file in the worktree caused it, so no code changed and the head stays `fe7a460b6`.

`lym gate test --gate code-burler-fix --no-carry` then passed on the farm at that head:
tier1 discovered 45424 with 0 failed and 166 skipped, and tier5 discovered 37 with 0 failed and 1 skipped.
The call reports two skipped tests that ran on neither machine, so its verdict does not cover them;
one it names is `TestNextestJUnitContract` in `internal/gatecli`, skipped because `cargo` is not on PATH.
`TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, which that gate call skips, passed on this machine.

An earlier farm run of the same head had one failure,
`TestHoldRecordsWriteLocks/PairRecordsWorktreePresentTakesBothLocks` in `internal/pairteardown`,
on a records write lock that was already held.
This branch changes no file of that package, the test then passed 20 repeats, and the full rerun passed.
It looks intermittent; I did not find its cause.

## Self-check

- fix-code-correctness, LOW, the blob assertion does not hold the engine's `PaneCwd` wiring: disputed.
- fix-code-consistency, LOW, the `gitfake_test.go` header F9 missed: fixed as proposed (`1cd218923`).
- fix-code-consistency, LOW, `TestWebsterCLI_PairSlug` builds its own hub: fixed as proposed (`fe7a460b6`).
- fix-code-consistency, LOW, `resetflow_test.go` keeps the old git spelling: fixed as proposed (`5f058bebe`).
- fix-proposal, LOW, no row reaches another worktree's `_lym` link: fixed as proposed (`433336fb1`).
- fix-proposal, LOW, the blob assertion does not hold the engine's wiring (same as the first line): disputed.

## Disputed

- **Self-check: the blob assertion calls `runplan.SuspectBlobs` with the pane cwd itself.**
  Ground: `premise false`, as a defect of this fix.
  It is true that the call bypasses the callers in `internal/websterengine/batchfail.go:104`.
  It is not true that F1 is left unresolved by that:
  F1's `fix` key states that the untested code is `internal/runplan/suspect.go`,
  and the step fails when that file resolves a relative path wrongly.
  The accept-audit half of the same step goes through the engine's own geometry
  (`internal/websterengine/auditledger.go:150`).

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

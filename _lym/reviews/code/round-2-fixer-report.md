---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Option (a) is carried out: a named module's file that no earlier call made keeps its keys, gets the settings laid under them and stays out of the record of written files. The proposal taken literally was not enough: from the second call on, the keys the step itself had added to that file counted as the other writer's, so a corrected run setting never replaced them and a dropped module kept them. The step now records the keys it added and takes them out before laying again. It also validates the laid file (a refusal stands the row Stuck), and one seam both reads and lays the file, with the merge in battencli."
  - id: F3
    disposition: fixed-differently
    reason: "A resume check that names changes now records the halt time when no judge chair is live. Unlike the proposed change, no time is recorded when the judge's end is already recorded, since that end is earlier and bounds the window; recording the check's time would date changes between them as the judge's and breaks AResumeOverASessionThatNeverReturned. The seat is probed only when the check names changes and the session has not returned, not handed through from settleOpenSession's found branch. The ineffective resumeJudgeSession restamp and reorder are reverted and the direct test case is dropped. The unverified probe cost: Probe over the single-seat judge table only stops orphan advisors, and that table has none."
  - id: F6
    disposition: fixed
---

## Changes

Commits, none pushed:

- `bc2bf9528` F1: seeding keeps the keys of a named module's existing local override.
- `b45d32b26` F3, F6: a guard halt with no judge running ends the window; the kept ask comment and its `doc.go` twin state when reports are rewritten.
- `3b9b352eb` file-length fix: `changeTime` and `recordGuardHalt` moved to `driftengine/verifywindow.go`, the wait-cap helpers to `gatecli/detachwait.go`, with the ratchet entries updated.
- `68a6b1113` self-check, F1: added-keys record, validation of the laid file, a failed write records no file for modules not reached, comment and test header corrections.
- `65476dbbb` self-check, F3 and F6: the halt text and `changedSince` doc say a stopped session; the stale ask-record clause of the `TakeJudgeSnapshot` doc is removed.
- `cebc64af6` comment-only: the record reader's doc in `battenshed/seamchild.go`.
- `4b52941fc` comment-only repair of the gate findings: the comment lines that wrapped mid-sentence or reached 120 characters, in `battencli/runsettings.go`, `battenshed/deps.go`, `battenshed/seamchild.go`, `battenshed/seamchild_test.go` and `driftengine/doc.go`, are rewritten one sentence per line.

`_lym/landing/summary.md` is edited (#378 and #382 sections) and `lym loom validate-description` passes.

Test runs: tier0 over `cmd/lym`, `battencli`, `battenshed`, `driftengine`, `gatecli`, `shedrecipe`, `loomcli` and `testkit/envkit` had no failure; tier1 over `battencli` passed.
After the gate repair, a run with `--guards` over `cmd/lym`, `battencli`, `battenshed` and `driftengine` had no failure, in the tier0 targets and in the tier0 and tier1 guard tests.

One limit of the F1 fix: a key another writer later sets to exactly the value the step had added is treated as the step's own, and the current run setting replaces it.

## Red-checks

Each ran at tier0 on the whole package, failed with its code broken, and passed after the restore.

| Test | Break | Failure |
|---|---|---|
| `TestSeedChild_RunSettings/ACallRunAgainAfterAnInterruption...` (first form) | lay branch disabled | the operator's beam file was overwritten or removed |
| same, after the self-check | earlier additions not passed to the lay seam | beam kept `beam: doc` |
| `TestSeedChild_RunSettings/AnotherWritersFileThatDoesNotValidateIsStuck` | refusal branch disabled | hard error instead of Stuck |
| `TestSeedChild_RunSettings/AFileTheFailedCallNeverWroteStaysAnotherWriters` | failed write keeps every planned module in the record | the other writer's `loom` file was overwritten |
| `TestLayLocalOverride/the file's key wins...` (first form) | merge arguments swapped | got `max_bounces` 2, want 5 |
| `TestLayLocalOverride/a key added earlier gives way...` | earlier additions not stripped | the old `review_ask_parent: true` stayed |
| `TestLayLocalOverride/a key the file already holds alike...` | added part taken as the whole document | `max_bounces` reported as added |
| `TestLayLocalOverride/a file the module refuses` | validation error ignored | error nil |
| drift resume row `NoLiveChair...` | window never ended by a dead chair | the change read as inside the judge session's window |
| drift `AResumeNamesWhatStillDiffers...` | halt text back to "returned" | reason mismatch |

## Self-check

| Lens | # | Severity | Finding | Disposition |
|---|---|---|---|---|
| fix-consistency | 1 | LOW | halt text and `changedSince` doc say "returned" | fixed |
| fix-consistency | 2 | LOW | record and kept-file comment twins | fixed |
| fix-consistency | 3 | LOW | `runsettings_test.go` header | fixed |
| fix-affected-set | 1 | LOW | stale ask-record clause in `TakeJudgeSnapshot` doc | fixed |
| fix-affected-set | 2 | LOW | halt text says "returned" | fixed |
| fix-code-correctness | 1 | LOW | laid file not re-validated | fixed |
| fix-code-correctness | 2 | LOW | halt text says "returned" | fixed |
| fix-code-correctness | 3 | LOW | partly failed write loop claims unwritten files | fixed |
| fix-proposal | 1 | MEDIUM | the step's own added keys count as another writer's on a later call | fixed |
| fix-proposal | 2 | LOW | partly failed write loop claims unwritten files | fixed |
| fix-proposal | 3 | LOW | open maps and whole entries do not gain keys | fixed (stated in the docs and change description) |
| fix-proposal | 4 | LOW | halt wording at the new halt | fixed |

Every lens returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.

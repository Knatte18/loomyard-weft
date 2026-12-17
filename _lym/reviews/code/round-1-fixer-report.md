---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The code and docs change as proposed. Only one of the two proposed `TestEnd` rows is new (a loop under a second owner): the unregistered descendant is already pid 11 of the row `a recorded leader ends with one group signal`, whose expected notices now include it."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Code review, round 1: fixer report

## Changes

- **F1, F8** (`internal/runproc`): an end writes a notice for every process it is about to signal and every record it ends,
  under the ended owner and under each other owner whose live record holds the same pid and start time.
  It removes, once the process is gone, the notices of processes with no record under the ended owner.
  The package doc's account of `End` reads in order again, and `_lym/landing/summary.md` says descendants get a notice.
- **F2** (`internal/sheddriver`, driver and guide stencils): `Stop` decodes `deliberate_stop`, and `decideDrive` hands such a stop back.
  The deliberate way forward says lym ended the loop on purpose.
  The binary-watch conditions in both stencils exclude the flag too.
  The unverified fact: a status-built `Stop` can reach `decideDrive`, through the moved-run branch of `recheck` in `drive.go`.
  It carries no kind, so for a failed status the no-kind row hands it back before any re-step.
- **F3**: the teardown's mark stops with `loop-ended-by-lym`.
- **F4** (`internal/shedverbs` integration tests): two subtests over one set-up, the new one ending the loop with `runproc.End`.
  Both unverified facts hold: the import compiles without a cycle, and the new row fails when the notice is not written.
- **F5**: the early-exit stop reads the loop log's mark. No test added.
- **F6** (`internal/reportengine`): a deliberate stop has no failure class. No test added.
- **F7**: `**Blast radius:**` is `runs`; `lym loom validate-description` passes.
- **F9**: the fixture carries the outside-sender clause.
- A later commit gofmt-formats two lines of the F2 and F3 changes.

### Red checks

Each was run against temporarily broken code and restored.

- `TestEnd`: without the cross-owner write, the second-owner row reported no notice under it.
  Without the removal, the rows with descendants reported notices left behind.
  Without the member notices, `a recorded leader ends with one group signal` got `[10]` for `[10 11]`.
- `TestDecideDrive`, deliberate row: without the new case it got `hand-over`.
- `TestParseDriveStop`, interrupted row: without the decode it failed on the decoded `Stop`.
- `TestUntilStop_DeadLoopStopsLoopExited`:
  the teardown subtests failed without the teardown cause, and again without the teardown's way forward.
  The deliberate subtest failed without the deliberate way forward.
  `LoopExitMarksAndStderr_OnlyTheDeadLoopsLines` failed when only the first mark was copied.
- `TestLoopIntegration_ChildTreeDiesWithLoop` (tier 1): with no notice written for its owner,
  the lym-end subtest got `loop-exited` and an outside sender; the other subtest passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `deliberate_stop` missing from the loom status spec: fixed; the spec has a section for the key.
- fix-code-consistency, LOW, the teardown stop's way forward asked for a re-run that steps nothing: fixed;
  the teardown stop has a way forward of its own.
- fix-proposal, MEDIUM, ending a dobby now parks the batten runs below it: deferred, see below.
- fix-proposal, LOW, a busy stop carried `deliberate_stop`, so the stencil's sentence covered it: fixed in code;
  a busy stop no longer carries the key.

## Disputed

None.

## Deferred

- **Self-check finding (fix-proposal, MEDIUM): a loop signalled by the end of a dobby is classed deliberate.**
  `stopBeamDobby` (`internal/loomcli/pawlwiring.go`) and the orch bring-down end the dobby role alone,
  and that end reaches the batten loops running below the dobby.
  With the descendant notice such a loop stops as `loop-ended-by-lym`, and its driver hands the run back.
  Before this round it stopped as `loop-exited`, which the re-invoke policy re-steps.
  The pawl restarts the dobby after a refused landing (`refuse` in `internal/pawlengine/beamawait.go`),
  so a member run still going under that dobby would then wait for a resume.
  This is read from the code, not driven.
  **What closes it:** the parent records whether a loop that lym signals only as collateral of ending one part of a run
  counts as one lym meant to end.
  If it does, nothing changes.
  If not, the notice must say that the signalled loop was not itself the end's target,
  and such a stop keeps the cause `loop-exited` while its mark still names the sender.

## Rulings

None.

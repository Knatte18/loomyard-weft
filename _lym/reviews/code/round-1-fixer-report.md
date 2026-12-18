---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The test drives the wired endDobby against a live registered stand-in dobby, which reads its own end notice. It registers no process below it, because ReadOwnEndNotice reads only the caller's own notice, and runproc's end tests already pin the mark on the loop below a dobby."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F1 (e4c9c5328): `pattern/PATTERN-child-processes.md` lists `SuspendRole` among the allowed ends and says what it marks.
- F3 (ed098440c): `contracts/specs/loom-status-spec.md` narrows `deliberate_stop` and adds the `resume_stop` section.
- F7 (55cc20875): `internal/orchcli/doc.go` names the end function of each role.
- F6 (6e30e858a): `internal/orchcli/stop.go`, `internal/orchcli/cli.go` and the change description qualify the resume claims.
- F2 (c48f35758): a `resume_stop` stop re-steps with no cap.
  Its settle record carries a new `resume_stop` field, which `repairCount` skips.
  A field was chosen over a new settle action, since `RestepRecorded` and `CountAtRow` read the `restep` action.
  The change description and `internal/sheddriver/doc.go` say the same.
  - Red-check: with the field left unset in `drive.go`, the new `TestGoDriver_Settle` row failed, handing back at the plain interrupted stop.
  - Red-check: with the cap restored in `decideDrive`, the changed `TestDecideDrive` row failed with `hand-back`.
- F4 (464db7a7c): new `internal/orchcli/enddobby_integration_test.go`, with the helper's entry in `TestMain`.
  - Red-check: with `endDobby` back on `EndRole`, it failed with `the end notice of the dobby resumes = false`.
- Self-check, F2 (acf66cb71): a resume stop whose envelope cannot be written prints with no `resume_stop`.
  - Red-check: with the strip removed, the new subtest of `TestUntilStop_DeadLoopStopsLoopExited` failed on `resume_stop present true`.
- Self-check, F6 (0daee903a): the `internal/runproc` comments no longer say a cancel never marks a resume.
- Self-check, F2 (e41fe7df4): `lastRestepAt` skips resume re-steps.
  - Red-check: with the filter removed, the changed wake row of `TestGoDriver_Settle` failed, handing back at the tackler.

## Self-check

- fix-code-correctness, LOW, uncapped re-step over a dead loop that cannot be retired: fixed-differently. The fork proposed no change; the envelope is stripped on the failed write, and the driver's rule stays uncapped.
- fix-code-consistency, LOW, `internal/runproc` comments still excluding a cancel: fixed.
- fix-proposal, LOW, `lastRestepAt` still counting resume re-steps: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings

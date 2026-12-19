---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Code review round 1: fixer report

## Changes

- **F1** (`gate_pending_test.go`): `TestGatePending_RejectAfterPendingRepromptsOnce` now asserts that the sent re-prompt names the findings file and holds no newline.
  Red-checked by dropping the path from `gateRepromptText`: the new assertion failed with `re-prompt = "Gate findings recorded — read it, ..."`.
  With a newline added to the text as well, the test failed earlier, with no `SendText` call at all, so the newline half of the assertion was never reached.
- **F2** (`codexengine/hookcmd_test.go`): `creelCases` writes its stand-in `lym` once, before the rows.
  `pythonGuardCases` had the same per-row write, so it now shares one stand-in too, told its log path and exit code through the environment.
  Assertions are unchanged, so no red-check.
- **F3**: an empty commit states the after figures of the final tree (`d23d0ad40`), with call id, host and start time.
  An earlier figures commit, `b86791d3b`, went stale with the self-check's edits, and the later commit says it replaces it.
  The before figures are the ones `92c7af0ce` states.
- **F5** (`flow_test.go`): the trust-prompt row starts pending, captures `""` then the gate text, and wants that gate text dismissed.
  Red-checked by passing `""` to `TrustDismissSequence`: `TrustDismissCaptures() = [""]`.
- **F6** (`shuttle-reed.md`): the two line-builder rows cite `lines_test.go` and `fixture_test.go`.
  Every test file they already listed still writes inline lines.
- **F7** (`fakes_test.go` and callers): `fakeEngine` gains `ParseEventsFailOn` and `TrustDismissInputs`; the dialog and edit-loop tests use `fakeReed`'s `CaptureQueue` and `CaptureErr`.
  The four wrapper types are gone.
  Assertions are unchanged, so no red-check.
- **F8** (`flow_test.go`, `fixture_test.go`): a `withDetachedPane` fixture option builds the fork rows' runner through `NewDetachedRunner`, and the rows expect the passed directory.
  Red-checked by auditing at `anchorPath`: `TestSessionFlow_StartSendWaitReadStop/ForkRunAttachesTheAudit` failed on the workdir.

## Verification

- The last gate over `./internal/shuttleengine` and `./internal/shuttleengine/claudeengine` passed with `--guards`, tier0 and tier1, on this machine.
  `codexengine` passed the same way in the earlier gate, and has not changed since.
- The final tier1 run over the four packages passed: 3555 passed, 0 failed, 1 skipped.
- The farm refused one gate step while its `lym` build was being replaced, so the rerun used `--host local`.

## Self-check

- fix-code-correctness, LOW, the `fixture` doc comment is false for a detached fixture: fixed.
- fix-proposal, LOW, the same `fixture` doc comment: fixed, merged with the above.
- fix-code-consistency, LOW, `claudeengine/hookcmd_integration_test.go` still writes stubs inside parallel rows: fixed.
  The turn hook stubs, the python rows' stub and the failing `date` stub are now written once, before the test goes parallel.
  Assertions are unchanged, so no red-check.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

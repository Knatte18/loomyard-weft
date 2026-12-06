---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The review's fix applied only if the planHoldWrite entry stayed. F1 removed the function and its allowlist entry, so the doc comment needs no third kind and was left as it was."
---

## Changes

- `08a981788` — F1, F2: removed `planHoldWrite` from `internal/boardengine/ownerplan.go` and inlined its body into `WriteHold`'s write closure in `holdwrite.go` (added the `slices` import).
  Deleted the `WriteHold` subtest of `TestHoldSetterPlans` in `ownerplan_test.go` with the `theirs` and `theirFix` locals only it used, and updated that test's doc comment.
  Removed the `internal/boardengine.planHoldWrite` entry from `testOnlyCodeAllowed` in `cmd/lym/testonlycode_linux_test.go`.
- `b9fc2f42e` — F1 (self-check finding): `TestHoldWrites` in `holdwrite_integration_test.go` now asserts that `WriteHold` over another machine's hold writes nothing, returns that hold in `Standing`, and leaves origin's head unchanged.
  The deleted table was the only test of that branch.
- Red-check: `TestHoldWrites/AnAdoptItsFixItsClearAndAPlainHoldEachLandOnOriginBeforeTheyReturn` failed with the `!sameMachine` branch disabled (`Wrote:false Standing:<nil>` against the wanted standing hold), and passed again once restored.
  `git diff` was empty after the restore.
- Checks run: `go vet` on `internal/boardengine` and `cmd/lym`, tier0 on `internal/boardengine`, and the tier1 `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` guard, all passing.
  `lym loom lint-comments` reported no findings.

## Self-check

- fix-consistency: returned a report, no findings.
- fix-code-correctness: returned a report, no findings.
- fix-affected-set: returned a report, no findings.
- fix-proposal, MEDIUM: removing the table left WriteHold's other-machine branch untested.
  Fixed with the assertion in `b9fc2f42e`.
  The former-name registry row and the append-beside-another-kind row were not re-added: they are corners of the same decision with no data-loss path, and the flow test keeps the append and repeat cases.

## Disputed

None.

## Deferred

None.

## Rulings

None.

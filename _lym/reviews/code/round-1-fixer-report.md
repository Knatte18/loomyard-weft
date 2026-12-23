---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed condition, any non-zero exit with no results file, would hand a crashed, resource-starved or guard-killed runner to a fixer. `failedWithoutResults` is set only when `failedOfItsOwn` holds: non-zero exit, no crash signal, no shortage marker in the log, no guard, process-cap or memory-cap stop."
  - id: F2
    disposition: fixed-differently
    reason: "The proposed rule, every failure must hold a marker or be killed, judges a real shortage as a failure when the runtime's dump is attributed to the running test and never reaches the package's lines. Only a failed build or vet step with no marker blocks the farm fault, through the new `runFailure.build`."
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
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

## Changes

- F1 (fixed differently): `farmattempt.go` sets `failedWithoutResults`, and `faultedOnFarm` returns false for it.
  `docs/gate-farm.md`, `farmdoc.go` and the change description name the exception.
- F2 (fixed differently): a shortage beside a failed build that holds no marker is no farm fault.
- F3: `goCacheFaultPattern` also matches `<name>.cgo1.go` in a build's work directory.
- F4: a slice-pressure stop on a farm host is a farm fault.
  The failed-run label now reads "a farm fault in its rerun", since the first attempt may have given a crash or a shortage.
- F5: `closeHalted` prints the farm fault line after any halt of an uncancelled call.
  The fact named unverified holds: no test asserted that no line follows a halt of another kind.
- F6: `mendCaches` runs both drops and joins their errors, and no text claims the drop succeeded.
- F7: `needsPeer` judges a guard step, built as its run builds it.
- F9, F10, F11, F12, F13, F14: the named docs, help text and comments, and the sibling cause lists in `websterengine` and `landingshed`.
- F15: the change description's door is `one-way`.
  `lym loom validate-description` passes.

Tests, each row red-checked by breaking the code it covers:

- `TestFarmRerunCauseAndFault` (was `TestFarmRerunCause`) also asserts `faultedOnFarm` per row.
  The rows for the slice-pressure fault, the failed command with no results file and the shortage beside a failed build
  failed with their conditions removed.
  The row for a package that failed as it ran failed with the `build` condition removed.
- `TestPlacement/ACallWhoseLaterGuardStepNoPeerTakesHaltsBeforeItsFirstRun` failed with guard steps skipped.
- `TestRunSession/AnEmptyTranslatedGoFileDropsTheEntriesOfTheEmptyObject` failed with the old pattern.
- The two junit rows of `TestRunFarmAttemptJudgesOnTheCallersSide` failed with `failedOfItsOwn` broken.
- `TestCounters`, the build-failure row, failed with `build` not set.
- `TestFailedRunLabel/NoFarmVerdictTwice` failed with the label altered.

Gates: `lym gate test --guards` over the changed packages passed, and `--tier 1` over `internal/gatecli` and `lymnet/farmserve` passed.
The comment lint passes.

## Self-check

- fix-code-correctness, MEDIUM (a shortage dump attributed to a test reads as a judged failure): fixed differently, as F2 above.
  The test2json attribution it rests on was not run;
  the narrower rule holds either way.
- fix-code-correctness, LOW (the failed-run label after the F4 widening): fixed.
- fix-code-consistency, LOW (three cause lists without the farm fault): fixed.
- fix-code-consistency, LOW (the transient halt kinds in `landingshed/doc.go`): fixed.
  `gateHaltKind` maps a farm fault to `HaltNoFailingRun`.
- fix-code-consistency, LOW (two texts still claim the farm dropped the entries): fixed.
- fix-proposal, MEDIUM (a farm-caused exit with no results file is judged): fixed, as F1 above.
- fix-proposal, LOW (the failed-run label after the F4 widening): fixed, merged with the correctness finding.

## Disputed

## Deferred

## Handed to the parent

## Rulings

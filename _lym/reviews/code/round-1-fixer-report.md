---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed wording, the slot poll of every call, states more than the code does: only the test verb's request takes seams.slotPoll (internal/gatecli/cli.go:122), while the request red-first builds (internal/gatecli/redfirst.go:118) sets none. The comment says the slot poll of a `test` call instead, in cli.go and in the detachSeams type comment that carried the same wording."
---

# Fixer report — code review, round 1

## Changes

- **F1** (`internal/gatecli/run_test.go`, row `ACrashAloneClosesWithTheRunnerCrashLine`): `wantClosing` is now the literal closing line.
  Red-checked: with the wording of `RunnerCrashLine` altered in `internal/gateslot/runlog.go`, `TestCallFailures_NameTheFailedRunsAndKeepTheFirstFailuresCode/ACrashAloneClosesWithTheRunnerCrashLine` ran under tier 0 and failed at `internal/gatecli/run_test.go:129`.
  The break was restored, `git diff` showed only the test change, and the test passed.
  Commit `7afd02985`.
- **F2** (`internal/gatecli/cli.go`, `newCommand` doc comment; `internal/gatecli/detachfront.go`, `detachSeams` type comment): both name the slot poll of a `test` call.
  This differs from the proposed wording, as the disposition says.
  Commits `e4199420d` (the proposed wording) and `f6a447fc7` (the correction from the self-check).

The tier 0 run of `./internal/gatecli` passed after the last change.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-consistency, MEDIUM, the "every call" wording in `cli.go` and `detachfront.go` overstates which calls take the seam: fixed as proposed (`f6a447fc7`).
- fix-affected-set, MEDIUM, the same defect, merged with the one above: fixed as proposed (`f6a447fc7`).

## Disputed

## Deferred

## Rulings

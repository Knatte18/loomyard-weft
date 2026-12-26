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
  - id: F5
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1 and F5, `internal/hubview/run.go`, commit `ea398d01e`.
  `listenForMode` serves on `Options.Inherited` only when it is on the previous port for the mode, and otherwise logs, closes it and opens a port.
  `beforeExec` closes the duplicate when setting `LYM_VIEW_LISTENER` fails.
  The comments of `listenForMode` and `Options.Inherited` say the new rule.
  No test added, as F1 proposes.
- F2 and F3, `internal/hubview/run_test.go`, commit `45188548b`.
  The re-exec subtest asserts the exact set of variables set at the exec, and holds the ports with `newHeldPorts` on Windows.
  F2 red check: with an extra `Setenv("LYM_VIEW_EXTRA", ...)` in `beforeExec`, `TestRun/AReexecHandsOnThePortAndIdentityAndAFailedOneEndsTheServer` failed in tier0 on the new assertion.
  The break was restored before the commit.
  F3 changes no assertion.
  `GOOS=windows go vet ./internal/hubview` passes; the Windows branch was not run.
- F4, `internal/hubview/actions.go`, commit `cbbb735f5`.
  `ListenerEnv` is in `sessionEnvNames`.

Each commit followed a passing `lym gate test --guards ./internal/hubview`.

`Run` in `run.go` was over 60 lines before this round and is left whole:
the change is inside its `beforeExec` closure, which shares `listener`, `record` and `closeKept` with the rest of the lifecycle.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings

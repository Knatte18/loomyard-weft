---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer report — code review, round 1

## Changes

All three are in `internal/dobbyengine/loop_test.go#TestRun_FreshStartRespawnsTheChildOfACutRun`, commit 091b666a2.
`lym gate test --guards ./internal/dobbyengine` passed before the commit.

- **F2:** the `SpawnPass` stub records the error `row.Call` returns, and the test asserts it is nil after the run.
  Red-checked: with the post-spawn `if !found` in `internal/battenshed/innerrun.go` inverted, the test failed on this assertion alone
  (`Run-Shed row Call() = ... spawn inner shed run returned success but no status file was found; want nil`).
  The break was restored before the commit.
- **F3:** the cut pass's marker now holds `os.Getpid()+1`.
- **F4:** removed the `DriverAlive` stub.

## Self-check

No fork reported a finding.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

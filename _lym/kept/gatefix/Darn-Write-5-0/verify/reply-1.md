Fixed:

- Every comment the report listed in `internal/boardcli`, `internal/boardengine`, `internal/hubissues` and `internal/intakeagent` now has one sentence per line, with no line at 120 characters or more.
  Commit: `fix: break the intake comments at sentence boundaries and under the line limit`.
- With the comments clean, the tests ran and `TestLaunchSpecLiterals_AreListed` failed because `internal/intakeagent#Spec` was not listed among the producers.
  I added a `buildIntakeAgent` producer to `internal/shuttleparity/producers_test.go`.
  Commit: `fix: list the intake agent's launch spec among the parity producers`.

`lym gate test --gate darn-write` now passes: tier1 and guard tier0 both report no failures.

Left: nothing.

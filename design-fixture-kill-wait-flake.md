# Give a killed fixture process its own bound to disappear

`fixture-kill-wait-flake` · Task · bug, loom, testkit · draft

Depends on: [`goal-interview`](design-goal-interview.md)

## What was seen

`TestWaitForFixtureProcessesToExit_KillsWhatOutlivesItsPatienceAndAPusherAtOnce/APlainProcessAfterItsPatience/fixture` in `internal/loomcli` failed once at a landing and passed when run again.

`waitForFixtureProcessesToExit` in `internal/loomcli/smoke_helpers_test.go` uses its one `patience` for two waits:

- how long a process may run on before it is killed;
- how long a killed process has to disappear before the cleanup fails the test.

The row passes 100 ms to keep the first wait short, so the second is 100 ms too.
On a loaded machine a process can take longer than that to leave `/proc` after its SIGKILL.
This is read from the code; the failure was not reproduced.

## Idea

Give the second wait its own bound, the `fixtureProcessPatience` every other caller already passes.
That raises the row's limit after the kill from 100 ms to 10 s, which the weekly flaky-test job may not do on its own.

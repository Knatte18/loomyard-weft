# Decide on a second test-cut batch from test-cut-shuttle's result

`test-cut-second-wave` · Note · user, testkit

Depends on: [`test-cut-shuttle`](design-test-cut-shuttle.md)

## Decide

When test-cut-shuttle has landed, read its result and decide whether a second batch of test-cut tasks is filed.

- Read its change description: test lines removed, and tier1 git calls and test time before and after.
- If the gain is worth it, the orch files tapestry light tasks in project test-cut, the same way as the first batch, for the heavy packages that have no test-cut task yet:
  `internal/hubforge`, `internal/hubreconcile`, `internal/ideengine`, `internal/machinecli`, `internal/cleanupcli`, and the long tail of packages with large test files.
- If not, adjust the method before more quota goes to it.

## Target for a second wave (operator, 2026-12-19)

The first wave cut test count but not gate time: codexengine went from 63 to 48 top-level tests with 26 tier1 processes before and after.
A second wave keeps the aim of few broad tests over many narrow ones, and picks where to start by time: rank packages and tests by `testtiming` time and processes spawned, and cut or fold the costly ones.
One task per costly package, ordered by gate time saved, with few cards each.

---
round: 1
ledger:
    - key: machine-start-dev-build-row-fakes-desktoplauncher-error
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: run-catchup-docstrings-omit-dev-build-exception
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised two findings, both open.

- `machine-start-dev-build-row-fakes-desktoplauncher-error` (F1): the row `ADevBuildSaysItLeavesTheLaunchersAndTheHubStarts` in `internal/machinecli/start_test.go` sets the desktop seam to return `desktoplauncher.ErrDevBuild` itself, so it never reaches the real guard.
  The finding text fixes the result: stamp the dev channel and drive the real `desktoplauncher.Locate`, with the test run serially.
- `run-catchup-docstrings-omit-dev-build-exception` (F2): the docstrings of `Run` (`internal/dobbyengine/loop.go`) and `CatchUp` (`internal/dobbyengine/catchup.go`) state the launcher add and removal without the dev build exception.
  The finding text gives the replacement wording.

The review rejected one lens candidate, on an installed build's reworded warnings on a machine with no desktop, so it has no ledger key.

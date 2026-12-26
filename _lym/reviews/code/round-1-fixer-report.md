---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The `Run` sentence is as proposed. The proposed two-line wrap of the `CatchUp` sentence was refused by `lym loom lint-comments` (wrapped break at catchup.go:79), so the sentence stands as it was and a separate line, `A dev build removes no launcher.`, follows it."
---

## Changes

- F1 (`8cfad59f7`), `internal/machinecli/start_test.go`: the row `ADevBuildSaysItLeavesTheLaunchersAndTheHubStarts` stamps the dev channel and takes the real `desktoplauncher.Locate` through a new `devBuild` field.
  The test function and that row no longer run in parallel.
  Red-check: with the guard in `Locate` disabled, the row ran and failed with `warnings [], launcher "added"`; the guard is restored.
- F2 (`eaec14420`), fixed differently: the docstrings of `Run` and `CatchUp` name the dev build exception.
- Self-check finding (`e1d6bd4fb`): the comment on `CatchUpDeps.Launcher` names the same exception.

`lym gate test --guards` passed over `internal/machinecli` and `internal/dobbyengine` before the F1 commit,
and over `internal/dobbyengine` before each of the two later commits.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the `CatchUpDeps.Launcher` comment leaves out the dev build exception: fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings

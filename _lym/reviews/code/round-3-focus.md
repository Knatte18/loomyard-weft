---
round: 3
focus:
  - "Commit beb457e72, `internal/kwinplace/contract_test.go`, `TestContract_TheRealKWinAnswersAsRecorded`: does it compare with the recordings every field lym reads from the real answers, including the kscreen output name, enabled and priority, the window desktops, output, minimized and stacking, and the tile fields, so that a renamed field fails the test? The test's tier is not run here, so does it compile and does its logic hold on reading?"
  - "Commit 4254ace2d, `internal/kwinplace/runner_test.go`, `recordedExec` and the row for a script that stays loaded: does the stand-in answer only recordings or a failure it does not write by hand (PATTERN-test-stand-ins), is it free of races and hangs, and does the row still check the behaviour its name states with no looser assertion?"
  - "Commit 1e7454c57, `internal/reedcli/window_test.go`: is the working directory read only through `lymcwd` (PATTERN-cwd-resolution), and does the relative-directory row still check a relative directory?"
  - "`internal/machinecli/start_test.go`, `newStartDeps`: do `handPlacement` and the `terminal` fake stand in for `kwinplace.Spawn` and `kwinplace.OpenWindow` against PATTERN-test-stand-ins, and does an `Added after Discussion` entry of `_lym/discussion/decision-record.md` rule on it?"
---

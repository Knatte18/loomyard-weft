verdict: approved

## Findings

- `6017c8955`, `internal/reedengine/realtmux_helper_test.go`, not blocking: the new sentence on `waitForPaneCommand` says the command must differ from the one the pane started with, but `waitForShellPrompt` calls it with exactly that command.
  The call is safe there, because the wait for output on the screen comes first; only the comment is too strict.

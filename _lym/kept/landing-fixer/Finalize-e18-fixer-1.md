verdict: fixed

## Parent changes

## Fixes

- `6017c8955` fixes `TestStrandLifecycle_RealTmux/IfAbsentRelaunchesAShellOnlyPane` in `internal/reedengine`, a race in the test that the task's change did not cause.
  tmux reports a new pane's start command before the pane has a foreground process, and then `tmux` until the exec.
  The test's wait for the shell could therefore return too early, which a throwaway probe measured in 3 of 720 pane starts.
  An add in that window takes the strand for alive and relaunches nothing, which leaves no launch script, as in the failure.
  The failure itself was not reproduced on demand: the unchanged test passed 45 local repeats.
  The new helper `waitForShellPrompt` waits for output on the pane's screen first, and returned early in none of 720 pane starts.
  Every wait for a start shell in the package now uses it, in the strand, server and window flow tests.
  No production code changed, no test was added, and no check was loosened.
  After the fix the affected scenarios passed 60 repeats, and `lym gate test --gate finalize` passed on the commit.

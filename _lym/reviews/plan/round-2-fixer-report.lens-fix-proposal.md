```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: checking the reviewer proposals the fixer carried out as proposed, by building cases where a proposal is wrong.

- **MEDIUM**: card 7, the rewritten end-of-run passage ("However the runner ended, by itself, by a crash such as an OOM kill, or past that wait, the session then kills … Only then does it wait for the runner") and F22's proposed `WaitDelay`. These leave the new SIGKILL row unable to end.
  - The session cannot know the runner "ended by itself" before it waits on it. So in the self-exit path the wait comes before the kill, not after it as the text states.
  - Both script runners, the new SIGKILL row and the existing SIGTERM-ignoring row, start a `sleep` that inherits file descriptor 3. Card 6's close-on-exec is set in `cmd/lymfarm`'s `main` only, so a script runner never sets it.
  - The session reads the result from fd 3 itself. `exec.Cmd.WaitDelay` bounds only the I/O goroutines `Cmd` makes for Stdin/Stdout/Stderr, not an `ExtraFiles` pipe the parent reads.
  - So a session that reads the result to EOF before it kills by group and by `runEnvKey` hangs on the sleep holding fd 3.
  - The card needs to state that the result read ends when the runner exits, or that the kill comes before the session waits on that read.
- **MEDIUM**: card 7's rewritten `dialer.serve` row ("the test's end receives the second run's empty `FrameRunEnd` under a deadline of a minute while the first unpack is still held"). The assertion does not show that a runner ran and was ended by the cancel.
  - If the cancel arrives before the second run's runner starts, F23's new pre-runner path ends the run instead.
  - The card never says whether that path sends an end frame. Line 65 sends `FrameRunEnd` only "when the runner exits".
  - So the row may never see the frame, or may pass without a runner ever starting.
  - The row needs the second run's command to have started (a marker) before the test sends `FrameRunCancel`, and the pre-runner cancel path needs a stated end frame.
- **LOW**: card 5, the unchanged line "the tier1 tests that start `lymfarm serve` unprivileged without `-test-root`, which fail the mount, still connect as today", against F25's `AmbientCaps` change to `StartFarm`.
  - Those tests start the server through `StartFarm` (`internal/farmlisten/server_linux_test.go:66`). With `CAP_SYS_ADMIN` kept, the mount is no longer refused.
  - Failure now rests only on creating `/srv/lf` under a root-owned `/srv`.
  - On a host where `/srv/lf` exists, such a server mounts a tmpfs there inside its namespace, so the stated reason is stale.
- **LOW**: the F29 ruling's extension, which drops the memory-cap line from `RunResult` (card 1) and from cards 6 and 11. That line is also produced by a carried-cap kill, which does not depend on a tier cap.
  - `internal/gaterun/command.go:71-72` and `:137-138` set `Stops.MemoryCap` from `CarriedCapKilled`, a kernel kill at the calling process's own cap.
  - On a farm whose server runs under a capped cgroup, that kill arrives as exit 137.
  - `runnerCrash`'s `crashSignals` (`internal/gatecli/tierrun.go:480-487`) lacks SIGKILL, so the caller records a failed tier rather than a memory stop.

Tool calls:
- Read `internal/gitrepo/worktree.go` `WorktreeChangedFiles`, to check whether F30's dirty-state comparison matches Go's `vcs.modified`; my context lacked it. It does, since the set includes untracked files, so no finding.
- Read the same call's grep of `internal/gaterun/command.go` for the carried cap source, which my context lacked; it gave the last finding.

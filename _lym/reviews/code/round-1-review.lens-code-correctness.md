```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function or branch the diff adds or changes, run one concrete input through it and report any wrong result.

**Functions and branches, the case run, and the verdict**
- `execkit.Command` / `CommandContext` (`internal/testkit/execkit/execkit.go:31-45`):
  - `"git"`, `"/usr/bin/git"` and `"git.exe"` panic before anything is counted. Correct.
  - `""` gives `filepath.Base` = `"."`, so it counts one process and the start then fails. Harmless.
  - The count is taken at build, so a command that is built but never started over-counts by one. See F2.
- `refuseGit` with `"gitk"`: Base is `"gitk"`, so no panic. Correct.
- `pollkit.Until` (`internal/testkit/pollkit/pollkit.go:13-22`):
  - Timeout 0 with done false: one check, then `false`. Correct.
  - Timeout 0 with done true: `true` after one check. Correct.
  - Negative timeout: same as 0. Correct.
  - Interval 0: busy loop with `Sleep(0)`, still ends at the deadline. Correct.
  - A `t.Fatalf` inside done runs on the calling goroutine, so `FailNow` is valid at every call site. Correct.
- `spawnScanner.runsGoCommand` (`internal/testcover/spawnscan.go:386-414`):
  - `execkit.CommandContext(ctx, "go", …)` sets programIndex to 1 and returns true. Correct.
  - `execkit.Command("sleep")` returns false. Correct.
  - An `execkit` identifier that a local shadows returns false. Correct.
  - A call with no args, where `len(Args) <= programIndex`, returns false. Correct.
  - Following into the real `execkit.Command` reaches `costkit.CountProcess`, which is only `processes.Add(1)` (`costkit.go:223-225`), so it adds no verdict. Correct.
- `cancelOnceFileExists` (lymbin):
  - ctx done first: returns without `cancel`. Matches the old code.
  - File appears: `cancel(ErrTimeout)`. Matches the old `break` followed by `cancel`.
  - Limit passes: `cancel`. Correct.
- `startBuiltServer` (`viewcli/actions_linux_integration_test.go`): it reads the state first, then checks `ended` without blocking, then sleeps 20 ms. `st` is set inside the closure and returned. Correct.
- `TestViewServe_HoldsOneServerAndEndsIdle` poll: the `ended` check now comes before the first read and no longer blocks; that read used to come after a 20 ms wait. The timeout message is unchanged. Correct.
- `pollUntil` (viewcli header), `waitUntil` (farmlive), `eventually` (reedcli, slackengine) and `requireProcessGone` (claudeengine): done is checked before each wait, and the Fatal messages are unchanged. `errors.Is(syscall.Kill(pid,0), ESRCH)` is false for nil and for EPERM and true for ESRCH, as before. Correct.
- `heldAcrossWakes` and the dobby rewrite goroutine: `<-time.After(d)` becomes `time.Sleep(d)` with the same duration. Correct.
- `awaitSettledEntry` / `awaitNoProcessIn` (machinecli):
  - Not found: polls on.
  - `working` is reset on each check, and the Fatal names the last set.
  - The entry is returned after the loop.
  - Correct.
- termwindow `TestLauncher_OpenRunsTheChosenCommandLine`:
  - A marker without a newline at timeout reports `readErr` (nil) as before.
  - On success the marker is compared after the loop.
  - Correct.
- shuttlecli `finishDone`:
  - Non-blocking receive, otherwise `w.poll()` and then a 1 s sleep.
  - Results and failure messages match the old code.
  - The result is now seen up to 1 s late, and `poll` now also runs before the first wait. Correct; it is slower only.
- dobbyengine `releaseLoopLockAfterProbeGrace` with `loopLockHoldTime = 600ms`: see F1.
- The `orchcli` caller selection on Windows: see F2.
- The plain swaps from `exec.Command` to `execkit.Command` (`Env`, `Stdin`, `SysProcAttr`, `ExtraFiles`, `WaitDelay`, ctx all kept) and the argv tables traced (`runInDir`, testmain, loomcli, `startInPTY`): no git name reaches the kit. Correct.

**Findings**

- **F1 — MEDIUM — design** — `internal/dobbyengine/loop_test.go:722` (`loopLockHoldTime`)
  - The helper's name and comment promise a hold "past the probe grace", but the time is now a literal 600 ms with no link to `lock.ProbeGrace` (250 ms, `internal/lock/lock.go:16`).
  - Before, it held `ProbeGrace+1s`.
  - A re-exec waits `ReexecLockWait`, and only a fresh start waits `lock.ProbeGrace` (`internal/dobbyengine/loop.go:378-380`). The subtests "a re-exec takes a lock released after the probe grace…" and "a record with this pid and no ticks reads as a re-exec…" exist to tell those two waits apart.
  - With 350 ms of margin, a slow start of `Run` on a loaded machine releases the lock inside the grace. A `ProbeGrace` of 600 ms or more would do the same.
  - Either way a re-exec that wrongly waited only the probe grace would still pass, so the tests lose their power silently.
  - Fix: `loopLockHoldTime = lock.ProbeGrace + 350*time.Millisecond`, or another offset kept under a second, so the hold stays tied to the grace.

- **F2 — LOW — design** — `internal/orchcli/moveaccount_integration_test.go:37-39`
  - On Windows the test builds `execkit.Command("cat")` and then replaces it with `execkit.Command("cmd", "/c", "more")`.
  - Both builds count, so the run's process count gains 2 for the one process started.
  - Fix: pick the program first and build one command.

Tool calls:
1. `sed`/`grep` of the rest of `runsGoCommand` in `spawnscan.go`, `costkit.CountProcess`, and the dobbyengine `ProbeGrace`/`ReexecLockWait` use. The context had only the diff hunk of `runsGoCommand`, not the body of `CountProcess`, and not the production wait that tells a re-exec from a fresh start.

No throwaway repositories created.

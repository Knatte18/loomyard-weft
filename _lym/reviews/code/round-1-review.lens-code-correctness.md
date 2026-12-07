```yaml
lens: code-correctness
outcome: reported
```

Code-correctness lens: I ran each changed function and branch by hand on concrete inputs.

**Per function or branch, the case I ran, and the verdict**

- **`runBuild`, first attempt refused** (shell missing, memory-cap start error): it returns the refusal before the build is marked done. Correct.
- **`runBuild`, first attempt exits 0:** no crash signal, returns `ok`. Correct.
- **`runBuild`, first attempt exits 1 (an ordinary build failure):** `crashSignalOf(1)` is `Signal(-127)`, which misses the map and gives `""`. No rerun; the build is recorded as failed and blocked. Correct.
- **`runBuild`, first attempt exits 134, second exits 0:** the line is printed and the timer runs. The rerun has a preface, so `Rerun` is true and the record is written. The result is `ok`. Correct.
- **`runBuild`, 134 then 134:** the second attempt is recorded as failed, and `buildFailure` names the rerun's log. Correct.
- **`runBuild`, 134 and timed out:** `runBuildOnce` sets exit to 1 on a timeout, so a timeout never reaches the crash branch. The `!attempt.timedOut` guard is redundant but harmless. Correct.
- **`runBuild`, ctx cancelled during the delay:** it falls through with the first attempt (134) and reports a build failure. This matches `retryTier`, which returns the first result. Correct.
- **`runBuild`, ctx cancelled during the rerun build:** the guarded refusal branches are skipped, a record with `Abandoned` is written, and the result is a build failure. Same as before the diff. Correct.
- **`runBuild`, 134 then the rerun refused** (shell gone or memory-cap start error): it returns the refusal, but `e.buildDone` is already true from the first attempt and `buildFailure` is `""`. **Incorrect**, see finding 1.
- **`runBuild`, `rerunDelay` 0:** the timer fires at once. Correct.
- **`runBuildOnce`, preface nil:** `bytes.NewBuffer(slices.Clone(nil))` gives an empty buffer and `Rerun` is false. Correct.
- **`runBuildOnce`, non-nil preface:** the log opens with the line. Then come the build's output, any cap-kill line and any timeout line. The returned `log` includes the preface. Correct.
- **`crashSignalOf`, with 0, 1, 127, 128, 134, 139, 137 and 255:**
  - 134 gives SIGABRT and 139 gives SIGSEGV.
  - 137 (SIGKILL, a memory-cap or guard kill) gives `""`, so no rerun.
  - The rest give `""`.

  Correct as written.
- **Exit code that reaches `crashSignalOf` when the shell itself dies of the signal:** this happens when the shell execs the last command of its `-c` string. `exitCodeOf` reads that as 1, not 128 plus the signal. **Incorrect**, see finding 2.
- **`runnerCrash` with `crashSignalOf`:** same mapping as the old inline lookup. Correct.
- **`noTestRanReason`, exit 0, 1 and 134:** exit 0 means the filter selected no test, exit 1 gives the generic reason, and exit 134 names SIGABRT. Correct.
- **Integration test check, `code != 0` and the envelope holding the crash text:** it fails with `Fatalf` and the toolchain message. Correct.
- **Helper stand-in, marker missing then present:** the first run creates the marker and exits 134; the second goes on to the normal build path. Correct.

**Findings**

1. **MEDIUM, design. `internal/gatecli/build.go:59-61`.**
   - **Summary:** a rerun that is refused returns the refusal with `e.buildDone` left true from the first attempt (`build.go:111`) and `e.buildFailure` empty. The doc comment at `build.go:38-39` says a refused build stays undone, and that no longer holds here.
   - **Effect:** in the budget re-run path (`farmroute.go:439` → `rerunOnLocalSlots` → `farmroute.go:474-479`), a refusal becomes a cause and the call goes on. Every later opted-in tier then gets `buildPlan` Done=true and Failed=false (`build.go:173-176`). It runs its command on a tree whose build crashed and never rebuilt, so it is neither blocked nor rebuilt.
   - **Fix:** on a rerun refusal, set `e.buildDone = false` before returning, as the comment promises.
   - **Evidence:** `build.go:44-71` and `build.go:111`, `farmroute.go:474-479`, `run.go:546-547`.

2. **MEDIUM, design. `internal/gatecli/build.go:103` with `build.go:49`.**
   - **Summary:** the build's exit code comes from `exitCodeOf` (`run.go:957-969`), which maps an `ExitError` with code -1 (the process was signalled) to 1.
   - **Effect:** when the shell execs the build's last command and the toolchain aborts, the shell process itself dies of SIGABRT. The build then records exit 1, `crashSignalOf` returns `""` and no rerun happens. dash and bash both exec the last command of a `-c` string; the build runs as `sh -c coreDumpsOffPrelude+command` (`gaterun/child_unix.go:33-35`).
   - **Mismatch with the tier rerun:** the tier path reads exits through `gaterun.TierExitCode` (`gaterun/attempt.go:193-210`), which maps a signalled process in `CrashSignals` to 128 plus the signal. The two reruns' conditions therefore differ.
   - **When it bites:** the reported incident read exit 134, so the shell waited there. A hub whose build command is one simple command misses the rerun.
   - **Fix:** read the build's exit through `gaterun.TierExitCode`, or through a mapping like it.
   - **Evidence:** `run.go:957-969`, `gaterun/attempt.go:193-210`, `gaterun/child_unix.go:33-35`.

**Tool calls**

1. I grepped `gaterun.NewShellChild` and the `rerunOnLocalSlots` callers. My context did not show how the build's shell is invoked, nor whether the budget re-run path continues after a refusal.

I created no throwaway repositories.

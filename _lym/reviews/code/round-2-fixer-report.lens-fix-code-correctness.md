```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens fix-code-correctness).

**MEDIUM: a build that dies on a signal may no longer be recognised as a crash**

- **Changed text:** `internal/gatecli/build.go` `runBuild`, where `exit := gaterun.TierExitCode(runErr)` went back to `exit := exitCodeOf(runErr)`. Also the claims that rest on it: `_lym/landing/summary.md` ("fails with a message saying the host's dotnet crashed when the build crashes") and the integration test's Fatalf "crashed in the build".
- **Concrete input:** the build shell itself ends on SIGABRT. This happens when `sh -c` execs its last command (`NewShellChild` runs `coreDumpsOffPrelude+command` in the platform shell) and that `dotnet build` aborts.
- **Trace:** `exitErr.ExitCode()` is -1, so `exitCodeOf` returns 1 (`internal/gatecli/run.go:955-968`). `e.buildExit` is then 1 and `crashSignalOf(1)` returns "". `noTestRanReason` omits "as its toolchain crashed". A blocked build prints no `RunnerCrashLine`, so `TestGateRedFirst_Dotnet` falls through to the wrong-verdict message.
- **Contrast:** `gaterun.TierExitCode` maps that same wait status to 134 (`internal/gaterun/attempt.go:189-209`).
- **Limit of the evidence:** the one observed crash reported exit 134 on the single-run code, so a shell that stays alive and reports 128+n is covered. I did not establish whether this host's `sh` execs the last command.
- **On the proposed change:** the review's `fix` and the ruling both order the switch back to `exitCodeOf`. Keeping `TierExitCode` for the build's exit would be a departure from them. Otherwise the summary's claim needs narrowing to a crash the shell reports as 128 plus the signal.

No other findings:

- `runBuild`'s other branches match the merge base: the `git diff` against it leaves only `crashSignalOf` and the `syscall` import in `build.go`.
- `test_integration_test.go`, the docs and the gateslot files are identical to the merge base.
- `crashSignalOf`'s callers hold, and the filtered tier1 run passed 50/50.
- The fix added no test, and the Fatalf change is wording only.

Throwaway repositories created: none.

Tool calls:

1. Read `exitCodeOf`, `gaterun.TierExitCode` and `NewShellChild`. My context held only their call sites and diff lines, not their bodies.

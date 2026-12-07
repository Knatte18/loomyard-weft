```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F1 revert agrees with its surroundings (fix-consistency).

**1. MEDIUM: `internal/gatecli/build.go`, `runBuild`: `exit := exitCodeOf(runErr)` (restored), against the kept crash naming**

The kept crash wording and the build step now disagree about a build whose shell was itself killed by a signal.

- `exitCodeOf` (`internal/gatecli/run.go:957-968`) returns 1 for a signalled process.
- `gaterun.TierExitCode` (`internal/gaterun/attempt.go:193-209`), which the fix removed from the build, returns 128 plus the signal for a crash signal.
- In that case `e.buildExit` is 1, so `crashSignalOf` returns "". The blocked tier then gets no "as its toolchain crashed" wording, and `TestGateRedFirst_Dotnet`'s crash check does not fire.
- Three texts claim more than this holds:
  - `_lym/landing/summary.md`: the test reports a host dotnet crash "when the build crashes".
  - The reworded `Fatalf`: "crashed in the build, or in the test run and its rerun".
  - `crashSignalOf`'s doc is accurate only for an exit code the shell itself reports.

When this can happen: only if the platform shell execs the build command as its last command, so the signal lands on the process Go waits for. I did not establish whether this host's `sh` does that. The originally reported crash showed exit 134, which main's `exitCodeOf` could only produce if the shell reported the code itself.

The review's `fix` and the ruling order this switch back to `exitCodeOf`. So the likely remedy is to narrow the claim in the summary to a build whose shell reports the crash exit, not to undo the revert.

No other findings. `git diff --stat` against the merge base shows the rerun's docs, template, pattern and test files back to base text, with only the six intended files still differing.

Tool calls:
- One `grep` of `exitCodeOf`, `TierExitCode`, `NewShellChild` and the fixture's build lines: my context held the call sites but not these function bodies.

Throwaway repositories created: none.

```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 revert, covering every site of the shared build's crash rerun.

Checks left unchecked: none.

The revert set is complete. `git diff 10fa3286f HEAD --stat` shows only the six files holding what the review says to keep. The search finds no leftover `runBuildOnce`, `buildAttempt`, crash-once helper or rerun wording. `crashSignalOf` has its two callers, in `redfirstdotnet.go` and `tierrun.go`.

One finding:

- **LOW**
  - **Changed text:** `_lym/landing/summary.md` ("fails with a message saying the host's dotnet crashed when the build crashes"), and the Fatalf in `redfirstdotnet_integration_test.go` ("crashed in the build, ...").
  - **Summary:** for a build, the crash is recognised only when the platform shell outlives `dotnet` and itself exits with 128 plus the signal number.
  - **Evidence:** the reverted `runBuild` uses `exitCodeOf` (`internal/gatecli/run.go:957-968`), which maps a signal-killed child to 1. `gaterun.TierExitCode` maps it to 128 plus the signal. If the shell execs the build command and the signal kills that process, the build reads as exit 1, red-first names no crash, and the test fails with the wrong-verdict message.
  - **Limits:** the reported crash read as exit 134 on this single-run code, so the observed case is covered. I did not test whether the platform shell execs the fixture's build command. The review's fix explicitly orders the switch back to `exitCodeOf`, so the possible change is to narrow the wording, not to restore `TierExitCode`.

No throwaway repository created.

Tool calls:
- `git diff --stat`, `git grep` for rerun leftovers and `crashSignalOf` callers: my context had no search of the committed tree.
- Read `exitCodeOf` and `TierExitCode`: neither body was in my context.

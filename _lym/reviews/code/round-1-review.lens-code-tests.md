```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds or fixes, I looked for a test that would fail if it broke.

**Critical behaviour → the test that pins it**

1. **A local budget re-run over the budget on a loaded host (busy share ≥ 0.5) gives a `rerun-loaded` notice and no finding.** Pinned by `TestBudgetJudgment`'s row "passes unconfirmed when other work kept this host busy around its re-run" (budget_test.go:131-142). It asserts the notice's kind, both times, the host and `HostBusyShare` 0.8 through `cmp.Diff`, and that no finding is raised.
2. **The same re-run on a host under half busy still fails.** Pinned by the row with `hostBusy {0.3, 0.45}` (budget_test.go:118-130), which expects the finding and exit 1.
3. **A farm re-run is judged whatever this machine's load is.** Pinned by the row whose re-run record names host `kiln`, with `hostBusy {0.9, 0.9}` (budget_test.go:143-154), which expects a finding.
4. **The probe after the re-run counts (the larger of the two shares).** Pinned: the row `{0.2, 0.8}` passes only if the after-read counts. Nothing pins the before-read alone, but that is a single case and no finding.
5. **The pass is not carried after a loaded re-run** (the `budgetUnconfirmed` change in run.go:839). Pinned by the new `wantUnconfirmed` assertion on `report()` (budget_test.go:184-186), which only the loaded row sets true. No other row of the table has a void farm re-run, so the new assertion breaks no existing row.
6. **Reading the CPU line of `/proc/stat`** (busy and idle fields, guest left out, a counter that went back, a malformed line). Pinned by `TestHostBusyShare` (hostload_test.go). Its expected 0.5 is a worked example: 180 busy ticks against 180 idle, with the guest change of 92 excluded. I checked the arithmetic by hand, so the test is not tautological. `TestBudgetJudgment` swaps in a fake probe and never parses, so this test is not redundant, and the two cannot merge.
7. **A crashed shared build gets one rerun, and the rerun's result is the build's.** Pinned for the exit-code form by `TestRunBuild`:
   - `ACrashedBuildWhoseRerunPassesLetsItsTierRun`: 2 runs, ok.
   - `ABuildThatCrashesTwiceFailsOnTheRerun`: 2 runs, `buildExit` 134.
   - `AFailedBuildIsNotRerun`: 1 run.
   - The timeout row: 1 run, no rerun.
   (tierrun_test.go:621-628.)
8. **A build shell killed directly by a crash signal reads as 128 + signal, so it gets the rerun.** This is the switch from `exitCodeOf` to `gaterun.TierExitCode` at build.go:136. **No test pins it.** Every crash row in `TestRunBuild` ends with `exit 134`, so the shell exits normally and never takes the signal path. Putting `exitCodeOf` back would still pass `TestRunBuild`. `TierExitCode` is tested on its own (exitcode_integration_test.go:32, gaterun/attempt_integration_test.go:97), but its use in the build is not.
9. **Cancelling during the rerun delay, and a rerun that cannot start.** No test, but these are single cases a cancelled or refused call ends anyway, so no finding.
10. **The rerun record's `rerun` and `runner_crash` fields.** Not asserted. No reader makes a decision on them for build records (`report.go:231` leaves `Build` records out of the rerun map), so they are not critical and no finding.

**Loosened checks:** none. `TestRunBuildTimeout` became `TestRunBuild` in the same file with its timeout rows kept. The `buildFailure` assertion now holds for every row and adds a `buildExit` check, so it is stricter.

**Narrow tests a broad test could hold:** none. `TestHostBusyShare` covers a different surface from `TestBudgetJudgment`.

**Findings**

- **LOW · design** · `internal/gatecli/tierrun_test.go:628` (`TestRunBuild` crash rows)
  - Summary: the rerun of a build whose shell a crash signal killed directly is not pinned. The crash rows only `exit 134`, so reverting build.go:136 from `gaterun.TierExitCode` back to `exitCodeOf` (which reads the signal as exit 1, so no rerun) would pass every row.
  - Evidence: tierrun_test.go:625 and 628 use `exit %d`; build.go:136; run.go `exitCodeOf` returns 1 for a signalled child.
  - Fix: make the crash-twice row's command `kill -ABRT $$` instead of `exit 134`, keeping `wantExit` at 134 and `wantRuns` at 2.

Tool calls:
1. `grep` of budget_test.go for void, unconfirmed and `hostBusy` rows, and of the test files for `TierExitCode` and `kill -ABRT`. My context had neither the existing rows of `TestBudgetJudgment` nor the tests of the signal path.

No throwaway repositories were created.

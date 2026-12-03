```yaml
lens: code-correctness
outcome: reported
```

The code-correctness lens covers each function and branch the diff adds or changes. I ran one concrete input through each one.

**Per function and branch: the case I ran, and whether it holds**
- `missingToolSkip` regex:
  - These match: `dotnet is not on PATH`, `no tmux binary on PATH: …`, `no true on PATH: …`, `go toolchain not on PATH`, `claude is not on PATH`.
  - These do not match: `tmux not found on PATH; set LYM_LOOM_TMUX to override`, `sh not found on PATH; …`, `no bash found on PATH …`, `tmux not found in PATH or LYM_REED_TMUX …`. **Wrong** (finding 2).
- `goJSONCounter.observeTest` skip branch:
  - A test with the reason line and then `--- SKIP`: the reason is kept, because `isStatusLine` drops only `--- `. **Correct.**
  - A test that prints 80 or more lines before its skip reason: `keptLines.add` drops the reason past `failureKeptLines` (80), so no tool skip is recorded. **Wrong** (finding 4).
  - A test that logs `git is not on PATH, falling back` and then skips with `needs tier1`: it is recorded as a tool skip, because any kept line matches, not only the skip reason. **Wrong** (finding 4).
  - A subtest skip: its key carries the subtest name and the parent's `pass` is untouched. **Correct.**
  - A package-level skip (Test is empty): it never reaches `observeTest`, so no tool skip. No test in the repository prints a tool skip from `TestMain`, so this is no finding.
- `goJSONCounter.ToolSkips` with none: `slices.Clone(nil)` gives nil, which matches the `wantUnfinished`-style nil contract. **Correct.**
- `vstestCounter.ToolSkips`: returns nil. **Correct** for its contract.
- `finishTierRun`: copies `counter.ToolSkips()`. **Correct.**
- `farmRerunCause` with tool skips only, exit 0: gives the rerun cause. **Correct.**
- `farmRerunCause` with tool skips plus a real failing test (exit 1, Failed 1), or with tool skips plus `TimedOut`: it still returns a cause, so the farm verdict is dropped and the whole tier reruns locally. **Wrong** (finding 3).
- `describeToolSkips` with 1 and with 2 skips: gives "1 test" and "2 tests" with the first one named. It is never called with an empty slice. **Correct.**
- `toolSkipLine`:
  - With an empty host: way forward is the PATH fix. **Correct.**
  - With host `septim`: way forward is `--host local`. **Correct.**
  - On a run with exit 1 plus a tool skip: it prints "so its pass is not carried", but there is no pass. **Misreported** (finding 5).
- `runFarm` with tool skips, no context error: `writeRecord` keeps the farm record, then `rerunAfterFarm` runs. Its `report` reads the local counter's `toolSkips`. **Correct.**
- `runFarm` with a context error: `report` prints the farm `toolSkipLine` and halts. **Correct.**
- `runFarm` with a clean result and a budget re-run on the farm: `checkBudget` keeps the first result's `toolSkips`. **Correct.**
- `report` / `runEnd.toolSkipped`: set from `result.toolSkips`. `runGreenAware` skips `recordPass` on the farm, the local, the rerun-after-farm and the shortage-retry paths. **Correct.**
- `mergeCopies`, a `--copies` call whose copies skip with `dotnet is not on PATH`: `toolSkips` is not merged, so the merged result has none. No skip line is printed, `toolSkipped` is false, and `recordPass` records the pass. **Wrong** (finding 1).
- `TierSummaryLine`:
  - Carried: `carried`, no host. **Correct.**
  - Host empty: `host local`. **Correct.**
  - Host `septim`: `host farm:septim`. **Correct.**
  - `tierSummaryPattern` `tier(\d+) .* discovered` still matches. **Correct.**
- `failedRun.reportLines` with host set: the header is `tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log …:`. `TierRunFailures` cuts at `" ("` and `")"`, which still gives `tier1 (exit 1)`. **Correct.**
- `tierFailedRun`: `host` comes from `record.Host`. A local rerun after the farm has an empty `Host`, so no farm text. **Correct.**
- `farmserve` `runRequest`: `RunEnv=1` is in `FinalEnv.Set`, which reaches every command of the attempt. **Correct.**
- `farmkit.SkipInsideFarmRun`:
  - Unset: no skip.
  - Set to `"1"`: skip with the reason.
  - It is called before `t.Parallel` in the `TestRunnerMode` row and in `TestRunnerNamespacesAndMounts`.
  - **Correct.**

**Findings**

1. **MEDIUM · design** · `internal/gatecli/copies.go:107` (`mergeCopies`) — a `--copies` run drops its copies' tool skips. Its pass is recorded green with no skip line.
   - Evidence: `mergeCopies` merges failures, causes and unparsed but never `toolSkips` (copies.go:107-155).
   - `report` and `runGreenAware` read `result.toolSkips` and `end.toolSkipped` (run.go:785, run.go:805, run.go:660).
   - `runsLive` only makes tests start live; it does not stop `recordPass`.
2. **MEDIUM · design** · `internal/gatecli/counters.go:101` — `missingToolSkip` misses skip forms the repository's own tests print. A tier on a host without tmux, sh or bash still reruns nothing and is carried green.
   - Evidence of the unmatched messages:
     - `internal/loomcli/smoke_test.go:72` (tier 2)
     - `internal/orchcli/smoke_cycle_test.go:192` (tier 3)
     - `internal/orchcli/smoke_live_test.go:67`
     - `internal/webstercli/cli_tmux_test.go:48` (tier 2)
     - `internal/webstercli/smoke_test.go:94`
     - `internal/reedcli/smoke_test.go:64` and `:217`
3. **MEDIUM · design** · `internal/gatecli/farmroute.go:308` — `farmRerunCause` reruns a farm attempt that has a tool skip even when it also has real failing tests or timed out.
   - The farm failures leave the failure report, and the local rerun's verdict replaces them.
   - A farm-only failure, which is the #385 case, can then turn into a local pass that is recorded green.
   - A timed-out attempt spends its whole timeout again.
   - The guards above it hold back on "with no failing test", and the timed-out run stands (farmroute.go:301-306; farmroute_test.go:130 "a timed-out run holding a shortage marker stands").
4. **LOW · design** · `internal/gatecli/counters.go:452-457` — the skip branch matches any of the test's first 80 kept lines, not the skip reason.
   - A reason printed after 80 lines is missed, because `keptLines.add` drops it (counters.go:131-136; `failureReportLines = 80` at failurereport.go:32).
   - An earlier log line that mentions "not on PATH" makes a skip for another reason count as a tool skip. That forces a local rerun and keeps the pass off green.
5. **LOW · design** · `internal/gatecli/run.go:785-786`, `internal/gatecli/farmroute.go:397` — `toolSkipLine` prints on a failed run too, and still says "so its pass is not carried" when there is no pass.

I created no throwaway repository.

Tool calls:
- Read `failureReportLines`, `isStatusLine`, and the `runGuard`/`runInSlots` spans: the manifest lacked the kept-line bound value, the status-line filter, and the guard and copies paths.
- Grepped the copies handling in `run.go` and located `mergeCopies`: the manifest lacked the copies result path.
- Read `mergeCopies` and the `runsLive` uses: needed to tell whether copies results carry `toolSkips` and whether a copies call records green.

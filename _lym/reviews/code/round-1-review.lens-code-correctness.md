```yaml
lens: code-correctness
outcome: reported
```

Task: run the diff's changed code case by case for correctness (lens code-correctness).

**List: branch, case, result**
1. `toolchainFrames` / `toolchainCrash`, vet fault on goroutine 1 during type-check: the trace holds `cmd/vendor/golang.org/x/tools/go/analysis/unitchecker.run`, so the marker is returned. Correct. The installed Go 1.26 `vet` binary holds exactly these names, with the `cmd/vendor/` prefix.
2. Same, fault on an analyzer goroutine: a pass runs through `exec` in `unitchecker.run`, started by its `go func`, so the goroutine's own trace holds the prefix. Correct.
3. Same, test binary faulting in `go/types` under its own `golang.org/x/tools`: no `cmd/vendor/` prefix, so it returns `""` and the run still fails. Correct.
4. Same, test-binary fault followed by another package's vet output: `faultTrace` cuts at `\n# `, `\nFAIL\t` or `\nok  `. Correct.
5. Same, empty log, exit 0, timed out, or a failed test: returns `""`. Correct.
6. Repeat after a vet crash: `markToolchainCrash` sets no verdict, `farmRerunCause` gives a cause, and `runFarm` reruns once. A second machine's crash goes to `judgeRepeatedCrash` and fails. Correct.
7. `tierRunFiguresOf`, local run (0 seconds, nil list): both keys are omitted. Correct.
8. Same, farm run that sent only the tree: seconds shown, list absent. Correct, as `doc.go` says.
9. Same, passing farm run whose skipped tests ran here: the farm attempt's record is kept with its figures. Correct.
10. Same, farm attempt with no verdict, including the new vet crash: no row. See finding 1.
11. Same, farm run with a budget re-run on the farm: the re-run's send time is dropped. See finding 1.
12. `--tier` flag text and the help literal: no logic changed. `tierFlagValue` is untouched.

**Findings**
1. LOW, `design`, `internal/gatecli/report.go:447`. Some sends never reach the report.
   - `runFarmAttempt` records `TransferSec` and `SentDependencies` on no-verdict attempts too (`farmattempt.go:784-790`). `runReport` skips every no-verdict record before it builds a row (`report.go:292-298`), so a crashed attempt that sent gigabytes shows nothing. Its rerun may then show no dependencies, if it goes to the same farm.
   - `budgetRerun` copies only the re-run's log, launches and failures into the record (`budget.go`, `budgetRerun`), so a second tree send is missing from `transfer_seconds`.
   - The help line "A farm run's row adds transfer_seconds" states neither limit.
   - Fix: say in the help and `doc.go` that a no-verdict run has no row and that the figure covers the attempt, not its budget re-run; or report those sends.

No other correctness fault found.

**Tool calls**
- `budget.go` and `farmskips.go`: whether reruns change the farm record's send figures; the manifest lacked `checkBudget` and `settleFarmSkips`.
- Strings of the `vet` binary: the real frame names, since `go tool nm` found no symbols. This call also created an empty directory, `.scratch/gitcheck-code-correctness`, and removed it at once; no repository was made.

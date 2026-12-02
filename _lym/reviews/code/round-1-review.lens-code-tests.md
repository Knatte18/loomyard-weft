```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: map each behaviour the diff adds or changes to the test row that fails if it breaks.

**Per-behaviour list**

1. **Tmux-tier refusal under the `go` scoper: no package refused; a package target, an operator, a lower tier and the default tier pass.** Pinned by the `goHub` rows of `TestTmuxTierRefusal` (`internal/gatecli/cli_test.go`).
2. **No refusal for a tier whose command takes no targets.** Pinned by the `tier_whose_command_takes_no_targets` row.
3. **No refusal in a dotnet hub, for a filter alone and for `--upto` reaching the tier.** Pinned by the `dotnet_hub_filter_alone` and `dotnet_hub_upto_reaching_the_tier` rows.
4. **The refusal moves into `runTest`, after the config loads (`run.go:80`).** No test reaches `runTest`'s call. The rows call `tmuxTierRefusal` directly, as the base test called `flagShapeRefusal`. This is one refusal and not critical, so it is no finding.
5. **An undeclared tier 2 is left to planning (`cfg.Tier` error → "").** No row. A single branch, so no finding.
6. **A caller `--filter` replaces the tier filter and is still ANDed with the class terms.** Pinned by the `a filter among the args leaves them, replaces the tier filter and composes with the terms` row and by `terms past the budget keep a filter among the args` (`tiers_unix_test.go:41-48`).
7. **Without a caller `--filter`, the tier filter still applies.** Pinned by the `a tier filter alone`, `terms compose with the tier filter` and `terms past the budget render the tier filter alone` rows (`tiers_unix_test.go:35-39`).
8. **go-json: a failed test keeps `failureKeptLines` lines and counts the rest.** Pinned by the `a failed test keeps its first failureKeptLines lines and counts the rest` row of `TestCounters`.
9. **go-json: a package failure outside any test keeps and counts its own lines.** Pinned by the `a package that fails outside any test …` row.
10. **go-json: package lines plus build lines that together pass the cap (`counters.go:381-384`).** No row. A single branch, so no finding.
11. **vstest: keeps `failureKeptLines` lines and counts the rest.** Pinned by the `a VSTest failed test keeps its first failureKeptLines lines and counts the rest` row.
12. **TRX: keeps `failureKeptLines` lines with `dropped` set to the remainder (`trx.go:148-150`).** None. `TestReadTRXResults` has only a 3-line failure. Finding T1.
13. **`nonEmptyLines` replacing `firstLines(-1, …)` for run messages.** Pinned by the `wantMessage` assertion of `TestReadTRXResults`.
14. **A fitting report shows every kept line, and a line counts the counter's dropped ones.** Pinned by the `a failure shows every kept line while the report fits …` row of `TestRenderFailureReport`.
15. **A report too long with every failure whole shows `failureShownLines` per failure and counts the hidden plus dropped lines.** Pinned by the `a report too long with every failure whole …` subtest, which takes its count of 13 from a literal.
16. **`hiddenLinesLine` without a log ("its run's output held them").** No row. Only a lint run has no log, and a lint finding is one line, so no finding.
17. **Over-limit kill, a tree with one child: the split and the way-forward wording.** Pinned by `overLine` in `TestMemoryGuard` (`memoryguard_test.go:110-111`).
18. **Over-limit kill, several executables at several depths:**
    - grouping by executable;
    - the unreadable-path name;
    - sorting by memory held;
    - process counts;
    - the split summing to the total.

    Pinned by the `a tree its started processes take over the cap …` row.
19. **Over-limit kill of a binary that started no process.** Pinned by the inner-binary row (`averylongpackagenamethatpassesfifteen.test`).
20. **The `startedHoldersShown` cap, a fourth executable left out.** No row; `spawningTree` has exactly three executables. A single branch, so no finding.
21. **The slice-pressure path unchanged.** Pinned by the existing slice-pressure rows, which the diff leaves untouched.

No assertion is loosened. The changed expected values in `tiers_unix_test.go`, `counters_test.go` and `memoryguard_test.go` follow behaviour the board entry asks for. No expected value is tautological: each count (2, 3, 13) and each MB figure is a literal.

**Findings**

- **T1**
  - Severity: MEDIUM
  - Class: design
  - Location: `internal/gatecli/trx.go:148-150`
  - Summary: the TRX reader's per-failure keep-and-count has no test. It is one of the three paths that fix the eight-line cut, which broke before (issue #338). No row would fail if `readTRXResults` dropped `dropped` or cut at the wrong count.
  - Evidence: `internal/gatecli/trx_test.go:31-32,57-58`. The only failed result has 3 lines, and `wantFailure` holds `dropped` at 0.
  - Fix: add a row or assertion to `TestReadTRXResults` with a failed result of more than `failureKeptLines` non-empty message and stack lines. Expect the first `failureKeptLines` lines and `dropped` equal to the remainder, as a literal.

Tool calls:
1. `grep` of the `filter:` rows in `tiers_unix_test.go` and of the TRX tests. The context held only the changed rows, not the unchanged tier-filter rows or `trx_test.go`.
2. `sed` of `trx_test.go:20-75` and `grep` of `guardTree` in `memoryguard_test.go`. This was needed to judge the TRX coverage and the child executable `overLine` expects.

I created no throwaway repository.

```yaml
lens: code-scope
outcome: reported
```

I traced the diff's changes to the Goal points and the three `Added after Discussion` entries for the code-scope lens.

**Changes and the decision each traces to**

1. Narrow tests replaced by broad flows over shared fixtures: detached run, scenarios, scopes, red-first, .NET, stray files, failure report, card verify, green and budget. Commits c4379ed5b, 8e86b94e2, fdc5184c3, c87124e4a, 92c375f7a, 15f5d085b and 9f3847f9c. Traces to Goal "Replace the package's narrow tests … with a few broad flow tests".
2. Farm test cut: `farmrun`, `farmattempt`, `farmroute` and `pair` integration tests, plus the rerun-cause rows in `farmroute_test.go`. Commits fa8232de2, 868ef6f69 and f8049b9c8. Traces to the entry "The farm test files join the cut after farm-language-seam lands". The pair file is a package narrow test, so it also falls under the Goal's cut.
3. Rules moved into pure functions with tier-0 rows. Traces to Goal "A rule whose corners need tests moves into a pure function or table, tested by rows at tier 0".
   - Functions: `callExit`, `callFailures`, `gateLoadRefusal`, `dropUnconcernedWatched`, `farmStatusOf`.
   - Row files: `run_test.go`, `scope_test.go`, `only_test.go`, `detachrun_test.go`, `farm_test.go`, `trx_test.go`, `tierrun_test.go`.
4. Injectable waits, commit 8d11abb7a: `slotPoll` through `cli.go`, `detachfront.go` and `run.go`, plus `shuttleengine.AwaitAnyEvery` with its doc and test edits. Traces to the Goal's Why (the package's test time) and its "Replace … narrow tests" point. Flows cannot share fixtures cheaply while each step waits out a 1 s or 2 s production poll, and `PATTERN-test-speed` and the testing rules require production durations to be injectable. Production values are unchanged: `frontPollPeriod = time.Second` and pool `defaultPoll`. Enabling scope, so no finding.
5. File splits, commit b71b629aa: `closing.go`, `guardscan.go`, and the verb-name helpers moved to `detachrun.go`, with the `filelength_test.go` ratchet entries lowered. Forced by changes 3 and 4, which added lines to `run.go`, `scope.go` and `detachfront.go`. Those files sit on the `PATTERN-file-length` ratchet and may only shrink.
6. Comment line breaks, commit e92a83249. Forced by the comment lint on changes 1–5.
7. Merge of main, commit 599f13d21. Traces to the entry "The farm test files join the cut…", which says to bring main in before the farm cut.

**Decisions and the changes that build each**

- Goal, measure before: done in `summary.md` (Measurements table, `7c522b881`). No diff change is expected.
- Goal, replace narrow tests with broad flows: changes 1, 2 and 4.
- Goal, move rules to pure functions with tier-0 rows: change 3.
- Goal, keep data-loss and regression guards: no change carries this on its own. Whether each guard is still reached belongs to the code-tests lens, not this one.
- Goal, measure after: done in `summary.md`. Before and after runs total seven, inside the run cap.
- Goal, lower `package_budget_exempt` through the parent: the parent makes this change, outside the diff. `summary.md` says the entry "is not changed here". No diff change is expected, so no finding.
- Goal, Report: `summary.md` has the before and after medians, the top-level test counts (150 → 176) and the list of behaviours nothing still reaches.
- Entry "Timing runs and the farm test files": its run budget is respected. Its "farm files untouched" ruling was replaced by the next entry.
- Entry "The farm test files join the cut after farm-language-seam lands": change 2 after change 7. The merge base, 17b00ba3a, is "Farm: one language seam…". No commit before the merge touched `farm*_test.go` or `pair*_test.go`. `summary.md` names the ordering under Design decisions.
- Entry "One non-timing gate run before the after runs": no diff change is expected. `summary.md` mentions a plain tier1 run at `fa8232de2`.

**Findings**

None. Every change traces to a Goal point or an added entry, or is forced by one, and every decision that expects a diff change has one.

Throwaway repositories created: none.

Tool calls:
1. `git log` of the merge commit's second parent, filtered for farm, and of the commits before the merge touching `farm*_test.go`, `pair*_test.go` and `internal/shuttleengine`. My context lacked whether farm-language-seam was in the merge base and whether any farm test file was cut before main was merged in.

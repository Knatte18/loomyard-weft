```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes, one concrete input each.

**Per function or branch: the case I ran, and the result**

- **`newBudgetPolicy`**
  - `PackageBudgetSec` 0 gives `off`: correct.
  - `copies > 0` or `checkoutRoot` gives `off`: correct.
  - A `finalize` call with `diff` false and an empty `tier0Base` gives `droppable`; `--diff` gives not droppable: correct.
- **`budgetOf` / `overBudget`**
  - A package at exactly its budget (1.0 against 1) is not over, since the test is `>`. A failed package is skipped: correct.
- **`judgeBudget`**
  - An exempt package at or under the default in a droppable call gets the droppable notice: correct.
  - Untouched and over: notice. Touched with a nil re-run: finding, void "no re-run took place". Touched with a voided re-run: finding with `RerunVoid`: correct.
  - Re-run at or under the budget: rerun-under notice: correct.
  - Both runs over, re-run lower: finding, slowest tests taken from the re-run: correct.
  - Both runs over, re-run higher: first time and its tests counted, both times recorded: correct.
- **`rerunTime`**
  - Nil re-run, a voided one, a failed package, an unmeasured package: correct.
  - The failed-package branch misreports a package-level failure as "a test of it failed in the re-run". Finding 1.
- **`slowestTests`**
  - Empty map gives an empty slice, and `BudgetFindingLine` then says "no top-level test of it passed". Seven tests are cut to five, ties broken by name: correct.
- **`noticeLine`**: all three kinds: correct.
- **`checkBudget`**
  - Policy off, vet step, nil times, refusal, build failure, no verdict, a persistent shortage, crash or pressure stop, a cancelled context: each returns early, correct.
  - A first run that exited 0 with one touched package over gives a budget-only result: correct.
  - A first run that already failed a test elsewhere gives the finding without budget-only: correct.
- **`budgetRerun`**
  - `narrowToPackages` returns false: void, correct.
  - The rerunner returns a cause (a slot acquire failure): void, correct.
  - The re-run fails a test: the failure is merged and the exit code taken from the re-run: correct.
  - The re-run fails at package level with no failed test (exit 1, `Failures` empty, no stray file): the failure is not merged and the result is budget-only. Wrong; finding 1.
  - The re-run times out and leaves a stray file: the void return comes before the stray check, so the stray file is never reported. Wrong; finding 2.
- **`budgetRerunVoid`**: cancel, refusal, no verdict, timeout, process cap, memory stop, shortage, crash, nil times: correct.
  - Exit 1 is not read as a crash, since the signal lookup is `CrashSignals[-127]`. That is what lets finding 1 through.
- **`narrowToPackages`**
  - A command without targets: false, correct.
  - A package equal to its module path gets target `.`; a sub-package gets `./rel`: correct.
  - Duplicate invocation directories are deduplicated: correct.
  - It keeps `args`, `skip` and `held`, so the `-skip` filters and `//lym:only` holds stay. It drops `coveredTiers`, which only splits off cached shares, so the tier's own command still covers those tests: correct.
  - The `invocation` fields it drops (`terms`, `partial`) are dotnet-only: correct.
- **`rerunInSlots` / `rerunOnOwnSlots`**
  - The environment comes from the held lease. An `AcquireSlots` error becomes the void cause, and the lease is released by defer: correct as code. The departure from D3 is the handler's to judge.
- **`hostOf`**: the record's host first, else the machine name, else "this machine" with a warning, cached: correct.
- **`touchedPackages` / `touchedDirs`**
  - Outside a hub: none. A merge-base error: warning, none. No parent branch: none. A `ChangedPaths` error: warning, none. All correct.
  - Renames list both paths (`parseChangedPaths` yields both for R and C): correct.
- **`owningPackageDir`**
  - `pkg/testdata/x.json` maps to `pkg`, `pkg/_fix/a` maps to `pkg`, and a root `go.mod` maps to root: correct.
  - A file deleted from a removed package directory (`internal/x/sub/a.go`, `sub` gone): `holdsGoFile` fails on the missing directory, so the walk climbs to `internal/x` and marks that package touched. Wrong; finding 4.
- **`budgetRuns.add` / `printLine`**: budget-only end, mixed end, a failed end without findings, a blocked end, and lints setting `othersStand`: correct. The line is printed on both the halt and the normal path: correct.
- **`runFarm`**: with no rerun cause it releases the lease and then runs `checkBudget`; on cancel `checkBudget` returns early. With a cause, the earlier path is kept: correct.
- **`rerunAfterFarm`**: `checkBudget` runs with the rerun's lease still held: correct.
- **`runGreenAware`** (local path): `checkBudget` judges the result `retryTier` returns, after `recordFirst` wrote the first record: correct. A budget-only end has a non-zero code, so no green `recordPass`: correct.
- **`report` (run.go)**: `budget` and `budgetOnly` carried into `runEnd`: correct.
- **`goJSONCounter.observeBudget`**
  - A real pass adds `Elapsed`, and the same package over two commands sums: correct.
  - A package-level `(cached)` output line before its pass leaves it unmeasured, and a `start` event resets the cached flag: correct.
  - A cached replay re-emits test-level pass events before the `(cached)` line, so cached test times enter `tests`. Wrong, minor; finding 3.
- **`PackageTimes`**: a deep copy under the lock, nil when no event came: correct.
- **`decodeBudgetExemptions`**
  - Empty package: refused. `budget_sec` missing, "-5" or "1.5": refused. The string "600": accepted. A duplicate: refused, also when its first entry was dropped. An entry at or under the default: dropped with a warning. All correct.
- **`decodeConfig`**: a negative default is refused: correct.
- **`runReport`** droppable list: the newest record wins, untouched notices are ignored, slug and `--since` filters apply, the list is sorted by package: correct.
- **`BudgetLine`**: packages deduplicated and sorted, the `stand`/`none` word set right: correct.
- **`BudgetFindingLine`**: void and non-void forms: correct.
- **`WithoutBudgetLines`**: indented finding lines are dropped: correct.

**Findings**

1. **MEDIUM**, design, `internal/gatecli/budget.go:261` (`budgetRerun`) and `:163` (`rerunTime`)
   - **Summary:** a budget re-run that fails at package level with no failed test is reported as budget-only, and its failure is never surfaced as a failure.
   - **What happens:** take a re-run that exits 1 from a `TestMain` exit, a test-binary build failure or an init panic. It has `Failures` empty and no stray line, so the failure branch never fires. `budgetRerunVoid` doesn't void it either: `runnerCrash` maps exit 1 to no signal (tierrun.go:655-660). The package is `failed`, so `rerunTime` voids it with the false text "a test of it failed in the re-run". `checkBudget` then marks the result budget-only (budget.go:238-241).
   - **Why it matters:** downstream sites halt instead of handling a real failure. D3 wants a failing re-run to fail the call on that failure, with a mixed result.
   - **Evidence:** budget.go:261-276, 163-164, 238-241; tierrun.go:655-660; counters.go:883-884.
2. **MEDIUM**, design, `internal/gatecli/budget.go:264-266` (`budgetRerun`)
   - **Summary:** a voided re-run drops its stray-file failure, so the file escapes the stray check for good.
   - **What happens:** `runTierChecked` sets `strayLine` and exit 1 (tierrun.go:190-201). When `budgetRerunVoid` is non-empty (timeout, process cap, memory stop, shortage, crash), `budgetRerun` returns before the stray check at budget.go:267. The stray line reaches only the log, not the causes or the failure report. The next call's `before` listing already holds the file (farmroute.go:235, run.go:787), so it is never flagged.
   - **Evidence:** budget.go:258-267; tierrun.go:190-201.
3. **LOW**, design, `internal/gatecli/counters.go:885-889` (`observeBudget`)
   - **Summary:** a cached result's replayed test-level passes add to the package's top-level test times.
   - **What happens:** the cached flag is set only once the package's `(cached)` output line is read, and `go test` replays test events before that closing line. A package measured in one command and answered from the cache in another gets inflated slowest-test times in its finding. D2 says cached events add no time.
   - **Evidence:** counters.go:874-890.
4. **LOW**, design, `internal/gatecli/budget.go:426-439` (`owningPackageDir`)
   - **Summary:** a file deleted together with its package directory marks the parent directory's package as touched.
   - **What happens:** `holdsGoFile` returns false for a directory that no longer exists, so the walk climbs to the nearest parent that holds Go files. An untouched over-budget parent package is then re-run and can fail the call, against D3's "no dependents added".
   - **Evidence:** budget.go:434-437, 441-446; impactset/derive.go:40-47 (deletes and renames list the old path).

**Tool calls**

1. `grep` of the `invocation` struct in tiers.go and of `parseChangedPaths` in impactset/derive.go: my context lacked which invocation fields `narrowToPackages` drops and whether renames list the old path.
2. Read of tiers.go:43-87 (the `tierRun` struct): my context lacked where the `-skip` and `//lym:only` filters live, to confirm the narrowed re-run keeps them.

I created no throwaway repository.

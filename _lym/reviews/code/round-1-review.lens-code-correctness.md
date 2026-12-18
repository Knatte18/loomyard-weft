```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete case and recorded whether the result is correct.

**Cases run**

- **`testsChangedOf`** (`internal/gatecli/budget.go:476`)
  - Empty packages: returns nil without reading git. Correct. This keeps `report`'s per-run call free for carried runs and runs with no findings.
  - `e.touched` already set by a caller, with `touchedTests` nil (`farmroute_integration_linux_test.go:444`): reading the nil map gives "none". Correct.
  - `!inHub`, or a merge-base or diff error: `touchedTests` comes back empty. Correct in effect, because no package counts as touched then, so there is no finding and no budget line.
  - Package whose `a_test.go` changed: listed. Correct.
- **`touchedDirs` test-file classification** (`budget.go:515-520`)
  - `internal/x/a_test.go`: marks `internal/x`. Correct.
  - Deleted test file: marks its directory. Correct.
  - `internal/x/testdata/golden.txt`: `owningPackageDir` lifts it to `internal/x`, so the package counts as touched. `IsAnyTestFile` is false for it, so `touchedTests` stays unset. **Wrong statement** (finding 1).
- **`budgetRuns.add` / `printLine`**: two tier runs naming the same package, with tests changed in one of them. `BudgetLine` sorts and compacts both lists. Correct.
- **`report`'s `budgetUnconfirmed`** (`run.go:887`)
  - Passing run whose only entry is a `CostUnconfirmed` one: the pass is not carried. Correct.
  - Failing run that also has `CostUnconfirmed`: exit is non-zero, so nothing changes. Correct.
- **`confirmed`** (`ratchet.go:176`)
  - Rerun nil or void: overrun stands and `loaded` is nil. Correct, unchanged.
  - CPU rise with the rerun inside the allowance (`index&lt;0`): dropped. Correct.
  - CPU rise repeated on the same host at `hostBusy` 0.5 (the `&gt;=` boundary): goes to `loaded`. Correct, and matches `judgeBudget`'s `&gt;=`.
  - CPU rise across hosts: stands, and `hostBusy` is 0 there anyway. Correct.
  - Repeated count rise plus loaded CPU rise: `finding` keeps the count and `loaded` keeps the CPU rise, at the lower measured value. Correct.
- **`checkCosts` branches** (`ratchet.go:243-265`)
  - Only CPU, loaded: one loaded notice, a `CostUnconfirmed` entry, no finding, exit stays 0. Correct.
  - Loaded CPU plus repeated count rise: loaded notice and a count finding. The run fails as budget-only, and the closing line names the package. Correct.
  - Loaded CPU plus a count rise the rerun cleared: the loaded notice prints and the "came in within it" notice is skipped. **The cleared count rise appears on no line** (finding 3).
  - Nothing loaded, all rises cleared: the old notice prints. Correct.
  - `rerun.hostBusy` is dereferenced only when `loaded` is non-empty, which needs a non-nil rerun. Safe.
- **Finalize measurement after a loaded pass**: `addMeasurement` keeps the first run's loaded CPU time. `foldPackage` (`baseline.go:206`) keeps the lower CPU time, so the baseline cannot rise from it. Correct.
- **`BudgetLine`**
  - `testsChanged` nil gives `tests changed: none`. Correct.
  - Duplicates are sorted and compacted. Correct.
- **`FindBudgetFindings`**
  - New line: packages, `OthersStand=false`, `TestsStated`, `TestsChanged` all parse. Correct.
  - Old line without the clause: `TestsStated=false`. Correct.
  - Line with neither others word: `others` is " way forward: …", which reads as standing, and the tests clause is unstated. Correct.
  - An old binary reading a new line: its cut of `others` at ";" still gives `none`. Correct.
- **`riseDecimals` / `measureText`**
  - All figures whole (40/36/30): digits 0. Correct.
  - 3.46/3.45/2.3: digits 2, giving "3.46, 0.01 past the 3.45 … 2.30". Correct.
  - Measured 6.04 with a whole allowance of 6: digits 2, giving "6.04, 0.04 past the 6". Correct.
  - 3.36/3.34, where the margin "0.0" rounds to zero at one decimal: moves to 2. Correct.
  - Margin around 1e-7: falls back to -1, the shortest exact form. It reads apart but is long. Acceptable.
  - CPU baseline 0.03, allowance 1.03, measured 1.5: digits 1, so the baseline prints "0.0". **The baseline reads as zero** (finding 2).
- **`verifytree.budgetLine` / `BudgetStop`**
  - Unreadable log: zero facts, and the stop says nothing about tests. Correct.
  - Stated with none: "edits no test file of them". Stated with a list: names the packages. Correct.
- **`detachfixer.endedBudgetOnly`**: same truth table as before. Correct.

**Findings**

1. **MEDIUM, design.** `internal/gatecli/budget.go:518`: the stop says "the change under test edits no test file of them" when the change edits only the package's `testdata` fixtures.
   - Evidence: `owningPackageDir` lifts a `testdata` path to the package (`budget.go:530-546`), so the package counts as touched. `IsAnyTestFile` matches only test-file patterns (`langtable.go:536-539`). The language table names `testdata` as a fixture directory (`languages.yaml:12` `fixture_dirs: [testdata]`).
   - Effect: `BudgetStop` (`verify.go:183-184`) tells the operator the tests were left alone when their fixtures changed. That is the case the clause exists to tell apart from host load.
2. **LOW, design.** `internal/gateslot/budgetrecord.go:83-95`: `riseDecimals` sets the decimals by measured, allowed and margin alone, so a small non-whole baseline prints as zero.
   - Example: CPU baseline 0.03, allowance 1.03 (from the `cpuFloorSeconds` floor), measured 1.5 renders as "CPU seconds 1.5, 0.5 past the 1.0 a baseline of 0.0 allows".
   - Evidence: `ratchet.go:138` computes the allowance as `max(base*factor, base+cpuFloorSeconds)`; `measureText` is at `budgetrecord.go:98-104`.
3. **LOW, design.** `internal/gatecli/ratchet.go:253-259`: when a loaded CPU rise sits beside a count rise that the rerun cleared, the cleared rise appears on no stderr line or log line.
   - Cause: the "re-run came in within it" notice is suppressed whenever `loaded` is non-empty, and the loaded notice renders only `RisesText(loaded)`.
   - Before this change, the within notice listed every rise of `overrun`. Now a reader no longer sees that the count rose in the first run.

Tool calls:
1. Grepped where `Languages` is set in the gate config, and the `budgetOthersClause` and `budgetLineWayForward` constants. My context lacked the config loader's assignment and the constants' literal text, which the parse trace needed.

No throwaway repository was created.

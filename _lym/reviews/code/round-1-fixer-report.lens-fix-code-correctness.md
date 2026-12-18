```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: I traced the code the fix changed (`confirmed`, the `checkCosts` notice, `risesWithout`, `touchedDirs`, `riseDecimals`) and the two tests it added or changed.

**No findings.**

- **`confirmed`, F1:** Take a first run on `neve` with CPU 7 against a baseline of 4, and a re-run on `septim` with CPU 5.
  - `onRerunHost` is true because `septim` holds a baseline of 6.
  - The CPU rise falls through to the `secondRises` lookup, which `overruns` already judged against `septim`'s baseline: allowance max(9, 7) = 9, so 5 is within it.
  - The lookup finds no match, so the rise is dropped and no finding is recorded. That is the intended result.
  - On `kiln` there is no baseline, so the rise still stands. The existing row, renamed, still covers that.
  - `baselineOf` is called with the same tier number that `overruns` used, so the two judgments agree.
  - A same-host re-run keeps its old path, because the added `!onRerunHost` term only matters when the hosts differ.
  - On a farm re-run `hostBusy` is 0, so no re-run on another machine can be wrongly treated as loaded.
- **`checkCosts` and `risesWithout`, F6:**
  - Every rise cleared with nothing else listed, as before: `cleared` equals all of `overrun.Rises`, so the old notice text is unchanged.
  - Count rise cleared beside a loaded CPU rise: the notice now lists the count rise, and the unconfirmed notice lists the CPU one.
  - Count rise cleared beside a standing CPU rise: the notice lists only the cleared one, and the finding is recorded.
  - No re-run, or a void one: `confirmed` returns `overrun` unchanged, so `cleared` is empty and no notice prints.
  - Matching is by `Measure`, which is unique per overrun, and `slices.Clone` keeps the original slice from being mutated.
- **`touchedDirs`, F3:** A path under `testdata/` splits into the segment `testdata`, which matches the Go row's fixture directory, so `touchedTests` is set. A root-level file gives the segment `.`, which never matches. `FixtureDirsOf` is read once before the loop. Nothing tests this branch. It would need a git-backed fixture, and the test-economy rule does not require one.
- **`riseDecimals`, F7:**
  - Baseline 0.03, allowance 1.03, measured 1.5: at one decimal the baseline reads `0.0` and is rejected. At two decimals it gives `1.50`, `0.47`, `1.03` and `0.03`, which matches the new row.
  - Whole baselines skip the new term.
  - A tiny non-whole baseline never reads as non-zero, so it falls to -1, each figure's shortest exact form, and `measureText` handles that.
  - The new row fails with the clause removed. The fixer's red-check showed `a baseline of 0.0` in the output.
- **New and changed test rows:** The `septim` row's re-run totals are 40 processes, 30 git calls and CPU 5, which are within the baselines, so exit 0 and no findings match its expectations. The fixer's red-check failed it with the `!onRerunHost` term broken and the tree was restored clean.

Throwaway repositories created: none.

Tool calls beyond the context: none.

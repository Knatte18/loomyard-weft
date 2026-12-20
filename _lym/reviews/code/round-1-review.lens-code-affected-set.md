```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for everything outside the changed lines that calls, reads or describes it, and checked whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered**

- **`TestShedVerbs_StaleStampReconcilesBeforeALoomRecipeArms` deleted, folded into the step `staleStampReconcilesBeforeALoomRecipeArms`:**
  - Code and test references: none left anywhere in the tree. `internal/shuttleparity/stalestamp_integration_test.go` is a separate test in another package and is unaffected.
  - Docs: `docs/research/speed/test-time-measure-2026-11-27/report.md:187`, its `calls.tsv:270`, `docs/research/speed/test-time-remeasure-2026-12-06/report.md:310`, `packages.tsv:45` and `calls.tsv:306` name the old test. All are measurement reports of a past run, which the prose rule exempts, so they are covered.
  - Rules: `PATTERN-test-speed` requires a test count no higher than the merge base's. The count falls from 18 to 17, so it is covered.
  - Commits: no `Loosened-Check:` trailer is needed, because the folded step keeps every assertion of the old test word for word (diff lines 557–566 against the step at `parity_test.go:229-238`).
- **`seedLoomStatus` signature changed from `cwd` to `location`:** its only callers are in `parity_test.go` (lines 284, 309, 375), and all of them are updated. Covered.
- **`holdRunLock` added:** it lives in a `_test.go` file, so `PATTERN-test-only-code` holds. Covered.
- **`seedBattenRefusedOutsidePrime` signature changed (`*hubforge.Hub` to `*parityFixture`):** its only caller is the step table at `parity_test.go:442`. The file header at `seed_integration_test.go:1-3` still holds. Covered.
- **Per-step pairs replaced by one shared pair, seeded once in the scenario setup with `shedrun.WriteSeed`:**
  - The new file header at `parity_test.go:13-16` is updated. Covered.
  - The `testmain_integration_test.go` header ("parity_test.go builds a real hub") still holds. Covered.
  - The `seedRunForTest` doc comment at `parity_test.go:69-71` is left wrong. This is the finding below.
- **`docs/benchmarks/test-package-cost-ranking.md:73` (shedcli 329/329, 18 tests):** the file declares itself a measurement report, so it needs no update. Covered.
- **Declared PATTERN changes:** the directive declares none, so nothing is raised.
- **Commit messages:** none of the three commits carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. Covered.

**Findings**

1. **LOW, consistency, `internal/shedcli/parity_test.go:69-71`.** The `seedRunForTest` doc comment still says "Every case driving a verb through "lym shed" calls this first". After the diff, the loom-side steps no longer call it: the scenario setup seeds the shared pair through `shedrun.WriteSeed` (`parity_test.go:426`). Only the batten steps call it now (`parity_test.go:246`, `parity_test.go:339`). The diff rewrote the file header for the new seeding (`parity_test.go:13-16`) but left this comment stale.
   - Fix: describe `seedRunForTest` by what it does, writing a run-id's seed under a pair, and drop the claim that every case calls it.

**Tool calls**

- A grep for the deleted test's name and file, the old pair slugs, and callers of the changed helpers outside `parity_test.go`, plus the headers of `testmain_integration_test.go` and `seed_integration_test.go`: my context had no search outside the changed file.
- A read of the `docs/benchmarks/test-package-cost-ranking.md` shedcli row and its preamble, plus its git log: to check whether that doc is a measurement report that needs no update.

I created no throwaway repository.

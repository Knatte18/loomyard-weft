```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each thing the diff changes, I looked for what reads or asserts it.

**What the diff changes, and the set each change touches**

1. **The test's body: subtests become ordered steps over one hub, with the new `pairBoardEntry` const and the per-step resets.**
   - Callers and refs: a repo-wide grep for the test name, `pairBoardEntry` and the file name finds only the file itself. Covered.
   - Docs: two measurement reports name the test with a time, `docs/research/speed/test-time-measure-2026-11-27/report.md:192` and `docs/research/speed/test-time-remeasure-2026-12-06/report.md:329`. Measurement reports are exempt from staleness. Covered.
   - The `PATTERN-test-speed` rule "Tests run in parallel" (`pattern/PATTERN-test-speed.md:290-291`) lets a test skip `t.Parallel` when it touches a shared fixture, and asks for a comment that names that state. The sequential subtests touch the shared hub. The new doc comment ("runs its steps in order over one hub and its pair task1") names it. Covered.
   - `PATTERN-test-isolation` and `PATTERN-test-stand-ins`: the test still builds its hub through `hubforge` and uses no stand-in. Covered.
   - Declared PATTERN changes: the directive declares none. Nothing to check.
   - Stencils: the diff changes none. Not applicable.
2. **The `PauseHolds` checks move ahead of the steps.** No outside reader. Covered.
3. **The commit message and the change description against the repository's records.**
   - The commit has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: it loosens no check and fixes no bug.
   - The top-level test count does not match the repository's own record. That is the one finding below.

**Findings**

- **LOW · consistency · `_lym/landing/summary.md`, Measure table, row "Top-level tests | 22 | 22"**
  - The summary gives 22 top-level tests before and after.
  - The repository's ranking, `docs/benchmarks/test-package-cost-ranking.md:57` (header) and `:72`, records `internal/runpusher` with 24 top-level tests.
  - The package's `_test.go` files declare 24 `func Test…` functions, not counting `TestMain`: the per-file grep counts sum to 25, and `testmain_test.go` contributes the 1 that is `TestMain`.
  - Fix: change both cells to 24, or name the source that gives 22.

Tool calls:
1. Grep for the test name, `pairBoardEntry`, the file name and the ranking row. My context had no search for references outside the file.
2. Grep of the `PATTERN-test-speed`, `PATTERN-test-isolation` and `PATTERN-test-stand-ins` background files for parallel and flow rules. The manifest did not include these files.
3. Read of the ranking doc's intro and `PATTERN-test-speed` lines 284-296, for the column meanings and the parallel rule's text.
4. Read of the ranking table's header, to learn what the column holding 24 means.

I created no throwaway repositories.

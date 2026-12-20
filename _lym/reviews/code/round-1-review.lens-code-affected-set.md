```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens review of commit `e5b3085d`, covering what the deleted re-render test and the moved step force outside the changed lines.

**Per change: the affected set, covered or not**

1. **Deleted `boardrefresh_integration_test.go`, including `TestConfigWriteRerendersTheBoard`.**
   - References elsewhere: three files under `docs/research/speed/test-time-remeasure-2026-12-06/` still name the test (`report.md:284`, `packages.tsv:19`, `calls.tsv:255`). That study records one dated run, so the rubric's measurement-report exception applies. Not a defect.
   - `docs/benchmarks/test-package-cost-ranking.md:81` gives `internal/configcli` as 202/202 with 16 tests. That is a ranking measured at a point in time, so the same exception applies. Covered.
   - Fixtures: the deleted test used `hubforge.Shape{Anchor: "."}`, the same shape `TestConfigOverRealHub` keeps, so no hubforge shape is left unused. Covered.
   - Production behaviour that the test pinned: `refreshBoardAfterWrite` and `touchesBoardSetting` (`internal/configcli/configcli.go:856-879`) and the doc text at `doc.go:112-118`. The new step still asserts all of it. Covered.
2. **New re-render step in `TestConfigOverRealHub`, plus its top-level doc comment.**
   - The doc comment's new behaviour line and its updated no-`t.Parallel` reason (`configcli_integration_test.go:48-51`) match the step. Covered.
   - The file header (`configcli_integration_test.go:1-2`) is still accurate: end-to-end tests over a `hubforge.CopyHub` fixture. Covered.
   - Board-file ownership: the step leaves rendered board files untracked. The only later step, Seed-Child at line 896, runs with `BOARD_SKIP_GIT=1` and does not inspect Bolt status. No reader is left wrong.
3. **`profiles.yaml` restore in the retired-keys reconcile step (lines 701-710).**
   - Its readers in that step, `profilesBefore` and `runprofile.Load`, run before the cleanup, so the step's checks are unchanged.
   - The later readers are the tapestry-to-arras step, which does not touch profiles, and the new step's `profiles` row, which needs the restore. Covered.
4. **Repository rules.**
   - `PATTERN-test-speed`: no new top-level test is added, the rows stay rows, and the package's test count goes down. Holds.
   - `PATTERN-test-isolation` and `PATTERN-test-only-code`: no new support code. Hold.
   - `PATTERN-research-preamble`: the change does not act on, decline or replace any study under `docs/research/`, so no preamble update is due.
   - Declared PATTERN changes: the directive declares none, and the diff touches no `PATTERN.md`. Nothing to raise.
5. **Commit messages and departures.** The one commit carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. No assertion is widened, and every row keeps its arguments, `wantRender` and `wantPage`. Nothing is required.

**Findings:** none.

**Throwaway repositories:** none created.

**Tool calls:**
- Searched the repo for `TestConfigWriteRerendersTheBoard` and `boardrefresh_integration_test`, because my context had no docs or fixtures that reference the deleted test.
- Searched yaml, md, json and go files that name `internal/configcli`, and read its row in the cost-ranking doc, because my context had no baseline or config files that name the package.

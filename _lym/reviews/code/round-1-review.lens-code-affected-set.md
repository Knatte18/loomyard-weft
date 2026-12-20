```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each thing the diff changes, I found what calls, reads or asserts it and checked whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered:**

- **Deleted `render_integration_test.go` (`TestRender_WritesAtTheAnchorAndLeavesNoUntrackedFile`):**
  - Code and test references: none remain outside `internal/heddleengine`.
  - Docs that name it: `docs/research/speed/redundancy-candidates-survey-2026-11-16/data/redundant/internal_heddleengine.json` and `docs/research/speed/redundancy-confirmed-survey-2026-11-16/data/redundant/internal_heddleengine.json`.
    Both are dated measurement records, which prose's measurement-report exception covers, so they need no edit.
  - Covered.
- **Deleted `TestCloneAndWire_RendersThePrimeThroughTheHeddleSeam`, replaced by `TestAnchoredHub_RenderAndClone`:**
  - Its only mention is `docs/research/speed/test-time-remeasure-2026-12-06/report.md:313`, a dated measurement report, so it is exempt.
  - No gate, yaml or code reference.
  - Covered.
- **New `requireRenderAtPrime` and `renderedFiles`:**
  - Used only inside `seam_integration_test.go`, from both flows.
  - `PATTERN-test-only-code` is met because they sit in a `_test.go` file.
  - Covered.
- **`pushHeddleFile` now called with the hub itself (doc changed), `pullBolt`, `stripExcludeLines`:**
  - No callers outside `seam_integration_test.go`.
  - The `pushHeddleFile` doc still matches what it does: it clones `hub.RecordsBare` and pushes the hub's board branch.
  - Covered.
- **`hubforge.CloneSecond` and `hubforge.NewHub` no longer used by this package:**
  - `CloneSecond` still has callers in `fabriccli`, `shedengine`, `fabricengine` and `machinecli` tests, and it lives in the test-support package, so `PATTERN-test-only-code` holds.
  - Covered.
- **`sharedBase` closure removed, `commitStore` and `originStoreCommit` callers changed:**
  - No callers outside `boltreplay_integration_test.go`.
  - The file header and the test's doc comment were updated: "Its hub is …", and its second step captures the logger.
  - Covered.
- **The package's test count under `PATTERN-test-speed`'s "A package holds to its test count" (top-level functions plus textual `Run` calls):**
  - Before: `TestRender` 1+1, `TestCloneAndWire` 1, `TestSeam_PullTakeIn` 1, `TestBoltReplay` 1+2, which is 7.
  - After: `TestAnchoredHub` 1+2, `TestSeam_PullTakeIn` 1, `TestBoltReplay` 1+2, which is 7.
  - The package does not go over its baseline, so no baseline raise is needed.
  - Top-level tests drop by one, from 25 to 24, which matches the summary.
  - Covered.
- **`docs/benchmarks/test-package-cost-ranking.md:70`, the heddleengine row (428/428, 25 tests):**
  - It is a ranking taken from a measured run, which the measurement-report exception covers, so the diff need not edit it.
  - Covered.
- **`PATTERN-test-speed` "Tests run in parallel" for the new non-parallel flows:**
  - Both flows touch process-global state: the worktree seam, the Bolt replayer and the logger capture.
  - The file header and the doc comment say why.
  - Covered.
- **Commit messages and departures:**
  - Neither commit, `6a298e5c` or `ebf3d64c`, carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
  - Commit `6a298e5c`'s message matches the diff.
  - Nothing to judge.
- **Declared PATTERN changes:** the directive declares none, and the diff does not touch `PATTERN.md` or `pattern/`.
  - Covered.
- **Stencil wording:** the diff changes no stencil.
  - Not applicable.

**Findings:** none.

**Throwaway repositories:** none created.

**Tool calls:**
1. A grep over `internal/heddleengine` for other callers of the changed helpers, a grep of `docs` for the test names, and a check that `PATTERN.md` exists. My context had no search for references outside the diff.
2. The heddleengine row of `docs/benchmarks/test-package-cost-ranking.md`, plus a grep of the test pattern backgrounds for rules on clones, flows and parallelism. My context had neither the row nor those backgrounds.
3. A grep for the remaining callers of `hubforge.CloneSecond`, plus `PATTERN-test-speed` lines 400–440 on the package test count. My context had neither.

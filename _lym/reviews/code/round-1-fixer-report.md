---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Round 1 fixer-report

F2 is `decision`-class and left to the parent; no ruling on it reached this round.

## Changes

- **F1** (`_lym/landing/summary.md`, Measurements; not committed, as it lives under `_lym`):
  the four runs' output was still on disk under `.lym/gate/detach/88288faec267b91b/`, so no rerun was needed.
  The section now names the command each run used, `lym gate test --gate finalize --host local --no-carry ./cmd/lym`, whose tier2 run covers tiers 0 to 2.
  It also names the commit each side ran at: each run's `tree.json` holds the tree of `d92d50719` (before) or `a505a6549` (after).
  A new column gives the tests that passed in each run, 99 top-level (520 with subtests), taken from each run's stdout.
  The text states that every run passed `TestNoDeniedRecovery_ScannedSurfaceHasNone` and `TestWebsterRetiredSteps_ScannedSurfaceHasNone`.
  It also states that the `finalize` filter left out `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (self-check change).
  `lym loom validate-description` passes.
- **F3** (`internal/testkit/scankit/scankit_test.go`, commit `f99b0deb9`): `TestWalk_FileContents` first takes `imports := f.AST(t, parser.ImportsOnly)`,
  then asserts that `f.AST(t, 0)` is not that tree and has one declaration.
  Red-checked: with `File.AST` keyed to one map slot for every mode (first-mode-wins), tier0 failed at `scankit_test.go:101` (`AST(0) returned the ImportsOnly tree`) and `:104` (`AST(0) has 0 declarations; want 1`).
- **F4, F5** (`cmd/lym/norecoverydeny_test.go`, `cmd/lym/websterretiredsteps_test.go`, commit `e0afcc0c4`):
  each text walk's count is kept in `textScanned` and floored on its own, at 100 (`no-denied-recovery text surfaces`) and 10 (`webster retired-steps text surfaces`).
  The combined floors are kept.
  `moduleDirsWithPrefix` calls `t.Fatalf` naming `internalDir` and the prefixes when no directory matches, and its doc comment says so.
  Red-checked in one tier0 run:
  - with both text walks set to `Exts: []string{".nomatch"}`, both new floors failed (`scanned 0 file(s), want at least 100` / `want at least 10`);
  - with `retiredStepsGoModulePrefixes` set to `nosuchmodule`, `TestWebsterRetiredSteps_ScannedSurfaceHasNone` failed with `no directory under …/internal starts with any of ["nosuchmodule"]`.

  Every break was restored, and `git status` was clean before the self-check.

The tier0 gate on the three changed tests is green, and `lym loom lint-comments` is clean.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM, F1's sentence "no run skipped or failed a test" overstated the runs, since the `finalize` filter left out `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` before `go test` ran: fixed as proposed. The sentence now names the left-out test and limits the no-skip claim to what `go test` reported.

## Disputed

None.

## Deferred

None.

## Rulings

None.

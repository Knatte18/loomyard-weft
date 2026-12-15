---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer-report, round 1

F2 is a `decision`-class finding held by the parent, so it is left out.

## Changes

- **F1** (commit `16d5046ba`): `TestWatch_RecordsTheThresholdsOfTheConfigItLoads` in `internal/orchcli/watch_test.go` now writes the worktree-layer `threshold_tokens: 160000` through `configengine.Set` over `orchengine.ConfigSpec()`, and fails on its error.
  The `os.MkdirAll` of the config directory stays.
  Red-check: with the `watch.go` config reload broken so it never reports a load, the test ran and failed with "recorded hard threshold = 1234; want 160000".
  The break was restored; `git diff` of `watch.go` is empty.
- **F3**: `_lym/landing/summary.md` gains a bullet under `## What changes` on the overview's orch line, its fallback and the killed-watcher case.
  `lym loom validate-description` reports ok.
  The file sits under `_lym`, so no commit covers it.

Gate: `lym gate test --guards ./internal/orchcli` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, disputed (`every fix worse`): `internal/battencli/overview_test.go:775` writes orch.yaml by hand, which is outside the review's finding.
  Its row at `internal/battencli/overview_test.go:768` writes the deliberately invalid `cycle_mode: bogus`, which `configengine.Set` would refuse.
- fix-proposal: no findings.

## Disputed

- fix-code-consistency LOW (not a review finding), ground `every fix worse`: the rows of the overview test need invalid config content that `configengine.Set` refuses; evidence `internal/battencli/overview_test.go:768`.

## Deferred

None.

## Rulings

None.

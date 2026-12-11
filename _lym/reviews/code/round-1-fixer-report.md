---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- **F1** (commit `3f5e7c27c`): the `routedPrefix` comment in `internal/haltnote/haltnote.go` now names the route as a routed row's last field.
- **F2** (commit `2712ebcd4`): the folded-row case of `TestRenderParse` in `internal/haltnote/haltnote_test.go` now folds a `stuck` row.

`lym gate test ./internal/haltnote` passed with both changes, and `lym loom lint-comments` reported ok.

Red-check: `TestRenderParse`, with the fold-field write removed from `Render`.
The subtest `a folded row names its repeat count and newest time before its route` ran and failed, because the rendered row lacked `repeats 2, last at 2026-01-02T03:15:00Z`.
The code is restored and `git diff` is empty.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings

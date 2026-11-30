---
dispositions:
  - id: F12
    disposition: fixed
---

# Round 2 fixer report

## Changes

- **F12**, commit `12155d6c8`.
  The `## The fit` section of `docs/research/weaver/dag-estimate-calibration-2026-11-30.md` and the two `dag` sentences of the package comment in `internal/batcher/doc.go` name each refitted key in full, `batcher.profiles.dag.weights.<key>`.
  The two `doc.go` sentences are split into four to keep each line short.
  `lym gate test ./internal/batcher` passed: 117 passed, 0 failed.
  No test was added or changed, so there was nothing to red-check.
- **Self-check follow-up.**
  The coefficient table and the first design decision about the zeroed keys in `_lym/landing/summary.md` name the same keys in full.
  `lym loom validate-description` passed after the edit.
  The file is a run record, so it is in no commit of mine.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-consistency, LOW, bare keys in `_lym/landing/summary.md`: fixed.
- fix-affected-set, LOW, the same finding: fixed.

Two lenses also noted, as outside the change set, that earlier paragraphs of the `internal/batcher/doc.go` package comment name `orientation`, `batch_growth` and `write_per_card_line` bare.
Neither raised it as a finding, and it is left unchanged.

## Disputed

## Deferred

## Rulings

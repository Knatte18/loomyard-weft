---
dispositions:
  - id: F1
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: deleted the `fix-code-consistency` entry and its four phrases from the `wantSentences` map in
  `TestConfigTemplate_DecodesAndIsSelfConsistent` (`internal/lenses/config_test.go`), and dropped the sentence about pinned re-run sentences from `_lym/landing/summary.md`.
  The lens-count, fan-size and fan-order rows are unchanged.
  Committed as `lenses: fix F1 — drop prose pins on the fix-code-consistency lens text`.
- Checks: `lym gate test ./internal/lenses` tier0 passed (42 passed, 0 failed); `lym loom validate-description` returned ok.
- No test was added and no assertion was moved, so no red-check applied: the change only removes assertions on static prose.

## Self-check

- fix-code-correctness: returned a report, no findings.
- fix-code-consistency: returned a report, no findings.
- fix-proposal: returned a report, no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

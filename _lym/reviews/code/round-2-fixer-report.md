---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: rewrote the Design decisions bullet opening `Python fits the seam without a redesign` in `_lym/landing/summary.md`.
  It now names the `Language` constant and its entry in `farmwire.Languages()`, the farm's `languages` map (not `language`),
  `hubLanguages`, `cacheLayouts` and gatecli's `scoperLanguages`, each with its file.
  The bullet's last sentence is unchanged.
  `lym loom validate-description` returned ok.
  No code or test changed, so no red-check applies.
  The file lies under `_lym`, so no commit was made.

F2 is decision-class and went to the parent; it is left out of this report.

## Self-check

- No fork returned a finding: fix-code-correctness, fix-consistency, fix-proposal and fix-affected-set each answered "no findings".
- fix-affected-set left F2 unchecked, as a decision-class finding outside this fixer's surface.

## Disputed

None.

## Deferred

None.

## Rulings

None.

---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (fixed as proposed, commit `f7f4ae1bd`): in `internal/heddlecli/verbs.go:233`, added one space after `--layer lym` in the `set` command's Long help.
  Its description now starts in the same column as the other flags and its own continuation lines.
  No test was added or changed, so no red-check applies.
  The `code-burler-fix` gate passed: tier1 817/817 and guard tier0 219/219. `lym loom lint-comments` reported ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings; no set left unchecked.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

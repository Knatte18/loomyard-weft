---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: `docs/research/reed/typing-lag/typinglag_linux_test.go:35` now reads `keysPerCase = 60` (commit `3c7116dea`).
  `sampleKey` and the fail bound derive from the constant and needed no edit.
- `lym gate test --tier 2 --host local ./docs/research/reed/typing-lag -- -run '^TestTypingLag$' -v` passed, with `TestTypingLag` at 38.36 s and the package at 38.707 s, under the 60 s budget.
- `_lym/landing/summary.md`: `## To check by hand` now records that run, and `## What changes` says each case types 60 keys, so new runs are not comparable with `report.md`'s 200-key figures.
  `lym loom validate-description` answered `ok`.
- `lym loom lint-comments` answered `ok`, and `lym gate test --guards ./docs/research/reed/typing-lag` passed.
- No test was added or changed in assertions, so no red-check applied.

## Disputed

None.

## Deferred

- F2 is `decision`-class and held by the parent; no ruling reached this session, so it is neither fixed nor reported here.
  The code at line 479 is unchanged.

## Handed to the parent

None.

## Rulings

None reached this session.
The review quotes the parent's rulings on F1 and F2; F1's was carried out as the review's `fix` states.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: LOW — with 60 samples `percentile(0.99)` resolves to the maximum, so the summary line at `typinglag_linux_test.go:148-152` prints p99 and max as the same figure.
  Disposition: deferred.
  The duplicated column is output a human reads, it follows from the parent's ruled 60 keys, and the parent decides whether to drop p99 from the line or keep it for comparison with `report.md`.

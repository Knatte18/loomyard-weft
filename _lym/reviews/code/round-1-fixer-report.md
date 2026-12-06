---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

All three findings touch `docs/research/raddle-stencil-tune.md`, so they form one group and one commit (`9847e8f78`).

- F1: the study's preamble is `status: acted-on`, with an outcome naming the six stencil changes taken into the stencil and the unbuilt second review seat.
  The index entry in `docs/research/README.md` carries the same outcome text with no status word.
- F2: the trial table's size row states both ratios as stated over landed, `0.73 times the landing` and `1.07 times the landing`.
  The trial cell's wording came from the self-check and is a follow-up commit (`72dcebedb`).
- F3: took the review's first option and moved the report to `docs/research/raddle/raddle-stencil-tune.md` with `git mv`.
  The index link is `[raddle-stencil-tune.md](raddle/raddle-stencil-tune.md)`, and the study cites `raddle-split-quality.md` bare.
- From the self-check: `_lym/landing/summary.md` named the old path at lines 3 and 55, so both now name the new one.
  `lym loom validate-description` reports ok.

No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the trial cell read `(1.07)` while the original read `0.73 times the landing`. Fixed (`72dcebedb`).
- fix-proposal, MEDIUM: the change description still named the pre-move path. Fixed in `_lym/landing/summary.md`.
- fix-affected-set: no findings.
  Its note that the trial cell lacked "times the landing" is the same finding as the fix-consistency one.

## Disputed

None.

## Deferred

None.

## Rulings

None.

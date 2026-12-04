---
dispositions:
  - id: F2
    disposition: fixed
---

## Changes

- F2: ran `lym gate test --tier 2 --host local ./internal/hubreconcile` once on this branch's HEAD (41 passed, 0 failed, 0 skipped; package time 63.2 s).
  Extended line 50 of `_lym/landing/summary.md` to give 63.2 s beside the 20.6 s base figure, with the load average read right after the run (39–49) and the note that the package's code is unchanged.
  The base run's load was not recorded, so the line says the figures do not compare.
  `lym loom validate-description` returned ok.
  No commit: the only file changed is the run's own description under `_lym`, which this round does not commit.
  No test added or changed, so no red-check.
- F1 is `decision`-class and belongs to the parent; nothing changed for it.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (load range is a post-run reading; base load unrecorded): fixed differently from the proposal, by naming the reading's source and the unrecorded base load in the line.
- fix-consistency, LOW (closing "no package-level gain" sentence sits above the new line): no change; it agrees with the new text and the package's code is unchanged.
- fix-proposal, LOW (load range not measured during the run): same edit as above.
- fix-proposal, LOW ("different loads" is inferred): same edit, now says the base load was not recorded.
- fix-affected-set, LOW (load range is a post-run inference): same edit.
- No fork returned without a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.

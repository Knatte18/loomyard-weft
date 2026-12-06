---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The re-measure and every 'halved' claim are fixed as proposed, but the 5 s tier1 bar is not reached and no code change was made toward it. Package time at 8f3fa1cc0 ran 8.09 s and 28.15 s in two runs, and 14.9 s in a third, at a load of 16 to 20 on 12 threads, so a gain from the proposed candidates cannot be measured here. The summary says the target is unmet."
---

## Changes

- F1, commit `0485e7e1f`: `docs/research/README.md` and `docs/research/speed/test-time-remeasure-2026-12-06/report.md` now say the tier1 walks were cut from 36 to 23, the count at HEAD, in place of "halved".
- F1, `_lym/landing/summary.md` (not committed, a run record):
  - The title reads "tier1 walks cut 36 to 23".
  - The After rows are re-measured at `8f3fa1cc0`: tier1 8.09 s and 28.15 s, tier0 0.33 s and 0.44 s, with the load at each start.
  - The Count table holds HEAD's figures: 30 `func Test` lines, 104 forge calls, 23 `Ensure` calls.
  - The "Slowest tier1 test" row is removed, since its after figures were from `a3876199d` and the two runs did not record per-test times.
  - The notes say the 5 s target was not met and why no change was made toward it.
  - `lym loom validate-description` reports ok after the last edit.
- No test or code changed, so no red-check applies.
- `lym loom lint-comments --base 12bd72102` reports ok.

## Self-check

- fix-code-correctness, LOW: the After tier1 row's load column does not explain the 28.15 s run (load 15.8 at its start). Disputed, premise false: the column records the measured load, and the summary claims only that the load was as high as the before side's, which 15.8 to 17.9 against about 17 holds. Nothing to change.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

- The fix-code-correctness LOW above, ground premise false; evidence `_lym/landing/summary.md:52-57`.

## Deferred

None. The unmet 5 s bar is stated under F1's reason: a parent who wants it kept needs a quiet machine to measure the serial template build and `TestEnsure_StaleWalk` cuts, or a decision to accept the measured package time.

## Rulings

None.

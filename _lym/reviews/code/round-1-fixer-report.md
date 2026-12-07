---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The change description reads \"About 164 to 176 s\" instead of the proposed \"About 160 to 175 s\", whose upper end is below the before-side mean of 175.93 s that report.md states as 176 s. The report.md sentence is as proposed."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "calls.tsv has the proposed columns for every row, plus longest_queued_finalize (the test's name) and other_queued_step_max, without which the report's 3.3 s cap could not be recomputed. The longest-flow column covers queued-Finalize tests only, as the report's figure does."
  - id: F4
    disposition: fixed
---

## Changes

Commit `4d75ff219` holds the repository changes for F1, F3 and F4.

- F1: `report.md` gives the summed-time means and spreads in place of "about 160 s on both sides".
  The change description reads "About 164 to 176 s of test work".
- F2: the change description reads "now take 1.0 s or less".
- F3: `calls.tsv` gains the step and flow columns, recomputed from each call's `-v` output, and the Method section names them.
- F4: `report.md` reads 16.1 s and 9.6 s.

`lym loom lint-comments` passed before the commit.
`lym loom validate-description` passed after the last edit of the change description.
The change holds no code or test, so no test ran and none was red-checked.

## Self-check

- fix-code-correctness, LOW (the "160 to 175 s" range excludes the 176 s mean): fixed.
- fix-consistency, LOW (the same range): fixed.
- fix-proposal, LOW (the same range): fixed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

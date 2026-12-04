---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Applied the proposed bullet, then narrowed its condition after the self-check: the review's evidence shows restore up to date only for the 9.1 s run, so the bullet now says so instead of applying it to the whole 9 to 11 s range."
  - id: F2
    disposition: fixed
---

# Round 1 fixer-report

## Changes

Both edits are in `_lym/landing/summary.md`.
No commit was made: the file lies under `_lym`, which this round never commits, and the repository's own tree holds no change.

- F1: under `## Design decisions`, the bullet claiming the local figures bound the gain now reads:
  `On Neve the whole local run takes 9 to 11 s, and the 9.1 s run had restore already up to date;`
  `how much of a farm run a warm tree would save stays unmeasured until a farm run reaches the build.`
  The proposed text said restore was up to date and build outputs present for the whole range.
  That differs from the proposal because the review's own figures check records `All projects are up-to-date for restore.` only for the 9.09 s run.
- F2: under `## What was measured`, the first restore bullet now says the four `src/` projects reference no package.
  The sentence about the test projects needing a package the 13 sent did not cover is replaced by the three direct references, all among the 13 sent, and the statement that the missing package or file is not known.

`lym loom validate-description` returned `ok: true` after the last edit.
No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the up-to-date qualifier covers the 11.4 s run without evidence; fixed differently, as F1 above.
- fix-consistency: LOW, the first and third bullets agree; a note, not a defect, no change.
- fix-proposal: LOW, the same up-to-date qualifier overstatement; merged with the fix-consistency finding, fixed differently, as F1 above.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

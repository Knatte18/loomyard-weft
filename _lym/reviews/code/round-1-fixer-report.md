---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

All four findings change only `docs/research/farm-build-store-timing.md`, so they form one group and one commit, `88c640185`.

- F1: the per-test paragraph now names `TestFarmListenerLifeCycle` and `TestFarmRunSurvivesAStalledClientACutServerAndALostListener` as the two rows that moved past their repeats' spread.
  It keeps the bound for the other rows and says two repeats under uncontrolled load cannot tell whether those moves come from the change.
- F2: the trim-pending note is in the last cell of the second `85bfd4c7d` row, with one sentence after the placement paragraph saying the run "may" have started on caches the trim had just emptied.
- F3: the Method names the `fbst-before` and `fbst-after` worktrees and says each head was its commit with no local change.
- F4: the gap between the means reads 11.3 s.

Commit `a6051635a` applies the self-check's fixes:
- three added lines over the 120-character limit were broken at clause boundaries;
- the means are printed as 95.83 s and 84.57 s, so the quoted 11.3 s gap follows from the printed figures.

No test was added or changed, so no red-check applies.
`lym loom lint-comments --base e9aa47b9b` passed before each commit.

## Self-check

- fix-code-correctness: no findings.
- fix-affected-set: no findings.
- fix-consistency, LOW: three added lines passed 120 characters; fixed as proposed in `a6051635a`.
- fix-proposal, LOW: 11.3 s read as wrong beside the rounded means; fixed with two-decimal means in `a6051635a`.
- fix-proposal, LOW: the same three long lines; merged with the fix-consistency finding and fixed.
- fix-proposal, no finding: a reader might flag `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` because both after runs sit above both before runs.
  Its after runs spread by more than the gap, so the text holds and no change was made.

## Disputed

None.

## Deferred

None.

## Rulings

None.

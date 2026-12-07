---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: Moved the caller-side decisions among the named candidates to tier0 tables in internal/gatecli, where the code that makes them lives, not into gatecore or farmcore, and added the summary section on why the farm tests stay live. Not done, and said there - the budget re-run fallback rows could move to a scripted lease, the live-hub tests of local gate calls were not examined, both targets are still missed, and only the after side was measured again since a before run needs a build of the base 239b08d26.
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: disputed
    ground: premise false
    rebuttal: The slug is not a stray tooling name. The research index asks each outcome item to name its landing commit or slug, so the repository holds slugs as its own way to name a change.
    evidence:
      - docs/research/README.md:28
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: The proposed sentence, that only a docs commit follows the measured one, is no longer true once this round changed tests. The after side was run again on e328e33a8, and the summary says the later commits change only comments and docs/research.
---

# Code-Review round 1 fixer report

## Changes

- F1: three barred-run fallback rows are now `TestPlaceRun_ABarredRunSaysWhyOnlyWhenTheCallAsksForTheFarm` (tier0).
  The frame-cap, env-override and toolchain-crash attempt rows are now `TestRunFarmAttemptJudgesOnTheCallersSide` (tier0).
  The 134-exit attempt row is dropped; `TestFarmRerunCause` and the live runner-crash fallback row assert it.
  `sourcedTree`, `checkNoVerdict` and `checkFallback` moved to `farmattempt_test.go`.
  The summary has the new rows, the final-code times and "Why the farm tests stay live".
- F2, F3, F10: edited `_lym/landing/summary.md`; `lym loom validate-description` passes.
- F4, F6: the weight doc in `heavytree_test.go` now names which tests take the light weight and says one may compile the farm server.
  The comment in `TestFarmPair` no longer says its processes build nothing.
- F5: both comments say "their units"; the summary's twin sentences too.
- F7: added `TestTreeBoundServesAsksInTheOrderTheyWereMade` (tier0).
- F9: reworded the file header and the doc of `TestFarmWorktreeFlowsOnOneLiveFarm`.
- F8: disputed. The slug was first removed (`e328e33a8`) and then put back (`0d9658056`), so the docs are unchanged.

Gate: tier1 over `./internal/gatecli` passed after the test changes (1174 passed, 0 failed, 3 skipped),
and tier0 passed after the later comment edits.

Red checks, tier0, each failed with its code broken and the code was then restored with `git checkout`:

- `TestPlaceRun_ABarredRunSaysWhyOnlyWhenTheCallAsksForTheFarm`: `placeRun`'s print condition inverted; all rows failed.
- `TestRunFarmAttemptJudgesOnTheCallersSide`: the frame-cap return, the env line's print and the toolchain-crash mark
  each removed; the matching row failed.
- `TestTreeBoundServesAsksInTheOrderTheyWereMade`: the ticket check removed; asks were served 1 then 2.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, "farm flow tests keep their flows unchanged" stale: fixed.
- fix-consistency, LOW, the passing-run fallback row unaccounted for: fixed.
- fix-proposal, MEDIUM, F8's removal breaks the index convention: fixed; F8 is now disputed and the slug is back.
- fix-proposal, MEDIUM, the light-weight comment claims the first farm server test compiles: fixed.
- fix-proposal, LOW, the worktree flows' doc comment keeps F9's claim: fixed.
- fix-affected-set, LOW, `TestFarmPair`'s comment says it builds nothing: fixed.
- fix-affected-set, remark outside its lens, "every test is under 30 s" holds only for the earlier keyed runs: fixed.

## Disputed

- F8, `premise false`: `docs/research/README.md:28` reads "`outcome`: what was done because of the study,
  each item with its landing commit or slug".

## Deferred

Nothing deferred.

## Rulings

None.

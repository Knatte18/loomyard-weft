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

Commits `d2d445fa4` (F1, F2, F3) and `619b5e89d` (self-check comment fix).

- F1: `scopeInvocations` in `internal/gatecli/tiers.go` treats a word as an option when it matches the new package variable `optionWord`, `^(-|/[A-Za-z]+(:|$))`.
  `internal/gatecli/doc.go` and `docs/dotnet-hub.md` name both forms.
  The existing option row of `TestPlanTierRuns` in `internal/gatecli/tiers_test.go` now also plans tier0 with `All.sln /p:RunSlowTests=true`.
  Red-check: with the pattern cut to `^-`, `TestPlanTierRuns/a_whole_run_under_the_dotnet_scoper_keeps_all_targets_that_hold_an_option_in_one_invocation` failed, planning `All.sln` and `/p:RunSlowTests=true` as two invocations.
  This settles the point the review's `fix` named as unverified.
- F2: the split runs only for more than one word, so a blank `all_targets` keeps its one invocation. No test added, as the review asked.
- F3: the farm advice in `docs/dotnet-hub.md` now says a run of a tier with `results: trx` stays on the calling machine.
  `lymnet/farmcore/placement.go` (`BarResultsFile`) and the vstest counter's `ResultsFileStaysLocal` in `internal/langtable/counters.go` bear this out.

## Self-check

- fix-code-correctness, LOW: the `optionWord` comment claimed no absolute path matches, though `/src` does. Fixed (merged with the fix-proposal finding).
- fix-proposal, MEDIUM: the same comment claim. Fixed: the comment now says an absolute path of more than one segment does not match.
- fix-code-consistency: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

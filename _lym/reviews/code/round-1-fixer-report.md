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
  - id: F5
    disposition: fixed
---

## Changes

- F1, F5 (commit `1e22bc344`): `takeBatch` returns the cancel error right after `takeBatchEntries`; the `newChainBisection` comment now parses.
- F4 (commit `6f490a987`): removed the `MemoryPressure` and `ConfigRefused` rows of `TestJudgeBatchGate_VerdictPerResult`; the commit carries a `Loosened-Check` trailer.
  `RunnerCrash` and `UnjudgedBesideBudget` still reach the unjudged branch.
- F2 (commit `e7823e21f`): new subtest `OneMemberLeftOutAtLandingLeavesTheOthersLanded` in `TestFinalizeQueue_LeavesOutAMember`.
  Red-checked: with `facts.fixerChange` removed from `memberMayLand`, tier1 failed it (two landed, outcome `landed`); restored, `git diff` held only the intended changes, and tier1 for both packages then passed.
- F3: `_lym/landing/summary.md` line replaced as proposed; `lym loom validate-description` returned ok.
  Not committed, since the file lies under `_lym`.
- Self-check follow-up: `summary.md` Tests section gained one line naming the new loomcli subtest.
  Not committed, for the same reason.
- F1 and F5 have no added test: F1 restores prior behaviour and is not a coverage gap, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, summary lacks the new subtest — fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

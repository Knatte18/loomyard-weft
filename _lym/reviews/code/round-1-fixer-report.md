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

# Fixer report, round 1

## Changes

- **F1** (commit `e53be8779`): `resumeAttempts` now calls `checkDoneCardsUnedited` after `keepBegunBatches`, before it resumes any attempt.
  - Test: the probe-error subtest of `TestRun_Resume` became a table with an `EditedDoneCard` row.
  - Red check: with the call removed, `TestRun_Resume/StartsNothingAndNamesTheCause_EditedDoneCard` failed, its stuck reason naming the probe error instead of the edited card.
- **F2** (commit `a6d6e13ae`): `State.FixCommits` keeps the earlier fixers' summary lines.
  `beginBatch` appends to it when it creates a batch record after a fixer ran, and `writeSummary` writes it before the later commits.
  - The finding left unverified how a test would show the loss.
    `fakeGit.CommitLog` ignored its range, so it now returns the commits after `base` up to `head`.
  - Test: the `AddedCardAfterAVerifyStopIsBuilt` row of `TestRun_Reentry` now has the first fixer commit and asserts that commit in `summary.md`.
  - Red check: with `st.FixCommits` left out of `writeSummary`, that row failed, the summary listing the fixers but not the commit.
- **F3** (commit `e53be8779`): the package doc limits the last-rung fixer to a verify re-entered with no card left to build, and says the earlier fixers still count toward the ladder.
- **F4** (commit `e53be8779`): the docs of `keepBegunBatches`, `reenter` and `resumeAttempts` and the package doc name the dependency refusal.
  The doc of `resumeAttempts` also says it records the partition.
- **F5** (`_lym/landing/summary.md`, not committed by this session): the blast radius reads `implementers`.
  `lym loom validate-description` passed.

The last gate run, `lym gate test --guards ./internal/weaverengine`, passed with no failed test.
The farm ran short of free space during one of its tiers, and the gate ran that tier once more on this machine.
After each group's gate run, only doc comment wording changed, to satisfy `lym loom lint-comments`, which then passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred with reason

None.

## Handed to the parent

None.

## Rulings

None.

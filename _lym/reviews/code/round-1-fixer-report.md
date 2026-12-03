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

# Fixer report, code round 1

## What changed

- **F1** (`a5876c147`).
  `TestEnsure_WithoutANotifierOrAWorkingSeam` captures the logger and checks `fetch_failed` after the walk over the unreachable remote.
  The commit carries one `Loosened-Check:` trailer for each other removed check the finding names, with one line for each of the three real failing walks.
  The unverified fact is verified: with the Warn in `Bolt.skip` removed, the test failed with "log lacks the fetch-failure Warn".
- **F2** (`a5876c147`).
  The new helper `assertLoomDefaultRecommitted` runs after both walks that follow the run_settings carry.
  The unverified fact is verified.
  With the walk skipped over the deletion commit, `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` failed on both checks.
  The first step and the broken-heddle-store step were each broken in a run of their own.
- **F3** (`92848461a`).
  The warning check moved into `TestEnsure_HeldLockTimesOutWithoutStamping`, which no longer runs in parallel.
  `TestEnsureOrWarn_WarnsWithTheWayForward` and its imports are gone from `errors_test.go`.
  Red-checked: without `way_forward` on the warning, the test failed on both way-forward strings.
- **F4** (no commit, `_lym/landing/summary.md`).
  The bullet naming other work is deleted.
  The same file now agrees with the F1 and F3 changes: the warning's test, the tier-0 count (10), the tier-1 result count (40)
  and the list of unreached behaviours without `fetch_failed`.
  `lym loom validate-description` passed after the last edit.
- **Self-check** (`ae08db360`).
  The flows check again that the walk commits on top of the pulled upstream, that a current stamp leaves the prime uncommitted,
  what `RenderOverview` answers after the current-overview and broken-store walks, that the flagged reinterpretation is mailed on one line,
  and that the walk after the prime's push commits nothing in the prime.
  The commit's trailers record the foreign `MERGE_HEAD` pair walk and the narrowed whole-board clean check.
  Red-checked with temporary breaks in `Ensure` and `notifyReinterpretations`:
  `TestEnsure_StaleWalk`, `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater`,
  `TestEnsure_MovesTheHubsBeamSettingsIntoThePrime` and `TestEnsure_RenamesLegacyAccountValuesToListedLetters`
  each failed on their restored assertions.
- **Self-check** (`7c4672f85`, trailer only).
  Records that the count of every mailed line is narrowed to the lines holding the reinterpretation's text.
- **Gate repair** (`811a71084`).
  The round's gate reported a wrapped comment on `assertSlackFlagMailedOnce`, so it ran no test.
  The comment is now one shorter sentence on one line.

`lym gate test --tier 1 --guards ./internal/hubreconcile`, run with that repair, exited 0:
the package passed 40 of 40, and the guard runs had no failure, with one tier-1 guard test skipped.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, no trailer for the foreign `MERGE_HEAD` pair check: fixed.
- fix-proposal: no findings.
- fix-affected-set 1, MEDIUM, upstream-commit order unchecked: fixed.
- fix-affected-set 2, MEDIUM, broken store no longer checked to still fail: fixed.
- fix-affected-set 3, LOW, `RenderOverview` unchecked after the current-overview walk: fixed.
- fix-affected-set 4, LOW, prime commits unchecked over a current stamp: fixed.
- fix-affected-set 5, LOW, mail count and board clean checks narrowed with no trailer: fixed.
  The flag is checked on exactly one line again, and trailers record the board clean check.
- fix-affected-set 6, LOW, prime commits unchecked after the post-push walk: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.

---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, commit `e67e54dd3`: `TestDescribeEntry_CleanGateAsksToUndoAStrayEdit` in `internal/shedrecipe/entries_describe_integration_test.go` now asserts only that the findings contain "Never commit", beside the unchanged "Commit each one" absence check.
  The commit carries a `Loosened-Check` trailer.
- Red-check: with the swap in `internal/shedrecipe/entries_describe.go` disabled (the `"clean"` name test changed to `"clean-broken"`), `lym gate test --tier 1` ran `TestDescribeEntry_CleanGateAsksToUndoAStrayEdit` and it failed at both the "Never commit" presence check and the "Commit each one" absence check.
  The break was restored and `git diff` then showed only the test file changed.
- The self-check's consistency fork found the change description stale, so `_lym/landing/summary.md` line 13 now states the narrowed assertions.
  `lym loom validate-description` was run after the edit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, `_lym/landing/summary.md:13` described assertions the test no longer makes; fixed as proposed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

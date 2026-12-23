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

# Round 1 fixer report

All five findings are fixed as proposed.
`lym gate test --guards ./internal/fabriccore` passed on the tree the commits hold; tier0 ran 1298 tests with none failing or skipped.

## Changes

- F1: `TestFastForwardAndParentTips` has a `ParentTips` subtest with one row per relation and one row that asks whether the tip is ahead.
  The file header names both flows.
- F2: `TestMergeFlows/Merge` has the row `AnUpToDateStartIsReportedOffTheRecord`.
  The fact the finding left unverified holds: the row fails with `BothSidesAlreadyUpToDate` broken.
- F3: `_lym/landing/summary.md` has the three edits and the new after figures.
  The self-check added `ClassifyEntry`, `IsOwedClass`, `ShallowestHolder` and `PushStep` to its lists.
  `lym loom validate-description` passes.
- F4: the row `AnUnsuppliedCodecIsRefused` expects a literal refusal again, and the variable `unsupplied` is gone.
- F5: the `TestRefuseRemoval` driver no longer copies `LocalMode`.

Commits: F1 and F2 share one; F4 and F5 have one each.
F3 changes only the change description, which is outside the repository's commits.

Red checks, run with `lym gate test ./internal/fabriccore` and a `-run` filter, each break restored afterwards:

- `ParentTipsVerdict` answering equal for an ahead tip: `ParentTips/Ahead` failed.
- `BothSidesAlreadyUpToDate` comparing the code outcome with the empty string: `AnUpToDateStartIsReportedOffTheRecord` failed.
- The text of `RefuseUnsupplied` changed: `AnUnsuppliedCodecIsRefused` failed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, four functions missing from the summary's list: fixed as proposed.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1, `internal/configcli/hubwide.go` (4ed28b218): a `creel` write that `sandboxWrite` fails on or denies now gets one refusal, naming only the write from the prime worktree.
  The doc comment says that this refusal omits the failure's cause.
  No existing row of `TestDispatchLayers` reaches the failed-lookup case, and no test was added, since F1 is not a coverage gap. No test was changed, so none was red-checked.
- F2 (4ed28b218): that commit carries the `Root-Cause:` trailer the finding names.

Green: `lym gate test --guards ./internal/configcli` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, the trailer of 4ed28b218 names only the denied-lookup defect: fixed.
  The empty commit e0116dd27 adds a `Root-Cause:` trailer for the failed-lookup defect.

## Disputed

## Deferred

## Rulings

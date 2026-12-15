---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

F1: `listUntrackedOrWarn`, `untrackedBeforeRun` and `execution.untrackedFiles` now return the not-checked warning as a third value, empty when the listing succeeds.
The new `withUncheckedWarning` in `internal/gatecli/tierrun.go` puts that line at the head of an attempt's result log.
It is applied at `runTier`, the rerun in `internal/gatecli/farmroute.go`, `rerunInSlots` in `internal/gatecli/budget.go`, and each attempt of the `retryTier` call in `internal/gatecli/run.go`.
In `run.go` it wraps the attempt closure, so the first attempt's saved log carries the line when the tier is rerun.
The executor interface and `runTierChecked`'s signature are unchanged.
No test was added or changed, so no red-check applies.
Commits: `78778942f` and `608c6391e`.
The gate (`lym gate test --guards ./internal/gatecli`) passed after each, and the comment lint is clean.

## Self-check

- fix-code-correctness, LOW: the first attempt's saved log lacked the warning on a rerun. Fixed as proposed, in `608c6391e`.
- fix-proposal, LOW: same finding as above, merged. Fixed as proposed.
- fix-code-consistency: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

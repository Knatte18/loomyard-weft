---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Made as proposed except one text: for a run that has not returned, the log says the latest run, if any, has not returned, since the proposed \"no run has returned\" is false when an earlier run of the row did return."
---

## Changes

All changes are in `internal/slackengine/relay_test.go`.

F1, commit `c479af4f1`, fixed differently in the one text named below:

- `relayRun` has a new field `returnedByItself`, guarded by `mu` and reset by `start()`.
- `end()` sets `r.cancel` to nil, so a second `end()` returns early, and records a run that had already returned before it cancels.
- The cleanup of `newRelayRun` calls `end()` and then `logRun()`, which takes no argument.
- `logRun` prints `returnedByItself` and the run's result only for a run that has returned, and prints the relay log in both cases.

Commit `970462913`, from the self-check: the text for a run that has not returned now speaks of the latest run only.

No assertion changed and no test was added, so there was no red-check to run.

`lym gate test --guards ./internal/slackengine` passed after each commit's change, and `lym loom lint-comments` against the merge base `d961a20dc` reported nothing.

## Self-check

- fix-code-correctness, LOW (the text for a run that has not returned reads as if no run of the row had returned): fixed differently, in `970462913`; merged with the fix-proposal finding.
- fix-code-consistency: no findings.
- fix-proposal, LOW (the same text): fixed differently, in `970462913`; merged with the fix-code-correctness finding.

## Disputed

## Deferred

## Handed to the parent

## Rulings

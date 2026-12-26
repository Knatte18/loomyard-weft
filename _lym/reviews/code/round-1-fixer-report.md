---
dispositions:
  - id: F1
    disposition: fixed
---

# Code review round 1, fixer report

## Changes

F1, `internal/loomcli/smoke_helpers_test.go`, `waitForFixtureProcessesToExit`:

- Each kill time is recorded in `killedAt`, and a killed process is overdue only `fixtureProcessPatience` after its own kill.
- The pusher branch no longer renews the deadline.
- The doc comment states the new bound.

Commits:

- `c1a121145`, the fix, with its `Loosened-Check:` line.
- `a9c30643f`, the doc sentence on when the cleanup fails, from the self-check.

No test was added or changed, so there is no red-check.
`TestWaitForFixtureProcessesToExit_KillsWhatOutlivesItsPatienceAndAPusherAtOnce` ran and passed in tier1.
`lym gate test --guards ./internal/loomcli` passed after each of the two edits.
The case of a pusher killed early is traced from the code, not reproduced.

## Self-check

- fix-code-correctness, MEDIUM, the doc sentence on when the cleanup fails promised more than the code does: fixed differently.
  The sentence is rewritten as two conditions in the file's own words ("After a wait that leaves nothing to kill"), not the fork's wording.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

The consistency fork also noted a flaw outside this change, traced from the code by the fork and not checked by me:
`stopHubPushersOnCleanup` in `internal/reedcli/smoke_test.go` can report a pusher first seen after its deadline as overdue right after killing it.

## Disputed

## Deferred

## Handed to the parent

## Rulings

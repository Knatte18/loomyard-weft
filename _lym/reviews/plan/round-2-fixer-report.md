---
dispositions:
  - id: F12
    disposition: fixed
---

# Fixer report, plan review round 2

## Changes

- F12: `_lym/plan/07-red-first-flow.md` Intent now says the kept case `AChangedTestDoesNotRunUnderItsNameInAnotherTargetPackage` gains the `writeTest("TestTwoIsTwo", …)` call of the removed green case before its run, and why.
  The two removals and the card's ceiling stay.
- The fact the review left unverified, that the kept case then fails once `testsByPackage` returns one group, I checked by reading `internal/gatecli/redfirst.go`, not by a run.
  One group would run both packages under one `-run` pattern, the unchanged `other.TestTwoIsTwo` would fail, and `judgeRedFirst`, matching package and name, would read no changed test as red.
  The verb would then exit 1 instead of `gateslot.RedFirstGreenExit`.
- No test was added or changed this round, since the target is the plan, so no red check and no gate ran.

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings

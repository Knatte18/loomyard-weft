```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed (F1–F4).

**LOW: `internal/darnengine/template.yaml:5`, a sibling F1's proposal left out**
- The comment says a verify gate "may run from its first check before the run's parent gets one notice".
- After F1, farm pauses no longer count. With the default of 30, a gate can run for hours from its first check through an outage and send no notice.
- The proposal named only the docs of `VerifyBudget.Limit` and `NewVerifyGate`. This comment is where someone setting `verify_budget_min` reads what it means, and it should say farm pauses are not counted.

I found no case where the changes proposed for F1–F4 are wrong. The farm note F3 adds to the spec matches `verifyWaiting` (`internal/loomcli/reviewstatus.go:141`). Both activity readers F4 describes exclude only the paused state (`wire.go:605`, `looparm.go:241`).

Calls made:
- One `grep` of `verifyWaiting` in `reviewstatus.go` and of the marker-state checks in `wire.go` and `looparm.go`: my context did not show that code.

I created no throwaway repository.

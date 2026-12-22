```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that F17's fix carried into cards 25-29.

**Findings**

1. **MEDIUM**: the search bullet in cards 25, 26 and 27, "each deleted test's and stand-in's name … change each hit to the row or step that now holds the rule, or drop the mention".
   - For a stand-in, the known hits are its rows in the inventory files (`loom-landing.md`, `fabric-batten.md`). "Drop the mention" lets the implementer delete the row.
   - D11 requires the row to stay and say done, naming the replacement: "The rows … for a stand-in D4 removes say it is done and name what replaced it." A row kept for tests must name the tests still kept.
   - Cards 20 to 22 spelled this out. The new cards replace D4, D7 and the card-21 entry but not D11, and they do not restate it.
   - Card 28's bullet covers helpers, not stand-ins, so it is not affected.

I found no other breakage in the carried proposals.
- The keeps for `7fb00112a` are enough. Its test edits touch `push_test.go`, `ownbranch_integration_test.go` and `push_destination_integration_test.go`. The last two hunk only inside `TestOwnBranchPlumbing`'s file and `TestPush_AFailedRecordAfterALandedTransferStillSucceeds`, both of which card 28 keeps.
- The cap claim holds, since `RequireFixtureBuilderCap` returns on `total <= limit`.

Outside my lens, and not fixable because the overview is frozen: the new cards add up to 1.4 s of tier0 time, on top of the overview's "under 4 seconds" for the plan. That stays far inside the 60 s budget.

Tool calls beyond context:
- One Bash call: the test functions in the two push integration test files and `7fb00112a`'s diff of the test files. My context had only that commit's file stat, which did not show whether its edits fall in tests card 28 keeps.

No throwaway repository was created.

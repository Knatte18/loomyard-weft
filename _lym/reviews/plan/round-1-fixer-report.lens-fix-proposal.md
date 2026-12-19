```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals that were applied as written.

**1. MEDIUM: card 23 step 3 (F9), leaving `push_test.go`'s builders and `featureClone` in place**
- **Breaks D5:** D5 says `gitrepo`'s rig "replaces every near-parallel builder of the package's test files". The acceptance criterion allows "no other hub or repository builder bar those of kept tier2 tests, standing fakes and kept wiring tests". `newBareRemote`, `newRepoWithRemote`, `cloneFromBare` and `featureClone` are none of these, and no later card removes them.
- **No conflict to avoid:** the parent's diff against main shows the `push_test.go` hunks at the import block and inside `TestPush` (from line 311). The builders at lines 29-65 are untouched. In `push_destination_integration_test.go` the hunks start at line 141, and `featureClone` is at lines 21-27.
- **Fix:** keep the three tests' bodies and the import lines as they are, but move the builders to the rig as step 3 did before. If the builders stay anyway, the departure from D5 is the parent's call.

**2. MEDIUM: card 23 steps 1 and 3 (F9), `TestOwnBranchPlumbing` "stay[s] as they are"**
- `internal/gitrepo/ownbranch_integration_test.go:31` calls `newRepo(`.
- Step 3 still replaces `newRepo` with the rig's builder and says "each kept caller calls the rig". `newRepo` is not one of the builders left in place.
- So the test cannot both stay as it is and compile after step 3.
- **Fix:** say the test's assertions and the region `7fb00112a` changes (from line 284) stay, and that its `newRepo` call moves to the rig.

**3. LOW: card 23 step 1 and the overview decision (F9), no fold is left for the changed push tests**
- The decision record's added entry leaves those tests "to the push flow's fold on D7's terms".
- The plan now keeps `TestPush`, `TestPush_AFailedRecordAfterALandedTransferStillSucceeds` and `TestOwnBranchPlumbing` unfolded, and no card folds them later.
- Card 18's flows still cover the same push and own-branch behaviour, so the package ends with both.
- The fixer-report should name this as a departure from that entry.

I found no breakage in the other proposals applied as written (F2, F3, F4, F5, F7, F12, F13, F14).

Tool calls:
- One Bash call read D5 and the acceptance criteria in the decision record, and grepped builder calls in `ownbranch_integration_test.go`. My context held only the D5 heading line, not its text, the criteria only partly, and none of that test file.

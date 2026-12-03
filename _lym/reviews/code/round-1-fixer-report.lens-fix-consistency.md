```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 and F2 changes against their surroundings.

**MEDIUM: the F2 line at `internal/gatecli/cli.go:69`** ("and the slot poll of every call") claims more than the code does. A `card-verify` call's slot wait never takes `seams.slotPoll`.
- `newCommand` also hands `seams` to `cardVerifyCmd(seams)` (`cli.go:159`).
- `cardTarget.runner()` (`cardverify.go:126-132`) sets `Slots = hubgeom.GateSlots(t.location)` and no poll.
- A non-test grep for `slotPoll` in `internal/gatecli` finds only the field declarations, `cli.go:122` (inside `test`'s `testRequest`) and `run.go:172`. `internal/cardverify` sets no `Poll` either, so those calls wait at the pool's default.
- The `detachSeams` type comment at `detachfront.go:77` carries the same "slot poll of every call" wording. Any rewording (such as "of every `test` call") should change both lines together.
- `cardverify.go:33` ("the bounds and launcher of a capped call's front") is accurate for what that command uses and needs no change.

F1 (`run_test.go:71`) is consistent: the literal matches what `RunnerCrashLine` renders, `gateslot` is still used elsewhere in the file, and no other row in that table takes its expected value from the helper.

Outside this change set: `tierrun_test.go:683-696` takes expected closing lines from the same helpers. A zero-context diff of that file against the merge base showed no hit on those names, so I did not count it as a finding.

Tool calls, all read-only; no throwaway repository created:
1. Grep for `seams` descriptions, test uses of the two line helpers, and the `detachSeams` type. My context lacked the possible twins.
2. Grep of `cardverify.go` for `seams` and `slotPoll`, plus the merge-base diff stat. My context had not shown that file.
3. Read `runCardVerify` and `runCard`, and grepped non-test uses of `slotPoll`. My context lacked whether card-verify uses it.
4. Read the `tierrun_test.go` rows and their diff hits, and `cardTarget.runner()`. My context showed neither.
5. Grep of `internal/cardverify` for a pool poll, and of the detach files for another `testRequest` construction (no hits there). Needed to confirm the default poll applies.

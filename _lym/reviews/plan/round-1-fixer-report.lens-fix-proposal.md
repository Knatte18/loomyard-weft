```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (fix-proposal lens).

**1. MEDIUM: card 2's new settle row for `TestCommand_RemoveRemoteSettlesThePendingRecordOfAGonePair` cannot reach the step it is meant to test**
- Changed text, card 2 Tests: "It gains a row that leaves a local archive tag only this machine holds and points the records store's origin at a missing path before the settle: the settle fails with today's listing text wrapping `ErrArchiveFailed` and keeps the pending record".
- Problem: `SettleGonePairTeardown` calls `refuseWhenNothingRemains` before the owed pushes (`internal/fabricengine/pendingteardown.go:101-108`). On a gone pair, that function calls `originPairBranch`. `originPairBranch` reads the records store's origin through `firstOnOrigin(weftRoot, …)` (`internal/fabricengine/pairbranch.go:170-176`) and returns that read's error.
- So with the records origin at a missing path, the settle returns the lookup error before `OwedTagPushes` runs. The row would get neither the listing text nor the `FieldArchiveTags` `ReadFailure`.
- If `originTaskBranchByName` finds the task branch on the code origin first, the read error is nil and the error is not `ErrPairNotFound`. The settle then returns unsettled (`pendingteardown.go:106-108`), and still never reaches the listing.
- What the fix needs: a seam that breaks origin after `refuseWhenNothingRemains` and before the tag listing, or a row that holds the settle's `ReadFailure` check some other way.

**2. MEDIUM: the added rereads and the further `FieldTeardownOrigin` phase re-run origin reads, which breaks D2's process bound**
- Changed text, card 2:
  - "the reader fills it into the job's `TeardownSide` on a `Reread` of `FieldTeardownOrigin` that the rule's answer names after each delete".
  - "Whether origin's tip is behind the local tip is read in a further `FieldTeardownOrigin` phase".
  - The kept claim: "So no path starts more git processes than today's code."
- Problem: card 2 defines the `FieldTeardownOrigin` read as `remoteHeadTip`, `FetchWithArgs` and `isAncestorOrEqual`. Each later read or reread of that field would run ls-remote, fetch and `cat-file` again. Today nothing re-reads origin after a delete or before the behind check (`internal/fabricengine/archive.go:129-167`).
- Card 3 has the same problem. The new `Reread` of `FieldPair` after the task-branch delete re-runs `inspectPair`'s git reads, and today nothing reads after `deleteWarpBranch` (`internal/fabricengine/remove.go:307-310`).
- What the fix needs: say that these rereads copy engine-held results and start no git process, or name a separate field for them.

**3. LOW: card 8's tag-cover fact has no field that names the tag**
- Changed text, card 8: "`WeftLeftoverVerdict` carries the next fact to read in its `Next` field, a `WeftLeftoverFact` naming one of the three ancestry answers (the tag's cover answer with the tag it is for)".
- Problem: `WeftLeftoverFact` is a plain string type with the single constant `WeftFactTagCovers`. No verdict field is stated that names which tag's cover to read next, so the rows over facts read up to each point can't be built for more than one tag.

Further tool calls:
- Read `originPairBranch` in `internal/fabricengine/pairbranch.go:165-195`, to see which origin a gone-pair settle reads before its owed pushes; my context didn't hold it.

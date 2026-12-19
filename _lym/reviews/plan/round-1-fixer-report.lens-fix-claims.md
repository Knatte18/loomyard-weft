```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens, checking the factual claims in the fix against the code at HEAD.

**MEDIUM: card 23 steps 1 and 3 (also card 18's "replaces those it does not leave in place" and card 23's new Intent line).**
The kept tests and `featureClone` cannot stay as they are while step 3 replaces builders they call.
- Step 1 says `TestPush_AFailedRecordAfterALandedTransferStillSucceeds` and `TestOwnBranchPlumbing` "stay as they are", and step 3 leaves `featureClone` in place.
- Step 3 also replaces `publishedClone` and `newRepo` with the rig's, and requires each kept caller to call the rig.
- `featureClone` calls `publishedClone` (`internal/gitrepo/push_destination_integration_test.go:23`).
- The failed-record test calls `publishedClone` (same file, `:133`).
- `TestOwnBranchPlumbing` calls `newRepo` (`internal/gitrepo/ownbranch_integration_test.go:31`).
- "their callers outside those two files move onto the rig" covers none of these three calls.

**LOW: card 2, the `stopEnding` bullet.**
`stopEnding(ctx, producer, s)` takes no log fields, but moved stuck choices pass `"error", err` to `stuck` today (`internal/landingshed/finalize.go:760`, the parent-side merge failure; also `:634` and `:1546`).
Routed through `stopEnding` as written, the warning loses that field. The bullet's "the caller keeps building that error" covers only returned errors, not logged ones.

**LOW: card 22 step 2.**
The list of what a kept row still sets, "(`applyErr`, `finishErr`, `lockErr`, `endErr` or `recordFound`)", omits `applyKeepsRecord`.
The kept row `TheChangeRecordStands` makes the record stand with `applyErr` plus `applyKeepsRecord`, not `recordFound` (`internal/fabriccli/anchor_test.go:809-812`).

The other rewritten claims I checked against the context or the code held:
- the `TaskHead` call site
- the routing early returns
- `remover.run`'s staged reads
- the tests `7fb00112a` changes, compared with the main checkout's files
- where that commit inserts into `moveTrackingRef`
- the transient class in Finalize's choices
- `pushretry_integration_test.go`'s package and seams

Tool calls (1 of 6):
- One grep and sed over `internal/landingshed` and the three gitrepo test files: my context lacked the log-field arguments, the transient sites' bodies and the builder calls inside the kept tests.

I created no throwaway repositories.

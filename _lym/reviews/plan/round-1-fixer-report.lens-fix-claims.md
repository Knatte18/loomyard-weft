```yaml
lens: fix-claims
outcome: reported
```

Checked the claims the fix added or rewrote against the code at HEAD. Two do not hold.

**1. MEDIUM. Card 2's new settle row can't reach the failure it asserts.**
- **Changed text:** card 2, Tests paragraph, the new sentence on `TestCommand_RemoveRemoteSettlesThePendingRecordOfAGonePair`. It says pointing the records store's origin at a missing path makes "the settle fail with today's listing text wrapping `ErrArchiveFailed`".
- **Evidence:** `SettleGonePairTeardown` calls `refuseWhenNothingRemains` before it pushes any owed tag (`internal/fabricengine/pendingteardown.go:101-108`). For a gone pair that calls `originPairBranch`, which reads the code store's origin and then the records store's origin through `firstOnOrigin(weftRoot, …)` (`internal/fabricengine/pairbranch.go:165-178`).
- **Result:** a broken records origin fails there, and the settle returns `originPairBranch`'s raw lookup error. That error is not `ErrArchiveFailed`, and the tag listing never runs. Breaking the code store's origin fails at `originTaskBranchByName` first, so breaking either origin can't reach the listing.
- **Consequence:** the row can't be built as written. The settle's check of `ReadFailures` after `runRule` still has no holder that can be carried out.

**2. LOW. Card 3's new tip-reread sentence misstates two reads.**
- **Changed text:** card 3, Action list. It says the `Reread` of `FieldLocalRefs` "reads the post-commit local records tip and, when a records hold is held, its held ceiling". It also says the next answer tags "the held ceiling when one is held … in local mode an `ActionTag` of the set-aside tag".
- **Evidence for the first part:** `heldCeiling` is a `CommitParents` read of the held commit (`internal/fabricengine/pusherreads.go:81-90`). That is a git process, not a local-refs read.
- **Evidence for the second part:** `setAsideWeftTip` tags `RefSHA("refs/heads/"+weftBranch)` and ignores the hold (`internal/fabricengine/remove.go:401-415`). Only `tagWeftTipForArchive` takes the ceiling (`internal/fabricengine/archive.go:335-339`). As worded, the sentence reads as if local mode's set-aside tag also took the ceiling, which would change today's behaviour.

The other added claims hold:
- the ancestry-read bounds (`archive.go:129-167`);
- the transport and refusal classes of a missing-path and an empty-directory origin (`gitexec/transport.go:99-104`);
- `ReadFailure.Detail` being the reader's own wrapped inner text (`executor.go:76-85`), so card 2's "today's text" claim holds;
- the holders of the moved-origin lease rows (`pairbranch_archive_integration_test.go:37,112`, `remoteteardown_integration_test.go:95`);
- `teardownLockHeldReason` and `cleanupSweepRerun` staying in `cleanup.go`;
- the missing-gitdir shape of the deleted probe test (`remove_refusal_remedy_integration_test.go:86-90`).

Tool calls my context lacked:
1. `pairbranch.go` `originPairBranch` and `remoteteardown.go` `pushOwedArchiveTags`: to check what the settle reads before its tag listing.
2. `remove.go` `setAsideWeftTip`, `pusherreads.go` `heldCeiling`, and the deleted `TestRemove_WarpStatusProbeFailurePushesNoTag`: to check the tip-reread and missing-gitdir claims.
3. `executor.go` `recordTransportFailures`: to check what `ReadFailure.Detail` holds.

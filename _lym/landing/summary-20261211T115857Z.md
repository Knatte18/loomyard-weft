# Fix seven fabric bugs that lose or misreport git state

Seven defects in fabric and the push ledger, each found in review of the code, each fixed at its source with a regression test.
Most of them lost work or recorded a change that did not happen when a read failed or a writer raced the verb.

## Resuming an interrupted anchor change no longer discards later edits

`AnchorChange.resume` restored every wired name under both anchors to HEAD (`git reset`, `git checkout --`, `git clean -f -d`) before it checked anything.
A file a session wrote under `<anchor>/_lym` after the kill was reset or deleted with no tag and no refusal,
and the only check, `refuseUnsettledMoveSource`, ran after the restore had made the paths clean.

The resume now reads the status of the change's paths first.
`fabriccore.UnaccountedMoveChanges` keeps as the move's own only a marker change, a staged deletion under the old anchor,
a staged addition under the new one, or a staged rename to the matching path under the new anchor.
The move starts on a clean source and makes nothing else, so any other change came from a writer after it.
Such a change refuses the resume, naming the paths and the re-run, before anything is restored.
The check after the restore is gone, since the restore always left it nothing to find.

## DropLocal keeps a commit made after it tagged the tip

`DropLocal` read each branch's tip while planning, tagged it, and reset the branch to origin's tip without reading HEAD again.
A commit made in between, such as by a session still running on the pair during a takeover, was moved off the branch with no tag keeping it.
The act loop now reads the tip again just before the reset (`requireTipStands`) and refuses when it moved, naming the new tip and the tag that keeps the old one.

## keepArchiveTag records only a tag it created

`keepArchiveTag` appended `tag_created` when the archive tag already stood on the tip, breaking the mutation record's rule that an entry follows only a real change.
The entry is now appended only in the arm that creates the tag.

## A records replay stops while origin's board tip cannot be read

`weftEndedCandidates` logged a failed read of the Bolt checkout's upstream tip and returned no candidates,
which pull and push took as "origin ended no run", so a local commit of an ended run was replayed and pushed instead of being set aside.
The board tip is now read only once a local commit is known to touch a run, and a failure other than `ErrNoUpstream` is returned.
A push or pull whose commits touch no run is not stopped by a broken Bolt checkout.

## Prune protects a records worktree whose dirtiness probe failed

`applyStalePairProtection` set `Dirty` to `err == nil && dirty`, so a failed `git status` read as clean.
`pruneGroups` then removed the worktree with force and the directory fallback.
The probe's failure is now carried as `PruneCandidate.DirtyErr`.
The rule protects an owned candidate with it, naming the failure and `--force` as the way forward.
An unowned directory keeps its ownership refusal text.

## `lym fabric remove` fails on an origin remote it cannot read

`reconcileForRemove` took any error from `RemoteURL("origin")` as "no origin remote" and fell back to a local-only removal that exits 0,
skipping the origin reconcile, the archive tag push and the remote branch step.
Only `gitrepo.ErrRemoteNotConfigured` now takes that path; any other failure fails the removal, naming the repository.

## PruneLedger keeps an entry that still owes work

`PruneLedger` deleted a gone worktree's push-ledger entry unless it held landings,
so an owed hand-over, a dropped landing or held records on it were lost.
It now keeps any entry holding one of those, the same set `settleLevelEntry` keeps.
It also reads the worktree again inside the ledger lock, so an entry of a worktree made again at the same path between the two reads is kept.

## Design decisions

- The anchor rule lives in `fabriccore` as a pure function over status entries and is tested there as table rows.
  The engine only reads the status and maps it.
- The tip re-check runs after the archive tag is made and before the reset.
  A refusal therefore leaves the old tip tagged and the new commit on the branch, and a re-run tags the new tip.
- `untrackedOnPaths` moved from `destroy.go` to `originreconcilemoves.go` beside the new tip check, so `destroy.go` shrinks.
  Its length ratchet entry drops to the new count.
- `DropLocal` is driven in its engine test through an export in `export_test.go`.
  A package-level hook, nil in production, makes the late commit, following the takeover's existing push hook.
  The test is serial for that reason.

## Tests

- `fabriccore`: `TestAnchorRules/UnaccountedMoveChanges` rows; two `TestPruneEntries` rows for a failed probe.
- `fabricengine`: `TestDropLocal_KeepsACommitMadeAfterItTaggedTheTip` covers the refused move over a late commit, no `tag_created` for a standing tag, and the re-run.
  The new `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection` row `ReplayStopsWhileOriginsBoardTipIsUnreadable` hides the Bolt checkout's git entry.
- `fabriccli`: `TestReconcileForRemove_FailsOnAnOriginRemoteItCannotRead`, a prime with an origin remote and no records repository.
- `runpusher`: `TestPruneLedger` gains a gone entry with a hand-over, one with a dropped landing and one with held records.

## Open risks

- A gone pair's entry holding only held records now stays in the ledger until something clears it.
  The ledger field says held records last until the pair goes, and the pair removal deletes the held-records ref but may leave the entry.
- A stale records worktree that git cannot read at all, which prune used to clear silently, now needs `--force`.

## Merge danger

**Door:** two-way
**Blast radius:** fabric

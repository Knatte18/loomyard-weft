```yaml
lens: affected-set
outcome: reported
```

Affected-set lens: for each change a card makes, the readers and asserters I found and which cards cover them.

**Per change, the set found and the cards covering it**

- **`remoteTeardownJob` and its kinds become `fabriccore.TeardownJob`** (card 1).
  - Set: `remoteteardown.go` (`runRemoteTeardown`, `pushOwedArchiveTags`, the way-forward helpers, `noticeRemoteTeardown`, `teardownHold`, both `finish` methods, `RunTeardownChild`, `discardTaskBranchOnOrigin`).
  - `pendingteardown.go` (`pendingTeardownOf`, `writePendingTeardown`, `keepFailedTeardown`, `pendingTeardownWayForward`, `SettleGonePairTeardown`).
  - `remove.go` (`removePair`), `cleanup.go` (`cleanupOrphan`), `taskbranchdiscard.go` (`DiscardTaskBranch`), `export_test.go` (`WritePendingTeardownForTest`).
  - Tests: `TestNoticeRemoteTeardown`, `TestPendingTeardowns`, `TestRunTeardownChild_SettlesThePendingRecordOnceItEnds`, `TestChildHold_Finish`, both `TestFailedRemoteSteps_*`.
  - Cards: card 1 covers all of it.
- **`failedRemoteSteps` deleted** (card 1).
  - Set: `remoteteardown_namespace_integration_test.go:47,86`.
  - Cards: card 1 covers it.
- **`archiveWeftTip`, `weftArchive` and `ArchiveWeftTipForTest` deleted; `remoteOutcome` edited** (card 2).
  - Set: `export_test.go:694-698`, `onerepository_lifecycle_integration_test.go:285`, the three `TestArchiveWeftTip*` tests.
  - Readers of `out.archive`: `remove.go:373` (`removePair`) and `cleanup.go:284` (`cleanupOrphan`).
  - Comments naming `archiveWeftTip`: `prune.go:23`, `archive_integration_test.go:1` (the file header; the file keeps the `tagTargetAt` and `countKind` helpers), `pairbranch_archive_integration_test.go:24`, `remove_archive_integration_test.go:81` and `:96`.
  - Cards: card 2 covers the export, the lifecycle test and `prune.go`. Card 1 edits `removePair` and `cleanupOrphan` for the type alone; cards 3 and 4 edit them later. No card covers the three test comments or the file header.
- **`pushLocalArchiveTags` and `pushOwedArchiveTags` deleted** (card 2).
  - Set: `cleanupremotewarp.go:172` (`deleteLeftoverUnderLock`), `pendingteardown.go:111` (`SettleGonePairTeardown`).
  - Cards: cards 2 and 5 cover them.
- **`pairState` and `inspectPair` reshaped into `PairFacts`; `branchPartRemains` deleted; `refuseWhenNothingRemains` edited** (card 3).
  - Set: `remove.go` (`removePair`, `refuseRemoval`), `pairparts.go:18-28` (`Topology.PairParts` reads `taskWorktree`, `siblingWorktree`, `siblingBranch`, `taskBranch`, `strayPath`), `pendingteardown.go:101,106` (`SettleGonePairTeardown` calls `inspectPair` and needs `refuseWhenNothingRemains`' `ErrPairNotFound`).
  - Cards: card 3 covers `remove.go` only.
- **`refusePrimeSlug` edited** (card 3).
  - Set: `remove.go:648`, `destroy.go:1407` (`Topology.RemoveStrayTaskPath`).
  - Cards: card 3 covers `remove.go` only.
- **`primaryWeftBranch` edited, its rule moving to `fabriccore.PrimaryWeftBranch`** (card 4).
  - Set: `cleanup.go:100`, `destroy.go:832` (`resolvePairWeftBranch`), `destroy.go:851` (`resolveManagedBranch`). Both `destroy.go` sites are gate ownership checks that embed its error text.
  - Cards: card 4 covers `cleanup.go` only.
- **`unlandedReason` edited; `keptReason` and `hasWeftEvidence` deleted** (card 5).
  - Set: `cleanupremotewarp.go:101-103` only.
  - Cards: card 5 covers it.
- **`applyStalePairOwnership`, `applyStalePairProtection` and `removeStalePair` edited** (card 6).
  - Set: `prune.go:96-142` only.
  - Cards: card 6 covers it.
- **`archiveOwnerTip` and `readSideOwnerArchives` edited; `ownerArchiveSlug` deleted** (card 7).
  - Set: `ownerarchive.go:85,242,274`, `handover.go:116` (`HandOverTips`, part 4's concern).
  - Cards: card 7. `HandOverTips` is only under its Uses, which holds while `archiveOwnerTip` keeps its signature (card 7 gives no arrow).
- **`judgeWarpLeftover`, `probeWeftLeftover` and `probeLiveLocalWeft` edited** (card 8).
  - Set: `add.go:493`, `remoteleftover.go:103,129`.
  - Cards: card 8. With no re-sign arrow, `add.go` keeps its call.
- **`teardownLockRefusal` edited** (card 9).
  - Set: `teardownlock.go:162`, `remoteteardown.go:451`.
  - Cards: card 9. The signature is kept.
- **Docs.** No `pattern/` file, `PATTERN.md` or `internal/fabricengine/doc.go` names any deleted symbol. The only hits outside the code are `docs/research` measurement records, which are exempt.

**Findings**

1. MEDIUM, consistency, `_lym/plan/03-remove-rule.md` (Edit list).
   - Card 3 reshapes `pairState` and `inspectPair` and deletes `branchPartRemains`. Two of their callers are in no card's targets for this change:
     - `Topology.PairParts`, which reads five `pairState` fields.
     - `Topology.SettleGonePairTeardown`, which calls `inspectPair` and relies on `refuseWhenNothingRemains` returning `ErrPairNotFound`.
   - Evidence: `internal/fabricengine/pairparts.go:18-28`, `internal/fabricengine/pendingteardown.go:101,106`.
2. MEDIUM, consistency, `_lym/plan/04-cleanup-rule.md` (Edit and Uses).
   - Card 4 moves `primaryWeftBranch`'s rule and text into the core. Its two callers in the destructive gate are not listed: `resolvePairWeftBranch` and `resolveManagedBranch`. Both embed its error and fail closed on it, and the overview's shared decision says no rule moves into `destroy.go`.
   - The card should name them and state that the engine wrapper keeps its signature and error text for them.
   - Evidence: `internal/fabricengine/destroy.go:832,851`.
3. LOW, consistency, `_lym/plan/03-remove-rule.md` (Edit list).
   - Card 3 edits `refusePrimeSlug`, presumably to make the prime name a snapshot fact. Its other caller, `Topology.RemoveStrayTaskPath`, is not listed, and that caller needs the same refusal and text.
   - Evidence: `internal/fabricengine/destroy.go:1407`.
4. MEDIUM, design, `_lym/plan/02-teardown-child-rule.md` (Edit list).
   - Card 2 deletes `weftArchive` and edits `remoteOutcome`. `removePair` and `cleanupOrphan` read `out.archive.localTag` and `out.archive.originTag`, and card 2 lists neither.
   - Card 1 touches them for the type alone, and cards 3 and 4 change them only later. So after card 2 those two reads point at a deleted type unless card 2 also edits them.
   - Evidence: `internal/fabricengine/remove.go:373`, `internal/fabricengine/cleanup.go:284`, `internal/fabricengine/remoteteardown.go:89`.
5. LOW, consistency, `_lym/plan/02-teardown-child-rule.md` (Intent, last paragraph).
   - Card 2 updates the comment in `prune.go` that names the deleted `archiveWeftTip`, but three test-file comments and one file header still name it after the card:
     - The header of `archive_integration_test.go`. The file survives, since it still holds the `tagTargetAt` and `countKind` helpers.
     - The `wantArchiveTag` doc in `pairbranch_archive_integration_test.go`.
     - Two comments on `TestRemove_ReusesSameTipArchiveTag`.
   - Evidence: `internal/fabricengine/archive_integration_test.go:1,24,40`, `internal/fabricengine/pairbranch_archive_integration_test.go:24`, `internal/fabricengine/remove_archive_integration_test.go:81,96`.

**Tool calls**

1. A repository-wide grep for every deleted or moved symbol outside its defining file. The manifest's searches covered card 2's symbols only, not cards 1, 3, 5 and 7.
2. Read the hits from call 1 outside `archive_integration_test.go`. The call 1 output was too large to show inline.
3. Mapped each use of the job type and `remoteOutcome` to its enclosing function, and grepped the callers of every helper cards 3–9 edit. The manifest had no caller list for them.
4. Read `destroy.go:822-860`, `destroy.go:1398-1412` and `pairparts.go:1-40`, to see what the callers call 3 found depend on.

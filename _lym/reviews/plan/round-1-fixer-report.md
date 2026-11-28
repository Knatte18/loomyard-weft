---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The callers' check of ReadFailures is one engine helper, pushOwedTagsByRule, which both callers use. Its own tier1 test holds it, because the gone-pair settle cannot reach a failed tag listing over git: refuseWhenNothingRemains reads both origins first (pendingteardown.go:101-108)."
  - id: F2
    disposition: fixed-differently
    reason: "The texts and the unwrap are as proposed. The proposed seam row that breaks origin as mustBreakOrigin does pins the transport path, not the unwrap: a missing remote path is a transport failure (gitexec/transport.go:99-102). So there are two rows, a missing path for the transport path and an existing directory that holds no repository for the non-transport unwrap."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The fix's first branch would keep branchPartRemains in the engine beside the core's remains rule, so the rule would live twice. Instead the card creates PairFacts.Remains, refuseWhenNothingRemains calls it, and the three callers keep every signature and error."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
---

# Round 1 fixer report: plan

## Changes

- **F1** (fixed differently), cards 2 and 5. Card 2 creates `pushOwedTagsByRule`, which runs `OwedTagPushes` through `runRule` and then reads the snapshot's `ReadFailures`.
  - A `ReadFailure` of `FieldArchiveTags` returns `pushLocalArchiveTags`' listing text, wrapping `ErrArchiveFailed`. `SettleGonePairTeardown` then keeps the pending record, and `deleteLeftoverUnderLock` sets `entry.Error` and deletes nothing.
  - Card 5's intent and `TestRemoteWarpSweep` gain the `ReadFailure` ending: the entry's `Error` is filled, with no landed reread and no delete.
  - `TestTeardownChild` gains the row for `OwedTagPushes` composed alone.
  - The new `TestPushOwedTagsByRule_UnreadOriginTagsFailWithTheListingText` (tier1, through `PushOwedTagsByRuleForTest`) holds the helper's check.
  - Not made: the proposed settle row in `TestCommand_RemoveRemoteSettlesThePendingRecordOfAGonePair`. `refuseWhenNothingRemains` reads both origins before the tag listing (`pendingteardown.go:101-108`, `pairbranch.go:165-178`), so the row cannot reach the failure.
- **F2** (fixed differently), card 2 Facts.
  - Each read's error is wrapped in today's text, and `ReadFailure.Detail` carries that text.
  - `runRemoteTeardown` unwraps the `fieldReadError` and sets the outcome's archive error, wrapping `ErrArchiveFailed`. `FailedTeardownSteps` names the archive step with its way forward, and `keepFailedTeardown` keeps the record.
  - `TestTeardownResult` gains the row for a transport `ReadFailure`'s text.
  - Not made as proposed: the single seam row that breaks origin as `mustBreakOrigin` does. It reaches only the transport path (`gitexec/transport.go:99-102`). The seam test gains two rows instead: a missing path for the transport path, and an existing directory with no repository for the non-transport unwrap (`transport.go:102`).
- **F3**, card 3's Action list.
  - The list ends after the commit with a `Reread` of `FieldLocalRefs`. The next answer tags the reread tip, or the held ceiling through `heldCeiling`, and `WeftTip` takes the tagged tip.
  - Local mode's set-aside tag ignores the hold, as `setAsideWeftTip` does.
  - `TestRemoval` gains the reread-tip row, and `TestRemove_Snapshot` gains the post-commit-tip, one-tag assertion.
- **F4**, the channel for each card:
  - Card 2: `FieldTeardownDeletes` rereads the delete results into `TeardownSide`, and `TeardownResult` copies them.
  - Card 3: `FieldTaskBranchDelete` rereads `(deleted, keptReason)` into `RemoveFacts`.
  - Card 4: `CleanupFacts` holds the per-candidate lock answer, rereads and kept results, and `CleanupEntries` builds the entries from them.
  - Card 5: `RemoteWarpFacts` holds the same, and `RemoteWarpEntries` builds `Reason` and `Error`.
  - Each card's test gains a runner-kept refusal-reason row.
- **F5**, card 2: `remoteOutcome` keeps an unnamed `archive struct{ localTag, originTag string }` field.
- **F6**, card 2:
  - Whether origin holds the tip is read only for a removal.
  - Whether origin's tip is behind is read in a later `FieldTeardownAncestry` phase, only while origin's tip still differs.
  - `TestTeardownChild` gains the no-ancestry-after-a-landed-push row, and the seam test asserts the phases on that path.
- **F7**, cards 1, 2, 4 and 5:
  - `ArchiveTagPush` carries the remote's name, and so do `TeardownFacts`, `CleanupFacts` and `RemoteWarpFacts`, each filled from `originRemoteName`.
  - The busy lock is a verdict, and the engine fills its reason from `teardownLockHeldReason`, which stays in `cleanup.go`.
- **F8**, card 3: the task-branch delete never fails the list. `TestRemoval` gains the failed-lookup row, which still lists the seam call.
- **F9** (fixed differently), card 3:
  - `pairState`, `inspectPair`, `refuseWhenNothingRemains` and `refusePrimeSlug` keep their signatures, errors and texts.
  - `PairParts`, `SettleGonePairTeardown` and `RemoveStrayTaskPath` are listed under Uses as unchanged.
  - The card creates `PairFacts.Remains` in place of the deleted `branchPartRemains`.
  - Not made: keeping `branchPartRemains`. That would state the remains rule in both the engine and the core.
- **F10**, card 9:
  - `DetachedPushFacts` records whether the lock was tried and whether the paths were read.
  - The engine calls the rule after each read, and the lock skip applies only once the lock was tried.
  - `TestTeardownLockRules` gains rows over facts read up to each point.
- **F11**, card 3:
  - `TestValidateWorktreeSlug` holds the slug rule, and `TestRemove_Snapshot` gains a reserved-slug row.
  - `TestRemove_StatusFailureNamesPathAndCommandOnce` gains a missing-gitdir row.
  - The deleted-tests line names these holders.
- **F12**, card 3: an origin-unread kind, mapped to the read's text, with a `TestRefuseRemoval` row for it.
- **F13**, card 4: `primaryWeftBranch` stays the engine wrapper. Its two `destroy.go` callers are listed under Uses.
- **F14**, card 7: the deleted test is added to the Delete list.
- **F15**, cards 1 and 2:
  - `wantArchiveTag` and `TestRemove_ReusesSameTipArchiveTag` are added to card 2's Edit list.
  - Card 2 rewrites the file comments of `archive_integration_test.go` and `archive.go`, and card 1 rewrites the one of `remoteteardown.go`.
- **F16**, card 3: the refill check is out of the list-ending runners, and the engine returns `strayErr` after the hand-off.
- **F17**, card 2: the records-root lookup in the delete runner is named a fail-loud wiring guard, with today's text.
  - Not cited: `refusal-spec.md`, which I did not read, so the card states the guard without it.
- **F18**, card 8:
  - The on-demand ancestry answers are `*bool`, nil while unread.
  - The verdict carries `Next`, a `WeftLeftoverFact` created with three constants, and `NextTag` for a tag's cover answer.
- **F19**, card 2: the two moved-origin rows are credited to `TestCleanup_ApplyArchivesEachOrphanBeforeDeleting`'s `OriginMovedBeforeTheDeleteKeepsItsBranch` row and the seam test's `removeBeforeWeftDeleteHook` row. The seam test keeps that row.
  - The cleanup test is named in card 2's prose only, never in its Uses list, since card 4 edits it later and a card may not use a later card's target. Card 4 states that its seam test keeps the `OriginMovedBeforeTheDeleteKeepsItsBranch` row.

## Gate repair

- The `uses-later-target` finding on card 2: card 2 listed `internal/fabricengine_test#TestCleanup_ApplyArchivesEachOrphanBeforeDeleting`, which card 4 edits, under its Uses. Fixed: card 2 drops that entry and keeps the test only as a named holder in its Tests paragraph; card 4 commits to keeping the row card 2 credits.

## Self-check

- fix-consistency, MEDIUM. `00-overview.md` still listed `ErrStrayPathKept` among the runner-returned sentinels. Fixed: it now survives as the engine's own return after the hand-off.
- fix-consistency, MEDIUM, merged with fix-proposal's second finding. The rereads after the deletes, and the later behind phase on `FieldTeardownOrigin` and `FieldPair`, would rerun git. Fixed with fields of their own:
  - `FieldTeardownAncestry` runs the one ancestry read;
  - `FieldTeardownDeletes` (card 2) and `FieldTaskBranchDelete` (card 3) copy kept results in process and start no git process.
- fix-consistency, LOW. The `TestValidateWorktreeSlug` glyph named the wrong package. Fixed to `internal/fabricengine#TestValidateWorktreeSlug`.
- fix-claims, MEDIUM, merged with fix-proposal's first finding. The settle row could not reach the tag listing. Fixed: the `pushOwedTagsByRule` helper and its own test replace the row (see F1).
- fix-claims, LOW. `heldCeiling` is no local-refs read, and the set-aside tag ignores the hold. Fixed in card 3's wording.
- fix-proposal, LOW. Card 8's verdict could not name which tag to read. Fixed: a `NextTag` field.
- fix-affected-set, MEDIUM. `originRemoteName` is also spelled by card 5's no-origin `SkippedReason` and delete error text, and by card 4's pre-check skip reason. Fixed: `CleanupFacts` and `RemoteWarpFacts` carry the remote's name.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.

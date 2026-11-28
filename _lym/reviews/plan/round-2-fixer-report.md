---
dispositions:
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed
---

# Round 2 fixer report: plan

## Changes

- **F20**, card 2.
  - Facts: the reader wraps a `FieldArchiveTags` failure once, without the sentinel, as `push the archive tags of "<slug>" that only <dir> holds: list the archive tags on "origin": <err>`, and that `ReadFailure`'s `Detail` carries the whole text.
  - Engine: `pushOwedTagsByRule` returns a `ReadFailure`'s `Detail` wrapped in `ErrArchiveFailed`.
    For an error `runRule` returns, it unwraps the `fieldReadError` and wraps the inner error in `ErrArchiveFailed`, adding no second prefix and no `read archive_tags of …` text.
  - Rules: `TeardownResult` adds nothing to a tags `ReadFailure`'s `Detail` except `ErrArchiveFailed`'s message.
  - Tests: the non-transport path is the second case of F24's sweep row.
- **F21**, card 2.
  - Facts: the reader never returns an error to `runRule` for the code side's task-tip lookup or fetch.
    It records any failure in the code `TeardownSide` with today's text.
    The transport-`ReadFailure` sentence names this as the exception.
  - Rules: the task-delete bullet lists no delete when the code side recorded a failed lookup or fetch.
    `TeardownResult` copies the text as the task delete's kept reason with failed set, and leaves the archive error empty.
  - Tests: a `TestTeardownResult` row, `TestTeardownChild`'s wording, and a seam-test row with the code origin at an existing non-repository directory on a `delete_task_on_origin` job.
    That row asserts the failed step is the task delete, not the records archive.
- **F22**, card 5.
  - Creates `SeamOwedTagPushes`.
  - The owed pushes become an `ActionSeamCall` whose runner calls `pushOwedTagsByRule` with a discard-kind job of the slug and no task tip.
    A failed call fills `Error` with the outcome's `Detail` and lists no landed reread and no delete.
  - Dropped the `Snapshot.Teardown` fill.
  - `TestRemoteWarpSweep`'s failed-push and `ReadFailure` rows become one failed seam-call row.
  - Card 5 now says that the broken-origin row card 2 adds stays among the interleaving rows.
  - Card 2's `TestTeardownChild` names `pushOwedTagsByRule` as what runs `OwedTagPushes` alone for both callers.
- **F23**, card 3.
  - Creates `FieldRemovedPair`.
  - The list holding the two worktree removals and the task-branch delete rereads `FieldRemovedPair` and `FieldTaskBranchDelete`, also when it ends on the failed sibling removal.
  - `RemoveFacts` holds the removed-pair facts apart from `PairFacts`.
  - The sibling-failure sentence, `DeleteWeftOnOrigin` and `RemovalResult`'s steps now name those facts.
  - `TestRemoval` gains the two failed-sibling rows.
- **F24**, card 2.
  - Removed the `PushOwedTagsByRuleForTest` and `TestPushOwedTagsByRule_UnreadOriginTagsFailWithTheListingText` Create lines.
  - Added `TestCleanupRemoteWarp_ApplyDeletesOnlyTheCandidate` under Edit and `CleanupRemoteWarpWithHookForTest` under Uses.
  - The helper-test sentences are replaced by a tier1 row of that test.
    The row runs `mustBreakOrigin` on the code repository from the after-enumerate hook, and a second case uses a non-repository directory (F20).
    The row holds the `ReadFailure` check the gone-pair settle shares.
- **F25**, card 2: `OriginMovedBeforeTheDeleteKeepsItsBranch` alone holds the moved-origin rows; the `removeBeforeWeftDeleteHook` claim is gone.

## Self-check

- fix-claims, MEDIUM, merged with fix-proposal's MEDIUM: fixed.
  - The defect: card 3's task-worktree step dropped today's registered-worktree condition, and it read the task path after the whole list, so a late refill would drop the step.
    Today the path is read right after `removeWarpWorktreeDir` (`remove.go:257-275`).
  - The fix: the task worktree removal's runner keeps the path's presence, read right after `removeWarpWorktreeDir` as today, and `FieldRemovedPair` copies it.
    The step needs a registered task worktree.
    `TestRemoval` gains rows for a refilled path and a hand-removed worktree.
- fix-proposal also left unverified that `FailedTeardownSteps` names a task-delete step; fix-consistency confirmed today's `failedRemoteSteps` has one (`remoteteardown.go:262-263`), which card 1 carries over. No change.
- fix-consistency: no findings.
- fix-affected-set: no findings.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.

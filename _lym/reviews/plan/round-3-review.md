---
verdict: BLOCKING
findings:
  - id: F26
    severity: BLOCKING
    class: design
    location: _lym/plan/03-remove-rule.md:114
    summary: "Card 3 runs the refill check, the push-record clears, the held-records ref drop and the housekeeping after the rule ends, which is after the SeamTeardownChild hand-off; remove.go:291-327 runs all of them before hold.finish at remove.go:356, and the refill check before deleteWarpBranch."
    fix: "In card 3, replace the sentence at line 113 that runs these after the rule ends, keeping only the workspace regeneration there (it is deferred today). State that the ActionRefDelete runner of the local task branch first runs removeAfterTeardownHook, then the refill check when the pair had a registered task worktree, and then deleteWarpBranch; the rule lists that action only when the sibling removal did not leave the sibling worktree on disk, so the exits match today's. State that outside local mode the SeamTeardownChild runner does the failed-push record clears, dropHeldRecordsRef and the housekeeping (housekeepHook, then housekeepStores) before it hands the job to the teardown hold, and that in local mode, which lists no seam call, the engine does the clears and the ref drop after runRule and runs no housekeeping. Keep strayErr as line 114 says. In the TestRemove_Snapshot paragraph, add that a hook set through SetHousekeepHookForTest fires before the one set through SetTeardownChildReadHookForTest, which pins the housekeeping ahead of the hand-off."
  - id: F27
    severity: BLOCKING
    class: design
    location: _lym/plan/02-teardown-child-rule.md:115
    summary: "Card 2's removal list says that with no origin remote the rule lists nothing, so the task-branch delete is lost when only the records store lacks an origin; remoteteardown.go:126-145 skips only the records steps then, and also when the records tip is empty, and still runs deleteTaskBranchOnOrigin."
    fix: "In card 2's Rules, rewrite the bullet at line 109: with no origin remote on the records store, or with no records tip (the branch is neither local nor on origin), the rule lists no records step (no branch push, tag, tag push or records delete), records today's skip reason in the no-origin case, and goes on to the DeleteTaskOnOrigin bullet, which applies unchanged. Say the same in the bullet at line 115. In TestTeardownChild add two rows: a removal with delete_task_on_origin whose records store has no origin still lists the task branch's delete, and one whose records tip is empty lists that delete and no records action."
prior:
  - id: F20
    status: resolved
  - id: F21
    status: resolved
  - id: F22
    status: resolved
  - id: F23
    status: resolved
  - id: F24
    status: resolved
  - id: F25
    status: resolved
---

### [BLOCKING] Card 3 moves the removal's local steps past the hand-off

**Location:** `_lym/plan/03-remove-rule.md:113-114`

**Issue:** The rule's last action outside local mode is the `SeamTeardownChild` call, so "after the rule ends" is after the hand-off.
Today the refill check, the push-record clears, `dropHeldRecordsRef` and the housekeeping all run before `hold.finish`,
while the command still holds, or has had its child hold, the teardown lock for this slug.
The in-process hold releases the lock inside `finish` (`remoteteardown.go:353-354`), so those steps would run unlocked,
and in production they would race the detached child.
The refill check would also run after the task-branch delete,
which reorders the `mutations` record (D4, D5; `remove.go:299-310`).
No test checks that the clears or the housekeeping run before the hand-off.

### [BLOCKING] Card 2 drops the task-branch delete when only the records store has no origin

**Location:** `_lym/plan/02-teardown-child-rule.md:109` and `:115`

**Issue:** "With no origin remote, nothing" heads the list that also holds the task-branch delete,
and the delete bullet's exceptions name only the code store.
Today `archiveSkipped` or an empty lease tip skips the records delete alone,
and `DeleteTaskOnOrigin` is obeyed after it (D2, D5).
No planned or kept row covers this shape:
`TestRemove_NoOriginUnderRemoteReportsSkipReasonAndCompletesTeardown`, which card 3 deletes,
adds its pair with `SkipPush` and asserts nothing of the code branch.

## Focus verdicts

- `pushOwedTagsByRule` failures: a transport listing failure arrives as a `ReadFailure` and a non-transport one as a
  `fieldReadError`; each is wrapped in `ErrArchiveFailed` once and carries the listing prefix once. Not a defect.
- Code side's task-tip lookup and fetch: ends as the task delete's kept reason with failed set,
  and the named seam row reaches it. Not a defect.
- Cards 2 and 5: both name `pushOwedTagsByRule` as the owner, and card 5's rows can be built under it. Not a defect.
- Card 3's rereads: each fact has a named source, also when the list ends early. Not a defect.
- Owed-push tests: they go through `CleanupRemoteWarpWithHookForTest`, and the Create, Edit and Uses lines match.
  Not a defect.
- Holders of deleted tests: card 2 no longer claims the seam test's hook moves origin.
  Card 7 names no holder for `AnUnreachableOriginFailsTheArchive` (see below).
- Card 3's ordering: F26.
- Records store with no origin: F27.

## Rejected

These are observed but not raised: the round is incremental, and each is below BLOCKING or off the changed text.

- Card 7 (not a changed file) keeps one diverged row of `TestArchiveOwnerTips` and names no holder for
  `AnUnpushedCodeTipIsTaggedOnTheCodeOrigin`, `AnUnpushedRecordsTipIsTaggedOnTheRecordsOrigin` or
  `AnUnreachableOriginFailsTheArchive`.
- Card 7 also drops `TestReadOwnerArchives`' decoy-branch, records-branch and keep-filter rows.
  `OwnerArchiveListed`, which takes two booleans, cannot see which branch a side is judged against, nor the filter.
  This is worth the parent's attention, since D5 wants a holder for each rule.
- Card 2 reads origin's archive tags per job, not per store.
  With two stores, a failed code-store listing would end the job before the records tags that today are pushed first.
- Card 2 requires today's text for a failed owed push but does not say that the `ActionTagPush` runner adds the listing
  prefix and `ErrArchiveFailed`, which `pushArchiveTag` alone does not.
- Card 3's `RemovalResult(snapshot)` has no stated source for the in-process child's outcome,
  and its list of steps omits the record-commit, archive and origin steps.
- Card 2's holder for the removal's moved-origin rows runs `Cleanup`,
  so no engine test would assert `RemoveResult.RemoteBranchKeptReason` from a rejected lease.
- Card 2's broken-origin seam rows say they assert a wrap of `ErrArchiveFailed`,
  but `RunTeardownChild` returns nil on a failed step, so only the message text is observable there.
- Several teardown tests are named by no card, such as those in `remove_finish_integration_test.go`,
  although the added entry on cutting test code asks for the rule each kept test alone guards.
- The `lens-review*.md` files in the plan directory are not in the Card Index and were not read.

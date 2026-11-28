---
dispositions:
  - id: F26
    disposition: fixed
  - id: F27
    disposition: fixed
---

# Round 3 fixer-report

## Changes

- **F26** (`_lym/plan/03-remove-rule.md`), fixed as proposed.
  The sentence that ran the local steps "after the rule ends" is replaced:
  - The task branch's `ActionRefDelete` runner runs `removeAfterTeardownHook`, then the refill check when the pair had a registered task worktree, then `deleteWarpBranch`.
    The rule lists that action only when the sibling worktree is not left on disk, which matches `remove.go:291-307` and `removeSibling`'s error exit at `remove.go:450-456`.
  - Outside local mode, the `SeamTeardownChild` runner clears the failed-push records, runs `dropHeldRecordsRef` and then the housekeeping (`housekeepHook`, then `housekeepStores`) before it hands the job off.
    This matches `remove.go:312-327` before `hold.finish` at `remove.go:356`.
  - In local mode the engine runs the clears and the ref drop after a `runRule` that ended on no failed action, and runs no housekeeping.
  - The workspace regeneration stays deferred.
  - The seam-call sentence now points at these local steps.
  - The `strayErr` sentence now says that the task branch's runner keeps the error.
  - The `TestRemove_Snapshot` read-hook row also asserts that the `SetHousekeepHookForTest` hook fires before the `SetTeardownChildReadHookForTest` hook.
    `SetHousekeepHookForTest` is added to Uses.
- **F27** (`_lym/plan/02-teardown-child-rule.md`), fixed as proposed.
  - The no-origin bullet is rewritten: with no origin on the records store, or with no records tip, the rule lists no records step.
    The no-origin case keeps today's skip reason, and both cases go on to the `DeleteTaskOnOrigin` bullet.
    This matches `remoteteardown.go:126-145` and the empty-tip return at `archive.go:115-116`.
  - The `DeleteTaskOnOrigin` bullet says that these records cases leave the task delete as it is.
  - `TestTeardownChild` gains two rows:
    - With no records origin, the task delete is still listed when the code store's origin holds the task branch.
    - With an empty records tip, the task delete is listed and no records action is.

## Self-check

- fix-claims, MEDIUM: "while this call holds the teardown lock" was wrong in production, where a detached child holds the lock (`remoteteardown.go:327`, `:338`).
  Fixed as proposed: "while the teardown lock is held, by this call or by the child it started".
- fix-consistency, LOW: the `strayErr` sentence did not say that the task branch's runner keeps the refill error.
  Fixed as proposed.
- fix-proposal, LOW: the new no-records-origin row of `TestTeardownChild` left out that the code store's origin must hold the task branch.
  Without that condition it contradicts the `DeleteTaskOnOrigin` bullet.
  Fixed as proposed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. For each guard, refusal, branch and test row the cards add, I traced how a real entry point reaches it.

**Per guard, reachable or not**

- **Card 1**
  - `PendingWayForward`, unknown kind: reachable, from a record an earlier binary wrote.
  - `archiveTagPushOf` returns nil: reachable for an unreadable namespace, an empty tip or an empty records root.
- **Card 2, `OwedTagPushes`**
  - "no local tag reads no origin" and "own tip left out": reachable.
  - `ReadFailure` of origin's tags ends the job: reachable inside `TeardownChild`. In the `SettleGonePairTeardown` and `deleteLeftoverUnderLock` callers it recurs unguarded (finding F1).
  - A failed owed push ends the job: reachable.
- **Card 2, `TeardownChild` and its tests**
  - No-origin skip, records-side `ReadFailure` and task-tip `ReadFailure`: reachable.
  - Refused branch push goes on: reachable through `RefusedBranchPushNeverFailsTheRemoval`.
  - Diverged or ahead origin tip gets a tag: reachable.
  - Leased deletes, and no task delete when the code store has no origin: reachable.
  - Records-root lookup failure in the delete runner: reachable only if `RecordsRepoRoot` succeeds earlier in the same process and fails later; no named test reaches it (finding F6).
  - Seam test's clash row (a hand-written job with a planted tag at another commit): reachable. The planted tag is not the own tip's tag, so `OwedTagPushes` pushes it first, and the `ActionTag` clash then ends the job before any delete. This matches today.
- **Card 3, `RefuseRemoval`**
  - Origin read asked only when nothing local remains: reachable.
  - Gone task worktree skips the task-side dirtiness read: reachable.
  - Unreadable prime name refuses nothing: reachable by a core row only; a real entry needs broken geometry.
  - `ReadFailure` of the origin read refuses: reachable when origin is unreachable, but no `RemoveRefusalKind` maps it to an error (finding F3).
- **Card 3, `TestRemove_Snapshot` hook row** (shared try of the teardown lock while the in-process hold keeps it exclusive): reachable. `internal/lock` uses flock (`lock.go:27`, `:98`), and a second open file description in the same process conflicts.
- **Card 3, `TestRemove_RefusesATargetThatTurnedDirtyAfterTheSnapshot`**: reachable.
  - Dirtiness is read before the lock, `removeAfterLockHook` runs after it, and `removeWarpWorktreeDir`'s gate (`dirtyScopeAll`, force false) refuses.
  - The registered-worktree path then returns "run git worktree remove…", wrapping the refusal (`remove.go:922-934`), and the sibling is never reached.
- **Card 3, `Removal` branches**
  - A failed sibling removal ends the list only when the sibling is still on disk: reachable, through a branch or prune failure in `removeWeftWorktree`.
  - Destructive refusal of the task-branch delete goes on: reachable. A non-refusal failure of the same delete is unguarded (finding F4).
  - Local mode's `ErrPairBusy`: reachable (`BusyLocksReturnErrPairBusyWithThePairIntact`).
  - "Refill check keeps `ErrStrayPathKept`" as a list-ending action: not reachable as the card describes it (finding F5).
- **Card 4, `CleanupOrphan`**
  - Busy lock, other lock error, failed or live reread, failed tag, archive-skip suppressing the seam call, failed in-process remote half: all reachable.
  - `PrimaryWeftBranch` refusals: reachable.
- **Card 5, `RemoteWarpDelete`**
  - Busy lock, other lock error, checked-out reread, failed owed push, landed reread, refusal or lost lease: reachable.
  - `ReadFailure` of origin's tags: reachable and unguarded (part of F1).
  - No apply or unknown pull requests delete nothing: reachable.
- **Card 6**: every `PruneEntries` pass and the force and ownership rows are reachable.
- **Card 7**: the owner-archive predicates are reachable. The moved archive-parent rows are reachable through `RunPush{Parent}`, which `handover.go:258` passes to `HandOverTips`.
- **Card 8**: each `JudgeWeftLeftover` verdict is reachable from Add. The "next fact to read" branch is only reachable if the facts struct can say a fact is unread (finding F7).
- **Card 9**
  - `TeardownLockRefusal`, both texts: reachable.
  - `DetachedPushSkip`'s pause-first branch can't be told from the "removal holds the lock" branch before the lock is tried (finding F2).
  - The covered-child row: reachable.

**Findings**

- **F1 — BLOCKING, design.** Cards 2 and 5, `internal/_lym/plan/02-teardown-child-rule.md` ("SettleGonePairTeardown and deleteLeftoverUnderLock run OwedTagPushes through runRule…") and `05-cleanup-remote-warp-rule.md` ("then OwedTagPushes over the code store alone, a failed push filling Error").
  - `runRule` records a transport failure of origin's tag read as a `ReadFailure` and returns a nil error once the rule's answer is empty (`executor.go:125-131`, `:160-161`). Card 2's rule "ends the job with no further action" in that case.
  - So at `SettleGonePairTeardown` and `deleteLeftoverUnderLock`, "tags unread" looks the same as "nothing owed" unless the caller inspects `snapshot.ReadFailures`. Neither card names that check.
  - In card 5 the guarded site recurs unguarded: after a `ReadFailure` the candidate goes on to the landed reread and the origin delete, which the owed push was there to precede.
  - Today `pushLocalArchiveTags` returns `fail(...)` on the `remoteTagsUnder` error (`archive.go:299-302`). `SettleGonePairTeardown` then keeps the record and returns `ErrArchiveFailed` (`pendingteardown.go:111-113`), and `deleteLeftoverUnderLock` fills `Error` and deletes nothing (`cleanupremotewarp.go:172-175`).
  - Fix: each card states that a `ReadFailure` of `FieldArchiveTags` gives today's `ErrArchiveFailed`-wrapped error or `entry.Error` and stops before the delete. Card 5's `TestRemoteWarpSweep` and a settle row each get a `ReadFailure` row.
- **F2 — MEDIUM, design.** Card 9, `09-teardown-lock-rule.md` (`DetachedPushFacts` and `DetachedPushSkip`).
  - The skip order puts the pause before any lock or flag, and the card says the engine "keeps reading each fact just before it is needed" (`teardownlock.go:99-131`).
  - So the rule must be asked before the teardown lock is tried. The facts hold only "a teardown slug is set and its shared lock was won", so a call before the try reads a set slug with an unwon lock as "a removal holding the teardown lock" and skips wrongly.
  - Fix: the facts carry whether the lock was tried (a not-yet-read state), or the card names the call points and the partial facts at each.
- **F3 — MEDIUM, consistency.** Card 3, `03-remove-rule.md` ("A ReadFailure of the origin read refuses the removal with the read's own error"; `RemoveRefusalKind` lists prime, not found, merge in progress, task dirty, sibling dirty).
  - The failed origin read is reachable: `originPairBranch` returns a configured origin's lookup error (`pairbranch.go:165-180`).
  - No refusal kind exists for it, so the engine's kind-to-error mapping has no arm for the refusal this rule produces.
  - Today `refuseWhenNothingRemains` returns the raw lookup error (`remove.go:526-529`).
  - Fix: add a kind such as "origin unread" mapped to the read's own error, with a `TestRefuseRemoval` row.
- **F4 — MEDIUM, consistency.** Card 3, `03-remove-rule.md` ("A destructive refusal of the task branch's delete is no failure…").
  - A non-refusal failure of that delete (a failed `BranchExists`, or `git branch -D` failing) is reachable. Today `deleteWarpBranch` turns it into a kept reason and the removal goes on to hand off the job (`remove.go:556-579`, `:307`).
  - The card guards only the refusal. Under its rule that "when the list ends on a failed action, the verb returns that runner's own error", the non-refusal failure ends the removal with an error and skips the seam call.
  - Fix: the card states that every outcome of that delete is a kept reason and the list goes on, as today.
- **F5 — LOW, consistency.** Card 3, `03-remove-rule.md`.
  - The card names "the refill check keeps `ErrStrayPathKept`" among the runners whose error ends the list. It also says the engine runs the refill check after the rule ends.
  - Today the refill check ends nothing: the warp-branch delete and the hand-off still run, and `strayErr` is returned last (`remove.go:298-305`, `:350-392`). As a list-ending action that branch either can't be reached or would skip the later steps.
  - Fix: state that the stray error is returned after the job is handed, as today.
- **F6 — LOW, design.** Card 2, `02-teardown-child-rule.md` ("a failed lookup sets the records-root error… and ends the job").
  - The records-root failure in the delete runner can only occur if `RecordsRepoRoot` succeeds for the reader's store map and fails later in the same process. The only named test is `TestTeardownResult`, which sets the field directly; nothing drives the runner.
  - Fix: name an input that reaches it, or drop it as a wiring guard the reader's earlier lookup already rules out (`remoteteardown.go:132-137`).
- **F7 — LOW, design.** Card 8, `08-remote-leftover-rule.md` ("the verdict over partial facts names the next fact to read").
  - The ancestry answers in `WeftLeftoverFacts` are booleans with no unread state, and the card creates no type that names a fact.
  - So the "next fact" verdict can't be reached from a facts value that tells "not read" apart from "false", and `TestRemoteLeftover`'s per-step rows can't be built as described (`remoteleftover.go:115-199` shows reads that depend on earlier answers).

**Tool calls**

1. `internal/lock/lock.go` flock usage: to settle whether the same-process shared try in card 3's hook row can see the exclusive hold; the manifest did not cover `internal/lock`.
2. `internal/fabricengine/pairbranch.go` `originPairBranch`: to see what today's origin-read failure returns for card 3's refusal; the manifest named it but had not read it.

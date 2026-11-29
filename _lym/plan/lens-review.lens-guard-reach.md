```yaml
lens: guard-reach
outcome: reported
```

Guard-reach review of the part-4 plan: tracing whether each guard, refusal, branch or row the cards add can be reached from a real entry point.

**Findings**

1. **BLOCKING — Card 11, "Actions and verdicts", last bullet: `MergeStageResolved` with no record would change its error.**
   - The card says that with no record, every lifecycle verb stops with foreign state or no merge in progress, mapped to `*ErrNoMergeInProgress`.
   - Today `MergeStageResolved` with no record and no foreign state does not refuse that way. It reads both sides' conflict lists, finds them empty, and returns the "is not a conflicted path in this merge" error (`internal/fabricengine/mergestage.go`, the doc paragraph "With no record and no foreign state, both sides list no conflicts, so every path fails the partition").
   - The card's own "Phases" bullet for `MergeStageResolved` matches today, so the card contradicts itself. Implemented as the verdict bullet says, the verb returns a new error (D5).
   - Only `MergeStageTracked` and the continue and abort verbs map no record to `mergeStateOrForeignErr` today (`mergestage.go`, `mergelifecycle.go:240`, `:332`).

2. **MEDIUM — Card 5, `NextTakeoverPush` decides retries by outcome class, which changes which rejections retry.**
   - Today `takeoverBranch.land` retries any error for which `errors.Is(pushErr, gitrepo.ErrPushRejected)` holds (`takeoverwrite.go`, `land`).
   - `outcomeClassOf` puts other classes ahead of `OutcomeRejected` (`internal/fabricengine/executor.go`, `outcomeClassOf`):
     - `OutcomeAnchorStop` and `OutcomeAuthRefused`;
     - `OutcomeTakeover`;
     - `OutcomeProtected`, assigned by text match on the error (`pushclassified.go:35` `ProtectedBranchRefusal`).
   - So a rejection whose text names a protected branch classes `OutcomeProtected`, gives up at once, and returns the "push the takeover entry" text instead of retrying to "origin kept moving". That reaches any records origin that refuses with protected-branch text.
   - The rule's input should be the rejection fact itself (`errors.Is` of `ErrPushRejected`), passed as a bool, not the class.

3. **MEDIUM — Card 3, `JudgeTakeover`: its zero-machine and empty-slug rows test a branch no entry point reaches.**
   - `retryWeftPush` calls `takeoverStop` and `primePushTakeovers` only under `!here.IsZero()`, and calls `takeoverStop` only for `runSlug != ""` (`pushclassified.go:969–988`). `TakeoverSlugs` also drops empty trailers.
   - So the `TakeoverNone` answer for a zero set or an empty slug is reached only by the tier0 rows.
   - The card deletes `ZeroMachineNamesLeavesTheTakeoverUnreadAndReplays`, which is the only test of the guard that does decide this: `retryWeftPush`'s `here.IsZero()` check. That guard now has no test.
   - Keep the engine row, or declare the core branch a fail-loud wiring guard and drop those rows.

4. **LOW — Card 10, the `MergeIn` unmappable-conflict branch cannot be reached today, and the card's read wording can add a git process.**
   - Today `mergeIn` reads only the code side's conflicts and passes nil records conflicts (`merge.go:269–274`). `unifyConflictPaths` never sets `unmappable` from code paths alone (`mergepaths.go`, its warp loop), so the `ErrUnmergeableState` path in `mergeIn` cannot occur.
   - Card 10 says `FieldMergeConflicts` holds "the conflicted paths of each side", and its `TestMergeFlows` rows include "the conflict answers of each verb".
   - If the reader reads the records side for `MergeIn`, it starts a git process today's code does not (D2). If it does not, the unmappable answer is reached only by a made-up snapshot.
   - The card should say the reader reads the code side alone for `MergeIn`, and state the branch as a wiring guard.

5. **MEDIUM — Card 9 deletes the only engine tests of the pre-fetch sync check.**
   - `TestMerge_DivergedTargetRefuses` (a fetched divergence refused before the lock, with an empty mutation record) and `TestMerge_FetchedBehindTargetIsSyncedNotRefused` (a fetched behind side passing the pre-fetch check) are the only engine tests that reach the pre-fetch read, `syncedToUpstreamReason` → `sideNotSyncedToUpstream`.
   - The kept tests do not reach it:
     - `TestMerge_UnfetchedDivergedTargetRefuses` reaches only the post-fetch step.
     - `TestMerge_StaleTargetSyncsBeforeMerging` has an unfetched advance, which the pre-fetch read sees as equal (`mergeguards.go`, `syncedToUpstreamReason`'s doc).
   - After the deletion, the pre-fetch read order card 9 prescribes (upstream-in-head first) and the refusal with no mutation are held only by tier0 rows that never run the reader.

6. **MEDIUM — Card 6 deletes the test of a failure exit that has its own error.**
   - `ATagPushOriginRefusesForThePrimesRecordsTipLeavesNoMark` reaches `HandOverTips`' prime-records archive failure (`handover.go:118–122`), which returns its own `ErrArchiveFailed: prime records of …` before the mark.
   - The kept refused-tag row reaches the pair-side archive's failure (`handover.go:96–100`), a different site.
   - The kept prime row shows only the success path. After the deletion, nothing reaches the prime-records failure exit or shows no mark is written after it.

Tool calls beyond context:
- Grepped `ProtectedBranchRefusal` and `ErrPushAuthRefused`, to confirm that the protected class comes from a text match and so can sit on a rejected takeover push (finding 2).

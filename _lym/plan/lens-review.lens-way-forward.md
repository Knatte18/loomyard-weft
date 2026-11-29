```yaml
lens: way-forward
outcome: reported
```

Way-forward lens review of the part-4 plan (cards 1–11): each refusal, stop, reset or recovery a card adds, and whether its next step can succeed.

**Findings**

1. **BLOCKING** — Card 11, "Actions and verdicts": `MergeStageResolved` with no record and no foreign state now stops with `*ErrNoMergeInProgress`, which changes what the verb returns.
   - Card 11 says: "With no record, every lifecycle verb stops with foreign state or no merge in progress." That includes `MergeStageResolved`.
   - Today the verb refuses only foreign state when there is no record. Otherwise it reads both sides' conflicts and fails each path with "%s is not a conflicted path in this merge; pass paths exactly as the conflicts list reported them" (`internal/fabricengine/mergestage.go:41-50,82-89`).
   - Its own doc says the no-record, no-foreign case lets "every path fail the partition" (`mergestage.go:28-30`).
   - Card 11's own phase bullet for `MergeStageResolved` keeps today's read order, so the two bullets contradict each other.
   - This breaks D5. The caller now gets a different error with a different way forward.
   - Fix: limit the no-merge-in-progress stop to `MergeContinue`, `MergeAbort` and `MergeStageTracked`. Keep `MergeStageResolved`'s not-conflicted answer for that state, with a `TestMergeLifecycleFlows` row for it.

2. **BLOCKING** — Card 5, `NextTakeoverPush`: classing each push error through `outcomeClassOf` and retrying only `OutcomeRejected` stops retries that today's code makes.
   - Today `land` retries any error where `errors.Is(pushErr, gitrepo.ErrPushRejected)` holds (`internal/fabricengine/takeoverwrite.go`, `land`).
   - `outcomeClassOf` ranks `isTakeoverStop`, `OutcomeProtected` and `OutcomeAnchorStop` ahead of `OutcomeRejected` (`internal/fabricengine/executor.go:180-191`).
   - `OutcomeProtected` is a rejection whose text matches the protected-branch markers and wraps `ErrPushRejected` (`internal/fabricengine/pushclassified.go:35`).
   - Such a push is retried through every delay today, ending in "origin kept moving through %d attempts". Under card 5 it gives up at once with the "push the takeover entry" text.
   - The plan states "every string stays" and "No loop runs more rounds than today", but behaviour changes in this case.
   - Fix: give `NextTakeoverPush` a `rejected bool` taken from `errors.Is(pushErr, gitrepo.ErrPushRejected)`, or name every class that wraps a rejection. Add a `TestNextTakeoverPush` row for a protected rejection.

3. **MEDIUM** — Card 4, "The cut", the codec refusal in `ReadUpstreamTakeover`: inside a push it surfaces after the fetch, and on the prime it reads as an owed push that can never succeed.
   - `ReadUpstreamTakeover` gains `refuseUnsuppliedSeams(SeamRunRecordPaths, SeamStatusCodec)`.
   - Its push callers, `takeoverStop` and `primeTakeovers`, run inside `retryWeftPush` after `repo.Fetch()` (`internal/fabricengine/pushclassified.go:960-985`).
   - `PushPairAnchored` and `CoalescePushRequest` refuse up front only for `SeamRunRecordPaths` (`pushanchored.go:250`, `coalesce.go:148`).
   - With only the codec unset, the refusal comes mid-push, after a fetch has acted. That breaks D13's "refuses before acting".
   - On the prime branch, `primePushTakeovers` wraps it as `ErrTakeoverPassOwed`, so `IsPushOwed` holds. The push stays owed and is retried with the seam still missing.
   - Fix: add `SeamStatusCodec` to the up-front refusal of the push verbs that can reach the takeover read. Add a `TestInstallRequiredSeams` row: a push with only the codec unset refuses naming `status_codec`, with origin unchanged and no owed push.

4. **MEDIUM** — Card 10, "Facts and phases": nothing says the best-effort fetches stay best-effort, so a fetch failure may become a verb error.
   - Today `resolveMergeSources` and `syncSideBeforeMerge` log a failed `Fetch` with `logger.Warn` and go on (`mergeguards.go:53-55,63-65`; `merge.go:556-558`).
   - Card 10 puts these reads in reader fields (`FieldMergeGuards`, `FieldMergeSync`).
   - In `runRule`, a reader error is either recorded as a transport `ReadFailure` or returned as the verb's error (`executor.go`, `runRule`). The card says neither which the reader does nor how the rule answers a `ReadFailure`.
   - So an unreachable origin may refuse `Merge` or `MergeIn` where today it merges the local tips.
   - Fix: state that the reader logs a fetch failure and returns no error for it. Add a `TestMerge_Snapshot` or `TestMergeFlows` row showing the verb goes on.

5. **LOW** — Card 10, "Action list", failed `MergeStart`: the card does not state what a failed reset returns or what it leaves.
   - Today `selfAbortMergeAttempt` returns the reset error and keeps the record, leaving a state only `MergeAbort` clears (`merge.go:610-626`).
   - Card 10 says only that the engine returns the "merge attempt failed" wrapping of the start runner's error.
   - The general rule — a list ending on a failed action returns that runner's error — covers it only implicitly.
   - No `TestMergeFlows` row reaches a reset that fails: the list must end at the reset, the record must stay, and the way forward is `merge --abort`. Add that row.

**Tool calls**
- `grep` of `internal/gitrepo/push.go` and `internal/fabricengine/pushclassified.go`, for how protected and auth push errors relate to `ErrPushRejected`. My context had `outcomeClassOf`'s ranking but not those definitions.

```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. For each guard, refusal, branch and test row the cards add, I traced whether a real entry point can reach it.

**Per guard, reachable or not**
- Card 4, `ReadUpstreamTakeover` refuses missing run-records paths or codec before any read: reachable. It is hit by a direct call (the `TestInstallRequiredSeams` rows, and `loomcli` `runHandOver` at `internal/loomcli/landingdeps.go:1028`). Through a push, card 4's up-front push refusal fires first, so a push never meets this guard inside the read.
- Card 4, `TakeOverRun` refuses missing paths or run locks before any lock or fetch: reachable through the planned rows. The guarded members (`takeoverBranch.statusFile`'s `TreeStatusRel` and `StatusLock`) are reached only from `TakeOverRun`, so the guarded site does not recur on another path.
- Card 4, `PushPairAnchored` and `coalescePushSides` name the codec up front when machine names are not zero: reachable through the planned rows. `retryWeftPush`'s only callers are `pushanchored.go:330` and `coalesce.go:207`, and `DetachedPush` reaches it through `CoalescePushRequest` (`teardownlock.go:143`), so the guarded site does not recur unguarded. The refusal is wider than the read it protects (finding 4).
- Card 4, a status record that does not parse fails in `HandOver`/`HandOverOwnedElsewhere` with the caller's own wrap: reachable. `ParseStatusTolerant` returns the `json.Unmarshal` error (`internal/shedengine/status.go:262-268`).
- Card 4, shed row "a failed takeover read owes the push": reachable. The path runs from a rejected prime push through `primePushTakeovers` and the codec's `Takeover` decoder, which fails on `{not json`, to `ErrTakeoverPassOwed` (`takeover.go:171-173`).
- Card 2, adapter rows (found, not found, parse error): reachable, since `ParseStatusTolerant` errors on bytes that do not parse.
- Card 3, `JudgeTakeover`'s zero-machine-set and empty-slug arm: not reachable from production (finding 3).
- Card 3, `JudgeTakeover`'s read-entry, read-mark, handed-over and pending arms: reachable through `retryWeftPush`.
- Card 3, `TakeoverSlugs`' "named run appended when absent": reachable (`primePushTakeovers` at `takeover.go:168`).
- Card 5, `NextTakeoverPush` rows: reachable. The empty-delays row needs a caller that passes a non-nil empty `Delays`; no production caller does (`adoptcli` passes nil, which gives the defaults), but a test request can. Not a guard.
- Card 5, `TakeoverLockRefusal` for a pair and for `root`: reachable (`TestTakeOverRun`'s held-lock row covers both slugs).
- Card 6, the `JudgeOwedTip` and `JudgeGivenUpTip` answers: reachable. They mirror `pushOwedCodeTip`'s existing branches, and the given-up delete and move-back answers are reached by the kept `TestHandOverTips` rows.
- Card 6, `ParentAheadByOwnMerge`'s rows: reachable as inputs to the core rule.
- Card 7, `JudgeIntegrateChange` conflict and `IntegrateSkipsCommit`: reachable (existing `replay` branches).
- Card 8, `JudgeMergeInOnly`'s run-out-of-commits arm and `JudgeDiscardTips`' asks: reachable. They mirror `taskpatch.go:162-178` and `taskbranchdiscard.go:104-133`.
- Card 9, `PickMergeSource`'s failed-ancestry pick, `JudgeSync` in both read orders, and the conclude checks: reachable. They mirror `mergeguards.go:439-461`, `580-614`, `682-747` and `mergelifecycle.go:106-133`.
- Card 10, the sync's behind and diverged answers and the failed fast-forward: reachable (`merge.go` `syncSideBeforeMerge`).
- Card 10, a failed start's reset and delete, and the reset that fails: reachable as action outcomes; no engine test plants a failed reset, but the core row covers it.
- Card 10, `MergeIn`'s unmappable conflict arm, which lists the reset and the delete before `ErrUnmergeableState`: not reachable (finding 1).
- Card 10, `TestMerge_Snapshot`'s fourth row (code store's origin URL at a missing path, fetch failure only logged): reachable. `resolveMergeSources` reads the records layout first, then logs a failed code fetch (`mergeguards.go:407-415`).
- Card 11, `MergeAbort`'s records-side conclude-landed check: not reachable from any record today's verbs write (finding 2).
- Card 11, `MergeStageResolved` with no record and no foreign state ending with `NotConflictedText` for the first path: reachable (`mergestage.go` partition).
- Card 11, the no-record answers of `MergeContinue`, `MergeAbort` and `MergeStageTracked` (foreign state or no merge in progress): reachable.
- Card 11, `MergeContinue`'s attempt-incomplete reason: reachable on the code side (a crash between the record save and `MergeStart`). On the records side it is not reachable, because the records outcome is always written as up to date.
- Card 11, `JudgeMidMerge`'s unmappable answer: reachable, since `MidMerge` passes both sides' conflicted paths and a records path can be unmappable.
- Card 11, `RecordsMidMerge` and `MergeBlocked`: reachable.

**Findings**

1. MEDIUM, design. `_lym/plan/10-merge-in-rule.md`, Action list, conflict bullet, and the `TestMergeFlows` "conflict answers of each verb" row.
   Summary: `MergeInRule` keeps an unmappable-conflict arm (reset, delete, `ErrUnmergeableState`) whose state cannot occur, and the card says so itself.
   Evidence: `unifyConflictPaths` sets `unmappable` only in its loop over the records-side paths (`internal/fabricengine/mergepaths.go`, the `for _, p := range weftConflicts` loop). `mergeIn` passes `nil` for those paths (`merge.go`, `unifyConflictPaths(warpConflicts, nil, anchorRel, wiredNames)`). The card's own sentence admits it: "though code-side paths alone never make a list unmappable".
   Fix: plan no new core arm or table row for a state the inputs rule out. Either drop the arm from `MergeInRule`, or state why it is kept and plan no row that asserts it.

2. LOW, design. `_lym/plan/11-merge-lifecycle-rule.md`, Phases (`MergeAbort` reads "code side then records side", and `MergeFacts` gains the records side's conclude facts) and the `TestMergeLifecycleFlows` row "abort on each side's landed conclude".
   Summary: the records-side half of the conclude-landed check, and its row, cover a state today's verbs never write.
   Evidence: both `mergeIn` and `Merge` write `WeftOutcome: mergeOutcomeAlreadyUpToDate` in the record's literal and never change it. `concludeMergeSides` sets only `WarpCommitted` (`mergelifecycle.go:41-61`). With committed empty and outcome up to date, `sideConcludeMayHaveLanded` returns false before any read (`mergeguards.go:735-741`).
   It is reachable only through a record an older lym left on disk, or one planted through `SaveMergeStateForTest`. The card names neither as the input that reaches it.

3. LOW, design. `_lym/plan/03-takeover-stop-rule.md`, `JudgeTakeover`'s first arm ("a zero machine set or an empty slug is `TakeoverNone`") and the `TestJudgeTakeover` zero-machine-set and empty-slug rows.
   Summary: the arm cannot be reached from either production caller, yet the card says those rows "pin `takeoverStop`'s own guard".
   Evidence: `retryWeftPush` calls the takeover reads only inside `if !here.IsZero()`, and calls `takeoverStop` only when `runSlug != ""` (`pushclassified.go:976-987`). `primePushTakeovers` builds its slugs from non-empty trailer values and appends `runSlug` only when it is not empty (`takeover.go:163-170`).
   The card keeps the engine row `ZeroMachineNamesLeavesTheTakeoverUnreadAndReplays` as "the one test of `retryWeftPush`'s zero-names guard", so the core rows pin a branch nothing reaches.

4. LOW, consistency. `_lym/plan/04-takeover-shed-cut.md`, "A push that reads no takeover keeps today's refusal set".
   Summary: the up-front codec refusal fires for every push with non-zero machine names, including pushes that never read a takeover.
   Two such cases:
   - a push that is never rejected;
   - a pair records push through `coalescePushSides` whose slug is empty (`coalesce.go:157-160`, where `runSlug` falls back to `PauseSlug`).
   The read happens only after a rejection, and for a pair only when `runSlug != ""` (`pushclassified.go:961-987`). So the claimed invariant is false for those pushes in a process that leaves the codec unset. D5 does not bind such a process, so behaviour in production is unchanged.
   Fix: state the bound as "a push with zero machine names keeps today's refusal set", or narrow the refusal to pushes that can reach the read.

Tool calls:
- `sed` of `internal/fabricengine/mergepaths.go` and `internal/shedengine/status.go` lines 255–290: my context lacked the condition under which `unifyConflictPaths` sets `unmappable` and what `ParseStatusTolerant` returns for bytes that do not parse.

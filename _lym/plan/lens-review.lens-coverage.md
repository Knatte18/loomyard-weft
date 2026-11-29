```yaml
lens: coverage
outcome: reported
```

Coverage lens: does every decision, criterion and branch of the plan have a test row that would fail if it broke.

**BLOCKING**

1. **Card 5, takeover-write-rule (D3, D5): the retry decision changes behaviour.** `NextTakeoverPush` retries only on `OutcomeRejected`, and the class comes from `outcomeClassOf`.
   - Evidence: today's loop retries on any `errors.Is(pushErr, gitrepo.ErrPushRejected)` (`internal/fabricengine/takeoverwrite.go`, `takeoverBranch.land`).
   - `outcomeClassOf` (`internal/fabricengine/executor.go:179-200`) ranks other classes ahead of `OutcomeRejected`: an anchor stop, an auth refusal, a takeover stop and `OutcomeProtected` (a protected-branch refusal that is also a rejection). A rejected push in one of those classes would give up where today's code retries.
   - No row of `TestNextTakeoverPush` covers a rejection that classes as anything other than `OutcomeRejected`.
   - Fix: pass a "wraps a rejection" fact rather than the ranked class, or add rows pinning today's retry for every class that wraps `ErrPushRejected`.

**MEDIUM**

2. **Card 7, integrate-rule: the re-root path loses its only test.** The card deletes `A target neither side names moves the upstream's content there too` and says the re-anchored row holds it, which is false.
   - Evidence: the re-anchored row passes target `"b"`, the upstream's own anchor (`internal/fabricengine/integrateweft_integration_test.go:105`). Only the deleted row passes `"c"` (`:138`).
   - So only that row reaches `if upstreamAnchor != target { build.reroot(...) }` (`integrateweft.go:85`). `integrateBuild.reroot` is engine git plumbing that no core row sees.
   - Fix: keep the row.

3. **Card 6, handover-rule: the prime-records archive failure becomes unreached.** Deleting `ATagPushOriginRefusesForThePrimesRecordsTipLeavesNoMark` leaves no row on that branch.
   - Evidence: `handover.go:118-122` wraps `ErrArchiveFailed` with "prime records of" and returns before the mark. That branch is separate from the pair branch at `:96-100`, which the kept refused-tag row covers.
   - Fix: keep the row.

4. **Card 11, merge-lifecycle-rule: nothing asserts `MergeBlocked` reads false.** `TestMidMerge_CleanPair_None` is the only test that asserts `MergeBlocked()` is false on a clean pair, and the card deletes it.
   - Evidence: `assertMergeBlocked` at `internal/fabricengine/midmerge_integration_test.go:156-161`. The kept parked and foreign rows assert true only.
   - The card gives `MergeBlocked` no core rule (it "asks the record and then `ForeignProbes.Present`"), so `TestJudgeMidMerge`'s clean row does not cover it.
   - Fix: keep the clean row, or add a `MergeBlocked` row to the tier0 table.

5. **Card 10, merge-in-rule: the no-fast-forward choice has no row.** Nothing pins that `NoFastForward` is honoured only when the merge does not squash.
   - Evidence: `merge.go:473` reads `opts.NoFastForward && !opts.Squash`. The card adds `Action.NoFastForward`, but `TestMergeFlows`' listed rows hold no no-fast-forward or squash-start row, and no fabricengine test mentions `NoFastForward` (grep found none).
   - Fix: add rows for the start action's `NoFastForward` with and without `Squash`.

6. **Card 10, merge-in-rule: a failed reset during the self-abort has no row.** Today a failed `resetMergeSides` keeps the record and returns the reset error (`merge.go:616-626`; `mergeIn`'s unmappable arm at `merge.go:278-283`).
   - In the action list that means the reset fails and `ActionMergeRecordDelete` must not run.
   - `TestMergeFlows` lists only "a failed start's reset", not a reset that fails and keeps the record.

7. **Card 4, takeover-shed-cut (D13): one seam refusal per verb is untested, and the push path refuses too late.**
   - Refusal rows: `TestInstallRequiredSeams` gains `TakeOverRun` with the run locks unset and `ReadUpstreamTakeover` with the codec unset. No row unsets the run-records paths for either verb, and both refuse on it.
   - Push path: `PushPairAnchored`'s up-front check names only `SeamRunRecordPaths` (`pushanchored.go:250`), and no card adds `SeamStatusCodec` to it or to `CoalescePushRequest` (`coalesce.go:148`).
   - So a push whose run meets a takeover read with the codec unset refuses only inside `retryWeftPush`, after its fetch, and on the prime that refusal is wrapped as `ErrTakeoverPassOwed`.
   - D13 says "a verb whose run would use one refuses before acting".
   - Also, the needed-seam list for these verbs lives in the engine and no core row holds it. Part 2's origin judge kept that rule in the core (`fabriccore/originjudge.go:81-86`).

8. **Acceptance criterion "a test per moved verb shows its printed `mutations` array unchanged" (D4, D5): several moved verbs have no exact-`Mutations` assertion.**
   - Not covered: `TakeOverRun`, `HandOverTips`, `DiscardTaskBranch`, `integrateWeft` and `MergeInAt`.
   - Only cards 10 and 11's snapshot tests assert exact `Mutations` entries. Cards 3 and 5–8 plan none, and their kept rows assert tags and tips only.

9. **Acceptance criterion "each flow shape has one tier1 seam test" (D2, D6): the multi-step flows outside merge get none.**
   - The flows are the takeover write, the hand-over, the discard and the integration.
   - They stay engine-driven loops that ask plain-fact rules, with no phase read or `runRule`, and no card says why D2 and D6's phased snapshot does not apply to them.
   - Only the merge and lifecycle flows get `*_Snapshot` tests.

**LOW**

10. **Cards 1 and 2 (D13, criterion "shed status written by shed's own writer").** The adapter and bytes tests write status through a raw `state.UpdateJSON` of a `shedengine.Status`, not through shed's own writer.
    - Evidence: `internal/fabriccli/requiredseams_integration_test.go:116-118` already does this.
    - Shed's writers are `(*Shed).persist` (`internal/shedengine/run.go:847`) and the unexported `shedrun.updateStatusIfPresent`.
    - That is a hand-built status file, close to the stand-in data D12 bars.

11. **Card 3, takeover-stop-rule: one deleted row may guard a rule of its own.** `ARunOriginEndedAndARunHandedOverAreBothSetAsideAndTheOthersLand` is said to be held by the kept handed-over row and part 2's ended-run tests.
    - It is the only row that combines the two set-aside sources in one replay.
    - The card names no part-2 test that holds the union of the two.

12. **Card 4: the moved shed tests have no planned fixtures.** The moved tests rely on fabricengine_test helpers that a `shedengine_test` file cannot reach.
    - The helpers are `divergedPair`, `newPairFixture`, `newFailureFixture`, `plantTakeover` and `holdLock`.
    - The card creates no fixture handles in `shedengine_test`, so the moved rows have nothing planned that builds their state. This is mainly row validity, noted here.

13. **Card 9, merge-rules: the reason-set scan's markers are unstated.** `TestMergeReasons` parses `internal/fabriccore`'s production files at tier0, but the card states no `//lym:guard` or `//lym:watch` marker for it.
    - The deleted engine scan it replaces used `scankit`.
    - `PATTERN-test-speed` ("Repository-scanning tests carry `//lym:guard`") asks for the marker.

Tool calls made:
- One grep of `internal/state/state.go`, `requiredseams_integration_test.go`, `integrateweft_integration_test.go` and the merge tests. It checked that `UpdateJSON` exists and how the seam test writes status, which target each integrate row passes, and whether any fabricengine test covers `NoFastForward` or `MergeBlocked()`. My context held only the subagent summaries, not those lines.

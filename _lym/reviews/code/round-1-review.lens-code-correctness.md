```yaml
lens: code-correctness
outcome: reported
```

Task: run one concrete case through each function, branch and error path the diff adds or changes (lens code-correctness).

**Cases run**

`runplan.KeepBegunBatches`
- Empty partition: nothing is kept and `rest` is the whole plan. Correct.
- Batch 1 done, batch 2 begun, card 3 added: keeps 1 and 2, `rest` = [03]. Correct.
- Kept card gone, renamed or renumbered: `problem` names the batch, `kept` and `rest` are nil. Correct.
- Every card kept: `rest` is nil. Correct.
- Added card edits a ref a done card uses: `buildCardGraph` only makes edges to lower-numbered cards, so there is no false refusal. Correct.
- Kept [1,3], unbegun 2 now targets a ref card 3 uses: refused. Same rule as webster, but Weaver's docs leave it out (finding 2).
- Batch numbers: kept and new batches hold disjoint cards, so numbers cannot collide. Correct.

`rebaselineBatches` (webster)
- Card-set change, dependency change and empty tail: same sentinel, text and way forward as the removed code. Correct.

`keepBegunBatches` (weaver)
- `problem` set: returns before it changes state. Correct.
- Batcher error: wrapped, partition untouched, `stopReason` adds the way forward. Correct.
- Zero `StartBase`: same as `PendingPartition` passes. Correct.

`resumeAttempts`
- No open attempt: returns early. Correct.
- Card added, run found: new partition recorded, and saved by `resumeAttempt`. Correct.
- Error before any save: the next call computes the partition again. Correct.
- Card added, run not found: the attempt is lost, then `adoptPlan` checks done cards. Correct.
- Done card edited, run found and passing: **wrong** (finding 1).

`reenter`
- Verify stop, card added: stop cleared and saved. A crash before the next begin leaves a state `beginBatch` picks up. Correct.
- Verify stop, no card added: the `DoneCards` count equals the plan's, so the verify runs. Correct.
- Verify stop, unbuilt card swapped for another: kept ids are all present, so the count is still right. Correct.
- Verify stop already marked `Reentered`, card added: `reenter` is skipped and `beginBatch` partitions the new card. Correct.
- Needs-parent stop: card hashes refreshed and saved, asking batch and rung returned. Correct.
- Batch stop: `FindBatch` and `checkStoppedBatch` both see the new partition. Correct.
- `checkDoneCardsUnedited` or `RestampBaseline` fails: `stopOn` saves nothing, so disk state is unchanged. Correct.

`adoptPlan` / `checkDoneCardsUnedited`
- Empty fingerprint, equal fingerprint, edited done card, unreadable card file: all correct.

**Findings**

1. **MEDIUM, design**, `internal/weaverengine/resume.go:125` (`resumeAttempts`): the in-flight resume accepts an edit to a done batch's card without a word.
   - Case: batch 1 done, batch 2 in flight at a crash. The plan then gains card 3 and card 01 is edited. The probe finds batch 2's run and it passes.
   - `keepBegunBatches` compares ids only, and nothing on this path calls `checkDoneCardsUnedited`.
   - `PostBatchChecks` then calls `RestampFingerprint` after binding, on every batch that gets that far (`internal/runplan/postbatch.go:410`). That call moves card 01's recorded hash to the edited file's hash and stamps the edited plan as the baseline (`internal/runplan/fingerprint.go:254`; its doc says callers run a foreign-edit check first).
   - `beginBatch` → `adoptPlan` then sees an equal fingerprint and returns nil (`internal/weaverengine/run.go:384`), so the edit is never refused.
   - Before the diff, `MapPartition` stopped this plan because of the added card. An edit with no added card already slipped through.
   - The board entry asks that a change to a done batch's card still be refused.
   - Fix: call `checkDoneCardsUnedited(deps, plan, st)` in `resumeAttempts`, right after `keepBegunBatches`.

2. **LOW, consistency**, `internal/weaverengine/resume.go:460` (`keepBegunBatches` doc), also the `reenter` doc and `internal/weaverengine/doc.go:85`: the texts name only a changed card set, or a done card's text, as refused. The function also refuses a kept card that now depends on a card outside the kept batches (`internal/runplan/partition.go:115`). Fix: name that refusal in the three texts.

**Tool calls**
1. `internal/batcher/dag.go` (`buildCardGraph`, `sharesDependencyRef`) and `planparser.DependencyEdge`: my context had `UnmetDependency` but not the edge rule it relies on.
2. `internal/runplan/postbatch.go` (`PostBatchChecks`) and `stopOn` in `internal/weaverengine/skew.go`: my context lacked when the restamp runs on resume, and whether a refusal saves state.

No throwaway repository was created.

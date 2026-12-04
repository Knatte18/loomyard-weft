```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff's correctness (code-correctness lens).

**Functions and branches, the case I ran, and the verdict:**

- **`leadsBatch`, `action == queueMergeFirst`, `queueOff` or `queueHeld`:** returns `false, nil`, which matches the base. Correct.
- **`leadsBatch`, `queueLead` with no fixer change:** returns true, which matches the base `action == queueLead && …`. Correct.
- **`leadsBatch`, `queueAlone` (outcome `failed`) with no fixer change, for example a bisection culprit before its fixer ran:** returns `false`. It lands alone as before. Correct.
- **`leadsBatch`, `queueAlone` with a fixer change, `preVerified.taskHead == ""` (a resumed process, or no other holder at pre-verify):** `preVerifiedAtTaskHead` returns false and the run does not lead. Correct.
- **`leadsBatch`, a fixer change with the pre-verify at H and the task head now H′ (the owner-check reconcile moved it):** returns false and the run lands alone. Correct and conservative.
- **`leadsBatch`, a fixer change, judged, with a `SetOutcome` error:** the error is wrapped and returned, and `landUnderLock` fails the call. Correct.
- **`leadsBatch`, a `TaskHead` read error in `preVerifiedAtTaskHead`:** the error is returned and the call fails. The base made no such read here. It is consistent with how `holdsFixerChange` errors are handled, so correct.
- **`leadsBatch`, judged, with the outcome cleared but no batch forming:**
  - *Batch of one, `leadBatch` false (budget-only or rebuilds spent):* the run lands alone under the lock. On a gate failure, `keepOutOfBatches` (finalize.go:1379, 1463) restores `failed` before the fixer. Correct.
  - *`mergeNeedsSession` true (finalize.go:666-668), or the leader in `chain.Conflicted` (finalize_batch.go:299-301):* the lock is freed while the entry has no outcome and still holds a fixer change. **Not correct**; see finding 1.
- **`bisectBatch` after the outcome is cleared:** `holdsFixerChange` reads the attempt record's `Baseline`, not the queue outcome, so it still reports true. Correct.
- **`bisectBatch`, a `holdsFixerChange` error:** fails before any gate runs, and `leadBatch`'s defer removes the detach marker. Correct.
- **`chainBisection.next` with `leaderFirst`:**
  - *Chain of 2:* gates 1, then stops. The culprit is 0 or 1, the same as plain halving. Correct.
  - *Chain of 5, leader fails:* gates [1], culprit 0, landable 0. Correct.
  - *Chain of 5, leader passes and the third fails:* gates [1,3,2], culprit 2, landable 2. Correct.
  - *After a rebuild (`continue` in `leadBatch`):* a new bisection gates the leader alone again. That costs one extra gate per rebuild; not a defect.
- **`preVerifiedAtTaskHead`, a pass that is stale or from an earlier loop pass:** `preVerify` resets `fz.preVerified` at the top of every pass (finalize_preverify.go:38). It also sets the field only on a pass that left the head unchanged (line 69), so it is never set on a failing result. Correct.
- **The `landUnderLock` Step 1d rewrite:** the conditions are the same as the base for every non-fixer path. Correct.

**Findings:**

1. **MEDIUM, design.** `internal/landingshed/finalize_batch.go:258` (`leadsBatch`). The run's `failed` outcome is cleared before anyone knows a batch will form. Two paths then free the lock with the entry outcome-less while it still holds a fixer change:
   - `mergeNeedsSession` (finalize.go:666-668);
   - the leader being in `chain.Conflicted` (finalize_batch.go:299-301).

   During that unlocked window, another leader's `takeBatchEntries` takes the entry, because it filters only on `Outcome != ""` (finalize_batch.go:93). `batchMember.stands` does not check for a fixer change. The run is refused only by `judgeMember`/`memberMayLand` inside `landPrefix`, which runs after the chain gate (finalize_batch.go:711, 576). So the other leader gates a chain holding an unjudged fixer change, then leaves the run out and rebuilds and gates again. That wastes one full finalize verify.

   It also breaks the rule in doc.go:98-99 / PATTERN-landing that an entry with no outcome is never one a leader takes while the run works with the lock freed, and the declared text that an unjudged fixer change "neither leads a batch nor lands in one".

   Fix: clear the outcome only once `takeBatch` returns more than one member, right before `leadBatch`. Or restore `failed` at the task head on every way out of the lead that frees the lock or lands nothing.

No throwaway repositories were created.

Tool calls:
- `grep` for `takeBatchEntries` and `memberStands`: the context lacked the filter rule that decides whether an outcome-less entry is taken into another leader's batch.

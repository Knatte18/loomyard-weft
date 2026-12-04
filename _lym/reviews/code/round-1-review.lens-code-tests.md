```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or keeps, find the test that would fail if it broke.

**Per critical behaviour, the test that pins it:**

1. **A lock holder whose fixer change passed its pre-verify at the task head leads a batch and lands a queued waiter under one chain gate.** Pinned by `TestFinalizeQueue_LandsABatch/ALeaderWhoseFixerChangePassedItsPreVerifyLandsAWaiterInOneBatchGate` (`internal/loomcli/finalize_queue_integration_test.go:1221`).
   - It asserts two gate runs, the second detached at the chain commit, plus both files on the parent, a ledger landing for the leader and `landed` for the waiter.
   - At the base, `queueAlone` never led, so the second gate run ran on the branch rather than detached and the waiter stayed unlanded. The test would fail there.
2. **A fixer change no gate pass judged leads no batch and lands in none.** This guard is critical because breaking it lands unjudged code.
   - It is pinned by the existing `ARunWithAFixerChangeLeadsNoBatch` (`internal/loomcli/finalize_queue_integration_test.go:509`), which has no other lock holder, so no pre-verify ran.
   - It asserts that neither run landed, that `one` ends `failed` and that `two` keeps no outcome.
   - The member side is pinned by the `FixerChange` row of the `memberMayLand` table (`internal/landingshed/finalize_batch_test.go:33`).
3. **Leader-first bisection order.** The pure core is pinned by the new `TestChainBisection_FindsFirstFailingCommit` rows (`internal/landingshed/finalize_batch_test.go:164-165`).
   - Their expected values are independent hand-worked literals. For example, the five-commit chain whose leader passes and whose third commit fails gates 1, 3, 2, blames 2 and lands 2, which is correct.
   - No test pins the `bisectBatch` wiring through `holdsFixerChange`. That is not critical: halving still finds the culprit, so a break costs gate runs, not wrong code, lost data or a corrupted record.
4. **Clearing the leader's `failed` outcome when it leads.** This is covered indirectly by test 1, whose waiter lands and whose leader leaves the queue. Outcome handling when a lead then frees the lock is a correctness question for another lens, not a gap in tests of a critical behaviour.

**Narrow tests:** none to merge. The new integration case is a subtest of the existing broad `TestFinalizeQueue_LandsABatch`, and the bisection cases are rows in the existing table.

**Findings:** none.

Tool calls:
- `grep` for fixer-change tests across the integration and `landingshed` tests: to find whether any existing test pins the unjudged-fixer-change guard, which the manifest did not cover.
- Read of `finalize_queue_integration_test.go:505-545`: to confirm what `ARunWithAFixerChangeLeadsNoBatch` asserts.

No throwaway repositories created.

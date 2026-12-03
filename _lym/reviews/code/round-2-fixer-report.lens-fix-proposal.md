```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging F1's proposal as the fixer carried it out.

Fixed as proposed: F1.

**Findings**

1. **MEDIUM**, `_lym/landing/summary.md`, Design decisions (deferral bullet removed on F1's "drop the deferral bullet").
   - Summary: the removed bullet deferred more than F1 built, so the description no longer says that the batch's take and bisect rules still have no pure core and no tier 0 tests.
   - Evidence: the removed text was "The batch's take, judge and bisect rules live in `internal/landingshed`, which has no tier 0 table tests of them. Moving them into a pure core is a refactor of that package…". F1 and the diff split only `judgeMember`. `takeBatch`, `stands` and `bisectBatch` in `finalize_batch.go` still interleave seam reads and decisions. A grep of `internal/landingshed/*_test.go` for `takeBatch|bisectBatch|leadBatch|BuildChain|MemberDeps` finds only `MemberDeps` stubs in `finalize_gate_test.go` and `finalize_gather_test.go`.
   - Effect: a reader now takes the goal's pure-core rule as met for the batch. The proposal should have narrowed the bullet to take and bisect, not dropped it.

2. **LOW**, `_lym/landing/summary.md`, What changes: "a tier 0 table test has a row for each cause" (follows F1's "one row per leave-out cause").
   - Summary: the sentence holds only for `memberMayLand`'s own causes. Several causes that the neighbouring bullet lists as leave-out causes have no tier 0 row.
   - Evidence: the "One batch for every leave-out cause" list includes "paused, moved or orphaned after the batch was taken", "seams that cannot be built" and "a failed judging read". None is a field of `memberFacts`. Pause, move and orphan are decided in `stands` and `atEntryHead`, seam building in `takeBatch`, and a failed read returns an error from `judgeMember`.
   - Effect: the sentence should say which causes have rows, those decided from the member's judged facts.

I found no behaviour break in the split. Each read keeps the old order, error return and early stop. Stopping at the first cause avoids the eager-snapshot problem a literal reading of the proposal would have caused. Sharing one `&Finalize{deps}` across the reads is harmless, since none of them writes to it.

Tool calls (1 of 6):
- A grep of `internal/landingshed` test files for the take and bisect symbols; my context had not shown whether any test there covers those rules.

I created no throwaway repositories.

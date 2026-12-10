```yaml
lens: fix-claims
outcome: reported
```

Lens: fix-claims. I checked every bound, count and code fact the fix added or rewrote against HEAD `ba53a2d4d`.

**[MEDIUM] Constraints "Serial tier1 times at `ba53a2d4d`" and D6's new sentence "At `ba53a2d4d` the longest reads 0.90 s and the sum 3.85 s"**
- Summary: at `ba53a2d4d` the package has thirteen serial top-level tier1 tests, not twelve, so the stated sum leaves one out.
  - The one not timed is `TestFinalizeQueue_AFlakyBatchGateLandsTheBatchWithNoFlakySection`.
  - D4 cuts it, so the 3.85 s sum holds only once D4's cut has landed.
  - As written, both sentences state it as the package's figure at `ba53a2d4d`.
- Evidence: `internal/loomcli/finalize_queue_integration_test.go: TestFinalizeQueue_AFlakyBatchGateLandsTheBatchWithNoFlakySection` calls `tiergate.Require(t, 1)` and has no top-level `t.Parallel()`. It is listed beside the twelve timed tests in the scan below. The review's own issue text counts "twelve serial tier1 tests today, the eleven listed in the fix plus the flaky-gate test D4 cuts". The fixer's Constraints entry calls the selection "the twelve serial top-level tests" without saying that it leaves out the one D4 cuts.

These claims hold:
- `internal/gatecli/run.go:866` calls `gateslot.WriteRunRecord` after the run, so a record exists only once its run ends.
- `lym gate status` lists the held slots with their holding worktree, tier and start.
- The listed `--- PASS` times match the run log.
- The sum is 3.68 s on the lines and 3.85 s with the 0.17 s row.
- The load was 11.86 on `nproc` 12, no slot was held at the call's start or end, and the span holds no other run record.
- `TestWiredCommitStatus_FinishedRunEntry`'s own line reads 0.00 s and leaves out its rows.

I created no throwaway repositories.

Tool calls:
1. `git status` on `internal/` plus a first scan for tier1 tests. My context did not show how tests are tier-tagged; the scan found nothing because tests are not tagged by build tag.
2. A grep for the tier marker in the loomcli tests, to find how tier1 is declared.
3. A grep for `tiergate` in `hubevents_integration_test.go`, which confirmed that `tiergate.Require(t, 1)` is the marker.
4. A scan of every tier1-gated top-level test in `internal/loomcli` with no direct `t.Parallel`, to check the serial set the fix counts.

```yaml
lens: interactions
outcome: reported
```

Task: interactions lens over the decision record's own decisions, read-only.

**Pairs checked**

- D1 × D3 (steps and deletions land together): held. D11 gives L1 the rows that steps 1 to 3 replace.
- D1/D11 × D4 (T1's flow additions against T2's table rows): **broken**, finding 1.
- D2 × D3, D4, D5, D8 (kept lists, "only the bullets above extend"): held.
- D2 × D7 (rule for an otherwise unreached rule, against the Goes list): **broken in one spot**, finding 2.
- D3 step 1 × steps 2 and 3 (spent-fixer halt, cap zero): held. A later pass with a passing gate goes to `judgeFixerChange`, which returns nil on an empty Baseline.
- D3 step 3 × the flow's unset upstream: held. `parentMergeTip` then reads the local tip under the lock, and the locked merge runs again.
- D3 step 4 × steps 1, 2, 3 and 5: held. It uses its own task pair or resets the branch, and undoes the parent's states.
- D3 step 4 × D10's "Stays" paragraph (`syncParent` stops): held.
- D3 step 5 × the existing first-pair setup: held, since the directory is committed before the first pair is added.
- D3 × D12 (L1's git calls): held. Removing the 654-call test pays for the new steps.
- D4 × D9 (`pairRemover`, its fake and its test): held, all in T2.
- D4 × D12 (tier1 assertions moved to tier2): held. The tier2 run covers tier0 to tier2, so its row also sees the deleted tier1 test.
- D4 `TestCancelUnderWay` × `TestRegisteredBattenAlive_ReadsADobbyDrivenRun`: held.
- D5 × D6 (what the fabriccli deletions rest on): held for the unreachable-origin refusals, now kept in the push flow.
- D5 × D7 (`TestInstallRequiredSeams` trimmed, `CodeTipFromTransition` table kept): held in either landing order.
- D5 checkout step × reconcile step (both break the records origin): held. Each restores the URL and neither leaves a branch.
- D6 × D9 (one assignment in `pairbranch.go`): held. The criterion bars only test-file changes.
- D7 × D9 (`SeedDropped`, C1 then C2 on replay tests): held, since C2 waits for C1.
- D8 × D9 (`pushSleep`, retry tables, fixtures): held. Its one user is `pushretry_integration_test.go:113`.
- D8 × D9 × the dead-code criterion: ambiguous wording, finding 3.
- D9 × D11 (parts for each removal): held.
- D10 × D11 (`finalize.go` ratchet entry, L5 beside L2 to L4): held. Only L5 shrinks that file.
- D11 × D12 (parts side by side, each read by its own slug): held.
- D12 give-up rule × D11 waits: held.
- Constraint on pattern-named tests × D3, D4, D7 and D8: held.
- Other acceptance criteria × the decisions they cite: held, apart from the findings below.

**Findings**

1. **MEDIUM, consistency**, `_lym/discussion/decision-record.md:481`
   - **Summary:** D11 gives T1 only the ledger row of `TestTeardown_CallSequence` and leaves "the rest" to T2, but D4 has T1's removal flow delete a cancelled run record and keep a running one, so a row that flow replaces outlives T1's landing. D1, D11's last bullet (501-502) and criterion 3 (569-570) call such a part not done.
   - **Evidence:** `internal/pairteardown/teardown_test.go:954` holds `CancelledRecordIsDeletedAfterTheRemovalAndGivesNoWarning`. The flow addition is at record lines 187-189, and T2's "rest" is at line 482.
   - **Fix direction:** name that row in T1 beside `SuccessfulRemovalDropsThePairsLedgerEntry`, and extend "bar the ledger row" at line 229 to match. The row's "no warning" half goes unreplaced, which D2 allows.

2. **LOW, consistency**, `_lym/discussion/decision-record.md:323-325`
   - **Summary:** D7 drops "the other teardown result texts" with no reason, while D2 keeps one table for every pure core rule no other test reaches. `TeardownNotice` and `TeardownWayForwards` are such functions, and the paragraph after the list explains only `RefuseAddParent`, `CodeTipReadKept` and `TakeoverSlugs`.
   - **Evidence:** both are at 0.0% in the `fabricengine` tier1 profile and in the profile of the kept `fabriccli` and `pairteardown` tests. They are defined at `internal/fabriccore/teardownjob.go:180` and `:189`, and their only test calls are at `internal/fabriccore/teardownjob_test.go:110` and `:113`.
   - **Fix direction:** say they go as wording under D7's wording rule, or assert them in the kept `FailedTeardownSteps` table, whose test already does so.

3. **NIT, consistency**, `_lym/discussion/decision-record.md:583`
   - **Summary:** the criterion "the dead-code guard names no function of these packages" is false if read as the guard's allow list, since that list keeps a gitrepo function that no decision removes. It holds only if it means the guard's failure output.
   - **Evidence:** `cmd/lym/testonlycode_linux_test.go` has the entry `internal/gitrepo.SetRemoteRefsWaitHook`, kept for `internal/fabricengine`'s lock tests, which D6 leaves untouched.
   - **Fix direction:** say "the dead-code guard reports no function of these packages".

None of the three is BLOCKING.

**Tool calls (3, sent together)**

- Test tiers and row names in `internal/pairteardown`: my context had the row names only in summary, without the tiers of the tests T1 replaces.
- `pushSleep` users, the dead-code allow list and the tier1 and tier2 entries of `gate.yaml`: the tier coverage and the exact entries were not in context.
- `internal/fabriccore/teardownjob.go:112-232` and the callers of its text functions: the bodies and test callers were not in context.

No throwaway repository was created.

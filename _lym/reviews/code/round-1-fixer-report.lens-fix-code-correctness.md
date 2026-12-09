```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the code correctness of the F1 and F2 changes (`holdOrchReserve` `exclude` parameter, and the hold in `AccountOrder`).

No findings.

- **F1, switch case.** Say the launched account 1 is excluded and admits, and the orchs' account 2 is past the reserve. Before the fix, account 1 satisfied `otherAdmits`, so account 2 was refused falsely. Now account 1 is skipped (`candidate.account.number != exclude`), `otherAdmits` is false, and `order` comes back unchanged. The record no longer shows the chosen account as refused.
- **F1, excluded account is an orch account.** It can still be marked held, but only while a different non-excluded account admits. The refusal text is then true, and `pickAccount` skips it anyway.
- **F1, `exclude` 0.** Account numbers start at 1 (`parseAccountNumber` and `row.number()` give real numbers), so 0 matches no candidate and the other callers behave as before.
- **F1, callers.** All four callers were updated: `accountswitch.go:93` passes `excluded`, and `accountreserve.go:95`, `accountrow.go:281` and `accountverbs.go:238` pass 0. The `grep` over `internal` showed no other callers, tests included. The build and vet passed, and the gate on `claudeengine` shows failed 0.
- **F2, non-task worktree.** `orchReserveAccounts` returns a nil map, indexing it is safe, and `held` is never true. `holdOrchReserve` then returns `order` unchanged, apart from re-sorting when pacing is on and some account is held, which needs an orch account.
- **F2, read failure.** `readAccountFile` can only fail on I/O. The error is wrapped and returned before any output is built, and `AccountOrder` writes nothing.
- **F2, `AccountDir` empty.** The branch is skipped, so no read of a path built from `""` happens.
- **F2, scoping.** `file, err :=` sits inside the `if` block and shadows nothing in a way that matters.
- **F2, in-place mutation.** `holdOrchReserve` mutates `order`, but `orderCandidates` returns a fresh slice, so the mutation is safe.
- **Tests.** The fix adds none. Under the rubric, a missing regression row for F1 or F2 is not a finding: a mislabelled ledger refusal, or an order that ignores the reserve and has no production caller, loses no data and corrupts no state.

Tool calls: none; my context already held every changed file and the build and gate results.

Throwaway repositories created: none.

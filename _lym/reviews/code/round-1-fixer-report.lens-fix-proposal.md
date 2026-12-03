```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer proposals carried out as proposed (F1, F4, F6, F7).

**no findings**

- **F1 (allowlist entries removed):** I built no breaking case. Neither the stale-entry check nor the scanned-file floor depends on those entries. Both guard tests passed without them and failed when banned tokens were planted in `doc.go`.
- **F4 (sentence dropped):** nothing in the context or the parent's search of `pattern/` and `docs/overview.md` relies on it.
- **F6 (fail-closed line added):** the claim holds. `primaryWeftBranch` turns an unreadable root or store into a refusal (`internal/fabricengine/cleanup.go:229-254`), and `resolvePairWeftBranch` refuses on that error.
- **F7 (executor-loop section folded into others):** I found no pointer to the removed heading. The mutation record section that the guard messages cite is still there. The phase-lock sentences do not conflict with `Remove`, which passes a nil lock function to `runRule` and holds the teardown lock separately (`internal/fabricengine/remove.go`).

Tool calls (1 of 6):
- Read `primaryWeftBranch` in `cleanup.go` and the lock handling in `remove.go`; my context had only the call site of the former and neither body.

I created no throwaway repositories.

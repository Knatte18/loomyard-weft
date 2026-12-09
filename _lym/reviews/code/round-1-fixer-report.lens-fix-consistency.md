```yaml
lens: fix-consistency
outcome: reported
```

No findings.

Task: check the F1 and F2 change set for agreement with sibling docs and call sites.

- All `holdOrchReserve` call sites pass the new `exclude` argument: `accountswitch.go` passes `excluded` and the other callers pass 0. The new `AccountOrder` call also passes 0.
- The `AccountOrder` doc now says it holds the orch reserve in a task worktree. That agrees with the interface doc at `accountkeeper.go:90` and `doc.go:191`, which stay true as written.
- The orch reserve text in `docs/reference/claude-accounts.md`, `docs/overview.md`, `doc.go` and the `accountrow.go`/`accountverbs.go` comments is unaffected by the exclude semantics.
- I did not read the `accountswitch.go` header comment on `excluded`. Its use in the `holdOrchReserve` call is as the review states.

Tool calls (1, no throwaway repositories created):
1. A grep over `internal` and `docs` for the orch reserve and `AccountOrder` wording, because my context lacked the sibling docs.

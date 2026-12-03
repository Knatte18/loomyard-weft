```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set self-check of the round's change set.

Findings left unchecked: none. F2, F8 and F9 have no set premise, so I ran no search for them.

no findings

- **F1 and F4:** the only listers of `ActionLockDirRestore` and `ActionWeftBranchResolve` are add and reconcile. Add sets `Unrecorded` and `Local`, and reconcile leaves both unset. `weftLiveness` and `warpDefaultBranch` already honour the skip options.
- **F5:** the remaining `*Steps` types (code-tip settle, hand-over, bolt pull, replay, commit) belong to flows outside the moved-verb list in `_lym/landing/summary.md`.
- **F3, F6 and F7:** `remove.go` is the consumer of `RemovalFailure` shown in context. I found no stale twin of the `destroy.go` runner claim and no other reason string naming `clearPendingTeardown`'s `os.Remove`.

I created no throwaway repositories.

Tool calls:
1. Grep for `*Steps` types in `fabricengine`, `fabriccore` and `PATTERN-fabric-core`: context showed only the renamed types and their references.
2. Grep for twins of the `destroy.go` runner claim and of the `clearPendingTeardown` reason: context held only some of these files.
3. Grep for constructors of the two action kinds, and for the origin checks in `weftLiveness` and `warpDefaultBranch`: context did not show those two function bodies together with every constructor.

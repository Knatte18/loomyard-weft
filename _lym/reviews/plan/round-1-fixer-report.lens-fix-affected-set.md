```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that each set-shaped finding's fix covers every member (fix-affected-set).

**Unchecked:** F6. I did not search for other places that build live-run records or join runs.

**Checked with no gap found:** F4 (no `tenterkit` reference remains in the numbered cards), F13 (`role-benches.md` is the only bench-add instruction found), F2's `Git` implementers (`realGit` and `fakeGit`; the other test types embed the interface) and F7's asks.

**Findings**

1. **MEDIUM: card 12, "The records push" (F3).** `RecordsOnly` does not cover the takeover path, which can still push code to the branch HEAD names.
   - `PushRun` answers a `*TakeoverError` with `HandOver` (`internal/pairteardown/handover.go:129-133`), which calls `fabricengine.HandOverTips`.
   - `readOwedTip` sets `owed.CodeBranch` from `reader.repo(codeDir).CurrentBranch()` (`internal/fabricengine/handover.go`, about line 216), and `runRefCreate` then pushes the owed tip to a ref on origin's code store.
   - A records-only reset push that meets another machine's takeover entry can therefore fast-forward whatever branch the tent pointed HEAD at. This breaks "no gated run moves another branch".
   - Possible fix: under `RecordsOnly`, `PushRun` returns the takeover error without handing over, or the hand-over takes the branch from the slug.

2. **MEDIUM: card 12, the records sync, and "Confined git" (F2).** The sync still runs unconfined git that reads the code worktree's index.
   - `fabricSync` calls `CommitWithTrailers`, which calls `Fabric.commit`. Before its flow, `commit` runs `f.readForeignProbes()` when there is no merge record (`internal/fabricengine/commit.go:95-99`).
   - That runs `f.code.MergeHeadPresent()` and `f.code.ConflictedFiles()` (`mergestate.go:148-153`).
   - Card 12 opens this fabric with `UseHostRecords` only, so `f.code` is the plain handle. Card 8 replaces it with the confined one only when `host` is set.
   - D7 confines every such child. Possible fix: give the sync's fabric the confined code handle, or have the records-only mode skip the code-side probes.

3. **LOW: card 12, "leave the code side out, as it does in the prime" (F3).** In a task pair, a records-only holder of the push lock leaves a concurrent code push's pending flag untaken.
   - `coalesceFlagged` takes and re-checks flags for the sides in its own `owed` map only (`internal/fabricengine/pendingflags.go:154-176`).
   - A pusher that found the lock busy flags `code` and exits, relying on the holder. The code commits then wait for the pair's next push.
   - The prime has no code pushers, so "as in the prime" does not carry this case. The card should state it as a bound.

**Tool calls (4)**
- Searched for `websterengine.Git` implementers and for `tenterkit` in the plan: my context did not list the implementers outside `websterengine`.
- Read `pendingflags.go`'s `coalesceFlagged` and searched `handover*.go`: neither was in context.
- Searched `contracts`, `darnengine` and `orchengine` for bench-pair instructions: the earlier search matched only `fabric add` in `.md` files.
- Read `handover.go`'s `HandOverTips` path: needed to confirm finding 1.

No throwaway repository created.

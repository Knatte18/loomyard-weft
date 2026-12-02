```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete input, including failure paths.

**Per function or branch: the case I ran, correct or not**

- `snapshotReader.readFields`, field asked twice in one phase, not a cursor: the second ask is skipped and publish still runs. Correct.
- `readFields`, field whose read fails with a `*fieldReadError`: the field is not marked done, so a later ask reads it again, and the other fields keep reading. Correct.
- `readFields`, a plain error part-way through the list (the reconcile worktree list): reads stop and the error is returned. Publish still runs, which the old reconcile read did not do; the copy has no effect because `runRule` then returns the error. Correct.
- `readFields`, a field nobody registered: returns a wiring error. Correct.
- `readFields`, empty field list (a reread with no fields): nothing is read, publish runs, returns nil because `errors.Join()` of nothing is nil. Correct.
- `readFields`, two failing fields where one returns a join (the multi-store `eachStore` reads): the result is a nested join. `runRule`'s `recordTransportFailures` unwraps one level only, so it records only the first store's failure of the nested join and classes the read by that one. The old reader joined every failure flat. This is unreachable today, since every reader is built with nil stores. Finding F2.
- `snapshotReader.begin`, a reader reused across rule runs (the teardown run's `reads`): `done` is cleared at each `runRule`. Correct.
- `snapshotRead` adapter (`begin`, `read`, `reread`): the old behaviour, read on every ask. Correct.
- `filesRefStorage`, called twice for the same directory: the second call is answered from the cache. `ErrRefStorage` caches false; any other dotgit error is returned and not cached. Correct.
- `branchTip`, files storage with the branch missing: `RefSHA` returns `ErrRefNotFound`, so the tip is "" with nil error, matching the old `localBranchTip`. Correct.
- `branchTip`, reftable storage: falls back to `RefObject` through git. Correct.
- `branchExists`: "" maps to false and the error passes through. Correct. It has no caller; that belongs to the affected-set lens.
- `localRefs`, reftable storage: falls back to `ForEachRef`; the probe error is wrapped as before. Correct.
- The `field` and `cursorField` closures in add, checkout and clone: they capture loop variables over a map, which is safe because `go.mod` declares go 1.26. Correct.
- `addSteps.reader`: each field is gated by `facts.Read`, `FieldAddOriginRecord` is asked once under the lock, and publish runs on every read. Correct.
- `checkoutSteps.reader`, `cloneSteps.reader`: each field is asked once because of `facts.Read` gating (`CheckoutRule`; cloneflow.go:452). Correct.
- `cleanupRun.sweep`, first ask of `FieldCleanup` under the lock with no outcomes: `readUnderLock(reader)` runs. On the reread after actions there are outcomes, so nothing is read and publish copies the facts. Correct.
- `remoteWarpRun.readCandidate`, after dropping the `len(fields) &gt; 0` guard: the function now runs only when the field is asked, so a reread that names no field still runs no check. On the reread after the delete there is more than one outcome, so no case matches. Correct.
- `reconcileRun.reader`: worktrees and the binding are asked once each, and the pair fields are cursors asked once per pair. Correct.
- `reconcileReader.reader` and `judgeAgainstOrigin`, origin transport failure: the wait plus `Reread` forces the read again, publish still updates `codeDir` and `recordsDir` on error as the old wrapper did, and the lock takes `HoldRemoteRefs` through `reader.repo`. Correct.
- `reconcileEnded`: the teardown reports are reread after the seam call. Correct.
- `SettleGonePairTeardown` `FieldSettle`, `inspectPair` fails: returns the error. With a pair left, there is no origin call. Correct.
- `pruneRun.sweep`: read, then a reread after actions. Correct.
- `removeRun.reader` `FieldLocalRefs`: under the lock it reads first, and after the commit the forced reread runs `readCommitted` unless the commit failed. `r.snapshot` points at the same `runRule` snapshot on every call. Correct.
- `teardownRun.reader`: `FieldTeardownOrigin` and `FieldArchiveTags` are cursors, the other fields are asked once, and a failure sets `r.readErr` and returns a `*fieldReadError`. Correct.
- `takeOverSteps.reader`, fetch fails: returns a plain error that ends the rule, as before. Correct.
- `takeoverLanding.reader`, a retry after a rejected push: `Fetch` and then go-git reads run on the cached handle. A new pack is covered by `readGoGit`'s reindex when it reads `ErrObjectNotFound`. Correct.
- `discardSteps.reader`, `PairTaskBranch` fails: returns before reading the tip, as before. The second ancestry ask in the origin phase is a cursor. Correct.
- `ReadDetachState`: gets the same handle `gitrepo.New` would give. Correct.
- `takeOverSteps.lock`: `signalLockWait` fires before each teardown-lock wait and does nothing when no hook is installed. Correct.
- `LocalConfig`, matching `.git/config` keys: on `remote.origin.url`, `branch.task.v1.remote`, `Branch.x.REMOTE` and `branch.x.merge=""` it returns the right value and set flag, since section and key match case-insensitively and the subsection exactly. Correct.
- `LocalConfig`, malformed keys: `branch.remote` and `branch..remote` return an error. `branch.x.` (empty last part) returns not-set instead of an error. Finding F4.
- `LocalConfig`, a config with two `[branch "x"]` blocks: `Subsection` returns the last block only, so a key set only in the first block reads as unset. Git merges both blocks. Finding F3.
- `LocalConfig`, a repository with `extensions.refStorage=reftable`: the go-git open fails with `ErrUnknownExtension` (`verifyExtensions`, repository_extensions.go:79-117). The old `git config` read answered. Finding F1.

**Findings**

- **F1 (LOW, design).** `internal/gitrepo/remote.go:25`: `LocalConfig` fails on a repository whose ref storage is not `files`, where the old `Config` it replaces answered. `RecordsBranchHasUpstream` (`recordsreads.go:231`, reached from `battencli/readopt.go:114`) now returns an error for such a records repository. `appendBranchPushed` (`recordsgit.go:219`) silently drops the remote. Evidence: go-git v5.19.1 `repository_extensions.go:79-117` refuses the unknown extension and `filesystem` has no `SupportsExtension`. The reader's ref reads keep a git fallback for this storage and this read does not. Mitigation: other go-git reads such as `RemoteURL` already fail on these repositories.
- **F2 (LOW, design).** `internal/fabricengine/snapshotread.go:146-166` (`readFields`, `joinReadFailures`): a field read that returns joined `*fieldReadError`s (`eachStore`) is appended as one element. When another field also fails, the result is a nested join. `runRule`'s `recordTransportFailures` (executor.go, its `parts` unwrap) unwraps one level, so it records only the first store failure of the nested join and classes the read by it. The old reader flattened every failure into one join. It is latent, since every `newSnapshotReader` call passes nil stores. Fix: flatten joined errors when appending.
- **F3 (LOW, design).** `internal/gitrepo/remote.go:45`: `cfg.Raw.Section(section).Subsection(subsection)` returns only the last `[branch "x"]` block (go-git section.go:69-77), so options in an earlier block of the same name read as unset. Git merges repeated blocks. Fix: walk every subsection of that name, last match wins.
- **F4 (NIT, design).** `internal/gitrepo/remote.go:28`: a key with an empty last part (`branch.x.`) passes the shape check and reads as unset, where the doc says any other key is an error. Fix: also refuse `dot == len(rest)-1`.

**Tool calls**

1. `go.mod` go version, `cleanupremotewarp.go` warp read cases, cloneflow.go asks, originjudge.go retry: the context lacked the Go version that loop-variable capture depends on, and the clone and judge re-ask conditions.

I created no throwaway repository.

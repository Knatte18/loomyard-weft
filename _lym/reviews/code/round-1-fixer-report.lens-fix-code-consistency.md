```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fix's change set.

**Sets left unchecked**
- F2: I didn't check every confined-git error site for `asRefusal` (e.g. `hostgitrequest.go:496`, or the `f.code` calls in `hostmerge.go`). The openers that start the runner at open do map the error.
- F4: I didn't trace every caller of the correspondence-index lock.
- F9, F10, F11 are single-site, so there was no set to rerun. F5–F8 changes are inside the runner.

**Findings**

1. **MEDIUM**: the new `Suspend` handling in `lockHostRecords` (`hostmerge.go`) and in `reset.go` misses one lock wait made while the runner is running: the records pull's fetch.
   - `OpenHostRecordsGit` calls `openHostGitAt(..., true)`, which starts the runner.
   - `runHostRecordsPull` then calls `host.store.Fetch()` (`hostrecords.go:91`). That goes through `withRemoteRefs`, and `HoldRemoteRefs` takes the lock with a blocking `lock.AcquireWriteLock` (`internal/gitrepo/remoterefslock.go:64`). The runner is not suspended first.
   - If a tented process holds the records store's remote-refs lock, it is frozen by this start and the pull hangs. This is the F4 class of hang.
   - Unverified: whether a tented process takes that lock on the records store.
   - `fetchHostParent` (`hostmerge.go:281`) waits the same way on the code store. A tented session can't write that store, so I don't count it.

2. **LOW**: several comments still promise exactly one tenter start per `HostGit`. `Suspend` and the refreeze restart make that false, and only the `HostGit` type doc was updated.
   - `internal/fabricengine/doc.go:91`: "every confined git run of one `HostGit` goes through one tenter start".
   - `internal/fabricengine/hostgit.go:138`: "makes the one tenter start of its confined git runs".
   - `internal/fabricengine/hostgit.go:257`: "Runner returns the runner whose one tenter start runs every git child".
   - `internal/fabricengine/hostgitrequest.go:141`: "Every confined git run of the operation goes through one tenter start".
   - `NewThroughRunner`'s doc in `gitrepo.go` ("The runner's one wrapper start runs them all") and `internal/gitrepo/doc.go:103` say the same.

No remaining references to `RunWrapped` or `NewConfined` turned up in `internal`, `cmd`, `docs`, `tools`, `contracts` or the `*.md` files.

No throwaway repositories created.

**Tool calls (6)**
- `git grep` for removed names and one-start wording with a `:!_lym` pathspec: it failed on the pathspec and returned nothing.
- `git grep` for blocking lock acquisitions in the host, merge and reset files: the context had only the records-lock sites.
- `git grep` for confined-handle calls and `OpenHostGit*` callers: the context didn't list the error sites or openers.
- `git grep` for the remote-refs lock functions and `remoteOnlyCommitsOf`: none of them were in context.
- `git grep` for removed names and one-start wording across code and docs: the rerun of the failed first search.
- `git grep` for the bodies of `Fetch`, `HoldRemoteRefs`, `FetchWithArgs` and `fetchHostParent`: needed to confirm the wait blocks.

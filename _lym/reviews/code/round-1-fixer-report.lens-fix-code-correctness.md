```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: I found no defects in the F1, F2 or F3 changes.

**F1, `bolt.go` `readUpstream`**
- The code is back to the base behaviour: `UpstreamSHA()` goes through the reader's handle.
- `ErrNoUpstream` leaves the facts alone, any other error goes to `UpstreamErr`, and success sets `HasUpstream` and `Upstream`.
- A pruned tracking ref returns an error that wraps `ErrRefNotFound`. That is not `ErrNoUpstream`, so it reaches `UpstreamErr`, and `BoltPullVerdict` returns it as the pull's error again.
- `errors` and `gitrepo` were already imported, and nothing else in the file uses the old `reader.upstream` call.

**F2, `replay.go` `parentHoldsTaskWorkAt` and `warpforward.go` `HeadContains`**
- `Open(pairLocation)` is `newPaired(l.WorktreePath(), …)`, and `pairLocation.WorktreePath()` is the same path. So `reader.headCommit` reads the same HEAD that `pair.code.CurrentSHA()` read.
- I took it that `pair.code` is a `gitrepo.New` on that warp path. I did not read `newPaired`, so I did not confirm it.
- The origin case: a missing ref gives `tip == ""`, so the function returns `false, nil`, as it did on `ErrRefNotFound`. A read error is returned. The `tip, err :=` inside the `if` block shadows the outer `err` but uses it correctly.
- The local-prefix path is unchanged. Imports are still used (`errors.New` and `gitrepo.Repo` in `replay.go`; `gitrepo` and `errors` in `warpforward.go`).
- `HeadContains` keeps its signature. An unborn branch still returns `ErrNoCommits` on the files-storage path, so the `repo.HeadContains(sha)` branch still runs. The kept-answer cache is untouched.

**F3, `broadlocks_test.go`**
- The fixer's red-check showed the test fails with the phase-change status drop removed: the merge ran into git's own "commit your changes or stash them" error instead of the `MergeGuardError`. The break was restored, and `git diff` showed `snapshotread.go` unchanged.
- The second round restores `clash.txt` to `"current content\n"`, the last committed content of the file. So the second merge starts from a clean tree, and it passed in the tier 1 run.
- The second `HoldRecordsWriteLock` and `parkOnHeldLock` are called again after the first release. This is safe: the first `finish()` has returned and the release is wrapped in `sync.OnceValue`.
- The new test code adds no `hubforge` or `gitkit` builder calls, and the tier 0 builder-call cap test passed.

Calls made:
1. `grep -n "func Open(" … fabric.go; grep WorktreePath lymcwd` — I needed to know whether `Open(pairLocation)` and `pairLocation.WorktreePath()` name the same path. `Open` was not in `fabric.go`, so that part returned nothing.
2. `grep -rn "^func Open(" internal/fabricengine/*.go` — to find `Open`, which turned out to be in `open.go`.

I created no throwaway repositories.

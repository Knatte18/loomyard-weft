```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, round 1, checking the code the diff changes.

**Result: no finding of class `design`.** I ran no tests. `go vet ./internal/gitrepo ./internal/fabricengine` passes. The other results come from tracing the code by hand.

## List: function or branch, case run, result

**Production**

| Function or branch | Case run | Result |
|---|---|---|
| `pushPlainWithRetry` (`push.go`) | success on the first attempt with `nil` as sleep | correct: `sleep` is never called, and the landed push is recorded |
| same | bare `(failed)` refusal on every attempt | correct: `PushWithRetryReasons` replaces a nil sleep with the jittered one. After 4 attempts it wraps `ErrPushRetriesExhausted`. The removed field was nil in every production handle, so behaviour is unchanged |
| same | detached HEAD with an empty branch; unresolvable destination; unresolvable source | correct: each error returns before any push |
| `mapPlainPushError`, now the only route for the checked-out-branch push | nil; exhausted retry; auth line together with a "rejected" line; non-fast-forward; non-git error | correct: nil stays nil and exhausted is tested first. Auth beats rejection, and the rest is wrapped |
| Removal of `Push`, `PushCoalesced`, `pushWithRebaseRetry` and the `lock` import | leftover use | correct: vet is clean, and no path is left that starts a rebase |
| `PushLockPath` | `GitDir` fails | correct: returns `("", err)`. "Every push method leaves the lock to its caller" is true of all push methods in the file |
| `syncPacks` (`gogit.go`) | first build; unchanged packs; changed packs; fingerprint failure; failed index build | correct: returns false, false, true, error, error. A failed build leaves `indexed` false. The counters fed no decision |
| `readGoGit` retry | not-found with changed packs, and with unchanged packs | correct: `rebuilt` still drives the retry, and the original error passes through otherwise |
| `Repo` without `pushSleep` | handles from `New` and `NewBare` | correct |
| `bolt.go` comment | traced against `retryBoltPush` | correct: it releases the write lock before `PushRebaseFree` and holds the push lock across it |
| `index.go` comment | `WeftSHAForWarpSHA` with a stale entry | correct: comment only, no branch changed |
| `gitrepoboundary_test.go` pin | removed `pushWithRebaseRetry` | correct: the method no longer exists |

**Test code**

| Function or branch | Case run | Result |
|---|---|---|
| `TestInvalidRevisionsAreRefusedBeforeGitRuns` | "abc" and "--help" in a directory that is no repository | correct: a method that skipped validation would return another error. The two rows that ignore `bad` repeat the same call, which is harmless |
| `pushFromOtherClone` | one call per container | correct: a second call in one container would fail at the clone, and `TestPush` makes one |
| `commitLongHistory` | limit + 1 commits, all with one date | correct: the dates never predate the parent's |
| `verifiedSHA`, `branchSHA`, `bareBranchSHA`, `upstreamRef` | absent ref; spawn failure | correct: "" and Fatal |
| `requireList`, `requireRead` | nil result against no wanted elements; non-nil error | correct. `requireList` treats nil and empty as equal, so it cannot hold a non-nil contract |
| `TestPush`, three steps | diverged with a dirty file; first push; auth refusal | correct: the rejection leaves file and HEAD alone, and the hook count proves one attempt |
| `carryTreesToAStore` | empty store; `held` nil; `held` equal to the tree | correct: nothing present, full pack, nil pack |
| `TestWorktreeTarAndExcludePatterns` | assume-unchanged, skip-worktree, replaced directory, gitlink, file mode on and off | correct: expected lists match `WorktreeChanges`, and `replaced/old.txt` is left out as behind a symlink |
| `TestGitReads` additions | `WorktreeChangedFiles`, `TrackedRootEntries`, `LocalConfig` rows | correct: the rename gives both paths, ignored files stay out, and a set empty value differs from an unset one |

**Not traced:** the bodies in `parity_test.go`. My fetch of that file was cut to its preview and my calls ran out. I give no judgment on its new steps beyond vet passing.

**Outside this lens:** `rebaseRetryTriggers` (`push.go`) keeps a name for a rebase retry that no longer exists; it now only classifies rejections.

## Tool calls

1. Production diff plus whole `push.go` and `gogit.go`: the summary held facts about them, not their text. The output was cut.
2. `fixtures_test.go`, `invalidargs_test.go`, `push_test.go`, `treestream_integration_test.go`: same reason. The output was cut.
3. `parity_test.go` and the diff stat: same reason. The output was cut and I did not reopen it.
4. `go vet` on the two packages: no compile check had been run.
5. Saved output of call 1: to read what was cut.
6. Saved output of call 2: to read what was cut.

I created no throwaway repository.

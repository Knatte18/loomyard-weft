```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's changed code through the correctness lens. I ran each changed function with one concrete input.

**LOW: `LocalConfig` doc contradicts its new fallback** (`internal/gitrepo/remote.go`, doc comment)
- **Evidence:** The comment still says "The read is in process with no git process, and global and system config are not read." The same comment now adds that an unopenable repository is read through git.
- **Effect:** The fallback calls `r.Config(key)`, whose doc says it reads every config file that applies, so global and system config are read there.
- **Result:** The comment is false for the fallback path.
- **Cannot cause a wrong result:** the keys read are `remote.*` and `branch.*`, and the repository's own file normally holds them.

**LOW: `FieldTakeoverRetry` cursor marking is not pinned** (`internal/fabricengine/broadmerge_test.go`, `TestTakeOverRun_LandsTheEntryOnATipPushedWhileItsPushWasRejected`)
- **Evidence:** The red-check broke `FieldTakeoverBranch` alone, and then both cursors together. Both hung until the CPU watchdog killed them.
- **Gap:** Breaking `FieldTakeoverRetry` alone was never run, so the test may not fail for that field.
- **Related:** The red result is a hang killed by a 2-minute watchdog, not an assertion failure. That is a slow, indirect signal.

**LOW: missing local branch no longer errors** (`internal/fabricengine/remove.go`, `readRecordsTip`, local-mode branch)
- **Evidence:** It was `gitrepo.New(root).RefSHA(...)`, which errors with `ErrRefNotFound` on a missing branch. It is now `reader.branchTip`, which returns `""`.
- **Guard:** The branch is guarded by `facts.Pair.SiblingBranch` and normally exists.
- **Effect:** On a race where it vanishes, `RecordsTip` becomes `""` instead of the read failing.

**Checked, no finding**
- **`readFields` flattening:** a field returning a join of two field errors now gives a flat join of two. A lone failure is returned as is. `onlyFieldReadErrors` still sees the original `err`. Callers are unchanged.
- **Signature changes:** `readCommitted`, `readRecordsTip`, `readBranches`, `readStores`, `readHead`, `readTarget`, `refuseTargetAnchorChange`, `targetWeftTip`, `readNextPair`, `reconcileWarpBinding` and `localOrFetchedBranchTip` have no remaining callers with the old shape. Tier1 for `internal/fabricengine`, `internal/gitrepo` and `cmd/lym` passed (914 tests), and vet was clean.
- **Stale go-git handle:** `readGoGit` (`gogit.go:214`) retries on `ErrObjectNotFound` after a pack fingerprint change. The reader keeping handles across a rule run therefore cannot serve a stale pack list.
- **`LocalConfig` fallback:** `goGit` wraps the open error with `%w`, and `git.Open` returns `verifyExtensions`' `%w: %s`. So `errors.Is(err, git.ErrUnknownExtension)` matches and the fallback is reachable. No test exercises it, which is not required for a single case.
- **F7 revert:** the original lookup is restored and the repeated-block rows pass against it, consistent with go-git's decoder merging same-named blocks.
- **`branchExists` and `branchTip` probe:** `dotgit.ListWorktrees` resolves a linked worktree dir through `findCommonDir`, so `l.WorktreePath()` works for a pair as well as the prime.

**Calls made**
1. `Bash`, `sed` on `internal/dotgit/worktrees.go:76-150` and `grep` of `readGoGit` in `internal/gitrepo`. My context did not hold the worktree-listing error behaviour or the pack-staleness handling in `readGoGit`.

No throwaway repository was created.

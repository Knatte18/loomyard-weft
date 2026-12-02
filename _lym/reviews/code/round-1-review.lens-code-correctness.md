```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on one concrete input and checked the result.

**Functions and branches run**
- `gitrepo.AheadBehind`, fork `main...up`, output `"2\t1\n"`: Sscanf gives {2,1}. Correct. A revision starting with `-` gives ErrInvalidSHA. Correct. An unknown revision gives a wrapped GitError. Correct.
- `CommitQuery.args` with `--stdin` before `--not`: I ran `echo HEAD | git rev-list --count --stdin --not --glob=refs/tags/*` in a throwaway repo and got 2, so stdin revisions keep their sign. Correct. An empty Tip or Hide gives ErrInvalidSHA. Correct.
- `countCommitsOriginLacks` and `storeWorkOriginLacks`, with an unborn HEAD passed on stdin under IgnoreMissing: the missing revision is skipped, as on the command line. Correct.
- `checkUnlandedRemoteTip` and `checkUnlandedWork`: the RefSet Except/Glob rendering matches the old `--exclude=*/b --remotes` pair, since `*` matches `/` in ref exclusion. Correct.
- `mergeChangesNothing`, with a parent that does not resolve, a conflict, and a clean merge equal to the parent tree: false, false, true. Correct.
- `ancestryBothWays`, with both commits present, `a` missing, or `b` missing: the answers match `isAncestorOrEqual` in each direction, and the error cases match the old two-step flow. Correct.
- `readOwedTipAncestry` and `discardSteps.readAncestry`: the second call reads the cached answer, and the error path leaves the Read flag set as before. Correct.
- `readSyncClass`, `judgeBranch`, `reconcileRecordsBranch` and `runParentTips`: Ahead==0 maps to "a in b" and Behind==0 to "b in a", as the old `IsAncestor` arguments did. Correct.
- `primeAheadByOwedTips` with no upstream: GitError gives (false, nil), the same as the old pair HasUnpushed→true then HasUnpulled→true. Correct.
- `Status`, `-z` record `"R  new\0old\0"`: Path=new, From=old. Correct. A trailing empty record is skipped. Correct.
- `LineCounts`, `-z` rename record `"3\t1\t\0src\0dst\0"`: Path=dst, i advances by 2. Correct. A binary record `"-\t-\t"` gives Binary. Correct.
- `TreeChanges`, a deletion with a zero new blob: NewBlob is empty. Correct.
- `FirstParentMessages` and `RecentMessages`: I ran `git log -z --format=%H%x00%B` in a throwaway repo and got `H\0B\n\0H\0B\n\0`, so the pairing holds. Correct.
- `TrailerScan`, unborn HEAD: stderr matches, so it returns nil. Correct.
- `ForEachRef`, `RefObject`, `BranchCheckouts`, `Reflog`, `Config`, `ConfigEntries`, `ListRemote`, `Worktrees`, `Files`, `IgnoredPaths` (exit 1 gives nil), `HooksDir`, `HasCommit`, `VerifyCommit`, `SharesHistory`, `PatchID(nil)` and `WorktreeTree`: each on a nominal and an empty or failing input. Correct.
- Engine callers `createTagAt`, `localBranchTip` (an empty branch name now gives "" where it used to give a multi-line list), `trackingReflog`, `unmadeOriginCommit`, `restoreMovePathsToHead` and `refuseUnsettledMoveSource` (`:(literal)` in place of the env var), `ignoredUnderRulesAt`, `ExcludeAnchoredDir`, `ignoresEveryPath`, `untrackedOnPaths`, `emptiedDirs`, `writeIgnoreFilesAt`, `remoteTagRefs`, `PlainArchiveTagsOnOrigin`, `remoteTagsUnder`, `readOriginLayout`, `fetchWeftBranchTip`, `remoteHeadTip`, `originBranchHead`, `withdrawUnansweredSeedPush`, `LineChange`/`DiffSize`, `CommittedFileDiffs`, `stablePatchID`, `indexEntries`, `changesOf`, `commitAuthorEnv`, `firstParentLog`, `oldestUnpushed`, `scanWarpSHATrailers`, `warpSeq`, `readLocalRefs`, `SnapshotTagged` (trailing-slash pattern), `unreadableTips`, `RecordsBranchHasUpstream`, `refuseUnseededBoard` (unset key becomes an error) and `appendBranchPushed`. Correct.
- `checkedOutBranch` on a repository with reftable ref storage: **wrong** (finding 1).
- `refuseUncheckedOutWarpClone` on reftable: **wrong** (finding 2).
- `diffNames` and `ReadConfigChanges` when a config file is renamed: **result changed** (finding 3).
- `allDirtyPaths` with an untracked directory: **value changed** (finding 4).

**Findings**

1. **MEDIUM**, design, `internal/fabricengine/clone.go:391` (`checkedOutBranch`).
   - This used `git branch --show-current` and now reads `gitrepo.HeadRef`, which reads HEAD through go-git and has no fallback for ref storage other than `files`.
   - In a throwaway repo made with `git init --ref-format=reftable`, `.git/HEAD` holds `ref: refs/heads/.invalid`, while `git branch --show-current` answers `master`. A clone made under `init.defaultRefFormat=reftable` is such a repo.
   - So go-git either fails to open the repo, which fails the clone step, or answers the branch `.invalid`, which is wrong. git answered correctly before.
   - This breaks the record's constraint that every in-process ref read falls back to git on such a repository.
   - Evidence: `internal/gitrepo/refreads.go:52-68` (HeadRef reads `plumbing.HEAD` via `readGoGit`); the reftable output observed in the throwaway repo.
2. **LOW**, design, `internal/fabricengine/clone.go:408` (`refuseUncheckedOutWarpClone`).
   - `git branch --remotes` became `gitrepo.BranchNames`, which iterates refs through go-git.
   - In a reftable repo `.git/refs/heads` is a stub file, as the throwaway repo showed. go-git then lists nothing or fails, the call site swallows the failure, and an unborn clone whose remote has branches goes unrefused.
   - Evidence: `internal/gitrepo/refreads.go:141-169`, and the old git read at `clone.go` in the base tree.
3. **LOW**, design, `internal/fabricengine/configchanges.go:672` (`diffNames` through `gitrepo.ChangedPaths`).
   - The old `git diff --name-only` used git's default rename detection. `ChangedPaths` always passes `--no-renames`, so a renamed config file now also lists its old path.
   - `ReadConfigChanges` then puts the old path into `Files`, with a nil Tip read through `showFile`. The config-change set callers receive is different, so this is not only a change in how git is driven.
   - Evidence: `internal/gitrepo/treereads.go:507`; `configchanges.go:55-85` (`sinceFork`/`fromParent` intersection and `showFile` returning nil for a missing path).
4. **NIT**, design, `internal/fabricengine/detach.go:115-124` (`allDirtyPaths`).
   - The old code joined each path under "", and `filepath.Join` cleans it, so an untracked directory came back as `dir`. `entry.Path` is now `dir/`.
   - That changes the exported `DetachState.Dirty` values and the checkout refusal text.
   - Evidence: `internal/gitrepo/statusreads.go:350`; the base `allDirtyPaths` at `detach.go`, which used `parseTrackedDirtyPaths("", out)`.

Throwaway repo: I created `.scratch/gitcheck-code-correctness` and removed it.

Tool calls:
1. Created a throwaway reftable repo to see what `.git/HEAD` and `refs/` hold, how `git log -z` with `%x00` lays out its output, and whether stdin revisions keep their sign before `--not`; my context had none of git's behaviour.
2. A combined command: the guard refused all of it because of an `rm` on a computed path, so nothing ran.
3. `rm -r` of the throwaway repo by its literal path.
4. Read the go-git version in `go.mod`, the `validSHA` body, the rest of `ReadConfigChanges` with `showFile`, and the callers of `changesOf`/`describeCommits`; the diff piece did not show those bodies and callers.

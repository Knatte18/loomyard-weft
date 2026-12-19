```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes against concrete inputs.

**Function and branch list**

- `gitrepo.ChangedPaths` falls back to git whenever `changedPathsInProcess` returns any error, including `errAskGit`, an index build failure or a missing object. Ran: an abbreviated `from`, which `commitOf` turns into `errAskGit` and git then answers. Correct.
- `changedPathsInProcess`, filter branch. Ran: `Filter: "D"` returns `errAskGit`. Correct.
- `changedPathsInProcess`, wrapped handle or redirecting environment. Ran: `GIT_INDEX_FILE` set makes `readsInProcess` false, so `errAskGit`. Correct.
- `changedPathsInProcess`, pathspec on a handle with no `.git` entry. Ran: a subdirectory handle makes `dotgit.Read` fail, so `errAskGit`. Correct.
- `changedPathsInProcess`, non-plain pathspec. Ran: `*.txt` and `:(glob)x` both fail `isPlainPathspec`, so `errAskGit`. Correct.
- `changedPathsInProcess`, replace refs. Ran: a `refs/replace/&lt;sha&gt;` ref matches the prefix pattern, so `replaced` is not empty and the result is `errAskGit`. Ran: a broken ref outside `refs/replace/` is filtered out before resolution, so it does not force git. Correct.
- `changedPathsInProcess`, commit resolution. Ran: a tree SHA as `to` reaches `commitOf`, whose object is no commit, so `errAskGit`. A short branch name hits commitOf's default case, so `errAskGit`. `HEAD` and `refs/heads/main` resolve. Correct.
- `changedPathsInProcess`, the diff itself:
  - Mode-only change: `treeNoder.Hash` appends the mode, so the change is reported. go-git maps 100664 to regular, which matches git's canonical mode.
  - Submodule gitlink: `Children` returns none for a non-Dir node, and the hash and mode change is reported once.
  - Type change, file to symlink or submodule: From and To have one name, and `slices.Compact` lists it once, as git's `T` does.
  - File replaced by a directory: `becomes-dir` is listed, then `becomes-dir/inner.txt`.
  - Insert or delete: the empty side's name is skipped.

  Correct.
- `changedPathsInProcess`, ordering. Ran: `a-b.txt`, `a/b.txt`, `a0.txt` and a file against a same-named directory. At the first differing component, a bytewise sort of full paths equals git's tree order, where a directory sorts as `name/`. Correct.
- `changedPathsInProcess`, same commit twice. Ran: `before`/`before` returns an empty non-nil slice, and git returns empty too. Correct.
- `matchesPlainPathspec` with a trailing-slash spec. Ran: `becomes-dir/` against the deleted file `becomes-dir` does not match, which agrees with git. Correct.
- `MergeTree` cache, hit. Ran: a second call with the same full SHAs on the same common dir returns the kept tree and clean flag, with no git. Correct.
- `MergeTree` cache, miss with an error. Ran: `privateObjectDirEnv` fails inside a tent. The shadowed `err` is returned into the named `err`, so the deferred keep sees it non-nil and keeps nothing. Correct.
- `MergeTree` cache, conflicted miss. Ran: git exits 1, giving `("", false, nil)`, which is kept and replayed. Correct.
- `MergeTree` cache, tent. Ran: the tree from a private object directory is kept, and a later hit returns that hash, whose object is gone. Every caller compares only the hash or reads only `clean`:
  - `HoldsWork`, `ConflictsWith` and `MergesClean`
  - `mergeChangesNothing`
  - webster's `parentMergeRejection`

  Also, `tenting.Inside()` is fixed per process in production. Correct.
- `mergeTreeKey`, abbreviated name or bare handle. Ran: a 12-hex name fails `sameFullSHA`, so the answer is not kept. A bare handle has no geometry, so `CommonDir` errors and the answer is not kept. Correct.
- `keepMergeTreeAnswer` at the limit. Ran: the 257th answer clears the map, then inserts. Correct.
- `runParentTips` `readAncestry`, on a history inside the walk limit:
  - Equal: the rule skips the read.
  - Behind: true, false, so `ParentBehind`.
  - Ahead: false, true, so `ParentAhead`.
  - Diverged or unrelated: false, false, so `ParentDiverged`.
  - Shallow: the in-process walk meets a missing commit and asks git.

  Correct facts, and errors map as before.
- `runParentTips` `readAncestry`, on a history past the walk limit, about 500 commits. Ran: diverged tips. Both negative walks visit 500 commits and fall to git, so two `merge-base` processes where `AheadBehind` ran one `rev-list`. Ran: local behind. The `Ahead` check is computed though `ParentTipsRule` never asks for it once `Behind` is true, and its negative walk also falls to git. Facts are correct, but the process count rises and needless work is done. **Finding.**
- `HeadHoldsCommitsNotIn`. Ran: HEAD equals ref, so the `sameFullSHA` shortcut gives held=true and the result false, as before. Ran: HEAD ahead of ref, so not an ancestor and the result true, matching the non-empty `CommitsNotIn`. Ran: HEAD behind ref, giving false. On a long history this is one git process, as before. Correct.
- `changedPathsOnce`:
  - nil read returns nil.
  - A branch name passes through.
  - A full pair misses, reads and keeps, then hits and returns a clone.
  - A failed read is not kept.
  - Two concurrent misses both read, which is harmless.
  - The kept slice is never handed out.

  Correct.
- `fullObjectName`. Ran: 40 hex characters gives true. 40 characters with a `g` makes `hex.DecodeString` fail, so false. A 39-character name is false. Correct.
- `withSharedReads` in `assembleFinalize`. Ran: every `fz.deps.ChangedPaths` consumer reads the wrapped seam: `strayLymStop`, `autorunStop`, `judgeParentMerge`, `landedDiffEmpty` and `changeTrustsNarrowing`. `newParentGuard(deps)` and `newLandingGate(deps)` get the raw deps, but neither reads `ChangedPaths`. Correct.

**Findings**

1. MEDIUM, class `design`, at `internal/fabricengine/parenttips.go:59-72`.
   `readAncestry` runs both `IsAncestor` checks every time, though `ParentTipsRule` needs `Ahead` only when `Behind` is false.
   On a history longer than the in-process walk limit, diverged tips now start two `git merge-base` processes where the replaced `AheadBehind` started one `rev-list`.
   A behind tip pays for an unneeded 500-commit walk and a git fallback.
   Evidence:
   - `internal/fabriccore/parenttips.go:112-115`: the rule reads Ahead only when `!facts.Behind`.
   - `internal/gitrepo/inprocess.go`: `inProcessWalkLimit = 500`.
   - `internal/gitrepo/ancestry.go:45-67`: `IsAncestor` falls back to `git merge-base --is-ancestor`.

   Fix: compute `ahead` only when `!behind`. The diverged long-history case still costs two git processes against one; either accept that in the change description or keep a single `AheadBehind` for histories past the limit.

Tool calls:
- One `grep` of go-git's `plumbing/object/treenoder.go`: the manifest did not hold go-git's tree-diff noder. I needed it to confirm that mode changes and submodule gitlinks are seen by `object.DiffTree`.

I created no throwaway repositories.

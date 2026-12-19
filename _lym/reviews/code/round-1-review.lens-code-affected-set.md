```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change, find what calls, reads, asserts or describes it, and report any member of that set the diff leaves wrong.

**Per change, the set found and whether the diff covers it**

1. **`gitrepo.ChangedPaths` reads two commits in process** (`internal/gitrepo/treereads.go:170`). Covered.
   - Callers: `fabricengine.diffNames` (`configchanges.go:116`), `Fabric.ChangedPaths`, `Fabric.ChangedPathsBothSides`, and `loomcli.changedPathsReader` (`landingparentpush.go:34`, wired at `landingdeps.go:332`). Each still gets a sorted list with no duplicates.
   - Docs: the `gitrepo/doc.go` package doc, the `treereads.go` file header and the `pattern/PATTERN-gitrepo-client-boundary.md` bullet are all updated.
   - Pinned list: `cmd/lym/gitrepoboundary_test.go:106` still lists `ChangedPaths`, which is right because it still runs git when the in-process read can't answer.
   - Test: the new `TestParity` step. No other test runs `git diff --name-only` to check this method (`mergescenario` and `statuspushed` run it on their own fixtures).

2. **`gitrepo.MergeTree` keeps answers for the life of the process** (`merge.go:373`). Covered.
   - Callers: `HoldsWork` and `ConflictsWith` (`parenttips.go:221`, `:349`), `MergesClean` (`landingchain.go:102`), `mergeChangesNothing` (`dirtiness.go:63`) and webster's `parentMergeRejection` (`gitrepo/websterengine/gitwrap.go:223`). Each uses only `clean` or compares the tree hash, and none reads the tree object, so a tree the tented call wrote to its removed private directory and later handed out from the cache breaks no caller.
   - `pattern/PATTERN-tent-git-writes.md:166` ("A tented `MergeTree` writes its trees into a private object directory") stays true.
   - `gitrepo/doc.go` gained a line on the cache.

3. **`runParentTips` uses two `IsAncestor` checks instead of `AheadBehind`** (`parenttips.go:59`). Covered.
   - Readers: `fabriccore.ParentTipsRule` and `ParentTipsVerdict` see the same Behind/Ahead meaning. `ReadParentTips` callers (`landingshed` integration and unit tests through stubs) assert the verdict, not the git command.
   - `gitrepo/doc.go:27`'s line on the ahead-and-behind count still describes `AheadBehind`, which keeps its other callers (`reflog.go`, `originreconcile*.go`, `pull.go:789`, `mergeguards.go:179`, `remoteleftover.go`).
   - `docs/research/git-call-census.md:166` is a measurement report, exempt.

4. **`HeadHoldsCommitsNotIn` uses `IsAncestor` instead of `CommitsNotIn`** (`parenttips.go:190`). Covered.
   - Caller: `beamcli/deps.go:445` gets the same boolean, and the doc comment still holds.
   - `CommitsNotIn` keeps many other callers, so it is not left unused.

5. **`landingshed.withSharedReads` wraps `deps.ChangedPaths` in `assembleFinalize`**. Covered.
   - Every Finalize consumer reads `fz.deps`: `judgeParentMerge` (`finalize.go:1523`, `:1527`), `landedDiffEmpty` (`finalize_record.go:47`), `changeTrustsNarrowing` (`finalize_narrowing.go:49`), `strayLymStop` (`straylymdirs.go:56`) and `autorunStop` (`autorun.go:89`, `:109`).
   - The nil-seam checks still see nil, because `changedPathsOnce(nil)` returns nil.
   - `newParentGuard(deps)` (`finalize.go:161`) gets the unwrapped deps but does not read `ChangedPaths`.
   - Unit tests (`finalize_test.go:439`, `finalize_merge_test.go:99`, `verifygate_integration_test.go:111`) either set the seam after construction or build `Finalize` directly with non-hex names, so their assertions on the recorded `ChangedPaths` calls are untouched.

6. **Repository rules** (PATTERN-gitrepo-client-boundary, PATTERN-file-length). Covered.
   - `merge.go` is 528 lines, `treereads.go` 672 and `parenttips.go` 452, all under the 1,000-line limit. `finalize.go` (1,547) has the same line count as before, so the ratchet holds.
   - The directive declares no PATTERN changes.
   - No commit carries a `Pattern-Departure:` trailer.

7. **Commit messages against the diff**. Not covered; see finding 1.

**Findings**

1. LOW · consistency · commit `b93169e8` message (`landingshed: list each pair of commits' changed paths once per Finalize`)
   - The message says the change checks, the merge judgment and the gate narrowing ask for the paths between the same commits. Only the two change checks share a pair.
   - Evidence:
     - `strayLymStop` and `autorunStop` both ask for `(BranchPoint, TaskHead)`: `straylymdirs.go:52-56`, `autorun.go:85-89`.
     - After a merge, `BranchPoint` returns the record's new merged tip (`parentmerge.go:333-334`).
     - The gate narrowing asks for `(fz.mergeInBase, head)`, where `mergeInBase` is the pre-merge `before.taskBase` (`finalize.go:1411`, `finalize_narrowing.go:49`).
     - `judgeParentMerge` asks for `(parentFrom, tip)` and the pre-merge `(taskBase, taskHead)` (`finalize.go:1523`, `:1527`).
   - The change description states it correctly ("Its two pre-landing change checks ask for the same pair"), so only the commit message is wrong.

2. NIT · consistency · `internal/gitrepo/doc.go:35`
   - The package doc says the paths that differ between two commits are read by diffing their trees "unless a filter or a pattern is asked for". It leaves out the other cases that go to git: a revision that is not a full commit name, `HEAD` or a full ref (a tree, an abbreviated name, a short branch name), and a repository with a replace ref.
   - Evidence: `treereads.go` `changedPathsInProcess` doc comment and its `commitOf`/`readRefValues` fallbacks.
   - The wrapped-handle, ref-backend and environment cases are covered by the doc's next two sentences.

Tool calls:
1. Searched the remaining `AheadBehind`/`CommitsNotIn` callers and the docs that describe the changed reads, to see whether the change left a method unused or a doc stale. The manifest had only the changed sites.
2. Read `pattern/PATTERN-tent-git-writes.md:160-175` and searched for docs and tests naming `ReadParentTips`, `HeadHoldsCommitsNotIn` and `ChangedPaths`, since the `MergeTree` cache touches the tent rule the manifest lacked.
3. Searched for tests that run the replaced git commands or override `deps.ChangedPaths`, to see whether any assertion depends on the old reads.
4. Read the `ChangedPaths` stubs in `finalize_test.go` and `finalize_merge_test.go`, to see whether call-recording assertions now go through the wrapper.
5. Searched where `mergeInBase` is set and read `BranchPoint`, to check the commit message's claim that the three steps share a pair.

No throwaway repository was created.

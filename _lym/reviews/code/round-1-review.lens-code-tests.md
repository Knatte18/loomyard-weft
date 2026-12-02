```yaml
lens: code-tests
outcome: reported
```

## code-tests lens: findings for round 1

**Lens:** code-tests. For each behaviour the diff adds or changes, the test that would fail if it broke.

### Which test pins each changed behaviour

**`gitrepo.AheadBehind`**
- Counts on both sides of a fork, the swapped order, an ancestor at 0 behind, and a commit against itself: pinned by `TestAheadBehind` (ancestry_integration_test.go:91-94).
- An unknown revision is an error: pinned by the `AnUnknownRevisionIsAnError` row.

**Status and refs**
- `Status`, including the rename source record, untracked modes and pathspec: `TestGitReads/Status`.
- `RefObject` exact match, `ForEachRef` with its peeled `Commit()`, `VerifyCommit` and `SymbolicRef`: `TestGitReads/Refs`.

**Branches, reflog and worktrees**
- `BranchCheckouts`, `BranchUpstreamRef` (set and unset), `HeadUpstreamRef` and `Reflog`: `TestGitReads/Branches`.
- `Worktrees` with two attached worktrees: `TestGitReads/Branches`.
- `Worktrees` with detached, bare or prunable entries: no test (finding 1).

**Config and remotes**
- `Config` set and unset, `ConfigEntries` with a match and with no match, `RemoteNames`, `ListRemote` heads and symref: `TestGitReads/ConfigAndRemotes`.
- `ListRemote` peeled entries: no gitrepo row. The engine's owner-archive and handover integration tests reach the peeled-tag paths, so this is not a finding.

**Commit walks**
- `Commits`, `CountCommits` (Hide on stdin, HideRefs with Except), `HasCommit` (present and unknown), `SharesHistory` (true only), `RecentMessages`, `FirstParentMessages`, `TrailerScan` (multi-value and missing key), `CommitSubjects` and `AuthorOf`: `TestGitReads/Commits`.
- `CountCommits` with TipRefs and IgnoreMissing, used by `countCommitsOriginLacks`: no test (finding 2).
- `TrailerScan` on an unborn HEAD: no gitrepo row. The tolerance predates the diff.

**Trees and diffs**
- `TreeDirs`, `TreeHasDir`, `FileAt` (present and absent), `TreeFiles` and `Blob`: `TestGitReads/Trees`.
- `ChangedPaths` (no-renames, filter), `StagedPaths`, `TreeChanges`, `LineCounts` (the `-z` rename record), `AddedLines` and `PatchID`: `TestGitReads/Diffs`.
- The `LineCounts` binary branch and the `TreeChanges` root commit: no row. Neither is known to have broken before, so this is not a finding.

**Index, files, ignore rules and the working tree**
- `IndexEntriesIn`, `Files` (tracked, untracked, ignored), `IgnoredPaths` (some ignored, none ignored) and `HooksDir`: `TestGitReads/IndexAndFiles`.
- `Files` with CollapseDirs, and with Tracked and Untracked together: no row (finding 2).
- `IgnoredPaths` with ExcludesFile and NoIndex: reached through `RemoveIgnoredLeftovers` in internal/landingshed/finalize_integration_test.go.
- `WorktreeTree`: `TestGitReads/WorktreeTreeLeavesTheIndexAlone` (finding 3 covers how it computes its expected value).

**fabriccore typed inputs**
- `UnsettledMoveSource`, `UncommittedPaths`, `NextAnchorMoveStep`, `RecordsStoreClaim`, `OriginLayoutOf`, `TrackingValues` and `WarpSHATrailerOfCommit` (including the new last-value-wins rule): their updated tier0 tables.
- The rows that held raw-text edge cases (rename source record, a short record, surrounding newlines, a line without a tab) now sit with the gitrepo parsers. `TestGitReads/Status` and `/Commits` hold them. No check was loosened.

**Engine call sites**
- `judgeBranch`, `reconcileRecordsBranch` and sync classification: broadreconcile_test.go and broadsync_test.go (diverged cases).
- `mergeChangesNothing`: fabriccli/removefields_test.go.
- Handover ancestry: pairteardown/handover_integration_test.go and shedengine/takeoverrun_integration_test.go.
- `listFromPorcelain`, the reftable fallback: websterengine/gitwrap_test.go:54, basic listing only.
- The clone overwrite guard's status branch: broadreconcile_test.go:374-381.
- The clone overwrite guard's commit-count and ignored-work branches: no test found (finding 2).

**cmd/lym boundary guard:** the guard is its own test.

### Findings

1. **MEDIUM · design** · internal/gitrepo/gitreads_integration_test.go:279-285
   The new `-z` worktree parser has no test row that sets `Prunable`, `Detached` or `Bare`.
   - Prunable detection broke before. The removed engine comment said an exact-equality match "would silently never fire" (old worktreelist.go, diff 006:571-574).
   - `TestGitReads` lists only two attached worktrees.
   - The reftable fallback test (websterengine/gitwrap_test.go:54) checks only a basic listing.
   - So a broken prunable, detached or bare label would pass every test. Add a detached worktree and a pruned (deleted-directory) worktree to the fixture, and assert `Detached` and `Prunable`.

2. **MEDIUM · design** · internal/fabricengine/clone.go:592-640 (diff 003:413-562)
   The clone overwrite guard's rewritten reads have no test that would catch a break. These guard against data loss when a reset clone overwrites a store.
   - `countCommitsOriginLacks` now uses `CommitQuery` with TipRefs, IgnoreMissing and advertised SHAs hidden through stdin.
   - `ignoredWork` now uses `Files` with Untracked, Ignored and CollapseDirs.
   - `TestGitReads` exercises none of TipRefs, IgnoreMissing or CollapseDirs.
   - broadreconcile_test.go:374-381 drives only the untracked-file branch of `storeWorkOriginLacks`. No test found mentions "commit(s) of" or ignored work.
   - Add rows to `TestGitReads/Commits` (TipRefs, IgnoreMissing over an unborn or missing revision) and `/IndexAndFiles` (CollapseDirs), or a commit-only case to the broad reconcile test.

3. **LOW · design** · internal/gitrepo/gitreads_integration_test.go:350-353 and :472-474
   Two expected values are tautological.
   - `AuthorOf`'s expected value comes from `git show -s --format=%an%n%ae%n%aI`, the same placeholders `AuthorOf` runs (revwalk.go `AuthorOf`).
   - `WorktreeTree`'s expected value comes from `git add -A` plus `write-tree`, the same commands `WorktreeTree` runs (treereads.go `WorktreeTree`).
   - Assert independent values instead: a fixed author name, email and date the fixture sets through `GIT_AUTHOR_*` and compares as literals; and for the tree, its `ls-tree` content (a.txt "changed", b.txt "new") rather than a second computation of the same id.

Tool calls:
1. Grep of fabricengine and fabriccli tests for keywords of the moved behaviours. The manifest held no test locations.
2. Grep across all packages' tests for the moved behaviours. Engine behaviour is tested outside fabricengine, so the first grep missed it.
3. Grep for reftable, peeled-tag and line-count tests, and for `listFromPorcelain`'s caller. I needed to know whether the fallback parser runs under any test.
4. Grep for tests of the clone guard, owner archive tags and `Peeled`. I needed coverage of the data-loss guards and peeled entries.
5. Grep for ignored-work tests and the websterengine reftable test lines. I needed to confirm finding 1's scope and look for ignored-work coverage.
6. Grep of the broad reconcile and leftover tests for ignored work and "commit(s) of". I needed to confirm finding 2.

I created no throwaway repositories.

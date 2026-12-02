# Typed git reads: the fabric engine no longer parses git's output

The fabric engine used to run git read commands itself and split their text by hand:
porcelain status, the worktree list, `ls-remote`, `ls-tree`, `diff-tree`, numstat, `ls-files -z`, `check-ignore -z`,
`branch --format`, `for-each-ref`, config, reflog and log output.
Each of those reads is now a typed method on `internal/gitrepo`'s `Repo`, and the engine calls the method.
Git's text is parsed once, in one package, and covered by one broad test there.

## What changed

- **New typed reads in `internal/gitrepo`.**
  `Status`, `ForEachRef`, `RefObject`, `BranchCheckouts`, `BranchUpstreamRef`, `HeadUpstreamRef`, `SymbolicRef`,
  `Reflog`, `Config`, `ConfigEntries`, `RemoteNames`, `HooksDir`, `HasCommit`, `VerifyCommit`, `SharesHistory`,
  `ListRemote`, `Commits`, `CountCommits`, `RecentMessages`, `FirstParentMessages`, `TrailerScan`, `CommitSubjects`,
  `AuthorOf`, `Worktrees`, the tree reads (`TreeDirs`, `TreeHasDir`, `TreeHasPath`, `FileAt`, `TreeFiles`, `Blob`),
  the diff reads (`ChangedPaths`, `StagedPaths`, `TreeChanges`, `LineCounts`, `AddedLines`, `PatchID`),
  `IndexEntriesIn`, `Files`, `IgnoredPaths` and `WorktreeTree`.
  Each returns typed values; exit codes that mean "nothing" (an unset config key, no ignored path, no merge base,
  an unborn HEAD in a trailer scan) come back as empty results, not errors.
- **One ahead-and-behind count per pair.**
  `AheadBehind(a, b)` runs one `rev-list --left-right --count a...b`.
  Where the engine asked a pair of ancestry questions about the same two commits
  (`IsAncestor` both ways, or `CommitsNotIn`, `HasUnpushed` and `HasUnpulled` together), it now asks this once.
  The older methods stay for callers outside the engine.
- **Three more checked runners.**
  `runCheckedStdin`, `runCheckedEnv` and `runCheckedWithin` join `runChecked`,
  so a read that feeds revisions on stdin, sets a temporary index or bounds a remote call still runs checked.
  The boundary guard in `cmd/lym/gitrepoboundary_test.go` now treats every runner alike:
  each holds exactly one `gitexec` call, and every method calling any runner is pinned.
- **The core takes typed input.**
  The `fabriccore` functions that took raw git text now take the parsed values:
  `UncommittedPaths` and `UnsettledMoveSource` take changed paths, `AnchorMoveSource.Staged` is a path list,
  `RecordsStoreClaim` takes config settings, the origin-layout and tracking reads take typed entries,
  and the trailer-scan record parser became `WarpSHATrailerOfCommit` over typed values.
  So no git text crosses from the engine into the core either.
- **`WorktreeTreeID` moved into `gitrepo`.**
  Its temporary index lives under a directory made through `internal/lymtemp` and removed afterwards;
  the engine file lost its entry on the destructive-primitive allowlist.

Mutating git calls in the engine (checkout, commit, tag, worktree, branch delete, reset, clean, clone, push)
are unchanged, and destroy's destructive calls stay where the destructive guard sees them.

## Behaviour notes

- Status and file listings now use `-z`, so a path with a space, a quote or a non-ASCII character comes back verbatim.
- The changed-path listing runs with `--no-renames`, so a rename lists both its old and its new path.
- A rename in a status listing counts by its new path; listings that used to show `old -> new` show the new path.
- Refusal messages that printed a commit count now format it as a number; the wording is otherwise unchanged.
- Failed, ignored or missing remote listings keep their old meaning at every call site.
- A tag or branch lookup by name matches that exact ref; it used to match refs nested under the name as well.
- A commit carrying several Warp-SHA trailers takes the last, as git's own trailer reading does;
  the old scan joined them into one value.
- A pair whose two ancestry answers are both needed now reads them together,
  so a failure of the second direction surfaces one step earlier in the handover and branch-discard flows.
- Reads that need the commit lists themselves, not counts, still list them both ways.

What a command leaves behind, its refusals, error types and sentinels, its locks and its mutation records are unchanged.
The exported engine API stays source-compatible.

## Tests

`internal/gitrepo` gains one ahead-and-behind test (counts on both sides of a fork, zero behind for an ancestor)
and one broad test that builds a clone with renames, trailers, tags, a linked worktree, staged, unstaged,
untracked and ignored files, and reads it through every new method.
Engine tests that fed hand-written git text to the removed parsers went with them;
core tests now feed typed rows.

## Merge danger

**Door:** two-way
**Blast radius:** fabricengine

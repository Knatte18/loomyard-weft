# Move fabric's git-output parsers into gitrepo typed reads

`internal/fabricengine` no longer parses git's text.
Each parse of porcelain status, `worktree list`, `ls-remote` heads and tags, `ls-tree`, `diff-tree`, numstat,
`ls-files -z`, `check-ignore -z`, `branch --format` and log output is now a typed read on `internal/gitrepo`'s `Repo`,
and the engine calls that read.
`internal/gitrepo` already parses git's output for every other caller,
so the engine and `internal/fabriccore` no longer carry git's output formats.

## What changes

- New typed reads in `internal/gitrepo`, in `refscan.go`, `remotelisting.go`, `revwalk.go`, `statusreads.go`, `treereads.go` and `worktreelist.go`.
  They cover refs, reflogs, config, remotes, status, worktrees, remote listings, commit walks and counts, trailer scans,
  tree and diff listings, line counts, patch ids, index entries, ignore rules and the worktree tree id.
- `Repo.AheadBehind(a, b)` runs one `git rev-list --left-right --count a...b` and returns `Ahead` and `Behind` counts.
  `Behind` is 0 exactly when `b` is an ancestor of `a`.
  The engine's merge guards, origin reconcile, parent tips, pull, reflog and remote-leftover checks use it in place of
  paired `IsAncestor`, `CommitsNotIn`, `HasUnpushed` and `HasUnpulled` calls on one pair.
  Those four methods stay for callers outside fabric.
- `destroy.go` keeps its destructive git calls, but the reads it parsed, such as porcelain status and NUL-separated path lists,
  now go through `gitrepo`.
- `internal/fabriccore` takes parsed values instead of git text:
  `UnsettledMoveSource` takes the changed paths, and `ParseTrailerScanRecord` is replaced by `WarpSHATrailerOfCommit`,
  which takes the commit's SHA and its already-split trailer values.
- `WorktreeTree` removes only the temporary index directory it created through `internal/lymtemp`,
  so the `worktreetree.go` entry leaves the destructive-guard allowlist.
- `Repo` gains `runCheckedStdin`, `runCheckedEnv` and `runCheckedWithin`, the checked runners for stdin, environment and bounded remote commands.

Fabric's exported verbs, handles and types keep their names and signatures.
The git commands, their order and their count may differ from before;
what each verb leaves (refs, worktrees, tags, files, locks, mutation records and refusals by class) stays.

## Design decisions

- Parsers of git's text live in `internal/gitrepo`, not in `internal/fabriccore`.
  The core stays free of git and I/O, and every verb shares one set of reads.
- `rev-list --left-right --count a...b` prints the count only in `a`, a tab, then the count only in `b`.
  Checked on git 2.53.0: with `main` two commits past a fork and `up` one, `main...up` printed `2	1`, and `main...main~1` printed `1	0`.
- `AheadBehind` rejects a revision that starts with a dash with `ErrInvalidSHA`.
- `PATTERN-gitrepo-client-boundary` now allows a local read to run git where the answer is git's own judgment or listing.
  `cmd/lym/gitrepoboundary_test.go` pins every new git-running method in `gitrepoPinnedRunBoundMethods`,
  and its scan now requires exactly one `gitexec` call inside the body of each runner.

## Tests

- `internal/gitrepo` gains tier1 integration tests for the new reads, including `AheadBehind` counts on both sides of a fork
  and a `Behind` of 0 when `b` is an ancestor of `a`.
- The `internal/fabriccore` tests of the changed functions take the parsed values.
  No engine test changed: the broad engine tests are the behaviour guard.
- Nothing was run by hand beyond the test suites.

## Merge danger

**Door:** two-way
**Blast radius:** fabric

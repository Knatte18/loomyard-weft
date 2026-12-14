## Batch 01-git-shim-paths, attempt 1

Cards 1-3 are committed and the batch gate passed; nothing was renamed.
`tenting.GitShimDir` hashes the binary path through `standalonestate.Hash8`, which resolves symlinks,
so a link to a lym binary and its target share one shim directory.
`gitexec.RealGit` (internal/gitexec/realgit.go) is the exported resolver the shim verb shares.
A wrapped run still hands its wrapper the bare name `git`.
The gate's comment lint rejects a doc comment line broken at a non-independent clause; use one sentence per line.
A test file holds tests of one tier only, so gitexec's RealGit tests sit in two files.

Reads:
- `internal/tenting/gitshim.go`: GitShimDirEnv, GitShimScriptHeader, GitShimRoot, GitShimDir, IsGitShimDir, StripGitShimDirs
- `internal/gitexec/realgit.go`: RealGit, the first git on PATH that is no shim
- `internal/gitrepo/ownbranch.go` lines 110-150: StageIntoIndex, StageUpdateIntoIndex, HasUnmergedEntries
- `internal/lymdirs/dirs.go` lines 233-242: BrokerRunDirName and GitShimDirName

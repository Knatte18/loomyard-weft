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

## Batch 04-fabricengine-host-git-request, attempt 1

Card 4 is committed and the batch gate passed; nothing was renamed. The new API is in internal/fabricengine/hostgitrequest.go.
For the broker and the shim (cards 5, 6, 10): a stage with `All` set runs over `.` whatever `Pathspecs` holds, as card 4 says,
so the shim must send `All` only without pathspecs, or `git add -A <dir>` stages the whole tree.
`ReadHostGitFacts` answers a failed own-branch read, of any cause, in `OwnRefusal` with a nil error.
A commit with nothing staged and a refused run answer in `Stderr` with exit 1.
`embeddedRepositories` walks level by level with `os.ReadDir`, one `check-ignore` per depth, not with `filepath.WalkDir`.
`hostGitFloor` reads the origin record with `readTentOrigin`, which follows no link, not with `ReadOriginFor`.
On this hub the farm machine skips the Landlock tests; `lym gate test` reruns them locally in the same call.

signature change: internal/fabricengine#embeddedRepositories: (worktree string, pathspecs []string) ([]string, error) -> (confined *gitrepo.Repo, worktree string, pathspecs []string) ([]string, error) (the card has it skip ignored directories through the confined handle, which the declared parameters do not reach)

Reads:
- `internal/fabricengine/hostgitrequest.go` lines 20-100: HostReflogMark, HostGitOp, HostGitFacts, HostGitResult
- `internal/fabricengine/hostgitrequest.go` lines 101-135: ReadHostGitFacts, which needs an open HostGit and refuses the prime
- `internal/fabricengine/hostgitrequest.go` lines 380-410: RunHostGitOperation
- `internal/fabricengine/hostgit.go` lines 84-200: HostGit, OpenHostGit, Close
- `internal/fabricengine/broadhostgitrequest_linux_test.go`: tier1 test of the git request's facts and run, with its nested-repository fixture

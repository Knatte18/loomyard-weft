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

## Batch 05-strandbroker-git-rules, attempt 1

Card 5 is committed and the batch gate passed; nothing was renamed. tier1 and up did not run.
For card 6: brokerVerbOf in handler.go maps no creel verb to VerbGit yet.
The handler calls gitCallerScope(caller, facts) and checkGitRequest(req) before it opens a HostGit, then Decide, which runs both again.
Facts.Git is fabricengine.HostGitFacts; an admitted git request answers Action.Git, a *GitRequest the handler turns into a HostGitOp.
The git rules are in internal/strandbroker/decidegit.go.

Reads:
- `internal/strandbroker/decidegit.go`: gitCallerScope, checkGitRequest, callerScope.decideGit and the reset and commit rules
- `internal/strandbroker/request.go` lines 12-50: the broker verbs with VerbGit, GitRequest and GitAnswer
- `internal/strandbroker/handler.go` lines 45-130: the handler's call of Decide, brokerVerbOf and the dispatch by verb
- `internal/fabricengine/hostgitrequest.go` lines 27-96: HostGitOpKind, HostGitOp, HostGitFacts and HostGitResult

## Batch 06-broker-git-verb, attempt 1

Card 6 is committed and the batch gate passed; nothing was renamed. tier2 did not run.
The shim (card 8) builds its client with creelcli.GitBroker(location) and calls Client.Git(strandbroker.GitRequest),
which answers GitAnswer{ExitCode, Stdout, Stderr} with a nil error for a git command that fails.
A refusal or an unreachable daemon is the error.
Card 11's tier2 test is the first to exercise the handler's git path and the daemon's log line
"strand broker: served a git operation".

Reads:
- `internal/creelcli/brokerdial.go`: BrokerDial and GitBroker, the broker client for a hub
- `internal/strandbroker/client.go` lines 90-112: Client.Git
- `internal/strandbroker/request.go` lines 26-49: GitRequest and GitAnswer
- `internal/strandbroker/handler.go`: Serve's git path, gitFacts, hostGitOpOf, runGit and logGitServed

## Batch 07-gitshim-reading, attempt 1

Card 7 is committed and the batch gate passed; nothing was renamed. tier1 and up did not run.
For card 8: call gitshim.Read(argv, env, lookups) with argv after the program name.
Env.Location is a map holding only the set variables among GIT_DIR, GIT_WORK_TREE, GIT_INDEX_FILE,
GIT_OBJECT_DIRECTORY and GIT_COMMON_DIR, a set empty value included.
RepoAt carries Dir (after -C, deliberately uncleaned), GitDir, WorkTree, and Config, the -c and --config-env git arguments.
Lookups.Repo answers CommonDir and Toplevel as real paths, and Prefix relative.
An absolute pathspec is rewritten relative to the root by Read itself.
Operation.Rev is the reset target as written ("HEAD" when none); the shell resolves it to a full id.
-q is dropped, since Operation holds no quiet field.
Gaps in the card's table, left as written: `git stage` passes as a builtin, and `--help` after a
table subcommand is refused like any other flag or write form.

Reads:
- `internal/gitshim/read.go` lines 18-135: Decision, Operation, Env, Repo, RepoAt, Lookups and the builtins set
- `internal/strandbroker/request.go` lines 26-49: GitRequest and GitAnswer

## Batch 08-gitshim-run, attempt 1

Card 8 is committed and the batch gate passed (tier0, tier1); nothing was renamed. tier2 did not run.
For card 9: the script execs `lym gitshim "$@"`; the verb takes every argument unparsed and reads LYM_CODE_STORE and LYM_WORKTREE.
Two files beyond the card's list: internal/gitshim/export_test.go (the test's swap of execGit) and run_test.go (the card's test),
and one line in pattern/PATTERN-cli-cobra.md's package-naming deviations for gitshimcli.
The gate's comment lint rejects a comment line broken at ", since" or ", and"; use one sentence per line.

Reads:
- `internal/gitshim/run.go` lines 25-110: Streams, Broker, Run and processEnv
- `internal/gitshimcli/cli.go`: the hidden gitshim verb and its broker dial
- `internal/gitshim/testmain_test.go`: the marker that runs the test binary as the shim

## Batch 09-tenter-shim-grant, attempt 1

Cards 9 and 11 are committed and the batch gate passed (tier0, tier1); nothing was renamed.
tier2 ran by hand over internal/creelcli's two broker tests (the new one and the tented-caller one) and both passed;
septim lacks Landlock, so lym gate test reran them on Neve in the same call. The other tier2 tests did not run.
go.mod now requires tenter v0.5.0.
The shipped agent policy gained git_shim_dir, so a hub's approved _tenter/grants.yaml copy needs the grant copied in and approved again.
forAgent writes the shim directory only for a policy that declares git_shim_dir; nothing puts it on PATH yet.
Measured medians are in internal/gitshim/doc.go: rev-parse 14 ms against 1 ms, brokered commit 201 ms against 5 ms.
The gate's comment lint wants one sentence per comment line in test files too.

Reads:
- `internal/tenting/gitshim.go`: GitShimDir, EnsureGitShimDir, gitShimScript, IsGitShimDir, StripGitShimDirs
- `internal/tenting/tenting.go` lines 395-570: ForAgent's contract, forAgent's placeholder filling and declaredGitShimDir
- `internal/creelcli/smoke_broker_gitshim_test.go`: the tmux-tier test of a tented session's git through the shim, and its latency figures
- `internal/creelcli/smoke_broker_hostruns_test.go` lines 106-163: tentedStrandIn and approveHostGitPolicy

## Batch 10-shim-first-on-path, attempt 1

Card 10 is committed and its gate passed (tier0, tier1, tier0 guards); nothing was renamed. tier2 did not run.
The commit subject is "10: shim-first-on-path", not the card's Commit line.
A tented session now gets the shim directory first on PATH and LYM_GIT_SHIM_DIR; a code run gets neither.
quietTentSockets (fixture_test.go, beyond the card's list) now fixes PATH to /usr/bin:/bin and the shim directory to /shim/x,
and tentVars in tenter_test.go renders the session words; codeRunVars renders a code run's.

Reads:
- `internal/shuttleengine/tentaccount.go`: tentPath, sessionPath, codeRunPath and tentConfinement, which sets a tented program's environment
- `internal/shuttleengine/claudeengine/command.go` lines 340-365: the posix Bash env file, which keeps the shim directory ahead of lym's install directory

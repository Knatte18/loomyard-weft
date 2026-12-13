## Batch 01-lymdirs-host-dirs, attempt 1

- No main reaches RunWrapped, StopReflogs, HostGitConfigDir, ForHostGit, HostGitRefusal or Confinement.Wrap yet.
  TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain is skipped by the card and batch gates and was not run;
  expect it to fail on whichever of these still lacks a caller when the plan-level verify runs it.
- `git config` starts unconfined, so through RunWrapped it gets no hooks directory, overrides or reflog switch.
  Card 2's hooks-directory test uses `git rev-parse --git-path hooks` instead of `git config --get core.hooksPath`.
- Under the freeze verb a wrapper's exit 125 surfaces as *gitexec.FreezeRefusedError, so check the policy's approval
  before the first wrapped git.
- tenting.Confinement.Wrap has gitexec.Wrap's shape; tenting.RefusedExitStatus and tenting.HostGitRefusal cover a
  refused start outside the verb.

Reads:
- `internal/gitexec/wrapped.go`: Wrap type and RunWrapped
- `internal/gitexec/gitexec.go` lines 330-470: runSpawning and runAttempt, which take the wrap and apply the freeze verb
- `internal/tenting/hostgit.go`: PlaceholderStageDir, RefusedExitStatus, HostGitConfigDir, ForHostGit, HostGitRefusal, Confinement.Wrap
- `internal/tenting/hostgitpolicy/grants.yaml`: the shipped host git policy
- `internal/lymdirs/dirs.go` lines 233-249: BrokerRunDirName, LymHostDirName, TenterGitDirName
- `cmd/lym/testonlycode_linux_test.go` lines 32-66: the allowlist of functions no main reaches

## Batch 03-gitrepo-own-branch-plumbing, attempt 1

- A handle from NewConfined refuses every remote subcommand (RunWrapped does), so fetch, push and ls-remote need a New or NewAtGitDir handle.
- Through a wrap, a successful Repo.run answers an empty stderr.
- ReadTreeMove runs `update-index -q --refresh` first, so a file with changed timestamps alone does not refuse the move; the card named only read-tree.
- UpdateRefFrom answers ErrRefMoved only for git's "cannot lock ref ... but expected"; a ref deleted since it was read is a plain *gitexec.GitError.
- IndexGitlinks with an empty pathspec list covers the whole index, while StageIntoIndex with one stages nothing.
- TryHoldPushRound and TryHoldRemoteRefs both pass the pause gate.
- CommonDirLockFiles answers the remote-refs lock, the push round lock and the push round directory, not lym-push.lock.
- The gitrepo boundary guard does not count gitexec.RunWrapped calls, so it would not see one written outside the runners.
- No main reaches the new gitrepo constructors and methods yet; TestTestOnlyCode was skipped by the gates.

Reads:
- `internal/gitrepo/ownbranch.go`: UpdateRefFrom, index and tree plumbing, IndexStage, MergeTreeResult, leased push under held locks, CommonDirLockFiles
- `internal/gitrepo/gitrepo.go` lines 42-180: Repo fields, NewConfined, NewAtGitDir and the four runners' wrap branches
- `internal/gitrepo/remoterefslock.go` lines 40-105: HoldRemoteRefs, TryHoldRemoteRefs and the shared try-lock helper

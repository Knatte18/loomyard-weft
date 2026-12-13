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

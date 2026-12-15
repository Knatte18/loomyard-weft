# Keep farm git off tenter's freeze verb; warn on unchecked stray files

`TestFarmWorktreeFlowsOnOneLiveFarm/MatchesLocalAndSeesTheWorktree` (`internal/gatecli`) failed on neve and passed on septim.
On neve, tier7 on the farm exited 0 where the test expects the stray-file check to fail it with exit 1.

## Cause

Since the farm server became `lym` itself, `internal/gitexec` treats it like any other lym process.
While a tenter start with a `git_check` section is registered under `$XDG_RUNTIME_DIR/tenter`, gitexec runs every git child through `lym tenter freeze`.
Inside a farm runner's namespaces that verb fails.
The runner's `git ls-files --others` then failed, and `gaterun.RunAttempt` skipped the stray-file check with only an Info log line.
The test farm server inherits the test process's runtime directory with `/run` unmasked.
So the test failed whenever an agent on the machine was running tented, and passed otherwise.

The test now starts its farm server with `XDG_RUNTIME_DIR` set to a directory that holds a registered start over an unrelated tree, so the condition no longer depends on the machine.
On the base this reproduces the reported failure (tier7 exits 0; want 1), and with the fix it passes.

## What changes

- `gitexec.SkipFreeze` makes every later git child of the process run without the freeze verb.
  `runFarm` (`cmd/lym/farm.go`) calls it before it dispatches any farm mode, so the server, runner, commands, probe and refuse-release processes all run git directly.
- A failed untracked-files listing now produces a visible warning:
  `gate test: <tier> is not checked for files it leaves in the worktree <root>, since git cannot list its untracked files: <cause>; way forward: …`.
  - A local run prints it to stderr and logs it at Warn, and a listing that fails after the run also adds it to the run's log.
  - A farm run writes it to the run's output, which reaches the caller.
- `gaterun.UntrackedFiles` and `gaterun.StrayLine` return git's error instead of a bare `false`.
  `gaterun.UncheckedLine` renders the warning, with any line breaks in the cause replaced by spaces.
  The test seam `execution.listUntracked` takes the new signature.
- The stale-start registration moves from gitexec's freeze test into a new shared kit, `internal/testkit/tenterkit`, which both tests use.
- `TestRun_RunsGitUnderTenterFreezeWhileAStartIsRegistered` gains a row: a process that skipped the freeze runs git while a start over the repository is registered.
- `TestRunTierStrayFiles`'s case for a directory outside every repository now expects the warning line on stderr and still a pass.
- `pattern/PATTERN-gitrepo-client-boundary.md` and gitexec's package doc name the farm modes as running git without the verb.

## Design decisions

- **Skip in the process, not by an environment variable.**
  A switch inside the process cannot leak into the run's tier commands or into a host process, and no agent can set it.
  Every farm process starts through `runFarm`, so one call there covers them all.
- **Warn, don't fail.**
  The stray-file check guards test hygiene, not the change's correctness.
  A listing that git cannot make points to a machine problem, which failing the tier would wrongly blame on the change.
  The warning names the cause and the worktree, so the next occurrence of a problem like this one shows on the call's output and no longer only in an Info log.
- **Only the farm is exempt.**
  The farm runs git only on its own copies of a tree, which no tenter start can write, so the freeze has nothing to protect there.
  Every other lym process keeps the freeze.

## Merge danger

**Door:** two-way
**Blast radius:** gate

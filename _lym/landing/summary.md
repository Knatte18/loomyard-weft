# Stop the ~/.bashrc denial in every tented shell command

Every shell command of a tented agent session printed `/home/<user>/.bashrc: Permission denied`.
Claude Code starts the shell of each command with a socket as its stdin.
A non-interactive bash reads `~/.bashrc` in that case when it takes itself for the outermost shell, which it does while `SHLVL` is unset.
tenter drops `SHLVL` unless the policy keeps it, and the shipped policy grants no read of `~/.bashrc`, so each command printed the error.

A tented agent start now sets `SHLVL=1`, so a bash inside takes itself for an inner shell and reads no startup file.
The shipped policy is unchanged and grants no new read.

## What changes

- `internal/tenting/shelllevel.go` is new.
  `innerShellEnv` returns `SHLVL=1`, and `forAgent` seeds `Confinement.Env` with it.
  `Confinement.Env` is now never nil for an agent start.
- `internal/shuttleengine/tentaccount.go`: `tentConfinement` adds the engine's and the account's variables to the `Confinement.Env` that `AgentConfinement` returned.
  It used to replace that map with a fresh one, which would have dropped `SHLVL`.
- `internal/claudecli/machine.go`: `operatorLaunchInTenter` copies `launch.TentEnv` into `confinement.Env`.
  It used to assign the map, which would have dropped `SHLVL` as well.
- `docs/overview.md`, `internal/shuttleengine/doc.go` and `internal/tenting/tenting.go` state the shell level.
  The research index and `area-trial-lyt-steps-4-7.md` record the fix under the finding's outcome.

## Design decisions

- The fix sets an environment variable and leaves the policy alone.
  The other way out was a read grant on the shell rc files, which would let a tented session run a user-written rc file that can hold anything.
- A code run under tenter also gets `SHLVL=1`, since it takes its confinement through the same path.
  `TestCodeRunConfinement` and the `tentVars` and `codeRunVars` helpers in `tenter_test.go` now expect it.
- Both call sites copy their own variables over the seed, so a caller that names `SHLVL` itself overrides the default.

## To check

- `TestAgentPolicy_ABashOnASocketReadsNoStartupFileOfTheUser` in `internal/tenting/agentpolicy_hub_linux_test.go` starts a tented bash on a socket with a `~/.bashrc` that prints a line.
  It skips where the kernel does not enforce tenter's grants, so run it on a machine that does.
- Start a tented session by hand and run any shell command: its output should carry no `.bashrc` line.

## Merge danger

**Door:** two-way
**Blast radius:** tenting

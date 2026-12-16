# Keep a tented bash from reading the user's `~/.bashrc`

Every shell command of a tented session printed `/usr/bin/bash: /home/<user>/.bashrc: Permission denied` ahead of its own output.

## Cause

A non-interactive bash reads `~/.bashrc` when its stdin is a socket and it takes itself for the outermost shell, which it reads from `SHLVL`.
Claude Code starts the shell of each command on a socket.
`tenter` passes on only the variables the policy keeps, and `SHLVL` is not among them, so every such shell counted as the outermost one.
The shipped agent policy does not grant `~/.bashrc`, so the read failed and bash said so.

## What changes

- `tenting.ForAgent` now puts `SHLVL=1` in the confinement's `Env` (`internal/tenting/shelllevel.go`).
  Agent sessions, revived sessions, the code run for them and the operator's own tented session all start from it.
- The two callers that replaced that `Env`, `tentConfinement` in `internal/shuttleengine` and `operatorLaunchInTenter` in `internal/claudecli`, now add to it.

A running session keeps the warning until it is started again.

## Design decisions

- **The file stays ungranted.**
  A grant would run the user's own shell setup inside the tent, with whatever it exports.
  It would also change the shipped policy, which must equal the test data of the required `tenter` version, and every hub would have to approve it again.
- **The level is set for every start, not only for Claude Code.**
  The dropped variable is a property of the tent, so any program that starts bash on a socket there meets the same rule.

## Tests

- `TestAgentPolicy_ABashOnASocketReadsNoStartupFileOfTheUser` starts a real bash on a socket under the shipped policy, with a `~/.bashrc` in the test's home.
  Without the fix it fails with the reported `Permission denied` line.
  It skips on a kernel without the Landlock version `tenter` needs.
- `TestOperatorLaunchInTenter` now also checks the level beside the launch's own variables.
- The expected start lines in `internal/shuttleengine/tenter_test.go` hold the new variable.

## Merge danger

**Door:** two-way
**Blast radius:** tenting

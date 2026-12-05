# orchcli: hand the in-pane orch account relaunch to a detached move

`lym beam start` run from the orch's own pane could leave the hub with no orch.
When `beam.account` named another account than the one the orch ran on, the bring-up relaunched the orch on it.
The relaunch removed the old orch strand first, which killed the pane and the bring-up inside it (exit 137).
The new session never launched, and the watcher saw the strand gone and exited.

The relaunch on the account `beam.account` names, and the end of the old orch for it, stay as they were.
What changes is that the relaunch no longer runs inside the process the removal kills.

## What changes

- `checkOrchAccount` in `internal/orchcli/moveaccount.go` replaces the direct account check in both live-strand branches of `startOrch`.
  When the caller runs below the orch strand's pane process, it makes no check itself.
  It starts the hidden `move-account` verb detached, and adds a warning to the bring-up report that says so.
  A caller outside the pane is checked and relaunched as before.
- `move-account` gains `--on-failed-check`.
  With it the verb relaunches only an orch whose account fails the check against its setting, the same rule the in-process bring-up applies.
  Without it the verb relaunches whenever the setting resolves to another account, which the account-change path still relies on.
- `move-account` now leaves the orch unmoved when the process that started it still runs after its 30s wait.
  Removing the strand would reap the verb together with its starter, so a relaunch there would repeat the fault.
  The verb reports the reason, which reaches the orch's watch log, and the warning tells the operator to run `lym beam start` again from outside the orch's pane.
- The verb's wait and this check read `proc.IsRunning` in place of `proc.IsAlive`, so a starter that has exited but not been reaped does not hold the move.
- `proc.IsAncestor` on Windows walks the parent pids of a process snapshot where it was always false.
  Without it the in-pane detection never fires there.
- `docs/reference/claude-accounts.md`, the `lym beam start` help text, and the `orchcli`, `claudecli` and `proc` package docs state the hand-off and the dropped relaunch.

## Design decisions

- The hand-off reuses `move-account` and its detached start rather than a second mechanism.
  The caller's death can no longer stop the relaunch, because the relaunch runs in a process of its own that waits for the caller to exit.
- A starter that outlives the wait leaves the orch on its old account instead of relaunching.
  This trades the account change for the guarantee that an orch is always left running.
  The warning and the watch log name the way forward.
- A move that fails to start adds a warning naming the way forward, and the orch keeps running.
  It is not an error, since the bring-up has otherwise succeeded.
- The in-pane test is process ancestry from the strand's recorded pane process, `callerInPane`, not an environment variable.
  A bring-up run from a script or a subshell of the pane is covered too.

## To check by hand

Nothing here was run against a live hub, since `startAccountMove` is a no-op under `go test`:

- On Linux, run `lym beam start` from the orch's pane with `beam.account` naming another account than the orch runs on.
  Expect the warning, then a new orch on the named account once the command exits, and the outcome in the watch log.
- On Windows, confirm `proc.IsAncestor` finds the pane process from inside the pane and not from outside it.
- Run the same bring-up with the starter held past 30s, and confirm the orch stays on its old account with the reason in the log.

## Merge danger

**Door:** two-way
**Blast radius:** orchcli

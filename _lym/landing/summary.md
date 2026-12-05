# Relaunch the orch from a detached move when beam start runs in its pane

`lym beam start` checks a live orch's account against `beam.account` and, when the check fails, relaunches the orch with a resume on the account the setting resolves to now.
That relaunch removes the old orch strand before it launches the new session.
Run from the orch's own pane, the removal killed the pane and the `lym beam start` inside it (exit 137) before the new session launched.
The watcher then saw its strand gone and exited, and the hub was left with no orch.

A relaunch must always end with an orch running, whoever calls it and from where.

## What changes

- `orchcli`'s bring-up no longer checks the account inline when it runs below the orch strand's pane process, read through `proc.IsAncestor` on the strand's `PanePID`.
  It starts `lym orch move-account --on-failed-check` detached and adds a warning to the report saying the check runs once the command exits.
  That child waits for the bring-up to exit and takes `start.lock`.
  It then checks the account and, when the check fails, relaunches the orch and spawns its watcher.
  Since the child starts in its own session and outlives its parent, the old pane's removal does not end it.
- `move-account` gains `--on-failed-check`, which relaunches only an orch whose account fails the check, the bring-up's own rule.
  Without the flag it keeps relaunching whenever the setting resolves to another account, which `lym claude account set` relies on.
- A bring-up from anywhere else, such as a terminal outside tmux, checks and relaunches inline as before.
- The `beam start` help text and the `orchcli` package doc describe the handoff.

## Design decisions

- The relaunch moves to the existing detached `move-account` verb rather than launching the new orch before removing the old strand.
  Two strands named `orch` are refused by the strand lookup, and the resume would contend with the old process for the session.
- From the orch's pane the bring-up hands off the check itself, not only the relaunch.
  The check moves the run's account record when it fails, so making it inline and relaunching in the child would leave the child nothing to move.
  The cost is one short-lived detached process on each bring-up run from the orch's pane, which exits after the check passes.
- No change to the watcher was needed: the detached move spawns a watcher after its relaunch, so an old watcher that exits on the vanished strand leaves the orch watched.

## Tests

`TestStart_LiveOrchAccountCheck` in `internal/orchcli` gains rows for a bring-up in the orch's own pane, with a live and with a dead watcher.
These rows check that no renewal runs inline, no strand is removed, one detached check is started and the warning names it.
`TestMoveAccount` gains a row for `--on-failed-check`, checking that the move renews only on a failed check.

## Merge danger

**Door:** two-way
**Blast radius:** orch

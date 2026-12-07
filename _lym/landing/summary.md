# Let an agent turn on Remote Control with `lym orch rc-on --strand`

An agent had no working way to turn on Remote Control, for itself or for another session.
`/remote-control` is a Claude Code slash command that only the pane takes,
and `lym orch rc-on`, which reed's RC button runs, acted only on the clicking tmux client's active pane.
A bare `/remote-control` typed through `lym creel inject` carried neither the name `orch.remote_control_name` forms
nor the pane's RC mark, and the session never showed in the Remote Control list.

## What changes

- `lym orch rc-on --strand <name>` queues creel's `remote-control` command for the named strand,
  under the name `orch.remote_control_name` forms.
  Creel marks the pane once the session records its connection, as it does for the RC button.
- Who may name which strand:
  - An orch may name any strand of its hub, and signs the command as the `REMOTECONTROL` program.
  - Any other strand may name only itself, and signs as itself.
  - A process in no strand's pane is refused.
  - A strand of another hub on this machine takes the command only from the orch whose role is exactly `orch`,
    on Linux, when that hub's `creel.trusted_hubs` lists the orch's repository.
- A caller naming another strand waits up to `--timeout` (default 3 minutes)
  and reports in `connected` whether the strand's pane now carries the RC mark.
  A strand still busy at the timeout reports `outcome: queued`.
- A caller naming itself gets `outcome: queued` at once, since the command is typed only after its own turn ends.
  A later call reports `connected: true` once the session connected.
- While a remote-control command has no outcome, no second one is sent:
  `--strand` reports it queued, and a click on the RC button now refuses.
- Creel's `InjectCommand` now lets a program queue the `remote-control` command into any strand,
  and lets a strand queue it into its own session.
  Every other command still goes only from a program to an orch strand.
  The old rule also made the daemon refuse an RC click on a pane that runs no orch.
- The orch role tells the orch to use the verb when the operator asks for Remote Control,
  and never to inject `/remote-control`.

## Design decisions

- `rc-on` serves both the click and `--strand`, and is now a listed operator verb.
  The click flags `--socket`, `--tmux` and `--client` are hidden, required together and exclusive with `--strand`.
- For another hub, the verb checks trust first, then runs the request against that hub's prime worktree,
  with its config, reed and creel daemon.
- On Linux the caller is placed by process ancestry,
  among the strands of the working directory's hub and of the hub `$LYM_STRAND_NAME` names.
  Elsewhere it is the strand of the working directory's hub that `$LYM_STRAND_NAME` names.
- `connected` is read from the pane's RC mark after the command's outcome, not from a new creel field.
- The creel daemon gains a `pending-command` verb, used only by the Go client.

## To check by hand

- No test added here drives a live session:
  `--strand` is tested over fake creel and reed seams, so a real Remote Control connection has not been exercised,
  neither within one hub nor across two.
- Caller placement, in `callerStrand` (`internal/orchcli/remotecontrol.go`):
  on Linux a caller is searched for only in the two hubs named under the design decisions, and one found in neither is refused.
  Check that this is enough for a strand running the verb from another hub's worktree.
- `turnOnRemoteControlForStrand` (`internal/orchcli/remotecontrol.go`) refuses a process in no strand's pane:
  check that every caller you expect to use `--strand` runs in one.

## Merge danger

**Door:** two-way
**Blast radius:** creel

# Let an agent turn on Remote Control with `lym orch rc-on --strand`

An agent had no way to turn on Remote Control, for itself or for another session.
`/remote-control` is a Claude Code slash command that only the pane takes.
`lym orch rc-on`, which reed's RC button runs, acted only on the clicking tmux client's active pane.
A bare `/remote-control` typed through `lym creel inject` started a session with no name from `orch.remote_control_name` and left the pane's RC mark unset.

## What changes

- `lym orch rc-on --strand <name>` turns on Remote Control for the named strand.
  It queues creel's `remote-control` command under the name `orch.remote_control_name` forms for that strand.
  Creel then marks the pane once the session records its connection, as it does for the RC button.
  The strand may belong to another hub on this machine:
  the verb finds that hub's path from the machine's hub records and runs the request against its prime worktree, with that hub's config, reed and creel daemon.
- Who may name which strand:
  an orch, or a process in no strand's pane, may name any strand and signs the command as the `REMOTECONTROL` program.
  Any other strand may name only itself, and signs as itself.
  The verb finds the caller's pane from its process ancestry, the same way the creel daemon identifies a sender.
- What it reports:
  a caller naming another strand waits up to `--timeout` (default 3 minutes) for the command's outcome.
  It then reports in `connected` whether the strand's pane now carries the RC mark.
  A strand still busy at the timeout reports `outcome: queued`.
  A caller naming itself gets `outcome: queued` at once, since the command is typed only after its own turn ends.
  A strand that no pane runs, a pane already marked, an expired command and an unknown caller pane are each refused, with a way forward.
- Creel's `InjectCommand` now lets a program queue the `remote-control` command into any strand, and lets a strand queue it into its own session.
  Every other command still goes only from a program to an orch strand.
  The RC button is drawn on every agent's pane, so before this change the daemon refused a click on a pane that runs no orch.
- Supporting pieces:
  `GoClient.WaitInject` waits for a queued inject's outcome, a command inject included;
  `creelcli.HubPathOf` resolves a hub path from a shortname;
  `reedengine.Engine.StrandRemoteControl` reads a named strand's RC mark across every session of the hub's tmux server.
- The orch role tells the orch to use the verb when the operator asks for Remote Control, and never to inject `/remote-control`.

## Design decisions

- One verb with two modes, not a new verb.
  `rc-on` is now listed for the operator audience with `--strand`.
  The click flags `--socket`, `--tmux` and `--client` are hidden, required together, and mutually exclusive with `--strand`.
- "Connected" is read from the pane's RC mark after the command's outcome settles, not from a new creel field.
  Creel sets the mark inside the command's delivery, before it records the outcome, so the mark is settled by the time the wait returns.
- A request across hubs does not require the target hub to be in `creel.trusted_hubs`.
  It turns on a session's link to the same user's own Remote Control account and carries no message with authority.
  Only an orch or a process in no pane may make it.
- A self request reports no connection.
  Its own turn blocks the command, so the verb cannot wait for it.
  Running the verb again in a later turn refuses with "already on" once the session connected.

## Tests

- `creelengine`: the command-inject refusal table gains the strand-to-other-strand, external-sender and non-remote-control-to-self rows;
  a new case pins that a program's and a strand's own remote-control command are queued for a non-orch strand.
- `reedengine`: `TestStrandRemoteControlVia` pins the server-wide listing, a marked and an unmarked strand, a strand no pane runs, a stopped server and a failed listing.
- `orchcli`: `TestRemoteControlOnStrand` drives `rc-on --strand` through cobra over fake creel and reed seams.
  It covers each caller kind, the signer, the cross-hub route, the wait and the report, and every refusal.

## Merge danger

**Door:** two-way
**Blast radius:** creel

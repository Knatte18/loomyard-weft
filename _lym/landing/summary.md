# Hub view: actions, header, farm panel, other-machine runs and dev mode

The `Now` layout of `lym view` could only read.
The operator can now act from it, sees the hub's state in a header and a new farm panel,
and can work on the view's pages from a directory.
`docs/hub-view.md` describes each surface.

- **Inbox actions.** `resume`, `circling continue` and `accept`, `goto`, `batten cancel`, `decision add`,
  `parent-review answer` and `pr-continue`, each on the items it applies to.
- **Header.** Run counts, gate slots and farm state, dobby and orch dots, account usage bars, the inbox count,
  and the autonomy and tenting switches.
- **Farm panel.** Throttle per farm machine, farm on or off, and the `beam.gate_host` placement,
  with the beams and tasks that override it.
  The shipped layout gives it a third of the gate runs' row.
- **Runs another machine owns** are read from their pushed records, show the age of the last push,
  and have their actions disabled.
- **Dev mode.** `--dev <dir>` on `view serve` and `view open` serves templates, static files and layouts from that
  directory, reloads open pages on a change, and takes no action.

Outside the view:
`lym fabric anchor` also waits for view actions of the owners whose dobbies it ends,
and reed's autonomy buttons now call `hubgeom.SetAutonomy`, whose child runs in its own process group.

## Design decisions

- **Actions are child processes.**
  A fixed table in `internal/hubview/actions.go` maps each action to a `lym` verb,
  with arguments checked against the hub's records, so each verb keeps its own locks and refusals.
  The autonomy switch is the one in-process write, sharing its lock with reed's buttons.
- **The child runs as the operator.**
  The session variables, the strand name among them, are dropped from its environment.
  Any process that holds the view's token, a run agent outside a tent included,
  can therefore run every action in the table, and set the autonomy level, as the operator.
  Accepting that is the main thing to judge here.
- **The request's wait and the server's own exits cut no action.**
  A request waits 10 seconds, then the child runs on under a `runproc` record of the new role `view-action`,
  with an end action on its item.
  The run's end and the hub's teardown end it too.
  Re-exec, idle exit and stop wait for actions in flight;
  while the server is closing for a re-exec or a stop, new actions answer 409.
  A hung autonomy write has no end action; its process id is shown for the operator to end.
- **Anchor move window.**
  An action started after the move's last wait and before it ends the owners' processes is ended with them.
  This is accepted: the move is the operator's own verb and the action can be run again.
- **Dev mode trusts the directory's writer with reads only.**
  A dev-mode server refuses every POST but `/hubs`, never shares a port with a normal server,
  and follows no link out of the directory.
  A hub path it takes through `/hubs` is marked, unless already held unmarked,
  and a normal server drops marked paths at start.
  That includes the hub of the operator's own `view open --dev` when the machine record lacks it;
  `view open` from that hub lists it again.
  A script served from the directory can still read every panel and carry it off by navigating the page.

## To check by hand

- No test runs the pages in a browser: check `static/view.js`, `static/dev.js`, the header, the farm panel
  and the inbox forms there.
- Windows is untried, and two things there need the operator to end a process by hand.
  The end action ends nothing and answers 422 with a `taskkill` line.
  `proc.SignalProcess` cannot send SIGTERM,
  so `lym view open` against a server of the other mode (`internal/viewcli/open.go`) fails.
- Confirm that the `viewcli` line in `pattern/PATTERN-cli-cobra.md` lists the packages `viewcli` calls.
- Dev-directory reads go through `os.OpenRoot` (`internal/hubview/dev.go`):
  check that no link leads a read outside the directory.
- `fabric anchor` reads dobby passes and view actions together until both are clear
  (`internal/fabriccli/anchor.go`): check that a pass starting during the wait is not cut.
- `cmd/lym/tierpurity_test.go`: the only change joins the allowlist's closing brace to its last entry.
  Confirm that no entry is added or loosened.
- `lym batten cancel` leaves its own process record out of the run's live processes
  (`internal/battencli/cancelcmd.go`): check a cancel from the view on Windows.

## Merge danger

**Door:** two-way
**Blast radius:** hub

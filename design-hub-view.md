# Build the interactive hub view the GUI spec draws

`hub-view` · Task · sketch, board, orch, gate, farm · starting · Worktree-Create

Decision record: [Sketch](decision-hub-view.md)

## Seen

`docs/design/gui/spec.md` and its SVG sketches (d51c8237e) design an interactive hub view, and nothing builds it.
The board viewer (`internal/boardserve`) serves the board alone.
Three wishes wait on the same view:

- every hub on the machine in one view, with their running runs, their halts and what waits for the operator;
- the gate tier runs in flight and just ended, with worktree, tier, host and result,
  for runs started here, whether they run here or on a farm,
  and for runs other machines send here once a machine can farm for its peers (`lym-peer-mesh`);
- the farm state reed's status bar shows: whether a farm is connected, the `beam.gate_host` mode,
  and an active throttle with its end time, with a toggle running the same verb as `lym gate farm throttle`.

## Design (operator, 2026-12-14)

Build the hub view the spec draws, as one view served by lym's own server, its panels refreshing themselves live.
The three wishes above are panels or pages of that view, never views of their own.
Reaching hubs on other machines, as through Slack, is out of scope (operator, 2026-12-14).

## For the Discussion

- Whether the view grows out of the board viewer's server or is a server of its own, and what becomes of the board viewer.
- How the view reads every hub on the machine, and whether one server serves them all.
- What "how far it has come" shows for a gate run.
- The order of the parts, so a first part lands a usable view.

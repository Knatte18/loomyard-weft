# Farm: budget re-runs without a lease, and slot changes on a running server

`budget-finding-farm-draining` · Task · bug, farm, gate · starting · Worktree-Create

Depends on: [`farm-shared-build-store`](design-farm-shared-build-store.md)

Two farm findings from 2026-12-05, bundled because both change the farm's gate and server code.

## A budget finding stands when its farm re-run cannot get a lease

### Seen (gocache-trim-auto, Finalize)

The landing gate's tier2 ran on septim, and two packages took over their time budget there: `cmd/lym` (72.1 s over 60) and `internal/battencli` (84.7 s).
Their re-runs judged no time because the farm lease was refused: "the farm listener is draining: the lym binary was replaced".
The gate then let the first times stand and halted the landing, though no re-run had measured them.
The orch had to resume the run by hand.
Log: `_bolt/.lym/gate/runs/20261205T103948Z-tier2-383076.log`.

### Idea

When a budget re-run cannot get a farm lease, run it on the local host or wait for the listener to come back.
Never let an unconfirmed farm time stand as a budget finding.
Add a test where the lease is refused during a re-run and the gate does not report a budget finding.

## A farm.slots change does not reach the running farm server

### Seen

The orch raised `gate.farm.slots` to 3 for septim in the machine layer.
A running farm server keeps the slot count it started with:
`lym gate farm start` starts nothing while a farm is connected, and a later start only joins the running server's pairings.
The server drains only for a start of another handshake version or an update put in place (`internal/farmserve/handoff.go`).
The new count took effect only after the operator restarted WSL on septim.

### Idea

Let a start whose `gate.farm.slots` differs from the running server's count make the server drain once its active runs end, so the next start offers the new count.
Or apply the count live over the pairing.
Add a test: change the count while a server runs, and the next run sees the new slot count.

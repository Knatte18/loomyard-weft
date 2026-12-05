# A budget finding stands when its farm re-run cannot get a lease

`budget-finding-farm-draining` · Note · bug, gate, farm

## Seen (gocache-trim-auto, Finalize, 2026-12-05)

The landing gate's tier2 ran on septim, and two packages took over their time budget there: `cmd/lym` (72.1 s over 60) and `internal/battencli` (84.7 s).
Their re-runs judged no time because the farm lease was refused: "the farm listener is draining: the lym binary was replaced".
The gate then let the first times stand and halted the landing, though no re-run had measured them.
The orch had to resume the run by hand.
Log: `_bolt/.lym/gate/runs/20261205T103948Z-tier2-383076.log`.

## Idea

When a budget re-run cannot get a farm lease, run it on the local host or wait for the listener to come back.
Never let an unconfirmed farm time stand as a budget finding.
Add a test where the lease is refused during a re-run and the gate does not report a budget finding.

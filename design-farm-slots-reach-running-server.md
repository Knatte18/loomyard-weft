# A farm.slots change does not reach the running farm server

`farm-slots-reach-running-server` · Note · enhancement, farm, gate

## Seen (2026-12-05)

The orch raised `gate.farm.slots` from the default to 3 for septim in the machine layer.
A running farm server keeps the slot count it started with:
`lym gate farm start` starts nothing while a farm is connected, and a later start only joins the running server's pairings.
The server drains only for a start of another handshake version or an update put in place (`internal/farmserve/handoff.go`).
So the new count waits until septim's server stops for another reason, and nothing tells the operator that.

## Idea

Let a start whose `gate.farm.slots` differs from the running server's count make the server drain once its active runs end, so the next start offers the new count.
Or apply the count live over the pairing.
Until either lands, `lym config gate --set farm.slots` should say that the count takes effect only when the farm server restarts.
Add a test: change the count while a server runs, and the next run sees the new slot count.

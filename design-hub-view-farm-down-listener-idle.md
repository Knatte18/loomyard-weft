# Hub view: says farm down when only the hub's listener is not running

`hub-view-farm-down-listener-idle` · Note · bug, farm

Depends on: [`hub-view-board-cost`](design-hub-view-board-cost.md)

## Seen

The operator (2026-12-15): the view says "farm down" while the farm is up.
`internal/hubview/farm.go` reads up as no error and an empty `State.DownReason` (`internal/farmlisten/state.go`),
which is non-empty whenever the hub has no live listener or the listener holds no connection.
The listener starts only on demand, at the hub's next `lym gate test`, so a hub that ran no gate lately shows down; hubs with no `_bolt/.lym/farm` always do.

## Idea

Tell apart a listener that is not running (idle, starts at the next gate) from a listener that runs and cannot reach the farm, and say "farm down" only for the second.
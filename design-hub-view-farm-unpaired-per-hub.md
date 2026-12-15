# Hub view: farm panel says unpaired for a hub whose machine is paired with another hub

`hub-view-farm-unpaired-per-hub` · Note · bug, farm

Depends on: [`hub-view-board-cost`](design-hub-view-board-cost.md)

## Seen

The operator (2026-12-15): the view says "No farm machine is paired with this hub" though Septim is paired.
The panel (`internal/hubview/templates/farm.html`, `internal/hubview/farm.go`) gets its machines from `gatecli.FarmMachinesOfHub`,
which keeps a machine record only when its `Keys` name this exact hub path.
The one machine record lists only the loomyard and lym-typescript hubs, so every other hub's page (scr, odd, lyt, cs, sbone) says unpaired.
A machine record that fails to read is also skipped in silence and shows as unpaired.

## Idea

List every farm machine of the user, and show a machine that does not hold this hub's key as its own state, naming the pair command for this hub.
Show a record that fails to read as an error, never as unpaired.
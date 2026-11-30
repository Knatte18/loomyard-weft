# Window placement keeps other hubs' windows tiled on a shared desktop

Two hubs on one machine can put terminal windows on the same KDE desktop.
Placement, retile and the regrid after a window closes counted only the windows of the placing hub's own places file.
`apply.js` unmanages every window on the target desktop before it builds the grid,
so a placement or regrid by one hub untiled the other hub's windows there.

## What changes

- `kwinplace.Request` and `kwinplace.RetileRequest` take `OtherBoltDirs`: the Bolt checkouts of the machine's other hubs.
  Placement, retile and regrid read those hubs' places files under the placement lock.
- `PlanInput.OtherHubs` carries those places to the planner.
  `hubWindowsOn` counts a window any of them names, so it takes up room on the target desktop and keeps a zone after the hub's own homed windows.
- `hubWindowIDs` takes the other hubs' places too.
  Retile and regrid then give those windows zones as they stand, and count them toward a home desktop's room.
  Only the hub's own windows are ever moved off their desktop.
- `reedcli` resolves the other hubs from the machine record of hubs (`hubregistry.Live` in the per-user state directory), leaving out its own hub.
  `place-window`, `watch-window` (through `retileFlow`) and `retile` all pass the list on.
  A record that cannot be found or read is logged, and placement goes on with the hub's own windows alone, as before.
- The package docs of `kwinplace` and `reedcli`, and the `retile` verb's help, say which windows count.

## Design decisions

- `kwinplace` stays free of the registry: it takes Bolt checkouts as plain paths and reads their places files itself.
  The reedcli caller does the registry read.
- The other hubs' places are read at each locked query rather than once per request, so an entry another hub wrote during the waits counts.
- A hub that has never started its creel daemon is not in the machine record, so its windows still take no zone.
- A regrid after a window closes still leaves a desktop untouched when no window of the closing hub is left there.
  Another hub's windows on that desktop keep their old grid, with an empty zone where the closed window was.

## Tests

- `TestFlow_Place/AnotherHubsWindowKeepsItsZone`, `TestFlow_Retile/AnotherHubsWindowsKeepTheirZonesAndTakeRoom` and `TestFlow_Regrid/AnotherHubsWindowKeepsItsZoneAfterTheOthers` each seed a second hub's places file.
  They pin that its window gets a zone in the applied grid, and that it takes room from a full home.
- `TestOtherHubBoltDirsIn` pins that the machine record yields every other live hub's Bolt checkout, and that an unreadable record yields none.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace

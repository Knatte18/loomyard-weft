# Window placement keeps other hubs' windows tiled on a shared desktop

Two hubs on one machine can put terminal windows on the same KDE desktop.
Placement, retile and the regrid after a window closes counted only the windows in the acting hub's own places file.
`apply.js` unmanages every window on the target desktop before it builds the grid,
so a placement or regrid by one hub untiled the other hub's windows there.

## What changes

Windows that other hubs on the machine remember now keep a zone in the grid built on a shared desktop.
They also take up room there, so a desktop fills sooner and a new window may go to a later one.

- `kwinplace.Request` and `kwinplace.RetileRequest` take `OtherBoltDirs`, the Bolt checkouts of the machine's other hubs.
- `PlanInput.OtherHubs` carries those hubs' places to the planner, and `hubWindowsOn` counts the windows they name.
- `hubWindowIDs` takes those places too, so retile and regrid give such windows zones as they stand.
  Only the acting hub's own windows are moved off their desktop.
- `reedcli` resolves the other hubs with `hubregistry.Live` over the machine record in the per-user state directory,
  leaving out its own hub.
  `place-window`, `watch-window` and `retile` all pass the list on.
- The package docs of `kwinplace` and `reedcli`, and the `retile` verb's help, say which windows count.

## Design decisions

- `kwinplace` does not read the hub registry: it takes Bolt checkouts as plain paths and reads their places files.
  The registry read is in `reedcli`.
- The other hubs' places are read after the query made under the placement lock, not once per request,
  so an entry another hub writes while a placement waits still counts.
- If the state directory cannot be found, or the machine record cannot be read, a warning is logged
  and only the acting hub's windows count, as before.

## Limits

- A hub whose creel daemon has never recorded it in the machine record is not seen, so its windows take no zone.
- A regrid after a window closes leaves the desktop untouched when the closing hub has no window left to grid there.
  Another hub's windows on it keep their old tiles, with an empty one where the closed window was.

## To check by hand

- Test coverage of the other-hubs wiring into the reed verbs,
  in `placementRequest` (`internal/reedcli/placewindowchild.go`) and `retileFlow` (`internal/reedcli/retile.go`).
  `TestPlacementRequest` and `TestRetileFlow_TellsTheOtherHubs` assert that each passes another hub's Bolt checkout;
  check that this covers the wiring well enough.
- The change's tests do not drive a real KWin session with two hubs.
  Put windows of two hubs on one desktop, then place a window, run `retile` and close a window,
  and see that the other hub's windows stay tiled.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace

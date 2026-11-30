# Window placement keeps other hubs lym windows tiled on a shared desktop

`kwinplace-shared-desktop-hubs` · Task · bug, desktop · draft

Depends on: [`kde-desktop-placement`](design-kde-desktop-placement.md)

## Seen

Code-Review finding F2 of `kde-desktop-placement`, round 1:
only windows of this hub's places entries count, and `apply.js` unmanages every window on the target desktop before it tiles its zones.
So a placement or regrid by one hub untiles another hub's lym windows on a shared desktop.
The run built the per-hub reading; the cross-hub case was left for a new task.

## Idea

Count every hub's lym windows on this machine as lym's own:
`hubWindowsOn` in `planner.go` and `hubWindowIDs` in `retile.go` also match the entries of the other hubs' places files,
read through the machine's hub registry.
No such reader exists in `kwinplace` today, and which registry call lists the hubs' Bolt dirs is unverified.

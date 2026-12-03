# Card 18 — spawn-site-refusals

**Edit:**
- `internal/hubgeom#DobbyStart`
- `internal/creelcli#spawnDaemon`

**Extends:**
- `internal/hubgeom/doc.go`
- `internal/creelcli/doc.go`

**Uses:**
- `internal/areaengine#Proc.IsAreaHub`
- `internal/areaengine#Proc.Self`

**Intent:** D3: dobby and the creel daemon join the hub's one domain because a process inside starts them, so their spawn sites refuse from outside the area of an area hub.

`hubgeom.DobbyStart` wraps the `Spawn` it wires so that a spawn for a hub that `Proc.IsAreaHub` reports as an area hub, from a process `HostProc().Self()` does not find inside that hub's area, refuses naming the way forward: start them from a pane of the hub's server; `EnsureLive` and `ensureOne` report it as they report a spawn failure today.
`DobbyStart`'s refusal is a fail-loud wiring guard in `refusal-spec.md`'s sense: every host verb that would reach it over an area hub is refused first by D7's checks (card 17), so it guards the invariant that no host process spawns into an area hub, and takes no reaching test.
`creelcli.spawnDaemon` refuses the same way before it starts anything.
`spawnDaemon`'s refusal is reached from outside the area only by the two inputs named below, and takes no reaching test.
Each other path to it from outside the area over an area hub is closed first:
the outbound worker's, for a registry-listed area hub, by `hubDirectory.Startable`, which keeps its spawn nil (`internal/creelcli/hubdirectory.go:146-147`) and is pinned by `TestHubDirectory`'s Startable row (`internal/creelcli/hubdirectory_test.go:176`);
the worker builds its geometry through `hubDirectory.Geometry`, never `creelcli.hubGeometry`, and that answers a derived socket and `Startable` answers true for an area hub no area-registry entry lists yet (its area file exists after `lym area init`, before `lym area start`) and when the records cannot be opened, so the refusal is reached there and saves the pointless spawn;
the client paths (`hubClient`, `newGoClient`) by `RootCheck` (card 17).
A daemon started past them would meet `RootCheck` and `GuardPath` (card 17) in the child, since `spawnDaemon` sets the child's directory to the hub.
Bound: the refusal only blocks a host-side start; inside the area both spawn as today.

**ImpactSummary:** Two spawn sites gain one refusal for area hubs from outside; every other hub spawns as before.

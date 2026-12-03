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
`creelcli.spawnDaemon` refuses the same way before it starts anything, so a hub without an area never starts an area hub's creel daemon and its outbound worker retries.
Both are fail-loud wiring guards in `refusal-spec.md`'s sense: every host verb that would reach them over an area hub is refused first by D7's checks (card 17), so they guard the invariant that no host process spawns into an area hub, and take no reaching test.
Bound: the refusal only blocks a host-side start; inside the area both spawn as today.

**ImpactSummary:** Two spawn sites gain one fail-loud refusal for area hubs from outside; every other hub spawns as before.

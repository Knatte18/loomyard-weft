# Remove the closed area and the `lym area` verb

The closed area, one confinement around a hub's tmux server and every process under it, is removed.
It was dropped in favour of confining each agent session, and the code `lym` runs, through `shuttle.tenting`,
so the area is no longer to exist in the code.
`shuttle.tenting` and `lym tenter` are unchanged;
tenting stays off by default and, as the README says, is not supported yet.

## What goes

- `internal/areacli`, `internal/areaengine` and the `lym area` verb.
- The `area` config module with `area.enabled`, the per-machine area file and grant list, and the area registry of hubs.
- Every inside-an-area and over-an-area-hub branch, among them in creel, Slack, reed, GitHub token lookup, Claude
  account launch, process scoping and the landing deploy.
  Those paths now do what a process outside any area did.
- `docs/area-contract.md`, `PATTERN-closed-area` and the area's mentions in the README, `docs/` and the pattern files.
  Research reports under `docs/research/` stay as dated records.

The symlink-free open and dial that creel still needs moves to a new package, `internal/beneath`.
The refusal to start a hub daemon from inside a tent stays, as `hubgeom.RefuseHubDaemonInTent`.

## Design decisions

- **Leftover settings do not break a hub.**
  Run settings for the `area` module are dropped unread, where any other unknown module is refused.
- **The `deploy` stop action leaves the settlement table,** since only `lym area deploy` took it.
  A `deploy@…` entry in `beam.autonomy_cells` is skipped instead of refused, so an old one blocks no config write.
- **`area.enabled` is no longer read.**
  A hub that had it on now starts with no area around it, and nothing takes the area's place by default.

## To check by hand

- Code that only the area used may still be left without a user.
  Helpers were deleted on that ground in several packages, `configengine`, `runproc` and `proc` among them.
  `LYM_STATE_HOME`, which the area set, is still read in `internal/standalonestate`; confirm that it should stay.
- The skip that keeps a leftover `deploy` override from refusing config writes
  (`internal/dobbyengine/autonomycells.go`) also accepts a newly written `deploy@…` entry without a word;
  confirm that this is acceptable.
- `pattern/PATTERN-child-processes.md`, under "Run process owner", has the `EndProcess` bullet run into the end of
  the `EndSubject` line, so it does not render as its own bullet.

## Merge danger

**Door:** two-way
**Blast radius:** `lym`

# Creel across a closed area: socket root, inside test and area registry

This change lays the creel groundwork a hub's closed area rests on, ahead of the area's boot.
Each daemon can now tell a peer inside another hub's area from its own peers, and reaches every hub through records only the host writes.

## What changes

- **New package `internal/areaengine`.**
  It names a hub's area by its hub key, `reedengine.ServerName` of the hub's canonical path.
  It also names the area file `<user config dir>/lym/area-<hub key>.yaml` and the scopes `lym-area-<hub key>.scope` and `lym-area-<hub key>-<pane|run|attach>-<pid>.scope`.
  A scope belongs to a hub only when its whole name has one of those forms.
  - The inside test reads `/proc/<pid>/status` and `/proc/<pid>/cgroup` and nothing else.
    A process is inside a hub's area when `Seccomp_filters` is 1 or more and its cgroup is a scope of that area, read with a trailing ` (deleted)` removed.
  - `ScopeHoldsProcess` reports whether any process still sits in a scope of an area.
- **Creel socket move.**
  Every hub's socket moves from `creel-<shortname>-<h>.sock` directly in the lym temp root to `creel.sock` alone in `<lym temp root>/creel/<shortname>-<h>/`.
  The daemon creates the creel root and the hub's directory 0700 through the new `lymtemp.MkdirPrivate`, and refuses either unless it is a real directory owned by the user.
  `hubgeom.CreelGeometry` derives the new path, and `CreelGeometryAt` builds a geometry from a recorded shortname and socket path without reading any file.
- **Cross-hub-only refusal**, in the same change as the socket move.
  The daemon serves only `deliver` and `confirm` to these peers:
  - a peer the inside test puts in another hub's area (`Options.OtherArea`);
  - a peer whose `/proc` entries cannot be read;
  - a peer whose process exited before the daemon read its request, reaped or not.

  The daemon takes the peer's `SO_PEERPIDFD` beside `SO_PEERCRED` and polls it after every `/proc` read of the peer, the ancestry walk included.
  A pid reused after the sender exits therefore never stands for the sender.
- **Hub directory and area registry (`internal/hubregistry`).**
  - The machine record `hubs.json` and its lock move into `<per-user lym state dir>/hubs/`, beside the new area registry `area-hubs.json` and its lock.
  - An entry now carries the hub's creel socket path and repository name.
  - The API is a `Records` value with `Record`, `RecordArea`, `AreaHubs`, `Find`, `Lookup` and `Live`, plus `HubDir`.
  - `Open` learns from the process's own `/proc` entries whether it runs inside an area.
  - An area hub's entry alone names its shortname, socket path and repository, never its Bolt shortname file or its origin remote.
  - Every reader leaves out, and every writer drops, an area entry whose area file is gone while no scope of its area holds a process.
  - Inside an area every machine-record entry is taken as recorded, since no other hub's files are read there.
  - Outside an area a reader also takes an older binary's `<state dir>/hubs.json` for hubs the new record lacks.
- **Daemon wiring (`internal/creelcli`).**
  - Each daemon records its shortname, socket path and repository name, except inside an area, where the hub directory is read-only.
  - Inside an area a client or daemon takes its own hub's socket path and shortname from its area-registry entry, and every other hub's from the records.
  - Outside an area an area hub's geometry and repository come from its area-registry entry.
  - `HubDirectory.Startable` stops the outbound worker from starting another hub's daemon inside an area, and an area hub's daemon outside one.
    The worker retries until that hub's own daemon answers.
- **PATTERN backgrounds.**
  `PATTERN-agent-addressing`'s Across hubs rule now says an area hub's repository name comes from its area-registry entry, never its origin remote.
  `PATTERN-lym-files`' creel socket sentence names `creel/<shortname>-<h>/creel.sock`.

## Design decisions

- **A bounded lock wait for the old placement.**
  After a deploy, a new client finds no socket at the new path while the old daemon still listens at the old path.
  The old daemon also holds the hub's single-instance lock until its binary-replaced poll, so a new daemon would lose the start and the client would give up.
  `Run` therefore waits up to `PlacementLockWait`, two poll intervals, for a held lock while no daemon answers on its own socket.
  It adds no lock.
  A daemon that finds another answering on its socket still returns `ErrDaemonRunning` at once.
- **A kernel before Linux 6.5 skips the liveness poll.**
  Such a kernel hands out no `SO_PEERPIDFD` (`ENOPROTOOPT`), so the daemon skips the poll there rather than refuse every local verb.
- **The supervisor-side writers are not wired.**
  The registry writer `RecordArea` and the area file path exist, but `lym area start` and `lym area init`, their only callers, belong to the area's core change.
  The host verbs that refuse over an area hub, and `lym machine start` skipping area hubs, belong there too.
  `Live` marks an area hub's entry with `Area` so those callers can tell it apart.
- **Ambiguous scope names.**
  `ParseScope` reads a name that fits both a supervisor scope and a kind scope of a shorter key as the kind scope.
  The refusal itself never parses a key: it matches the peer's scope against the daemon's own key with `IsScopeOf`.
- **Tests at lower tiers than a booted area.**
  No area boots before the core change lands, so the behaviours are pinned below `tier2`.
  - The inside test and the scope check run at `tier0` over a fake `/proc` tree of recorded file formats, held to the real `/proc/self` by a contract test.
  - The refusal runs through `Options.OtherArea`.
  - The exited-sender refusal runs at `tier1`: a helper process connects, hands the connection over and exits, reaped and unreaped, and the parent writes the request.
  - The old-placement handover runs at `tier0` with two in-process daemons sharing one lock.
  The `tier2` acceptance criteria that need a real area stay with the core change.

## Merge danger

**Door:** one-way
**Blast radius:** creel

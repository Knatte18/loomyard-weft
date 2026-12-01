# creel across an area: the creel root, the inside test, the area registry and the hub directory

`area-creel-identity` · Task · feature, creel, cwd, pattern · running · Code-Burler-Review

Decision record: [Sketch](decision-area-creel-identity.md)

Builds D8 of P7's decision record whole, with the pieces of D3 and D6 it rests on.
It lands before the area's boot (D14 step 2).

## Builds

- D8: every hub's creel socket moves from `creel-<shortname>-<h>.sock` in the lym temp root
  to `creel.sock` alone in `<host lym temp root>/creel/<shortname>-<h>/` (`hubgeom.CreelGeometry`, `creelengine.SocketName`).
  The creel root and each hub's directory are created 0700 and refused unless they are real directories the user owns.
- D8: the daemon keeps resolving its peer from `SO_PEERCRED` (`peerPID` in `internal/creelengine/peer_linux.go`)
  and adds the peer's `SO_PEERPIDFD`;
  after its `/proc` reads it takes the peer as gone when the pidfd polls `POLLIN` or `POLLHUP`.
- D8: within a hub, senders resolve as today.
  Every daemon serves only `deliver` and `confirm` to a peer inside another hub's area by D3's inside test,
  or whose process is gone or unreadable.
- D8: each daemon writes its shortname, creel socket path and repository name into its machine-record entry;
  an in-area daemon skips its own record write.
- D8: the area registry `area-hubs.json` with its lock in the hub directory, its reader, and the writer `lym area start` calls.
  `hubregistry.Lookup`, the confirm's geometry and `RepositoryName` read an area hub's registry entry,
  never its Bolt shortname file or its prime's `.git/config`.
  Inside an area, every hub's path, shortname, repository name and socket path come from host-written records alone.
- D8 with D2: every registry reader and writer drops a hub's entry once its area file is gone and no scope of its area holds a process.
- D8: inside an area the outbound worker starts no other hub's daemon;
  a hub without an area never starts an area hub's daemon.
- D8: the socket move and the inside-test refusal land in one change.
  A daemon of an older binary binds at the old path, and it exits on its binary-replaced poll after a deploy.
- D3: the inside test: a seccomp filter in `/proc/<pid>/status` plus a cgroup naming a scope of the hub's area,
  by the whole-name forms `lym-area-<hub key>.scope` and `lym-area-<hub key>-<pane|run|attach>-<pid>.scope`,
  matched after removing a trailing ` (deleted)`.
  It reads no supervisor record.
- D6: the hub directory `<per-user lym state dir>/hubs/`, holding the machine record, its lock, the area registry and its lock, and nothing else.
  A reader inside an area takes the shared lock on a read-only descriptor.
  Every lym binary reads and writes the machine record only there;
  a reader outside an area also takes the entries the new record lacks from the old `hubs.json`.
- D17: `PATTERN-agent-addressing`'s Across hubs rule gains the area-registry repository rule,
  and `PATTERN-lym-files`' creel socket sentence moves to `creel/<shortname>-<h>/creel.sock`.

## Exports

`areaengine`'s hub key (`reedengine.ServerName` of the canonical hub path), area file path, scope-name builder and parser, and inside test;
`hubregistry`'s area-registry entry, reader and writer, and the hub-directory path helper.

## Packages

- internal/creelengine
- internal/hubregistry
- internal/creelcli
- internal/areaengine (new)
- internal/hubgeom
- internal/lymdirs
- internal/machinecli
- internal/slackcli
- pattern

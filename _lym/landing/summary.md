# creel across an area: socket root, inside test, area registry

Every hub's creel socket moves, a new `internal/areaengine` package tells whether a process runs inside a hub's closed area, and the machine record of hubs moves into a hub directory beside a new area registry.
No area runs yet, so the daemon's refusal and the new record placement are in place before any area needs them.
Nothing here starts an area; nothing here changes how a hub without an area behaves, except where its socket and machine record sit.

## What changes

- **Socket placement.**
  The creel socket moves from `creel-<shortname>-<h>.sock` in the lym temp root to `creel.sock` alone in `<lym temp root>/creel/<shortname>-<h>/`.
  `hubgeom.CreelSocketPath` builds the path, and `hubgeom.MakeCreelSocketDir` creates the creel root and the hub's directory 0700.
  Both are refused unless they are real directories of the user, through the new `lymtemp.MkdirPrivate`, which applies the check the lym root gets.
  One granted root then covers every hub's socket, including hubs added later.
- **Inside test (`areaengine`).**
  It exports the hub key (`reedengine.ServerName` of the canonical hub path), the area file path, a scope-name builder and parser, and the inside test.
  A process is inside a hub's area when `Seccomp_filters` in `/proc/<pid>/status` is 1 or more and its `/proc/<pid>/cgroup` names a scope of that hub's area.
  A scope matches only by its whole name, `lym-area-<hub key>.scope` or `lym-area-<hub key>-<pane|run|attach>-<pid>.scope`, after a trailing ` (deleted)` is removed.
  A hub whose key another hub's key extends never counts the other's scope.
  The test reads no supervisor record.
- **Peer checks in `creelengine`.**
  The daemon still resolves its peer from `SO_PEERCRED` and now also takes `SO_PEERPIDFD`.
  After its `/proc` reads it takes the peer as gone when the pidfd polls `POLLIN` or `POLLHUP`, so a reused pid never stands for an exited sender.
  A kernel that hands out no pidfd skips the poll.
  A peer inside another hub's area, or whose process is gone or unreadable, is served `deliver` and `confirm` only, and every other verb is refused.
  Senders within a hub resolve as before.
- **Hub directory and area registry (`hubregistry`).**
  The machine record `hubs.json`, its lock, the area registry `area-hubs.json` and its lock move into `<per-user lym state dir>/hubs/`, which holds nothing else.
  A reader inside an area takes the shared lock on a read-only descriptor.
  A reader outside an area also takes the entries the new record lacks from an old `<state dir>/hubs.json`, for daemons of older binaries.
  An in-area daemon skips its own machine-record write.
  Each daemon writes its shortname, socket path and repository name into its entry.
- **Area hubs.**
  A hub the area registry lists is an area hub.
  `hubregistry.Lookup`, the confirm's geometry and `RepositoryName` read its registry entry, never its Bolt shortname file or its prime's `.git/config`.
  Inside an area every hub's path, shortname, repository and socket path come from host-written records alone.
  Every reader and writer drops a hub's entry once its area file is gone and no scope of its area holds a process; until then the registry keeps the entry.
  No host verb refuses a hub with a kept entry yet, and no refusal names `lym area stop`; that refusal is not built here.
  The registry writer is exported for `lym area start`; no verb calls it yet.
- **Outbound worker.**
  The worker starts a receiving hub's daemon only when the hub directory reports it startable.
  Inside an area it never starts another hub's daemon, and outside one it never starts an area hub's; it retries meanwhile.
- **Callers.**
  `creelcli`, `machinecli`, `slackcli` and `reedcli` take their geometry and hub lookups through the new placement and records.
- **Docs.**
  `PATTERN-agent-addressing`'s Across hubs rule gains that an area hub's repository name comes from its area-registry entry, never its origin remote.
  `PATTERN-lym-files`' creel socket sentence moves to `creel/<shortname>-<h>/creel.sock`.
  `docs/overview.md` lists the new package and the changed `hubregistry` role.

## Design decisions

- The socket move and the inside-test refusal land together, so no daemon binds under the creel root without the refusal.
  A daemon of an older binary binds the old path, which an area is never granted.
- After a deploy a new client finds no socket under the creel root and starts a daemon while the old one still listens.
  The old one exits on its binary-replaced poll, so a hub has two daemons for at most one poll.
  A daemon that finds the hub lock held while nothing answers on its own socket waits up to `PlacementLockWait` (two polls) for the lock instead of failing the start.
  No new lock is added.
- Trust between hubs is unchanged: every hub is reachable, and authority goes only to the orchs of hubs `creel.trusted_hubs` lists.
  An area hub's confirm proves only that mail came from inside that area, under the repository its area file names.
- `areaengine` reads no area file's content and starts no area; it only names areas and reads `/proc`.

## To check by hand

- The tests that need a booted area, a Landlock ABI 9 kernel or a real attach client were not run against a real area, which does not exist yet.
  The refusal of an orphaned attach-client command, of a survivor of a killed supervisor and of a sender that exited with its scope removed
  rests on `/proc` and cgroup fixtures and on a helper-process pidfd test.
- `SO_PEERPIDFD` needs Linux 6.5.
  That it hands out a process pidfd that polls on exit, and that a removed scope's cgroup path gains ` (deleted)`, was read from documentation, not measured on the target kernel.
- The host-side refusal naming `lym area stop` for a hub whose area file is gone while a scope of its area still holds a process is not built.
  Only the registry's keeping and later dropping of the entry is.
- Check the deploy overlap by hand: with a daemon of the old binary running, a new client starts the new daemon, and one daemon answers after the old one's poll.

## Merge danger

**Door:** one-way
**Blast radius:** creel

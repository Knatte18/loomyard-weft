# Closed area: Landlock ABI 9 supervisor, ruleset and in-area engines

Adds `lym area`, an opt-in closed area per hub.
With an area on, every agent keeps bypass permissions but cannot act outside the hub:
it cannot reach the session bus (and so `systemd-run --user`), another hub's tmux socket, a host secret, or a path that persists code outside the area.
Both exposures hold today with no area.
Network egress over TCP and UDP and the user's pseudo-terminals stay open; the README states that and every other non-claim.
With the area off, everything works as before.
With it on, nothing starts when the area cannot.

## What changes

- **Mechanism** (`internal/areaengine`, `internal/areacli`, wired as `lym area` in `cmd/lym`).
  A hub's area is one Landlock ABI 9 domain around its tmux server and everything under it.
  `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` makes the socket grants the connect barrier.
  The grants are the supervisor's socket, the creel root and the area file's `connect` entries.
  The bus, the system bus, the SSH agent and other hubs' tmux sockets are granted nowhere.
  A static seccomp filter refuses foreign-ABI calls and `clone3`, so no area process can leave its cgroup scope; it decides no connect.
- **Area file.**
  `~/.config/lym/area-<hub key>.yaml` turns the area on.
  Only `areaengine` reads it, from outside the area.
  `lym area init` writes it in full; the start refuses a write grant on, under or above any host-side input, local-directory plugin marketplaces included.
- **Supervisor.**
  `lym area start` checks the kernel and refuses below ABI 9, with no fallback barrier.
  It also refuses while a host-side tmux server, creel daemon or lym process of the hub runs, or a scope of the area still holds a process.
  It spawns `lym area supervise`, a child subreaper in its own scope, which starts the one launcher `lym area exec`.
  The launcher sets `no_new_privs`, then applies the ruleset with `LANDLOCK_RESTRICT_SELF_TSYNC`, then the filter with `SECCOMP_FILTER_FLAG_TSYNC`.
  Every process of the area descends from it, with an allow-list environment, so no host variable reaches a pane.
  `lym area stop` ends the hub whether the supervisor lives or not.
  `lym area show` lists every grant with its source.
- **Per-hub area root.**
  `internal/lymtemp` owns `lyma-<uid>-<hash>`, created 0700 and refused unless it is a real directory owned by the user.
  `TMPDIR`, `GOTMPDIR`, `TMUX_TMPDIR`, `GOCACHE` and `GOMODCACHE` point under it.
- **Attach.**
  `lym reed attach` of an area hub reads no hub config before it restricts itself, asks the supervisor's `boot` verb, and runs the tmux client in an attach scope under the same ruleset and filter.
  It refuses while `dev.tty.legacy_tiocsti` is not `0`, and from a shell that carries a seccomp filter.
- **Host-side refusal.**
  Every `lym` verb run outside the area refuses over an area hub, at the first root pre-run step and at every hub selection.
  Exempt are `lym area`, `lym reed attach`, the supervisor's relay, creel's cross-hub `deliver` and `confirm`, and version and help.
  A cwd under any area root refuses for every verb.
  Machine walks skip area hubs with a notice.
  Host-side processes that touch an area hub open paths with `openat2` and `RESOLVE_NO_SYMLINKS`.
  The dobby and creel spawn sites refuse from outside.
- **Memory caps without the bus.**
  `proc.CapProcessMemory`, `proc.RunMemoryCapped` and `proc.RunScopedVia` ask the supervisor's `cap-memory` and `kill-scope` verbs inside an area.
  The supervisor admits only a pid that descends from it and carries a seccomp filter, in a pane or run scope.
- **Engine config.**
  Inside an area `claudeengine` and `codexengine` use config directories under `<hub>/.lym/area/`, never the operator's.
- **GitHub token.**
  `githubclient` reads only the area's token file, and git's HTTPS credential comes from `lym area git-credential` through the area's environment.
- **Slack relay.**
  The supervisor starts and ends the relay as its host-side child through the `slack-relay` verb.
  Tokens stay outside the area; setup and channel maps live in the area state directory, and `lym area slack-setup` writes the setup from a host shell.
  Presence and relay status reach in-area code only through verbs.
- **Land.**
  Inside an area the Land row skips `landing.deploy` with a notice naming the hand route: a host-shell deploy from a clone outside the hub.
- **Docs.**
  `README.md` states the bypass-permission stance, the Linux 7.1 floor, the claim, each non-claim and the host-side rules.
  `docs/overview.md`, the new packages' `doc.go` files, the glossary's `area` entry and the pattern backgrounds that the area changes are updated.
  `PATTERN.md` gains the index line for `PATTERN-closed-area`; its background file is not part of this change.

Issue #354 (refuse a tmux server outside the area's domain) is only partly met, so this change closes neither it nor #355.
`lym area start` refuses when the hub's tmux server answers on the host socket, and `boot` only starts the server under the supervisor.
No marker option or self-check verb is added, and `reed attach`, window open and strand spawn do not check that the server is the area's.
The per-role nested rulesets of #355 are not built.

## Design decisions

- One domain per hub, no supervisor in the connect path: the kernel refuses an ungranted pathname connect at lookup, whatever call asked.
- The area grants the creel root, where each hub's creel socket already sits in its own directory, so hubs added later need no area restart.
- The ruleset handles only ABI 9 rights, so the area behaves the same on every kernel from ABI 9.
- `clone3` is refused whole because seccomp cannot read its argument struct; glibc and Go fall back to `clone`.
- The inside test reads no record: a seccomp filter plus a cgroup path naming a scope of the hub's area.

## Check by hand

- Landlock ABI 9 has never run here: Neve's kernel reports ABI 8, so the tests that need ABI 9 skip, naming the missing ABI.
  Run `lym area start` on a Linux 7.1 or later kernel and confirm a pane's connect to the session bus fails with `EACCES`.
- The creel daemon's spawn refusal.
  `spawnDaemon` refuses an area hub from outside through `hubgeom.RefuseSpawnOutsideArea` (`internal/creelcli/spawn.go`),
  and `hubGeometry` consults the area registry for a hub outside an area.
  The outbound worker builds its geometry through `hubDirectory.Geometry` (`internal/creelcli/hubdirectory.go`) instead,
  so an area hub that no registry entry lists yet may reach it unrefused.
  Check that the refusal covers that input.
- `4ab0f8a67` shortened the supervisor's socket path, which was too long for `bind` under a long temp path,
  and made the memory-cap tests of `internal/proc` and the `RunAlone` memory-cap test of `internal/testcover` independent of the test runner's settings.
  Run `internal/areaengine`, `internal/proc` and `internal/testcover` on a machine whose temp path and memory limits differ.
- An area process can open any pseudo-terminal of the user; the README states it as a non-claim.

## Merge danger

The change edits the root pre-run of every `lym` verb (`cmd/lym/main.go`, `internal/cliwire/toldguard.go`, `internal/lymcwd/lymcwd.go`).
It also edits the memory-cap, relay and engine-config paths of `proc`, `slackengine`, `slackcli`, `claudeengine`, `codexengine`,
`githubclient`, `creelcli`, `hubgeom` and `machinecli`.
Behaviour with the area off is meant to be unchanged; a regression would land there, on every hub.

**Door:** two-way
**Blast radius:** lym

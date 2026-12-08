# Closed area: confine through tenter, keep the grant list off the hub

The closed area's confinement kernel lives in the tenter module.
lym had no confinement of its own and refused every area start.
This change pins tenter v0.1.0 in `go.mod`, imported as `github.com/Knatte18/tenter/tenter`, and wires the area to it.
lym now builds the area's whole grant list as tenter's rules,
and the area's launcher and every attach client restrict themselves to those rules with `tenter.Restrict`.
tenter grants nothing of its own, so the list holds every path the area reaches.
The grants tenter once shipped as defaults are lym's own: `/dev/tty`, the git and ssh read grants, and `/proc`, `/sys`, `/dev` and `/run`.

The area's grant list also moves out of the hub.
It was the hub-wide config key `area.grants`, in a file every area session may write,
so a session inside could add a read, exec or connect grant that the next start handed on.
Only a write grant that reached a host input was refused.
The list now lives in `area-<hub key>.grants.yaml`, beside the area file in the user's lym config directory, which no area reaches.
Only `lym config area` from a host shell writes it.

## What changes

- **Rules for tenter.**
  `areaengine.Ruleset` builds the rules from the geometry, whose path grants come from the grant list, and the area file.
  It names each path's access by tenter's access names through `tenter.GrantAccess` and `tenter.RulesFromPathGrants`,
  so lym holds no Landlock right.
  The rules come in a fixed order:
  - read on the system directories, then on the hub directory, the token directory and the Slack directory;
  - the area file's read and execute rows;
  - write and execute on the hub root, the area root, the area's Go caches and the Claude account directory,
    then the area file's write rows;
  - write on the hub's creel socket directory;
  - the terminal devices;
  - connect on the supervisor's socket and the ssh agent's socket, then the area file's connect rows;
  - the grant list's path grants.

  `AttachRuleset` adds connect on the tmux socket directory for an attach client.
- **Restriction.**
  The supervisor logs the kernel's Landlock ABI and every rule, and sends the rules to the launcher ahead of the hub root.
  The launcher calls `tenter.Restrict` before it serves a start request.
  The attach-scope answer carries the attach rules,
  and the attach client restricts itself after it enters its scope and before it becomes the tmux client.
- **The start refusal is lifted.**
  `areaengine.CheckConfinement` is gone.
  `lym area start` checks the kernel with `tenter.CheckKernel(tenter.LandlockABI())` where that refusal stood.
  The hub refusals name their earlier ways forward again:
  - the hub's own server, `lym s`, `lym beam start` or `lym reed attach`, for a verb over an area hub from outside;
  - `lym beam start` then `lym reed attach` for a server boot;
  - a pane of the hub's server for a daemon spawn;
  - `lym area init` for a hub whose `area.enabled` is on with no area file.

  The help of `lym area start`, `lym area show` and `lym beam start` no longer says a start refuses.
- **`lym area show`** prints the path grants, the hubs outside the creel root,
  and the contract of the rules through `tenter.ContractOf`.
  When the kernel cannot confine, it also prints `kernel_refusal`.
- **The grant list file.**
  `areaengine.LoadGrants` and `ParseGrants` read the file, and `WriteGrantsFile` writes it.
  lym's defaults moved from the area module's template into the embedded `grants.yaml`.
  The file adds or replaces grants by name, and the grant check runs on the merged list, naming the grant and the file.
  `lym area start`, the supervisor and `lym area show` read the list from this file alone.
  The file is a host input of the start's write check, so no grant may give the area write on it.
- **`lym config area`** accepts `--set grants.<name>.<key>=<value>` and `--unset grants.<name>` from a host shell over any hub.
  It finds the hub as `lym area init` does, sharing its refusal outside a worktree's anchored directory.
  It writes only what the operator set, and refuses inside every area.
  It also refuses a grants write mixed with another key or flag, an unknown grant key, and a list the grant check refuses;
  a refused write leaves the file as it was.
- **`area.grants` is retired.**
  It is a retired key of the area module's spec, closed to the local layer with a way forward naming the new verb.
  A hub file that still holds it loads with the usual unknown-key warning, and no start reads it.
- **Tests:**
  - `TestRuleset` pins the rules of a fixed geometry, and `TestGrants` the grant list file's load and refusals;
  - `TestAreaCLI` sets a grant from a host shell, shows that `lym area show` takes it and ignores one in the hub's `area.yaml`,
    and pins that a refused grant write leaves the file unchanged;
  - `TestArea`, the integration test that boots a real area, is restored from before 662f724f2,
    with a probe helper that reports the errno of each operation a pane attempts.
    It covers the deploy flow and its record, the Slack relay as the supervisor's child, the cap-memory and kill-scope refusals,
    host exits that take no command, and the attach scope.
- **Docs:** the package docs of `areaengine`, `areacli` and `hubgeom`, `docs/overview.md`, `docs/area-contract.md`,
  the README's area paragraph, `PATTERN-closed-area` and `PATTERN-config-layers` describe the wiring and the grant list's new home.

## Design decisions

- **The hub's `area.grants` is retired, not moved.**
  A move table would copy into the trusted file values that agents inside the area could have written, which defeats the move.
  The operator sets any extra grant again with `lym config area` from a host shell.
- **The grant list file is `area-<hub key>.grants.yaml` beside the area file.**
  It is a file of its own, so the area file's schema and `lym area init` stay as they are.
  An absent file means lym's defaults.
- **Access by name only.**
  With no Landlock right in lym, two derived rows grant more than lym's removed ruleset gave:
  - in the hub's creel socket directory the removed ruleset allowed only make-socket and remove-file;
    tenter's `write` grants every Landlock right but execute and connect,
    so the area may now read and list the directory, read, write and truncate its files, send device ioctls there,
    rename and remove entries, and make any regular file, directory, symbolic link, fifo, character or block device there;
  - `/dev/ptmx` takes `write` and `ioctl`, which on a single file adds read and truncate.

  tenter v0.1.0 has no access name narrower than `write` for a directory, and moving to a newer tenter is a change of its own.
  `CheckWrites` already treats the creel directory as the area's own, and a device grant names no file a host program reads.
  Narrowing the creel directory rule to sockets is left as follow-up work.
- **Session narrowing stays out.**
  662f724f2 removed the per-pair narrowing, `lym area session` and the supervisor's `rules` verb, and kept no part of them.
  This change wires only what that commit kept.
  `hubgeom.NarrowedSession` and the daemon refusal that reads `LYM_AREA_NARROWED` stay as they are.
- **The attach client's extra connect rule is built by the supervisor**, through `AttachRuleset`.
  The client so applies exactly the rules it is answered.
- **The symlink-free open family stays lym's.**
  `OpenBeneath` and its relatives keep their callers, and lym does not use tenter's copies.
- **tenter v0.1.0 only.**
  This change writes no network or environment policy.
  It never reads `tenter.Version`, which still reads `0.0.0-dev` at that tag.

## To check by hand

- `TestArea` needs a kernel tenter can confine with (Landlock ABI 9, Linux 7.1 or later), tmux and the user bus;
  it skips elsewhere.
  Run it once on such a machine before trusting the area on a live hub.
- `TestArea`'s probe keeps the old errno expectations under the restriction:
  - `EACCES` for a datagram send, an unlink and a bind;
  - `EPERM` for an abstract socket connect;
  - `ENOSYS` for `clone3` and a foreign ABI.

  tenter's source backs the last two.
  The first two are carried over from the removed ruleset and are confirmed only by that run.
- The creel directory rule (`internal/areaengine/ruleset.go`, the `geom.HubCreelDir` row) is wider than the intent in its comment,
  which names only the daemon's socket.
  Confirm the width stated under Design decisions is acceptable until it is narrowed.

## Merge danger

**Door:** one-way
**Blast radius:** area

# A closed area for lym: one Landlock ABI 9 domain per hub, its supervisor outside

## Goal

Give a hub an area the operator turns on, in which every agent keeps bypass permissions
and cannot act outside the hub, bar over TCP and UDP and through the user's pseudo-terminals (D16),
read a secret outside it, or persist code that later runs outside it.
Two exposures hold today with no area:
an agent reaches `/run/user/<uid>/bus` and through it `systemd-run --user`, which starts any process outside lym's tree,
and it types into another hub's tmux panes through their sockets.
The area closes both with Landlock ABI 9, whose `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` restricts connects to pathname Unix sockets by path
(`docs/research/platform/landlock-abi9-kernel-2026-11-30.md`, `42dbd22ee`).
This record replaces the Sketch `sandbox-closed-area-build`, stored on P7 `closed-area`, which built the area on ABI 8.
The area keeps the strand pane memory cap of `10ae7e112`, whose scope is made over the session bus the area refuses.
With the area off, everything works as it does today; with it on, nothing starts when the area cannot.

## Scope

In:

- The area's mechanism, kernel check, boot, socket grants, Landlock ruleset and per-hub roots (D1 to D6).
- What changes for host-side lym, creel and its socket placement, the memory caps, engine config directories, the GitHub token and the Slack relay (D7 to D12).
- The host exits the supervisor serves (D13), the build order with its stops (D14), the kernel floor with no fallback (D15), the docs (D16)
  and the PATTERN backgrounds the area changes (D17).

Out:

- Any barrier for a kernel below Landlock ABI 9: no seccomp connect filter, no AppArmor profile (D15).
- The shellguard PreToolUse rows for the bus commands and other hubs' tmux servers, built by `2ed54e596`; they are guardrails, and the area relies on none of them.
- Claude Code deny rules in shuttle's settings as a second line.
- Network egress control, and every other non-claim D16 lists.
- Changing P7's entries on the board (Open risks).

## Decisions

### D1 — One Landlock ABI 9 domain per hub, no supervisor in the connect path

The area is the hub's tmux server and every process under it, restricted by one Landlock ruleset (D6) whose socket grants (D5) are its connect barrier,
plus the static seccomp filter of D4, which decides no connect.
No `bwrap`, user namespace, AppArmor profile, seccomp listener or root step is part of it.
New packages `internal/areaengine` (new) and `internal/areacli` (new) own it, wired as `lym area` in `cmd/lym/main.go`.
Rationale: with ABI 9 the kernel refuses a connect to an ungranted pathname socket at path lookup, whatever system call asked, so no process outside the area needs to decide connects
(the study's section "What the right does", read from the v7.1 and v7.3 sources).

### D2 — Off by default; a per-hub area file outside the hub turns it on

- A hub's area is on when its area file `~/.config/lym/area-<hub key>.yaml` exists, `<hub key>` being `reedengine.ServerName` of the hub's canonical path.
  A hub is an area hub while its area is on or any scope of its area (D3) holds a process, whether or not its area file still exists.
  D7, D3's spawn-site refusals and the area registry (D8) treat it so,
  and a refusal over a hub whose area file is gone names the way forward `lym area stop`.
- It holds `read`, `write` and `exec` path lists, the `connect` list of socket grants (D5), an optional `tmux` path,
  the hub's `shortname` and `repository` (D8), and `deploy` and `deploy_branch` (D13).
  It has no barrier key.
- Only `internal/areaengine` (new) reads it, from outside the area; it is no `configengine` module, and no hub layer holds an area setting.
- `lym area init` writes it in full the first time:
  the hub's `shortname` (D8), `deploy_branch` as `main`, and the read, exec and write lists D6 defines,
  that is the system directories, the Go toolchain, each engine's launcher and installed releases (D6), the installed `lym`'s install directory,
  the git config and the machine record,
  and on its `read` list every local directory outside the hub that a Claude Code plugin marketplace of the operator's names (D10).
  It writes no `/tmp`, Go-cache or `~/.claude` row.
- The start refuses when any write grant, the file's `write` list and the derived ones alike
  (the hub root, the area root, the area's Go caches and the hub's creel socket directory of D5 and D6),
  lies on, under or above a host-side input, or on or above `$HOME` itself.
  The host-side inputs are, by rule, every read or execute grant D6 makes outside the hub, every directory on the supervisor's `PATH`,
  every dot-entry of `$HOME`, every hub root the machine record and the area registry list other than this hub's own,
  and every host-side path a decision names;
  D6's own grants on `/dev/null`, `/dev/pts` and `/dev/ptmx` and the hub's own creel socket directory under the creel root (D5, D8) are the exceptions.
  Examples are the area file and token directory (D11), the hub directory holding the machine record and area registry (D6, D8), the area state directory (D3),
  the host lym temp root with its creel root (D5), the user's tmux directory `/tmp/tmux-<uid>`, every other hub's area root (D6),
  `~/.claude`, `~/.codex`, `~/.gitconfig`, `~/.config/git`, `~/.config/autostart`, `~/.config/systemd`, `~/.local/bin` and the shell-startup files,
  the installed `lym`'s install directory, each engine's launcher and installed releases, the Go toolchain, the host's Go build and module caches,
  and every local-directory marketplace path and install location the operator's engine configs name,
  such as the `directory` sources of `~/.claude/plugins/known_marketplaces.json`.
- `lym area init` and `lym area start` read those configs, and a hub holding such a path is refused with the way forward:
  point the marketplace at a clone outside every area hub.

Bound: an agent cannot turn the area off or widen it, since every hub layer is writable inside and none of those inputs is.
A `write` row on any other directory makes it writable by every agent of the hub,
and code a host program runs from there is outside the area's claim (D16).
Rationale: a setting in a hub layer would let an agent disable its own area at the next start.

### D3 — Kernel check, boot, lifetime and the inside test

- The area state directory, `<per-user lym state dir>/area/<hub key>/`, holds the supervisor record, the supervisor's socket,
  the relay's files (D12) and the deploy clone (D13), and nothing the area writes.
  The record holds the supervisor's pid, the area's scope, every scope the supervisor made for the area (D6, D9) and every attach client it serves (D6).
- `lym area start`, from a host shell, checks the kernel and the file and, with no live supervisor, spawns a detached `lym area supervise`,
  moved into its own transient scope `lym-area-<hub key>.scope`, made over the session bus as the pane cap's scope is; a scope that cannot be made refuses the start.
- The kernel check asks `landlock_create_ruleset` with `LANDLOCK_CREATE_RULESET_VERSION` for the ABI and refuses, naming what is missing:
  Landlock disabled, or an ABI below 9, with the way forward to boot a kernel of Linux 7.1 or later.
  It also refuses a file failing D2.
  With a live supervisor and no server, `lym area start` asks the supervisor's `boot` verb instead.
  With no live supervisor while a scope of the area still holds a process, it refuses, naming the way forward: `lym area stop`, then `lym area start`,
  since a new supervisor would start a second domain beside the old tree and be no ancestor of it (D9).
  Before it spawns the supervisor, it also refuses while the hub has a host-side process outside the area's scopes:
  a tmux server answering on the host socket `/tmp/tmux-<uid>/<hub key>`, found by the socket's `SO_PEERCRED`,
  a creel daemon holding the hub's `daemon.lock`, found as the lock's holder,
  or a host lym process of the hub: any process other than the caller and its ancestors whose canonical cwd lies under the hub root
  and whose running binary, opened through `/proc/<pid>/exe`, carries Go build info naming the main package `github.com/Knatte18/loomyard/cmd/lym`,
  the test `tools/deploy` uses to tell a lym from a foreign program of the same name (`lymMainPackage`).
  The link opens the running binary whatever path it ran from and whether or not that path still holds it (proc_pid_exe(5)).
  It finds those by scanning `/proc` as well as through the hub's `runproc` records (dobby, a run, the relay).
  So it finds a dobby still running a binary that a deploy replaced by rename (`installBinary` in `tools/deploy/main.go`),
  a dobby started from a worktree build, since every spawned lym is named by `selfexec.LymBinary` after the running binary,
  and the reed watchdog, which `internal/reedengine/spawnwatchdog.go` starts with its cwd at the hub and registers in no `runproc` record;
  dobby and the relay start with their cwd at the hub too (`internal/dobbyengine/start.go`, `internal/slackengine/start.go`).
  The records lie in the hub, which agents write, so a pid counts only through its cwd and its running binary, which the kernel reports and no record can forge.
  The refusal names the way forward: `lym area stop`, then `lym area start`, from a host shell.
  Before it spawns the supervisor, it creates the creel root and the hub's own creel socket directory (D5, D8) when they are missing,
  and removes any socket left in the hub's directory, so the area starts with that directory empty and no host daemon's socket in it.
- Every host-side caller of a supervisor verb, `lym area start` and `lym reed attach` among them,
  checks that the `SO_PEERCRED` pid of the socket's peer is the record's pid before it sends anything, and refuses otherwise.
  `lym area stop` sends the supervisor no verb, so it works whether the supervisor is alive or dead.
- `lym area supervise` sets itself as child subreaper, writes the record, opens its socket and verbs (D9, D12, D13),
  starts the hub's one launcher, `lym area exec`, over an inherited socket pair, and boots the server.
  It starts the launcher with the area's environment, built before the exec as stated below, never with its own,
  and the launcher gives that environment to every process it starts.
  The launcher lives as long as the supervisor and starts every process the supervisor asks for as its own child,
  so every process of the area descends from its one restriction.
  A launcher that exits fails every later `boot`, whose refusal names the way forward: `lym area stop`, then `lym area start`, from a host shell.
- `boot` asks the launcher to start tmux when no server runs, and does nothing otherwise.
  Given a worktree whose canonical parent is the hub root, never a deeper path,
  it then has the launcher boot that worktree's session and its watchdog, as the host-side attach does today,
  and does nothing when the session answers.
  `boot` never restricts a new child, so a server booted again while dobby or creel survive shares their domain.
  It starts the server with `update-environment` set empty (D6).
  The supervisor builds the argv from `PATH` or the file's `tmux`, never from hub config, with the socket path host-side attach derives (D6);
  the hub's `tmux_conf` and `shell` apply inside the server only.
  The supervisor builds the area's environment, which the launcher, the server and every session and watchdog `boot` starts hold,
  from an allow list, never from its own environment, which the host shell that ran `lym area start` gave it:
  it keeps only `PATH`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `TERM`, `COLORTERM`, `LANG`, `LC_*`, `TZ` and lym's own `LYM_*` variables,
  which carry log, trace, test, tmux-config and binary-path settings and no credential, and which the env module may not set (`internal/envconfig/config.go`).
  Among those it drops `LYM_LOG_FILE`, a host path, as the watchdog spawn does (`internal/reedengine/spawnwatchdog.go`),
  and the trace, strand, parent and run-process marks with `stripTraceID` and `stripIdentityEnv` (`internal/reedengine/lifecycle.go`).
  So no bus variable reaches the launcher or the server, and `proc`'s user-bus check never probes `systemd-run` inside (D9).
  It then sets `TMPDIR`, `GOTMPDIR`, `TMUX_TMPDIR`, `GOCACHE` and `GOMODCACHE` per D6,
  and adds D11's `GIT_CONFIG_COUNT`, `GIT_CONFIG_KEY_<n>` and `GIT_CONFIG_VALUE_<n>` entries.
  The launcher shares the panes' Landlock domain, within which a pane can read another process's `/proc/<pid>/environ`,
  so no process of the area holds a variable outside the list.
  Bound: a variable the operator exports, a provider key or a cloud credential among them, reaches no process of the area unless the list names it.
  A variable a pane needs beyond the list, such as a proxy setting, is set in the env module's `env.vars`, which lym exports to the processes it starts for the hub.
- `lym area exec` sets `no_new_privs` with `prctl(PR_SET_NO_NEW_PRIVS)` on the calling thread,
  then applies the Landlock ruleset with `LANDLOCK_RESTRICT_SELF_TSYNC`,
  then installs D4's filter with `SECCOMP_FILTER_FLAG_TSYNC`,
  and then serves the supervisor's start requests over the socket pair,
  so the server, every pane and every session and watchdog `boot` starts carry both.
  landlock_restrict_self(2) refuses with `EPERM` a thread without `no_new_privs`, which fixes that order (measured, Constraints).
- reed's server spawn in `internal/reedengine/lifecycle.go`, for an area hub (D2), goes through `lym area start` from outside and through `boot` from inside.
- Every scope of the area is named with the hub key: the supervisor's `lym-area-<hub key>.scope`,
  and every scope the supervisor makes for the area (D6, D9), `lym-area-<hub key>-<kind>-<pid>.scope`, `<kind>` being `pane`, `run` or `attach` and `<pid>` decimal digits.
  A scope of the area is one whose whole name has one of those forms, so no hub's scope counts as another's whose key its own key extends.
- The inside test: a process is inside a hub's area when it carries a seccomp filter (`Seccomp_filters` in `/proc/<pid>/status` at 1 or more)
  and its `/proc/<pid>/cgroup` names a scope of that hub's area, matched after removing a trailing ` (deleted)`,
  which the path gains once the scope is removed under an exited, unreaped process.
  The test reads no supervisor record, and D8 and D9 apply it.
  lym inside an area knows it is inside, and its hub key, by applying the test to its own pid and parsing its scope's name;
  every "inside an area" branch of D8 to D12 takes it from there, never from the environment or a hub file.
  No area process can leave its scope: Landlock denies its write to `cgroup.procs`, since `/sys` is read-only inside (D6),
  and D4's filter refuses `clone3`, the one call that places a child in another cgroup through a descriptor.
  Nor can it make a scope, since the bus is granted nowhere (D5);
  so the test holds for an orphan of the attach client's command, for a process left by a dead supervisor, and for a hub started after the judging one.
  A host process put into such a scope over the bus, carrying a seccomp filter of its own, tests as inside, so D8 refuses it and `lym area stop` ends it.
- The supervisor stays while any process of its tree lives, so the verbs of D9, D12 and D13 serve dobby and other orphans after the server exits.
  A supervisor that dies leaves the area's connects working and its verbs failing;
  the hub restarts with `lym area stop` and `lym area start`, since a new supervisor is no ancestor of the old tree (D9).
- `lym area stop`, which D7 exempts, ends the hub in this order, whether the supervisor is alive or dead.
  First it ends the hub's in-area runs and hub processes through `runproc`'s end verbs,
  signalling only a pid whose cgroup is a scope of the area, never the supervisor or its host-side children, whatever the run records name.
  Then it lists the area's scopes by their names over the session bus and stops each,
  which ends only what those verbs left, and the supervisor with its host-side children.
  It also ends the hub's host-side processes outside the area's scopes, found as `lym area start` finds them, so no record alone names a pid it signals:
  after the scopes it ends the host lym processes, the record-named ones through `runproc`'s end verbs and those no record names, such as the reed watchdog, through `runproc.EndProcess`,
  and the creel daemon holding the hub's `daemon.lock`, through `runproc`'s end verbs,
  so an operator's waiting `lym reed attach` of the area ends only after its attach scope (D6).
  Last, it ends the tmux server answering on the host socket with `kill-server`, so a stop run from a pane of that server ends everything else first.
- dobby and the creel daemon join the hub's one domain because a process inside starts them;
  their spawn sites refuse from outside the area of an area hub (D2), naming the way forward: start them from a pane of the hub's server.
  A hub without an area never starts an area hub's creel daemon; its outbound worker retries.
- Every host-side process that touches a hub with an area,
  the supervisor, `lym area stop`, the relay, the socket holder, `lym reed attach` and the host creel daemons among them,
  opens nothing under the hub root, the area root or an area hub's creel socket directory through a symlink:
  it opens each path with `openat2`, `RESOLVE_NO_SYMLINKS` and `RESOLVE_BENEATH` from a descriptor on that root,
  connects to a socket there only through an `O_PATH` descriptor opened that way,
  takes a working directory there only by `fchdir` to a descriptor opened that way, as the attach the `window` verb starts does (D13),
  and writes there only where a decision names the file.
  The relay's forwarding file, which in-area code writes, is read that way (D12).

Bound: `boot` takes only a worktree whose canonical parent is the hub root, so a caller inside can only restart the server the supervisor would start,
and boot a worktree's session under the area.
Rationale: Landlock's signal and abstract-socket scopes admit only one domain or its children, so the tree must start from one restriction;
the subreaper stays because D9 accepts only a pid that descends from the supervisor, which an orphan does only under a subreaper.

### D4 — A static seccomp filter keeps every area process in its scope

The launcher (D3) and the attach client (D6) install one fixed filter with no listener:
it refuses every system call of a foreign ABI, i386 and x32, with `ENOSYS`, refuses `clone3` with `ENOSYS`, and allows the rest.
seccomp cannot read `clone3`'s argument struct, so the whole call is refused; callers fall back to `clone`, which names no cgroup (Constraints).
The foreign-ABI rule keeps a `clone3` under another ABI's number from passing.
The filter carries no `connect` rule and no `io_uring_setup` rule: Landlock checks a socket's path at lookup, so io_uring's connect meets the same grants (D5).
Its second role is the inside test's filter half (D3).
Bound: the filter refuses only those calls; it adds no exit, and a process that lost it cannot exist inside, since filters are inherited and never removed.
Rationale: Landlock does not mediate the cgroup write check `clone3` with `CLONE_INTO_CGROUP` makes, so without the filter an area process could leave its scope
and test as a host process at another hub's daemon (D8).

### D5 — The socket grants: derived sockets plus the area file, never a bus

The ruleset grants `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` on these, and on nothing else:

- The supervisor's socket, as a file: it is made outside the domain and exists before the launcher builds the ruleset (D3).
- The creel root, `<host lym temp root>/creel/`, as a directory: every hub's creel socket sits alone in its own directory below it (D8),
  so the grant reaches every hub's daemon, those started later and hubs added later included, with no restart.
  `lym area start` creates it when missing (D3).
  The supervisor refreshes the times of the creel root and of the hub's own creel directory once a day,
  so the age cleanup of `/tmp` never removes them: Neve's `/usr/lib/tmpfiles.d/tmp.conf` holds `q /tmp 1777 root root 10d`,
  and systemd-tmpfiles removes an entry older than its age by atime, mtime and ctime (tmpfiles.d(5)).
  `lym area show` names each hub whose recorded socket lies outside the granted creel root.
- Each `connect` entry of the area file, a socket file or a directory, which must exist at start; a missing entry refuses the start, naming it.

The hub's own tmux server and creel daemon start inside the domain, so their sockets need no grant.
No read, write or execute grant carries the right, so the read grants on `/run`, `/proc`, `/sys` and `/dev` reach no socket below them.
The session bus, `/run/user/<uid>/systemd/private`, the system bus, the SSH agent, the journal, the desktop's and VS Code's sockets,
and other hubs' tmux sockets are granted nowhere, and a connect or an addressed datagram send to them fails with `EACCES`.
`lym area show` prints the kernel's Landlock ABI, every socket grant and every Landlock path with its rights and its source, derived or file,
and the supervisor logs the same list at its start.
Bound: a socket the operator adds to the file is reachable by every agent of the hub, and a directory entry grants every socket below it, present or later.
Every socket a host process binds under the creel root is reachable from every area; only lym binds there, and a host process is outside the area's claim (D16).
A creel root removed and recreated by hand while an area runs cuts that area's cross-hub creel until its restart, since the grant follows the old directory.
Rationale: the bus is the `systemd-run` escape, so only a supervisor verb reaches it, never an agent's connect;
a grant binds an existing file, so a socket that is recreated is covered only through a directory grant (the study's property 3).

### D6 — The Landlock ruleset, the area root and the attach client

- The ruleset handles every filesystem right Landlock ABI 9 defines, `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` included, and the signal and abstract-socket scopes,
  and no network right, so TCP and UDP stay open (D16).
  It handles no right of a later ABI, so the area behaves the same on every kernel from ABI 9.
- Read and execute: the system directories, the Go toolchain, each engine's launcher and its installed releases,
  the installed `lym` through its install directory, `~/.gitconfig`, `~/.config/git`
  and `~/.config/lym/machine.json`, as the Landlock study measured.
  For Claude Code those are its launcher and versions;
  for Codex they are the `~/.local/bin/codex` link and the releases directory its target lies in,
  on Neve `~/.codex/packages/standalone/releases/`, never `~/.codex` itself, which holds the operator's Codex login.
  The installed `lym` is granted through its directory, since a deploy replaces it by rename (`installBinary` in `tools/deploy/main.go`).
  Read: `/proc`, `/sys`, `/dev`, `/run`, the hub directory (D8), the area's token directory (D11)
  and the area's Slack directory `<area state dir>/slack/` (D12).
- A Landlock rule on a file follows its inode, and lym and git replace a file by rename,
  so every grant on a record another process rewrites lies on a directory that holds only files an area may read.
  The hub directory, `<per-user lym state dir>/hubs/`, holds the machine record `hubs.json`, its lock `hubs.lock`,
  and the area registry with its lock, and nothing else; the token directory holds the token file alone.
  `~/.gitconfig` and `machine.json` are granted as files, since their directories hold the host's credentials:
  a host rewrite of either leaves it unreadable inside until the next `lym area stop` and `lym area start`, which grant the new file.
- Inside an area, a reader of the machine record or the area registry takes its shared lock on a descriptor opened read-only;
  `lym area start` creates both lock files when they are missing, before it boots anything.
- Every lym binary reads and writes the machine record only in the hub directory;
  until every daemon runs such a binary, a reader outside an area also takes the entries of hubs the new record lacks from an old `<per-user lym state dir>/hubs.json`.
- Every right but `LANDLOCK_ACCESS_FS_RESOLVE_UNIX`: the hub root, which holds the area's engine config directories (D10) and its own Go build and module caches under `<hub>/.lym/area/`,
  and the area root; `/dev/null`, `/dev/pts`, and write and ioctl on `/dev/ptmx`.
- Making and removing a socket, and nothing else, in the hub's own creel socket directory under the creel root (D8), which `lym area start` creates.
- `/tmp`, `$HOME`, `~/.config` and the host's Go build and module caches get no write.
- `internal/lymtemp` owns the area root: a per-hub root `<system temp>/lyma-<uid>-<8 hex of the hub path's hash>` beside `lym-<uid>`,
  created 0700 by the supervisor and refused unless it is a real directory owned by the user, as the lym root is; a refused root fails the start.
- Inside the area, `TMPDIR` and `GOTMPDIR` point at a lymtemp run directory under the area root that the supervisor holds,
  so lym inside takes the area root as its temp root; `TMUX_TMPDIR` points at the area root, so the hub's tmux socket sits under it;
  `GOCACHE` and `GOMODCACHE` point at the area's own caches.
  Other hubs' temp roots and sockets stay unwritable.
- The supervisor's socket lives in the area state directory, unwritable inside, so no area process can unlink or replace it.
- A host-side `lym reed attach` of an area hub reads no hub config or hub state before it restricts itself:
  it takes tmux from `PATH` or the area file's `tmux`, as D3's boot does, finds the socket from the area root, which it derives from the area file,
  and skips `EnsureSession`, `Status` and the watchdog spawn.
  It asks the supervisor's `boot` verb for its worktree every time, which starts the server, the session and the watchdog under the area when they are missing.
- The operator's tmux client of an area hub runs under the area too: `lym reed attach` checks the supervisor's peer (D3)
  and starts the client's process as its child, which asks the supervisor's `attach-scope` verb to move it into the scope `lym-area-<hub key>-attach-<pid>.scope`,
  sets `no_new_privs`, applies the hub's ruleset with `LANDLOCK_RESTRICT_SELF_TSYNC` and one more grant, `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` on the directory that holds the hub's tmux socket,
  installs D4's filter with `SECCOMP_FILTER_FLAG_TSYNC`, in the launcher's order (D3), and only then runs tmux, its floor check included, and `exec`s the client.
  The extra grant is needed because the client's domain is a sibling of the server's, so the server's socket was not made in it.
  `attach-scope` moves only its caller, named by the connection's `SO_PEERCRED`, records it as an attach client, and refuses a caller that carries a seccomp filter,
  naming the way forward: attach from a terminal whose shell carries no seccomp filter, such as a Konsole window;
  when the verb refuses or the scope cannot be made, attach refuses with the verb's reason and runs no client.
  Before it starts the client's process, `lym reed attach` also refuses while `/proc/sys/dev/tty/legacy_tiocsti` reads anything but `0`,
  naming the way forward: set `dev.tty.legacy_tiocsti` to `0` as root;
  the client's process shares the attaching shell's controlling terminal, on which the sysctl alone gates `TIOCSTI` (Constraints).
  So a `detach-client -E` command an agent sends runs under the area's ruleset and filter, it and every orphan of it stay in the client's scope,
  and the client's signal to its parent is refused by Landlock's signal scope.
- `lym reed attach` gives an area hub's client an environment built from an allow list of terminal variables,
  `TERM`, `COLORTERM`, `LANG`, `LC_*` and `TZ`, never the host shell's,
  and `boot` sets the server's `update-environment` empty (D3).
  An agent can set the option again over the hub's tmux socket, so the bound is the allow list:
  attaching copies no variable outside it, and no host secret, into a session.
  `lym reed attach` waits on the client's process; the supervisor watches the client's pid and, once it exits,
  ends the attach scope and answers the waiting attach, which only then exits,
  so no process of the scope holds the terminal when a host process gets it back.
  When the supervisor's socket closes before it answers, the waiting attach stops the attach scope itself over the session bus,
  as `lym area stop` stops the area's scopes, and only then exits.
  A window opened for an area hub starts no host shell after the attach;
  on a non-zero status it waits for a key before it closes, so the refusal stays readable (D13).

Bound: the ruleset only adds access, so a path it leaves out, `~/.ssh` and `~/.config/gh` among them, is denied.
An area process can open, read and write any pseudo-terminal of the user under `/dev/pts`, host shells and other hubs' panes included (D16, Open risks).
The attach client's extra grant reaches every socket an agent binds beside the hub's tmux socket, all of them the same area's.
Rationale: a write grant on the shared `/tmp/lym-<uid>` or `/tmp/tmux-<uid>` would let an agent rewrite another hub's run directory or socket,
a host tmux client runs whatever command the server tells it to replace itself with,
and a cache the host's builds read would carry an agent's planted entry into a host binary.

### D7 — Host-side lym refuses over an area hub

While a hub is an area hub (D2), every `lym` verb run outside the area refuses over that hub,
whether it resolves the hub from its cwd, a path argument, a flag, the machine record or a shortname,
bar `lym area`, `lym reed attach`, the supervisor-started relay of D12, creel's cross-hub `deliver` and `confirm` to the hub, `lym version` and help,
naming the way forward: run it from a shell window of the hub's server, after `lym area start` from a host shell when no server runs.
The cwd check is the first step of the root pre-run in `cmd/lym/main.go`, ahead of every other root-level step and any `.git` resolution:
it walks the canonical cwd's ancestors and refuses when any of them has a hub key, derived from its path as `reedengine.ServerName` derives it,
with an area file or an area-registry entry (D8),
and it refuses a canonical cwd under any area root `lyma-<uid>-*` (D6), which agents write,
every verb included, the exempt ones too, naming the way forward: run it from a directory outside every area root.
So a directory with its own `.git` nested under an area hub never resolves to a hub of its own outside the check.
The same check runs wherever a hub is chosen: every hub path lym derives on the host,
from the cwd, a path argument such as `lym reed window <dir>`'s, a flag such as `--hub-path`, the machine record or a shortname,
passes the area-file check before any file under it is read or written.
A refusal ends the process with no later step that resolves the cwd, reads hub config or writes under the hub,
the exit hook's log sweep (`cmd/lym/exitsweep.go`, `logger.NotifyExit`) included.
An exempt verb skips those steps' hub reads;
`lym reed attach` under an area hub takes that hub, refuses a cwd in no worktree whose canonical parent is the hub root,
naming the way forward: run it from a worktree directly under the hub root, and reads no hub config or state before it restricts itself (D6).
Started by the `window` verb, it takes the hub from its arguments, never from its cwd, and enters the worktree as D13 states.
A verb that walks hubs, such as the machine-record walks of `lym machine start` and the machine sweeps, skips each area hub with a notice naming the same way forward,
so `lym machine start` pulls no area hub's board, starts none of its worktrees and opens none of its workspaces.
Cross-hub creel takes an area hub's shortname, socket path and repository name from its area-registry entry alone,
never from its hub config, its Bolt or its prime's `.git/config` (D8).
Bound: the refusal covers lym only; no other host program may run git over an area hub,
the operator's own `git`, VS Code, a shell prompt's git status and a file manager's or editor's git integration included,
and that is outside lym's reach, which D16's docs state.
Once the area is off and no scope of it holds a process, host lym and git read the hub state agents wrote (D16).
Rationale: lym on the host reading agent-written hub config, or running git over a repository whose `.git/config` and hooks agents write,
would run agent-chosen code outside the area.

### D8 — creel across an area

- Every hub's creel socket moves from `creel-<shortname>-<h>.sock` directly in the lym temp root
  to `creel.sock` alone in the directory `<host lym temp root>/creel/<shortname>-<h>/`, `<h>` being today's eight hex digits of the hub path's hash
  (`hubgeom.CreelGeometry`, `creelengine.SocketName`).
  The creel root and each hub's directory are created 0700 and refused unless they are real directories owned by the user, as the lym root is.
  An area hub's own directory is created by `lym area start`; inside the area only that directory is writable (D6).
- The daemon resolves its peer from `SO_PEERCRED`, as `peerPID` in `internal/creelengine/peer_linux.go` does today, since Landlock makes no connect on the client's behalf.
  It also takes the peer's `SO_PEERPIDFD` (Linux 6.5) and, after its `/proc` reads of the pid, takes the peer's process as gone
  when the pidfd polls `POLLIN` or `POLLHUP`, one of which it does once the sender has exited, reaped or not (Constraints);
  so a pid reused after the sender exits never stands for it, and an exited sender whose area scope was removed never tests as a host process.
  Polling sends no signal, so Landlock's signal scope does not apply to it.
- Within a hub, senders resolve as today: a pane's strand, a program, or `EXTERNAL` for a process in no pane.
- Every daemon serves only the cross-hub verbs `deliver` and `confirm`, and refuses every other verb, to a peer
  that is inside another hub's area by D3's inside test, the operator's attach clients, their commands and every orphan of them included,
  or whose process is gone or unreadable.
  So an agent cannot post as `EXTERNAL` to another hub by exiting before the daemon reads it, through the operator's attach client or an orphan of its command,
  after its supervisor dies, or from a hub started after the judging one.
  The test reads the peer's `/proc` entries alone, which D6 grants read inside every area, and no supervisor record.
- Each hub's daemon writes its shortname, its creel socket path and its repository name, read from its prime's origin remote, into its machine-record entry;
  the in-area daemon skips its own record write, since the machine record is read-only inside.
- A daemon receiving from an area hub takes that hub's shortname, socket path and repository name from host-written data alone:
  the area registry `area-hubs.json` in the hub directory (D6), one entry per area hub,
  which only `lym area start` writes and no machine-record write touches.
  `lym area init` writes the area file's `shortname`, read from the hub's shortname record before its area is first on,
  and refuses a hub with none, naming the way forward: run `lym creel inbox` in that hub once, then `lym area init` again.
  The operator writes its `repository`, the GitHub owner/repo the hub works on; a file with none leaves the hub's mail untrusted at every receiver.
  `lym area start` copies both, with the hub's creel socket path, into the hub's registry entry, and also writes the hub's machine-record entry.
  A hub the registry lists is an area hub: `hubregistry.Lookup`, the confirm's geometry and `RepositoryName` read its registry entry,
  never its Bolt shortname file or its prime's `.git/config`.
- A daemon or client inside an area takes every hub's path, shortname, repository name and socket path, its own hub's included, from host-written records alone,
  never from a hub's files or its own temp root, which is the area root inside:
  a hub without an area from its machine-record entry, and an area hub from its area-registry entry.
- Every reader and writer of the area registry, `lym area start` and `lym area stop` included, drops a hub's registry entry
  once its area file is gone and no scope of its area holds a process (D2).
  Until then the hub stays refused on the host, naming the way forward `lym area stop` (D7);
  after it, the hub works as it does today with no extra verb.
- Inside an area, the outbound worker never starts another hub's daemon; it retries until that hub starts its own.
- The socket move and the inside-test refusal land in one change, so no daemon binds under the creel root without the refusal;
  a daemon of an older binary binds at the old path, which no area is granted, so it is never reachable from an area.
  A machine-record entry with no socket path is such a daemon's: inside an area it is unreachable, and outside one a reader derives the new path.
- After a deploy, a new client finds no socket under the creel root and starts a daemon there while the old one still listens at the old path;
  the old daemon exits on its binary-replaced poll (`pollInterval`, one second, in `internal/creelengine/server.go`),
  so a hub has two daemons for at most one poll, and no lock is added.

Bound: an area hub's creel socket directory is writable inside it, so any agent of that area can bind its own listener there and answer `confirm` for that hub,
and any agent can already drive the orch's pane through the hub's own tmux socket;
a confirm from an area hub proves only that the mail came from inside that area, under the repository its area file names,
and another hub's trust in an area hub is trust in every agent of it (D16).
Trust between hubs is as today: every hub is reachable, and authority goes only to the orchs of a hub `creel.trusted_hubs` lists.
Rationale: `EXTERNAL` may inject and interrupt any strand of a hub, so reaching another hub's daemon as `EXTERNAL` is an act outside the area;
a directory per hub under one granted root gives every hub's socket a grant that survives daemon restarts and covers hubs added later,
and holds no tmux socket.

### D9 — The memory caps go through a supervisor verb

Inside an area, `proc.CapProcessMemory`, `proc.RunMemoryCapped` and `proc.RunScopedVia` ask the supervisor's `cap-memory` verb in place of `busctl` or `systemd-run`.
`RunScopedVia` carries every gate tier and build (`gaterun.RunTiedChild`), so a gate run inside keeps its scope.
The verb takes a pid, a limit and a kind, pane or run, and makes the transient scope `internal/reedengine/panememory.go` and `internal/proc/memorycap_linux.go` make today,
named `lym-area-<hub key>-<kind>-<pid>.scope` (D3), with `MemoryMax`, no swap and OOM policy `continue`;
a `run` scope `RunScopedVia` asks for also takes its low CPU weight.
`RunScopedVia` with a limit of 0 asks for the memory limits of the caller's own cgroup, as it keeps them today, so a run from a pane stays under the pane's cap.
It records the scope and answers its cgroup path, which takes the place of the marker `scopeStartScript` writes today.
`RunMemoryCapped` and `RunScopedVia` start a held child that waits on a pipe, have the supervisor cap it, and only then release it to `exec` the command,
so no child escapes the scope; a refused cap falls back to `RLIMIT_DATA` as today.
After a kill of its command, `RunMemoryCapped` ends the scope's leftovers through the supervisor's `kill-scope` verb,
which takes a cgroup path and writes `cgroup.kill` only for a pane or run scope the record lists, never the supervisor's scope or an attach scope.
Bound: the supervisor opens a pidfd first and then checks that the pid carries a seccomp filter, descends from the supervisor,
and is either a process in the supervisor's scope other than the launcher and the tmux server, or a process in a pane or run scope of the area, never one in an attach scope,
so the launcher, the server, its own host-side children and the operator's attach clients and their commands, those of the `window` verb included, are refused;
it sets only those properties and starts no process, so an agent gains no bus call through it.
`kill-scope` reaches only pane and run scopes, so no agent ends the supervisor, the relay or an attach client through it.
The OOM watch reads its cgroup as today; the journal is unreadable inside, so its notice falls back to a count.
Rationale: the operator requires the pane cap to survive an area that refuses the bus.

### D10 — The area's own engine config directories

Inside an area, every engine's config directory lives under `<hub>/.lym/area/`, one per engine and per account:
claudeengine's account resolution maps each account, the default one included, to its directory there and ignores the env module's `CLAUDE_CONFIG_DIR`;
the launch line sets `CLAUDE_CONFIG_DIR` and `CLAUDE_CODE_TMPDIR`, the latter at the area root, and codexengine's sets `CODEX_HOME`.
Inside an area codexengine ignores `codex.yaml`'s `home`, makes no links into the operator's Codex home,
and keeps `auth.json` and `sessions` in the area's own directory.
Every lym reader of an engine's config directory, `TranscriptReader` and the user-setup source in `internal/shuttleengine/claudeengine` among them, resolves the same directory.
Claude Code writes under its plugin cache during a session (Constraints), so no host plugin cache path is granted,
and the area's Claude config directory installs its own plugins.
A marketplace that is a local directory outside the hub (D2) is read from its path, which `lym area init` puts on the area file's `read` list (D2);
a plugin update reaches the area's copy as Claude Code's own update does from that marketplace.
Each engine is logged in, and Claude Code's plugins installed, once inside the area.
Bound: the area's config directories are writable to its agents, so their hooks run only in the area's own sessions.
Rationale: writing the host's config directory is the persistence exit, and `PATTERN-engine-parity` holds every engine to the same area.

### D11 — The area's own GitHub token

Inside an area, `internal/githubclient` reads only the area's token file, `token` in its token directory `~/.config/lym/area-token-<hub key>/`, granted read-only (D6),
and git's HTTPS credential comes from `lym area git-credential`, which reads the same file:
the area's environment the supervisor builds (D3), which every process inside inherits, agent launch lines and background pushers alike,
sets git's credential helper for the hub's host to it through `GIT_CONFIG_COUNT`, after an empty value that clears the host's helpers;
an empty `credential.helper` resets the helper list (gitcredentials(7)).
The operator's `gh` login, `~/.config/gh` and lym's credential directory stay denied.
The operator writes a fine-grained token limited to the hub's repositories there.
Bound: the token grants what GitHub grants it, the push and pull request reach a run already has.
Rationale: the operator's own GitHub reach stays out of the area.

### D12 — The Slack relay runs outside the area, owned by the supervisor

Inside an area, `slackengine.EnsureRelay`, its away variant and every path that ends the relay ask the supervisor's `slack-relay` verb, `start` or `stop`.
The verb also serves the `presence` and `status` requests below.
The supervisor starts the relay as its own host-side child with its `runproc` self-registration under `runproc.HubOwner` off,
and ends it at `stop` or `lym area stop`; an area process ends it only through the verb, since Landlock's signal scope refuses its signal.
The relay reads its Slack tokens from lym's credential directory, which the area cannot read, and D7 exempts it.
For an area hub, each Slack record lives on one side of the boundary:

- Bot tokens and the socket lock: lym's credential directory, read and written host-side alone.
- The setup (the operator id) and the channel and bridge maps: `<area state dir>/slack/`, which holds no secret and is read-only inside (D6).
  The operator's host-side `lym area slack-setup`, which takes `lym slack setup`'s flags, writes the setup, so no agent changes whom the relay acts for;
  the relay writes the maps.
- Presence and peers: the machine's files in lym's credential directory, written host-side.
  In-area code reads them, and sets presence for the hub's own orchs, only through the `slack-relay` verb's `presence` and `status` requests;
  `status` answers whether the relay is configured, its relay state and which machines it bridges, never a token,
  so creel's send check, `SendReady` in `internal/creelcli/slackbridge.go`, and every in-area reader of the relay state, `lym slack`'s among them,
  ask it inside an area and read no relay or token file.
- The relay's log, state, lock, outbox, inbox, bridge notices and bridge posts: `<area state dir>/relay/`,
  written by the relay and the socket holder alone and unreadable inside.
- The forwarding file: in the hub, written in-area by `lym slack` and read by the relay under D3's symlink rule.

Inside an area, `lym slack setup` refuses, naming `lym area slack-setup` from a host shell.
The relay takes its hub's creel socket path and shortname from the hub's area-registry entry, never from the host temp root or hub files,
and every hub's socket holder finds an area hub's maps and inbox in that hub's area state directory through the registry, never at hub-derived paths.
Bound: the relay also reads the hub's slack module, whose template holds one key, `remind_after_min`, and no executable (`internal/slackengine/template.yaml`),
and its creel mailbox and forwarding file, which agents write, and it acts on area-written input in Slack with this machine's bot (D16):
an agent can queue posts to the channel and operator the setup names;
the board project agents write names the public channel the relay creates for each orch, into which it invites the operator;
cross-machine creel mail an agent posts makes the relay create bridge channels and invite other machines' bots,
so an area hub's orch mail reaches other machines' orchs with this machine's standing;
and an agent can make the relay rename and archive the orch and bridge channels of any beam by changing the hub's beam records.
Rationale: the relay's tokens are a secret outside the area, and the operator requires the Slack relay across machines to stay.

### D13 — Host exits as fixed supervisor verbs

The supervisor serves, besides D3, D6, D9 and D12, verbs that take no command line from the area:

- `window`: the name of a worktree that is a direct child of the hub root, never a deeper path, and no title:
  the supervisor opens it with `openat2`, `RESOLVE_NO_SYMLINKS` and `RESOLVE_BENEATH` from a descriptor on the hub root, refusing anything else,
  and builds the title from the name, keeping only letters, digits, dot, underscore and hyphen.
  It runs Konsole with `--separate` and the host's `lym reed attach`, given the hub root, the hub key and the worktree's name as arguments,
  which runs its client under the area (D6), and no shell after it.
  That attach takes the hub from those arguments, never from its cwd, and refuses a hub key that is not the root's;
  before it reads anything, it opens the worktree the same way from a descriptor on that hub root, `fchdir`s into it,
  and refuses when the descriptor's directory is not a direct child of the root.
  The verb starts the placement child as `lym area place-window` with Konsole's pid, which places the window as `lym reed place-window` does (`kwinplace.Spawn`).
  Its cwd is the area state directory: it takes no hub path, reads nothing under the hub root, places with lym's built-in desktop defaults, since the hub's desktop config is agent-written,
  and registers its own and its window watch's run-process records in the area state directory.
  `lym reed window` in `internal/termwindow/termwindow.go` routes to it inside an area; no hub config key, the post-window command included, applies to it.
- `hibernate`: `lym hibernate request` pauses every session as today and then asks the verb, which runs `systemctl hibernate` and nothing else.
- `deploy`: Batten's Land row (`internal/battenshed/land.go`) records a pending deploy of the landed commit through the verb and goes on, with a notice naming `lym area deploy`.
  The operator runs `lym area deploy` from a host shell;
  it clones `https://github.com/<repository>.git`, `<repository>` being the area file's `repository` (D8), into its own clone in the area state directory,
  and fetches the area file's `deploy_branch`.
  It refuses a commit not on the fetched branch, naming two ways forward:
  wait for the landing's push and run `lym area deploy` again, or drop the pending deploy with `lym area deploy --drop`.
  With no last deployed commit recorded in the area state directory, as after Stage 1's hand deploys (D14), it refuses,
  naming the way forward `lym area deploy --since <commit>`, the commit the operator last deployed, which it records.
  From that clone, never from hub records, it shows the operator the commits and the diff stat between the last deployed commit and the pending one,
  and asks for confirmation.
  Only then does it run the area file's `deploy` command there with the host's toolchain and the host's own Go caches, never the area's,
  and record the commit as the last deployed.
  It takes neither the URL nor the branch from the hub's `.git/config`, hub config, Bolt or any hub record,
  and refuses when `repository`, `deploy` or `deploy_branch` is missing, naming the way forward: write them into the area file from a host shell.
- `lym ide` refuses inside an area, naming the reason: VS Code on the host runs git over repositories the area writes.

Bound: a commit on `deploy_branch` is any commit the area's token could push (D11), so the on-branch check proves only that the commit reached the branch.
The only area-written code a verb runs on the host is that commit's own, its deploy tooling included,
which `lym area deploy` runs only after the operator has seen the commits and diff stat since the last deploy and confirmed (D16);
nothing deploys without the operator's command.
Any area process can hibernate the host or open an attach window; neither runs area code outside the area.
Nothing from the area reaches Konsole's or the placement child's arguments but the worktree's name, opened as a direct child of the hub root, and the title the supervisor builds from it.
Rationale: these exits are broken inside the area, and a deploy on request would run any commit an agent pushed with no operator having seen it;
taken from hub records, an agent would choose both the URL and the branch, and the range the operator is shown.

### D14 — Build order with two stops

1. Before any task: the operator boots a kernel with Landlock ABI 9 on Neve, by the study's install steps,
   and runs `docs/research/platform/landlock-resolve-unix-probe/main.go` there; the build starts only once it passes.
2. Stage 1: D8's socket move, inside test, area registry and hub directory first, landed before the boot; then D1 to D7, D9 to D12, D16 and D17.
   Inside an area in Stage 1, the Land row skips `landing.deploy` with a notice naming the hand route of step 4.
3. Stop: the operator runs the area on Neve and decides whether it works well enough to go on.
4. Stage 2: D13's verbs; until then the operator opens windows and hibernates by hand from a host shell,
   and deploys by hand from a host shell in a clone outside the hub of the repository the area file names, never from the prime.

The Sketch is split into tasks only when the operator takes P7 up.
Rationale: the probe's ABI 9 half has never run, and the registry and socket placement are what the core's grants and receivers take.

### D15 — Landlock ABI 9 is the floor, with no fallback barrier

Every machine that runs an area needs a kernel with Landlock ABI 9, Linux 7.1 or later; `lym area start` refuses below it (D3).
No barrier is designed or built for a lower ABI: no seccomp connect filter and no AppArmor profile.
A machine without ABI 9, OSL-1046 among them today, runs its hubs with no area.
Rationale: the operator's decision of 2026-11-30; OSL-1046 is not expected to get an ABI 9 kernel in a time that matters.

### D16 — The docs and the repository's claim

`README.md` states that every agent lym starts runs with bypass permissions, that lym belongs on a machine the operator will hand to its agents,
and that a hub without an area is best booted from a Konsole window, not a VS Code terminal, whose AppArmor label grants agents user namespaces.
It states that an area needs Linux 7.1 or later, for Landlock ABI 9.
For an area hub it states what the area closes and what it does not claim:
a kernel exploit; data leaving over the open network;
any TCP or UDP service on the machine, on its loopback and link-local addresses included;
any pseudo-terminal of the user, host shells and other hubs' panes included, which an area process can open, read and write;
code a host program runs from a directory outside the hub that an operator's `write` row grants (D2);
any commit on `deploy_branch`, which the area's token can push, running on the host when the operator deploys it, its deploy tooling during `lym area deploy` included;
which sender posted within the hub, since an agent can still post as a program or `EXTERNAL` there as today;
another hub's trust in an area hub, which is trust in every agent of the area (D8);
what the relay does in Slack with this machine's bot on area-written input (D12):
the posts an agent queues, to the channel and operator the setup names;
a public channel per orch, named from the board project agents write, with the operator invited;
bridge channels with other machines' bots invited, through which an area hub's orch mail reaches other machines' orchs with this machine's standing;
and the orch and bridge channels of any beam, which an agent can make the relay rename and archive by changing the hub's beam records;
and what pane output and clipboard writes reach the operator's terminal.
It states that with an area on, the operator runs lym and git over the hub only from a shell window of the hub's server,
that no host program runs git over an area hub, a shell prompt's git status and a file manager's or editor's git integration included,
and that the operator opens no area worktree in host VS Code.
It states that once the area is off, host lym and git read the hub state agents wrote.
It states that a host rewrite of `~/.gitconfig` reaches an area only at its next `lym area stop` and `lym area start`,
and that the area's git reads no global config until then (D6).
`docs/overview.md` describes `lym area`, the area file and the supervisor verbs; the new packages' `doc.go` files state their bounds.
The glossary `internal/heddleengine/glossary.md` gains `area`.
Glossary line: **area**: a hub's closed area: one Landlock domain around its tmux server and every process under it, its supervisor outside. Never: jail, container.
Rationale: the claim is what the operator wanted the repository to be able to state.

### D17 — PATTERN backgrounds the area changes

The area makes these PATTERN backgrounds false as they stand, and each changes with it:

- `PATTERN-child-processes`: where its background says the relay sits under `HubOwner`, it gains that an area hub's relay is the supervisor's child,
  registers no record and ends through the `slack-relay` verb (D12).
  Its `EndProcess` bullet gains `lym area stop`, which ends through it the hub's host lym processes no record names (D3).
  It gains that a stop of an area scope, like `kill-scope`, ends only leftovers no `runproc` end verb reached (D3, D9).
  Its Reap children paragraph, which rests reaping a released process on no lym process being a subreaper,
  names the area supervisor as the one subreaper and says it reaps the orphans it adopts (D3).
- `PATTERN-agent-addressing`: its Across hubs rule gains: for an area hub, the repository name its area-registry entry holds, never its origin remote (D8).
- `PATTERN-lym-files`: its Temp root background gains the per-hub area root `lyma-<uid>-<h>` beside `lym-<uid>`,
  with the same creation and owner checks and a run directory under it taken as the root's (D6),
  and its creel socket sentence moves to `creel/<shortname>-<h>/creel.sock`, an unprefixed entry `Root.Sweep` never touches (D8).
- `PATTERN-config-layers`: its background gains one sentence naming the area file as outside its layers (D2).

`PATTERN-child-processes`' line changes as PATTERN changes states; the other three keep their lines.
Rationale: a background that says no lym process subreaps, or that a hub's repository comes from its origin remote, would steer later work against the area.

### Added after Discussion (arbiter, 2026-11-30): The Sketch on T2 is the rewrite of P7's records

Decision: This record, stored on T2 as the motif run stores every record, is the entry's rewrite of the P7 records; the run changes no P7 entry. Once the Sketch is approved, the parent folds it into P7 with lym board upsert --record-file, re-files the parts area-creel-identity, area-seccomp-core and area-host-exits, and removes area-apparmor-barrier, P7 staying parked. The writer replaces the Open risks bullet that begins 'For the parent: P7's stored record and its parts' (with its two following lines) by: 'P7's stored record and its parts area-creel-identity, area-seccomp-core and area-host-exits describe the ABI 8 design, and area-apparmor-barrier has nothing left to build (D15); after approval the parent folds this Sketch into P7, re-files those parts and removes area-apparmor-barrier, with P7 still parked.' Scope Out's 'Changing P7's entries on the board (Open risks).' stays.

Rationale: The entry's Idea asks to rewrite the P7 records and keep P7 parked; a motif run stores its record on its own entry, so the rewrite is this record, and the board step that carries it into P7 is the parent's after approval. Having the run write other board entries (finding F14's option b) would widen the task, so it is not taken.

## Constraints

- Kernel facts, from `docs/research/platform/landlock-abi9-kernel-2026-11-30.md`, read from the kernel sources and not measured:
  Linux 7.1 is the first release with `LANDLOCK_ACCESS_FS_RESOLVE_UNIX`, `(1ULL << 16)`, and ABI 9 (commit `ae97330d1bd6`); a 7.3 kernel reports ABI 11.
  The right restricts `connect()`, and `sendmsg()` with an explicit recipient, to a pathname Unix socket, refusing with `EACCES`,
  checked at the socket's path lookup; a socket made inside the same domain or one nested in it needs no rule;
  a rule names a directory, granting every socket below it, or one socket file.
- Neve runs 7.0.0-31 with Landlock ABI 8 (the probe's one run).
- Tests that need Landlock ABI 9 skip on a lower kernel, naming the missing ABI, as `PATTERN-test-speed` admits a skip that names a missing prerequisite.
- `golang.org/x/sys` at the version `go.mod` pins, v0.45.0, defines `SO_PEERPIDFD`, `SCM_PIDFD`, `LANDLOCK_CREATE_RULESET_VERSION` and both Landlock scopes,
  and no `LANDLOCK_ACCESS_FS_RESOLVE_UNIX`; the probe defines the right as its own constant from the kernel header.
- Landlock ABI 8 with `LANDLOCK_RESTRICT_SELF_TSYNC` was measured on Neve's 7.0.0-31 (`docs/research/platform/sandbox-without-new-kernel-2026-11-23.md`):
  lym is built with cgo (`tools/deploy` pins `CGO_ENABLED=1`), under which `syscall.AllThreadsSyscall` refuses, so both restrictions use `TSYNC`.
  With a probe built with `CGO_ENABLED=1` and six goroutines locked to their own threads,
  `prctl(PR_SET_NO_NEW_PRIVS)` on the calling thread sets `NoNewPrivs: 1` for that thread alone;
  `landlock_restrict_self` with `LANDLOCK_RESTRICT_SELF_TSYNC` then succeeds, every thread shows `NoNewPrivs: 1`,
  and a write the ruleset handles fails with `EACCES` from each locked thread.
  With Landlock first, `landlock_restrict_self` fails with `EPERM`. `SECCOMP_FILTER_FLAG_TSYNC` puts the filter on every thread (seccomp(2)).
- Landlock's abstract-socket and signal scopes refuse an abstract connect and a signal outside the domain with `EPERM` (measured, `docs/research/platform/landlock-area-2026-11-23.md`).
- tmux tries the session bus to put each pane in a scope; refused, it keeps the pane in the server's cgroup
  (measured, `docs/research/platform/sandbox-without-new-kernel-2026-11-23.md`, section "The supervisor probe").
- A pidfd taken without `PIDFD_THREAD` polls readable (`EPOLLIN`) once the last thread of its process exits and the process becomes a zombie,
  and gives `EPOLLHUP` once it is reaped (pidfd_open(2) on Neve, read and not measured);
  whether a reaped pidfd also polls `EPOLLIN` is not read here, so the daemon takes either event.
  That `SO_PEERPIDFD` hands out such a process pidfd is not read here.
  A cgroup holding only zombies counts as empty and can be removed (cgroups(7) on Neve),
  after which the zombie's `/proc/<pid>/cgroup` path ends in ` (deleted)` (the kernel's cgroup-v2 behaviour as recalled, not read or measured).
- On Neve's 7.0.0-31, `/proc/sys/dev/tty/legacy_tiocsti` reads `0` and the kernel config has `CONFIG_LEGACY_TIOCSTI` unset
  (read from `/proc/sys/dev/tty/legacy_tiocsti` and `/boot/config-7.0.0-31-generic` on 2026-11-30),
  so `TIOCSTI` fails for every caller without `CAP_SYS_ADMIN`, on its own terminal too.
  Whatever the setting, `TIOCSTI` on a terminal that is not the caller's controlling one fails with `EPERM` without `CAP_SYS_ADMIN`:
  `tiocsti` in `drivers/tty/tty_io.c` at tag v7.1 (read, not measured) returns `-EPERM` when `current->signal->tty != tty` and the caller lacks `CAP_SYS_ADMIN`,
  after the `legacy_tiocsti` check, which returns `-EIO`;
  so a pane process, whose controlling terminal is its own pane's, injects input into no host shell through `TIOCSTI`.
  The attach client's process shares the attaching host shell's session and controlling terminal (D6),
  so with `legacy_tiocsti` at `1` a `detach-client -E` command could queue input the host shell reads after the attach exits;
  D6's attach refuses while the sysctl reads anything but `0`.
- tmux's `detach-client -E` replaces a client with a shell command, and `-P` signals the client's parent (tmux man page, `detach-client`).
- `clone3` with `CLONE_INTO_CGROUP` places a child in the cgroup a descriptor opened `O_RDONLY` or `O_PATH` names (clone(2)),
  under the cgroup write check on `cgroup.procs`, which Landlock does not mediate, since it registers no `inode_permission` hook
  (`security/landlock/fs.c`, read and not measured).
  On Neve, `app.slice/cgroup.procs` under `user@<uid>.service` is owned by the user, and a pane's scope sits under `app.slice`.
  Outside tests, Go uses `clone3` only for `SysProcAttr.UseCgroupFD` and `CLONE_NEWTIME` (`syscall/exec_linux.go`),
  and glibc falls back to `clone` when `clone3` fails with `ENOSYS`.
- Claude Code writes under its plugin cache during a session: each plugin version's `.in_use/` directory holds a file named by the session's pid,
  written at the session's start and rewritten later (observed on Neve with `ls -la ~/.claude/plugins/cache/scribe/scribe/1.1.0/.in_use/`).
- On Neve, `~/.claude/plugins/known_marketplaces.json` names the loomyard marketplace as a `directory` source at the loomyard hub's prime worktree,
  so D2 refuses that hub's area until the marketplace points at a clone outside it.
- The pane cap is made by the lym process that launches the pane, through `busctl`, with an uncapped fallback and a Warn;
  `RunMemoryCapped` uses `systemd-run --user --scope` with an `RLIMIT_DATA` fallback.
- Claude Code reads `CLAUDE_CONFIG_DIR` and `CLAUDE_CODE_TMPDIR`: both names are in the installed binary's strings on Neve.
  reed's server spawn scrubs both from its environment, so they reach a pane only through the launch line.
- Name lookups on Neve: `/etc/nsswitch.conf` reads `hosts: files mdns4_minimal [NOTFOUND=return] dns`, with no `resolve` module,
  and `/etc/resolv.conf` links to `../run/systemd/resolve/stub-resolv.conf`, the stub at 127.0.0.53.
  So glibc resolves through `dns` to the stub over UDP, which the area leaves open, and `mdns4_minimal`'s connect to avahi's socket is refused and falls through.
- `PATTERN-shell-guard-table`: the area adds no shellguard row.

## Auto-mode assumptions

- The entry's "Cross-hub creel to trusted hubs only, as today" keeps today's rule: every hub is reachable, and trust governs authority (D8).
- The inside test keeps a static seccomp filter refusing `clone3` and foreign ABIs (D4).
- Every hub's creel socket moves under one granted creel root, so no area restart is needed for a hub added or trusted later (D5, D8).
- The reused-pid guard stays, through `SO_PEERPIDFD` (D8).
- The ruleset handles ABI 9's rights alone, whatever the kernel's ABI (D6).
- Network egress stays open; the system bus is granted nowhere (D5).
- The landing deploy needs the operator's host-side command (D13).
- An area hub's windows are placed with lym's built-in desktop defaults, not the hub's desktop config (D13).

## Open risks

- Landlock ABI 9 has never run on either machine: the probe's ABI 9 half waits for Neve's kernel upgrade, and D14 makes its pass the first step.
- Cortex XDR lists no kernel from 7.1 for Ubuntu 26.04, and Landlock under it is unmeasured; OSL-1046 runs no area until it has an ABI 9 kernel IT accepts (D15).
- An area process can reach any pseudo-terminal of the user (D6, D16).
- P7's stored record and its parts `area-creel-identity`, `area-seccomp-core` and `area-host-exits` describe the ABI 8 design, and `area-apparmor-barrier` has nothing left to build (D15);
  after approval the parent folds this Sketch into P7, re-files those parts and removes `area-apparmor-barrier`, with P7 still parked.

## Acceptance criteria

- D1, D3: on a kernel with Landlock ABI 9, `lym area start` boots the hub's tmux server so that a pane process carries the Landlock domain and D4's filter, and every thread of it shows `NoNewPrivs: 1`; `lym area exec` run alone refuses without a supervisor's socket pair (`tier2`).
- D3, D15: `lym area start` refuses, naming Landlock ABI 9 and the way forward, when the kernel reports an ABI below 9 or Landlock disabled; with a live supervisor and no server it boots a new server under that supervisor (`tier1` for the refusal, `tier2` for the boot).
- D3: with the supervisor killed and the server still running, `lym area start` refuses, naming `lym area stop`, and starts no second supervisor (`tier2`).
- D3: with a hub running outside an area and its area file written, `lym area start` refuses naming `lym area stop`; after `lym area stop` no host tmux server, dobby or creel daemon of the hub lives, and `lym area start` boots with the hub's creel socket directory holding no socket; a `runproc` record in the hub naming a live host process outside the hub neither refuses the start nor gets that process ended by `lym area stop`; a host dobby started before a deploy by rename, a host dobby started from a worktree build of lym, and the hub's host reed watchdog, each make `lym area start` refuse naming `lym area stop`, and neither lives after `lym area stop` (`tier2`).
- D3: with a link planted under the hub root at a path `lym area stop` and the supervisor open, neither follows it (`tier1`).
- D3, D5: with no creel root and no creel socket directory for the hub, `lym area start` creates both 0700 before the ruleset is built, and a pane's connect to another hub's daemon started afterwards succeeds (`tier2`).
- D3: lym in a pane finds itself inside the area and its hub key from its own scope; a host process and the relay find themselves outside (`tier2`).
- D3: with `GH_TOKEN`, `GITHUB_TOKEN`, `DBUS_SESSION_BUS_ADDRESS`, `XDG_RUNTIME_DIR`, `SSH_AUTH_SOCK` and `ANTHROPIC_API_KEY` exported in the shell that runs `lym area start`, no `/proc/<pid>/environ` a pane can read of a process of the area, its own, the launcher's, the server's and a watchdog's included, holds any of them; the pane's environment holds `TMPDIR`, `GOTMPDIR`, `TMUX_TMPDIR`, `GOCACHE` and `GOMODCACHE` as D6 sets them, and D11's `GIT_CONFIG_COUNT`, `GIT_CONFIG_KEY_<n>` and `GIT_CONFIG_VALUE_<n>` entries (`tier2`).
- D3: an area process cannot unlink the supervisor's socket or bind one at its path, and a host-side caller of a supervisor verb refuses to send when the socket's peer pid is not the record's (`tier1`).
- D3: reed boots an area hub's server through `lym area start` from outside and through `boot` from inside; dobby and creel spawn sites refuse from outside with their way forward (`tier2`).
- D3: after the supervisor is killed, a pane's connect to its hub's creel socket still succeeds; `lym area stop` then `lym area start` leaves one dobby and one creel daemon of the hub, both answering, and no process of the old scopes alive (`tier2`).
- D3: a pane process can signal a watchdog started by `boot`, and still can signal a surviving dobby after the server is booted again (`tier2`).
- D3, D4: a pane process that calls `clone3` with `CLONE_INTO_CGROUP` into a cgroup outside the area's scopes fails with `ENOSYS`, a foreign-ABI system call fails with `ENOSYS`, and no process of the area leaves its scopes (`tier2`).
- D3, D4: the inside test holds for a pane process and an attach client's command, and fails for a host process and for the supervisor's host-side children (`tier2`).
- D3, D8: a daemon refuses every verb but `deliver` and `confirm` from an orphan of another area hub's attach-client command posting on an inherited creel socket,
  from a survivor of another area hub's killed supervisor, and from a pane of an area hub started after the judging hub (`tier2`).
- D3, D7, D13: with `<hub>/x/wt` holding a `.git` file and `<hub>/x` holding a `_bolt/_lym` and a reed config whose tmux names a script,
  `window` refuses the name `x/wt`, `boot` refuses `<hub>/x/wt`, and a host lym verb run in it refuses with the way forward, never running the script or any git (`tier1`).
- D5: inside the area, a connect to the session bus, to a symlink to it, to the system bus, to the SSH agent's socket and to another hub's tmux socket fails with `EACCES`,
  a datagram send addressed to the journal's socket fails with `EACCES`, an abstract connect outside the domain fails,
  and the hub's own tmux and creel sockets and the supervisor's socket connect (`tier2`).
- D5: a socket the area file adds to `connect` is reachable from a pane, and a missing `connect` entry refuses the start naming it; `lym area show` lists every grant with its source (`tier2`).
- D5: the supervisor's refresh, driven through an injected clock, updates the times of the creel root and the hub's creel directory (`tier1`).
- D5, D8: a creel daemon of a hub started after the area connects from a pane of the area with no area restart, and so does a daemon restarted after the area started (`tier2`).
- D2: with no area file the hub boots as today; a file whose `write` list covers `~`, `~/.config`, the installed `lym`, `/tmp` or the host lym temp root is refused at start, and so is a hub whose root lies above `~/.config`; a `write` row on `~/.gitconfig`, `~/.local/bin` and `~/.config/autostart` is each refused at start, and so is a `write` row on or above another hub's root (`tier1`).
- D2: `lym area init` writes no `/tmp`, Go-cache or `~/.claude` row and writes `deploy_branch` as `main`; a hub holding a local marketplace of the operator's is refused at start, naming the way forward (`tier1`).
- D6: inside the area, a write under `$HOME`, `/tmp` outside the area root, another hub's lym temp root, another hub's creel socket directory, `~/.config/lym` and the host's Go build and module caches fails,
  and the hub, the area's own Go caches, the area root and the hub's own creel socket directory are writable (`tier1`).
- D6: the start refuses an area root, a creel root or a creel socket directory that is a link or that another user owns (`tier1`).
- D6: after the installed `lym` is replaced by rename, a process under the area's ruleset executes the new binary (`tier1`).
- D6: a host-side `lym reed attach` of an area hub finds its server, boots a cold worktree's session and watchdog under the area through `boot`, and runs its client in `lym-area-<hub key>-attach-<pid>.scope` under the area's ruleset and filter;
  a `detach-client -E` sent to that client runs its command in that scope, where a connect to the session bus fails with `EACCES` (`tier2`).
- D6: with the hub's `reed` config naming as its tmux a script under the hub, a host-side attach of an area hub never runs it (`tier2`).
- D6: every thread of the attach client shows `NoNewPrivs: 1` and carries the ruleset; an attach from a shell that carries a seccomp filter refuses, naming the way forward, and so does an attach while `legacy_tiocsti` reads `1` (`tier2`).
- D6: a `detach-client -E` command sees none of `GH_TOKEN` and `SSH_AUTH_SOCK` set in the attaching shell;
  after it exits, no process of the attach scope holds the terminal, also when the supervisor was killed first (`tier2`).
- D6, D8: a cross-hub post between an area hub and a hub without one is delivered and confirmed in both directions,
  the area side finding the other's socket from the machine record and the other side the area hub's from its area-registry entry (`tier2`).
- D6, D8: a pane reads the machine record after a host daemon rewrote it (`tier2`).
- D7: a lym verb run outside an area hub's area refuses with the way forward before any other root step runs, and `lym area show` and `lym reed attach` run (`tier2`).
- D7: `lym machine start` run from another hub runs no git over an area hub and names it in a notice (`tier1`).
- D7: with the area hub's `desktop.machine.yaml` naming a script, `lym reed window` on its worktree run from outside the hub refuses and never runs it;
  a refused verb run in an area hub creates no file under the hub (`tier1`).
- D8: every hub's daemon binds `creel.sock` alone in its directory under the creel root, and a client finds it there (`tier1`).
- D8: with a daemon of the old placement running, a client of the new binary starts the new daemon, and once the binary-replaced poll fires one daemon answers for the hub (`tier1`).
- D8: a post from a pane of an area hub is attributed to the pane's strand; a daemon refuses every verb but `deliver` and `confirm` from a peer inside another hub's area, a command run by that hub's attach client included, and from a sender that exits before the daemon reads it,
  including a sender that exited unreaped and whose area scope has been removed, with the request written by another process holding the inherited socket:
  a child `cap-memory` moved into its own run scope connects and exits, its parent does not wait on it, and the parent writes the request (`tier2`).
- D8: inside an area the outbound worker does not start another hub's daemon, and a hub without an area does not start an area hub's daemon (`tier2`).
- D8: an area hub whose prime's origin is rewritten to a repository the receiving hub trusts has its orch's mail stamped under the area file's `repository`,
  untrusted unless that repository is listed (`tier2`).
- D2, D7, D8: with the area file removed while a pane of the area lives, a host lym verb over the hub refuses naming `lym area stop` and the registry keeps the hub's entry; after `lym area stop`, every registry reader drops it and the hub works as one without an area (`tier2`).
- D9: a strand pane launched in an area lands in its pane scope with its `MemoryMax`; a `RunMemoryCapped` child's own children land in the run scope, and after a kill of its command `kill-scope` leaves none of them alive; `cap-memory` refuses a pid outside the supervisor's tree, the relay's pid, a `detach-client -E` command's pid in an attach scope, the tmux server's pid and the launcher's pid, and `kill-scope` refuses the supervisor's scope and an attach scope (`tier2`).
- D9: a `lym gate test` tier with a memory limit, run from a pane of an area, runs its test process tree in a run scope of the area with that `MemoryMax` (`tier2`).
- D10: an agent session in an area, under a listed account and under the default one, writes its transcript under `<hub>/.lym/area/`, and `TranscriptReader` reads it there; the host's `~/.claude` is unwritable inside (`tier3`).
- D10: inside an area, Claude Code installs a plugin from a local-directory marketplace into the area's config directory (`tier3`).
- D10: a codex session in an area writes its `auth.json` and sessions under `<hub>/.lym/area/`, and nothing under the operator's Codex home (`tier3`).
- D11: inside an area, `githubclient` resolves the area's token file and never `gh auth token`, and a `git push` over HTTPS authenticates through `lym area git-credential`, also when a process started from a pane, not by an agent launch line, pushes (`tier1`).
- D12: the relay started through `slack-relay start` from inside runs as the supervisor's child outside the area with no `runproc` record, and `slack-relay stop` ends it (`tier2`).
- D12: with the hub's forwarding file replaced by a symlink to a file outside the hub, the relay reads nothing through it and that file is unchanged (`tier1`).
- D12: a cross-machine post and `lym slack away` work from a pane of an area hub,
  and an operator message reaches an area hub's orch while another hub's relay holds the socket (`tier2`).
- D13: a `window` request for a worktree whose name holds `;` or `=` opens a window whose Konsole and placement-child arguments carry neither character in the title; the verb refuses a worktree that is no direct child of the hub root (`tier3`).
- D13: with the hub's desktop config naming a script, the `window` verb's placement child places the window, never runs the script, and writes nothing under the hub root (`tier3`).
- D13: the attach the `window` verb starts, run with `<hub>/wt` replaced by a symlink into the area root after the verb's check, refuses, opens no attach outside the area and never runs the linked reed config's `tmux` (`tier1`).
- D13: the Land row's deploy inside an area records a pending deploy and runs nothing on the host; with the prime's origin rewritten to another URL and a hub record naming another branch, `lym area deploy` fetches from the area file's repository, checks against its `deploy_branch`, and refuses a commit not on it, naming the wait for the landing's push and `lym area deploy --drop`, after which no pending deploy is recorded; with no last deployed commit recorded it refuses naming `--since`; the commits and diff stat it shows come from its deploy clone, never from hub records; `lym ide` inside an area refuses with its reason (`tier1`).
- D13: `lym hibernate request` inside an area reaches `systemctl hibernate` only through the `hibernate` verb (`tier1`).
- Review: D14 — the Sketch's split into tasks follows D14's order, with D8's socket move, inside test and registry ahead of the boot.
- Review: D14 — in Stage 1 the Land row inside an area skips `landing.deploy` with a notice naming the hand route, a host-shell deploy from a clone outside the hub of the area file's repository.
- Review: D17 — the backgrounds of `PATTERN-child-processes`, `PATTERN-agent-addressing`, `PATTERN-lym-files` and `PATTERN-config-layers` carry D17's changes.
- Review: D15, D16 — `README.md` states bypass permissions, the Konsole advice, the Linux 7.1 floor, the area's claim, each non-claim and the operator's host-side rules; `docs/overview.md` describes `lym area`; the glossary carries `area` with D16's line.

## PATTERN changes

- `PATTERN-closed-area` — adds: Running a hub in an area: booted only via its supervisor; one Landlock ruleset per hub is its connect barrier, its socket grants derived by `areaengine` from lym geometry and the area file only it reads; a host exit only as a supervisor verb, never an area's command line.
- `PATTERN-child-processes` — changes: Starting or ending a process: logged via `internal/logger`; its starter waits on it, bar a double fork's middle; a run's processes register in and end only via `internal/runproc`, orphans via `EndProcess`; lym named via `selfexec.LymBinary`; only an area supervisor subreaps.

## Notes for the plan writer

- The probe `docs/research/platform/landlock-resolve-unix-probe/main.go` is the starting point for the ruleset's socket grant; it restricts one thread and handles the one right, where the area uses `TSYNC` and D6's full set.
  Its tests sit on the security boundary and run on a real kernel.

## Goal

creel across an area: the creel root, the inside test, the area registry and the hub directory.
This part builds D8 of P7's decision record, the Sketch `closed-area-on-landlock-abi9`, with the pieces of D3, D6 and D17 it rests on.
It lands before the area's boot (D14 step 2).
The area itself is the goal of P7's record: an area the operator turns on, in which every agent keeps bypass permissions and cannot act outside the hub.

## Scope

In:

- D8 whole: the socket move under the creel root, the peer's pidfd liveness check, the cross-hub-only refusal for a peer inside another hub's area, the machine-record writes, the area registry and its readers and writer, and the outbound worker's spawn rules.
- From D3, only the inside test and the scope-name forms it matches; the rest of D3 is the core part's.
- From D6, only the hub directory, its locks and the machine record's move into it; the rest of D6 is the core part's.
- From D17, only the `PATTERN-agent-addressing` change and `PATTERN-lym-files`' creel socket sentence.
- Exports: `areaengine`'s hub key (`reedengine.ServerName` of the canonical hub path), area file path, scope-name builder and parser, and inside test;
  `hubregistry`'s area-registry entry, reader and writer, and the hub-directory path helper.

Out:

- The supervisor, the launcher, the ruleset, the filter and every `lym area` verb but the registry writer `lym area start` calls (the core part).
- The host exits of D13 (the host-exit part).

The part changes these packages:

- internal/creelengine
- internal/hubregistry
- internal/creelcli
- internal/areaengine (new)
- internal/hubgeom
- internal/lymdirs
- internal/machinecli
- internal/slackcli
- pattern

## Decisions

### D3 — Kernel check, boot, lifetime and the inside test

This part builds only the two bullets below of D3; the rest of D3 is the core part's.

- Every scope of the area is named with the hub key: the supervisor's `lym-area-<hub key>.scope`,
  and every scope the supervisor makes for the area (D6, D9), `lym-area-<hub key>-<kind>-<pid>.scope`, `<kind>` being `pane`, `run` or `attach` and `<pid>` decimal digits.
  A scope of the area is one whose whole name has one of those forms, so no hub's scope counts as another's whose key its own key extends.
- The inside test: a process is inside a hub's area when it carries a seccomp filter (`Seccomp_filters` in `/proc/<pid>/status` at 1 or more)
  and its `/proc/<pid>/cgroup` names a scope of that hub's area, matched after removing a trailing ` (deleted)`,
  which the path gains once the scope is removed under an exited, unreaped process.
  The test reads no supervisor record, and D8 and D9 apply it.
  lym inside an area knows it is inside, and its hub key, by applying the test to its own pid and parsing its scope's name;
  every "inside an area" branch of D8 to D12 takes it from there, never from the environment or a hub file.

### D6 — The Landlock ruleset, the area root and the attach client

This part builds only the bullets below of D6; the rest of D6 is the core part's.

- A Landlock rule on a file follows its inode, and lym and git replace a file by rename,
  so every grant on a record another process rewrites lies on a directory that holds only files an area may read.
  The hub directory, `<per-user lym state dir>/hubs/`, holds the machine record `hubs.json`, its lock `hubs.lock`,
  and the area registry with its lock, and nothing else; the token directory holds the token file alone.
- Inside an area, a reader of the machine record or the area registry takes its shared lock on a descriptor opened read-only;
  `lym area start` creates both lock files when they are missing, before it boots anything.
- Every lym binary reads and writes the machine record only in the hub directory;
  until every daemon runs such a binary, a reader outside an area also takes the entries of hubs the new record lacks from an old `<per-user lym state dir>/hubs.json`.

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

### D17 — PATTERN backgrounds the area changes

This part builds only the two changes below of D17; the rest of D17 is the core part's.

- `PATTERN-agent-addressing`: its Across hubs rule gains: for an area hub, the repository name its area-registry entry holds, never its origin remote (D8).
- `PATTERN-lym-files`: its creel socket sentence moves to `creel/<shortname>-<h>/creel.sock`, an unprefixed entry `Root.Sweep` never touches (D8).

Rationale: a background that says a hub's repository comes from its origin remote would steer later work against the area.

## Constraints

- Neve runs 7.0.0-31 with Landlock ABI 8 (the probe's one run).
- Tests that need Landlock ABI 9 skip on a lower kernel, naming the missing ABI, as `PATTERN-test-speed` admits a skip that names a missing prerequisite.
- `golang.org/x/sys` at the version `go.mod` pins, v0.45.0, defines `SO_PEERPIDFD`, `SCM_PIDFD`, `LANDLOCK_CREATE_RULESET_VERSION` and both Landlock scopes,
  and no `LANDLOCK_ACCESS_FS_RESOLVE_UNIX`; the probe defines the right as its own constant from the kernel header.
- A pidfd taken without `PIDFD_THREAD` polls readable (`EPOLLIN`) once the last thread of its process exits and the process becomes a zombie,
  and gives `EPOLLHUP` once it is reaped (pidfd_open(2) on Neve, read and not measured);
  whether a reaped pidfd also polls `EPOLLIN` is not read here, so the daemon takes either event.
  That `SO_PEERPIDFD` hands out such a process pidfd is not read here.
  A cgroup holding only zombies counts as empty and can be removed (cgroups(7) on Neve),
  after which the zombie's `/proc/<pid>/cgroup` path ends in ` (deleted)` (the kernel's cgroup-v2 behaviour as recalled, not read or measured).
- `PATTERN-shell-guard-table`: the area adds no shellguard row.

## Auto-mode assumptions

- The entry's "Cross-hub creel to trusted hubs only, as today" keeps today's rule: every hub is reachable, and trust governs authority (D8).
- Every hub's creel socket moves under one granted creel root, so no area restart is needed for a hub added or trusted later (D5, D8).
- The reused-pid guard stays, through `SO_PEERPIDFD` (D8).

## Open risks

- Landlock ABI 9 has never run on either machine: the probe's ABI 9 half waits for Neve's kernel upgrade, and D14 makes its pass the first step.
- This part lands before the area's boot, so the criteria below that need a booted area (`tier2`) cannot run against a real area until the core part lands;
  this part's Discussion decides how it proves them before then.

## Acceptance criteria

- D3, D8: a daemon refuses every verb but `deliver` and `confirm` from an orphan of another area hub's attach-client command posting on an inherited creel socket,
  from a survivor of another area hub's killed supervisor, and from a pane of an area hub started after the judging hub (`tier2`).
- D5, D8: a creel daemon of a hub started after the area connects from a pane of the area with no area restart, and so does a daemon restarted after the area started (`tier2`).
- D6, D8: a cross-hub post between an area hub and a hub without one is delivered and confirmed in both directions,
  the area side finding the other's socket from the machine record and the other side the area hub's from its area-registry entry (`tier2`).
- D6, D8: a pane reads the machine record after a host daemon rewrote it (`tier2`).
- D8: every hub's daemon binds `creel.sock` alone in its directory under the creel root, and a client finds it there (`tier1`).
- D8: with a daemon of the old placement running, a client of the new binary starts the new daemon, and once the binary-replaced poll fires one daemon answers for the hub (`tier1`).
- D8: a post from a pane of an area hub is attributed to the pane's strand; a daemon refuses every verb but `deliver` and `confirm` from a peer inside another hub's area, a command run by that hub's attach client included, and from a sender that exits before the daemon reads it,
  including a sender that exited unreaped and whose area scope has been removed, with the request written by another process holding the inherited socket:
  a child `cap-memory` moved into its own run scope connects and exits, its parent does not wait on it, and the parent writes the request (`tier2`).
- D8: inside an area the outbound worker does not start another hub's daemon, and a hub without an area does not start an area hub's daemon (`tier2`).
- D8: an area hub whose prime's origin is rewritten to a repository the receiving hub trusts has its orch's mail stamped under the area file's `repository`,
  untrusted unless that repository is listed (`tier2`).
- D2, D7, D8: with the area file removed while a pane of the area lives, a host lym verb over the hub refuses naming `lym area stop` and the registry keeps the hub's entry; after `lym area stop`, every registry reader drops it and the hub works as one without an area (`tier2`).
- Review: D14 — the Sketch's split into tasks follows D14's order, with D8's socket move, inside test and registry ahead of the boot.
- Review: D17 — the background of `PATTERN-agent-addressing` and `PATTERN-lym-files`' creel socket sentence carry D17's changes.

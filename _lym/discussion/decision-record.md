## Goal

Own-user farm server: subordinate ids, a home mask and per-peer directories

Takes: The decision record's D6 whole, and the `--own-user` serving mode peer-link-core records in the peer record. The server's outbound SSH sessions to its senders are peer-ssh-entry-link's.
Delivers: Per-peer pairings, run trees and stores under the install directory and the RAM root in both modes, a runner mounting only its own run's tree and its own peer's stores, and removal at start of the directory of each peer the D1 record no longer approves. Own-user mode: the server started by `lym machine start` while serving is on in own-user mode, in its own user namespace mapped through `newuidmap` and `newgidmap`, a tmpfs over `/srv` holding the RAM root, the install directory and toolchain parent under the user state dir bind-mounted at `lymdirs` paths, runners as subordinate ids with the serving user's home masked; the own-user start probe refusing with D6's named checks; releases installed through `lymrelease.Install` under `lymdirs.ReleaseInstallLockName`, a restart once runs drain, a Hello that takes releases and a refused Update frame.
Exports: the `lymdirs` own-user names, read by `internal/farmserve` here; the own-user start mode of `lym farm serve`, called by `lym machine start` in `internal/machinecli` here.

## Scope

The part changes these packages:

- internal/farmserve (about 1650 changed lines)
- internal/lymdirs (about 60 changed lines)
- internal/machinecli (about 120 changed lines)
- cmd/lym (about 50 changed lines)

## Decisions

### D6 — A peer's run never reaches the serving user's keys, logins or repositories

In farm-user mode a peer's runs run under the one farm user of today, shared by every peer, with today's namespaces, masks and RAM root.
No peer runs anything as that user but its forced command, D5, so the farm user's processes are lym's server and its runners.
The server keeps each peer's pairings, run trees and stores in a directory of that peer's under the install directory and the RAM root,
and a runner mounts only its own run's tree and its own peer's stores.
In own-user mode, as on OSL46, the server runs as the operator's user, started by `lym machine start` while serving is on.
It enters a user namespace of its own, mapped through `newuidmap` and `newgidmap` to the operator's ids and the operator's subordinate ranges in `/etc/subuid` and `/etc/subgid`, as a rootless container is.
In its own mount namespace it mounts a tmpfs over `/srv`, which needs no write right on `/srv` (Linux `user_namespaces(7)`, "Restrictions on mount operations"),
and makes the RAM root at `lymdirs.FarmRAMRootDir` inside it, so the RAM root lies outside every runner mask.
It keeps its install directory, which holds its pairings, per-peer stores and releases, and its toolchain parent in directories `lymdirs` names under the user state dir,
which the operator's user creates with no root step.
In its mount namespace it bind-mounts each at a path `lymdirs` names under the `/srv` tmpfs, outside the home a runner masks, with mode 0755 at its top;
it makes a runner's stores owned by that runner's subordinate id and the toolchain parent readable by every user, so a runner reaches both through the bind mounts.
So no root step runs.
The install directory and toolchain parent survive a server restart; the RAM root does not.
At its start the server removes, inside its namespace, the directory of each peer the D1 record no longer approves, since the operator's user cannot remove files a subordinate id owns.
Each runner keeps today's namespaces, masks, loopback-only network and seccomp filter, runs as a subordinate id with no supplementary group, which owns its tree and stores,
and also mounts an empty tmpfs over the serving user's home directory.
No owner or group bit of an operator's file applies to a subordinate id, so a run sees the system's world-readable files outside the home and its own tree, toolchain and stores, as a farm user's run does.
Own-user mode does not use tenter: on a kernel without Landlock ABI 9, OSL46's, tenter's file grants are not enforced (decision record of `tenting-na-without-landlock`), and the mount namespace confines on any kernel that has user namespaces.
The own-user start probe is today's runner-namespace start with the subordinate ids, the home mask and the RAM root mount, beside today's other start probes, the Windows-drive and interop probes among them.
When that start fails it refuses own-user mode, naming `kernel.unprivileged_userns_clone`, `kernel.apparmor_restrict_unprivileged_userns`,
the operator's `/etc/subuid` and `/etc/subgid` entries, and `newuidmap` and `newgidmap` from the uidmap package as what to check, and it never runs a peer's run unmasked.
Adding a subordinate range or the uidmap package is a root step; a machine that lacks either serves no peer in own-user mode until its operator takes that step.
An own-user server swaps no binary of its own: it runs the operator's installed `lym`, installs an offered release through `lymrelease.Install`,
under the machine-wide lock `lymdirs.ReleaseInstallLockName` that every hub's listener install already takes, and restarts on the new `lym` once its runs drain.
Its Hello says it takes releases, so the listener sends it no bare binary;
an Update frame that reaches it anyway is refused, with the down cause that it takes a new `lym` only as a signed release.

Rationale: the operator ruled a farm user per serving machine, as on Septim, and that OSL46 can serve peers with no user added.

Bound: own-user mode confines the run, not the server, which is lym's own reviewed code; no peer logs in to an own-user machine, D5, so none can replace its server.
A file outside the serving user's home that the system lets every user read stays readable to a run, as for a farm user's run today; no other file of the operator's does.

### Added after Discussion (arbiter, 2026-12-15): OSL46's user-namespace settings stay unchecked; the start probe decides

Decision: D6 accepts the gap that OSL46 may serve no peer in own-user mode: the record asks for no measurement on OSL46 before the plan. The design does not rest on OSL46's settings. Own-user mode's start probe, D6, is the real runner-namespace start, so it meets kernel.unprivileged_userns_clone, kernel.apparmor_restrict_unprivileged_userns, a missing subordinate range and a missing newuidmap/newgidmap alike. It refuses own-user mode where any of them blocks the start, names each as what to check, and never runs a peer's run unmasked. Keep both Open risks lines on OSL46 (user namespaces; subordinate ranges and the uidmap package) as they stand. No reviewer re-raises the unchecked OSL46 settings as a finding, and the D6 acceptance criterion's probe-refusal rows are the proof.

Rationale: The board entry's operator decision (2026-12-15) says OSL46 can serve peers with no user added, and makes it no condition that OSL46 does serve. No run agent can read OSL46's settings from Neve. A probe that refuses safely keeps every bound of D6 true whatever those settings are, so the only cost of the gap is that OSL46 may serve no peer until its operator changes them, which the Open risks lines already state. Ruling finding F14 (osl46-userns-settings-unchecked).

### Added after Discussion (parent, 2026-12-15): OSL46 user-namespace check is an accepted gap

Decision: F14: accept the gap that OSL46 may serve no peer in own-user mode; keep the Open risks line. No probe of OSL46's userns settings is part of this task.

Rationale: Operator, 2026-12-15 (task body, Decided section): OSL46 serving is a later decision and need not be settled now; the Open risks line already records the doubt.

## Constraints

- Placement facts stay in `internal/farmcore/`, which runs no git and no I/O and is tested as table rows.
- `PATTERN-gate-farm` holds for every peer run; D5's relay carries `farmwire` and nothing else; D6's own-user mode changes the farm-user clause, see `## PATTERN changes`.
- `PATTERN-lym-release` holds unchanged: a machine installs only a verified, newer release, probed first; D9 adds no channel.
- `PATTERN-lym-files`: the D1 record and its port range, D4's policy file, D6's own-user directories and their mount points, and D8's status directories are named by `lymdirs`;
  keys for peers live in the credential dir.
- `PATTERN-config-layers`: `gate.farm.peers` is a new key; `gate.farm.ssh` keeps its meaning, so no reinterpretation ships. The D1 record is a record set by verbs, as `slack-peers.json` is, not a config layer.
- `PATTERN-cli-cobra`: `lym peer` is one cobra subtree under the root; `lym farm watch` and `lym farm entry` join the farm modes.
- `PATTERN-agent-addressing`: D2's mail goes orch to orch over the Slack relay.
- `PATTERN-refusal-way-forward`: every refusal D1 to D7 add names its way forward.

## Auto-mode assumptions

- One farm user per serving machine, shared by its peers, each peer's session held to a forced command naming it and its remote forwards to its pinned ports (D5, D6).
- A hub on today's farm runs there again only after both machines approve each other, once (D3).
- Hubs named to a server by origin repository; a peer's slot cap defaults to 1 (D4).
- The own-user link is a forced-command stdio relay (D5).
- Keep-off has no fallback here for a tier that may leave the machine (D7).
- Own-user isolation is a subordinate id and a mount namespace masking the serving user's home, not tenter (D6).

## Open risks

- D6 rests on OSL46 allowing unprivileged user namespaces, which cannot be checked from Neve; the start probe refuses own-user mode where they are off, and OSL46 then serves no peer.
- D6 also rests on OSL46 giving the operator subordinate id ranges and the uidmap package, which cannot be checked from Neve either; adding either is a root step.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - gate-farm-guide-shared-caches-layout (class consistency, severity MEDIUM, open in rounds 1)
  - one-unusable-peer-dir-stops-every-trim (class design, severity MEDIUM, open in rounds 1)
  - ram-root-not-mounted-over-host-tmpfs (class design, severity MEDIUM, open in rounds 1)
  - unrecorded-current-release-refuses-runs (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D6: a tier1 test pins that a run in own-user mode cannot read a file under the serving user's home, nor an operator's file of mode 0600 outside it,
  and that the start probe refuses own-user mode without unprivileged user namespaces or without a subordinate range.

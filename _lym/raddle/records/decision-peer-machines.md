# Decision record — lym-peer-mesh

## Goal

Let every machine that runs `lym` run gate tier runs for the other machines it has approved, and send its own to them, within limits it sets.
Two machines work together only after each has approved the other.
A hub sends code to a peer only after the operator turned remote gate runs on for that hub and named the peer.
The gate farm of today becomes one case of this: Septim is a peer that only serves.

## Scope

In: peers and their approval, the hub's peer list, the serving side's limits, serving without inbound connections and without a farm user, keep-off by language row,
placement across several peers, the serving machine's watch window and hub view rows, releases over every peer link, and the docs, glossary and `PATTERN-gate-farm` that follow.

Out:

- Any work but gate tier runs: no runs, no agents, no remote control of another machine's sessions (operator, 2026-12-15).
- Changing OSL46's standing rule on LoomYard development; a later decision outside this entry.
- Serving from a machine with neither Linux nor WSL.
- A farm-user machine that takes no inbound connection: such a machine serves in own-user mode, D6.

## Decisions

### D1 — A peer is a machine approved on both sides, kept in one machine-wide record

A new `lym peer` subtree holds the operator's verbs: `offer`, `approve`, `revoke` and `list`, with `serve` from D4 and `keep-off` from D7.
`lym peer approve <machine> --offer <token>` records the peer in a machine-wide peer record under the user state dir, named through `internal/lymdirs`.
For each peer the record holds its machine name, its SSH destination when it takes inbound connections, this machine's SSH key for that peer,
the peer's public key from its offer, what D4 says this machine accepts from it,
and a loopback port this machine pins for each hub it accepts from the peer, taken from a range `lymdirs` names and distinct across every peer.
`offer` or `approve`, whichever runs first for a machine, makes this machine's key for that peer and keeps the private half in the credential dir.
A link is live only while both machines' records name each other: a sender offers a run only to a peer its own record approves,
and a server takes a run only from a peer its own record approves for that run's hub.
`lym peer revoke <machine>` removes the peer from the record; no lease from or to it starts after, and a run already started finishes.
On a sender, revoke also removes the forced-command line, D5, that this machine's `approve` wrote for an own-user peer.
On a farm-user machine the peer's key stays in the farm user's `authorized_keys` until the operator reruns the peer setup script, D5, and `revoke` says so;
from the revoke on, the key's forced command reads D4's policy file and refuses the peer, and the record pins none of the peer's ports for another peer until then.
`lym peer list` names each peer, its link state, and every name in a hub's `gate.farm.peers` that no record approves.
`approve`, `serve on` and `keep-off` grant, and refuse inside a tent, as `lym machine release trust` does, and in a process whose environment names a lym strand (`LYM_STRAND_NAME`);
each refusal names running the verb from a shell outside any lym session as the way forward, and the shell guard also denies the verbs to agents.
The orch may still run `offer`, `list`, `revoke` and `serve off`, which grant nothing.
Glossary: **peer**: a machine linked with this one by approval on both sides, which may run this machine's gate tier runs and send it its own. Never: node, cluster member, mesh member.
The **farm** line becomes: a machine that runs another machine's gate tier runs through its farm server, a peer or a machine that only serves. Never: worker, build server.

Rationale: the operator asked for mutual approval with a key per peer (entry, Decided).
A peer is a machine relation every hub on the machine shares, as `slack-peers.json` already is.

Bound: `approve` grants nothing until the other side approves too.
A revoked peer whose key the farm user's `authorized_keys` still holds can open a session that runs only its forced command, which refuses it,
or a remote forward on its own pinned loopback ports and no other, until the peer setup script drops the key.
On a machine with no tent, an agent that clears its strand name and passes the shell guard can still run a granting verb; only a tent bounds that.

### D2 — First contact is one offer token, carried orch to orch over Slack or pasted

`lym peer offer <machine>` prints an offer token: this machine's name, its public key for that peer, its SSH destination when it takes inbound connections, the farm user's on a farm-user machine, the release key it trusts,
and the mode it serves in: farm-user, own-user or none.
The orch carries the token as creel machine mail to an orch of the other machine, over the Slack relay, or the operator pastes it.
`lym peer approve <machine> --offer <token>` on the other machine takes it; the orch relays the token and never approves.
Every later exchange, approvals, pairings, runs, results and releases, goes over SSH.

Rationale: the operator ruled Slack for first contact and sporadic messages only, as it is slow.

Bound: the token holds only public data and grants nothing until the receiving operator approves it.
`approve` refuses a token whose trusted release key differs from this machine's, where a machine trusts its pin, or its own key when it holds a key and no pin (`internal/lymrelease/doc.go`);
`offer` and `approve` refuse on a machine that trusts no release key, naming `lym machine release trust`.

### D3 — A hub opts in by naming its peers; off by default

`gate.farm.enabled`, false by default, stays the hub's switch for remote runs: off, no tier run of the hub leaves the machine it runs on, whatever else is set.
A new key `gate.farm.peers` lists the peer machine names the hub's code may go to, in preference order, and takes a machine override as `gate.farm.ssh` does.
A machine skips its own name, so one list serves every machine of the hub: `[septim, neve, osl46]` sends Neve's runs to Septim first, then OSL46.
`gate.farm.ssh` keeps its meaning, the hub's farm machine reached as the farm user, and that machine counts as the first entry of the hub's peers:
the sender takes the D1 entry whose SSH destination names the same user, host and port as `gate.farm.ssh`.
While the record approves no peer, the gate's farm down cause names the steps below.
While it approves peers, none or several of them match and `gate.farm.peers` is unset, the cause says so and names setting `gate.farm.peers` as the way forward;
once `gate.farm.peers` is set, an unmatched `gate.farm.ssh` adds no peer and refuses nothing.
Like every peer it takes the hub's runs only once both machines approve each other, D1, and it accepts the hub, D4.
Until then a hub paired with Septim today runs on its own machine, and the gate's farm down cause and `lym peer list` name the way forward:
the operator's `lym` installed on Septim and trusting the release key through `lym machine release trust`, the two approvals, and a run of Septim's peer setup script, D5,
a one-time step per pair of machines that changes no config while the offer's destination matches `gate.farm.ssh`.
Pairing a hub with one peer leaves its pairings with the others in place; the rule that a hub pairs with one farm machine at a time goes.
The keys are set by the operator or the hub orch from the prime worktree, never by a run.

Rationale: the operator ruled remote runs off by default per hub, turned on per hub naming the peers allowed, with the responsibility theirs; lym never turns one on itself.
Keeping `gate.farm.ssh`'s meaning carries today's farm over with no reinterpretation.

Bound: a machine outside the hub's peers never receives the hub's code, whatever D4 and D7 say.

### D4 — The serving side states what it accepts from each peer

`lym peer approve <machine> --hubs <origin>,… --slots <n>` records, per peer, the hubs this machine runs work for, named by the hub's origin repository, and a slot cap, 1 by default.
A pairing names the hub's origin repository, which the server matches against the peer's accepted hubs.
The server takes a lease only for an accepted hub, and at most the peer's cap of its slots at once, inside the machine's farm slot count of today;
it reports that cap, not its whole pool, in the queue the peer's listener mirrors, so the peer's `auto` chooser weighs the slots it can get.
`lym peer serve off` stops this machine taking new leases from every peer, and leases already running finish; `serve on` takes them again.
A server with serving off, or whose policy file no longer approves a peer, reports that peer's listeners a refusal cause naming which, in a field of the queue report apart from its slot count and `Hold`.
A machine serves a peer from its approval on, in farm-user mode, once the farm user exists and the peer setup script, D5, has run since that approval; own-user mode starts only on `lym peer serve on --own-user`.
The server reads these facts from a policy file it rereads at every lease; a missing or unreadable policy file approves no peer.
A farm-user server of this build serves no pairing whose peer the policy file does not approve for the pairing's origin.
A pairing an earlier build stored names no peer and no origin; the server drops it at every start, a `-swapped` start included,
with a log line naming the peer setup script, D5, and the two approvals, D1, as the way forward.
On an own-user machine that file is the D1 record; on a farm-user machine it is a file the operator's `lym peer` verbs write and the farm user reads, in a directory the peer setup script makes.
The peer setup script makes that directory owned by the operator's user, and the verbs write the file owned by it; the farm user may read both and write neither.
The policy file holds, for each peer, its approval, each accepted hub origin with the loopback port the D1 record pins for that hub, and the slot cap;
for the machine, the serving switch and the kept-off language rows, D7.
Every `lym peer` verb that changes any of those rewrites the file in the same step;
on a farm-user machine whose policy directory the peer setup script has not yet made, the verb records the change in the D1 record alone and names a run of the peer setup script as the way forward.
On a farm-user machine `lym farm entry` and the server read only that file, never the D1 record, since the D1 record lies under the operator's user state dir.

Rationale: the operator asked each machine to state which hubs and what load it accepts per peer, and to be able to opt out of serving.

Bound: the hub list limits whose code the operator agreed to run, as the approved peer names it;
the security bound is the approval of the peer, the forced command that names the peer on its login, D5, and the runner's confinement, D6.
A peer's runs never take more than its cap; this machine's own gate runs keep their own slots, so a machine that serves and runs its own hubs bounds the sum by the caps it grants.

### D5 — The sender dials the runner; an own-user runner dials out instead

Where the serving machine has a farm user, the sender logs in over SSH as the farm user with its key for that peer.
The serving machine's peer setup script, which `lym peer` there renders from the D1 record, owns the farm user's `authorized_keys` whole and the farm machine's sshd settings whole.
It authorizes each peer key the record holds with `restrict` and the forced command `lym farm entry <peer>` from the farm install, so the session names the peer,
and with `port-forwarding` and one `permitlisten="localhost:<port>"` for each loopback port the D1 record pins for that peer, so a remote forward binds those ports and no other.
The sender's reverse forward names no listen host, in the form `-R <port>:<listener host>:<listener port>`, so `ssh` sends the host name `localhost` and sshd matches it against `permitlisten="localhost:<port>"`;
the forward command in `internal/gatecli/farmssh.go`, which today builds its `-R` argument as `127.0.0.1:<port>:<host>:<port>`, changes to that form.
A sender of an earlier build still requests `127.0.0.1:<port>`, which sshd refuses before `lym farm entry` runs; its way forward is installing this build's `lym` on that sender, D9.
It writes the whole sshd drop-in of today's farm setup, with the port of the SSH destination this machine's offers name, D2, its root login, gateway ports and keepalive settings,
and `AllowTcpForwarding remote` added, so a login opens no local forward.
It also makes D4's policy directory, writes the policy file there from the D1 record, makes D8's status directory, and installs the operator's `lym` into the farm install;
later the server takes a new `lym` only as a signed release, D9, and refuses a bare binary.
`lym peer approve` and `revoke` on the serving machine rewrite it, and since only root writes the farm user's `authorized_keys` and the sshd settings, both name the operator's run of it as the way forward.
A sender's farm setup script keeps its other steps, its hubs' OS packages among them, and writes no sshd setting and no `authorized_keys` line any more; its steps that need the sshd port take it from `gate.farm.ssh`, which D3 matches against that destination.
`lym farm entry` refuses a peer D4's policy file does not approve, and otherwise serves the command word the session asks for in `SSH_ORIGINAL_COMMAND`:
`forward`, for which it prints the listener's ready line and holds while stdin stays open;
`port <origin>`, for which it prints the loopback port pinned for that hub of the peer, read from D4's policy file, since the entry runs only as the farm user, and refuses a hub D4 does not accept from the peer, naming `lym peer approve --hubs` on the serving machine;
`start`, for which it reads the hub's pairing on stdin and starts or reaches that peer's server;
and `packages <name>…`, for which it prints which of the named OS packages the machine lacks.
It refuses any other command, naming those command words as the way forward,
and for a sender of an earlier build, which sends a bash program, installing this build's `lym` on that sender, D9.
The sender's start, forward and package-probe paths in `internal/gatecli` send those command words in place of a bash program.
Under `gate.farm.transport: ssh` the listener asks `port` before each forward, forwards that port to itself and names it in the pairing's candidates.
A forward that sshd refuses has a down cause naming a run of the serving machine's peer setup script since the hub's acceptance as the way forward.
Two hubs of one sender that name the same origin share its pinned port, so one of them at a time holds its forward, and the other's down cause names that hub.
The server for that peer dials the sender's listener directly, or through the sender's reverse forward on that pinned port, and dials no other loopback port.
An own-user runner, D6, starts its own server and holds outbound SSH sessions to each sender it serves, with its key for that sender.
On the sender that key is authorized with `restrict` and the forced command `lym peer link <peer>`, which reads the hub the session asks for from `SSH_ORIGINAL_COMMAND`.
A session whose command is `hubs` gets, for a peer the sender's record approves, the sender's hubs whose `gate.farm.enabled` is on and whose `gate.farm.peers` names the peer;
the runner holds one session per such hub, and asks for the list again at each redial and at least once a minute.
For a hub, the relay refuses one whose `gate.farm.enabled` is off, one whose `gate.farm.peers` does not name the peer, and a peer the sender's record does not approve;
otherwise it starts that hub's listener as a gate call would and relays the session's stdio to the listener.
`lym peer link` refuses inside a tent, and unless sshd started it, with `SSH_ORIGINAL_COMMAND` and `SSH_CONNECTION` set;
a local caller of the operator's user that sets both gets only the hub's pairing, which that user's own files already hold.
Over the relay the server first receives the hub's pairing, its token included, then speaks `farmwire` as it would over TCP.
A runner whose session ends redials with doubling backoff, capped as the listener's SSH sessions are.
The listener holds one connection per live peer, judging the forward of each peer it reaches under `gate.farm.transport: ssh`.

Rationale: the operator ruled that the sender dials the runner and that a machine taking no inbound connection reaches its peers through its own outbound SSH session.
OSL46 takes none and can add no farm user, so its own session carries the link.
A forced command per peer key gives a farm user's server a peer identity no peer can forge, with no user per peer.

Bound: in both modes a peer's session runs only its forced command, which names the peer, in place of the command the client asks for;
`restrict` turns off port, agent and X11 forwarding, pty allocation and `~/.ssh/rc`.
A farm-user login, of an approved peer or of a revoked one whose key the peer setup script has not yet dropped,
can open a session that runs only its forced command, or a remote forward on its own pinned loopback ports and no other
(sshd(8), section AUTHORIZED_KEYS FILE FORMAT, for `restrict`, `command=`, `permitlisten` and `SSH_ORIGINAL_COMMAND`).
The sshd(8) `permitlisten` entry, read in OpenSSH_10.2p1, says `ssh` sends the host name `localhost` when no listen host was given, and that this name is treated differently from the explicit addresses `127.0.0.1` and `::1`;
under the drop-in's `GatewayPorts no`, sshd binds every remote forward to the loopback address, available to the local host only (sshd_config(5), `GatewayPorts`), where the server dials it.
The relay reaches only a listener of a hub that is on and names that peer, for a peer the sender approves.
`lym peer approve` on a sender writes the relay's line into the operator's `authorized_keys` only for a peer whose offer names own-user mode, D2.
`lym peer serve on --own-user` on a machine whose offers named another mode says that each sender needs a new offer, whose `approve` replaces the peer's entry and its mode;
until then the sender's sshd refuses the runner's login, and the runner's down cause names the same way forward.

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

### D7 — Placement chooses among this machine and every connected peer, and a machine can keep a language off itself

`auto` compares the expected finish on this machine and on every connected peer the hub names, with today's margin, and breaks a tie inside the margin by `gate.farm.peers` order.
`farm-first` takes the first connected peer in that order with a free slot; `farm` waits for any connected listed peer.
Outside keep-off, placement weighs connected peers alone, so a peer that is down costs no dial wait; when a peer cannot take a run, the next connected peer is tried before this machine.
`lym peer keep-off <row>|all` records in the D1 record, and in D4's policy file, the language rows whose gates never run on this machine, for its own hubs and its peers' alike; `all` covers every row.
A server refuses every lease of a hub whose language row the serving machine keeps off, read from the hub's `gate.scoper` row, which the pairing names beside the origin,
against the kept-off rows of D4's policy file on a farm-user machine and of the D1 record on an own-user machine;
while any row is kept off, it refuses a pairing that names no row.
It answers the listener's Provision with a down cause naming the keep-off and reports that listener a refusal cause as D4 does, so a peer's placement treats this machine as unable to take that hub's runs.
A hub whose `gate.scoper` names a kept-off row places every tier run that may leave the machine on its peers alone, with no fallback here.
Such a run waits for a free slot on a connected listed peer, and for a listed peer the listener still expects within its first-dial or redial grace (`FirstDialGrace` and `RedialGrace` in `internal/farmlisten`).
A connected peer that has reported a refusal cause, D4, for longer than `RedialGrace` counts as unable to take the run, so a short `serve off` holds runs and fails none.
Such a run fails only when no listed peer that can take it is connected or expected, with a cause naming the way forward:
each connected peer's refusal cause and the step on that peer, `lym peer serve on`, its approval or its own keep-off removal; connecting a listed peer; or `lym peer keep-off --remove <row>` here.
A `farm` run fails the same way, with a cause that names no keep-off here.
A tier that `RunBar` in `internal/farmcore/placement.go` keeps off every farm, by its counter, its memory cap or `gate.tiers.<t>.farm: false`, still runs here.
`beam.gate_host: local` wins over keep-off for its beam's runs, and a kept-off row never turns remote runs on: a hub with `gate.farm.enabled` off or no peers runs here.
`lym peer list` names each hub and beam keep-off does not move.

Rationale: the operator asked for Septim first, for any machine to run another's gates, and for a machine to keep every gate off itself.
Go is slow on OSL46 and its other languages are not, which is the machine's property, so keep-off is per machine and per row; a hub names one row through `gate.scoper`, and tiers carry none (`internal/langtable/languages.yaml`).

Bound: keep-off moves a run only to a peer D3 already allows for the hub.

### D8 — The serving machine shows what it runs for peers

The server writes a status record of its peer runs on every change: per run the sending machine, its hub, the tier, the slot, the start time and the sender's expected duration.
It sits outside the install dir and the RAM root, in a directory `lymdirs` names for each mode, and every runner masks it.
In farm-user mode the peer setup script makes that directory, D5, owned by the farm user with mode 0755, so the farm user writes it and the operator reads it.
In own-user mode it lies under the operator's user state dir with mode 0700, the server makes it at its start, and the runner's home mask covers it.
`lym farm watch` shows it in a terminal, one row per run, with elapsed time against the expected duration as its progress, refreshing at most once a second.
On a farm-only machine the setup script keeps a window open running `lym farm watch`, beside the `lymfarm SSH` window of today.
On every hub page the hub view's `gate-runs` panel adds the same rows as one group for peers, labelled with the sending machine and hub, since they belong to no hub here;
its farm panel lists the D1 record's peers beside the farm machines.

Rationale: the operator asked a farm-only machine to keep a window showing which machine and hub runs which gate and how far each has come, and the gate-runs panel to show the runs other machines send here.

### D9 — Releases travel over every peer link, both ways

Every peer link carries releases with `farmwire`'s release frames of today, in both directions, so a deploy on Neve reaches each machine linked to it, directly or through a peer that holds it.
A peer whose build differs from this machine's verified release takes no runs, as a farm of another build does today.
On a farm-user machine a link reaches the farm user's server; the operator's own `lym` there takes releases over its own hubs' links, and with no such hub the operator installs it by hand.

Rationale: the operator asked every linked machine to run the same lym, deployed from Neve over the links; the signed release, the receiver's install and the farm's side are built (2a08bab77, 13b212e45).

### D10 — Docs follow the change

`docs/gate-farm.md` describes peers: approval on both sides, the offer, the hub keys, the serving side's limits, the forced-command logins and the peer setup script,
the runner-dials link, own-user mode and its subordinate ids, keep-off and the watch window.
`internal/heddleengine/glossary.md` gains the **peer** line and the new **farm** line of D1, and `internal/heddleengine/glossary-core.md` gains a one-clause **peer** line.

Rationale: the operator and agents name these machines by the glossary.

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

- D5 reads the operator's link ruling as covering the sender role, and makes an own-user runner that takes no inbound connection dial its senders over its own outbound SSH session.
  The ruling names the reverse forward of `gate.farm.transport: ssh`, which fits a sender; for the parent: does OSL46 serving over its own outbound session to each sender meet the ruling?
- D6 rests on OSL46 allowing unprivileged user namespaces, which cannot be checked from Neve; the start probe refuses own-user mode where they are off, and OSL46 then serves no peer.
- D6 also rests on OSL46 giving the operator subordinate id ranges and the uidmap package, which cannot be checked from Neve either; adding either is a root step.

## Acceptance criteria

- D1, D3, D4: a tier1 test through `internal/testkit/farmkit` pins that a run reaches a server only when the hub's switch is on and lists the peer, the sender's record approves it and the server's policy accepts that peer for that hub;
  each missing approval, a revoke among them, keeps the run off the peer, a peer over its slot cap or with serving off takes no new lease while a running one finishes,
  and a hub paired through `gate.farm.ssh` runs here until both machines approve each other, then on the farm whose D1 entry's SSH destination equals `gate.farm.ssh`,
  and here again after a revoke on either side; a `gate.farm.ssh` that no approved entry or several match, by user, host and port, keeps the run here with `gate.farm.peers` named as the way forward while that key is unset,
  a pairing an earlier build stored is dropped at start, and a missing policy file approves no peer.
- D2: a tier0 test pins that an offer token round-trips into the approving machine's record and that a token trusting another release key is refused.
- D5: a tier1 farmkit test pins that an own-user runner reaching the sender over the `lym peer link` relay takes and finishes a run, that the relay refuses a hub that does not name that peer,
  and that a revoke on the sender removes the relay's line from its `authorized_keys`.
  It also pins that a farm-user run takes and finishes a run through `lym farm entry`, driven with `SSH_ORIGINAL_COMMAND` set for `start` and `packages` over the direct transport,
  that `forward` prints the listener's ready line and holds while stdin stays open, and that the entry refuses any other command;
  `internal/testkit/farmkit` holds no sshd and no forward, so the reverse forward and sshd's denial of a pty, a local forward or an unpinned remote forward rest on D5's sshd(8) citation.
- D6: a tier1 test pins that a run in own-user mode cannot read a file under the serving user's home, nor an operator's file of mode 0600 outside it,
  and that the start probe refuses own-user mode without unprivileged user namespaces or without a subordinate range.
- D7: tier0 table rows in `internal/farmcore/` pin placement: peer order on a tie, the next connected peer when the first cannot take a run, no local fallback for a kept-off row,
  a barred tier of a kept-off row running here, `beam.gate_host: local` winning, a kept-off row with the switch off running here,
  a row the serving machine keeps off keeping a peer's run of that row off it,
  and a kept-off run failing with its way forward when every connected listed peer has reported a refusal cause past `RedialGrace`.
- D8: a tier0 test pins that the status record renders as `lym farm watch` rows and as `gate-runs` rows labelled with the sending machine and hub.
- D9: a tier1 test pins that a release offered over a peer link in the direction away from the deploying machine installs on the receiver.
- D10: Review: `docs/gate-farm.md` describes approval on both sides, the offer, `gate.farm.peers`, the serving limits, the forced-command logins and the peer setup script,
  the runner-dials link, own-user mode and its subordinate ids, keep-off and `lym farm watch`.
- D10: Review: `internal/heddleengine/glossary.md` holds the **peer** line and the new **farm** line, and `internal/heddleengine/glossary-core.md` a **peer** line.

## PATTERN changes

- `PATTERN-gate-farm` — changes: Peer tier runs: only `farmlisten` to `farmserve` over `farmwire`, both machines approving the hub; only the caller's tree, excludes, builds, toolchain, deps, settings travel; RAM, loopback only, no `/run`, no vsock, no root; forced-command logins; home masked; own-user: subuids.

## Notes for the plan writer

- The listener's one-farm rule is in `internal/farmlisten/`'s doc, its start and refusal facts in `internal/farmcore/listener.go`, placement in `internal/farmcore/placement.go` and the `auto` chooser in `internal/gateslot/chooser.go`.
- The pairing that drops a hub from other farm machines is in `internal/gatecli/farmmachine.go`; the farm's Hello names its machine in `internal/farmwire/messages.go`.
- `farm-pair-finds-machine-dest`, at Finalize, adds the SSH destination to the farm-machine record, through which `gate.farm.ssh` reaches the farm machine (D3).
- The farm setup script, rendered on the sender today with the farm-machine record's keys and packages, is in `internal/gatecli/farmssh.go` and `internal/gatecli/farmmachine.go`;
  D5 moves its key lines and its sshd step to the serving machine's peer setup script.
- The RAM root mount is in `internal/farmserve/ramroot.go`; the server's start probes in `internal/farmserve/probe.go`.

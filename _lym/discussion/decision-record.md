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
the peer's public key from its offer, and what D4 says this machine accepts from it.
`offer` or `approve`, whichever runs first for a machine, makes this machine's key for that peer and keeps the private half in the credential dir.
A link is live only while both machines' records name each other: a sender offers a run only to a peer its own record approves,
and a server takes a run only from a peer its own record approves for that run's hub.
`lym peer revoke <machine>` removes the peer from the record; no lease from or to it starts after, and a run already started finishes.
On an own-user machine, D6, revoke also removes the forced-command line D5 installed.
On a farm-user machine the peer's key stays in the farm user's `authorized_keys` until the operator runs the setup script again, and `revoke` says so;
the server refuses the peer's leases from the revoke on, since it reads D4's policy file.
`lym peer list` names each peer, its link state, and every name in a hub's `gate.farm.peers` that no record approves.
The verbs refuse inside a tent, as `lym machine release trust` does.
Glossary: **peer**: a machine linked with this one by approval on both sides, which may run this machine's gate tier runs and send it its own. Never: node, cluster member, mesh member.
The **farm** line becomes: a machine that runs another machine's gate tier runs through its farm server, a peer or a machine that only serves. Never: worker, build server.

Rationale: the operator asked for mutual approval with a key per peer (entry, Decided).
A peer is a machine relation every hub on the machine shares, as `slack-peers.json` already is.

Bound: `approve` grants nothing until the other side approves too.
A revoked peer that still holds a farm user's login can run the farm user's start script until the setup script is rerun, the gap `PATTERN-lym-release` already names for a hostile paired machine.

### D2 — First contact is one offer token, carried orch to orch over Slack or pasted

`lym peer offer <machine>` prints an offer token: this machine's name, its public key for that peer, its SSH destination when it takes inbound connections, and the release key it trusts.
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
`gate.farm.ssh` keeps its meaning, the hub's farm machine reached as the farm user, and that machine counts as the first entry of the hub's peers;
a hub paired with Septim today goes on running there with no config change, and Septim's existing pairing for the hub counts as its acceptance under D4 at the machine's slot count until the operator approves that peer anew.
Pairing a hub with one peer leaves its pairings with the others in place; the rule that a hub pairs with one farm machine at a time goes.
The keys are set by the operator or the hub orch from the prime worktree, never by a run.

Rationale: the operator ruled remote runs off by default per hub, turned on per hub naming the peers allowed, with the responsibility theirs; lym never turns one on itself.
Keeping `gate.farm.ssh`'s meaning carries today's farm over with no reinterpretation.

Bound: a machine outside the hub's peers never receives the hub's code, whatever D4 and D7 say.

### D4 — The serving side states what it accepts from each peer

`lym peer approve <machine> --hubs <origin>,… --slots <n>` records, per peer, the hubs this machine runs work for, named by the hub's origin repository, and a slot cap, 1 by default.
The server takes a lease only for an accepted hub, and at most the peer's cap of its slots at once, inside the machine's farm slot count of today;
it reports that cap, not its whole pool, in the queue the peer's listener mirrors, so the peer's `auto` chooser weighs the slots it can get.
`lym peer serve off` stops this machine taking new leases from every peer, and leases already running finish; `serve on` takes them again.
A machine serves from its first approval on, in farm-user mode, once the farm user exists; own-user mode starts only on `lym peer serve on --own-user`.
The server reads these facts from a policy file it rereads at every lease.
On an own-user machine that file is the D1 record; on a farm-user machine it is a file the operator's `lym peer` verbs write and the farm user reads, in a directory the setup script makes once.

Rationale: the operator asked each machine to state which hubs and what load it accepts per peer, and to be able to opt out of serving.

Bound: the hub list limits whose code the operator agreed to run, as the approved peer names it; the security bound is the approval of the peer and the runner's confinement, D6.
A peer's runs never take more than its cap; this machine's own gate runs keep their own slots, so a machine that serves and runs its own hubs bounds the sum by the caps it grants.

### D5 — The sender dials the runner; an own-user runner dials out instead

Where the serving machine has a farm user, the link is today's: the sender logs in over SSH with its key for that peer as the farm user, starts the server,
and the server dials the sender's listener directly or through the sender's reverse forward under `gate.farm.transport: ssh`.
An own-user runner, D6, starts its own server and holds an outbound SSH session to each sender it serves, with its key for that sender.
On the sender that key is authorized with `restrict` and the forced command `lym peer link <peer>`, which reads the hub the session asks for from the client's command,
refuses a hub that does not name the peer in `gate.farm.peers` or that the sender's record does not approve for it, starts that hub's listener as a gate call would,
and relays the session's stdio to the listener.
Over the relay the server first receives the hub's pairing, its token included, then speaks `farmwire` as it would over TCP.
A runner whose session ends redials with doubling backoff, capped as the listener's SSH sessions are.
The listener holds one connection per live peer, judging the forward of each peer it reaches under `gate.farm.transport: ssh`.

Rationale: the operator ruled that the sender dials the runner and that a machine taking no inbound connection reaches its peers through its own outbound SSH session.
OSL46 takes none and can add no farm user, so its own session carries the link, and a stdio relay opens no port on the sender.

Bound: the forced command reaches only a listener of a hub that names that peer and that the sender approves for it; it grants no shell, no pty and no forward.
`lym peer approve` writes it into the operator's `authorized_keys` only for a peer whose offer says it serves in own-user mode.

### D6 — A peer's run never reaches the serving user's keys, logins or repositories

In farm-user mode a peer's runs run under the one farm user of today, shared by every peer, with today's namespaces, masks and RAM root.
In own-user mode, as on OSL46, the server runs as the operator's user, started by `lym machine start` while serving is on.
It enters a user namespace of its own and mounts its RAM root there, which an unprivileged user may do for tmpfs (Linux `user_namespaces(7)`, "Restrictions on mount operations"), so no root step runs.
Each runner keeps today's namespaces, masks, loopback-only network and seccomp filter, and also mounts an empty tmpfs over the serving user's home directory,
so a run sees the system's world-readable files and its own tree, toolchain and stores, as a farm user's run does, and nothing of the operator's.
Own-user mode does not use tenter: on a kernel without Landlock ABI 9, OSL46's, tenter's file grants are not enforced (decision record of `tenting-na-without-landlock`), and the mount namespace confines on any kernel that has user namespaces.
The server's start probe refuses own-user mode where unprivileged user namespaces are off, naming the kernel setting, and never runs a peer's run unmasked.
An own-user server swaps no binary of its own: it runs the operator's installed `lym`, installs an offered release through `lymrelease` under one machine-wide lock it shares with the listener's install, and restarts on the new `lym` once its runs drain.

Rationale: the operator ruled a farm user per serving machine, as on Septim, and that OSL46 can serve peers with no user added.
The entry's likely answer, a tent, cannot confine on OSL46's kernel; the runner's mount namespace can.

Bound: own-user mode confines the run, not the server, which is lym's own reviewed code; no peer logs in to an own-user machine, D5, so none can replace its server.
A file outside the serving user's home that the system lets every user read stays readable to a run, as for a farm user's run today.

### D7 — Placement chooses among this machine and every connected peer, and a machine can keep a language off itself

`auto` compares the expected finish on this machine and on every connected peer the hub names, with today's margin, and breaks a tie inside the margin by `gate.farm.peers` order.
`farm-first` takes the first connected peer in that order with a free slot; `farm` waits for any connected listed peer.
Placement weighs connected peers alone, so a peer that is down costs no dial wait; when a peer cannot take a run, the next connected peer is tried before this machine.
`lym peer keep-off <row>|all` records in the D1 record the language rows whose gates never run on this machine; `all` covers every row.
A hub whose `gate.scoper` names a kept-off row places every tier run that may leave the machine on its peers alone, with no fallback here,
and a run no peer can take fails with a cause naming the way forward: connect a listed peer, or `lym peer keep-off --remove <row>`.
A tier that `RunBar` in `internal/farmcore/placement.go` keeps off every farm, by its counter, its memory cap or `gate.tiers.<t>.farm: false`, still runs here.
`beam.gate_host: local` wins over keep-off for its beam's runs, and a kept-off row never turns remote runs on: a hub with `gate.farm.enabled` off or no peers runs here.
`lym peer list` names each hub and beam keep-off does not move.

Rationale: the operator asked for Septim first, for any machine to run another's gates, and for a machine to keep every gate off itself.
Go is slow on OSL46 and its other languages are not, which is the machine's property, so keep-off is per machine and per row; a hub names one row through `gate.scoper`, and tiers carry none (`internal/langtable/languages.yaml`).

Bound: keep-off moves a run only to a peer D3 already allows for the hub.

### D8 — The serving machine shows what it runs for peers

The server writes a status record of its peer runs on every change: per run the sending machine, its hub, the tier, the slot, the start time and the sender's expected duration.
It sits outside the install dir and the RAM root, readable by the machine's operator, and every runner masks it.
`lym farm watch` shows it in a terminal, one row per run, with elapsed time against the expected duration as its progress, refreshing at most once a second.
On a farm-only machine the setup script keeps a window open running `lym farm watch`, beside the `lymfarm SSH` window of today.
On every hub page the hub view's `gate-runs` panel adds the same rows as one group for peers, labelled with the sending machine and hub, since they belong to no hub here;
its farm panel lists the D1 record's peers beside the farm machines.

Rationale: the operator asked a farm-only machine to keep a window showing which machine and hub runs which gate and how far each has come, and the gate-runs panel to show the runs other machines send here.

### D9 — Releases travel over every peer link, both ways

Every peer link carries releases with `farmwire`'s release frames of today, in both directions, so a deploy on Neve reaches each machine linked to it, directly or through a peer that holds it.
A peer whose build differs from this machine's verified release takes no runs, as a farm of another build does today.

Rationale: the operator asked every linked machine to run the same lym, deployed from Neve over the links; the signed release, the receiver's install and the farm's side are built (2a08bab77, 13b212e45).

### D10 — Docs follow the change

`docs/gate-farm.md` describes peers: approval on both sides, the offer, the hub keys, the serving side's limits, the runner-dials link, own-user mode, keep-off and the watch window.
`internal/heddleengine/glossary.md` gains the **peer** line and the new **farm** line of D1, and `internal/heddleengine/glossary-core.md` gains a one-clause **peer** line.

Rationale: the operator and agents name these machines by the glossary.

## Constraints

- Placement facts stay in `internal/farmcore/`, which runs no git and no I/O and is tested as table rows.
- `PATTERN-gate-farm` holds for every peer run; D5's relay carries `farmwire` and nothing else; D6's own-user mode changes the farm-user clause, see `## PATTERN changes`.
- `PATTERN-lym-release` holds unchanged: a machine installs only a verified, newer release, probed first; D9 adds no channel.
- `PATTERN-lym-files`: the D1 record, D4's policy file and D8's status record are named by `lymdirs`; keys for peers live in the credential dir.
- `PATTERN-config-layers`: `gate.farm.peers` is a new key; `gate.farm.ssh` keeps its meaning, so no reinterpretation ships. The D1 record is a record set by verbs, as `slack-peers.json` is, not a config layer.
- `PATTERN-cli-cobra`: `lym peer` is one cobra subtree under the root; `lym farm watch` joins the farm modes.
- `PATTERN-agent-addressing`: D2's mail goes orch to orch over the Slack relay.
- `PATTERN-refusal-way-forward`: every refusal D1 to D7 add names its way forward.

## Auto-mode assumptions

- One farm user per serving machine, shared by its peers (D6).
- Hubs named to a server by origin repository; a peer's slot cap defaults to 1 (D4).
- The own-user link is a forced-command stdio relay (D5).
- Keep-off has no fallback here for a tier that may leave the machine (D7).
- Own-user isolation is a mount namespace masking the serving user's home, not tenter (D6).

## Open risks

- D5 reads the operator's link ruling as covering the sender role, and makes an own-user runner that takes no inbound connection dial its senders over its own outbound SSH session.
  The ruling names the reverse forward of `gate.farm.transport: ssh`, which fits a sender; for the parent: does OSL46 serving over its own outbound session to each sender meet the ruling?
- D6 rests on OSL46 allowing unprivileged user namespaces, which cannot be checked from Neve; the start probe refuses own-user mode where they are off, and OSL46 then serves no peer.

## Acceptance criteria

- D1, D3, D4: a tier1 test through `internal/testkit/farmkit` pins that a run reaches a server only when the hub's switch is on and lists the peer, the sender's record approves it and the server's policy accepts that peer for that hub;
  each missing approval, a revoke among them, keeps the run off the peer, a peer over its slot cap or with serving off takes no new lease while a running one finishes,
  and a hub paired through `gate.farm.ssh` alone runs on that farm as before.
- D2: a tier0 test pins that an offer token round-trips into the approving machine's record and that a token trusting another release key is refused.
- D5: a tier1 farmkit test pins that an own-user runner reaching the sender over the `lym peer link` relay takes and finishes a run, and that the relay refuses a hub that does not name that peer.
- D6: a tier1 test pins that a run in own-user mode cannot read a file under the serving user's home, and that the start probe refuses own-user mode without unprivileged user namespaces.
- D7: tier0 table rows in `internal/farmcore/` pin placement: peer order on a tie, the next connected peer when the first cannot take a run, no local fallback for a kept-off row,
  a barred tier of a kept-off row running here, `beam.gate_host: local` winning, and a kept-off row with the switch off running here.
- D8: a tier0 test pins that the status record renders as `lym farm watch` rows and as `gate-runs` rows labelled with the sending machine and hub.
- D9: a tier1 test pins that a release offered over a peer link in the direction away from the deploying machine installs on the receiver.
- D10: Review: `docs/gate-farm.md` describes approval on both sides, the offer, `gate.farm.peers`, the serving limits, the runner-dials link, own-user mode, keep-off and `lym farm watch`.
- D10: Review: `internal/heddleengine/glossary.md` holds the **peer** line and the new **farm** line, and `internal/heddleengine/glossary-core.md` a **peer** line.

## PATTERN changes

- `PATTERN-gate-farm` — changes: Peer tier runs: only via `farmlisten` and `farmserve` over `farmwire`, both machines approving it for the hub; only the caller's tree, excludes, builds, toolchain, dependencies, settings travel; RAM, loopback-only, `/run` masked, no vsock; never root; serving user's home masked.

## Notes for the plan writer

- The listener's one-farm rule is in `internal/farmlisten/`'s doc, its start and refusal facts in `internal/farmcore/listener.go`, placement in `internal/farmcore/placement.go` and the `auto` chooser in `internal/gateslot/chooser.go`.
- The pairing that drops a hub from other farm machines is in `internal/gatecli/farmmachine.go`; the farm's Hello names its machine in `internal/farmwire/messages.go`.
- `farm-pair-finds-machine-dest`, at Finalize, adds the SSH destination to the farm-machine record that D3's carry-over reads.
- The RAM root mount is in `internal/farmserve/ramroot.go`; the server's start probes in `internal/farmserve/probe.go`.

## Goal

Peers approved on both sides: the peer record, offer tokens, hub peer lists and the server's per-peer policy

Takes: The decision record's D1 to D4. D1: every clause except the forced-command line `revoke` removes on a sender and the forced command that refuses a revoked peer, which peer-ssh-entry-link builds; `revoke` on a farm-user machine still says the key stays until the peer setup script reruns. D3: every clause; the down cause names the peer setup script, which peer-ssh-entry-link builds. D4: every clause except the policy directory the peer setup script makes, which peer-ssh-entry-link builds; `lym peer serve on --own-user` records the mode here and peer-own-user-runner starts the server on it.
Delivers: The `lym peer` cobra subtree with `offer`, `approve` (with `--offer`, `--hubs`, `--slots`), `revoke`, `list` and `serve on|off` (`--own-user` recorded), refused inside a tent and under `LYM_STRAND_NAME` with the way forward, and denied to agents by the shell guard. The machine-wide peer record under the user state dir with per-hub loopback ports pinned from a `lymdirs` range, per-peer SSH keys in the credential dir, and the offer token checked against `lymrelease.Trusted`. D4's policy file, rewritten by every verb that changes it and reread by the server at every lease; per-peer hub origins and slot caps in the scheduler; a refusal cause in the queue report, apart from the slot count and `Hold`, which the listener mirrors with the time it was first reported. Pairings name the peer and the hub's origin; the server drops a pairing an earlier build stored at every start. The new `gate.farm.peers` key with a machine override; `gate.farm.ssh` matched to the D1 entry by user, host and port; the one-farm pairing rule in `internal/gatecli/farmmachine.go` removed; the farm down causes D3 names.
Exports: `lym peer` subtree, called by the operator from a shell; the peer record and policy file writers in `internal/peerengine`, called by the `lym peer` verbs here; the policy file reader, called by `internal/farmserve` at every lease here; `gate.farm.peers`, read by `internal/gatecli` farm routing here; the queue report's refusal cause field, written by `internal/farmserve` and mirrored by `internal/farmlisten` here, read by placement in peer-placement-keep-off.

## Scope

The part changes these packages:

- internal/peerengine (about 1300 changed lines)
- internal/peercli (about 600 changed lines)
- internal/lymdirs (about 60 changed lines)
- cmd/lym (about 40 changed lines)
- internal/shellguard (about 60 changed lines)
- internal/gateslot (about 150 changed lines)
- internal/farmwire (about 120 changed lines)
- internal/farmserve (about 700 changed lines)
- internal/gatecli (about 550 changed lines)
- internal/farmcore (about 100 changed lines)
- internal/testkit/farmkit (about 100 changed lines)
- internal/farmlisten (about 80 changed lines)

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

### Added after Discussion (arbiter, 2026-12-15): OSL46's user-namespace settings stay unchecked; the start probe decides

Decision: D6 accepts the gap that OSL46 may serve no peer in own-user mode: the record asks for no measurement on OSL46 before the plan. The design does not rest on OSL46's settings. Own-user mode's start probe, D6, is the real runner-namespace start, so it meets kernel.unprivileged_userns_clone, kernel.apparmor_restrict_unprivileged_userns, a missing subordinate range and a missing newuidmap/newgidmap alike. It refuses own-user mode where any of them blocks the start, names each as what to check, and never runs a peer's run unmasked. Keep both Open risks lines on OSL46 (user namespaces; subordinate ranges and the uidmap package) as they stand. No reviewer re-raises the unchecked OSL46 settings as a finding, and the D6 acceptance criterion's probe-refusal rows are the proof.

Rationale: The board entry's operator decision (2026-12-15) says OSL46 can serve peers with no user added, and makes it no condition that OSL46 does serve. No run agent can read OSL46's settings from Neve. A probe that refuses safely keeps every bound of D6 true whatever those settings are, so the only cost of the gap is that OSL46 may serve no peer until its operator changes them, which the Open risks lines already state. Ruling finding F14 (osl46-userns-settings-unchecked).

### Added after Discussion (parent, 2026-12-15): OSL46 user-namespace check is an accepted gap

Decision: F14: accept the gap that OSL46 may serve no peer in own-user mode; keep the Open risks line. No probe of OSL46's userns settings is part of this task.

Rationale: Operator, 2026-12-15 (task body, Decided section): OSL46 serving is a later decision and need not be settled now; the Open risks line already records the doubt.

### Added after Discussion (operator, 2026-12-16): Take main's tenter pin and require tenter at the commit that grants the peer record

Decision: The verify fixer merges origin/main into the task branch, which brings tenter v0.8.0 and its account grant into go.mod and internal/tenting/agentpolicy/grants.yaml. It then requires github.com/Knatte18/tenter at commit 2377db0 on tenter's main (go get github.com/Knatte18/tenter@2377db0), whose cli/testdata/lym-agent/grants.yaml holds the lym-state-peers read grant word for word as this run's policy, runs go mod tidy, and commits. Moving the pin to the v0.9.0 tag once tenter pushes it is left to a later task, not this run.

Rationale: The operator approved the lym-state-peers read grant (option 1). Tenter added it on its main, but its v0.9.0 tag is not pushed yet, and the run should not wait on it. TestAgentPolicy_MatchesTenterLymAgentTestData failed because the branch predates main's v0.8.0 pin and lacked tenter data holding the new grant.

### Added after Discussion (operator, 2026-12-16): Require tenter v0.9.0 in place of commit 2377db0

Decision: Tenter v0.9.0 is now tagged and pushed, and it holds 2377db0's lym-state-peers grant. After merging origin/main, the verify fixer requires github.com/Knatte18/tenter v0.9.0 (go get github.com/Knatte18/tenter@v0.9.0) instead of the 2377db0 pseudo-version, then runs go mod tidy and commits. No later task moves the pin.

Rationale: The tag the earlier decision waited on was pushed before the fixer pinned anything, so the run takes the release directly.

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - farm-start-log-path-stale (class consistency, severity MEDIUM, open in rounds 1)
  - pair-ssh-flag-replaced-by-chosen-peer (class design, severity MEDIUM, open in rounds 1)
  - peer-unreachable-way-forward-broken (class design, severity MEDIUM, open in rounds 1)
  - queued-grant-ignores-lowered-cap (class design, severity MEDIUM, open in rounds 1)
  - server-enforcement-of-link-untested (class scope, severity MEDIUM, open in rounds 1)
  - zero-slot-report-weighed-as-free-farm (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1, D3, D4: a tier1 test through `internal/testkit/farmkit` pins that a run reaches a server only when the hub's switch is on and lists the peer, the sender's record approves it and the server's policy accepts that peer for that hub;
  each missing approval, a revoke among them, keeps the run off the peer, a peer over its slot cap or with serving off takes no new lease while a running one finishes,
  and a hub paired through `gate.farm.ssh` runs here until both machines approve each other, then on the farm whose D1 entry's SSH destination equals `gate.farm.ssh`,
  and here again after a revoke on either side; a `gate.farm.ssh` that no approved entry or several match, by user, host and port, keeps the run here with `gate.farm.peers` named as the way forward while that key is unset,
  a pairing an earlier build stored is dropped at start, and a missing policy file approves no peer.
- D2: a tier0 test pins that an offer token round-trips into the approving machine's record and that a token trusting another release key is refused.

## Goal

The peer service finds tailnet peers, pairs them by code, carries releases, and lym peer join

Takes: The Sketch's decision record, peer-start-root-steps' peer service mode, setup record, policy and offer SSH destination, and lymnet-farm-layer's job stand-in. Code facts the record does not state: offer tokens are MakeOffer and ReadOffer in peerengine offer.go (73, 104), with ensurePeerKey :157 and requireTrust :139; no Go file reads tailscale today; the release push is farmlisten/update.go (FrameReleasePush) to farmserve push.go (takeReleasePush :161, verifyPushed :90) and release.go's releaseStore, with lymrelease Install at install.go:48; the glossaries are internal/heddleengine/glossary.md and glossary-core.md.
Delivers: D12 whole but the offer SSH destination peer-start-root-steps builds: the tailscale status reader, the listener on tailnet addresses alone with the UserID and tag checks, the WSL listen and fill-in of the dialled address, the offer exchange with hubs and packages, the pending store with its caps, expiry and marked keys. D13 whole: approve from the pending offer, the pairing code, the one yes on a terminal, the release-key pin, offers with no release key. D15 whole: `lym peer join`. D16 whole: the peer service pushing and installing releases. D17's paths kept and tested. D3's hub facts reader, its stand-in and the contract test with both halves, lymnet-farm-layer having built the job half's stand-in. D2's admission of the peer service in farmwire's route test. D18 whole: docs/gate-farm.md, docs/overview.md and both glossaries. PATTERN-peer-join.
Exports: Discovery, the pending store and the offer exchange, run by the peer service mode in this part; the pairing code, called by `lym peer approve` in this part; the hub facts reader interface, implemented by cmd/lym on hubregistry and configengine and called by the peer service at each exchange and approval in this part; `lym peer join`, a cobra command of peercli; the release channel, run by the peer service in this part.

## Scope

The part changes these packages:

- lymnet (about 2700 changed lines)
- internal/peercli (about 900 changed lines)
- cmd/lym (about 450 changed lines)
- docs (about 250 changed lines)
- internal/heddleengine (about 10 changed lines)
- . (about 10 changed lines)
- pattern (about 30 changed lines)

## Decisions

### D2 — What the network module holds

The module holds two layers, and the network layer never imports the farm layer:

- The network layer: the peer record, offers, approval, keys and policy (today's `internal/peerengine`),
  the protocol and framing (`internal/farmwire`), the transport and link half of the listener (`internal/farmlisten`),
  the SSH entry's command words, the peer service and discovery (D12), pairing codes (D13) and the signed release channel (`internal/lymrelease`).
- The farm layer, its first consumer: the farm server, its scheduler and slot pool, the runner and its sandbox (`internal/farmserve`),
  the farm decisions of `internal/farmcore`, and the farm half of the listener: toolchain, dependency and lock-file provisioning.

A link carries consumer channels by name, so a later consumer adds a channel and no change to the network layer's code.
The CLI packages stay in lym: `internal/peercli`, `internal/gatecli`, `internal/machinecli`, the views, and `cmd/lym`'s farm modes,
which become thin wiring that calls the module's entry points with lym's implementations.
`internal/gateslot` stays in lym for the hub side and imports the module's types; the farm server's own slot pool moves into the farm layer.
`farmwire`'s route test admits the peer service as a speaker of `farmwire` that carries no tier run.
The package split inside the module is Plan's.

Rationale: the parent's decision of 2026-12-16 makes part 1 lym's network module, with the farm as one consumer.
Today `internal/farmserve` and `internal/farmlisten` import `gaterun`, `gateslot` and `configengine`,
while `gateslot` and `gatecli` import `farmwire` and `farmcore`.
Only the one direction, lym importing the module, breaks that cycle.

### D3 — The module's seams into lym

The module defines two interfaces, and lym implements both:

- The job interface: a job goes in as a tree, its commands and its toolchain, and a result comes out.
  `cmd/lym` builds it on `gaterun.Attempt` and its runner.
- The hub facts reader: the peer service asks it, at each offer exchange and each approval, for this machine's hubs with `gate.farm.enabled` on,
  each with its origin, its `gate.farm.peers` and its `gate.farm.packages`.
  `cmd/lym` builds it on `hubregistry` and `configengine`.

Every other fact the module needs from lym arrives as plain data at start:
base directories, settings values, language rows' farm facts by kind, the machine name, the `lym` binary's path and the boot id file's path.
The module's farm layer declares the toolchain and dependency kind names its registries hold, and exports their lists;
a `tier0` test in the module holds every kind registry to those lists.
`cmd/lym` hands each farm language row's facts under those names, built from `langtable.Shipped()`.
The module imports nothing under `github.com/Knatte18/loomyard`, and its `go.mod` requires no lym module.

The module's tests take three inputs from lym through stand-ins, each held by a contract test in lym:

- The job interface, through a stand-in in the module's starter package that runs a job's commands directly (D4);
  a contract test runs the same jobs through the stand-in and through lym's job implementation and compares their result frames.
- The hub facts reader, through a stand-in in the module's plain test-support package that returns one of its named fact sets, and no other;
  a contract test builds, for each named fact set, `hubforge` hubs with their farm settings set through `configengine`,
  and finds that lym's reader returns that fact set.
- Language facts, through named language fact sets in the plain test-support package, one of them the facts of every shipped farm language;
  a contract test finds each set equal to what `cmd/lym` builds from `langtable.Shipped()` for the languages the set names,
  and the shipped set naming exactly `langtable.Shipped().FarmLanguages()`.

A release is probed by running the release's own `lym` with `quarry probe` before it is installed, and no module test builds `lym` (D5),
so the tests that install or push a release, D16's among them, stay in lym and use `lymbin`;
the module keeps those of its release tests that run no probe.

Rationale: the entry asks for a small job interface the gate side implements and the compiler holding the boundary.
Hub facts change while the peer service runs, so they are read, not handed in once.
Handing settings and rows as data keeps `configengine` and `langtable` the sole readers of config and rows, as PATTERN-config-layers and PATTERN-language-table require.
The module cannot run `gaterun`, `hubregistry`, `configengine` or `langtable`, so its tests need the three stand-ins.
They are working stand-ins for lym's own implementations and rows, the exceptions the PATTERN-test-stand-ins change below names.
Today the farm tests read `langtable.Shipped()` (`internal/testkit/farmkit/farmkit.go` and the `farmlisten` and `farmserve` tests),
and `TestKindRegistries_CoverEveryDeclaredKind` in `internal/farmserve/language_test.go` holds the registries to lym's declared kinds.
A release stand-in would need a stand-in for the probe as well, while `lymbin` already builds the `lym` the probe runs.

### D12 — Discovery on the tailnet

The peer service is a long-lived process of the operator's user, a `lym farm` mode, started by `lym peer start`.
On a machine with `tailscale`, it reads its tailnet addresses and peers from `tailscale status --json`, again each minute and whenever the read failed,
listens on a named port on those addresses alone, and dials that port on each online peer of the same tailnet user.
It answers a connection only from an address that status lists for a peer of its own `UserID`.
In a WSL distribution, which cannot run the Windows host's `tailscale`, it listens on the distribution's address that D10's port proxy reaches and dials no one:
the other machine dials the host's tailnet address.
Two services that meet exchange offers, the public data a `lympeer1.` token holds,
with the hubs D3's reader returns and each hub's OS packages.
An offer also names the SSH destination the machine takes logins at: its login user, its tailnet address and D11's SSH port.
The login user is the farm user on a farm-user machine, and the operator's user on any other, which names none while no sshd answers on that port.
A WSL distribution cannot read its host's tailnet address, so its offer leaves the host out,
and the machine that dialled it fills in the address it dialled, taken from its own `tailscale` status.
`lym peer offer` with no `--ssh` puts the same destination in its token;
in a WSL distribution it says that the token names no host and that `--ssh` gives one.
Each side records the other's offer as pending, making a key for that peer when it has none.
A key discovery made carries a mark, which an approval of that peer or a `lym peer offer` for it removes.
Pending offers are keyed by machine name and public key, and a newer offer replaces the older one of the same two.
At most 64 are held, and at most 8 from one source address; an offer expires 7 days after it was last exchanged.
An address at its cap loses its own oldest offer, and a full store refuses an offer from another address, so no address evicts another's.
In a WSL distribution, where every source is one address, the 64 alone hold and the oldest offer goes.
An offer that expires or that a cap pushed out leaves its peer's key, since the other machine may have approved it already;
at most 256 marked keys are held, and past that the oldest with no pending offer goes.
A link stays open only between approved peers.

Bound: a pending offer grants nothing and never changes an approved peer's entry;
an offer under an approved peer's name with other keys waits as pending for a new approval.
Only machines of the operator's own tailnet user get an answer, and so learn a machine's hub origins.
A WSL farm cannot hold that check: the port proxy hands it every connection from the Windows host's address.
It answers any tailnet member the proxy lets in, and the host's own programs.
All of them share the one cap, so a flood there can push out a genuine offer until its next exchange,
and a longer one its key, after which an approval the other machine gave must be given again;
the token flow with `--ssh` is the way past it.
A tagged machine runs no discovery and keeps the token flow, and discovery neither dials nor answers a tagged peer,
since a tagged node's `UserID` names the user who created it, not the identity it runs as.
Two WSL distributions never find each other, since neither dials; they keep the token flow.
A machine without `tailscale` runs no discovery and keeps the token flow.

Rationale: a machine that only serves has no hub and no orch, so finding a peer cannot rest on the orchs.
The entry wants machines on one tailnet to find each other with no further step.
The documented farm joins its Windows host to the tailnet and runs its distribution under NAT with interop off, per `docs/gate-farm.md`.
`tailscale status --json` of tailscale 1.106.4 on this machine holds the fields discovery reads:
`Self.TailscaleIPs`, `Self.UserID`, `Peer[].TailscaleIPs`, `Peer[].Online` and `Peer[].UserID`.
Tailscale's source at v1.106.4 marks a tagged node by a non-empty `Tags` in `ipnstate.PeerStatus`, which `PeerStatus.IsTagged` tests;
discovery reads `Self.Tags` to skip itself and `Peer[].Tags` to skip a peer, and takes an absent or empty list as untagged.
There `tailcfg.Node.User` is "the user who created the node",
and its comment adds: "If ACL tags are in use for the node then it doesn't reflect the ACL identity that the node is running as."
So a same-`UserID` check alone would admit a tagged node the operator created.

### D13 — Approval by pairing code

`lym peer approve <machine>` with no `--offer` takes the pending offer for that machine.
While two pending offers name that machine, it refuses and names the way forward:
`--offer` with a fresh `lym peer offer` token from the other machine, made with `--ssh` where that machine is a WSL distribution.
It shows the pairing code, the hubs the approval opens by origin, the slot cap, each hub's OS packages
and, when this machine trusts no release key, the peer's release key, which the same yes pins.
It asks for one yes on the terminal and refuses with no terminal.
The pairing code is derived from both machines' offers, so both machines show the same code.
It is the first 130 bits of a SHA-256, shown as 26 base32 characters in groups,
over both machines' names and public keys, ordered by key, and the release key both trust once approved, if any.
The first yes may pin that release key, which leaves the code the second machine shows unchanged.
An offer may carry no release key, from a machine that trusts none; `lym peer offer` and discovery no longer refuse there.
`--offer <token>` keeps the manual path, and `--hubs` and `--slots` keep their meaning.
The refusals inside a tent and under a strand stay.
A hub added later asks for its own approval of that hub the same way.

Bound: a machine trusts no release key when it holds neither a pin nor a release key of its own;
only such a machine pins on the yes.
An offer whose release key differs from the key this machine trusts is refused as today.
A machine that trusts a key approves an offer with no release key; the offering machine pins on its own yes.
Where neither side trusts a key, the approval prints that no release travels between the two until both trust one key,
which `lym machine release trust` or a new approval after one side has made a key gives.
A machine between the two that offers each a key of its own must make both codes equal, about 2^65 hashes at this length.

Rationale: the entry asks for one pairing code confirmed by one yes on each machine,
and an approval that shows which hubs, and so which code, it opens.
The pin by the same yes replaces the seen hand pinning of the hub machine's release key.
`lymrelease` trusts a machine's own key when it has one and no pin, so "pins none" alone would let a hub machine replace its own trust root.

### D15 — `lym peer join` for the orchs

`lym peer join <machine>` is the orch's verb for the groundwork.
It reads the peer service's state for that machine and says what each side lacks, the root steps among it.
It starts the peer service here when it is down and a `lym peer start` has started it here before;
otherwise it names `lym peer start` as the lack.
It ends by naming the approval the operator gives on each machine.
The orch reaches the other machine's orch through creel's machine mail when that machine has one, to run `lym peer start` there.
It runs under a strand and refuses inside a tent.

Bound: it approves nothing and writes no policy.

Rationale: the entry has the orchs do the groundwork and never the approval.

### D16 — Releases reach the operator's own `lym` over the peer service

The peer service of a linked machine carries signed releases both ways, as farm links do:
it pushes a newer verified release it holds, and it installs one only when verified against the trusted key, newer and probed,
then restarts on it once idle.
The operator's own `lym` on a farm-user machine that holds no hub so takes the operator's deploys.

Rationale: the seen setup built `lym` on the farm machine by hand, and PATTERN-lym-release's rule holds on this channel.

### D17 — Machines off a tailnet

A machine that cannot join a tailnet keeps the paths lym has: `lym peer offer` and `lym peer approve --offer`,
the outbound SSH transport, `gate.farm.transport: ssh`, or one fixed farm through `gate.farm.ssh`.
The operator picks among them, as today.
No rendezvous server is built.

Rationale: two of the entry's three ways exist, and the third is more to run and more to attack.

### D18 — Docs and glossary

`docs/gate-farm.md` describes the start step, discovery, the approval by pairing code, the root steps and the restart.
`docs/overview.md` names the network module.
The glossary gains these lines:

- **network module**: the Go module in lym's repository, `lymnet`, that holds lym's machine-to-machine code, with the farm as one consumer. Never: farm module, net package.
- **pairing code**: the code both machines show for one approval, derived from both machines' offers, that the operator checks before the yes. Never: PIN, token.
- **peer service**: the operator's process on a machine that finds tailnet peers, exchanges offers, keeps the policy in step with the peer record and carries releases between linked machines. Never: daemon, agent.

`peer service` and `pairing code` also get a line in the core glossary.

Rationale: lym's words section asks for a glossary line for each term the design adds.

### Added after Discussion (arbiter, 2026-12-16): creel's machine mail stays on its Slack relay in this task (F14)

Decision: creel's machine mail does not move onto peer links in this task. The network module is built so that it can become a consumer later: a link carries consumer channels by name, as D2 says, and this task adds no mail channel and changes no creel code. In Scope, under Out, the line "Moving creel's machine mail onto peer links; see Open risks." becomes "Moving creel's machine mail onto peer links: a later consumer of the network module, which D2's named channels admit." Under Open risks, the line that begins "The parent's decision names creel's machine mail as a consumer of the network module" is removed.

Rationale: The board entry asks for the module and for joining a farm peer, and nowhere asks for creel's mail to change transport; it has the orchs use creel as it is. The record's Scope already lists the move under Out. The parent's decision in creel mail #8728 lists what the module holds, and machine mail is not in that list: it is named as a consumer beside the farm, which D2's named channels allow. Moving it here would widen the task's scope.

### Added after Discussion (parent, 2026-12-16): F15: later root steps on a farm machine

Decision: Accept D9 as written: the entry's at most once means never for a new peer or a changed approval; a root step runs again only for a package a hub adds after approval, a changed SSH port, or a later lym whose root step changed. Remove the Open risks line that begins 'The entry says root steps run at most once per machine'.

Rationale: Installing an OS package needs root, and PATTERN-gate-farm keeps root out of lym's hands on the farm; a farm lacking a package still serves and names it.

### Added after Discussion (parent, 2026-12-18): Shorten PATTERN-gitrepo-client-boundary

Decision: Shorten the line; move 'raw if pinned', the git shim's scope (agent git and hooks), the freeze while a git_check start runs and 'fabric parses no git output' to its background file.

Rationale: PATTERN.md has room for PATTERN-peer-join only if other entries shrink by at least 313 bytes; these four cuts save 368 and move the dropped detail to each entry's background file unchanged in force.

### Added after Discussion (parent, 2026-12-18): Shorten PATTERN-owner-machine

Decision: Shorten the line; move the Finalize past its merge, Bolt's machine registry as the read source and the loom pusher's reconcile-first rule to its background file.

Rationale: PATTERN.md has room for PATTERN-peer-join only if other entries shrink by at least 313 bytes; these four cuts save 368 and move the dropped detail to each entry's background file unchanged in force.

### Added after Discussion (parent, 2026-12-18): Shorten PATTERN-agent-addressing

Decision: Shorten the line; move the cross-hub sender confirmation, the cross-machine orch-to-orch Slack relay and the tented-to-untented rule to its background file; the tented mail rule also stays in PATTERN-tent-exits.

Rationale: PATTERN.md has room for PATTERN-peer-join only if other entries shrink by at least 313 bytes; these four cuts save 368 and move the dropped detail to each entry's background file unchanged in force.

### Added after Discussion (parent, 2026-12-18): Shorten PATTERN-tent-exits

Decision: Shorten the line; move 'routes holding tokens' and the older lym's mid-session credential write to its background file.

Rationale: PATTERN.md has room for PATTERN-peer-join only if other entries shrink by at least 313 bytes; these four cuts save 368 and move the dropped detail to each entry's background file unchanged in force.

### Added after Discussion (ahead-align, 2026-12-18): The peer service's policy test lives in farmserve_test

Decision: Card 9 (9-peer-service-discovers) edits `lymnet/farmserve_test#TestThePeerServiceWritesThePolicyOnceItsDirectoryExists` in place of `lymnet/farmserve#TestThePeerServiceWritesThePolicyOnceItsDirectoryExists`. Its change is unchanged: the test builds its `farmserve.PeerService` with a nil `Discovery`. Cards: 9-peer-service-discovers.

Rationale: peer-start-root-steps (c24da7b) landed the test in `lymnet/farmserve/peerservice_test.go`, package `farmserve_test`, where it reaches the service through `farmserve.PeerService` and `farmserve.RunPeerService`; its snapshot plan named it in package `farmserve`.

### Added after Discussion (ahead-align, 2026-12-18): InWSL also reads the kernel release

Decision: Card 9 (9-peer-service-discovers): `peerservice.InWSL` reports a WSL distribution as the landed `peercli#wslDistro` does: by `WSL_DISTRO_NAME`, by the `WSLInterop` file, or by `/proc/sys/kernel/osrelease` naming `microsoft` in any case. `lymnet` imports no lym package, so `peerservice` declares the release path and the mark itself rather than taking `internal/desktoplauncher`'s. Cards: 9-peer-service-discovers.

Rationale: peer-start-root-steps (c24da7b) landed `wslDistro` with a third check, the kernel release, which its snapshot plan lacked; it tells a distribution with interop off, the documented farm's setup, from a session that sets no `WSL_DISTRO_NAME`. The peer service runs under a systemd user unit, which sets no `WSL_DISTRO_NAME`, so without that check a farm distribution with interop off would read as off WSL and listen on no address.

### Added after Discussion (ahead-align, 2026-12-18): peer join reads lacking root steps through peercli's helper

Decision: Card 12 (12-peer-join): `runJoin` reads the lacking root steps through `internal/peercli#lackingRootSteps` with `farmUserPending` false, which hands `peerengine.LackingRootSteps` the distribution name `d.wsl` returns; the card's Uses gains `internal/peercli#lackingRootSteps`. Cards: 12-peer-join.

Rationale: peer-start-root-steps (c24da7b) landed `peerengine.LackingRootSteps(dirs Dirs, record Record, distro string)`, taking the WSL distribution's name, where its snapshot plan took `wsl bool`, and `peercli` wraps the call in `lackingRootSteps`, which every verb's note uses.

### Added after Discussion (ahead-align, 2026-12-18): The lacking-package lines' command lives in farmInstallCommand

Decision: Card 6 (6-package-lines-name-peer-start) edits `internal/gatecli#farmInstallCommand` beside `runFarmPair` and `farmLackingWarning`: the reworded way forward naming `lym peer start` replaces the `sudo apt-get install` command that function returns, which both lines call. Cards: 6-package-lines-name-peer-start.

Rationale: peer-start-root-steps (c24da7b) landed `farmInstallCommand` in `internal/gatecli/farmlacking.go`, outside its snapshot plan, as the one place that writes the `sudo apt-get install --no-install-recommends <packages>` command that `runFarmPair`'s lacking line and `farmLackingWarning` both print.

### Added after Discussion (parent, 2026-12-18): An offer carries the toolchain library packages too (F29, choice b)

Decision: Each hub's packages in an offer are gate.farm.packages plus the SystemPackages of the hub's farm language and of gate.farm.toolchains' languages, filled by card 2's liveHubs and card 7's hubFactsReader through Config.Languages.FarmOf, and card 11 shows them on the yes. The peer setup script installs them all, so a lacking line names lym peer start and its printed script alone. This amends D3, which named only gate.farm.packages.

Rationale: C# is the hub's most important language and its farm needs libunwind8 and libicu-dev; with (a) every dotnet or rust farm keeps a hand-run sudo apt-get step beside lym peer start, two routes for one job, while (b) makes the one start step install everything the farm's gates need.

## Constraints

- PATTERN-gate-farm's sandbox, never-root and both-sides-approve clauses keep holding; D8's keys command, which sshd runs as the farm user and never as root, and D9's root steps state how.
- PATTERN-lym-release holds on every channel a release travels, the peer service's included (D16).
- PATTERN-cli-cobra: `lym peer start` and `lym peer join` are cobra commands of `internal/peercli`; the peer service and the keys command are `lym farm` modes run ahead of the root.
- PATTERN-config-layers: `gate.farm.slots` leaves through a move table entry, never by a silent drop.

## Auto-mode assumptions

- D6: the entry's container is read as an unprivileged namespace container.
- D12: a machine that only serves finds peers through the peer service in place of an orch.
- D10: the Windows restart is a task at the operator's logon.
- D14: a farm server's pool is the sum of its peers' caps.
- D9, D13: a hub's OS packages are approved with the hub.

## Open risks

- `peer-watch-relea-followup-e1f1b8` depends on this task and extends D16 to the farm user's server; its body cites `internal/farmserve` paths that D2 moves.
- The live trial note `peer-machines-live-trial` describes the token flow and the peer setup script after each approval; it needs a revision once this lands, which adds D10's check that the logon task sets the port proxy with no prompt.

<!-- lym:carry-over Plan-Review -->
- Plan-Review, round 4: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/plan/round-4-review.md; fixer report: _lym/reviews/plan/round-4-fixer-report.md.
  - lacking-lines-promise-installs-offer-never-carries (class decision, severity BLOCKING, open in rounds 4)
<!-- /lym:carry-over Plan-Review -->

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F10 (class decision, severity LOW, open in rounds 2)
  - link-opens-on-claimed-name-and-key (class design, severity MEDIUM, open in rounds 1, 2)
  - production-peer-service-test-flags-bind-loopback (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D2: `farmwire`'s route test keeps holding that tier runs reach the farm only from the listener to the server, with the moved packages and the peer service on its allowed list; `tier0`.
- D3: a `tier1` contract test in lym runs the same jobs through lym's job implementation and the module's stand-in and finds the same result frames;
  another builds `hubforge` hubs for each of the stand-in's named fact sets and finds that lym's reader, built on `hubregistry` and `configengine`, returns that set.
- D12: two peer services on one test network with a recorded tailnet status meet and each records the other's offer as pending, re-reading a status that had no addresses at start;
  a pending offer grants no lease and leaves an approved entry unchanged, and an offer with no host is recorded with the dialled address; `tier1`.
- D12: the pending caps drop an address's own oldest offer and keep its key, and expiry drops an offer and keeps its key;
  past 256 marked keys the oldest with no pending offer goes, the key of an approved peer or a handed-out token stays,
  and no address evicts another's offer; `tier0`.
- D12: the peer service binds no address outside the tailnet addresses it read, or outside the proxied address in a WSL distribution,
  and off WSL it refuses a connection from an address of another tailnet user or of a tagged peer; `tier0`.
- D13: both machines derive the same pairing code from the two offers, and a changed key changes it, while a pin made by the first yes does not; `tier0`.
- D13: `lym peer approve <machine>` refuses with no terminal, under a strand, in a tent and while two pending offers name the machine;
  with a yes it approves the hubs and packages shown, pins a release key only on a machine that trusts none, and refuses an offer naming another key than the trusted one; `tier1`.
- D15: `lym peer join` names each side's lacks and the approval on each machine, approves nothing,
  and starts no peer service where no `lym peer start` started one before; `tier1`.
- D16: a test in lym, with `lymbin`, finds that a peer service installs only a verified, newer, probed release and pushes a newer one it holds; `tier1`.
- D17: `lym peer approve --offer <token>` still links two machines with no peer service running; `tier1`.
- Review: D18: `docs/gate-farm.md` describes `lym peer start`, discovery, the pairing code, the root steps run once, the restart and slots from the approval, and drops the per-approval setup reruns and `gate.farm.slots`.
- Review: D18: `docs/overview.md` names the network module and its farm consumer; the glossary and core glossary carry D18's lines.

## PATTERN changes

- `PATTERN-peer-join` — adds: Joining a peer: discovery only on tailnet addresses, granting nothing; only the operator's yes to `lym peer approve`'s pairing code approves, per hub; farm keys only via sshd's `AuthorizedKeysCommand` for the farm user; a root step never runs a file the farm user can write. (test)
- `PATTERN-gitrepo-client-boundary` — changes: Running git or writing remote-tracking refs: via gitexec/gitrepo; lym hooks only, no repo programs; only gitrepo/dotgit parse git output; fetch/pull/push under the remote-refs lock. (test) — added after Discussion (parent, 2026-12-18)
- `PATTERN-owner-machine` — changes: Starting, resuming, pushing or landing a run, or picking a pair's parent: only on the entry's owner machine, read via hubgeom's `ParentOf`; after absence, a catch-up from origin first. — added after Discussion (parent, 2026-12-18)
- `PATTERN-agent-addressing` — changes: Naming or messaging an agent: names via `internal/agentname`, messages only through creel; authority only for a trusted hub's or approved machine's orch. (test) — added after Discussion (parent, 2026-12-18)
- `PATTERN-tent-exits` — changes: Reaching out of a tent: network only via tenter's proxy; no lym credential readable; Slack within creel's daily budget; mail to untented strands only to its own hub's orch; no GitHub write but the host's `webster-reset` push. (test) — added after Discussion (parent, 2026-12-18)

## Rulings

<!-- lym:ruling arbiter-r1-942996 -->
- Ruled by arbiter on 2026-12-18, on finding F1, at round 1 at Code-Bouncer of run peer-service-pairing: Accept the gap: a link and a release push go to whoever claims an approved peer's name and public key, which off WSL only the operator's own untagged tailnet machines can reach and in WSL is the reach D12's Bound already concedes; build no key-possession proof. The fixer adds one sentence saying so to lymnet/peerservice/doc.go under Link and to pattern/PATTERN-peer-join.md under The WSL bound, and also says there that a received release still installs only once verified against the trusted key, newer and probed.
<!-- /lym:ruling arbiter-r1-942996 -->

<!-- lym:ruling arbiter-r1-50f292 -->
- Ruled by arbiter on 2026-12-18, on finding F2, at round 1 at Code-Bouncer of run peer-service-pairing: Keep the -test-listen, -test-peer and -test-recheck flags of the peer service mode: they admit loopback addresses only, and D3 and D16 ask for a test of two peer services on a lymbin-built production lym, which needs this seam. The pattern's bind clause holds for every non-loopback address. The fixer adds to pattern/PATTERN-peer-join.md under Discovery one line saying that the mode's test-only flags bind and dial loopback addresses alone, and nothing else.
<!-- /lym:ruling arbiter-r1-50f292 -->

<!-- lym:ruling arbiter-r1-236f94 -->
- Ruled by arbiter on 2026-12-18, on finding F3, at round 1 at Code-Bouncer of run peer-service-pairing: Accept the gap: after a failed tailnet status read other than no-tailscale, the last good status, its listeners and its links stand until a read succeeds, which D12's re-read on failure allows; no change.
<!-- /lym:ruling arbiter-r1-236f94 -->

<!-- lym:ruling arbiter-r2-56396a -->
- Ruled by arbiter on 2026-12-18, on finding F10, at round 2 at Code-Bouncer of run peer-service-pairing: Accept the gap as ruled at round 1 on F3: after a failed tailnet status read other than no-tailscale, the last good status, its listeners and its links stand until a read succeeds, which D12's re-read on failure allows; no change and no failed-read counter.
<!-- /lym:ruling arbiter-r2-56396a -->

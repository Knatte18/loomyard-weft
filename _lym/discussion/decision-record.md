## Goal

Find opted-in machines on the local network, and relay between two peers of one machine

Takes: From peer-join-and-roles: the join over SSH, the key proof and the rules for a known name. From peer-carried-farm-runs: the connection that carries gate runs, releases and mail. From farm-starts-own-server: releases that travel over the links alone.
Delivers: D17: whole, with lym peer join <machine> of D1, D5 and D14, and the found machines in lym peer list.
D18: whole, with the flag --relay of D1, the relay shown in lym peer list, and what a block or a forget of a relay drops.
D16: the lines role and relay.
The local network code lives in lymnet/peerservice, so no new package joins the module's layer list.
Exports: The announcement and the introduction in lymnet/peerservice, called by its own service loop.
The flag --relay and the form lym peer join <machine>, called by the operator.

## Scope

The part changes these packages:

- lymnet/peerservice (about 1050 changed lines)
- lymnet/peerengine (about 130 changed lines)
- lymnet/farmwire (about 40 changed lines)
- lymnet/farmcore (about 40 changed lines)
- internal/peercli (about 230 changed lines)
- internal/heddleengine (about 10 changed lines)
- docs (about 110 changed lines)

## Decisions

### D17 — Opted-in machines find each other on the local network

A joined machine's peer service announces itself by multicast on each network interface with a private address, the tailnet's left out.
The announcement holds a protocol label, the machine's lym name, its SSH port and a fingerprint of its host key.
It names no user, hub, role or repository.
A machine that has not joined neither announces nor listens.

- `lym peer list` shows a machine heard within the last minutes under its name, as found and not linked.
- `lym peer join <machine>` links with it by D5's steps, at the address the announcement came from.
  `lym peer join <user>@<machine>` names the login where it differs from this machine's user.
  The host key is shown for the operator to confirm, and one that differs from the announced fingerprint is refused.
- After that one join the two connect by themselves whenever they share a network.
  The announcement gives the address of the moment, and the recorded host key and peer key prove the machine.
- Two found machines that claim one name are both listed with their addresses, and a join by that name is refused,
  naming `--ssh`.
- `--ssh <destination>` stays for a network that stops multicast, and for a WSL distribution that its Windows host hides.
  `lym peer list` says when this machine cannot announce or listen.

Rationale: the operator wants machines to find each other and to choose one by name (2026-12-23).
A local network vouches for no one, unlike a tailnet, so finding a machine there links nothing before that one choice.
Bound: anyone on the network sees that a machine with that name runs lym.
A forged announcement gets at most a line in the list and an SSH dial, which the unconfirmed host key stops.

### D18 — A machine linked with both ends may relay between them

A machine joined with `--relay` connects two of its peers that have no link of their own.
It introduces each of them to the other: name, public key and role, over the links it has proved.
The two then open their connection through it.

- The key proof and the encryption of D3 run between the two ends.
  The relay passes the bytes on and can neither read nor change them.
- The relayed connection carries what a direct one does: gate runs, releases and mail.
  Each end enforces its own role (D2), so the relay's own role lets nothing through and holds nothing back.
- The relay runs nothing for either end and lends no run slot.
- An introduced key counts as recorded once a connection has proved it.
  The rules of D3 for a known name and a new key hold, and an introduction never replaces a key or a name already recorded.
- A machine introduces only peers it is linked with directly, so a route never passes two relays.
- An introduced peer is recorded with the relay that introduced it, and `lym peer list` shows it as `via <relay>`.
  Another relay may carry it later, since the key proves it.
  An end that blocks or forgets the relay drops the peers it knows through that relay alone.
- A block of the introduced machine itself (D8) holds whichever relay introduces it.
- When the relay goes away the relayed runs end with no verdict, and go the way a failed farm attempt goes today.
  `lym peer list` and the refusal name the relay that is away.
  A direct link that comes up takes the next run, and an active one finishes where it is.

Rationale: a machine that cannot join the tailnet reaches a farm there through one that shares its local network
(the operator, 2026-12-23).
The relay is off until the operator turns it on, since it opens a way between two networks.
Bound: both ends take the relay's word for who the other one is.
A machine served through it gains no more than the relay itself could get by sending runs in its own name,
except on a farm whose `--farm-for` names machines, where the introduced one must be named too.

### D16 — The glossary follows

These lines change in `internal/heddleengine/glossary.md`, and in the core file where a term has a line there:

- **peer**: a machine linked with this one after both were opted in,
  which exchanges gate tier runs with it as their roles allow.
  Never: node, cluster member, mesh member.
- **opt-in**: the operator's `lym peer join` on a machine, which lets it be found and link with peers.
  Never: approval, pairing.
- **role**: what an opted-in machine does for its peers: sends, farms, relays, any of them or none, and for whom it farms.
  Never: mode.
- **relay**: an opted-in machine that carries encrypted traffic between two of its peers that cannot reach each other.
  Distinct from the run relay. Never: proxy, gateway.
- **peer service**: the operator's process on an opted-in machine that finds peers, holds the links
  and carries gate runs, releases and mail over them. Never: daemon, agent.
- **pairing code**: removed.

## Constraints

- Today's `farmwire` has a keyed MAC and no encryption,
  so no connection of it may cross a network outside Tailscale or SSH.
  A proven connection between two peer services adds its own encryption (D3), and still crosses no other network.
- An unprivileged user namespace refuses the `noswap` mount option of tmpfs, so D13 cannot use it in own-user mode.
  Observed on Linux 7.3.0: `unshare -Urm` mounts a plain tmpfs and refuses one with `-o noswap`.
- `MemorySwapMax=` sets the cgroup's swap limit, systemd.resource-control(5), added in version 232.
  It needs the memory controller delegated to the user manager, observed on systemd 259 as `cpu memory pids`.
  `internal/proc/memorycap_linux.go` already caps local scopes this way.
  A cgroup is charged for the tmpfs pages its processes write, kernel cgroup-v2 documentation, section Memory.
- Each node of `tailscale status --json` holds a string `ID`, observed on tailscale 1.106.6.
  The recording in `lymnet/tailnet/testdata/status.json` was cut without it, so it gains the field.
- A farm in WSL already dials a sender's tailnet address,
  as `docs/gate-farm.md` describes under "Reaching the farm away from home".
- The port proxy hands a WSL distribution every connection from the Windows host's address,
  so no rule there may rest on a source address.
- `lymnet` imports no lym package, and its network layer never its farm layer.
  The peer service hands farm connections on through an interface.
- This design adds no check of being inside a tent.
- This design run starts no gate on another machine.
  Neither it nor the run that builds the design changes a peer, serve or farm setting on a real machine.

## Auto-mode assumptions

None.

## Open risks

- Whether multicast passes on the operator's own networks was not tried; `--ssh` is the way when it does not.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - discovery-rule-text-contradicts-relay-learning (class consistency, severity MEDIUM, open in rounds 1)
  - farmwire-doc-omits-relay-frames (class consistency, severity MEDIUM, open in rounds 1)
  - forged-announcements-crowd-out-real-machines (class design, severity MEDIUM, open in rounds 1)
  - two-relays-replace-each-others-links (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D17: the same flow finds the other service by its announcement, lists it as not linked, and links only after the join by name.
  A changed address reconnects with no new join, and a wrong host key is refused.
  A machine that has not joined announces nothing.
- D18: a second flow at `tier1` runs three peer services, where the first and the third reach only the middle one.
  With `--relay` a gate run passes from the first to the third, and without it neither learns of the other.
  A relay that changes one byte has the connection ended, and stopping the relay ends the run with no verdict.
  An introduction under a known name with another key is refused, and so is one of a blocked machine.
- Review: D16 the glossary lines read as D16 gives them, and no message or doc calls a machine approved.
- Review: D17, D18 `docs/gate-farm.md` says what an announcement shows on a network and what a relay can and cannot see.
- D17: OSL46 joins on the same LAN as Neve, each lists the other by name, and one `lym peer join <machine>` links them.
  If multicast does not pass there, `--ssh` does it.
- D18: Neve relays, and a gate call from OSL46 runs on Septim through it.
  With Neve off the LAN, the next call names the relay that is away.
- D7: a later release reaches every machine over the links, OSL46's through the relay.
  A second trial link is made the other way round, from the machine already in the group.

# Find joined machines on the local network and relay between two peers

Two ways to link machines that the tailnet does not connect.
Joined machines on one local network find each other, so the operator links them by name instead of by SSH destination.
A machine that cannot join the tailnet reaches a farm there through a machine that both are linked with.
The guide is `docs/gate-farm.md`.

## Finding on the local network

- A joined machine announces itself by multicast on each interface with a private IPv4 address, and listens there.
  The announcement holds a protocol label, the machine name, the SSH port and the SSH host key fingerprint.
- `lym peer list` shows the machines heard and not linked under `found`,
  and under `local_network` why this machine cannot announce or listen.
- `lym peer join <machine>` or `lym peer join <user>@<machine>` links one over SSH after the operator confirms its host key.
  A host key other than the announced one is refused, and so is a name that two machines claim.
- After that the peer is found at its new address with no new join,
  and only the recorded host key and peer key count.
- A WSL distribution behind its Windows host takes no part.
  A machine with no SSH server hears others but is not announced.
  `lym peer join --ssh <destination>` covers both, and networks that stop multicast.

## Relaying between two peers

- `lym peer join --relay` makes a machine introduce the peers it is linked with to each other,
  and carry connections between those that have no link of their own.
  It is off until the operator turns it on, and `--relay=false` turns it off.
- The two ends prove their keys to each other and encrypt end to end,
  so the relay sees who talks, when and how much, and can neither read nor change what passes.
- Such a link carries gate runs, releases and mail.
  Each end enforces its own role, and the relay runs nothing and lends no run slot.
- `lym peer list` shows the peer as `via <relay>`.
  A direct link takes over when one comes up, and a relayed farm connection moves once no gate call uses it.
- Blocking or forgetting a relay also drops the peers known through it alone.
  A blocked machine stays out whichever relay introduces it.
- When the relay goes away, runs through it end with no verdict,
  and `lym peer list` and the next gate call name the relay that is away.

## Design points for review

- **Trust in a relay:** both ends take the relay's word for who the other one is.
  An introduction never replaces a recorded name or key.
  A farm with `--farm-for all` runs tier runs for every machine its relays introduce;
  one that names its senders must name an introduced machine too.
- **Forged announcements:** a forged one links nothing.
  The list of heard machines is bounded in total and per source address,
  but a sender that forges many, or copies a machine's announcement, can still hide that machine from a join by name.
- **One relayed hop:** a relay introduces only peers it is linked with directly,
  and each peer may hold a bounded number of relayed connections through it.
- **Older builds:** introductions and relay frames go only to a peer whose link says it takes them.
- **A restarting relay:** a peer service that restarts for a new `lym` does not wait for the runs it relays between other machines.

## To check by hand

Not tried on real machines:

- Two machines on one LAN each list the other by name, and one `lym peer join <machine>` links them.
  Whether multicast passes on the operator's networks is unknown; the integration tests use a stand-in network.
- With one of them relaying, a gate call from a machine off the tailnet runs on a farm on the tailnet,
  and with the relay off the LAN the next call names it as away.
- A later release reaches every machine over the links, the one behind the relay included.
- A second trial link, made the other way round from the machine already in the group, also works.

To check in the code and docs:

- With two relays reaching one machine, `openRelayed` in `lymnet/peerservice/relay.go` tries one at a time,
  so that two links do not replace each other. No test covers two relays.
- Forged announcements keep real machines out of the found list, or a peer's new address untried,
  no further than the limit stated above (`hear` and `chooseAddresses` in `lymnet/peerservice/localnetwork.go`).
  No test sends a flood of them.
- The discovery rule in `pattern/PATTERN-peer-join.md` and the matching text in `docs/gate-farm.md`
  agree with how a peer is learned through a relay.
- The protocol description in `lymnet/farmwire/doc.go` covers the relay frames and relayed connections.

One changed test was not run: `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor` in `cmd/lym`.
Run it with `lym gate test --tier 0 ./cmd/lym -- -run '^(TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor)$'`.

## Merge danger

**Door:** one-way
**Blast radius:** peers

The peer record gains fields for the relay role, the relays of a peer and the announced host key,
and a revert leaves the entries that a join by name or a relay wrote.

# Find joined machines on the local network and relay between peers

Until now two machines linked only over one tailnet, or over an SSH login the operator spelled out with `--ssh`.
This change lets joined machines find each other on a local network,
and lets one machine connect two of its peers that cannot reach each other.
A machine that may not join the tailnet can so use a farm there, through a machine that shares its local network.

## On the local network

- The peer service of a joined machine announces itself by multicast every minute,
  on each interface with a private IPv4 address, and listens there.
  The announcement holds a protocol label, the machine's name, its SSH port and its host key fingerprint, and nothing else.
  A machine that has not joined neither announces nor listens.
- `lym peer list` shows each machine heard within five minutes and not linked, with the join that links it.
  It also says why this machine cannot announce itself or hear others.
- `lym peer join <machine>`, or `<user>@<machine>`, links one over SSH after the operator confirmed its host key.
  A key that differs from the announced fingerprint is refused before any login, and so is a name two host keys claim.
- Later logins go to wherever that host key is announced now, so a changed address needs no new join.

## Through a relay

- `lym peer join --relay` has a machine introduce its directly linked peers to each other and join their connections.
  `--relay=false` ends it, and it is off by default.
- The two ends prove their keys and encrypt end to end, so the relay can neither read nor change what passes.
  Gate runs, releases and mail pass as over any link, and each end enforces its own role.
- An introduction never replaces a recorded key or name, and a block holds whichever relay introduces the machine.
  Blocking or forgetting a relay also drops the peers known through it alone.
- The list shows such a peer as `via <relay>`.
  When the relay is away, the list and a gate call that finds no farm name it.
- A direct link takes over for the next run once one comes up, and an active run finishes where it is.

## Decisions to review

- An announcement is taken as a hint and never as proof: it links nothing and writes nothing to the peer record.
- A machine with several addresses under one host key counts as one machine, reached where it was heard last.
- Of two introduced machines, the one whose name sorts first opens the connection.
  Keys differ per pair of machines, so each end first tells the relay which key it uses toward the other.
- A peer whose relay is away stays a live peer of the hub.
  Dropping it would restart the hub's farm listener each time a relay came or went.
- Both ends take the relay's word for who the other one is.
  A farm that names its senders must name the introduced one too; one that farms for `all` takes it as it is.
- Every WSL distribution neither announces nor listens, since its Windows host hides it; `--ssh` links it.

The glossary gains `role` and `relay`, and its `run relay` line now tells the two relays apart.
`docs/gate-farm.md` says what an announcement shows on a network and what a relay can and cannot see.

## To check by hand

No test sends a multicast packet on a real network or logs in to a found machine through a real `ssh`.

- Join a laptop on the same local network as a farm's neighbour machine.
  Each should list the other, and one `lym peer join <machine>` should link them.
  Where multicast does not pass, `--ssh` should.
- Move one of the two to another address, and see that they link again with no new join.
- Turn `--relay` on at the middle machine, and run a gate call from the laptop on a farm that only the middle one reaches.
  Take the middle machine off the network, and see that the next call names it as away.
- Push a release, and see that it reaches the laptop through the relay.

## New tests

- `TestARelayConnectsTwoPeersThatReachOnlyIt`, in `lymnet/peerservice/relay_integration_test.go`:
  three peer services of which the outer two reach only the middle one, which no test covered.
- `TestMachinesOnALocalNetworkFindEachOtherAndLinkByOneJoin`, in `lymnet/peerservice/localnetwork_integration_test.go`:
  announcements, what is found from them and the host key check, which no test covered.
- The case `ABlockedOrForgottenRelayTakesThePeersKnownThroughItAlone`, in `lymnet/peerengine/pending_test.go`:
  which peers leave the record with their relay.

## Merge danger

**Door:** one-way
**Blast radius:** peers

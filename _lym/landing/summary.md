# Carry farm connections between peer services, and serve with swap on

Two linked machines now talk only through their peer services, farm runs included.
A hub's farm listener takes farm connections on a unix socket, `.lym/farm/farms.sock`, and opens no TCP port.
The farm server takes them on `farm.sock` in its status directory, only from the user its machine's peer service runs as.
The peer services carry the bytes between those two sockets over a connection of their own,
which opens with the same key proof as a link, names one hub and is encrypted.

What this gives a user:

- A machine that takes no inbound connection, such as a laptop behind a managed firewall, both sends and takes runs
  once it links over SSH to a machine it can log in to.
- Peers linked over SSH alone can run each other's gates; before, runs needed a tailnet.
- No firewall rule, listen address or transport choice is needed for the farm connection.
- An own-user machine serves while its swap is on.

Removed: the direct dial to the listener with its candidate addresses, the reverse forward with its pinned and parked ports,
the relay session per hub of an own-user machine, the kept copies of the server binary at the hub,
the handoff between two starts of a farm server, and the stored pairings.

## Design decisions

- On a tailnet the machine that sends runs opens the farm connection.
  Over SSH the machine that holds the login opens every session, and the other asks for one over the link.
- The hub's farm token travels over the encrypted link, and the farm machine holds it in memory alone.
  The listener and the farm server still prove it to each other, unchanged, inside the carried connection.
- A link names only hubs whose `gate.farm.enabled` is true and that admit the other machine.
- The sender's peer service keeps one farm connection per hub and peer while the hub's listener answers.
  It tries a lost one again after a wait that starts at a second and doubles to half a minute.
  A pairing that arrives after the connection it belongs to costs one such retry.
- A peer service that ends or restarts, as after an install, cuts the runs it carries.
  They end with no verdict and are treated as any failed farm attempt.
- `lymnet/peerservice` reaches either end through its `FarmEnd` interface, so it imports no farm package.
- One farm server serves every peer, so a start beside a running server changes nothing and exits.
- The sender's login still starts and updates the farm user's server, but hands it no pairing.
- `gate.farm.listen` and `gate.farm.transport` still load and decide nothing.
- The sshd drop-in still holds `AllowTcpForwarding remote`, so no machine needs a new root step.
  The key line of each peer is what refuses forwards, and a test against a real sshd holds that.
- The user unit of an own-user server sets `MemorySwapMax=0`.
  The swap probe passes when no swap is on, or when the server's cgroup or one above it holds `memory.swap.max` 0.
  A start without a unit is refused while swap is on, and a farm user's server still needs swap off.

## Upgrading

Both machines must run this build: a peer on an earlier one takes no farm connection, and the log says so.
A farm server that starts removes the pairings an earlier build stored.
Two leftovers stay on disk and are read by nothing:
the hub's `.lym/farm/lymfarm-bin` directory and the `forwards` directory beside the peer record.

## Tests

One top-level test is new, since none linked two peer services over SSH:
`TestFarmConnectionsCrossBothWaysOverOneLogin` in `cmd/lym`.
It runs two peer services over a real local sshd where one side alone can log in, through the built `lym peer link`.
A farm connection passes each way, and a hub with its farm off is not named to the peer.
The tailnet way is covered inside `TestJoinedMachinesLinkAndNoOtherDoes`.

These tests are deleted with the code they covered:

- `TestPickListenAddress`, `TestNewFarmPairing`, `TestFarmCandidates`, `TestFarmForwardCommand`
  and `TestPruneFarmServersKeepsOnlyTheBuildsInUse` in `internal/gatecli`
- `TestRunKeepsItsForwardSession` in `lymnet/farmlisten`
- `TestHandoff`, `TestALinksPairingIsTakenOnlyFromItsOwnPeerAndHub`, `TestAPairingThatRenamesTheFarmClosesTheHeldConnection`
  and `TestARevokedKeysHeldForwardKeepsItsPortsParked` in `lymnet/farmserve`
- `TestAForwardClaimedByOneHubNamesItToAnother` in `lymnet/peerengine`

`TestAServerOutlastsItsListenerAndRefusesAStartBesideIt` replaces `TestServerDialsTheNextCandidateAndFollowsAMovedListener`.
`TestTheRefusalOfAnUpdateNamesWhatStandsBeforeIt` replaces `TestBeginRefusesWhileTheFarmDrains`.

## Not run

- `TestPeerLinkFlows`, `TestFarmListenerLifeCycle`, `TestFarmLeaseFlowsOnOneLiveFarm` and `TestFarmWorktreeFlowsOnOneLiveFarm`
  in `internal/gatecli`: they are changed and compile, and are marked to run at the landing alone.
- On a real laptop: a run served while `/proc/swaps` lists its swap file and the server's cgroup holds `memory.swap.max` 0,
  after which the server's `memory.swap.current` reads 0.
- Two real machines, on a tailnet and over SSH, with a WSL distribution at one end.

## Merge danger

**Door:** one-way
**Blast radius:** farm

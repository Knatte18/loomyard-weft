# Carry farm connections between peer services; serve with swap on

Two linked machines now talk only through their peer services.
The farm listener and the farm server open no TCP port and dial no address.
Each takes farm connections on a unix socket from its machine's peer service.
Before this, the farm dialled the listener, or reached it through a reverse SSH forward,
so the hub's machine had to take inbound connections or keep a separate transport.

## What changes

- The peer services keep one farm connection per hub and peer.
  It opens with the key proof of a link, names the hub and is encrypted.
- Over a tailnet the hub's machine dials.
  Over SSH the machine that holds the login opens every session, so gate runs now go either way over an SSH-only link.
- The hub's farm token travels over the link, and the farm machine keeps it in memory alone.
  A link names only the hubs whose `gate.farm.enabled` is true and that admit the other machine.
- A lost farm connection is retried, after one second doubling to 30.
  A peer service that ends or restarts cuts the runs it carries, and each goes the way of a failed farm attempt.
- `lym gate farm start` sends the word `start` alone.
  The farm user's server is still started and updated through the sender's login.
- An own-user farm server can serve while swap is on: its systemd unit sets `MemorySwapMax=0`.
  A start is refused while swap is on when the user manager lacks the memory controller, or when no unit is used.
  No unit limits a farm-user server's swap, so the way forward there stays turning swap off.

## Removed

- The direct dial to the listener, the reverse forward with its pinned loopback ports,
  the own-user relay session per hub, and the handoff between two server starts.
- The line an own-user setup had the sender's peer service write into `~/.ssh/authorized_keys`.
- Stored pairings: a starting farm server deletes the ones an earlier build wrote.
- The `--listen` flag of `lym gate farm pair`, so a command line that passes it now fails.
- The `forward` object in `lym gate status`.
- `gate.farm.listen` and `gate.farm.transport` no longer decide anything.
  Both stay in the config template.

## Design notes

- `lymnet/peerservice` hands a connection on through the `FarmEnd` interface,
  which `farmlisten.FarmSocket` and `farmserve.FarmServer` implement.
- The farm server takes a connection on its socket only from the user the peer service runs as,
  and takes the peer's name from the proven key.
- With swap off the disk for the server's cgroup, the farm's memory cannot be paged out,
  so a full RAM root presses on the machine's other programs.
  A laptop that hibernates still writes the RAM root to disk.
- The old direct dial and forward are gone, so both machines of a farm need this build.

## To check or run by hand

- **A real laptop with swap on** (`lymnet/farmserve/units.go`, `noSwapSetting`):
  no run has been served there through the unit.
  Serve one and confirm that `/proc/swaps` lists the swap, the server cgroup's `memory.swap.max` is 0
  and its `memory.swap.current` reads 0 afterwards.
- **Leftovers of the reverse forward** (`lymnet/peerengine/setup.go`):
  the root setup script still sets `AllowTcpForwarding remote` and records a boot id that nothing reads.
  The key line of each peer already refuses a forward.
- **Two hubs of one origin** (`lymnet/peerservice/farmkeep.go`): each now gets its own farm connection, keyed by hub name.
  No test covers two such hubs when the farm side dials.
- **A unit changed but not reloaded** (`lymnet/farmserve/units.go`, `Keep`):
  it is now reloaded and not trusted to limit swap, but no test drives `NeedDaemonReload=yes`.
- **Tests added or edited here that were not run:**
  - In `cmd/lym`, `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor` and `TestNetworkModule_EachConcernHasItsOwner`:
    `lym gate test --tier 0 ./cmd/lym -- -run '^(TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor|TestNetworkModule_EachConcernHasItsOwner)$'`
  - In `internal/gatecli`, `TestFarmLeaseFlowsOnOneLiveFarm`, `TestFarmListenerLifeCycle`,
    `TestFarmWorktreeFlowsOnOneLiveFarm` and `TestPeerLinkFlows`:
    `lym gate test --tier 1 ./internal/gatecli -- -run '^(TestFarmLeaseFlowsOnOneLiveFarm|TestFarmListenerLifeCycle|TestFarmWorktreeFlowsOnOneLiveFarm|TestPeerLinkFlows)$'`

## Merge danger

**Door:** one-way
**Blast radius:** farm

## Goal

Peer services carry every gate run over one proven connection, and a farm serves with swap on

Takes: From peer-join-and-roles: the proven, encrypted connection of lymnet/farmwire, the role in the peer record, and the SSH link with its forced command lym peer link.
Delivers: D6: whole. The hub's listener opens no TCP port and takes farm connections from its peer service over a unix socket, as the farm server does; the hub's token travels over the link; the direct dial, the reverse forward with its pinned ports and the own-user relay session per hub go; stored pairings are removed.
D3: the encryption of each farm connection between two peer services.
D5: farm connections in both directions over sessions the side with the login opens.
D13: whole, with its passage in docs/gate-farm.md.
The farm user's server is still started and updated by the sender's login in this part, which hands over no pairing; farm-starts-own-server replaces that.
gate.farm.listen and gate.farm.transport lose their readers here and stay in the template until farm-hub-one-switch retires the four keys together, as the one criterion of D12 tests them.
Exports: The interface through which lymnet/peerservice hands a farm connection on, implemented by lymnet/farmlisten and lymnet/farmserve and wired in cmd/lym's existing peer service entry through lymnet/farmserve.
The unix sockets of the hub listener and the farm server, dialled by lymnet/peerservice.

## Scope

The part changes these packages:

- lymnet/peerservice (about 650 changed lines)
- lymnet/farmlisten (about 300 changed lines)
- lymnet/farmserve (about 450 changed lines)
- lymnet/farmwire (about 50 changed lines)
- lymnet/testkit/farmkit (about 80 changed lines)
- internal/gatecli (about 150 changed lines)
- internal/peercli (about 80 changed lines)
- docs (about 130 changed lines)
- pattern (about 40 changed lines)

## Decisions

### D6 — One kind of connection carries everything, opened by the side that can

Two linked machines talk only through their peer services.
Each connection opens with the key proof.
It then says what it is: the link itself, or a farm connection for one hub.

- On a tailnet either side dials the other's discovery port, and the sender opens the farm connections.
- Over SSH the side that holds the login opens every session, for both directions of gate runs.
  Each session's forced command relays it to the far peer service.
- A peer service hands a farm connection to its hub's listener or to its farm server over a local unix socket.
  The farm server takes one only from the user its machine's peer service runs as.
- The hub's farm token travels over the link, and the listener opens no TCP port.

The link names the hubs whose `gate.farm.enabled` is true, each with its origin and OS packages.
It never names any other hub.
At most one link per peer is open.
At most one link per peer is open.
Where several kinds are possible the tailnet one is used, then SSH, then a relay (D18).
A peer service that dies cuts the runs it relays.
Such a run ends with no verdict and goes the way a failed farm attempt goes today.

Rationale: today's `farmwire` authenticates and does not encrypt, so every byte now travels inside Tailscale or SSH.
A proven connection between two peer services also encrypts by itself (D3),
since a tailnet address does not tell apart the processes on its node.
Direction stops mattering, since neither end's role depends on who dialled.
This replaces the direct dial to the listener, the reverse forward with its pinned ports
and the own-user relay session per hub.
The new farm server dials no address of a pairing an earlier build stored, and removes those pairings.

### D13 — Swap no longer shuts a machine out

The own-user server's systemd unit sets `MemorySwapMax=0`.
The server, its runs and the files they write in the RAM root then stay out of swap.
The rest of the machine keeps its swap.

- The server's own swap probe passes when `/proc/swaps` lists nothing, as today,
  or when its cgroup or one above it holds `memory.swap.max` 0.
- The probe that runs before the unit starts, in the caller's cgroup, leaves swap to the server inside the unit.
  While swap is on it checks that the user manager holds the memory controller, and refuses when it does not,
  since the start would not show the refusal of the server inside the unit.
- An own-user server started without a unit is refused while swap is on.
- The way forward of both refusals is a systemd user manager that holds the memory controller, or turning swap off.
- A farm-user server has no such unit, so its way forward stays turning swap off.

Rationale: this keeps a run's files off the disk, as the probe does, with no root step on an ordinary laptop.
Bound: the farm's memory cannot be paged out, so a full RAM root presses on the machine's other programs.
`lym peer ram-root` lowers its size to 16384 MB and no further.
A laptop with little more memory than that is a poor farm.
A laptop that hibernates writes the RAM root to disk with the rest of its memory.
This record assumes that the cgroup's limit does not stop that; it was not tried.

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F10 (class decision, severity LOW, open in rounds 1)
  - F5 (class decision, severity MEDIUM, open in rounds 1)
  - d13-laptop-swap-criterion-not-run (class decision, severity MEDIUM, open in rounds 1)
  - daemon-wakeups-pattern-lists-deleted-loops (class consistency, severity MEDIUM, open in rounds 1)
  - deleted-tests-lack-loosened-check-trailers (class consistency, severity MEDIUM, open in rounds 1)
  - lym-files-pattern-describes-removed-state (class consistency, severity MEDIUM, open in rounds 1)
  - same-origin-hubs-share-farm-key (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D5, D6: one new flow test at `tier1` runs two peer services over a real local sshd.
  Only one side can log in, and a farm connection passes in each direction.
  A hub with `gate.farm.enabled` false is not named to the peer.
  No existing test links two peer services over SSH.
- D13: the probe table in `lymnet/farmserve` covers swap on with the limit, passing, and swap on without it, refused.
  The own-user start test covers a start through the unit on a machine with swap on.
- Review: D13 `docs/gate-farm.md` says what swap means for a farm, with and without the systemd unit,
  and that a laptop that hibernates writes the RAM root to disk with the rest of its memory.
- D13: a laptop serves a run while `/proc/swaps` lists its swap file and the server's cgroup holds `memory.swap.max` 0.
  The server's `memory.swap.current` reads 0 afterwards.

## PATTERN changes

- `PATTERN-gate-farm` — changes: Peer tier runs: only `farmlisten` to `farmserve` over `farmwire`, carried by the two peer services inside Tailscale or SSH; each machine enforces its own role; only the run's inputs travel; RAM and loopback only, no `/run`, vsock or root. (test)

## Rulings

<!-- lym:ruling arbiter-r1-6c2500 -->
- Ruled by arbiter on 2026-12-24, on finding F5, at round 1 at Code-Bouncer of run peer-carried-farm-runs: Keep the code and accept the D13 laptop criterion as an unproven gap at landing; the operator measures it at the first laptop deploy.
  Follow-up work outside the run, filed as the board note peer-carried-far-followup-6c2500 (Measure on a real laptop that a farm server under its unit uses no swap).
<!-- /lym:ruling arbiter-r1-6c2500 -->

<!-- lym:ruling arbiter-r1-cff50d -->
- Ruled by arbiter on 2026-12-24, on finding F10, at round 1 at Code-Bouncer of run peer-carried-farm-runs: Keep \`AllowTcpForwarding remote\` and the recorded boot id in the root setup script; \`restrict\` on each peer's key line already refuses a forward.
  Follow-up work outside the run, filed as the board note peer-carried-far-followup-cff50d (Drop the unused remote forwarding setting and boot id from the peer setup script).
<!-- /lym:ruling arbiter-r1-cff50d -->

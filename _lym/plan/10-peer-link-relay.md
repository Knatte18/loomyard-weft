# Card 10 — peer-link-relay

**Create:**
- `plan:internal/peerengine#LinkHubs` -> `const LinkHubs = "hubs"`
- `plan:internal/peerengine#LinkHub` -> `const LinkHub = "hub"`
- `plan:internal/peerengine#ConnectionEnv` -> `const ConnectionEnv = "SSH_CONNECTION"`
- `plan:internal/gatecli#RelayFarmLink` -> `func RelayFarmLink(ctx context.Context, location *lymcwd.Location, peer string, in io.Reader, out io.Writer) error`
- `plan:internal/peercli#linkedHub` -> `type linkedHub struct`
- `plan:internal/peercli#liveHubs` -> `func liveHubs() ([]linkedHub, error)`
- `plan:internal/peercli#runLink` -> `func runLink(ctx context.Context, in io.Reader, out io.Writer, d deps, peer string) int`
- `plan:internal/peercli#TestPeerLinkRefusesAllButAnApprovedPeersHub` -> `func TestPeerLinkRefusesAllButAnApprovedPeersHub(t *testing.T)`

**Edit:**
- `internal/peercli#deps`
- `internal/peercli#productionDeps`
- `internal/peercli#newCommand`
- `internal/peercli#newHarness`
- `internal/peercli/doc.go`
- `pattern/PATTERN-cli-cobra.md`

**Extends:**
- `internal/gatecli/farmdoc.go`
- `internal/peerengine/doc.go`
- `docs/overview.md`

**Uses:**
- `internal/gatecli/doc.go`
- `internal/gatecli#ensureFarmListener`
- `internal/gatecli#readFarmToken`
- `internal/gatecli#readListener`
- `internal/gatecli#runningBinaryDigest`
- `internal/hubregistry#Records.Live`
- `internal/hubgeom#PrimeOfHub`

**After:**
- `4-start-word`
- `8-live-peers`

**Intent:** Add `lym peer link <peer>`, the forced command under which an own-user runner reaches this machine's hubs (D5).

The verb has the internal audience, reads `SSH_ORIGINAL_COMMAND` and takes two commands:

- `hubs` answers the envelope `{"ok":true,"peer":{"hubs":[<shortname>…]}}`.
  It names each live hub of the machine's record of hubs whose `gate.farm.enabled` is on and whose `gate.farm.peers` names the peer.
- `hub <shortname>` writes the hub's pairing as one JSON line, its token included, and then relays stdin and stdout to the hub's listener.

`runLink` refuses in this order, each with its way forward, as the usual error envelope on stdout, which the runner reads as the cause:

1. Inside a tent, through `deps.inTent`; the way forward is that sshd runs the verb for the peer.
2. Without both `SSH_ORIGINAL_COMMAND` and `SSH_CONNECTION` set; the same way forward.
3. A peer this machine's record does not approve, which a key line left behind by a failed edit still reaches.
   The way forward is `lym peer offer` on the peer and `lym peer approve` here.
4. A command other than the two, naming them.
5. A hub no live entry names, one whose `gate.farm.enabled` is off, and one whose `gate.farm.peers` does not name the peer.
   The last two name the `lym config gate --set` from the hub's prime that admits it.
   For `gate.farm.peers` that is the names the key holds already with the peer's added, since a set replaces the list.
   A hub that names the peer only by `gate.farm.ssh` is refused too.

`liveHubs` reads `hubregistry.Records.Live` under the user state directory, each hub's prime through `hubgeom.PrimeOfHub` and its gate config.
A hub that does not read is left out of `hubs` with a logged cause.
Both commands take their facts from it, and it is a field of `deps`, so a test hands in hubs of its own.
A second new field, `sshSession`, returns the values of the two environment variables, so no test sets the process's environment.
Two live hubs of one shortname are refused under `hub`, as `hubregistry` refuses them for mail.

`RelayFarmLink`, in `internal/gatecli/farmlink.go`, first refuses a hub that is not paired: its `gate.farm.listen` is empty or its token does not read.
The way forward is `lym gate farm pair` from that hub's prime.
`hubs` still lists such a hub, as D5 defines the list, so the runner's cause names the step.
It then starts the hub's listener as a gate call does, through `ensureFarmListener`.
That listener reads its toolchain on the `PATH` of the approving `lym`, which the forced command sets, as a gate call's does,
since `runFarmListen` reads the toolchain in its own environment and a bare `PATH` is never repaired from inside.
An error before the pairing is written goes out as `runLink`'s envelope.
It reads the listener's record and dials its address, on the loopback for a listener on every interface.
It writes the pairing `hubFarmPairing` builds, with that address as its candidate, since a pairing must name one; the runner dials none.
It then copies both ways until either side ends, and closes the other.
It sits in gatecli so that `peercli` needs no import of `farmwire`, and the list in `TestFarmRunRoute` stays as it is.
`pattern/PATTERN-cli-cobra.md`'s `peercli` bullet gains `selfexec`, `gatecli`, `hubregistry` and `hubgeom`.

What the verb lets through: a local caller of the operator's user that sets both variables gets a hub's pairing, which that user's own files hold already.
A peer's login gets the pairing and the listener of a hub that names it, and nothing else of the machine.

`TestPeerLinkRefusesAllButAnApprovedPeersHub` is tier0 over `runLink` with `deps` built by hand, in `cli_test.go`.
One table holds a tent, a missing variable, an unapproved peer, another command, a hub that is off and one that does not name the peer.
Its last row is `hubs`, which lists the one hub of three that is on and names the peer.
The relay itself is driven by the tier1 acceptance test in `internal/gatecli`.
It adds under 0.1 seconds.

**ImpactSummary:** One new internal verb that no login reaches until approve writes its key line.

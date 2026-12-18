# Card 8 — offer-exchange

**Create:**
- `lymnet/peerservice/testmain_test.go`
- `lymnet/peerservice/discovery_test.go`
- `lymnet/peerservice/meeting_integration_test.go`
- `plan:lymnet/farmwire#FramePeerHello` -> `const FramePeerHello FrameType = 25`
- `plan:lymnet/farmwire#FramePeerOffer` -> `const FramePeerOffer FrameType = 26`
- `plan:lymnet/farmwire#PeerHello` -> `type PeerHello struct`
- `plan:lymnet/farmwire#PeerOffer` -> `type PeerOffer struct`
- `plan:lymnet/peerservice#Discovery` -> `type Discovery struct`
- `plan:lymnet/peerservice#Discovery.Run` -> `func (d *Discovery) Run(ctx context.Context) error`
- `plan:lymnet/peerservice#Discovery.exchange` -> `func (d *Discovery) exchange(ctx context.Context, conn net.Conn, dialled netip.Addr) error`
- `plan:lymnet/peerservice#Discovery.ownOffer` -> `func (d *Discovery) ownOffer(peer string, host string) (peerengine.Offer, error)`
- `plan:lymnet/peerservice#needsApproval` -> `func needsApproval(record peerengine.Record, offer peerengine.Offer, trustsNoKey bool) bool`
- `plan:lymnet/peerservice#statusRecheck` -> `const statusRecheck = time.Minute`
- `plan:lymnet/peerservice#statusRetry` -> `const statusRetry = 10 * time.Second`
- `plan:lymnet/peerservice_test#machine` -> `func machine(t *testing.T, name string) peerengine.Dirs`
- `plan:lymnet/peerservice_test#TestDiscoveryBindsOnlyTheTailnetAddressesItReadAndAnswersOnlyItsOwnUser` -> `func TestDiscoveryBindsOnlyTheTailnetAddressesItReadAndAnswersOnlyItsOwnUser(t *testing.T)`
- `plan:lymnet/peerservice_test#TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending` -> `func TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending(t *testing.T)`

**Edit:**
- `lymnet/farmwire_test#TestDecodePairing`
- `cmd/lym#TestFarmRunRoute`
- `cmd/lym#unboundedWaitFiles`
- `lymnet/peerservice/doc.go`

**Extends:**
- `lymnet/farmwire/doc.go`
- `pattern/PATTERN-daemon-wakeups.md`

**Uses:**
- `plan:lymnet/tailnet#Status`
- `plan:lymnet/tailnet#Status.Discovers`
- `plan:lymnet/tailnet#Status.Dials`
- `plan:lymnet/tailnet#Status.Admits`
- `plan:lymnet/tailnet#Parse`
- `plan:lymnet/peerservice#HubFacts`
- `plan:lymnet/peerengine#BuildOffer`
- `plan:lymnet/peerengine#EncodeOffer`
- `plan:lymnet/peerengine#Offer.WithHost`
- `plan:lymnet/peerengine#OfferLogin`
- `plan:lymnet/peerengine#SSHDAnswers`
- `plan:lymnet/peerengine#RecordPending`
- `plan:lymnet/peerengine#PendingOffers`
- `plan:lymnet/peerengine#DiscoveryKey`
- `plan:lymnet/peerengine#ErrPendingFull`
- `lymnet/peerengine#ReadOffer`
- `lymnet/peerengine#ReadRecord`
- `lymnet/peerengine#ReadPolicy`
- `lymnet/peerengine#Approve`
- `lymnet/netdirs#PeerDiscoveryPort`
- `lymnet/lymrelease#Trusted`
- `lymnet/lymrelease#StoreKey`
- `lymnet/testkit/netkit#StandInHubFacts`
- `lymnet/testkit/netkit#Signer`
- `lymnet/testkit/tiercheck#Require`
- `lymnet/testkit/testmain#Main`

**After:**
- `1-tailnet-status`
- `4-pending-store`
- `5-approve-from-pending`
- `7-hub-facts-reader`

**Intent:** D12's discovery and offer exchange, in `lymnet/peerservice`, and D2's admission of the peer service as a speaker of `farmwire` that carries no tier run.

`Discovery` holds `Dirs` (`peerengine.Dirs`), `Facts` (`HubFacts`), `Machine` (this machine's name), `FarmUser` (bool), `Operator` (the login name), `WSL` (bool), and the seams `Status func(ctx) (tailnet.Status, error)`, `WSLAddress func() (netip.Addr, error)`, `Listen func(ctx, address string) (net.Listener, error)`, `Dial func(ctx, address string) (net.Conn, error)`, `Port int` (0 means `netdirs.PeerDiscoveryPort`), `After func(time.Duration) <-chan time.Time` and `Now func() time.Time` (nil means `net.ListenConfig.Listen`, `net.Dialer.DialContext`, `time.After` and `time.Now`).
Off WSL a nil `Status` is a wiring fault that fails loud; in WSL `Status` is never called and may be nil, and a nil `WSLAddress` there fails loud.
`Run` runs until ctx ends:
off WSL it reads `Status` at its start and again every `statusRecheck`; a read that failed is read again every `statusRetry` until one succeeds, so a status that failed is read again before the minute is out;
with `tailnet.ErrNoTailscale` or a status that does not `Discovers` (a tagged machine, or no address yet) it listens on nothing and dials no one, logging that once per episode through `netlog` with the way forward, D17's token flow: `lym peer offer <machine> --ssh …` and `lym peer approve <machine> --offer <token>`;
otherwise it listens on the `Port` of each address of `Self` and on nothing else, closing and rebinding when a read names other addresses, and at each recheck dials `Port` on each of `Dials`;
in a WSL distribution it listens on `WSLAddress` alone, the distribution's address that D10's port proxy reaches, dials no one and reads no status.
An accepted connection off WSL whose remote address the current status does not `Admits` is closed before a byte is read or written; in WSL every connection is answered, since the proxy hands it each one from the Windows host's address (D12's bound).

`exchange` speaks `farmwire` over the connection in two steps, each frame bounded in size and time, anything else ending the connection:
first the dialling side sends a `FramePeerHello` holding `PeerHello{Machine}`, its machine name, and the answering side answers with its own, so each side learns the other's name before it builds an offer, since an offer carries this machine's key for the named peer;
then each side takes `DiscoveryKey` for the peer's name, which makes and marks the key when none exists, builds its offer through `ownOffer`, which reuses that key, and the dialler sends its `FramePeerOffer` holding `PeerOffer{Token}` first and the answerer answers with its own.
A hello naming this machine's own name ends the connection, and so does an offer read, at the first exchange and on every fresh offer of an open link (card 10), whose `Machine` differs from the hello's name or names this machine: the exchange records nothing, so a peer's many hello names grow neither the store nor the credential directory beyond card 4's caps.
`ownOffer` is `BuildOffer` for the peer's machine name with this machine's name, the mode its record and `FarmUser` give, the login from `OfferLogin` over `SSHDAnswers` of the recorded port, a host (the first IPv4 address of `Self` off WSL; none in WSL, which leaves `SSHUser` and `SSHPort` in place of `SSH`), and the hubs `Facts.Hubs()` returns now whose `Peers` names the peer, the hubs the link verb admits it to, each with its packages.
A reader error, an `OfferLogin` refusal or a `BuildOffer` refusal ends that exchange with a Warn once per episode, carrying the error, whose text names its way forward, and the next exchange tries again.
Each side reads the other's token with `ReadOffer` and, when `needsApproval` holds, records it through `RecordPending` with the connection's remote address as `Source` (`Shared` in WSL); the dialler first fills in the host it dialled through `Offer.WithHost`.
`trustsNoKey` is whether this machine trusts no release key (`lymrelease.Trusted` over `Discovery.Dirs.Release` reports false), which `Discovery` reads at each exchange.
`needsApproval` is false when the record approves the offer's machine under the offer's public key, every hub the offer names is answered, and it is not the case that `trustsNoKey` holds while the offer names a `ReleaseKey`, so an approved peer's routine exchange adds no pending offer; a hub is answered when the record accepts its origin with every offered package already in that `AcceptedHub.Packages`, or lists it in the peer's `Declined` with the packages unchanged.
It is true otherwise: a new machine, a new key, a hub added later, a package a hub added after approval, or a release key the offering machine made after approval while this machine trusts none, each of which asks for its own approval (D13, D9), and `lym peer approve <hub machine>` then goes to the pending path (card 11), which records the package or shows the key and pins it on the yes.
`ErrPendingFull` from `RecordPending` is logged once per episode with its text, which names the token flow, and the exchange goes on.
The exchange grants nothing: it never calls `Approve` and never writes the record or the policy.

`farmwire` gains `FramePeerHello` (25), `FramePeerOffer` (26), `PeerHello{Machine string}` (`json:"machine"`) and `PeerOffer{Token string}` (`json:"token"`), frozen as the other messages; `TestDecodePairing`'s `FrameTypeValues` row gains both at their values, its `FieldNames` row the messages' fields, and the test gains a `//lym:seam lymnet/farmwire#PeerHello` and a `//lym:seam lymnet/farmwire#PeerOffer` marker beside the others.
`TestFarmRunRoute`'s allowed list gains `lymnet/peerservice/`, why: "the peer service exchanges offers and releases over farmwire and carries no tier run".
The discovery loop's file joins `unboundedWaitFiles`; the daemon-wakeups background lists it: it wakes once a minute and spawns one `tailscale` per wake, its base and ceiling both a minute, so it never backs off further, and after a failed read every ten seconds until a read succeeds.
`farmwire`'s `doc.go` describes the hello and offer frames; `peerservice`'s describes discovery and its bounds.
`lymnet/peerservice/testmain_test.go` runs the package's tests through `testmain.Main`; untagged.

Tests, one file per tier, over `machine`, the test helper that returns a temp `peerengine.Dirs` whose release key is `netkit.Signer(1)`'s, stored through `lymrelease.StoreKey`, with a policy directory, and a recorded `SSHPort`:
`TestDiscoveryBindsOnlyTheTailnetAddressesItReadAndAnswersOnlyItsOwnUser`, in `discovery_test.go`, tier0, about 0.3 s, rows over `Discovery` values with a `Status` seam returning built statuses whose addresses are loopback addresses (`127.0.0.2`, `127.0.0.3`, `127.0.0.4`), a free `Port`, an `After` the test fires and `netkit.StandInHubFacts{Set: "one"}`:
the addresses handed to `Listen` are exactly the status's `Self` addresses; after a fired recheck whose status names another address it listens there alone; a failed read is read again at the next fired retry;
a tagged self listens on nothing; WSL listens on the `WSLAddress` alone, with a nil `Status`, and answers a connection from an address no status lists;
off WSL a connection the test dials with its local address bound to an address of a peer of another `UserID`, and one bound to a tagged peer of the same user, reads end-of-file with no frame, while one bound to a same-user peer reads the answering hello frame.
`TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`, in `meeting_integration_test.go`, tier1: two machines on `127.0.0.2` and `127.0.0.3` whose statuses come from `tailnet.Parse` of the recording `lymnet/tailnet/testdata/status.json`, the recorded tailnet status, with its `Self` and peer addresses replaced by the two loopback addresses, mirrored for the second machine, so each sees the other as its same-user online peer; each `Dial` seam binds its local address to its own machine's;
one machine's `Status` first returns the recording with no `Self` address and, after the test fires its recheck, the full one;
both record the other's offer as pending with the hubs of set `one`, whose peers name both machines; the one whose `WSL` is set offers no host, and the other records its offer with the dialled address filled in;
a machine that already approved the other's name with another key keeps that peer's record entry and its policy file byte for byte, with the new offer pending, and the entry `peerengine.ReadPolicy` of its file `Accepts` for that name still carries the approved `PublicKey`, never the pending one, the criterion that a pending offer grants no lease, since the farm server admits by the policy alone, which `TestAdmitNamesTheShareOrTheCauseAndWayForward` holds;
once a machine approves the other through `Approve`, the next fired recheck records no pending offer of it; after the other's hub facts gain a hub, served by a second `StandInHubFacts` set whose hub names both machines, the next exchange records a pending offer again; likewise after the other's hub facts add a package to a hub the record accepts;
two machines with no release key approve each other, a key is stored on one with `lymrelease.StoreKey`, and the next exchange records a pending offer of it on the other;
a hub the operator left out of an approval with `--hubs` records no pending offer at the next exchange, and records one again once its packages change;
a hello under one name followed by an offer naming another, or naming this machine, records nothing and leaves no key file for the offer's name.

**ImpactSummary:** Two new frame types and messages in farmwire, which the frame test pins; the discovery loop in peerservice with no caller yet; the route test admits peerservice and the wakeup scan lists its file.

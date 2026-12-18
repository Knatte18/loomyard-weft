# Card 10 — release-link

**Create:**
- `plan:lymnet/farmwire#FramePeerLink` -> `const FramePeerLink FrameType = 27`
- `plan:lymnet/farmwire#PeerLink` -> `type PeerLink struct`
- `plan:lymnet/netdirs#PeerServiceStateName` -> `const PeerServiceStateName = "peer-service.json"`
- `plan:lymnet/farmlisten#HeldRelease` -> `func HeldRelease(machine lymrelease.Machine) (lymrelease.Signed, lymrelease.Manifest, bool, error)`
- `plan:lymnet/farmlisten#SendRelease` -> `func SendRelease(conn *farmwire.Conn, signed lymrelease.Signed, pluginTar, lym string) error`
- `plan:lymnet/peerservice#Meeting` -> `type Meeting struct`
- `plan:lymnet/peerservice#ReadMeetings` -> `func ReadMeetings(dirs peerengine.Dirs) ([]Meeting, error)`
- `plan:lymnet/peerservice#RecordMeeting` -> `func RecordMeeting(dirs peerengine.Dirs, meeting Meeting) error`
- `plan:lymnet/peerservice#ErrInstalled` -> `var ErrInstalled error`
- `plan:lymnet/peerservice#Discovery.link` -> `func (d *Discovery) link(ctx context.Context, conn *farmwire.Conn, peer peerengine.Offer) error`
- `plan:lymnet/peerservice#Discovery.receiveRelease` -> `func (d *Discovery) receiveRelease(ctx context.Context, conn *farmwire.Conn, push farmwire.ReleasePush) error`
- `plan:lymnet/farmserve#peerServiceTestFlags` -> `func peerServiceTestFlags(args []string) (listen, peer string, recheck time.Duration, err error)`
- `plan:internal/farmlive_test#TestAPeerServiceInstallsOnlyAVerifiedNewerProbedReleaseAndPushesTheOneItHolds` -> `func TestAPeerServiceInstallsOnlyAVerifiedNewerProbedReleaseAndPushesTheOneItHolds(t *testing.T)`
- `internal/farmlive/peerservice_integration_linux_test.go`

**Edit:**
- `plan:lymnet/peerservice#Discovery`
- `plan:lymnet/peerservice#Discovery.exchange`
- `lymnet/farmserve#RunPeerService`
- `lymnet/farmserve#runPeerServiceMode`
- `lymnet/farmserve#RunMode`
- `lymnet/farmserve#refuseUnknownMode`
- `lymnet/farmwire_test#TestDecodePairing`
- `plan:lymnet/peerservice_test#TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`
- `lymnet/farmlisten/doc.go`
- `lymnet/farmserve/doc.go`
- `lymnet/peerservice/doc.go`
- `pattern/PATTERN-lym-release.md`
- `pattern/PATTERN-lym-files.md`

**Extends:**
- `lymnet/farmwire/doc.go`

**Uses:**
- `lymnet/farmlisten#sendRelease`
- `lymnet/farmlisten#heldRelease`
- `lymnet/lymrelease#Install`
- `lymnet/lymrelease#Decide`
- `lymnet/lymrelease#Trusted`
- `lymnet/lymrelease#EncodeKey`
- `lymnet/lymrelease#ReleaseSerial`
- `lymnet/lymrelease#ReadRefused`
- `lymnet/lymrelease#RunProbe`
- `lymnet/lymrelease#Machine`
- `lymnet/farmwire#ReleasePush`
- `lymnet/farmwire#ReleaseChunk`
- `lymnet/farmwire#UpdateChunk`
- `lymnet/farmwire#UpdateProbeBound`
- `internal/testkit/lymbin#Build`
- `internal/testkit/lymbin#BuildWithLDFlags`
- `internal/testkit/lymbin#InstallFarm`
- `lymnet/testkit/netkit#Release`
- `lymnet/testkit/netkit#Hold`
- `lymnet/testkit/netkit#OwnKey`
- `lymnet/testkit/netkit#Pin`

**After:**
- `8-offer-exchange`
- `9-peer-service-discovers`

**Intent:** D16 and D12's last clause: a link stays open only between approved peers, and over it the peer service carries signed releases both ways, installing one only when verified against the trusted key, newer and probed, then restarting on it once idle; PATTERN-lym-release holds on this channel.

After the two offers, `exchange` hands the connection to `link`: each side sends a `FramePeerLink` holding `PeerLink{Approves bool, ReleaseRunning uint64, ReleaseRefused uint64, ReleaseKey string}`.
`Approves` is true when this machine's record approves the peer under the name and public key of the offer it just read; `ReleaseRunning` is `lymrelease.ReleaseSerial` of this machine's release directory, 0 with none; `ReleaseRefused` is the serial `lymrelease.ReadRefused` records, 0 with none.
`ReleaseKey` is the key this machine trusts when it installs releases, as `lymrelease.EncodeKey` of it: `lymrelease.Trusted` reports one that is not `Own`, and `Host.Production` holds; it is empty otherwise, so a dev build, a machine that trusts no key and a machine that signs its own releases ask for none.
Each side records a `Meeting` (machine, public key, met time, whether the other approves it, whether the link opened) through `RecordMeeting`, in the state record at `netdirs.PeerServiceStateName` in the peers directory, through `lymnet/internal/records`, one entry per machine; `ReadMeetings` reads it, an absent file as none, for `lym peer join` (card 12), whose test records its meetings through `RecordMeeting` too.
Unless both approve, the connection closes there; otherwise it stays open until either side ends.
A service holds at most one link per peer name, whichever side dialled, and dials no peer it holds a link with; when a second connection reaches the link step while one is held, both sides keep the connection that the machine whose name sorts first dialled and end the other, a rule each side computes from the two names alone.
On an open link each side, at each recheck and on each `Kick` (card 9 kicks on every record change), does three things.
It checks that its record still approves the link's peer under the link's public key, and when not ends the link and records the meeting as closed.
It sends a fresh `FramePeerOffer` built by `ownOffer`, which reads the hub facts then, and a fresh `PeerLink`; the other side then runs `needsApproval` and `RecordPending` as at the first exchange, so a hub or package added later becomes a pending offer without a new connection.
A side sends at most one fresh offer and link frame per recheck or `Kick`, and none within a second of its last: a recheck or kick inside that second waits and sends when it ends, so kicks beside a recheck coalesce.
Each frame is bounded in size and time as at the first exchange, and a side ends a link whose peer sends them more often than once a second, the sync's floor; the hello's name still binds each offer's `Machine`.
It asks `HeldRelease` of its release machine again, and when it holds a verified release whose serial is above both the peer's latest `ReleaseRunning` and `ReleaseRefused`,
and the peer's latest `ReleaseKey` equals `lymrelease.EncodeKey` of the key `lymrelease.Trusted` reports for this machine, and it has not sent that serial on this link, sends it through `SendRelease`: the push, the plugin tar as push chunks and the `lym` as update chunks.
The link's first send is the same step.
So a release the peer refused, as after a failed probe, is never sent again, as the farm listener skips a serial its farm's hello names refused;
and a peer that installs nothing of it, as a dev build, a machine that trusts no key or another key, or an install that fails outside the probe, is sent no release and none twice, where a serial comparison alone would resend the whole tar at each recheck.
`HeldRelease` and `SendRelease` export `farmlisten`'s `heldRelease` and `sendRelease`, which the hub's listener keeps calling, so one sender serves both channels.
`receiveRelease` spools the plugin tar and the `lym` into a directory of the release machine's `TempDir`, each part bounded by `farmwire.MaxReleasePartBytes`, then calls `lymrelease.Decide` and, only for `DecisionInstall`, `lymrelease.Install`, which verifies against the trusted key, refuses a release not newer than the installed one or one refused before, probes the staged `lym` with `quarry probe` and records a failed probe as refused;
a nil error from `Install` after any other decision installed nothing, and only `DecisionInstall` followed by a nil `Install` counts as an install and raises `ErrInstalled`;
one push at a time is taken, and a frame of any type but a push, an offer or a link frame ends the link.
`Discovery` gains `Release lymrelease.Machine`; once an install went through, `Run` waits until no other exchange or link is mid-frame, ends every link, and returns `ErrInstalled`.
`RunPeerService` treats `ErrInstalled` apart from every other discovery error: it ends the sync and returns it, never running discovery again.
`runPeerServiceMode` sets `Release` as own-user mode sets its machine (the release directories of `Host.Peers`, `Host.Lym`, the operator's home, `Host.Production`, `lymrelease.RunProbe` within `farmwire.UpdateProbeBound`, `Host.TempDir`), and on `ErrInstalled` from `RunPeerService`, with the service's lock released, replaces its process with the installed `lym` and the same arguments, as own-user mode restarts; the unit's main process stays.

`runPeerServiceMode` takes three test-only flags, `-test-listen <host:port>`, `-test-peer <host:port>` and `-test-recheck <duration>`, parsed by `peerServiceTestFlags`: with them the discovery listens on that address, dials that peer and takes as its status a built one naming the two addresses as one user's, in place of `tailscale`, and the service runs with `FarmUser` false and `WSL` false, and a `PolicyFile` under its own state directory on its `Dirs`, so no policy write reaches the real policy path.
`-test-recheck` is floored at one second as the serve mode's `-test-backoff` is, and under it `Discovery.After` waits at most that long, so a test reaches the next recheck without waiting out `statusRecheck`.
The test flags also set `Discovery.Dial` to a dialer whose local address is the `-test-listen` host, since the default dialer connects between loopback addresses from `127.0.0.1`, which the built status does not list, and `Admits` would close each connection.
`peerServiceTestFlags` refuses a `-test-listen` or `-test-peer` whose host is no loopback IP literal, such as `-test-listen 0.0.0.0:42099`, with the usage exit and the way forward `run lym farm peer-service with no flags`.
`refuseUnknownMode` names the flags beside the serve mode's `-test-` flags, and `RunMode`'s doc comment describes them with the mode's restart.
Bound: the flags skip the tailscale read, the user and tag checks, farm-user mode, WSL detection and the policy write, and change which addresses the service meets on and how often it rechecks, and they reach loopback addresses alone; a link still opens only between peers the records approve, and an install still verifies, compares and probes.

`farmwire` gains `FramePeerLink` (27) and `PeerLink` (`json:"approves"`, `json:"release_running"`, `json:"release_refused"`, `json:"release_key"`); `TestDecodePairing` pins both and gains a `//lym:seam lymnet/farmwire#PeerLink` marker, as in card 8.

Tests:
`TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending` (tier1) adds: while neither approves the other, both meetings say no link and each side's connection has closed; once each record approves the other's pending offer through `Approve`, the next fired recheck opens the link, which both meetings record, and a third machine that only one side approves gets no link;
after both sides fire a recheck while linked, each meeting record shows one link;
after one side's `Revoke`, the next fired recheck closes the link on both sides.
`TestAPeerServiceInstallsOnlyAVerifiedNewerProbedReleaseAndPushesTheOneItHolds`, tier1, in `internal/farmlive/peerservice_integration_linux_test.go` with `lymbin`: two `lym farm peer-service` processes of a production-stamped `lymbin` build, each installed through `lymbin.InstallFarm` under its own state directory and `HOME`, both trusting one release key, their records approving each other, met through `-test-listen` and `-test-peer` on two loopback addresses, with `-test-recheck` at two seconds, above the one-second floor between link frames.
Rows, each with the receiving machine's release directory and `lym` checked by hash:
a verified newer release whose `lym` answers `quarry probe` with another commit installs nothing, is recorded as refused, and a later link between the two pushes it no more;
a verified newer release whose `lym`, built with `BuildWithLDFlags` to name the manifest's commit, answers the probe is pushed, installed at the receiver's `lym` path, and the receiver's process, its pid unchanged, then runs that `lym`, which then pushes nothing back since the holder runs the same serial;
a release stored in the sender's release directory after the link opened is pushed and installed by the next recheck;
a receiver that trusts another key than the sender's is sent no release across several rechecks, and its release directory and `lym` stay as they were.
The receiver's refusal of a release signed by a key it does not trust, or not newer than its own, is `lymrelease.Install`'s, which `TestDecide` and `TestInstall` in `lymnet/lymrelease` hold; over the link the sender sends a release only to a peer whose `ReleaseKey` names the key the sender's own held release verified against, and the serial check precedes the push.

`farmlisten`'s `doc.go` names the two exports; `farmserve`'s names the flags and the restart; `peerservice`'s describes the link; the lym-release background names this channel and the new test; the lym-files background lists `netdirs.PeerServiceStateName`.

**ImpactSummary:** One new frame and message, two exported wrappers in farmlisten whose listener callers are unchanged, the link in peerservice, a restart and two test flags in the peer service mode, and a new lymbin test in farmlive.

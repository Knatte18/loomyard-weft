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
- `plan:lymnet/farmserve#peerServiceTestFlags` -> `func peerServiceTestFlags(args []string) (listen, peer string, err error)`
- `plan:internal/farmlive_test#TestAPeerServiceInstallsOnlyAVerifiedNewerProbedReleaseAndPushesTheOneItHolds` -> `func TestAPeerServiceInstallsOnlyAVerifiedNewerProbedReleaseAndPushesTheOneItHolds(t *testing.T)`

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

After the two offers, `exchange` hands the connection to `link`: each side sends a `FramePeerLink` holding `PeerLink{Approves bool, ReleaseRunning uint64, ReleaseRefused uint64}`.
`Approves` is true when this machine's record approves the peer under the name and public key of the offer it just read; `ReleaseRunning` is `lymrelease.ReleaseSerial` of this machine's release directory, 0 with none; `ReleaseRefused` is the serial `lymrelease.ReadRefused` records, 0 with none.
Each side records a `Meeting` (machine, public key, met time, whether the other approves it, whether the link opened) through `RecordMeeting`, in the state record at `netdirs.PeerServiceStateName` in the peers directory, through `lymnet/internal/records`, one entry per machine; `ReadMeetings` reads it, an absent file as none, for `lym peer join` (card 12), whose test records its meetings through `RecordMeeting` too.
Unless both approve, the connection closes there; otherwise it stays open until either side ends, and the dialler does not dial that peer again while its link holds.
On an open link each side asks `HeldRelease` of its release machine, and when it holds a verified release whose serial is above both the peer's `ReleaseRunning` and its `ReleaseRefused`, sends it once through `SendRelease`: the push, the plugin tar as push chunks and the `lym` as update chunks.
So a release the peer refused, as after a failed probe, is never sent again, as the farm listener skips a serial its farm's hello names refused.
`HeldRelease` and `SendRelease` export `farmlisten`'s `heldRelease` and `sendRelease`, which the hub's listener keeps calling, so one sender serves both channels.
`receiveRelease` spools the plugin tar and the `lym` into a directory of the release machine's `TempDir`, each part bounded by `farmwire.MaxReleasePartBytes`, then calls `lymrelease.Install`, which verifies against the trusted key, refuses a release not newer than the installed one or one refused before, probes the staged `lym` with `quarry probe` and records a failed probe as refused; one push per link is taken, and a frame of any other type ends the link.
`Discovery` gains `Release lymrelease.Machine`; once an install went through, `Run` waits until no other exchange or link is mid-frame, ends every link, and returns `ErrInstalled`.
`RunPeerService` treats `ErrInstalled` apart from every other discovery error: it ends the sync and returns it, never running discovery again.
`runPeerServiceMode` sets `Release` as own-user mode sets its machine (the release directories of `Host.Peers`, `Host.Lym`, the operator's home, `Host.Production`, `lymrelease.RunProbe` within `farmwire.UpdateProbeBound`, `Host.TempDir`), and on `ErrInstalled` from `RunPeerService`, with the service's lock released, replaces its process with the installed `lym` and the same arguments, as own-user mode restarts; the unit's main process stays.

`runPeerServiceMode` takes two test-only flags, `-test-listen <host:port>` and `-test-peer <host:port>`, parsed by `peerServiceTestFlags`: with them the discovery listens on that address, dials that peer and takes as its status a built one naming the two addresses as one user's, in place of `tailscale`; `refuseUnknownMode` names them beside the serve mode's `-test-` flags, and `RunMode`'s doc comment describes them with the mode's restart.
Bound: the flags change only which addresses the service meets on; a link still opens only between peers the records approve, and an install still verifies, compares and probes.

`farmwire` gains `FramePeerLink` (27) and `PeerLink` (`json:"approves"`, `json:"release_running"`, `json:"release_refused"`); `TestDecodePairing` pins both and gains a `//lym:seam lymnet/farmwire#PeerLink` marker, as in card 8.

Tests:
`TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending` (tier1) adds: while neither approves the other, both meetings say no link and each side's connection has closed; once each record approves the other's pending offer through `Approve`, the next fired recheck opens the link, which both meetings record, and a third machine that only one side approves gets no link.
`TestAPeerServiceInstallsOnlyAVerifiedNewerProbedReleaseAndPushesTheOneItHolds`, tier1, in `internal/farmlive` with `lymbin`: two `lym farm peer-service` processes of a production-stamped `lymbin` build, each installed through `lymbin.InstallFarm` under its own state directory and `HOME`, both trusting one release key, their records approving each other, met through `-test-listen` and `-test-peer` on two loopback addresses.
Rows, each with the receiving machine's release directory and `lym` checked by hash:
a verified newer release whose `lym` answers `quarry probe` with another commit installs nothing, is recorded as refused, and a later link between the two pushes it no more;
a verified newer release whose `lym`, built with `BuildWithLDFlags` to name the manifest's commit, answers the probe is pushed, installed at the receiver's `lym` path, and the receiver's process, its pid unchanged, then runs that `lym`, which then pushes nothing back since the holder runs the same serial.
The receiver's refusal of a release signed by a key it does not trust, or not newer than its own, is `lymrelease.Install`'s, which `TestDecide` and `TestInstall` in `lymnet/lymrelease` hold; over the link the sender never sends either, since `HeldRelease` verifies against the sender's own trusted key, which an approval requires to match the receiver's, and the serial check precedes the push.

`farmlisten`'s `doc.go` names the two exports; `farmserve`'s names the flags and the restart; `peerservice`'s describes the link; the lym-release background names this channel and the new test; the lym-files background lists `netdirs.PeerServiceStateName`.

**ImpactSummary:** One new frame and message, two exported wrappers in farmlisten whose listener callers are unchanged, the link in peerservice, a restart and two test flags in the peer service mode, and a new lymbin test in farmlive.

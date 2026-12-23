# Card 5 — The role decides what a machine sends, serves and starts

**Create:**
- `plan:lymnet/farmcore#AdmitPeerUncovered` -> `const AdmitPeerUncovered Admission = 2`
- `plan:lymnet/farmcore#PeerNotJoined` -> `const PeerNotJoined PeerBar = 5`
- `plan:lymnet/farmcore#PeerNotSending` -> `const PeerNotSending PeerBar = 6`
- `plan:lymnet/farmserve#UserUnits.Disable` -> `func (u UserUnits) Disable(ctx context.Context, name string, stop bool) error`
- `plan:lymnet/peerengine#FarmForCommand` -> `func FarmForCommand(covered []string, machine string) string`
- `plan:lymnet/peerservice#ErrNotJoined` -> `var ErrNotJoined = errors.New("peerservice: this machine has not joined")`
- `plan:lymnet/peerengine#ReadRecordPolicy` -> `func ReadRecordPolicy(path string) (Policy, error)`
- `plan:lymnet/farmserve#Options.policy` -> `func (opts Options) policy() (peerengine.Policy, error)`

**Edit:**
- `lymnet/farmserve#readPolicy` -> `func readPolicy(opts Options) peerengine.Policy`
- `lymnet/farmserve#writtenPolicy` -> `func writtenPolicy(opts Options) (peerengine.Policy, error)`
- `lymnet/farmserve#dialer.pinnedPort`
- `lymnet/farmserve#dialer.serve`
- `lymnet/farmserve#serveStored`
- `lymnet/farmserve#pruneRevokedPeers`
- `lymnet/farmcore#PeerFacts`
- `lymnet/farmcore#ChoosePeer`
- `lymnet/farmcore#AdmitFacts`
- `lymnet/farmcore#Admit`
- `lymnet/farmcore#AdmitServingOff`
- `lymnet/farmcore/doc.go`
- `lymnet/farmcore_test#TestChoosePeer`
- `lymnet/farmcore_test#TestAdmit`
- `lymnet/peerengine#Record`
- `lymnet/peerengine#policyOf`
- `lymnet/peerengine#approvedPackages`
- `lymnet/peerengine/doc.go`
- `lymnet/peerengine_test#approveFarmPeer`
- `lymnet/peerengine_test#TestPolicyFileFollowsEveryChange`
- `lymnet/peerengine_test#TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps`
- `lymnet/peerengine_test#TestKeyLinesHoldEachApprovedPeerToItsForcedCommandAndPorts`
- `lymnet/peerservice#Discovery.Run`
- `lymnet/peerservice#loop.refresh`
- `lymnet/peerservice#loop.kicked`
- `lymnet/peerservice/doc.go`
- `lymnet/peerservice_test#machine`
- `lymnet/peerservice_test#startPair`
- `lymnet/peerservice_test#run`
- `lymnet/farmlisten_test#TestDownReason`
- `lymnet/farmserve#runPeerServiceMode`
- `lymnet/farmserve#connection.admit`
- `lymnet/farmserve#RunEntry`
- `lymnet/farmserve#holdForward`
- `lymnet/farmserve#printPinnedPort`
- `lymnet/farmserve#startForPeer`
- `lymnet/farmserve#ownUserSenders`
- `lymnet/farmserve#RunPeerService`
- `lymnet/farmserve#runDiscovery`
- `lymnet/farmserve/doc.go`
- `lymnet/farmserve#TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads`
- `lymnet/farmserve#TestBeginProvisionRefusesWhatItCannotMeet`
- `lymnet/farmserve#TestRun`
- `lymnet/farmserve#TestFarmEntryServesItsCommandWordsAlone`
- `lymnet/farmserve_test#approveWithoutPolicy`
- `lymnet/farmserve_test#TestAPeersLoginIsHeldToItsForcedCommandAndPorts`
- `lymnet/farmserve_test#TestARevokedKeysHeldForwardKeepsItsPortsParked`
- `lymnet/farmserve#TestOwnUserServerConfinesAPeersRun`
- `lymnet/testkit/farmkit#WriteSenderRecord`
- `lymnet/testkit/farmkit#writePolicyThroughRecord`
- `lymnet/testkit/farmkit#setPeers`
- `lymnet/testkit/farmkit#Systemd.Run`
- `lymnet/testkit/farmkit#systemdRecordings`
- `internal/gatecli#resolvePeer`
- `internal/gatecli#peerCause`
- `internal/gatecli#execution.failPlacement`
- `internal/gatecli#runFarmPair`
- `internal/gatecli#TestFarmPair`
- `internal/gatecli/doc.go`
- `internal/gatecli#TestChoosePeerFarm`
- `internal/gatecli#TestFarmBar`
- `internal/gatecli#TestPlacement`
- `internal/gatecli#TestPeerLinkFlows`
- `internal/gatecli#peerLink.stayUnderOriginAndPeerRefusals`
- `internal/gatecli#peerLink.stayWhileServingIsOff`
- `internal/gatecli#peerLink.stayWithNoPolicy`
- `internal/gatecli#peerLink.stayAfterEitherSideRevokes`
- `internal/machinecli#startOwnUserServer`
- `internal/machinecli#startPeerService`
- `internal/machinecli#newCommand`
- `internal/machinecli/doc.go`
- `internal/machinecli#newStartDeps`
- `internal/machinecli#serveOwnUser`
- `internal/machinecli#TestStart_StartsTheFarmServerOnlyWhileItServesAPeerAsThisUser`
- `internal/peercli#newCommand`
- `internal/peercli#runStart`
- `internal/peercli#keepAndStart`
- `internal/peercli#runLink`
- `internal/peercli#deps.keptOffStays`
- `internal/peercli#noFarmCause`
- `internal/peercli#runList`
- `internal/peercli/doc.go`
- `internal/peercli#harness.startServing`
- `internal/peercli#TestPeerJoin`
- `internal/peercli#TestPeerStart`
- `internal/peercli#TestPeerVerbs`
- `internal/peercli#TestPeerLinkRefusesAllButAnApprovedPeersHub`
- `internal/farmlive_test#approve`
- `internal/shellguard#steerPeerGrantDeny`
- `internal/shellguard#peerGrantCommandPattern`
- `internal/shellguard#rowsAfterRawGo`
- `internal/shellguard/doc.go`
- `internal/shellguard#TestRows_PatternsDenyAndAllow`
- `internal/shuttleengine/claudeengine/testdata/settings-golden.json`
- `docs/gate-farm.md`
- `docs/overview.md`

**Delete:**
- `lymnet/farmcore#AdmitPeerUnapproved`
- `lymnet/peerengine#SetServing`
- `lymnet/peerengine#RecordPeerServiceStarted`
- `internal/peercli#runServe`
- `internal/peercli#ownUserOfferNote`

**After:**
- `4-join-with-a-role`

**Intent:** D2 for each machine's own half: the sender checks its half when it places a run, the farm checks its half at every lease,
and every start of a farm server or peer service goes by the role card 4 records.
The other machine's half joins the sender's check in card 7, once a link carries it.

**Farm.** `Record.ServingOff`, `Record.PeerService`, `SetServing` and `lym peer serve` go; `lym peer join` holds what they set.
`policyOf` writes `serving_off` true unless `Record.Farms`, and lists only the peers `FarmsFor` covers, so sshd's keys command knows no other.
`approvedPackages` reads the covered peers alone.
An own-user server reads its policy from the record through `policyOf`, so the farm half and the coverage hold at every lease in both modes:
`Options.policy` calls `ReadRecordPolicy` when `OwnUser` is set, and `peerengine.ReadPolicy` of `PolicyFile` otherwise.
`ReadRecordPolicy` reads a missing or malformed record as `ReadPolicy` reads such a policy.
`Options.PolicyFile` stays the record path there, since `connection.reportQueue` watches that file.
`Admit` refuses in this order: the farm half is off, the peer is not covered,
the pairing's hub is not among the hubs the sender named, the row rules as today.
The origin check stays until D7's check of the hubs a link names replaces it.
Its refusal says that the sender has not named that hub yet, and that `gate.farm.peers` on the sender must list this farm.
`AdmitFacts.PeerApproved` becomes `PeerCovered`.
`AdmitPeerUncovered` takes the place of `AdmitPeerUnapproved`, and every use of the old name takes the new one.
Each refusal of `connection.admit` says which half is missing and names the command of `FarmForCommand` on the farm.
`--farm-for` replaces its whole list, so that command names every machine the farm covers already and the sender: `lym peer join --farm-for a,b,<sender>`.
The `port`, `forward` and `start` words of the entry word their refusals the same way, and never name an approval or a serve switch.
`printPinnedPort` for a hub with no pinned port says that the sender has not named that hub yet,
and names `gate.farm.peers` on the sender, which must list this farm.
`ownUserSenders` lists only covered peers, so an own-user server logs in to no other.

**Sender.** `PeerFacts` gains `Joined` and `Send`, which `resolvePeer` reads from the record.
`ChoosePeer` answers `PeerNotJoined`, then `PeerNotSending`, before it looks at an entry.
`peerCause` names `lym peer join` on this machine for the first and `lym peer join --send` for the second.
A record of today's build has no join, so its gate call names `lym peer join`.
`runFarmPair` refuses with `peerCause` on these two bars before it looks at a destination, so `gate.farm.ssh` and `--ssh` pass neither.
`runLink` serves `hubs` and `hub` only while this machine joined with `--send`, and names that verb otherwise.

**Starts.** `startPeerService` in `machinecli` starts nothing before a join, and `startOwnUserServer` only on an own-user machine that farms.
`keepAndStart` keeps the farm server's unit only while the machine farms, and stops and disables it through `UserUnits.Disable` with `stop` otherwise; a unit that was never kept is no error.
The stop ends that server's runs, so the join's text says it before the yes when a join drops the farm half.
`lym peer start` before a join refuses and names `lym peer join`; it writes and starts nothing.
`Discovery.Run` reads the record at each round and returns `ErrNotJoined` on a machine that has not joined,
after it closed its links and listeners. `RunPeerService` returns that error, and `runPeerServiceMode` then exits with `RunningExit`.
The unit has `Restart=always` and that one status as final, in the unit an earlier build wrote too, so systemd does not start the service again.

The fixtures that approve a peer call `peerengine.Join` first, with `FarmFor{All: true}` and `Send`.
The policy fixtures of `farmkit` turn `ServingOff` into a join with no farm half.

Tests, `tier0` unless a listed one is a tier1 flow, under 0.5 seconds together, all rows of existing tables:

- `TestChoosePeer`: not joined, joined with no send, and the order of the two before every other bar.
- `TestAdmit`: the farm half off, and a peer the role does not cover.
- `TestFarmBar` and `TestChoosePeerFarm`: the two causes name this machine and the verb with its flag.
- `TestStart_StartsTheFarmServerOnlyWhileItServesAPeerAsThisUser`: not joined and send-only start no farm server, and not joined starts no peer service.
- `TestPeerStart`: refused before a join. `TestPeerVerbs` loses its serve rows and gains a dropped farm half that disables the unit.
- `TestALeaseThatWaited…` and `TestRun` read the new wording of the farm half, and `TestDownReason`'s fixture takes it over.
- `TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads` gains a row with `OwnUser` set to an empty value,
  whose record holds a peer the role does not cover, which is refused.
- `TestFarmPair`, tier1: a machine that does not send is refused with a destination set.
- The helper `run` takes `ErrNotJoined` as a clean end.
- `peerLink.stayUnderOriginAndPeerRefusals` keeps both refusals, in the new wording.

What it lets through: a covered sender's runs of the hubs the sender named, which its approval holds until card 7.
The bound is the sender's own `gate.farm.enabled` and `gate.farm.peers`, the farm's `--farm-for` and the farm's sandbox.
The guard row loses `serve on`, which no longer exists.

**ImpactSummary:** Every machine sends and serves nothing until it joins; the policy file, both refusal tables, unit starts and `lym peer serve` change.

**Commit:** 5: let the role decide what a machine sends, serves and starts

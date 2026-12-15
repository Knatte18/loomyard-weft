## Batch 01-peer-record-and-policy, attempt 1

New package internal/peerengine (dirs.go, offer.go, record.go, policy.go) holds the record, offer token and policy file.
Dirs has fields Release (lymrelease.Dirs), State and PolicyFile.
Approval has fields Machine, Peer, Token, Hubs, Slots and FarmUser; OfferRequest has Machine, Peer, SSH and Mode.
Approve and the other verbs write the policy inside the record's locked step through writePolicy.
The card gate's lint comments step wants one sentence per comment line.

Reads:
- `internal/lymrelease/trust.go`: Trusted and Trust, the key a machine verifies releases against.
- `internal/lymrelease/key.go`: EncodeKey, ParseKey and StoreKey for release keys.
- `internal/state/state.go` lines 111-188: ReadJSON and UpdateJSON, the locked record read and write.

## Batch 02-farm-peers-key, attempt 1

New package internal/peercli (doc.go, cli.go, verbs.go, list.go) holds the lym peer subtree over a deps value.
Deps fields: dirs, machine, farmUser, inTent, strandName and hubFarm; hubFarm returns a hubFarm with Peers and SSH.
gateslot gained FarmPeersKey, FarmPeersKeyName and FarmSSHKeyName; Config.Farm.Peers holds gate.farm.peers.
A new CLI module also needs its name in root.Long in cmd/lym/main.go and an entry in excludedModules in cmd/lym/sandbox_coverage_test.go.
The card gate's lint comments step wants one sentence per comment line.
peercli matches gate.farm.ssh to a peer lexically through destinationParts, with port 22 as the default.

Reads:
- `internal/gateslot/config.go` lines 108-160: FarmConfig and farmFile, where a farm key is declared.
- `internal/gateslot/config.go` lines 505-545: the farm key checks in LoadConfig and the Config build.
- `internal/gateslot/keynames.go`: the gate.yaml key constants and the key-name helpers.
- `internal/machinecli/cli.go` lines 186-210: the cobra group, audience annotation and ShouldAbort pattern a CLI module follows.
- `cmd/lym/main.go` lines 300-345: root.AddCommand list where a module is mounted.

## Batch 04-peer-shell-guard, attempt 1

Card 4 added the peer-grant row to rowsAfterRawGo; its test rows lie in internal/shellguard/rows_integration_test.go.
Card 5 moved farmwire.ProtocolVersion to 15 and added Pairing.Peer, Pairing.Origin and QueueReport.Refusal.
The card gate's lint comments step wants one sentence per comment line; a long doc.go line was split once by a fixer.

Reads:
- `internal/shellguard/rows.go` lines 377-394: the adopt-take-hold steer, notice and pattern that peerGrantCommandPattern follows
- `internal/shellguard/rows.go` lines 781-792: the adopt-take-hold row in rowsAfterRawGo
- `internal/shellguard/rows_integration_test.go` lines 340-348: the adopt-take-hold rows of TestRows_PatternsDenyAndAllow
- `internal/farmwire/pairing_test.go` lines 64-230: TestDecodePairing's rows and its FieldNames table

## Batch 06-farmcore-peer-choice, attempt 1

New file internal/farmcore/peers.go holds Endpoint, ParseDestination, PeerEntry, PeerFacts, PeerBar, PeerChoice, ChoosePeer, AdmitFacts, Admission and Admit.
PeerChoice fields: Name, Destination, Bar, SSHMatches, Unapproved, Skipped.
Endpoint.Port is a string ("22" by default); PeerFacts fields: Machine, FarmUser, Peers, SSH, Entries.
RunBar returns BarNoPeer right after the BarFarmOff check; BarNoPeer is value 2 and later bars moved up by one.
Card 9 must add a farm.BarNoPeer case to the bar switch in internal/gatecli/farmroute.go.
The card gate's lint comments step wants one sentence per comment line; a fixer split one ChoosePeer doc line.

Reads:
- `internal/farmcore/placement.go`: Bar iota block, RunFacts and RunBar, where BarNoPeer and RunFacts.Peer were added.
- `internal/gatecli/farmroute.go` lines 180-217: the switch over every farmcore bar, which card 9 extends with BarNoPeer.

## Batch 07-farm-server-policy, attempt 1

Card 7 added internal/farmserve/peers.go with peerShare, pairingKey, connection.admit and connection.queueReport.
Options gained PolicyFile and PolicyRecheck; cmd/lym takes -test-policy and -test-policy-recheck only beside -test-root.
scheduler.request takes a peerShare and scheduler.report takes a peer name, "" for the whole farm.
Tree and build stores lie at <peer>/<hub>; pairings are stored at pairings/<peer>/<hub>.json.
connection.reportQueue sends the first queue report before any lease answer, through sendLeaseAnswer; a nil reported channel never holds one back.
The recheck waits at least a second (minPolicyRecheck) on a real timer, never Options.After.
A test that drives requestLease needs admitKitPeer (connection_test.go) or a pairing and policy of its own, or the policy refuses the lease.
farmkit.ProbeFlags now appends -test-policy; every caller passes -test-root.
The card gate's cold fixer added Peers: []string{} to TestRereadListenerConfig's expected FarmConfig and split flagged comment lines.
Card 9 must send Peer and Origin in gatecli's pairing, or every pairing is refused.

Reads:
- `internal/farmserve/scheduler.go`: the lease queue: request, grantHeads, measure and report, where the peer cap and the report filter live
- `internal/farmserve/connection.go`: serveRuns, requestLease, queueLease, answerLease and the report loop that admit and queueReport plug into
- `internal/farmserve/pairings.go`: checkServable, storePairing and loadPairings for the per-peer pairing directories
- `internal/testkit/farmkit/probes.go`: Peer, Origin, PolicyFile, WritePolicy and ProbeFlags

## Batch 08-listener-mirrors-refusal, attempt 1

State gained RefusedSince; hub.control sets it when the report's Refusal is new, keeps it while the same refusal repeats, clears it when empty; hub.drop clears it too.
DownReason's refusal case is the last one, after the protocol case.
The tier0 TestDownReason row pins the text; card 10's tier1 test pins live mirroring.

Reads:
- `internal/farmlisten/state.go` lines 47-164: State record and DownReason switch
- `internal/farmlisten/accept.go` lines 162-195: hub.control's queue report case
- `internal/farmlisten/accept.go` lines 274-289: hub.drop, which clears the queue on a lost farm

## Batch 09-sender-peer-routing, attempt 1

New internal/gatecli/farmpeer.go holds resolvePeer, choosePeerFarm, peerCause, farmStartScriptPath and farmMachinesNamed.
farmcore.PeerChoice gained RecordError, which choosePeerFarm sets for an unreadable record; ChoosePeer never sets it.
execution.peer holds the call's choice; runTest resolves it once for an in-hub, non-plain call with the farm on.
startFarmInBackground and joinFarmInBackground take the call's PeerChoice as a last parameter.
startFarmOverSSH, runFarmStart, runFarmPair, runFarmListen and its drain reread apply choosePeerFarm.
replaceFarmListener and startFarmListenerUnderStartLock apply it too, since the listener's forward destination must match the one the config names after the choice.
Start scripts and logs lie at <InstallDir>/<peer>/start-<hub>; a test that empties the install directory keeps the peer directory.
Tests that run a hub's pair or gate call against a real lym need a state home of their own with a record approving the peer (writeSenderRecord, farmRig.stateHomeEntry).
TestFarmBar's want opens with holds: to name text the cause must contain.
The card gate's cold fixer rewrapped comments to one sentence per line.

Reads:
- `internal/gatecli/farmroute.go` lines 144-230: farmBar and the RunFacts it builds, with the bar switch that now maps BarNoPeer
- `internal/gatecli/farmssh.go` lines 310-500: renderFarmStartProgram, newFarmPairing and startFarmOverSSH
- `internal/gatecli/pair.go` lines 141-356: runFarmPair: destination, probe and start flow
- `internal/gatecli/farmmachine.go` lines 105-201: writeFarmMachineSetup and pairedFarmDestination
- `internal/gatecli/farmrun_integration_linux_test.go` lines 122-270: farmRig, newFarmRig, pair and replaceListener

## Batch 10-peer-link-acceptance, attempt 1

The acceptance test is internal/gatecli/farmpeerlink_integration_linux_test.go, marked //lym:only finalize like the other farm flow tests.
The card gate runs tier0 only, so run it with `lym gate test --tier 1 ./internal/gatecli -- -run TestPeerLinkDecidesWhichRunsReachAFarm`.
A changed gate.farm.ssh drains a live listener, so the steps that set gate.farm.ssh or gate.farm.peers run before startFarm.
Calls that must stay here for a peer bar use --host farm, since a barred peer prints its cause only on a call that asks for the farm.
The cap step needs an earlier hour-long tier1 run record on the farm, or the machine choice waits on the farm's held slot.
A farm server's log lines go to the log in its RAM root, readable at /proc/<server pid>/root/<ramRoot>/<lymdirs.FarmLogName>, not to its stderr.

Reads:
- `internal/gatecli/farmrun_integration_linux_test.go` lines 123-440: farmRig, newFarmRig, pair, startFarm, reconnect, killServer, awaitState and mustGate
- `internal/farmserve/peers.go`: the server's refusal texts for serving off, an unapproved peer and an unaccepted origin
- `internal/gatecli/farmpeer.go`: peerCause texts of the sender's peer bars
- `internal/farmserve/pairings.go` lines 55-125: storePairing, and loadPairings removing an earlier build's pairing

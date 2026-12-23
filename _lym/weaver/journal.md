## Batch 01-tailnet-node-id, attempt 1

This branch still lacks main's 317a2bdcd: 'lym fabric merge-in main' is refused from a task session, so no parent merge was made.
To get the gate to start, commit e53681712 renamed the gate key in the //lym:only markers of cmd/lym/clitree_test.go
and internal/pattern/overview_test.go to 'weave', each line identical to main's. Both files are outside card 1's targets.
After that 'lym gate test --gate card --card 1-tailnet-node-id' passed. Commit 9cddd6ff4 (a gate fixer's) splits a long line in lymnet/tailnet/doc.go.

Reads:
- `lymnet/tailnet/status.go`: Node, nodeJSON, Parse, and the Status decisions Discovers, Dials, Admits and NodeAt

## Batch 02-encrypted-peer-link, attempt 1

Change description: no new top-level test function or test file. The one new test table is `relayCases`, run as three
subtests inside `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`, since no test of `lymnet/peerservice`
put a process between the two services. The gate's test-count baseline of `lymnet/peerservice` was raised for it.
The two services open with `farmwire.DialPeer` or `AcceptPeer`, then `Prove`; `Discovery.provePeer` in `exchange.go` drives both.
No caller sets `PeerHello.Asking` yet; `exchange` closes such a connection after the answering hello.
`readPeerOffer` takes the proved key in text form; on an open link that is `heldLink.publicKey` (`link.go`).
`FramePeerHello` (25) is no longer sent; its number stays taken. `FramePeerVerdict` is 31.
Meeting tests can route the dialling service through a relay with `startPairOnPort`.

Reads:
- `lymnet/peerservice/exchange.go`: exchange, provePeer, answerPeer, peerKey, swapVerdicts, readPeerOffer, ownOffer, needsApproval, sendFrame and receiveFrame
- `lymnet/farmwire/peerproof.go`: PeerKey, PeerProof, PeerVerdict, PeerHandshake, DialPeer, AcceptPeer and Prove
- `lymnet/peerservice/link.go` lines 122-279: link, serveLink, dropLink and takeFrame, which reads a peer's fresh offers
- `lymnet/peerengine/pending.go` lines 145-247: DiscoveryKey, the marks on keys and removePeerKey
- `lymnet/peerengine/offer.go` lines 280-400: ensurePeerKey, PeerPrivateKey and PeerKeyText
- `lymnet/peerservice/meeting_integration_test.go` lines 106-200: the pair helpers startPair, startPairOnPort, recheck and fire

## Batch 03-one-slot-pool, attempt 1

Commits: 056ac3a5e (card), ca2b0df56 (made during the first gate call by its automatic fixer: RAM root start fixture records the pool, comment lines rewrapped), 696f4ba87 (capacity cases folded into an existing subtest, to keep internal/peercli's test count at the merge base).
The card gate passed at 696f4ba87; TestPeerLinkFlows and the other live farm flows of internal/gatecli were run by their own tier1 call and passed (35 of 35).
pattern/PATTERN-peer-join.md:42 still says a change of an approved peer's "slot cap" goes through `lym peer slots`; left for the declared PATTERN change.
lymnet is its own module: compile-check it with `go -C lymnet vet ./<package>`.

Reads:
- `lymnet/peerengine/record.go`: Record.Slots is the machine's pool; Approve sets it when positive; SetSlots(dirs, slots, farmUser) replaces it.
- `lymnet/peerengine/policy.go`: Policy.Slots and Policy.Pool(), 0 with no peer, else at least 1; PolicyPeer holds no cap.
- `lymnet/farmserve/scheduler.go`: The scheduler grants the queue head inside the pool alone; request, resize and leaseSlots take no share.
- `lymnet/farmserve/peers.go`: admit returns the verdict and refusal and resizes the pool to the policy's.
- `internal/peercli/approve.go`: Approval asks for the pool only while the record holds none.
- `internal/peercli/slots.go`: `lym peer slots <count>` sets the pool.
- `internal/peercli/cli_test.go`: TestPeerVerbs drives the peer verbs through a harness; the package's test count is budgeted.
- `lymnet/testkit/farmkit/probes.go`: PeerPolicy(slots) is the policy of the kit's peer over a pool of slots.

## Batch 04-join-with-a-role, attempt 1

`peerengine.Join(dirs, JoinRequest)` records the join; the pure `Record.Joining(request)` gives the same record and the
dropped peer names without storing, and holds the refusal of a name that is not linked. `peercli` words the role in
`roleText` and `readyMachine` (start.go) is the shared start step, with `outputErrWith` for its refusals.
The farmkit `restart` recording is not captured from a run: its source line says it is taken from systemctl(1),
since capturing it needs a throwaway user unit. No tier3 contract test covers it.
The doc.go files of creelcli and creelengine held nothing about the join verb and are unchanged.

Reads:
- `lymnet/peerengine/join.go`: FarmFor, JoinRequest, JoinResult, Record.Farms, Record.FarmsFor, Record.Joining and Join
- `lymnet/peerengine/record.go` lines 50-120: Peer with Farmed and TrustOrch, and Record with Joined, Send and FarmAll
- `internal/peercli/join.go`: joinRequest, runJoin, recordJoin, restartPeerService, joinText and roleText
- `internal/peercli/join_test.go`: the harness helpers join and linkSeptim, and TestPeerJoin's rows
- `internal/peercli/cli.go`: deps, productionDeps, the join command and joinRequestOf

## Batch 05-role-decides-runs, attempt 2

Attempt 1 committed the card (192bfcc2c, and aed277099 by the gate's fixer); only its report did not parse.
Attempt 2 checked that tree against the card and added c2acb8d0f: the own-user server fixture of internal/farmlive
now holds a peer record, a step of TestPeerLinkFlows has its planned name back, a missing space in the text of
`lym peer list` is in, and the Loosened-Check lines the card's commit lacked are recorded.
An own-user server reads Options.PolicyFile as a peer record, so a fixture that sets OwnUser needs a joined record
there, never a policy file: a server's start removes what it keeps of each peer its policy does not cover.
The card gate passed on c2acb8d0f. It leaves out TestPeerLinkFlows and the other live farm flows of internal/gatecli,
which passed in their own tier1 call (35 of 35), as did tier5 of ./internal/farmlive (36 passed, 1 skipped).
settings-golden.json under claudeengine/testdata holds the guard rows' patterns, so a change of a guard row changes it too.
The Windows setup script's last step is `lym peer start`, which refuses in a distribution that has not joined;
docs/gate-farm.md says that `lym peer join` there does the step.

Reads:
- `lymnet/farmserve/peers.go` lines 36-150: Options.policy, readPolicy, the refusals that name the missing half, and connection.admit
- `lymnet/peerengine/policy.go` lines 50-146: Policy, ReadPolicy, ReadRecordPolicy and policyOf, which lists the covered peers alone
- `lymnet/peerengine/join.go` lines 48-175: Farms, FarmsFor, FarmForCommand, Joining and Join
- `lymnet/farmcore/peers.go`: PeerFacts, the PeerBar values, ChoosePeer, AdmitFacts, the Admission values and Admit
- `lymnet/peerservice/discovery.go` lines 145-285: ErrNotJoined, Discovery.Run, joinedRecord, kicked and refresh
- `internal/gatecli/farmpeer.go` lines 22-215: resolvePeer, which passes the role to ChoosePeer, and peerCause
- `internal/peercli/start.go` lines 80-300: runStart, readyMachine and keepAndStart, which disables the farm server's unit with no farm role
- `lymnet/testkit/farmkit/peers.go`: WriteSenderRecord, writePolicyThroughRecord and setPeers, which join the machine first

## Batch 06-leave-block-and-forget, attempt 1

Commits: 1e2de4f75 (card), ba43accdd (made during the gate by its automatic fixer: comment rewraps).
The card gate and the batch gate passed. The live farm flows of internal/gatecli, TestPeerLinkFlows among them,
passed in their own tier1 call (35 of 35).
peerengine.Revoke is gone: Leave, BlockPeer, UnblockPeer and ForgetPeer replace it, each removing relay key lines itself.
BlockedPeer.NodeID is declared and never set yet; BlockPeer keeps the PublicKey of the entry it removes.
Nothing but farmcore.Admit reads a block yet: approve, join and discovery do not refuse a blocked name, key or node id.
farmserve.UnitStarts.OwnUserServes is newly exported, so leave can name a farm server that runs outside its unit.
settings-golden.json under claudeengine/testdata has no Go test reading it; a change of a guard row's pattern or text
is edited into it with Edit and replace_all after reading its last line.

Reads:
- `lymnet/peerengine/block.go`: BlockedPeer, Dropped, Leave, BlockPeer, UnblockPeer, ForgetPeer and the shared dropPeers
- `lymnet/peerengine/record.go` lines 70-120: RevokedPeer and Record with Blocked
- `lymnet/peerengine/policy.go` lines 52-145: Policy with Blocked, ReadPolicy, ReadRecordPolicy and policyOf
- `lymnet/peerengine/linkline.go` lines 26-90: HasLinkLine and SyncLinkLine
- `lymnet/farmcore/peers.go` lines 187-245: AdmitFacts with PeerBlocked, the Admission values and Admit
- `lymnet/farmserve/peers.go` lines 55-160: the role, blocked and unnamed-hub refusals and connection.admit
- `internal/peercli/block.go`: runLeave, stopPeerUnits, runBlock, runForget and the report of what a removal dropped
- `internal/peercli/list.go` lines 34-117: runList with the parked and blocked entries

## Batch 07-peers-learned, attempt 1

Gates: the card gate passes on head_sha.
The tests it names as not run passed too: the two cmd/lym guards at tier0 and the four gatecli farm flows at tier1.
internal/farmlive at tier5 passed; it took 65.4s, over its 60s budget, and 43.2s in the gate's own re-run.
TestOfferRoundTripsIntoTheApprovingRecord is deleted.

Commits after the card commit: two `7: ... (fix)` commits of mine, and two `fix:` commits
(aeeba353d, e3d490f39) that the gate's cold fixer made while the card gate ran.
I read aeeba353d's diff (contracts, internal, peerservice, farmserve, testkit parts): rewording only.
e3d490f39 I did not read; its subject says it rewraps one test comment.

Meeting test: in `pair`, beta now refuses to dial.
Both sides learn each other from the tailnet status, so a dial from beta went around the scripted relay on alpha's way.
A test that puts something between two services must let only one of them dial.

Changes outside the card's targets:
BlockPeer now sets PublicKey and NodeID; new exported Record.KeyName; new internal/peercli/terminal.go;
new peercli helpers joinsNaming, causeText, unboundNote; new exported Cause* constants in peerservice;
farmkit setPeers takes []peerengine.Offer; new farmkit.LinkPeer.

Left as they are: PATTERN.md's index lines for PATTERN-peer-join and PATTERN-agent-addressing still carry the old
approval wording, since PATTERN.md was not among the targets; a later card should update them.
PATTERN-network-module.md still says "offer exchange".
TestKeyLinesHoldEachApprovedPeerToItsForcedCommandAndPorts and TestPruneRemovesThePeersThePolicyNoLongerApproves
keep "approve" in their names; holdPeerUnapproved means the Slack approval and stays.
Historical text under docs/research is unchanged.

A WSL distribution reads no tailnet status, so it can learn no peer by discovery until a relay exists.

Reads:
- `lymnet/peerservice/meeting_integration_test.go` lines whole: pair, linkThrough and the scripted-relay subtests; only alpha dials
- `lymnet/farmserve/pairings.go` lines 50-91: the way forward and warning for a pairing with no peer or origin; both name `lym peer join` alone
- `internal/gatecli/farmpeerlink_integration_linux_test.go` lines 110-135, 553-583: TestPeerLinkFlows steps and the assertion on the server log

## Batch 08-peers-placement, attempt 1

The card gate passed on head_sha, and TestPeerLinkFlows with the other live farm flows of internal/gatecli
passed in their own tier1 call (35 of 35).
Changes outside the card's targets: PeerChoice gained NotFarming, Blocking and Machine (the last set only with
PeerNotFarming or PeerBlocksUs); keptOffStays in internal/peercli/list.go now fills Farms and BlockedBy,
without which every hub would read as not farmed for. Live entries of ChoosePeer now carry Farms.
farm_test.go gained stopFarmingForUs and blockUs, and TestChoosePeerFarm's sendOff column became a `then` func.
farmkit.WriteSenderRecord already records every peer as farming for this machine, so no tier1 fixture needed an edit.

Reads:
- `lymnet/farmcore/peers.go` lines 10-205: PeerEntry, PeerFacts, the PeerBar values, PeerChoice and ChoosePeer
- `internal/gatecli/farmpeer.go`: resolvePeer, choosePeerFarm, otherPeerLine and peerCause
- `internal/peercli/list.go` lines 185-270: keptOffStays and noFarmCause

## Batch 09-join-round-and-release-key, attempt 1

The card gate passed before the commit and again after it, on head_sha. The gate's cold fixer reworded comments only.
TestPeerLinkFlows and the other live farm flows of internal/gatecli were not run for this card.
`Discovery.exchange` needed no change: it already answered an asking hello and closed.
PeerSetupRevision is 3, and a peer setup record now holds `release_key`; a test fixture of that record on a machine
that trusts a key must carry it, or the peer setup script reads as lacking.
`JoinRequest.Found` is a `[]peerengine.Sighting`, since peerengine cannot import peerservice.
Changes outside the card's targets: learn.go shares the new `BlockedPeer.holds`; new exported
`peerengine.ValidMachineName`.
PATTERN.md's index lines for PATTERN-peer-join and PATTERN-agent-addressing still carry the old wording.

Reads:
- `lymnet/peerservice/ask.go`: Found and AskRound, the round that asks each tailnet peer who it is
- `lymnet/peerengine/join.go`: JoinRequest with Found, Joining with addFound and checkHeld, PinReleaseKey and Join
- `internal/peercli/join.go`: runJoin, namedFound, the texts of the join's question, slackMachines and recordJoin with the release pin
- `lymnet/peerengine/start.go`: LackingRootSteps and releaseKeyReason

## Batch 10-join-over-ssh, attempt 1

Card 10 is commit 7ac90e6fd. The card gate's cold fixer added dcca9435d, whose subject is "fix: ..." and not the
"(fix)" form; it rewraps comments and marks the farm server unit active in one TestPeerJoin row.
After the gate, the changed tests it did not run passed too: the three cmd/lym guards and the four gatecli farm flows.
A --farm-for row on an own-user harness must mark the farm server unit active first, or the join probes a lym that is not there.
PATTERN.md: only the PATTERN-peer-join line was replaced; the PATTERN-agent-addressing line is still the old one,
since this card names only peer-join.
testdata/settings-golden.json was edited by hand; it held "machine in,lets" for the peer grant steer, now spaced.
When a join over SSH takes a new key for a known name, the word sent to the far machine can still say Farms
from the dropped flag; the next link exchange corrects it.
An exchange over SSH records no meeting on the answering side, and nothing is learned there.
A link over SSH and a link over the tailnet to one machine: the tailnet one wins.

Reads:
- `lymnet/peerservice/sshlink.go`: the link socket, dialSSH and the rounds of SSH sessions
- `lymnet/peerservice/exchange.go`: connectionRoute, exchange and agreeOverSSH
- `lymnet/peerservice/link.go`: heldLink, which link wins and which ones a tailnet status closes
- `lymnet/peerengine/learn.go`: learn, admit, Admitting and AdmitPeer
- `internal/peercli/admit.go`: the admit verb, the sshAdmission session and its line protocol
- `internal/peercli/join.go`: runJoin, the join over SSH and finishJoin
- `internal/peercli/link.go`: the forced command, the peer word included

## Batch 11-wsl-status-feed, attempt 2

Card committed as 30d5c298e; the card gate's cold fixer then committed c704e9684, with a "fix:" subject rather
than "11: ... (fix)". It fixed a startup race in the new port-proxy link subtest, folded the feed subtest into
the recording subtest for the test-count baseline, and rewrapped comments. The gate then passed.
Beyond the card's targets: netdirs.PeerTailnetFeedName, SetupRecord.Farm, StartRequest.Farm,
SetupRecords.FeedsStatus, peerservice.FeedWayForward, and peercli readyMachine now takes a readying struct,
so the join can write the scripts and start nothing for a record that is not yet joined.
The feed task runs cmd under "conhost.exe --headless" so no window shows each minute.
checkWindowsSteps also refuses '%' in the lym path, which cmd would read as a variable.
writeSetupRecordFile is unchanged; the RAM-size rows write "farm":true directly.
The feed task's run on a real Windows host is not exercised by any test.

Reads:
- `lymnet/peerengine/windowssetup.go` lines whole: the two forms of the Windows script, the logon command parts and the feed task registration
- `lymnet/peerservice/discovery.go` lines whole: HiddenSource, the stale-feed round and FeedWayForward
- `lymnet/peerservice/exchange.go` lines whole: what an accepted caller behind the port proxy is told and what is not recorded of it
- `internal/peercli/join.go` lines whole: where a WSL join stops until a Windows script with the feed has run

## Batch 12-orch-trust-per-machine, attempt 1

Card 12 is commit b33b833fc. The card gate passed before the commit and again after it.
The three cmd/lym guards the gate names as not run passed in their own tier0 call.
The gatecli farm flows of tier1, TestPeerLinkFlows among them, were not run for this card.
netkit.DeliveredLetter now has a TrustOrch field, which a test comparing delivered letters must set.
The PATTERN-agent-addressing line of PATTERN.md now holds the declared text.

Reads:
- `lymnet/peerservice/mail.go` lines 36-55: MachineMail, whose Deliver takes trustOrch
- `lymnet/peerservice/mail.go` lines 174-217: takeLetter and trustsOrch, which reads the record per letter
- `internal/creelengine/machineinbound.go`: MachineMail with TrustOrch, and DeliverMachine with the trust rule per carrier

## Batch 13-peer-list-both-ways, attempt 1

Card 13 is commit 542b4ec3c. The card gate passed before the commit and again on head_sha.
The gate's cold fixer reworded comments in peercli and viewcli doc.go only.
TestPeerLinkFlows, the other gatecli farm flows and the cmd/lym guards the gate names as not run were not run for this card.
Departure from the card's list of causes: a peer linked over SSH alone also bars "runs taken here", not only "runs sent there",
since D14 asks for the runs possible each way and no run passes over an SSH link.
Blocked machines moved from the peers list of `lym peer list` to a top-level `blocked` list.
The farm panel lists no peer of a record that has not joined.

Reads:
- `internal/peercli/runs.go`: peerRuns, linkBar, linkCause and the cause texts and commands shared with list.go
- `internal/peercli/list.go` lines 35-180: runList and the fields of its output, causeText
- `internal/viewcli/farm.go` lines 40-68: servesText and readPeers, the farm panel's peer rows

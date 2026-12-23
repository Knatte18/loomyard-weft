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

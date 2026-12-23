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

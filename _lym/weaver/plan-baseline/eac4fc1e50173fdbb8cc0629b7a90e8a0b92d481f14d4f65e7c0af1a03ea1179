# Card 1 — The tailnet status carries each node's stable id

**Edit:**
- `lymnet/tailnet#Node`
- `lymnet/tailnet#nodeJSON`
- `lymnet/tailnet#nodeJSON.node`
- `lymnet/tailnet/testdata/status.json`
- `lymnet/tailnet_test#requireNodeKinds`
- `lymnet/tailnet_test#TestTailnetStatusHoldsDiscoveryToItsOwnUsersUntaggedPeers`

**Create:**
- `plan:lymnet/tailnet#Status.NodeAt` -> `func (s Status) NodeAt(address netip.Addr) (Node, bool)`

**Extends:**
- `lymnet/tailnet/doc.go`

**Intent:** D3 records a peer with its node's stable id, the `ID` string of each node in `tailscale status --json`.
`Node` gains `ID string`, and `nodeJSON` the member `ID` with the JSON name `ID`; `nodeJSON.node` copies it.
A node without the member reads as an empty id and is no error.
`Status.NodeAt` returns the peer node that lists the address and passes the check `Admits` makes today, own user and untagged.
`Admits` answers through it, so the method is reached from the peer service in this card.
The recording `lymnet/tailnet/testdata/status.json` was cut without `ID`:
add an invented id to `Self` and to each peer, in the shape tailscale prints, and note the addition where the recording names its source.
`requireNodeKinds` also asks for `ID`, so the tier3 contract test holds the field on a real tailscale.
`TestTailnetStatusHoldsDiscoveryToItsOwnUsersUntaggedPeers` asserts the literal id of `Self` and of one admitted peer through `NodeAt`,
and that `NodeAt` finds neither a tagged node nor one of another user.
The test is `tier0` and gains no measurable time, under 0.1 seconds.
`doc.go` says what the id is for.

**ImpactSummary:** One added struct field and one method; the only callers are the peer service, whose behaviour stays, and the tailnet tests.

**Commit:** 1: read the stable node id from the tailnet status

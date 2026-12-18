# Card 1 — tailnet-status

**Create:**
- `lymnet/tailnet/doc.go`
- `lymnet/tailnet/testdata/status.json`
- `lymnet/tailnet/testmain_test.go`
- `lymnet/tailnet/status_test.go`
- `lymnet/tailnet/contract_test.go`
- `plan:lymnet/tailnet#Node` -> `type Node struct`
- `plan:lymnet/tailnet#Status` -> `type Status struct`
- `plan:lymnet/tailnet#ErrNoTailscale` -> `var ErrNoTailscale error`
- `plan:lymnet/tailnet#readBound` -> `const readBound = 10 * time.Second`
- `plan:lymnet/tailnet#Read` -> `func Read(ctx context.Context) (Status, error)`
- `plan:lymnet/tailnet#Parse` -> `func Parse(data []byte) (Status, error)`
- `plan:lymnet/tailnet#Status.Discovers` -> `func (s Status) Discovers() bool`
- `plan:lymnet/tailnet#Status.Dials` -> `func (s Status) Dials() []netip.Addr`
- `plan:lymnet/tailnet#Status.Admits` -> `func (s Status) Admits(address netip.Addr) bool`
- `plan:lymnet/tailnet_test#TestTailnetStatusHoldsDiscoveryToItsOwnUsersUntaggedPeers` -> `func TestTailnetStatusHoldsDiscoveryToItsOwnUsersUntaggedPeers(t *testing.T)`
- `plan:lymnet/tailnet_test#TestContract_TheRealTailscaleStatusCarriesTheFieldsDiscoveryReads` -> `func TestContract_TheRealTailscaleStatusCarriesTheFieldsDiscoveryReads(t *testing.T)`

**Edit:**
- `cmd/lym#networkLayerPackages`
- `pattern/PATTERN-network-module.md`

**Extends:**
- `pattern/PATTERN-test-stand-ins.md`

**Uses:**
- `lymnet/spawn#Command`
- `lymnet/spawn#OutputQuiet`
- `lymnet/testkit/tiercheck#Require`
- `lymnet/testkit/testmain#Main`

**Intent:** D12's tailscale status reader, the one module that reaches the `tailscale` program, in a new network-layer package `lymnet/tailnet` (D2 puts discovery in the network layer).

`Node` holds what discovery reads of one node: `Addresses` (`[]netip.Addr`, from `TailscaleIPs`), `UserID` (int64), `Tags` (`[]string`; absent or empty reads as untagged, as Tailscale's `PeerStatus.IsTagged` does) and `Online` (bool).
`Status` holds `Self Node` and `Peers []Node`, from `Self` and the values of the `Peer` map.
`Parse` decodes `tailscale status --json` into a `Status` and reads only those fields, so every other field of a later tailscale is ignored; a body that is no JSON object is an error naming the program's output.
`Read` runs `tailscale status --json` through `spawn.Command` and `spawn.OutputQuiet`, since the peer service polls it each minute, bounded by `readBound`, and parses it.
A missing program returns `ErrNoTailscale`, so the caller runs no discovery and keeps the token flow (D12, D17); a failed run returns its error and the caller reads again.

The decisions over a status, a pure core that the peer service only asks:
- `Discovers` is true when `Self` holds an address and carries no tag; a tagged machine runs no discovery (D12's bound).
- `Dials` returns the first IPv4 address of each peer that is `Online`, untagged and of `Self.UserID`, in the order of the status's peers sorted by address.
- `Admits` is true when the address is one of the addresses of an untagged peer of `Self.UserID`, online or not; a tagged peer and a peer of another user are refused, since a tagged node's `UserID` names the user who created it.

The recorded boundary, per the stand-ins background: `testdata/status.json` is the output of `tailscale status --json` of tailscale 1.106.4 on this machine, cut to `Version`, `Self` and `Peer` and to each node's `HostName`, `TailscaleIPs`, `UserID`, `Tags` and `Online`; `doc.go` names its source (the command, the date and the version), as `netkit`'s doc names its recording.
This machine's tailnet holds no tagged node and no node of another user, so no recording of those states can be made here: the tag and user decisions are tested over `Status` values the test builds, which are the parsed form and pure input to the core, never a recording written by hand.

Tests, one file per tier:
`TestTailnetStatusHoldsDiscoveryToItsOwnUsersUntaggedPeers`, in `status_test.go`, tier0, about 0.1 s: `Parse` of the recording wants its self's two addresses and user and its one peer as online, carrying no tag and of the same user, with literal values read from the file;
then table rows over built statuses, each with literal wants: a same-user online peer is dialled and admitted; an offline one is admitted and not dialled; a peer of another `UserID` and a tagged peer of the same user are neither dialled nor admitted; a tagged self and a self with no address do not discover; an address no node lists is not admitted.
`TestContract_TheRealTailscaleStatusCarriesTheFieldsDiscoveryReads`, in `contract_test.go`, tier3, run by hand: it runs the real `tailscale status --json` and wants every field name `Parse` reads present at the place the recording has it, comparing field names and value kinds, never values.

`lymnet/tailnet/testmain_test.go` runs the package's tests through `testmain.Main`, as every lymnet test package does; untagged.

`cmd/lym#networkLayerPackages` gains `tailnet`, so the layer test holds the package to the network layer, and the network-module background's list of the network layer's packages names it.
The guard that every production function is reached from a main runs only at upkeep (`//lym:only upkeep`), and card 9 wires `Read` into the peer service mode, so `Read` waits for its caller without an allow-list entry.
The stand-ins background lists the tailscale boundary beside the others: its recording, its reader test and its contract test.

**ImpactSummary:** A new leaf package of the network layer with no caller yet, and one name added to the layer test's list.

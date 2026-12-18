# Card 9 — peer-service-discovers

**Create:**
- `plan:lymnet/peerservice#InWSL` -> `func InWSL() bool`
- `plan:lymnet/peerservice#distroAddress` -> `func distroAddress() (netip.Addr, error)`
- `plan:lymnet/peerservice#Discovery.Kick` -> `func (d *Discovery) Kick()`

**Edit:**
- `plan:lymnet/peerservice#Discovery`
- `plan:lymnet/peerservice#Discovery.Run`
- `lymnet/farmserve#Host`
- `lymnet/farmserve#PeerService`
- `lymnet/farmserve#RunPeerService`
- `lymnet/farmserve#runPeerServiceMode`
- `lymnet/farmserve_test#TestThePeerServiceWritesThePolicyOnceItsDirectoryExists`
- `lymnet/farmserve_test#testHost`
- `lymnet/farmserve/doc.go`
- `cmd/lym#farmHost`
- `lymnet/peerservice/doc.go`

**Uses:**
- `plan:cmd/lym#hubFactsReader`
- `plan:lymnet/tailnet#Read`
- `lymnet/peerengine#HasFarmUser`

**After:**
- `7-hub-facts-reader`
- `8-offer-exchange`

**Intent:** D12 and D3: the peer service mode that `lym peer start` starts runs discovery beside its policy sync, and asks lym's hub facts reader at each exchange and each approval.

`farmserve.Host` gains `HubFacts peerservice.HubFacts`, the second of D3's interfaces, which `cmd/lym#farmHost` sets to `hubFactsReader{}`; a mode that needs it and finds it nil fails loud as a wiring fault; `farmserve`'s `testHost` sets it to `netkit.StandInHubFacts{Set: "none"}`, so a farm mode that runs through it in a test finds it set.
`PeerService` gains `Discovery *peerservice.Discovery`; nil runs no discovery, which the sync's own test uses.
`RunPeerService`, holding its lock, runs `Discovery.Run` beside the sync loop and ends when ctx ends.
A discovery that returns an error is logged once per episode through `netlog` and run again after `peerServiceRecheck`, so a failed bind or read never leaves the machine without discovery until a restart; it never ends the sync.
On each change of the peer record the sync already wakes for, `RunPeerService` calls `Discovery.Kick`, which has the next pass dial at once each peer of the current status that the record approves and holds no link with, and, over each open link, re-check the link's approval and send a fresh offer and link frame (card 10), without waiting out the recheck; `Kick` reaches open links that way and never by dialling; that exchange asks the reader again, so the offer an approval leads to carries the hubs as they are then (D3's each approval), and the link of a newly approved pair opens within the second.
`Kick` only wakes the loop: a kick while a pass runs is kept for the next, and kicks come no closer than the sync's one-second floor.
`runPeerServiceMode` builds the discovery: `Dirs` from `Host.Peers`, `Facts` from `Host.HubFacts`, `Machine` from `Host.Machine`, `FarmUser` from `peerengine.HasFarmUser`, `Operator` the current user's login name, `Status` `tailnet.Read`, `WSL` from `InWSL`, and `WSLAddress` `distroAddress`.
`InWSL` reports a WSL distribution as `peercli`'s `wslDistro` does, without the name the module does not need: by `WSL_DISTRO_NAME`, by the `WSLInterop` file, or by `/proc/sys/kernel/osrelease` naming `microsoft` in any case.
`lymnet` imports no lym package, so `peerservice` declares the release path and the mark itself and takes neither from `internal/desktoplauncher`.
`distroAddress` returns the first IPv4 address of a non-loopback interface that is up, the address `hostname -I` names first, which D10's port proxy points at.

Bound: discovery runs only in the operator's own peer service, which `lym peer start` started; it grants nothing (card 8), and a kick dials only peers the record already approves and holds no link with, and otherwise acts on open links as card 10 says.

Test: `TestThePeerServiceWritesThePolicyOnceItsDirectoryExists` (tier0) builds its `PeerService` with a nil `Discovery`, unchanged otherwise; discovery's behaviour is card 8's tests, the kick a latency gain no test pins, as the sync's watch wake is, and this card wires them, as `farmHost` wires the other host facts with no test of its own.

`farmserve`'s `doc.go` says the mode runs discovery and restarts it after an error; `peerservice`'s names `InWSL`, the address it listens on there, and the kick.

**ImpactSummary:** The peer service mode gains discovery and Host one field that cmd/lym sets; the sync's test builds its service with no discovery; no other mode reads the new field.

# Card 7 — hub-facts-reader

**Create:**
- `lymnet/peerservice/doc.go`
- `plan:lymnet/peerservice#Hub` -> `type Hub struct`
- `plan:lymnet/peerservice#HubFacts` -> `type HubFacts interface`
- `plan:lymnet/testkit/netkit#HubFactSets` -> `func HubFactSets() map[string][]peerservice.Hub`
- `plan:lymnet/testkit/netkit#StandInHubFacts` -> `type StandInHubFacts struct`
- `plan:lymnet/testkit/netkit#StandInHubFacts.Hubs` -> `func (s StandInHubFacts) Hubs() ([]peerservice.Hub, error)`
- `plan:cmd/lym#hubFactsReader` -> `type hubFactsReader struct`
- `plan:cmd/lym#hubFactsReader.Hubs` -> `func (r hubFactsReader) Hubs() ([]peerservice.Hub, error)`
- `plan:cmd/lym#TestHubFacts_TheStandInAnswersAsTheReaderDoes` -> `func TestHubFacts_TheStandInAnswersAsTheReaderDoes(t *testing.T)`

**Edit:**
- `cmd/lym#networkLayerPackages`
- `pattern/PATTERN-network-module.md`

**Extends:**
- `lymnet/testkit/netkit/doc.go`
- `pattern/PATTERN-test-stand-ins.md`

**Uses:**
- `internal/hubregistry#Open`
- `internal/hubregistry#Records.Live`
- `internal/hubregistry#Records.Record`
- `internal/hubgeom#PrimeOfHub`
- `internal/gateslot#LoadConfig`
- `internal/gateslot#FarmEnabledKey`
- `internal/gateslot#FarmPeersKey`
- `internal/gateslot#FarmPackagesKey`
- `internal/gateslot#ConfigSpec`
- `internal/fabricengine#ConfigDirs`
- `internal/fabricengine#HubOriginURL`
- `internal/configengine#Set`
- `internal/netstate#PeerDirs`
- `lymnet/peerengine#StripOriginCredentials`
- `internal/hubforge#NewHub`

**Intent:** D3's hub facts reader: the module's second interface, which lym implements and the peer service asks at each offer exchange, with its stand-in and the contract test that holds them together.

A new network-layer package, `lymnet/peerservice`, holds the peer service's network side (discovery in card 8, the link in card 10); `cmd/lym#networkLayerPackages` gains `peerservice`, and the network-module background's list of the network layer's packages and its passage on the two interfaces lym implements name it and `HubFacts`.
`Hub` holds `Origin`, `Peers` (`gate.farm.peers`) and `Packages`: `gate.farm.packages` plus the `SystemPackages` of the hub's farm language and of `gate.farm.toolchains`' languages, read through the gate config's `Languages.FarmOf` for the farm language of the config's language row, so the offer carries the libraries a toolchain loads.
`HubFacts` is the interface with one method, `Hubs() ([]Hub, error)`: this machine's live hubs whose `gate.farm.enabled` is on, in origin order.

lym's reader, `hubFactsReader`, in `cmd/lym`, holds `State func() (string, error)`, the per-user state directory (nil means `netstate.PeerDirs`'s state).
`Hubs` opens the machine's hub records with `hubregistry.Open` and reads `Live`, and for each hub reads its prime through `hubgeom.PrimeOfHub` and its gate config through `gateslot.LoadConfig(fabricengine.ConfigDirs(prime))`, which reads through `configengine`; a hub with the farm off is left out.
Its packages are `gate.farm.packages` with the `SystemPackages` that `Config.Languages.FarmOf` returns for the hub's farm language and for each of `gate.farm.toolchains`, each name once.
Its origin is `fabricengine.HubOriginURL` stripped of credentials by `peerengine.StripOriginCredentials`.
A hub whose prime, config or origin does not read is left out with a Warn naming the hub and the cause, as `peercli`'s `liveHubs` does, so one broken hub hides no other; a failure to open the records is returned.
Card 9 hands it to the peer service.

The stand-in, in the plain test-support package `netkit`: `HubFactSets` returns the named fact sets, `none` (no hub), `one` (one hub with two peers and the packages `git`, `libssl-dev` and `libunwind8`) and `two` (two hubs, one with no package), each origin a literal `https://example.invalid/…` URL; `StandInHubFacts{Set}` returns the set it names and no other, and an unknown name is an error.

Test, tier1, in `cmd/lym/hubfacts_integration_test.go`, a file holding that test alone: `TestHubFacts_TheStandInAnswersAsTheReaderDoes`, one row per name of `HubFactSets`: for each hub of the set it builds a `hubforge` hub, sets its origin remote to the set's origin and its `farm.enabled`, `farm.peers` and `farm.packages` through `configengine.Set`, giving each hub of a set a farm language whose row names no `SystemPackages`, except the hub of `one`, whose farm language is a shipped one whose row names `libunwind8` there, so the packages of `one` are `git`, `libssl-dev` and `libunwind8` with `gateslot.ConfigSpec` (as gatecli's farm tests set gate keys), adds one more hub with the farm off, records every hub in a temp state directory's hub records through `hubregistry.Records.Record`, and wants `hubFactsReader{State: <that directory>}.Hubs()` equal to `StandInHubFacts{Set: <name>}.Hubs()` by `cmp.Diff`.
The farm-off hub is the row that holds the filter.

`netkit`'s `doc.go` names the hub fact sets beside the language sets; the stand-ins background, which says the reader's stand-in comes with the peer service, names `netkit.StandInHubFacts` and the contract test.

**ImpactSummary:** A new network-layer package holding one interface and one value type, a netkit stand-in and lym's implementation in cmd/lym with no caller yet; the layer test's list gains one name.

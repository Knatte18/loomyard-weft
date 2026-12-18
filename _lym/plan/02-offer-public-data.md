# Card 2 — offer-public-data

**Create:**
- `plan:lymnet/peerengine#OfferHub` -> `type OfferHub struct`
- `plan:lymnet/peerengine#BuildOffer` -> `func BuildOffer(dirs Dirs, request OfferRequest) (Offer, error)`
- `plan:lymnet/peerengine#EncodeOffer` -> `func EncodeOffer(offer Offer) (string, error)`
- `plan:lymnet/peerengine#Offer.WithHost` -> `func (o Offer) WithHost(host string) Offer`
- `plan:lymnet/peerengine#OfferLogin` -> `func OfferLogin(record Record, mode Mode, operator string, sshdAnswers bool) (user, port string, err error)`
- `plan:lymnet/peerengine#SSHDAnswers` -> `func SSHDAnswers(port string) bool`
- `plan:lymnet/peerengine#checkPackages` -> `func checkPackages(hubs []OfferHub) error`
- `plan:lymnet/peerengine#packageNamePattern` -> `var packageNamePattern = regexp.MustCompile("^[a-z0-9][a-z0-9+.-]+$")`

**Edit:**
- `lymnet/peerengine#Offer`
- `lymnet/peerengine#OfferRequest`
- `lymnet/peerengine#MakeOffer`
- `lymnet/peerengine#ReadOffer`
- `lymnet/peerengine#checkOffer`
- `lymnet/peerengine_test#TestOfferRoundTripsIntoTheApprovingRecord`
- `lymnet/peerengine/doc.go`
- `internal/peercli#offerDestination`
- `internal/peercli#runOffer`
- `internal/peercli#newCommand`
- `internal/peercli#TestPeerVerbs`
- `internal/peercli#deps`
- `internal/peercli#productionDeps`
- `internal/peercli#newHarness`
- `internal/peercli#unlinkedWayForward`
- `internal/peercli#linkedHub`
- `internal/peercli#liveHubs`
- `internal/gatecli#peerCause`
- `internal/peercli/doc.go`

**Uses:**
- `lymnet/peerengine#ensurePeerKey`
- `lymnet/peerengine#cleanOrigins`
- `lymnet/peerengine_test#offerToken`
- `lymnet/peerengine_test#machineDirs`
- `internal/peercli#wslDistro`

**Intent:** D12's offer, the public data two machines exchange: it carries the hubs and their OS packages, may carry no release key (D13), and may leave its host out in a WSL distribution.

`Offer` gains `Hubs []OfferHub` (`json:"hubs,omitempty"`), each `OfferHub` an `Origin` and its `Packages` (`gate.farm.packages` plus the `SystemPackages` of the hub's farm language and of `gate.farm.toolchains`' languages, read through `Config.Languages.FarmOf` for the farm language of the config's language row, as `farmSetupPackages` reads them), and `SSHUser` and `SSHPort` (`json:"ssh_user,omitempty"`, `json:"ssh_port,omitempty"`), set in place of `SSH` when the offering machine cannot name its host.
`ReleaseKey` becomes `json:"release_key,omitempty"`: an offer of a machine that trusts no key carries none.
`OfferRequest` gains `Hubs`, `SSHUser` and `SSHPort`.
`BuildOffer` returns the offer `MakeOffer` encodes, making the key as today or reusing the one the key file holds; it puts in the release key this machine trusts, and none when it trusts none, so `lym peer offer` and discovery no longer refuse there.
It refuses a hub whose package name `checkPackages` rejects, naming the hub's origin and the package name that is no Debian package name, so the operator corrects it here, in that hub's `gate.farm.packages` or in the language row that names it; a fresh offer would carry the same name.
`MakeOffer` is `BuildOffer` then `EncodeOffer`; its doc drops the refusal, and it no longer calls `requireTrust`, which card 5 deletes with its last caller.
`EncodeOffer` writes the `lympeer1.` token.
`Offer.WithHost` returns the offer with `SSH` set to `ssh://<SSHUser>@<host>:<SSHPort>` when it names no `SSH` and carries `SSHUser`, and the offer unchanged otherwise; the machine that dialled a WSL distribution fills in the address it dialled with it.
`ReadOffer` no longer refuses a token with no release key, and still refuses one whose key does not parse; it refuses a hub with an empty origin, and through `checkPackages` a package name `packageNamePattern` rejects (Debian's package name form), since a package name reaches the peer setup script that root runs, naming the offering machine and that its operator corrects that hub's farm packages there; and it cleans each origin as `cleanOrigins` does.

`OfferLogin` is the one rule of an offer's login user and port, which `lym peer offer` and the peer service share (D12):
the farm user in farm-user mode, and the operator's user on any other machine only while `sshdAnswers` reports an sshd on the recorded port, empty strings otherwise;
the port is the record's `SSHPort`; a farm-user or own-user machine with no recorded port is refused naming `lym peer start`, which records it; a machine in no mode with no recorded port names no destination.
`SSHDAnswers` reports whether a TCP connection to the loopback address at the port opens within two seconds; the callers hand its answer to `OfferLogin`, which stays a pure rule.
`internal/peercli#offerDestination` calls both in place of its own rule and keeps choosing the host.
`internal/peercli#deps` gains `sshdAnswers func(port string) bool`, so `offerDestination` makes no real loopback dial in a test: `productionDeps` wires it to `peerengine.SSHDAnswers`, and `newHarness` sets it to answer true.

`checkOffer` refuses an offer that names neither `SSH` nor a host-filled destination while it carries `SSHUser`, the token of a WSL distribution made without `--ssh`: it names `lym peer offer <this machine> --ssh ssh://<user>@<host>:<port>` on that machine, since only that operator knows the host's address.
`checkOffer`'s comparison of release keys runs only when the offer names a key; how an approval treats an offer with none, and a machine that trusts none, is card 5's.
Until then `Approve` still requires trust as today.

`runOffer`, on WSL (`d.wsl`) with no `--ssh`, makes the token with `SSHUser` and `SSHPort` and no host, and its envelope's `note` says that the token names no host and that `--ssh ssh://<user>@<host>:<port>` with the Windows host's tailnet address gives one.
Off WSL it keeps the snapshot's destination, the user now from `OfferLogin`.
On either path `runOffer` fills `OfferRequest.Hubs` from `d.liveHubs`: each live hub with the farm on whose `gate.farm.peers` names the peer, with its origin and its packages as `OfferHub` defines them, so the token flow, the only one between two WSL distributions or with a tagged node (D17), carries the hubs and their packages, and `approve --offer` records them.
`internal/peercli#linkedHub` gains `Origin` (the hub's origin URL stripped of credentials, as card 7's reader makes it) and `Packages` (as `OfferHub` defines them), which `liveHubs` fills from the gate config it already reads, through that config's `Languages.FarmOf`, and the hub's origin remote.
`newCommand`'s offer `Long` drops the sentence that the verb needs a release key this machine trusts and says what a WSL distribution's token lacks.
`internal/peercli#unlinkedWayForward` and `internal/gatecli#peerCause` no longer name `lym machine release trust` as a step that makes a peer, since an offer and an approval need no trust; their way forward names discovery and `lym peer approve <machine>`, or the token flow.

Tests, tier0, about 0.1 s together:
`TestOfferRoundTripsIntoTheApprovingRecord`: its `MachineTrustingNoKeyRefusesBothVerbs` row becomes two: `MakeOffer` on a machine that trusts no key returns a token whose `ReadOffer` has an empty `ReleaseKey`, and `Approve` there is still refused naming `lym machine release trust` (card 5 changes that row);
a new row: an offer with two hubs, one with packages `git` and `libssl-dev`, reads back equal through `ReadOffer`; `BuildOffer` with a hub naming the package `git;reboot` is refused naming the hub's origin, and a token carrying that name, encoded by the test through `EncodeOffer` of a hand-built `Offer`, is refused by `ReadOffer` naming the offering machine;
a new row: a hostless offer's `WithHost("100.64.0.7")` names `ssh://lymfarm@100.64.0.7:2222`, and `Approve` of the hostless token is refused naming `--ssh`;
a new row of literal `OfferLogin` cases: farm-user mode names `lymfarm` whatever `sshdAnswers`; own-user mode names the operator with `sshdAnswers` and nothing without it; a farm-user record with no port is refused naming `lym peer start`; a no-mode record with no port names nothing and no error.
`TestPeerVerbs`: a WSL harness runs `lym peer start` first, which records its port, and then its offer with no `--ssh` names no host in its token and its note names `--ssh`;
the own-user row of the dependency's offer-destination card, an own-user machine's offer naming the operator's user, runs with `sshdAnswers` true, and a row with `sshdAnswers` false has an offer that names no destination;
the offer token of a harness whose live hub names the peer, the packages `git` and `libssl-dev` and a farm language whose row names no `SystemPackages` reads back through `ReadOffer` with that hub, and one whose farm language row names `libunwind8` there reads back with it after `libssl-dev`;
the list row's text that asserted `lym machine release trust` as a step toward a peer takes the new way forward.

`peerengine`'s `doc.go` says what an offer carries, that it may carry no release key and no host, and the login rule; `peercli`'s says how a WSL distribution's offer is formed.

**ImpactSummary:** The offer token gains optional fields an earlier build's ReadOffer ignores; MakeOffer stops refusing without trust; the destination rule moves from peercli into peerengine; only peerengine's and peercli's tests read the token.

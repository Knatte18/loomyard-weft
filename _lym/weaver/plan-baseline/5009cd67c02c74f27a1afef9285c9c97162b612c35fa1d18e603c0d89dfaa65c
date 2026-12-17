# Card 1 — ssh-destination

**Create:**
- `lymnet/sshdest/sshdest.go`
- `plan:lymnet/sshdest#Endpoint` -> `type Endpoint struct`
- `plan:lymnet/sshdest#Parse` -> `func Parse(destination string) (Endpoint, bool)`

**Delete:**
- `lymnet/farmcore#defaultSSHPort`
- `lymnet/farmcore#Endpoint`
- `lymnet/farmcore#ParseDestination`

**Edit:**
- `lymnet/farmcore#ChoosePeer`
- `lymnet/farmcore/doc.go`
- `lymnet/peerengine#Record.SetupPort`
- `lymnet/peerengine#storeSetupDestination`
- `internal/peercli#unlinkedHubPeers`
- `internal/peercli#farmDestination`
- `internal/peercli#runOffer`
- `internal/farmserve#refusalToLogIn`
- `internal/gatecli#otherPeerLine`
- `internal/gatecli#pairedFarmMachine.reachedAt`
- `pattern/PATTERN-leaf-packages.md`
- `pattern/PATTERN-cli-cobra.md`
- `docs/overview.md`

**Uses:**
- `lymnet/farmcore_test#TestChoosePeer`
- `lymnet/peerengine/doc.go`
- `internal/peercli/doc.go`
- `internal/gatecli/doc.go`

**Intent:** Break the one edge from the network layer to the farm layer: `lymnet/peerengine` imports `lymnet/farmcore` for `ParseDestination` alone.
The parser of an SSH destination is the network layer's, so it moves into a package of its own, `lymnet/sshdest`.
That package imports the standard library only, which lets `farmcore` import it and still do no I/O.

- `sshdest.Endpoint` is today's `farmcore.Endpoint` (`User`, `Host`, `Port`).
- `sshdest.Parse` is today's `farmcore.ParseDestination`, its body and doc comment unchanged but for the name; port 22 stays the default.
- `farmcore` keeps every farm decision: placement, listener and server starts, peer choice, admission, route and pick.
- Every caller listed above replaces `farmcore.ParseDestination` with `sshdest.Parse`.
  `grep -rn 'farmcore\.\(ParseDestination\|Endpoint\)' --include=*.go .` found them, and prints nothing after the card.
- `farmcore/doc.go` and the `lymnet/farmcore` entry of `PATTERN-leaf-packages.md` say: the standard library and `lymnet/sshdest` only.
  `PATTERN-leaf-packages.md` gains an entry for `lymnet/sshdest`: the standard library only, no I/O.
- `PATTERN-cli-cobra.md`'s list of the packages `peercli` calls gains `sshdest`.
- `docs/overview.md`'s tree gains a line for `lymnet/sshdest/`.

This is a pure move; `TestChoosePeer` and `lymnet/peerengine`'s setup tests drive the parser as before.

**ImpactSummary:** Eight callers in five packages change one qualifier; no behaviour changes.

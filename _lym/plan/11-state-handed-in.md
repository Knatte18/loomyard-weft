# Card 11 — state-handed-in

**Create:**
- `plan:internal/netstate#ReleaseDirs` -> `func ReleaseDirs() (lymrelease.Dirs, error)`
- `plan:internal/netstate#PeerDirs` -> `func PeerDirs() (peerengine.Dirs, error)`
- `internal/netstate/doc.go`

**Edit:**
- `internal/lymrelease#UserDirs` -> `func UserDirs(state string) Dirs`
- `internal/lymrelease#Machine`
- `internal/lymrelease#installParts`
- `internal/lymrelease_test#newOffer`
- `internal/lymrelease_test#TestInstall`
- `internal/peerengine#UserDirs` -> `func UserDirs(state string) Dirs`
- `internal/testkit/releasekit#Machine`
- `internal/testkit/releasekit/doc.go`
- `internal/farmlisten_test#newReceiver`
- `internal/machinecli#productionDeps`
- `internal/machinecli#readPeerRecord`
- `internal/machinecli#spawnOwnUserServer`
- `internal/peercli#productionDirs`
- `internal/peercli#liveHubs`
- `internal/gatecli#farmReleaseMachine`
- `internal/gatecli#runFarmStart`
- `internal/gatecli#resolvePeer`
- `internal/gatecli#keptOffEntries`
- `internal/gatecli#reapprovalSteps`
- `internal/gatecli#peerKeyPath`
- `internal/gatecli#peerForward`
- `cmd/lym#farmOwnUserOptions`
- `cmd/lym#farmWatchCommand`
- `tools/deploy#run`
- `docs/overview.md`

**Extends:**
- `internal/lymrelease/doc.go`
- `internal/peerengine/doc.go`
- `pattern/PATTERN-cli-cobra.md`

**Uses:**
- `internal/machinecli/doc.go`
- `internal/peercli/doc.go`
- `tools/deploy/doc.go`

**Intent:** Have lym hand in the two places the packages being moved resolve themselves today, while they still lie in lym.

- **State directory.** Both `UserDirs` take the per-user lym state directory and return the places under it, with no error.
  The new package `internal/netstate` resolves that directory through `standalonestate.UserStateDir`:
  `ReleaseDirs` returns `lymrelease.UserDirs` of it, and `PeerDirs` returns `peerengine.UserDirs` of it.
  `PeerDirs` keeps the wrap "resolve peer directories".
  Every lym caller of the two old functions, all listed above, calls the matching `netstate` function and treats its error as it does now.
  `machinecli`'s `productionDeps` hands `netstate.ReleaseDirs` in as the `releaseDirs` seam.
  The new package's doc names it as lym's resolver of the state directory it hands to the release and peer packages,
  and `docs/overview.md`'s package tree gains its line.
- **Temp directory.** `lymrelease.Machine` gains the field `TempDir func() (string, error)`, which names the directory an install unpacks into.
  Its comment says an install needs it, as `Probe`'s does, and that another use may leave it nil.
  `installParts` makes its extraction directory under what it returns, with the pattern it uses now, and removes it as now.
  The builders of a machine that installs set it:
  `farmReleaseMachine` and `farmOwnUserOptions` to `lymtemp.Dir`, and each test builder to a function that returns one directory, taken from `TempDir` once when the machine is built.
  A function that made a new directory at each call would leave the escape check below looking at an empty one.

The two package docs each add a line on what the caller hands in.
`pattern/PATTERN-cli-cobra.md` adds `netstate` to the lists of what `peercli` and `machinecli` call.

`TestInstall`'s check that no tar entry lands outside the extraction directory reads the machine's own temp directory in place of `lymtemp.Dir`;
the extraction directory lies directly in it, so an escaping entry would still land there.
Every other check of that test holds unchanged.
The card changes no behavior, so the packages' existing tests cover it;
the changed ones stay `tier0` and add no time.

**ImpactSummary:** Two functions lose their environment read and one struct gains a seam; all callers are re-pointed here and no path on disk changes.

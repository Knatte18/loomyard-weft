# Card 12 — signed-deploy

**Create:**
- `tools/deploy/doc.go`
- `plan:tools/deploy#releasePlugin` -> `const releasePlugin = "ly"`
- `plan:tools/deploy#hubFarm` -> `type hubFarm struct`
- `plan:tools/deploy#readHubFarms` -> `func readHubFarms() ([]hubFarm, error)`
- `plan:tools/deploy#releaseInput` -> `type releaseInput struct`
- `plan:tools/deploy#signRelease` -> `func signRelease(in releaseInput) (lymrelease.Signed, error)`
- `plan:tools/deploy#writeRelease` -> `func writeRelease(root string, dirs lymrelease.Dirs, destDir string, hubs []hubFarm) error`
- `plan:tools/deploy#startListeners` -> `func startListeners(out io.Writer, hubs []hubFarm, start func(dir string, argv []string) (string, error))`
- `plan:tools/deploy#TestSignRelease` -> `func TestSignRelease(t *testing.T)`
- `plan:tools/deploy#TestStartListeners` -> `func TestStartListeners(t *testing.T)`

**Edit:**
- `tools/deploy#run`

**Extends:**
- `docs/overview.md`

**Uses:**
- `internal/lymrelease#Sign`
- `internal/lymrelease#NextSerial`
- `internal/lymrelease#WriteRelease`
- `internal/lymrelease#WritePluginTar`
- `internal/lymrelease#ReleaseSerial`
- `internal/lymrelease#PrivateKey`
- `internal/farmlisten#ReadState`
- `internal/farmlisten#ReplaceListenerVerb`

**After:**
- `10-replacing-start`

**Intent:** Make a production deploy on a key-holding machine sign and write a release and start each farm-on hub's listener through the replacing start (D1, D7).

A production `run` reads `lymrelease.PrivateKey` over `lymrelease.UserDirs` before it installs the binaries; with no key it deploys as today and writes no release.
With a key it reads the hub farms before the install, since installing `lym` drains every running listener on its binary watch, and a drained listener's record no longer holds its farm or the farm's Hello serials.

- `readHubFarms` lists the live hubs of the records of hubs (`hubregistry` under `standalonestate.UserStateDir`), keeps those whose farm is on,
  read as `gateslot.LoadConfig` over `hubgeom.OwnSettingDirs` of the hub's prime, as `machinecli`'s setup reads a hub's gate config,
  and for each its listener's state record (`farmlisten.ReadState` over `fabriclayout.HubScratchDir`), whether a listener holds its lock (`farmlisten.Held`) and the prime's path.
  A hub whose config does not load is printed and left out.
- `releaseInput` carries every fact `signRelease` reads as a value: the commit, the time now, the platform, the plugin ref, the SHA-256 of the installed `lym` and `lymfarm`, the plugin tree hash, the release directory's serial (0 for none) and the hub farms.
  `writeRelease` gathers them, running `git rev-parse HEAD` and `git ls-files -s` and hashing the installed files; `signRelease` runs nothing and reads no clock.
- `signRelease` builds the manifest from `releaseInput`.
  Its serial is `NextSerial` over a floor: the serial `lymrelease.ReleaseSerial` reads when the release directory holds a manifest;
  otherwise the highest serial a farm-on hub's connected farm names in `ReleaseSerials`, 0 when the farms name none.
  With no manifest in the release directory and no farm-on hub whose listener holds its lock with a connected farm, it refuses, naming that cause and the way forward:
  run `lym gate farm pair` in a hub whose farm is on, which starts its listener, then deploy again.
- `writeRelease` writes the plugin tar, signs and calls `lymrelease.WriteRelease`. A refusal is printed and the deploy exits non-zero with the binaries already installed and no release written.
- Once the release is written, `startListeners` builds, for each farm-on hub, the argv `gate farm <farmlisten.ReplaceListenerVerb>` and the prime's path, and runs them through `start`,
  in production the new `lym` with that argv in that directory, and prints the decision it reports.
  A start refused in a tent, or failing, is printed with its output and never fails the deploy; the release then reaches the farm at that hub's next gate call.

`tools/deploy/doc.go` takes the package doc from `main.go`, whose package comment is removed, rewritten: a signed production deploy also writes a release that linked machines install through their farm listener, the static `lym` link,
and the release key's role; it no longer claims the deploy is the only install route or that each machine deploys on its own.
`docs/overview.md`'s deploy and farm text gains the release route: a signed deploy writes a release, and a linked machine's listener installs one the farm offers.

`TestSignRelease`, tier0, over `releaseInput` values with a test key and fixed times, has rows: an empty release directory with no connected farm refuses naming `lym gate farm pair`;
an empty directory with a connected farm whose Hello named serials signs above the highest of them; a connected farm naming none signs at the given time's nanoseconds;
a directory holding a release signs above its serial with the time set before it; the signed manifest verifies against the test key's public key.
`TestStartListeners`, tier0, with a fake `start` that records each directory and argv, holds that each hub is started in its prime with the argv `gate farm replace-listener`,
that the decision the start reports is printed, and that a refused start is printed and every later hub still starts.
The two add about half a second to a tier0 run, and spawn nothing: `signRelease` and `startListeners` take their facts and their start as values.

**ImpactSummary:** Grows deploy's production path by a hub read before the install and a release and listener step after it; the dev route and a keyless production deploy are unchanged.

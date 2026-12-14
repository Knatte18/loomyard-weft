# Card 2 — listener-reports-and-pushes

**Create:**
- `internal/testkit/releasekit/doc.go`
- `internal/testkit/releasekit/installed_plugins.json`
- `plan:internal/lymrelease_test#TestTheInstalledPluginsRecordingMatchesClaudeCode` -> `func TestTheInstalledPluginsRecordingMatchesClaudeCode(t *testing.T)`
- `plan:internal/testkit/releasekit#Signer` -> `func Signer(seed byte) ed25519.PrivateKey`
- `plan:internal/testkit/releasekit#Machine` -> `func Machine(tb testing.TB, lym string) lymrelease.Machine`
- `plan:internal/testkit/releasekit#OwnKey` -> `func OwnKey(tb testing.TB, machine lymrelease.Machine, signer ed25519.PrivateKey)`
- `plan:internal/testkit/releasekit#Pin` -> `func Pin(tb testing.TB, machine lymrelease.Machine, signer ed25519.PrivateKey)`
- `plan:internal/testkit/releasekit#Plugin` -> `func Plugin(tb testing.TB, content string) (lymrelease.PluginRef, []byte)`
- `plan:internal/testkit/releasekit#Release` -> `func Release(tb testing.TB, signer ed25519.PrivateKey, serial uint64, commit, lym string, ref lymrelease.PluginRef, pluginTar []byte) lymrelease.Signed`
- `plan:internal/testkit/releasekit#Hold` -> `func Hold(tb testing.TB, machine lymrelease.Machine, signed lymrelease.Signed, pluginTar []byte)`
- `plan:internal/testkit/releasekit#RecordPlugin` -> `func RecordPlugin(tb testing.TB, home string)`
- `plan:internal/testkit/releasekit#ProbedCommit` -> `func ProbedCommit(tb testing.TB, lym string) string`
- `plan:internal/farmlisten#heldRelease` -> `func heldRelease(machine lymrelease.Machine) (lymrelease.Signed, lymrelease.Manifest, bool, error)`
- `plan:internal/farmlisten#hub.report` -> `func (h *hub) report(held *heldFarm, hello farmwire.Hello, own string) bool`
- `plan:internal/farmlisten#sendRelease` -> `func sendRelease(conn *farmwire.Conn, signed lymrelease.Signed, pluginTar, lym string) error`
- `plan:internal/farmlisten#buildCause` -> `func buildCause(farm, own, lacking string) string`
- `plan:internal/farmlisten#farmRefusedCause` -> `func farmRefusedCause(machine string, serial uint64, cause string) string`
- `plan:internal/farmlisten_test#TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne` -> `func TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne(t *testing.T)`
- `plan:internal/farmlisten_test#receivePush` -> `func receivePush(t *testing.T, conn *farmwire.Conn) (farmwire.ReleaseHeld, []byte, []byte)`

**Edit:**
- `internal/farmlisten#hub.update`
- `internal/farmlisten#hub.provision`
- `internal/farmlisten#hub.newRelay`
- `internal/farmlisten#Options`
- `internal/farmlisten#Farm`
- `internal/farmlisten#State.DownReason`
- `internal/farmlisten#Paths`
- `internal/farmlisten#NewPaths`
- `internal/farmlisten/doc.go`
- `internal/gatecli#runFarmListen`
- `internal/farmlisten_test#TestDownReason`
- `internal/farmserve#TestUpdate`
- `internal/farmserve#startUpdatingFarm`
- `internal/farmserve#joinHub`

**Delete:**
- `internal/farmlisten_test#TestAFarmIsSentThisHubsLymWhenItsBuildDiffers`

**Uses:**
- `internal/farmlisten#hub.markDown`
- `internal/farmlisten#hub.setReleaseDown`
- `internal/farmlisten#sendBinary`
- `internal/gatecli/doc.go`
- `internal/farmlisten_test#greetAs`
- `internal/farmlisten_test#receiveBinary`
- `internal/farmlisten_test#startOnFreePort`
- `internal/farmlisten_test#waitState`
- `internal/farmserve#serveUpdatingFarm`
- `internal/farmserve#buildOf`
- `internal/farmserve#farmOf`
- `internal/farmserve#checkInstalled`
- `internal/testkit/farmkit#StartOnFreePort`
- `internal/testkit/farmkit#WaitState`
- `internal/testkit/llmkit#Claude`
- `internal/gateslot#RequestFarmLease`
- `internal/lymrelease#PluginInstalled`
- `plan:internal/farmwire#FrameReleaseHeld`
- `plan:internal/farmwire#FrameReleasePush`
- `plan:internal/farmwire#FrameReleasePushChunk`
- `plan:internal/farmwire#FrameRepin`
- `plan:internal/farmwire#ReleaseHeld`
- `plan:internal/farmwire#ReleasePush`
- `plan:internal/farmwire#Repin`
- `plan:internal/lymdirs#FarmRepinMarkName`

**After:**
- `1-release-wire-names`

**Intent:**
The listener stops sending its own `lym` to a farm of another build (the root cause's first path, D5).
Instead it tells a releases-aware farm the release its machine holds, pushes a verified newer one, and otherwise names why the farm is down for the hub.

`heldRelease` returns the release the machine holds: the signed manifest `lymrelease.ReadRelease` reads in its release directory, verified with `lymrelease.Verify` against `lymrelease.Trusted`'s key and this platform, and held per `lymrelease.Holds`.
It reports false for an unlinked machine, a missing or unverifiable release and one whose installed `lym` or plugin no longer matches.

`hub.update` stays the one decision point `hub.provision` runs after the Hello, and keeps its contract: true means no Provision is sent.
`own` is the SHA-256 of `Options.FarmBinary`, as today.
An empty `Options.FarmBinary` returns false before any report, as today.
A nil `Options.Release` reads as an unlinked machine holding no release:
`report` sends a `ReleaseHeld` with no key and serial 0 and pushes nothing, and the old-farm path sends nothing.
When the Hello's build id differs from `own`, `BuildDown` names that this machine holds no verified release.
- A Hello with `Releases` set goes to `hub.report`.
- A Hello without it is a farm of a build before this change (D5's migration).
  When its build id differs from `own`, the listener sends the old update frames through `sendBinary` only when `heldRelease` holds a release whose `LymSHA256` differs from the Hello's build id, and sends `Options.Release.Lym`, the release's `lym`.
  With no such release it sends nothing and sets the farm's new `BuildDown` to `buildCause`, naming both builds and that this machine holds no verified release.

`hub.report` runs for a releases-aware farm.
It returns true when it pushes or when the Hello's build id differs from `own`, and false otherwise.
1. When the hub's repin mark (`Paths.Repin`) exists and the machine is linked, it sends a `Repin` naming the machine and its trusted key.
   A Hello whose `ReleasePin` already equals that key removes the mark, so a lost frame is sent again at the next connection.
2. It sends one `ReleaseHeld`: the machine's name, its trusted key (empty when not linked) and `heldRelease`'s serial, 0 for none.
3. It pushes the held release only when every check passes: the lym is production-stamped (`Options.Release.Production`, D5);
   its serial is above the Hello's `ReleaseRunning` and `ReleasePending`, and not among its `ReleaseRefused`;
   and the Hello's `ReleasePin` is empty or equal to the machine's trusted key.
   A machine that signs releases and a machine that received one push alike, so a receiver carries a release on to a farm that lost it (D4).
   The push is `sendRelease`: a `ReleasePush`, then the release directory's plugin tar in `FrameReleasePushChunk` frames, then `lym` through the existing `UpdateChunk` writer.
   When the release's `LymSHA256` is the Hello's build id (D5's migration: the farm already runs that `lym`), `sendRelease` sends no `lym` chunks.
   Before it sends, `hub.markDown` names the farm as taking this machine's release of that serial once its active runs end, and `report` returns true.
   A push that fails to send closes the connection, as `update` does today, so the next connection pushes again.
4. A held serial the Hello names as refused pushes nothing.
   `hub.setReleaseDown` then names the refusal through `farmRefusedCause`: the farm's machine refused release `<serial>` with the cause from the Hello's `ReleaseRefusals`,
   and the way forward is a newer signed deploy whose `lym` passes the farm's probe, until which the hub's gate runs stay on this machine (D4).
   `refusedReleaseCause`, which names this machine's own refusal, stays for that case.
5. On a linked machine, a Hello pin that differs from the machine's trusted key pushes nothing either, and `ReleaseDown` names both keys, the farm's pin machine and the way forward:
   `lym gate farm start --repin` from a machine whose key the farm is to pin, or a trust of the farm's key on this machine with `lym machine release trust`.
6. When the Hello's build id differs from `own` and nothing was pushed, `BuildDown` comes from `buildCause` naming both builds and the side lacking a verified release:
   this machine holds none, or the farm runs none (`ReleaseRunning` 0), or this machine's release is not newer than the farm's,
   or this lym is a dev build (`lymrelease.DevBuildCause`), the last also on a machine that signs releases.
   Its way forward says the hub's gate runs stay on this machine until the farm offers a release it installs or a newer signed deploy reaches it, and that the farm's offer installs its release here when this machine may take it.
   An install of the offer replaces this machine's `lym`, which drains the listener, and the next listener's connection reports afresh.

`Farm.BuildDown` (`json:"build_down,omitempty"`) is apart from `Down`, which a provision state rewrites, as `ReleaseDown` is.
`State.DownReason` names it right after `ReleaseDown`.
`hub.newRelay` refuses a lease with the `BuildDown` cause while the held farm's `BuildDown` is set,
after the `ReleaseDown` check and ahead of the `Down` check, in `DownReason`'s order.
A farm that got no Provision would otherwise hold the lease unanswered, and the gate call would not run here (D5).
`Paths` gains `Repin`, which `NewPaths` puts in the farm directory under `lymdirs.FarmRepinMarkName`.
`internal/farmlisten/doc.go`'s `# Update` and `# Release` sections say the above, replacing the sentences on sending this hub's `lym` to any farm of another build.
The doc comments that say a farm of another build is sent this hub's binary change with it:
`hub.provision`'s, `update.go`'s file comment, `Options.FarmBinary`'s (now: the hub's own `lym`, whose build the listener compares with the farm's and sends only to a farm before this change as a held release's `lym`),
and the warning in `runFarmListen` that the farm is not brought up to this build when `selfexec.LymBinary` fails.

`internal/testkit/releasekit` (untagged support, with its `doc.go`) makes releases for the tests of this and later cards.
- `Signer` returns the ed25519 key of a fixed seed.
- `Machine` returns a production `lymrelease.Machine` whose state, credential and home directories are fresh temporary directories, with `lym` as its installed binary and a probe through `lymrelease.RunProbe`.
- `OwnKey` writes the signer's seed as the machine's release key, as `lymrelease.EnsureKey` stores one; `Pin` writes a pin through `lymrelease.WritePin`.
- `Plugin` returns the plugin ref the installed-plugins recording names
  and the tar of one file holding `content`, through `lymrelease.WritePluginTar`.
- `Release` signs a manifest of this platform naming `lym`'s SHA-256, the commit, the serial and the plugin's tree hash.
- `Hold` writes a signed release and its tar into the machine's release directory through `lymrelease.WriteRelease`.
- `RecordPlugin` copies the recording `installed_plugins.json`, which the kit embeds, to `lymrelease.InstalledPluginsPath` under `home`.
  It writes no content of its own.
  The recording is cut from a real Claude Code record: the record's `version` and its user-scope `ly@loomyard` entry,
  less the entry's path fields, so no personal path is kept.
  The kit's `doc.go` names its source: the record it was cut from, the date and the Claude Code version.
- `ProbedCommit` returns the commit `lym quarry probe` names for a built `lym`, so a manifest matches what an install's probe answers.

Tests:
- `TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne` (tier0) replaces `TestAFarmIsSentThisHubsLymWhenItsBuildDiffers`, which this card deletes.
  It drives an in-process listener from fake farm ends through `greetAs`, `receiveBinary` for the old frames, and the new reader `receivePush`.
  `receivePush` reads the frames after the candidates: a `ReleaseHeld`, then, when a push follows, the `ReleasePush`, the plugin chunks and the `lym` chunks, and returns the report with the plugin and `lym` bytes (none for a frame sequence that ends at the report).
  The deleted test's rows go here:
  its farm of another build becomes the old-farm rows below, its same-build farm the provision row, and its unreadable binary row stays as a row.
  Rows:
  - A Hello without `Releases`, another build, and a held release: the release's `lym` arrives in update chunks.
  - The same with no release: nothing arrives, and `BuildDown` names both builds and that this machine holds no verified release.
  - A Hello with `Releases` and a lower running serial, to a receiver machine holding a pin and a release: a `ReleaseHeld` naming the serial and key arrives, then a push whose plugin and `lym` bytes equal the release's.
  - A Hello with `Releases` whose build id is the held release's `lym`, running 0: the `ReleasePush` and the plugin chunks arrive, and no `lym` chunk.
  - The held serial named refused: only the `ReleaseHeld` arrives, and `ReleaseDown` names the farm's refusal with the Hello's cause.
  - Another pin: no push arrives, and `ReleaseDown` names both keys.
  - A repin mark: a `Repin` naming the machine's key arrives ahead of the `ReleaseHeld`; a second Hello naming that key as the pin removes the mark.
  - A dev-stamped machine with a held release: nothing is pushed, and `BuildDown` names the dev build.
  - A same-build farm with no release: the Provision follows.
  - An unreadable `FarmBinary`: the farm is down with the cause.
  - `RecordPlugin` on a fresh home: `lymrelease.PluginInstalled` reads there the ref `Plugin` returns.
  It adds about 2 seconds to one tier0 run.
- `TestTheInstalledPluginsRecordingMatchesClaudeCode` (tier3, in `internal/lymrelease`, through `llmkit.Claude`) is the recording's contract test.
  Under a temporary home, with `CLAUDE_CONFIG_DIR` set to its `.claude`,
  it has Claude Code add a marketplace `loomyard` that the test writes in a temporary directory, and install `ly` from it.
  `PluginInstalled` must then read the ref of that install, as it reads the recording's ref from a `RecordPlugin` home.
  No gate runs it, and it sends no model request.
  Unverified: that `claude plugin` installs in a fresh config directory with no login.
- `TestDownReason` (tier0) gains a row: a farm whose `BuildDown` is set and whose `Down` is set too names `BuildDown`'s cause, and a set `ReleaseDown` still comes first.
  It adds under 0.1 seconds to one tier0 run.
- `TestUpdate` (tier1) and its helpers `startUpdatingFarm` and `joinHub` give each listener a `releasekit` machine holding a release of its caller binary, signed by one shared signer as the machine's own key.
  `joinHub` takes the joined hub's name and its listener's release machine as arguments, since a pairing of a hub the server already serves replaces that hub's.
  `TestUpdate`'s callers pass the name it hardcodes today and such a machine.
  So the farm, which this card leaves without `Releases`, still takes each update through the old frames.
  The subtest `ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen` keeps its checks with release-holding listeners.
  A new subtest, `AListenerOfAnotherBuildWithNoReleaseLeavesTheFarmOnItsBuild`, starts the farm on the built `lym` (build A).
  Its listener, started through `farmkit.StartOnFreePort` and `serveUpdatingFarm` rather than `startUpdatingFarm`, has `FarmBinary` set to `buildOf`'s other build (build B) and no `Release`.
  The installed server stays build A, the server process runs on, and the listener's `DownReason(true)` names both short builds and that this machine holds no verified release.
  It then asks for a lease with `gateslot.RequestFarmLease` under a context deadline,
  and checks that the refusal names both short builds.
  On the merge base the listener sends build B and the farm swaps to it, so this subtest fails there and passes after this card (acceptance criterion 1).

**ImpactSummary:** the listener's connection path in `internal/farmlisten` changes behind the existing `hub.update` seam; `Farm`, `Paths` and `DownReason` gain one field or case each, and a lease to a farm with `BuildDown` set is refused; three doc comments follow; the farmserve update tests move to release-holding listeners; no production caller outside `farmlisten` changes.

**Commit:** 2: Push only a verified newer release, and name both builds when none moves

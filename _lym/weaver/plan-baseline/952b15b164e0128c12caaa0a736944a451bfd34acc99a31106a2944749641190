# Card 9 — link-channels

**Create:**
- `internal/farmlisten/channel.go`
- `plan:internal/farmlisten#Channel` -> `type Channel struct`
- `plan:internal/farmlisten#HeldLink` -> `type HeldLink struct`
- `plan:internal/farmlisten#NewHeldLink` -> `func NewHeldLink(machine string, conn *farmwire.Conn, report func(ready bool, down string)) *HeldLink`
- `plan:internal/farmlisten#hub.openChannels` -> `func (h *hub) openChannels(held *heldFarm, hello farmwire.Hello)`
- `plan:internal/farmlisten#HeldLink.Machine` -> `func (l *HeldLink) Machine() string`
- `plan:internal/farmlisten#HeldLink.Conn` -> `func (l *HeldLink) Conn() *farmwire.Conn`
- `plan:internal/farmlisten#HeldLink.Report` -> `func (l *HeldLink) Report(ready bool, down string)`
- `plan:internal/farmlisten#ProvisionChannel` -> `func ProvisionChannel(provision Provision, languages farmlang.Table) Channel`
- `plan:internal/farmlisten#Provision.ExtraToolchains` -> `func (p Provision) ExtraToolchains() []farmwire.Toolchain`
- `plan:internal/farmlisten#ToolchainCause` -> `func ToolchainCause(record State, languages farmlang.Table, worktree farmwire.Toolchain, build string) string`
- `internal/farmlisten/toolchaincause_test.go`
- `internal/testkit/farmkit/farmend.go`
- `plan:internal/testkit/farmkit#GreetAs` -> `func GreetAs(t testing.TB, address string, hello farmwire.Hello) *farmwire.Conn`
- `plan:internal/testkit/farmkit#FrameOf` -> `func FrameOf(frameType farmwire.FrameType, runID uint32, value any) farmwire.Frame`

**Delete:**
- `internal/farmlisten#hub.provision`
- `internal/farmlisten#Provision.extraToolchains`
- `internal/farmlisten#State.ToolchainCause`
- `internal/farmlisten_test#TestToolchainCause`
- `internal/farmlisten_test#TestUnreadToolchainCause`
- `internal/farmlisten_test#nodeTable`

**Edit:**
- `internal/farmlisten#Options`
- `internal/farmlisten#Run`
- `internal/farmlisten#hub.serve`
- `internal/farmlisten#hub.control`
- `internal/farmlisten#hub.serveClient`
- `internal/farmlisten#hub.report`
- `internal/farmlisten#hub.repinHeld`
- `internal/farmlisten#newReleaseFetch` -> `func newReleaseFetch(held *heldFarm, tempDir func() (string, error)) (*releaseFetch, error)`
- `internal/farmlisten#hub.takeOffer`
- `internal/farmlisten#hubToolchains`
- `internal/farmlisten#hubDependencyKinds`
- `internal/farmlisten#hubLanguage`
- `internal/farmlisten#hubLanguageOf` -> `func hubLanguageOf(languages farmlang.Table, name farmwire.Language) (hubLanguage, error)`
- `internal/farmlisten#UnreadToolchainCause` -> `func UnreadToolchainCause(languages farmlang.Table, language farmwire.Language, worktree, build string, err error) string`
- `internal/farmlisten#toolchainWayForward` -> `func toolchainWayForward(languages farmlang.Table, language farmwire.Language, worktree, build string) string`
- `internal/farmlisten#DependencyProgram` -> `func DependencyProgram(languages farmlang.Table, language farmwire.Language, goBinary string) string`
- `internal/farmlisten#CallerToolchain` -> `func CallerToolchain(ctx context.Context, languages farmlang.Table, language farmwire.Language, dir string) (farmwire.Toolchain, string, error)`
- `internal/farmlisten#writeToolchainRoot` -> `func writeToolchainRoot(w io.Writer, languages farmlang.Table, toolchain farmwire.Toolchain, root string) error`
- `internal/farmlisten#WorktreeDependencies` -> `func WorktreeDependencies(languages farmlang.Table, language farmwire.Language, root string, toolchain ToolchainReader) ([]farmwire.Dependency, error)`
- `internal/farmlisten#LocalCause` -> `func LocalCause(languages farmlang.Table, language farmwire.Language, root string, toolchain ToolchainReader) string`
- `internal/farmlisten#DependencySource`
- `internal/farmlisten#DependencySource.Archive`
- `internal/farmlisten#DependencySource.moduleArchive`
- `internal/farmlisten#DependencySource.packageArchive`
- `internal/farmlisten#cargoLockDependencies.archive`
- `internal/farmlisten#npmLockDependencies.archive`
- `internal/farmlisten#uvLockDependencies.archive`
- `internal/farmlisten#State`
- `internal/farmlisten/doc.go`
- `internal/farmlisten#WriteToolchainRoot`
- `internal/farmlisten#TestKindRegistries_CoverEveryDeclaredKind`
- `internal/farmlisten#TestProvisionIsSentOnlyToAFarmOfThisProtocol`
- `internal/farmlisten#TestProvisionSendsEachToolchainDistributionTheFarmLacks`
- `internal/farmlisten_test#TestRunToolchainAdmission`
- `internal/farmlisten_test#TestAFailedToolchainSendClosesTheConnectionWithNoEndFrame`
- `internal/farmlisten_test#TestWriteToolchainRoot`
- `internal/farmlisten_test#TestWriteToolchainRoot_APythonInstallCarriesTheUVOnPath`
- `internal/farmlisten_test#TestWorktreeDependencies`
- `internal/farmlisten_test#TestCargoLockDependencies`
- `internal/farmlisten_test#TestCargoLockLocalCause`
- `internal/farmlisten_test#TestNPMLockArchive`
- `internal/farmlisten_test#TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks`
- `internal/farmlisten_test#TestCallerToolchain`
- `internal/farmlisten_test#TestNodeDistNpmProgramsRunNpmsFilesWithTheNodeBesideThem`
- `internal/farmlisten_test#TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne`
- `internal/farmlisten_test#greetAs`
- `internal/farmlisten_test#frameOf`
- `internal/testkit/farmkit#ListenerOptions`
- `internal/gatecli#runFarmListen`
- `internal/gatecli#farmExtraToolchains` -> `func farmExtraToolchains(ctx context.Context, languages farmlang.Table, names []string, own farmwire.Language, dir string) []farmlisten.ExtraToolchain`
- `internal/gatecli#worktreeTree.Dependencies`
- `internal/gatecli#worktreeTree.Toolchain`
- `internal/gatecli#execution.farmDependencies`
- `internal/gatecli#execution.worktreeToolchain`
- `internal/gatecli#execution.dependencyCause`
- `internal/gatecli#farmBar`
- `internal/gatecli#anchorToolchainLine`
- `internal/gatecli#TestRunFarmAttemptJudgesOnTheCallersSide`
- `internal/gatecli#TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree`
- `internal/farmserve#TestProvisionSendsTheCallersGoAndTheNextRunUsesIt`

**Uses:**
- `internal/gatecli/doc.go`
- `plan:internal/gateslot#FarmFacts`
- `plan:lymnet/testkit/netkit#ShippedFarmLanguages`
- `plan:lymnet/testkit/netkit#NodeFarmLanguage`

**After:**
- `7-farm-language-facts`
- `8-farmwire-move`

**Intent:** Cut the listener, in place, along the line it is split at later: the link half knows no toolchain distribution, no dependency and no language,
and the farm's provisioning is the first consumer channel of a link.

The seam is `Channel`:

- `Name` names the consumer, such as `farm-provision`; the listener logs it.
- `Frames` are the frame types the channel takes from a link's peer.
- `Open` is called with the `HeldLink` and the farm's Hello once a farm of this protocol version is held and is sent no update.
  It runs aside from the connection's reader, each channel's in a goroutine of its own.
- `Receive` is called with the `HeldLink` and each frame of those types, from the connection's reader, so it must not block.
  It may come before `Open`, or on a link `Open` is never called for,
  so a channel takes the link from the call and never from an earlier `Open`.

`Options.Channels` carries them.
`hub.control` hands a frame it does not read itself to the channel that claims its type, and drops a frame none claims.
A later consumer therefore adds a channel with a name and frame types of its own, from 64 up, and the listener's code stays as it is.
`Run` returns an error for two channels of one name, and for a type claimed twice or read by the listener itself: a fail-loud wiring guard, which no input of a user reaches.
`FrameProvisionState` is one of the listener's own, so no channel may claim it:
a farm that is pushed a release answers with it to name why it is down, and a listener with no channel records that too.

`HeldLink` is what a channel may do with a link: name its machine, send over its connection, close it, and `Report` whether the peer's farm is ready, or why it is down.
`Report` writes the record as `hub.control`'s `FrameProvisionState` case does today, and that case stays and writes through the link's report function.
`hub.serve` makes one per held farm through `NewHeldLink`, whose report function is that write.
It is exported, since a channel lies outside the link half's package and its tests hand it a link over a connection of their own.

`Options.Channels`' frame types from 64 up are claimed per consumer; two that claim one type are found by `Run`'s check at the first start.

`channel.go` holds `Channel` and `HeldLink`, which are the link half's.
`ProvisionChannel` lies in `provision.go` and `ToolchainCause` in `language.go`, so each file is whole on one side of the line.

What moves behind the channel:

- `hub.provision` splits.
  `hub.openChannels` keeps its first half: the update or release push, the refusal of the leases that wait on it, and the protocol version check.
  It then opens every channel and returns once each `Open` has, and `hub.serve` runs it aside as it ran `hub.provision`.
  `ProvisionChannel` takes the second: the Provision, each distribution the Hello lacks with its end frame, and the closed connection when one is cut short.
  It claims no frame type, so its `Frames` is empty and it has no `Receive`.
- `Options.Provision` and `Options.Languages` go.
  `Options.Toolchain` and `Options.ExtraToolchains` hold the toolchains as plain values, which the record and the run admission of `hub.serveClient` read.
- `State.ToolchainCause` becomes the function `ToolchainCause`, since its way forward turns on a toolchain kind.

What arrives as plain data or through an owner of the caller's:

- `Options.Machine` replaces both `machinename.Name` calls.
  `runFarmListen` fills it and logs a name it cannot read, as `hub.report` did; a listener with no name still reports its release.
- `newReleaseFetch` makes its spool under the directory `Options.Release.TempDir` names; a listener fetches only with `Options.Release` set, and `farmReleaseMachine` sets `TempDir` already.
- The bind refusal of `Run` names the key through `Options.AddrKey`, which `runFarmListen` fills with `configengine.KeyName(gaterun.ConfigModule, gateslot.FarmListenKey)`.
  `run.go` so drops its imports of `configengine`, `gaterun` and `gateslot`.
- Every language parameter is a `farmlang.Table`, and both registries are keyed by `farmlang`'s kinds.
  `internal/gatecli` passes `gateslot.FarmFacts` of the config's table at each call above.

`TestKindRegistries_CoverEveryDeclaredKind` ranges `farmlang.ToolchainKinds()` and `farmlang.DependencyKinds()`.

Tests, all in the tiers they have:

- `TestProvisionSendsEachToolchainDistributionTheFarmLacks` calls the `Open` of a `ProvisionChannel` over `NewHeldLink` and its piped connection, and closes the connection once `Open` returned.
  So a row that wants no end frame still proves that none was sent.
- `TestProvisionIsSentOnlyToAFarmOfThisProtocol` holds the listener's own check, so it moves to `relay_test.go`, the in-package tier0 tests of the link half.
  It calls `hub.openChannels` over a channel that counts its `Open` calls, and wants one for this protocol and none for an earlier one.
  That channel also claims frame type 64, and the test hands `hub.control` a frame of that type and wants it at the channel's `Receive`.
- The table tests `TestToolchainCause` and `TestUnreadToolchainCause` move from `state_test.go` to `toolchaincause_test.go`, a tier0 file, over `netkit`'s fact sets.
- Every `langtable.Shipped()` of the package's tests becomes `netkit.ShippedFarmLanguages()`, and `nodeTable`'s users take `netkit.NodeFarmLanguage()`, whose row is named `typescript`.
- `greetAs` and `frameOf` become aliases of the two kit functions, as the file `support_test.go` aliases others.
- `TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne` sets `Options.Machine` to a fixed name and asserts that name, in place of `machinename.Name`.
- `farmkit.ListenerOptions` sets `Toolchain` and one `ProvisionChannel` for the Go on the server's PATH, over `netkit.ShippedFarmLanguages()`, so every farm of a kit listener is provisioned as before.
  It sets `AddrKey` to `gate.farm.listen`, so the bind refusal `TestRun` reads names the key as it does in production.
- The two `gatecli` tests above that build a `DependencySource` by hand pass `gateslot.FarmFacts(langtable.Shipped())`.

The moved tests replace themselves, so a tier0 run grows by nothing measurable.

**ImpactSummary:** `gatecli`'s eight call sites, its two tests that build a dependency source and the kit's one options builder change; what travels on the wire and what the record holds stay the same.

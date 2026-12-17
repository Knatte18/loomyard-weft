## Batch 01-ssh-destination, attempt 1

The SSH destination parser is `sshdest.Parse` / `sshdest.Endpoint` in `lymnet/sshdest`; `lymnet/peerengine` no longer imports `lymnet/farmcore`.
`farmcore` imports the standard library and `lymnet/sshdest` only.

Reads:
- `lymnet/sshdest/sshdest.go`: Endpoint and Parse, the SSH destination parser
- `lymnet/farmcore/peers.go`: peer choice (ChoosePeer) and admission (Admit)
- `pattern/PATTERN-leaf-packages.md` lines 189-205: leaf entries for loomcore, sshdest, farmcore and gatecore
- `docs/overview.md` lines 303-309: the tree of the lymnet module's packages

## Batch 02-spawn-lifecycle, attempt 1

`lymnet/spawn` now has Start, Wait, Output, Reap, Detach, StartTime and AdoptChildren beside Run; start a process only through these.
`lymnet/internal/gitstore` has InitEmpty, TakePack, CheckOutTree and VersionLine; CheckOutTree takes absolute `dir` and `indexFile`.
A card gate does not run `TestTierPurity_UntaggedTestsSpawnNothing` after an edit of `bannedTokens`; run it by name with `--tier 0 ./cmd/lym`.

Reads:
- `lymnet/spawn/spawn.go`: Command, Run, Output, Start, Wait, Reap, IsBusy and SetLog
- `lymnet/spawn/children_linux.go`: Detach, StartTime and AdoptChildren
- `lymnet/internal/gitstore/gitstore.go`: Run, the unexported run with extra environment entries, and environ
- `lymnet/internal/gitstore/store.go`: InitEmpty, TakePack, CheckOutTree and VersionLine
- `cmd/lym/tierpurity_test.go` lines 85-110: bannedTokens, the names a tier0 test file may not contain
- `cmd/lym/networkowner_test.go` lines 24-65: the owner directory of each concern of the network module and the calls only it may make

## Batch 03-shared-file-locks, attempt 1

`lymnet/internal/filelock` now has TryAcquireShared, AcquireWithin and ProbeGrace beside Acquire, TryAcquire and AcquireShared.
The module logs only through `lymnet/netlog` (Debug, Info, Warn, SetOutput); `cmd/lym`'s main hands lym's logger in with netlog.Set. Process start and end lines still go through spawn.SetLog.

Reads:
- `lymnet/internal/filelock/filelock.go`: the module's file locks: blocking, non-blocking and bounded acquires, ProbeGrace and Release
- `lymnet/netlog/netlog.go`: Sink, Set and the module's Debug, Info, Warn and SetOutput
- `cmd/lym/main.go` lines 85-107: main, where spawn.SetLog and netlog.Set run ahead of the farm modes

## Batch 06-farm-names, attempt 1

The farm's file, directory, lock and mount names are now declared in `lymnet/netdirs/farmnames.go`, `FarmToolchainDirName` included; `internal/lymdirs` aliases them. Module packages take these names from `netdirs`. Hub-only names such as FarmTokenFileName stay in `lymdirs`.
The card gate's comment lint runs a cold fixer that rewords comments in the working tree without committing; run `git status` and re-read a changed file before committing.

Reads:
- `lymnet/netdirs/farmnames.go`: The farm's names as netdirs declares them
- `lymnet/netdirs/netdirs.go`: Release, peer and already-shared farm names such as FarmInstallDir, FarmStatusDir and FarmServerName
- `internal/lymdirs/dirs.go` lines 401-714: Farm aliases of netdirs names and the hub-only farm names

## Batch 07-farm-language-facts, attempt 1

`gateslot.FarmFacts(langtable.Shipped())` is the farm's facts; module tests take `netkit.ShippedFarmLanguages` or `netkit.NodeFarmLanguage`.
The tier1 guard `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (not part of the card gate) FAILS at this head.
From this card: `farmlang.Facts.Settings`, `farmlang.Table.Of` and `gateslot.FarmFacts`, which have no production caller until a later card adds one.
From earlier batches: functions of lymnet/spawn, lymnet/netlog, lymnet/internal/filelock and lymnet/internal/gitstore.
No allowlist entry was added for any of these; the guard must be green once the callers land, so check it then.

Reads:
- `internal/gateslot/farmfacts.go`: FarmFacts, the one builder of farmlang.Table from the language table
- `lymnet/farmlang/farmlang.go`: the kind names, Facts, Facts.Settings, Table and Table.Of
- `lymnet/testkit/netkit/languages.go`: FarmLanguageSets, ShippedFarmLanguages and NodeFarmLanguage
- `internal/langtable/langtable.go` lines 326-372: the Farm block and Farm.Settings
- `cmd/lym/testonlycode_linux_test.go` lines 62-95: testOnlyCodeAllowed and the rules for an entry

## Batch 08-farmwire-move, attempt 1

The protocol is `lymnet/farmwire`; the dependency layouts (`LayoutOf`, `DependencyLayout`, the file-name functions) are `lymnet/farmlang`.
Until card 12, `farmserve` and `farmlisten` call `farmlang.LayoutOf(farmlang.DependencyKind(kind.String()))`.
`farmwire` now declares `ResultsJUnit`, `GateSlotEnv` and `GateProcessEnv`; `TestFarmRunRoute` lives in `cmd/lym` and its allowlist is keyed by directory, so a new importer of `farmwire` needs an entry there.
No rename tool moves a package across modules: each importer's import line was read and edited, then `gofmt -w` reordered the blocks.
Not run by the card gate and not run here: the tier1 farm flow tests in `internal/gatecli` and `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`.
`internal/peercli/verbs.go` is not gofmt-clean at this head and no card 8 change touches it.

Reads:
- `lymnet/farmlang/layout.go`: DependencyLayout, its registry keyed by farmlang.DependencyKind, LayoutOf and the file-name functions of every dependency root
- `lymnet/farmwire/dependency.go`: Language, LanguageGo, Toolchain, Dependency and Dependency.LanguageIn
- `lymnet/farmwire/runmessages.go` lines 1-35: ResultsJUnit, the gate variables of a run and the run environment names
- `cmd/lym/farmroute_enforcement_test.go`: TestFarmRunRoute and the directory allowlist of farmwire importers
- `internal/farmserve/language.go` lines 60-95: serverDependencyKinds, still keyed by langtable kinds, and farmLanguages building each language's layout

## Batch 09-link-channels, attempt 1

The listener now takes consumers through `Options.Channels` (`farmlisten.Channel`, `HeldLink`, in `channel.go`); `ProvisionChannel` is the only one.
Listener language parameters are `farmlang.Table`; `internal/gatecli` passes `gateslot.FarmFacts(...)`. `State.ToolchainCause` is now the function `ToolchainCause`.
`runFarmListen` fills `Options.AddrKey` with `keyName(gateslot.FarmListenKey)`, which renders the same name as the `configengine.KeyName` call the card spelled.
The card 9 commit also holds the gate fixer's race fix in `internal/gatecli/farmchoice_test.go` (`TestPlaceTier_FarmRequestLostWithTheFarm` hung tier1 for 20 minutes once).
Not run by the card gate and not run here: the tier1 farm flow tests in `internal/gatecli`, the tier2 test in `internal/farmserve` the gate names,
and `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`.

Reads:
- `internal/farmlisten/channel.go`: Channel, HeldLink, NewHeldLink, the listener's own frame types, checkChannels and hub.openChannels
- `internal/farmlisten/accept.go`: hub, heldFarm with its handle, serve, control's routing to channels and recordProvision
- `internal/farmlisten/provision.go` lines 25-200: Provision, ExtraToolchains, CallerToolchain, ProvisionChannel and sendProvision
- `internal/farmlisten/language.go` lines 20-140: the kind interfaces and registries keyed by farmlang kinds, hubLanguageOf, ToolchainCause and UnreadToolchainCause
- `internal/farmlisten/run.go` lines 30-110: Options, with Toolchain, ExtraToolchains, Channels, Machine and AddrKey
- `internal/testkit/farmkit/farmkit.go` lines 73-90: ListenerOptions and its one ProvisionChannel
- `internal/testkit/farmkit/farmend.go`: GreetAs and FrameOf, the farm's end of a connection in tests
- `internal/gatecli/farm.go` lines 375-495: runFarmListen's toolchain reads and Options, and farmExtraToolchains

## Batch 09-link-channels, attempt 2

Attempt 2 kept attempt 1's card 9 commit and renamed the two moved toolchain cause tests, since a Delete target whose test moves under the same name fails the done-check.
A card that deletes a test glyph and moves its table elsewhere needs a new test name.
Not run by the card gate and not run here: the tier1 farm flow tests in internal/gatecli, the tier2 test in internal/farmserve,
and TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain.

Reads:
- `internal/farmlisten/toolchaincause_test.go`: the table tests of ToolchainCause and UnreadToolchainCause over netkit's fact sets

## Batch 10-job-interface, attempt 1

`lymnet/farmjob` declares Jobs, Job, Overrides, Guards and Prebuild; it has no tests, so the implementing card carries the contract test.
`pattern/PATTERN-gate-farm.md`, in its list of the packages `TestFarmRunRoute` admits, does not yet name `lymnet/farmjob`; card 10 did not target that file.
The card gate's comment lint again had a cold fixer reword doc comments in the working tree; re-read a changed file before committing.

Reads:
- `lymnet/farmjob/farmjob.go`: the Jobs interface and the Job, Overrides, Guards and Prebuild types
- `internal/farmserve/runner.go` lines 104-259: runRequest, which builds the environment, final overrides, guards, prebuild and first-pass hook of a farm run today
- `lymnet/farmwire/runmessages.go` lines 90-234: TierCommand, RunRequest and RunResult
- `cmd/lym/farmroute_enforcement_test.go`: TestFarmRunRoute and the directory allowlist of farmwire importers

## Batch 11-farm-starter, attempt 1

`lymnet/testkit/farmstart` holds Install, CopyExecutable, Run, StartFarm, StartUnprivilegedFarm, RoleEnv, ServeRole and Jobs.
A TestMain calls `farmstart.ServeRole(farm)` ahead of `testmain.Main`; farm receives os.Args[1:] whole, the leading `farm` word included.
`install.go` and `jobs.go` build on unix only, `start_linux.go` on linux only. `golang.org/x/sys` is now a direct requirement of `lymnet/go.mod`.
Nothing has run farmstart yet: the package has no test, so the job contract test and the first farm tests are its first run.
The tier1 guard `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` still FAILS at this head,
on `farmlang.Facts.Settings` and on functions of lymnet/spawn, netlog, internal/filelock and internal/gitstore from earlier batches; none is from card 11.

Reads:
- `lymnet/testkit/farmstart/role.go`: RoleEnv, ServeRole and the log handover of a helper role
- `lymnet/testkit/farmstart/jobs.go`: Jobs, the job interface's stand-in, with its refusal, overrides, exit codes and prebuilt hold
- `lymnet/testkit/farmstart/install.go`: Install, CopyExecutable and Run
- `lymnet/testkit/farmstart/start_linux.go`: StartFarm and StartUnprivilegedFarm
- `internal/testkit/enforcement_test.go` lines 13-125: the testkit import rules, the starter's exemption and testkitFindings

## Batch 12-farm-server-seams, attempt 1

The farm server's production files no longer import gaterun, gateslot, langtable, buildvcs, toolfloor, durfmt or lymtemp.
They still import lymdirs, lock, logger, proc, fsx, gitexec and fslink from lym; integration test files still use gateslot and langtable.
An in-process farmserve user must call farmserve.UseLanguages first. A test server that takes a release push needs Options.TempDir.
The run's slot lock name is farmserve's own constant runSlotName in runslot.go.
TestTrimRemovesEveryKindOfItem moved to trim_unix_test.go, since farmstart.Jobs builds on unix only and broke the Windows test build.
The tier1 guard TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain (not part of the card gate) still FAILS at this head,
only on functions of lymnet/spawn, netlog, internal/filelock and internal/gitstore from earlier batches.

Reads:
- `internal/farmserve/runner.go`: RunnerOptions (Jobs, TempDir), processTempDir and runRequest, which builds one farmjob.Job
- `internal/farmserve/language.go`: the kind registries keyed by farmlang kinds, UseLanguages and servedLanguages
- `internal/farmserve/serve.go` lines 38-145: Options, with Floors, Jobs and TempDir
- `cmd/lym/farmjob.go`: gateJobs, lym's implementation of farmjob.Jobs over gaterun
- `cmd/lym/farm.go` lines 186-215: runFarm, which hands the farm its language facts; farmServeOptions and farmRunAttempt below fill the seams

## Batch 13-farm-modes, attempt 1

The farm modes are `farmserve.RunMode(host, args)` behind `farmserve.ModeArgs`; `cmd/lym/farm.go` builds the `farmserve.Host` in `farmHost` and serves `watch` itself.
A test binary serves the modes by building its own Host; RunMode calls UseLanguages itself.
The tier1 guard `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (not part of the card gate) still FAILS at this head,
only on functions of lymnet/spawn, netlog, internal/filelock and internal/gitstore from earlier batches.
Not run by the card gate and not run here: the tier1 farm flow tests in internal/gatecli and the tier2 test in internal/farmserve.

Reads:
- `internal/farmserve/modes.go`: Host, ModeArgs, RunMode with the command line comment, the flag parsing and the serve, probe, run, commands, refuse and entry modes
- `internal/farmserve/modesownuser.go`: the own-user serve and probe modes
- `cmd/lym/farm.go`: runFarm and farmHost, what lym hands the modes

## Batch 14-live-farm-tests, attempt 2

`internal/farmlive` holds the farm tests that need a built lym; `internal/farmkit/releases.go` holds the release builders, the release listener, the lease ask and RefusalReason.
`farmkit` and `farmlive` call `gateslot.RequestFarmLease` and use `*gateslot.FarmLease` and `*gateslot.FarmRefusal`, so moving the lease client must update them.
`TestFarmRunRoute` scans production files only, so the test-only `farmlive` needs no allowlist entry.
The card gate does not run the tier2 crash report test of `farmlive`; it passed when run by `--tier 2`.
`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` was not run here; earlier batches recorded it as failing.

Reads:
- `internal/testkit/farmkit/releases.go`: ReleaseOf, OfferOf, ReleaseListener, AskLease, AskedLease, OutcomeOf and RefusalReason
- `internal/farmlive/support_test.go`: the helpers the farmlive tests share, checkRefused and addressBelowEphemeralPorts among them
- `internal/farmlisten/support_test.go`: the package's aliases of the farmkit helpers
- `pattern/PATTERN-lym-release.md` lines 6-27: which test holds each release clause, and in which package

## Batch 15-tests-onto-the-starter, attempt 1

The test host of internal/farmserve is starthost_test.go, tagged `unix` because farmstart.Jobs builds on unix alone;
starthost_other_test.go (not in the card) stubs serveFarmMode so the Windows test build still vets.
The role function also calls logger.SetOutput(os.Stderr), since lym's logger discards stderr in a test binary,
and gitexec.SkipFreeze(). The move to the module has to replace these two lym imports and the card 16 lease client.
The socket test's tar holds the one file the test made, `big` (the card's text says two files).
Farm tests now take farmstart.Install(t) per server; connectedServer no longer takes a binary.
The card gate ran farmserve's tier1 (375 passed, 0 skipped). Not run here:
TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain (recorded as failing by earlier batches), TestNetworkModule and tier2.

Reads:
- `internal/farmserve/starthost_test.go`: serveFarmMode, testHost and testMachine, the host a test binary copy serves the farm modes under
- `internal/farmserve/testmain_test.go`: TestMain, which calls farmstart.ServeRole ahead of the tests
- `internal/farmserve/listenersocket_integration_linux_test.go` lines 30-60: askLease, waitState, outcomeOf, requireRefusal and startFarm over farmkit and farmstart
- `internal/farmserve/runsession_integration_linux_test.go` lines 578-610: leaseOn, leaseThrough through gateslot's farm lease client, and connectedServer

## Batch 16-farm-packages-move, attempt 1

Card 16 is committed (9632fc40f). Its gate passes since orch dropped four extensionless data files from the card's Rename
list; that plan edit is uncommitted in the weft worktree and left to orch or lym. An extensionless file target is listed
as a Go package: the fix for it (2c34bc1ec) is reverted (9b5d950a1) and filed separately.
Passed: the card gate (tier0 and tier1, 0 failed); the gate's listed uncovered tier0 and tier1 tests
(TestTestOnlyCode is green now); tier1 of internal/farmlive; tier2 of internal/farmlive and lymnet/farmserve.
Differences from the card:
lymnet/go.mod also requires github.com/BurntSushi/toml, for the cargo and uv lock readers.
farmcaller.ProbeContext is deleted, since spawn has one log level, so the listener's toolchain polls log at Info;
the SSH forward's retry sessions no longer log at Debug either.
The farm server's git runs through gitstore, so it ignores global git config and lym's freeze, hooks and lock code.
lymdirs.FarmToolchainDirName is deleted, having no caller left.
Also moved, though not in the card's Rename list: farmkit/releases.go, farmserve's starthost_other_test.go and trim_unix_test.go.
farmserve/link.go still starts its ssh runs itself, with its own log lines.
Moved farmcaller files keep their "farmlisten:" error prefixes.
internal/peercli/verbs.go is still not gofmt-clean, as before this batch.

Reads:
- `lymnet/farmcaller/doc.go`: the calling machine's provisioning: toolchains, dependencies and lock files
- `lymnet/farmlisten/lease.go`: the lease client: RequestFarmLease, FarmLease, FarmRefusal, FarmResultsReceiver
- `lymnet/testkit/farmkit/farmkit.go`: ListenerOptions, ShortDir, ConnectFarm and the listener start helpers
- `lymnet/testkit/farmkit/probes.go`: the embedded probe recordings, Probes and ProbeFlags
- `internal/gateslot/farmfacts.go`: FarmRunEnvNames and FarmFacts
- `internal/planparser/targetdirs.go` lines 88-200: CardPackages, which turns a card's targets into the gate's go test packages

## Batch 16-farm-packages-move, attempt 2

Attempt 2 kept attempt 1's card 16 commit and restored `internal/lymdirs#FarmToolchainDirName`, which card 17 deletes.
It has no caller left, so `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (tier1, not part of the card gate)
FAILS at this head on that one function. No allowlist entry was added, since it would go stale when card 17 deletes the function.
Card 17's deletion must turn the guard green; run it by name then. An empty commit carries the Pattern-Departure trailer.
The card gate, which is also the batch gate, passed: tier0 and tier1, 0 failed. Only that guard was run beyond it in this attempt;
attempt 1 recorded passes of tier1 and tier2 of internal/farmlive and tier2 of lymnet/farmserve.
Differences from card 16, from attempt 1: lymnet/go.mod also requires github.com/BurntSushi/toml;
moved farmcaller files keep their "farmlisten:" error prefixes; lymnet/farmserve/link.go still starts its ssh runs itself.

Reads:
- `internal/lymdirs/dirs.go` lines 554-567: FarmUserName, FarmToolchainDirName (no caller left, for card 17 to delete) and FarmToolchainIncomingPattern
- `cmd/lym/testonlycode_linux_test.go` lines 54-84: testOnlyCodeAllowed and the rules for an entry; a stale entry fails the guard

## Batch 17-retire-root-copies, attempt 1

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` passes again at this head (run by name, tier1).
Card 17 also edited `cmd/lym/gitrepoboundary_test.go`, not among its targets: it pins the runner-calling methods of `gitrepo.Repo`, so the three deleted methods left that list.

Reads:
- `cmd/lym/gitrepoboundary_test.go` lines 22-160: gitrepoPinnedRunBoundMethods, the exact set of Repo methods that call a git runner
- `internal/gitrepo/treepack_integration_test.go` lines 22-45: checkOutInto and storePack, which act on a store through gitkit

## Batch 18-sshd-container, attempt 1

farmstart.StartSSHD runs the real sshd; helper roles past "farm" register in farmstart's helperRoles map from a linux file.
The sshd flow test is tier1 in lymnet/farmserve and ran (not skipped) on this host.
The card gate does not run TestNetworkModule_EachConcernHasItsOwner: JSON written by module code goes through lymnet/internal/records.
Its cold fixer also made the container's symlinks go through lymnet/internal/links (TestFslinkOnly_NoRawLinkCalls).
The container's shadow is written into its own /etc rather than bound in.
At this head the named tier0 guards of cmd/lym and TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain pass.

Reads:
- `lymnet/testkit/farmstart/sshd_linux.go`: SSHD, SSHServer, StartSSHD, id mapping and sshdLacks
- `lymnet/testkit/farmstart/sshdinit_linux.go`: the sshd-init and sshd-connect roles and the container's root
- `lymnet/farmserve/sshd_integration_linux_test.go`: the flow test of a peer's login over the container
- `pattern/PATTERN-gate-farm.md` lines 50-57: the forced-command login clause and the tests that hold it

## Batch 19-module-layer-guard, attempt 1

`TestNetworkModule_ImportsKeepTheModuleAndItsLayersApart` requires every new `lymnet` package directory to be listed in
`networkLayerPackages` or `farmLayerPackages` (testkit and internal apart).
`docs/overview.md` was not edited: its paragraph on the module's test support already named `farmkit` and `farmstart`.
No test reaches `farmlisten`'s refusal of clashing channels (checkChannels); `pattern/PATTERN-network-module.md` says review holds it.
Besides the gate, the named tier0 guards of cmd/lym and `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` passed.
Tiers 2 to 4 did not run.

Reads:
- `cmd/lym/networkmodule_test.go`: the module's go.mod bounds and the layer guard with its two package lists
- `pattern/PATTERN-network-module.md`: the two layers, the link channels, what crosses into the module and the owner counterparts
- `lymnet/farmlisten/channel.go`: Channel, HeldLink, listenerFrames and checkChannels

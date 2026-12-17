## Batch 01-module-and-tier-check, attempt 1

lymnet/ now exists with its go.mod (no requirements yet); the root go.mod requires and replaces it.
A module test opens with tiercheck.Require(t, N) from github.com/Knatte18/lymnet/testkit/tiercheck.
The card gate's comment lint ran a cold fixer that rewrote comment lines on disk, so read edited files again after a gate.
The failure messages in cmd/lym/tierpurity_test.go's tierPurityFailures still name only tiergate.Require;
they lay outside card 1's targets.

Reads:
- `internal/impactset/guards.go`: RequireImportPath, ModuleRequireImportPath, FileTier and RequiredTier
- `internal/testkit/tiergate/tiergate_test.go`: requireChecks table that holds both tier checks to the same rows
- `go.mod`: lymnet require line and replace directive, and the module versions lymnet must match

## Batch 02-module-go-mod-guard, attempt 1

cmd/lym/tmuxisolation_test.go now holds underNetworkModule(path) and testMainKitOf(dir); module scans reuse them.
A lymnet test package needs a TestMain calling testmain.Main, which also satisfies the hermetic git guard.
scankit.NetworkModuleDir and scankit.NetworkModulePath name the module for lym's test code.
cmd/lym TestNetworkModule_GoModKeepsItsBounds refuses a lymnet/go.mod requirement the root go.mod lacks or holds at another version.
A card gate leaves out cmd/lym's darn-guards tests and names the `--tier 0` command that runs them.

Reads:
- `cmd/lym/tmuxisolation_test.go`: underNetworkModule, testMainKitOf, the test main scan and its fixture rows
- `cmd/lym/networkmodule_test.go`: networkModuleFailures and the module go.mod guard
- `internal/testkit/scankit/scankit.go` lines 30-40: NetworkModuleDir and NetworkModulePath

## Batch 04-module-test-main, attempt 1

`go mod tidy` in lymnet adds `gopkg.in/check.v1` as indirect (a test dependency of flock) which the root go.mod does not list,
so the module go.mod guard refuses it. Card 4 removed that require line after tidy; the build and vet pass without it.
Cards that tidy lymnet (versions-and-go-sum) must remove the line again.
New owners: filelock.Acquire/TryAcquire/AcquireShared, tempdir.Make(base, pattern) and tempdir.NewRun; a module test package's
TestMain calls testmain.Main and may not import any loomyard path.
The installed `lym gate test --tier 1 ./lymnet/...` refuses module paths; `--tier 1 --card <id>` runs them.

Reads:
- `lymnet/testkit/testmain/testmain.go`: Main and run: the module's test entry point
- `lymnet/internal/tempdir/tempdir.go`: Make, NewRun, openRoot, sweep and removeTree
- `lymnet/internal/filelock/filelock.go`: the module's Lock and its three acquires
- `cmd/lym/networkmodule_test.go` lines 27-80: networkModuleFailures: the bounds on lymnet/go.mod's requirements and versions

## Batch 05-module-records, attempt 1

lymnet/internal/records now owns JSON records (ReadJSON, WriteJSON, UpdateJSON, mode 0600) and atomic writes (WriteFile(path, data, mode)).
It imports only filelock, so go.mod did not change.
The card commit carries a Pattern-Departure trailer for PATTERN-tolerant-records, which names internal/state as the rewrite path.
`lym gate test --gate card --card 5-module-records` ran the module's tests at tier0 and passed; its cold fixer rewrapped comment lines in keep.go.

Reads:
- `lymnet/internal/records/records.go`: the module's record owner: ReadJSON, WriteJSON, UpdateJSON, WriteFile and the package contract
- `lymnet/internal/filelock/filelock.go`: Lock with Acquire, TryAcquire, AcquireShared and Release

## Batch 06-module-spawn, attempt 1

lymnet/spawn (SetLog, Command, Run, IsBusy), lymnet/internal/links (Create, Copy) and lymnet/internal/watch are in.
cmd/lym's main calls spawn.SetLog(logger.Info) before the farm modes.
`go mod tidy` in lymnet again added the gopkg.in/check.v1 indirect line; it was removed by hand.
A card gate over a lymnet card ran no tier1 test of the module; `lym gate test --tier 1 --card 6-module-spawn` ran the spawn test.
links.Create, links.Copy and watch have no production caller yet, and no test-only guard entry was added here.

Reads:
- `lymnet/spawn/spawn.go`: the module's process start owner: SetLog, Command, Run and IsBusy
- `lymnet/internal/links/links.go`: Create and Copy, symbolic links only
- `lymnet/internal/watch/watch.go`: Watch, Watcher, Event: the module's file watch over fsnotify
- `cmd/lym/main.go` lines 82-105: main: tenter dispatch, spawn.SetLog, farm modes, then the cobra root

## Batch 09-module-tree-store-git, attempt 1

lymnet/internal/gitstore.Run is in, with no production caller and no test-only guard entry.
A card gate over a lymnet card runs no tier1 test of the module; `lym gate test --tier 1 --card 9-module-tree-store-git` ran its test.
internal/impactset now derives over the root and each module NestedModules returns, and ModuleTargets can name `lymnet`.
Guard markers are scanned in the root module alone; watch markers are still scanned in every module of the graph.

Reads:
- `internal/impactset/modulepath.go`: ModulePath, NestedModules and HubModulePath
- `internal/impactset/targets.go`: Targets, ModuleTargets, deriveTargetSet over every module, and the pure core targetsFor
- `internal/impactset/derive.go`: listPackages per module, impactedFor with the go.mod and go.sum fallbacks, packageOfPath
- `internal/impactset/graph.go`: pkg with ModuleDir, moduleGraph, impactedSet and moduleTargets
- `lymnet/internal/gitstore/gitstore.go`: Run and environ: git on the farm's tree store

## Batch 10-module-names, attempt 1

lymnet/netdirs declares the module's path names, port range and farm account.
internal/lymdirs aliases only the fourteen constants card 10 lists and now imports netdirs; the other names keep their literals there.
When a later move leaves lymdirs as the last reader of a name, alias it or drop it rather than keep a second literal.
No tier0 test exists in either package; the card gate passed (vet and guard tests).

Reads:
- `lymnet/netdirs/netdirs.go`: the module's release, peer and farm path names
- `internal/lymdirs/dirs.go` lines 26-80: credential and release names, some aliased to netdirs
- `internal/lymdirs/dirs.go` lines 350-390: peer names, port range and farm policy names

## Batch 11-state-handed-in, attempt 1

`lymrelease.UserDirs(state)` and `peerengine.UserDirs(state)` now return no error; lym code gets the current user's dirs from
`netstate.ReleaseDirs` and `netstate.PeerDirs` in internal/netstate.
`lymrelease.Machine.TempDir` must be set on every machine that installs, or `Install` panics on the nil func.
The card gate's comment lint cold fixer rewrapped the `Machine` doc comment in releasekit.go.
The cmd/lym tier0 guard tests the card gate names as left out were run separately and passed.

Reads:
- `internal/netstate/netstate.go`: ReleaseDirs and PeerDirs, lym's resolvers of the state directory handed to the release and peer packages
- `internal/lymrelease/holds.go` lines 12-30: the Machine struct, TempDir included
- `internal/lymrelease/dirs.go`: Dirs, UserDirs(state), ReleaseDir and PinDir
- `internal/peerengine/dirs.go`: peer Dirs, UserDirs(state) and the path methods
- `internal/testkit/releasekit/releasekit.go` lines 30-52: the test Machine builder, with its TempDir
- `cmd/lym/farmownuser.go` lines 100-135: farmOwnUserOptions, which builds the own-user install machine
- `internal/gatecli/farm.go` lines 219-245: farmReleaseMachine, which builds the caller's install machine

## Batch 12-contract-test-home, attempt 1

The installed-plugins contract test now lives in internal/farmlisten; it is tier3, so no gate ran it, only go vet compiled it.

Reads:
- `internal/farmlisten/installed_contract_test.go`: the tier3 Claude Code contract test of the installed-plugins recording; it imports releasekit, which a kit move must retarget

## Batch 13-farmcore-move, attempt 1

farmcore now lives at lymnet/farmcore; lym imports github.com/Knatte18/lymnet/farmcore, which gofmt sorts after the loomyard imports, so run gofmt after retargeting.
docs/overview.md's package tree now has a lymnet/ line with farmcore/ nested under it; later moves add their lines there.
The card gate ran farmcore's tier0 tests; `lym gate test --tier 0 ./cmd/lym` was run separately and passed.

Reads:
- `lymnet/farmcore/doc.go`: package contract of the farm's pure decisions
- `docs/overview.md` lines 299-306: package tree entries for cmd/lym and lymnet/
- `pattern/PATTERN-leaf-packages.md` lines 194-200: the lymnet/farmcore import rule section

## Batch 14-lymrelease-move, attempt 1

lymrelease is now lymnet/lymrelease and releasekit is lymnet/testkit/netkit (Signer, Machine, OwnKey, Pin, Plugin, Release, Hold, RecordPlugin, ProbedCommit).
internal/testkit/farmkit/peers.go imports netkit.
The six release names lymdirs no longer had a reader for are deleted from it; netdirs holds them.
A nested-module package is vetted with `go -C lymnet vet ./lymrelease`, not from the root by path.
The card gate ran lymrelease's tier0 tests; `lym gate test --tier 0 ./cmd/lym` was run separately and passed.

Reads:
- `lymnet/testkit/netkit/releases.go`: the module's release test support, the kit farmkit imports
- `lymnet/lymrelease/dirs.go`: Dirs and UserDirs, over netdirs names
- `internal/testkit/farmkit/peers.go` lines 1-100: farmkit's imports of lymrelease and netkit, and its release key setup

## Batch 14-lymrelease-move, attempt 2

Attempt 1 moved lymrelease and netkit but deleted six release names from internal/lymdirs that card 16 retires.
They are back there as aliases of the netdirs constants, with no reader left in lym:
ReleaseKeyFileName, ReleaseManifestFileName, ReleaseSignatureFileName, ReleasePinDirName, ReleasePinFileName, ReleaseRefusedFileName.
Card 16 can delete them without retargeting a caller.
A name a later card targets must stay until that card, even when a move leaves it without a reader.

Reads:
- `internal/lymdirs/dirs.go` lines 28-81: the credential and release names, the six restored aliases included
- `lymnet/netdirs/netdirs.go` lines 1-50: the module's release path names that lymdirs aliases

## Batch 15-peerengine-move, attempt 1

peerengine is now lymnet/peerengine; lym imports github.com/Knatte18/lymnet/peerengine.
`go mod tidy` in lymnet again added the gopkg.in/check.v1 indirect line; it was removed by hand.
The root go.mod now lists golang.org/x/crypto as indirect, since tidy found no direct import of it left in the root.
peerengine.SSHCommand builds with spawn.Command and has left spawnObservabilityAllowedSpawners.
The internal/lymdirs peer and farm names stay as they were.
`lym gate test --tier 0 ./cmd/lym` and `--tier 1 --card 15-peerengine-move` (the module's script test) were run separately and passed.
The card commit carries a Pattern-Departure trailer for PATTERN-tolerant-records.

Reads:
- `lymnet/peerengine/doc.go`: package contract of the peer record, offers, policy, setup script and ssh words
- `lymnet/peerengine/setup.go`: setup script rendering, the shellQuote helper and the farm command words

## Batch 16-lymdirs-names-retired, attempt 1

Card 23's list of temporary test-only entries named links.Create, but lymrelease's links.Copy reaches it,
so the guard refused the entry as stale and testOnlyCodeAllowed has none for it.
The other temporary entries (watch and gitstore functions) each name lymnet-farm-layer, which removes them.
cmd/lym/networkowner_test.go now fails any module file that does an owner's work elsewhere.
Card gates skip the darn-guards and upkeep tests of cmd/lym; `lym gate test --tier 0 ./cmd/lym` and
`--tier 1 ./cmd/lym -- -run '^(TestTestOnlyCode_...|TestCrossCompileLinux)$'` were run separately and passed.
The card gate's comment lint cold fixer rewrote comment lines in both edited guard test files.

Reads:
- `cmd/lym/networkowner_test.go`: the module's owner guard: owner constants, allowedNetworkEncoders and networkOwnerFindings
- `cmd/lym/testonlycode_linux_test.go` lines 25-100: repositoryDirectory, the test-support packages and the test-only allowlist, temporary module entries included
- `internal/lymdirs/doc.go`: lymdirs package doc, which points to lymnet/netdirs for the module's names

## Batch 18-gate-runs-nested-modules, attempt 1

A tier now runs the modules its go.mod replaces inside it: scope.nested and greenRun.nested hold them per tier dir,
set in runTest; splitNestedTargets splits explicit targets.
run.go was at the 1000-line cap, so gateEnv and withBuildServerOff moved unchanged to internal/gatecli/gateenv.go.
runTest reads the nested modules before the scope but holds their stderr notes until the scope is accepted,
so a refused call's stdout stays one JSON envelope.
The card gates name five tier1 farm tests of internal/gatecli, held back by //lym:only, as edited and not run; they were not run.
The card gate's comment lint cold fixer rewrapped comment lines in both cards.

Reads:
- `internal/gatecli/nestedmodules.go`: nestedAllTargets, nestedModuleDirs, splitNestedTargets
- `internal/gatecli/green.go`: greenRun with nested, allTargetsOf, wholeBase, subtract, recordPass, coversAllTargets
- `internal/gatecli/tiers.go` lines 332-400: scopeInvocations: the invocations of a whole, narrowed or explicit-target scope
- `internal/gatecli/run.go` lines 50-260: runTest: green record, nested modules, scope and plan
- `internal/gatecli/scopes_integration_test.go`: scopesHub fixture, the nested-module step of TestGateTest_ScopeFlows and greenCarrySteps

## Batch 20-farm-provisions-every-module, attempt 1

A farm Go run now names the go.sum versions of the root module and of each module impactset.NestedModules gives.
The farm test rig's hub has scoper `none`, under which no nested module runs and no note says so;
a subtest that needs nested modules sets `scoper: go` and restores `none`.
A card gate runs no farm flow test; `lym gate test --tier 1 ./internal/gatecli -- -run '^TestFarmWorktreeFlowsOnOneLiveFarm$'`
was run separately and passed. The gate's other left-out farm tests of internal/gatecli were not run.
The card gate's comment lint cold fixer rewrote comments in runmessages.go, langtable.go and the farm module test.

Reads:
- `internal/farmlisten/dependencies.go` lines 66-140: WorktreeDependencies and worktreeModules, which reads every module's go.sum
- `internal/gatecli/nestedmodules.go`: nestedModuleDirs, empty under a scoper without Go's extras
- `internal/gatecli/farmmodules_integration_linux_test.go` lines 100-225: getTheModulesItLacks and its nested-module subtest
- `internal/gatecli/farmrun_integration_linux_test.go` lines 185-246: newFarmRig, declareTier and the rig's write helper

## Batch 21-scans-walk-the-module, attempt 1

scankit.SourceRoots(more...) is the root list for scans that must read lymnet too; the file-length ratchet's roots are unchanged.
A fixture tree walked with SourceRoots() must create every root, as removestrand_test.go now does.
The test-support import rules live in testkitFindings; farmkit's exemption is moduleTestkitImporter in internal/testkit/enforcement_test.go.
The cmd/lym tier0 guard tests the card gate names as left out were run separately and passed (59 of 59).
The card gate's comment lint cold fixer rewrapped the testkitFindings doc comment.

Reads:
- `internal/testkit/enforcement_test.go`: testkit import rules for both modules, the farmkit exemption and testkitFindings
- `internal/testkit/scankit/scankit.go` lines 30-50: NetworkModuleDir, NetworkModulePath and SourceRoots
- `cmd/lym/tierpurity_test.go` lines 67-103: bannedTokens, with the module's spawn and gitstore names

## Batch 24-file-length-over-the-module, attempt 1

The file-length guard now walks scankit.SourceRoots(), and PATTERN-file-length and PATTERN-test-speed name lymnet/.
The card gate skips the file-length guard; `lym gate test --tier 0 ./cmd/lym` was run separately and passed.
The two tier1 cmd/lym tests the gate names as not run (TestCrossCompileLinux, TestTestOnlyCode_...) were not run here.
The card gate's comment lint cold fixer rewrapped the file-length test's doc comment.

Reads:
- `cmd/lym/filelength_test.go`: the file-length guard, its roots and its ratchet
- `pattern/PATTERN-test-speed.md`: the test rules, the network module's side included
- `docs/overview.md` lines 2862-2906: the Tests section: test kits of lym and of the network module

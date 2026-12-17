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

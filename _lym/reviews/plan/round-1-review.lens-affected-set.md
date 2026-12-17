```yaml
lens: affected-set
outcome: reported
```

Task: affected-set lens. For each change a card makes, find what else reads or asserts it, and which cards cover that set.

**Affected sets**

| Card | Change | Set found | Covered by |
|---|---|---|---|
| 1 | `farmcore.ParseDestination`/`Endpoint` → `sshdest` | peercli `unlinkedHubPeers`, `farmDestination`, `runOffer`; peerengine `Record.SetupPort`, `storeSetupDestination`; farmserve `refusalToLogIn`; gatecli `otherPeerLine`, `pairedFarmMachine.reachedAt` | Card 1, complete |
| 6 | farm names into `netdirs` | Every lymdirs name the farm packages use and netdirs lacks is on card 6's list. `CredentialDirName` and the other names they use are in `netdirs` already. | Card 6, complete |
| 8 | `LayoutOf` keyed by `farmlang.DependencyKind` | production: farmserve `language.go:87`, `python.go:89,127`; farmlisten `dependencies.go:420,428,456`. Tests: farmwire `dependency_test.go`; farmserve `npmlock_integration_test.go:105` (`tarballFiles`) | Card 8 covers all but `tarballFiles` → F1 |
| 12 | farm server cut loose from `gaterun` | production sites; `trim_test.go:130,133,137` (`gaterun.PrebuiltHoldSuffix`) | Card 12 covers production; the test site is missed → F2 |
| 13 | farm modes move to farmserve | `closeOnExec` is called only in `farm.go:415,428`, inside run modes that move; `farmNamesOwnUser`/`farmOwnUserCommand` are called only in `runFarm` | Card 13 |
| 16 | lease client → `farmlisten` | production: gatecli `farmroute.go`, `farmresults.go` (comment). Tests: gatecli, hubview, farmserve and farmlisten integration and unit tests. `hubview/actions.go` uses only `FarmRunEnvNames`, which stays in gateslot. | Card 16, complete |
| 16 | `fslink` → `links` | `links` exports `Create` and `Copy` only; `trim_test.go:185` calls `fslink.IsLink` | Missed → F3 |
| 16 | lym packages left in the farmlisten tests | `update_test.go:146` `machinename.Name`; `run_test.go:203` `lock.AcquireWriteLock` (table maps it); `release_test.go:41` `lymdirs.CredentialDirName` (in netdirs) | `machinename` is missed → F4 |
| 9 | `langtable.Shipped`/`Parse` in farmlisten tests | `cargolock_test.go`, `dependencies_test.go`, `npmlock_test.go`, `provision_caller_test.go`, `provision_frames_test.go`, `provision_test.go`, `state_test.go`, `uvlock_test.go`, `node_launch_linux_test.go` (`nodeTable`) | Card 9 (blanket rule plus member targets) |
| 14/15 | `lymbin` in the farm tests | farmserve integration tests (entry, handoff, namespace, ownuser, probe, provision, ramroot, runner, runsession, update) and farmlisten server and socket tests | Cards 14 and 15. In `update_integration_linux_test.go`, the `lymbin`/`buildinfo`/`gateslot` uses all sit in the tests and helpers card 14 deletes. |

**Findings**

**F1 — MEDIUM, design. Card 8 (`08-farmwire-move.md`) misses one caller of `LayoutOf`.**
- Card 8 retypes `LayoutOf`'s argument to `farmlang.DependencyKind`, but in test files it changes only "the import line and the layout qualifiers".
- `internal/farmserve/npmlock_integration_test.go:105` (`tarballFiles`) passes `langtable.DependenciesNPMLock` to it. The farmserve test package then fails to compile from card 8 until card 12 edits `tarballFiles`.
- Fix: add `internal/farmserve#tarballFiles` to card 8's Edit, converting the kind as the production sites do, or say so in its Intent.

**F2 — BLOCKING, design. Cards 12 and 16 leave a `gaterun` import in a test that moves into the module.**
- `internal/farmserve/trim_test.go:130,133,137` (`TestTrimRemovesEveryKindOfItem`, package farmserve) uses `gaterun.PrebuiltHoldSuffix`.
- Card 12 says only that this test "takes `farmstart.Jobs`". Card 16's base-package table has no `gaterun` row.
- The moved `lymnet/farmserve` test would then import lym, which neither `go.mod` nor `PATTERN-network-module` allows.
- Fix: card 12 has the test use the stand-in's `.hold` suffix (or `farmstart`'s constant) in place of `gaterun.PrebuiltHoldSuffix`.

**F3 — BLOCKING, design. Card 16's `fslink` row has no counterpart for `IsLink`.**
- `internal/farmserve/trim_test.go:185` (`TestTrimLeavesTheCachesBehindSharedCacheLinks`) calls `fslink.IsLink`.
- Card 16's table maps `fslink` to `internal/links.Create` only, and `lymnet/internal/links` exports only `Create` and `Copy`.
- After the move the test cannot import `fslink`, and the module offers no counterpart.
- Fix: card 16 names the replacement, an `os.Lstat` mode check in the test or an `IsLink` added to `links`.

**F4 — BLOCKING, design. Card 16 has no counterpart for `machinename` in a moved test.**
- `internal/farmlisten/update_test.go:146` calls `machinename.Name()`, and card 16 moves the file to `lymnet/farmlisten`.
- Card 9 replaces only the production calls. Card 15 handles `socket_integration_linux_test.go` alone, through the test host. Card 16's table has no `machinename` row.
- Fix: card 16, or card 9's test edits, has `update_test.go` take the machine name it hands in through `Options.Machine`, a fixed name, or `os.Hostname`.

Tool calls:
1. grep of lym package symbols in the farm test and kit files: the manifest had import lists only, not the symbols used.
2. Function list and lym uses in `update_integration_linux_test.go` and `trim_test.go`, the `langtable` sites in three tests, and the exports of `lymnet/internal` and `spawn`: needed to check the counterparts.
3. Importers of the moving packages, users of the lease client, callers of `LayoutOf`, and the cmd/lym farm helper funcs: none of these were in the pre-read.
4. Enclosing uses of `FarmRunEnvNames`/`RequestFarmLease`, callers of `closeOnExec` and the own-user funcs, callers of `ParseDestination`, users of `InheritEnv`: to check card 1, 8, 13 and 16 sets.
5. Enclosing function of each `ParseDestination` call and the `langtable` kind uses in tests: to confirm card 1's targets.

No throwaway repositories created.

```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Behaviour → test that pins it**
- Protocol 4 and the new JSON fields (`modules`, `missing_modules`, `module_bytes`): pinned by `TestDecodePairing` (pairing_test.go), `TestLeaseOfAFarmOfAnotherProtocolIsRefused`, `TestSocket` and `TestDownReason`.
- `Module.CacheFile` escaping, and refusal of traversal, a slash in the version, `!`, or an empty name: pinned by `TestModuleCacheFile`.
- `IsModuleFile` layout check: pinned by `TestIsModuleFile`.
- `NeededSuffixes` and the `GoModOnly` merge in `WorktreeModules`: pinned indirectly by `TestFarmRunGetsTheModulesItLacks/AModuleTheCallerHoldsIsSent`. A wrong merge would send no zip and the farm build would fail.
- A worktree with no go.sum names no modules: pinned indirectly by the existing farm-route tests, whose fixture has no go.sum.
- A module in the caller's cache is sent, and the farm builds it with `GOPROXY` on the file proxy: pinned by `AModuleTheCallerHoldsIsSent`.
- A module missing from the caller's cache is downloaded and then sent: pinned by `AModuleTheCallerLacksIsDownloadedAndSent`.
- A module nobody can fetch runs the tier locally, with the fallback line: pinned by `AModuleTheCallerCannotGetRunsTheTierHere`.
- `Archive`'s "the cache still lacks it after `go mod download` succeeded" branch: none.
- `ModuleArchive.Write` length mismatch: none.
- `farmModules` refusing a lease request over the frame cap: none.
- Server `missingModules` in `answerLease`: pinned by `AModuleTheCallerHoldsIsSent`.
- `receiveModules` installing files into the download directory: pinned by `AModuleTheCallerHoldsIsSent`.
- `receiveModules` refusing a non-module entry, refusing a stream that ends short, and keeping a file the cache already holds: none.
- Scheduler: busy after a trim when free space is short: pinned by `TestScheduler/FreeSpaceShortAfterATrimAnswersBusy`.
- Scheduler: a grant over the bound waits for the holder, then one trim, then the grant: pinned by `TestScheduler/AGrantOverTheBoundWaitsForTheHoldersAndATrim`.
- Scheduler: `Hold` appears in the queue report: pinned by that row and `TestServerTrimsItsCachesBeforeAGrantOverTheirBound`.
- Scheduler: a request that arrives while a trim runs is held (the `trimming` branch of `weigh`): none.
- `chooseTrim` ordering by last use, the in-use skip, and nothing removed under the target: pinned by `TestChooseTrim`.
- `ramRoot.trim`'s target of three quarters of the bound: none. The tier1 test's 2 MB blob is removed against a target of 1 MB or 0.75 MB alike.
- `runningBinaries` and `cacheItems` marking a running binary in use: none.
- `cacheItems` and `removeItem` for a build-cache file: pinned by `TestServerTrimsItsCachesBeforeAGrantOverTheirBound`.
- `cacheItems` and `removeItem` for a prebuilt binary, an extracted module directory (chmod, then remove) and the log (truncate): none.
- `ramRoot.pressure`, free-floor branch: pinned by `TestServerAnswersBusyWhenATrimLeavesItShortOfFreeSpace`.
- `ramRoot.pressure`, over-bound branch: pinned by the tier1 trim test's hold prefix.
- `-test-bound` flag: pinned by the tier1 trim test.
- `gate status` `hold` key: none.
- The runner's `GOPROXY` now built from `farmwire.ModuleDownloadDir`: pinned by `AModuleTheCallerHoldsIsSent`.

**Findings**

1. MEDIUM, design. `internal/farmserve/trim.go:108`: no test pins the trim's target of three quarters of the bound, which acceptance criterion D13 asks a tier0 test to pin.
   - Evidence: `TestChooseTrim` (trim_test.go:278-315) passes its own `target` literal.
   - `TestServerTrimsItsCachesBeforeAGrantOverTheirBound` (ramroot_integration_linux_test.go, the `-test-bound 1` case) only checks that a 2 MB blob is gone. That passes whether the target is 0, 0.75 MB or 1 MB.
   - Mutating `trimTargetQuarters` or the `boundMB << 20 * 3 / 4` expression fails no test.
2. MEDIUM, design. `internal/farmserve/modules.go:137-172`: the trust-boundary refusals of `receiveModules` have no test.
   - `doc.go` states them: "A module stream that holds anything but a module version's files, or ends short, refuses the tree".
   - Neither the non-module-entry branch (`!farmwire.IsModuleFile`) nor the `counted.read != size` short-stream branch is driven. `unpack_test.go` covers only `unpackFiles`' symlink refusal.
   - Keeping a file the cache already holds (`isRegularFile(target)`) is also undriven.
3. MEDIUM, design. `internal/farmserve/trim.go:122-149,178-216,227-243`: the trim's item kinds other than a build-cache file have no test.
   - Undriven: a prebuilt file, an extracted module directory removed whole after its read-only directories are made writable, and the log emptied in place.
   - The only real-trim test writes one file into `$GOCACHE` (ramroot_integration_linux_test.go, the `TestServerTrimsItsCachesBeforeAGrantOverTheirBound` line). So a module directory left behind because the chmod walk is wrong, or a log removed instead of truncated, fails nothing.
4. LOW, design. `internal/farmserve/trim.go:245-259` and `cacheItems` lines 145-147: marking a live binary in use from `/proc/*/exe` has no test. `TestChooseTrim` sets `inUse` by hand, so the "never a binary in use" behaviour is pinned only at the pure chooser.
5. LOW, design. `internal/farmserve/scheduler.go:622-624`: no row drives the `trimming` branch, where a request that arrives while a trim runs is held with the current hold. `TestScheduler`'s fake trim runs synchronously with no request in between.
6. LOW, design. `internal/gatecli/farmchoice.go:151-167`: no test covers `farmModules`' local fallback when the lease request naming the go.sum modules passes `farmwire.MaxFrameBytes`.
7. LOW, design. `internal/gatecli/farm.go:343-345`: no test covers the new `hold` key in `gate status`. `farm_test.go:100-124` checks `farmStatus` without a hold, and the `gateslot` test with `Hold: "trim"` (chooser_test.go:193) covers the chooser, not the status key.
8. NIT, consistency. `internal/gatecli/farmmodules_integration_linux_test.go:352-393`: the three subtests run without `t.Parallel()` and depend on running in order ("The farm holds example.com/one from the run before"). No comment says why they are sequential, which the Go testing convention asks a non-parallel test to state.

No tautological tests, duplicated coverage or loosened checks found. The `reflect.DeepEqual` swaps in scheduler_test.go and farmroute_integration_linux_test.go are needed because the structs gained slice fields, and the busy-row assertion got tighter ("4000 MB free after a trim").

No throwaway repositories created.

Tool calls:
1. grep of the test files for `receiveModules`/`ModuleBytes`/`unpackFiles`, `hold` assertions, fake `Modules` implementations, and the new trim and module symbols. The manifest did not cover the test files' contents.
2. grep for `farmTree` fakes, `unpackFiles` in unpack_test.go and the `farmStatus` tests. This confirmed what the status and unpack tests assert, which the manifest did not include.

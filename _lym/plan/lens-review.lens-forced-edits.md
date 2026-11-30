```yaml
lens: forced-edits
outcome: reported
```

Forced-edits lens: what each card's change forces outside the members it names. Every glyph the cards list resolved as found.

**BLOCKING — Card 5 (D10): the RAM-root mount breaks every existing farm-server start, and no card lists those tests.**
Card 5 has `farmserve#Run` mount and sweep a tmpfs before it reads the pairing, and the default root is `/srv/lf` unless `-test-root` is passed.
- Tier0 tests call `farmserve.Run` in-process with no namespace and no `RAMRoot`. They are `internal/farmserve/serve_test.go:160, 198, 284, 305, 331, 363, 414 and 437`, built through `internal/farmserve_test#options` (`serve_test.go:144`) inside `TestRun`. A non-root mount fails, so every row fails.
- Tier1 tests start `lymfarm serve` without `-test-root`: `internal/farmlisten/server_linux_test.go:57, 66 and 86`, and `internal/gatecli/farm_integration_linux_test.go:246`. So does `internal/gatecli/pair_integration_linux_test.go:111` through the start script, which the card says never passes the flag. Creating `/srv/lf` fails in an unprivileged namespace.
- Card 5 lists none of `internal/farmserve_test#options`, `#TestRun`, `internal/farmlisten_test#TestServerDialsTheNextCandidateAndFollowsAMovedListener`, `internal/gatecli#TestFarmListenAuthenticatesTheFarm`, `#TestStartScriptInstallsAndStartsTheServer` or `#TestFarmPair`. It also gives no rule for an empty `RAMRoot`, such as skipping the root in-process.

**BLOCKING — Card 9 (D4): the new listener socket overflows the 108-byte unix path limit in existing tests.**
`Paths.Socket` sits under `NewPaths(hubScratchDir)/farm/listener.sock`, and `Run` now binds it.
- Existing callers pass `t.TempDir()`: `internal/farmlisten/run_test.go:54, 70 and 87`, `server_linux_test.go:47`, and `pair_integration_linux_test.go:66` through `listenerOptions` and `startListener`.
- A subtest such as `TestRun/AFarmIsRecordedSentTheCandidatesAndDroppedWhenItLeaves` (`run_test.go:174`) gives `/tmp/lym-<uid>/r<4>/TestRunAFarmIsRecorded…Leaves<n>/001/farm/listener.sock`, well over 108 bytes.
- Card 9 keeps only its own `TestSocket` path short. It neither lists these tests nor makes a too-long or failed socket bind non-fatal.

**BLOCKING — Card 2: the raw-git pin is not updated.**
`ExcludePatterns` calls `r.run` for `git config --get`.
- `cmd/lym/checkedcall_test.go:36` pins `"internal/gitrepo": 4` raw `r.run(` sites, and each site needs a `//gitexec:raw` marker. Today's four are the run's own body and `pull.go:40, 67 and 89`.
- Card 2 lists only `cmd/lym#gitrepoPinnedRunBoundMethods`. `cmd/lym#checkedCallPinnedRawSites` must go to 5 with the marker, or `ExcludePatterns` must use `runChecked` and handle exit code 1 of an unset key.

**MEDIUM — Card 8 (D4): an existing subtest still asserts the rule the card removes.**
`internal/farmlisten/run_test.go:196`, `t.Run("ASecondConnectionOfAMachineReplacesTheFirst")`, asserts replacement. Card 8 edits `TestRun` but only adds rows; its Intent never says this subtest is removed or rewritten to the one-farm refusal.

**MEDIUM — Card 12 (D4): the start lock is likely taken twice in one process.**
- `ensureFarmListener` holds `FarmListenerStartLockName`, then calls `startFarmListener`, whose "live check moves under that lock". Card 12 also says pair "takes the same lock", and pair reaches it only through `startFarmListener` (`pair.go:119`).
- If `startFarmListener` takes the lock itself, a second lock taken on the same file from a separate open blocks, so a gate call deadlocks on itself. The card must say which function holds the lock; if pair takes it in `runFarmPair`, that glyph must be listed.

**LOW — Card 4: one stated caller does not exist.**
`cmd/testtiming/prebuild_integration_test.go:20` `TestPrebuildLym` (package `main`) does not call `gaterun.PrebuildLym`; the only calls are `tierrun.go:588` and `copies.go:68` (`runTierCopies`). The claim "the call in TestPrebuildLym passes nil" is false, and the target can go.

**LOW — Card 6: the lymfarm package comment goes stale.**
`cmd/lymfarm/main.go:1-6` says "Its one mode, `lymfarm serve`" and lists the exit codes. Card 6 adds `run` and lists only `cmd/lymfarm#main`; its Intent never names this comment.

**LOW — docs/overview.md goes stale, and no card lists it.**
- `docs/overview.md:298` (lymfarm "whose `serve` mode").
- `:313` (`lym gate report` "per slug and gate key", now split by host as well).
- `:315-317` (farmwire "the frozen messages", farmserve "serve mode", farmlisten "the farms it holds").
- `:1012-1014` (the listener "holding the connection of each farm").
Cards 1, 7, 8, 9 and 10 make these lines wrong.

**LOW — Cards 1 and 8 (D4): a farm of an older protocol is never refused.**
Version 2 is checked only on the unix socket. A farm whose `Hello.Protocol` is 1 is still held, and its leases get no answer, because an old farm ignores frame type 8. Card 8 should refuse or flag a `Hello` whose protocol differs.

Tool calls:
1. Grep for callers of `PrebuildLym`, `identityOf`, `runReport`, `ProtocolVersion`, `farmserve.Options` and `farmlisten.Options`/`NewPaths`, and for the doc lines on replacement and the RAM root. My context held no call sites outside the pre-read files.
2. `lym quarry resolve` on every listed glyph, plus package clauses. This checked spelling and test package names.
3. Grep for `StartFarm` callers, in-process `farmserve.Run` calls, the gitrepo raw-git pin and its `r.run(` sites, the function enclosing `copies.go:68`, `TestPrebuildLym`'s body, and docs naming the farm. This was needed to find the tests and pins the mount and `ExcludePatterns` force.
4. Grep for `//lym:seam` markers on touched types, the unknown-mode assertion, and the `farmlisten` `TestRun` subtest names. This checked seam lists, the replacement subtest and socket-path length.

# Card 1 — gatecli-rig

**Create:**
- `.scratch/test-cut-gate-report-figures.md`
- `internal/gatecli/rig_test.go`
- `plan:internal/gatecli#requireSlotsFree` -> `func requireSlotsFree(t *testing.T, pool *gateslot.Pool, waitDir string)`

**Move:**
- `internal/gatecli#scenarioConfig`
- `internal/gatecli#scenarioHub`
- `internal/gatecli#newScenarioHub`
- `internal/gatecli#standaloneWorktree`
- `internal/gatecli#withSharedBuild`
- `internal/gatecli#gateRun`
- `internal/gatecli#runningGate`
- `internal/gatecli#startGate`
- `internal/gatecli#runGate`
- `internal/gatecli#callGate`
- `internal/gatecli#passGate`
- `internal/gatecli#eventually`
- `internal/gatecli#scopesConfig`
- `internal/gatecli#scopesConfigWith`
- `internal/gatecli#scopesHub`
- `internal/gatecli#newScopesHub`
- `internal/gatecli#scopesSharedBuild`
- `internal/gatecli#detachRig`
- `internal/gatecli#newDetachRig`
- `internal/gatecli#startCappedGate`
- `internal/gatecli#seedRedFirstModule`
- `internal/gatecli#editRedFirstCalc`
- `internal/gatecli#newStrayRepo`
- `internal/gatecli#strayRequest`
- `internal/gatecli#strayRun`
- `internal/gatecli#strayLinePrefix`
- `internal/gatecli#peerLink.approve`
- `internal/gatecli#peerLink.callOn`
- `internal/gatecli#peerLink.writeHoldingFixture`
- `internal/gatecli#peerLink.startFarm`
- `internal/gatecli#peerLink.setPolicy`
- `internal/gatecli#verifyCard`
- `internal/gatecli#writeTierModule`
- `internal/gatecli#writeFixtureFile`
- `internal/gatecli#writeDotnetFixture`
- `internal/gatecli#runDotnetProbe`
- `internal/gatecli#runInDir`
- `internal/gatecli#runPytest`
- `internal/gatecli#pythonCallFixture`
- `internal/gatecli#pythonCallConfig`
- `internal/gatecli#typescriptCallFixture`
- `internal/gatecli#setGateKey`
- `internal/gatecli#farmStatusDoc`
- `internal/gatecli#requireRefusal`
- `internal/gatecli#waitFarmStatus`
- `internal/gatecli#freePort`
- `internal/gatecli#captureStderr`
- `internal/gatecli#endProcess`
- `internal/gatecli#reflectingClient`
- `internal/gatecli#flipConn`
- `internal/gatecli#dotnetFarmRig`
- `internal/gatecli#newDotnetFarmRig`
- `internal/gatecli#runTierShell`
- `internal/gatecli#runBuildShell`
- `internal/gatecli#dotnetFixtureFiles`
- `internal/gatecli#writeProxyModule`
- `internal/gatecli#peerLink.setKeys`
- `internal/gatecli#farmRig.onFarm`
- `internal/gatecli#farmRig.makeUnreadable`
- `internal/gatecli#farmRig.awaitProvisioned`
- `internal/gatecli#sshPairing`

**Edit:**
- `internal/gatecli#scenarioHub.requireFree`
- `internal/gatecli#detachRig.requireFree`

**Uses:**
- `internal/gatecli/doc.go`
- `internal/gatecli#newFarmRig`
- `internal/gatecli#farmRig.declareTier`
- `internal/gatecli#holdHeavyTree`

**Intent:** Record D7's before figures, then give `internal/gatecli` one shared test rig (D3), with no change to what any test asserts.

**Before figures, first, before any edit of this card.**
`.scratch/test-cut-gate-report-figures.md` is a transient draft, never committed; card 14 reads it and adds the after figures.
- Per package, `internal/gatecli` and `internal/reportengine`, the test lines and the top-level test count at the merge base the landing has, with no build:
  `git show <merge base>:<path>` of each `*_test.go` file, through `wc -l`, and the count of `^func Test` lines other than `TestMain`.
  The count leaves out the `func Test…` lines that sit inside fixture source strings, which are no test of the package:
  `TestPasses`, `TestFails`, `TestDir`, `TestSeesTheWorktree` and `TestBlocksOnTheFarm` in `farmrun_integration_linux_test.go`,
  `TestUses` in `farmmodules_integration_linux_test.go` and `TestHoldsOnTheFarm` in `farmpeerlink_integration_linux_test.go`.
- Run `lym gate test --tier 1 --no-carry --host local ./internal/gatecli` in the foreground.
  A failed call is run once more; when that fails too, the card stops before any edit and asks the parent with `lym creel post --parent --expect-reply`,
  naming the failing tests and the call's output, since a failure at the base is no change this run can fix.
- Right after the passing call, read `lym gate report --slug test-cut-gate-report`:
  the `latest` entry of `internal/gatecli`'s `tier: 1` row of `package_costs`, its git calls and processes;
  the call's `calls` entry and its skipped-test count;
  and the call's `tier_runs` entry, its `call_id`, `tier: 1` and host, whose `start` falls in the same second as that `latest` entry's `measured` time.
  Write every figure and that evidence into the file.
- `internal/reportengine` holds no `tier1` test, so its `tier1` figures are written as none, with that reason.

**The rig.**
`internal/gatecli/rig_test.go` is a new support file, `untagged`: it holds no test function and calls no `tiergate.Require`.
It takes, with their methods and doc comments, every hub builder, repo or module seeder, gate config writer and step or command runner the test files now each declare:

- from `test_integration_test.go`: `scenarioConfig`, `scenarioHub` with `newScenarioHub`, `standaloneWorktree`, `withSharedBuild`,
  and the gate runners `gateRun`, `runningGate`, `startGate`, `runGate`, `callGate`, `passGate` with the poll `eventually` they share;
- from `scopes_integration_test.go`: `scopesConfig`, `scopesConfigWith`, `scopesHub` with `newScopesHub`, `scopesSharedBuild`;
- from `detachfront_integration_test.go`: `detachRig` with `newDetachRig`, and `startCappedGate`;
- from `redfirst_integration_test.go`: `seedRedFirstModule` and `editRedFirstCalc`;
- from `redfirstpython_integration_test.go` and `redfirsttypescript_integration_test.go`: `pythonCallFixture`, `pythonCallConfig` and `typescriptCallFixture` with their methods;
- from `redfirstdotnet_test.go`: `writeFixtureFile`, which only writes files;
- from `dotnetfixture_integration_test.go`: `writeDotnetFixture` with `dotnetFixtureFiles`, and `runDotnetProbe`;
- from `junit_integration_test.go`: `runInDir` and `runPytest`;
- from `strayfiles_integration_test.go`: `newStrayRepo`, `strayRequest` and `strayRun`, with `strayLinePrefix`, which the flow reads once its file is gone;
- from `cardverify_integration_test.go`: `verifyCard`;
- from `testtargets_test.go`: `writeTierModule`, which only writes files;
- from `farm_integration_linux_test.go`: `setGateKey`, the gate config writer `farmRig.declareTier` wraps, so the live farm rig builds on the shared rig.
  `setGateKey` writes a key through `configengine` alone, so it compiles off Linux too.

The Linux-only helpers go into `farmrun_integration_linux_test.go`, the Linux rig file beside `newFarmRig`:
the farm helpers of `farm_integration_linux_test.go` (`farmStatusDoc`, `requireRefusal`, `waitFarmStatus`, `freePort`, `captureStderr`, `endProcess`, `reflectingClient` and `flipConn`),
`dotnetFarmRig` with `newDotnetFarmRig` from `farmdotnet_integration_linux_test.go`,
and the confined-shell runners `runTierShell` and `runBuildShell` from `tierrun_memorycap_linux_test.go`.
So do the seeders, config writers and rig methods the other farm files declare:
`writeProxyModule` from `farmmodules_integration_linux_test.go`,
`peerLink`'s `approve`, `setKeys`, `callOn`, `writeHoldingFixture`, `startFarm` and `setPolicy` from `farmpeerlink_integration_linux_test.go`,
`farmRig.onFarm` and `farmRig.makeUnreadable` from `farmattempt_integration_linux_test.go`, `farmRig.awaitProvisioned` from `farmdotnet_integration_linux_test.go`
and `sshPairing` from `pair_integration_linux_test.go`.
`runAttemptRows`, which declares the farm-attempt table, and `farmRig.runFallbackCase`, the row body of the fallback table, stay in their files:
each holds its table's assertions, so it is no rig helper.
The `peerLink` steps that assert where a run went, and `dotnetFarmRig.farmRunOf`, which checks a call's records, stay for the same reason.
`farm_integration_linux_test.go` keeps `TestFarmListenAuthenticatesTheFarm` alone.
A test that calls `hubforge.CopyHub` or `gitkit` inline declares no builder, so those calls stay where they are.

`scenarioHub.requireFree` and `detachRig.requireFree` hold the same check: every slot of the pool ends up free and no wait record is left.
That body becomes `requireSlotsFree` in the rig, and each method calls it with its pool and wait directory (`f.waitDir`, `gateslot.WaitDir(r.anchor)`).
`scopesHub.requireFree` checks the slots alone and stays as it is.
`withSharedBuild` and `scopesSharedBuild` stay two functions: they set different tiers, a different build directory and env, and only the second clears tier1's covers.

Moving members between files of one package changes no glyph, no caller and no test count:
the `Run` calls inside `scopesHub.step` and `detachRig.step` count once each, where they are declared.
No `tier0` test calls a rig helper that starts git, a hub or `lym`; review checks it, since the `tier0` purity scan in `cmd/lym/tierpurity_test.go` does not read a support file.
No production file changes.

**ImpactSummary:** Test-only relocation inside `internal/gatecli`; two methods delegate to one new helper, every caller keeps its call.

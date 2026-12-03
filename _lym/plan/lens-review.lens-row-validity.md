```yaml
lens: row-validity
outcome: reported
```

Row-validity review of the plan's test rows and new tests.

1. **MEDIUM**, Card 22, `TestForwarding` row: the row cannot call `forwardingOnIn`. The function is unexported, and `TestForwarding` lives in the external package `slackengine_test` (`internal/slackengine/files_test.go:23`, package `slackengine_test`). The card adds no `export_test.go` member for it. Fix: export it through `internal/slackengine/export_test.go`, listed on the card, or test it inside the package.

2. **MEDIUM**, Card 23, `TestEnsureRelay` row: the row does not reach the inside branch.
   - `TestEnsureRelay` (`internal/slackengine/relay_test.go:1228`, package `slackengine_test`) drives `e.starter.Ensure` through `newEnsureHarness`. It never calls the package function `EnsureRelay`, where the card puts the branch.
   - The "inside seam" and the "recording stand-in for the verb" are not declared as fields or helpers on the card.
   - Fix: put the inside check and the verb caller on the starter as seam fields, and list `newEnsureHarness` and the export seam on the card.

3. **MEDIUM**, Card 18, `TestProcScopeHoldsProcess` rows for `OutsideAreaHub`: the rows cannot produce the states they name.
   - The test runs `t.Parallel()` over recorded trees of pids 100 and 200 (`internal/areaengine/inside_test.go:122-146`).
   - `OutsideAreaHub` calls `Self`, which reads `os.Getpid()` under `p.Root`. That pid is not in the recorded tree, so the call errors and "inside its own area" or "inside another area" is never reached.
   - It also reads the area file through `AreaFile`, the real config directory, which needs `t.Setenv`. A parallel test cannot call it.
   - Fix: pass the caller's area key and whether the area file exists as inputs, so the decision is pure, and test that.

4. **MEDIUM**, Card 18, `TestArea` spawn-site subtest: neither spawn-site refusal is reached.
   - From a host shell, `lym creel inbox` and a dobby start for the area hub are refused first by card 17's `RootCheck`, because the cwd is under an area hub. They never reach `creelcli#spawnDaemon` or `hubgeom#DobbyStart`.
   - The card's own named input, "a creel client in another hub posting to it", spawns nothing for that hub.
   - No row reaches either refusal, and the plan names no input that could.

5. **MEDIUM**, cards 1, 19, 20, 21, 23 and 24, nil seams defaulting to the real inside test: existing tier0 tests start depending on where the gate runs.
   - Once the area is on, agents run gates from a pane of the area hub. There the existing rows take the inside branch and fail.
   - `TestLand_DeployWaitsForThePush` expects `"deploy"` in `wantCalls` (`internal/battenshed/land_test.go:381-398`), but `LandDeps.InsideArea` nil skips the deploy.
   - `TestResolveToken_Chain`'s `GH_TOKEN` and `gh` rows would read the area token file instead (`internal/githubclient#runGHAuthToken`, `token.go:62`).
   - The existing Claude and Codex launch rows would get area directories.
   - Fix: each card pins its seam to "outside" in the existing fixtures (`landFixture`, the `Claude`/`Codex` test receivers, `areaTokenFile` in the token test).

6. **LOW**, Card 17, `TestStart_StartsOnlyWhatThisMachineOwns` row: the fixture cannot express the row.
   - `hubFixture` (`internal/machinecli/start_test.go:297`) has no `Area` field, and entries reach `runStart` through the `liveHubEntries` deps seam (`internal/machinecli/cli.go:61`).
   - The `IsAreaHub` fallback reads the real registry and area file, so the row needs a deps seam for it too.
   - The card lists neither the fixture change nor a seam.

7. **LOW**, Card 22, `TestSlackGeometry` rows: the registry-shortname half needs an area-registry entry the card doesn't plan for.
   - The area-file half is reachable, since the test is non-parallel and calls `Setenv` (`internal/hubgeom/hubgeom_test.go:499-504`).
   - The registry half needs an entry written through `hubregistry#Records.RecordArea` under the test's state directory. The card lists no such use, and no row asserts the shortname came from the registry rather than Bolt.

8. **LOW**, Card 12, `TestAreaCLI` test economy: its tier1 `write`-row subtests (`~`, `/tmp`, `~/.gitconfig`, another hub's root) repeat `TestCheckWrites`' tier0 rows. One tier1 row is enough to show that `start` wires `CheckWrites`.

9. **LOW**, Card 9, `TestAreaCapper`: the "release follows the cap" check is weak. Asserting that `/proc/<pid>/cmdline` is still the shell at `CapMemory` time can still pass when the release comes before the cap, if the exec simply hasn't happened yet. A child that reports its own cgroup after exec would fail deterministically when the order is wrong.

Calls made:
- Grepped the package clauses of the extended tests: my context didn't have the test packages, which decide whether unexported seams are reachable.
- Read slackengine's test listing and the `TestEnsureRelay` and `TestForwarding` heads: needed to see the harness and the external package.
- Read the `TestProcScopeHoldsProcess`, `TestStart_StartsOnlyWhatThisMachineOwns` and `TestSlackGeometry` heads: needed their fixture shapes and parallelism.
- Read the `TestEnd` and `TestLand_DeployWaitsForThePush` tables and the deploy-branch code: needed the existing rows' expectations.
- Grepped `TestResolveToken_Chain`'s seams and the Land notice capture: needed the token seam's form and whether notices are recorded.

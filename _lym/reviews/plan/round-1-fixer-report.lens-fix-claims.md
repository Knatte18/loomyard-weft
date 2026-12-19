```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims this fix added or rewrote against the code at HEAD (lens fix-claims).

1. **MEDIUM. `01-gatecli-rig.md`, rig paragraph: "So do the seeders, config writers and rig methods the other farm files declare: …"**
   - The sentence presents its list as complete, but it is not.
   - `farmpeerlink_integration_linux_test.go` still declares `peerLink.approve` (line 82, rewrites the sender's record), `peerLink.setPolicy` (246, writes the server policy), `peerLink.writeHoldingFixture` (191, seeds a module), `peerLink.callOn` (105, runs a gate call) and `peerLink.startFarm` (229).
   - `dotnetFarmRig.farmRunOf` (`farmdotnet_integration_linux_test.go:180`) is a rig method that stays behind while its type moves.
   - None of these is moved or given a reason to stay, so D3's "no other test file declares a hub seeder, config writer or step runner" (F3's premise) is still unmet. Either move them or say why each stays.

2. **MEDIUM. `00-overview.md`, "test lines only fall": "7 at most -15"**
   - Card 7 cannot meet this ceiling.
   - Card 7 only removes the two cases `ATestThatFailsOnTheBaseExitsZeroNamingIt` and `ATestThatPassesOnTheBaseExitsWithTheGreenCode`.
   - They span `redfirst_integration_test.go:190-203`, 14 lines. The next case starts at 204.
   - The same decision forbids meeting a ceiling by dropping anything else. A ceiling of -10 would hold.

3. **LOW. `01-gatecli-rig.md`: "`runAttemptRows` and `farmRig.runFallbackCase` stay in their files: each is the row body of one table"**
   - `runAttemptRows` is not a row body. It declares the table itself (`farmattempt_integration_linux_test.go:200-403`) and is called from `TestFarmLeaseFlowsOnOneLiveFarm` (`farmrun_integration_linux_test.go:815`).
   - `runFallbackCase` is the row body of the fallback table, run by two tests (`farmroute_integration_linux_test.go:353`, `farmrun_integration_linux_test.go:809,819`).

4. **LOW. `00-overview.md`, "one Compute table test": "The `TestCompute_*` tests that drive `Compute` become one table, `TestCompute`"**
   - Two `TestCompute_*` tests that drive `Compute` go to `TestReportReads` instead: the batten-status reads (`runs_test.go:315`) and the board reads (`landings_test.go:549`).
   - Card 13 says so correctly. The overview sentence should except the read-count tests rather than claim all of them.

These claims held:
- **Test counts:** `gatecli` cards 4, 5, 8, 9, 10 and 11, `reportengine`'s fall of 25, and `gatecore`'s rise of 2.
- **Line totals:** 25301 and 6294, and the ceilings sum to a net fall for `gatecli` and zero for `reportengine`.
- **Card 2:** the `tiers.go` sentence about the empty-share rule.
- **Card 8:** the Windows-skip reason.
- **Card 5:** the `boundary` row shape.
- **Card 14:** its -30 ceiling, which has about 40 lines of removals available.

I did not measure the ceilings for cards 1, 6, 8, 10, 12 and 13.

Tool calls (3); I created no throwaway repository:
- **Farm helper methods, `tiers.go`/`scope.go` empty-share lines:** my context lacked the method list and those code lines.
- **Scope-flow steps and `TestGateRedFirst` cases:** my context lacked their line positions, needed to check the ceilings.
- **`TestRenderTimingMarkdown` and the timing row position:** my context lacked those lines, needed to check card 14's ceiling.

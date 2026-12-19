```yaml
lens: forced-edits
outcome: reported
```

Forced-edits lens: what each card's change forces outside the members it names, and whether its glyphs and handles are sound.

**Findings**

1. **MEDIUM, D3 / card 2 (`02-gatecli-rig.md`): the rig covers only part of the set D3 names.**
   D3's review criterion says no other test file declares a hub seeder, config writer or step runner. After card 2, these stay in their own files, and no card moves them or gives a reason for keeping them:
   - `newDotnetFarmRig` (`farmdotnet_integration_linux_test.go:202`)
   - `pythonCallFixture` and `pythonCallConfig` (`redfirstpython_integration_test.go:42-74`)
   - `typescriptCallFixture` (`redfirsttypescript_integration_test.go:46`)
   - `writeDotnetFixture` and `runDotnetProbe` (`dotnetfixture_integration_test.go:97,287`)
   - `runInDir` and `runPytest` (`junit_integration_test.go:313,319`)
   - `runTierShell` and `runBuildShell` (`tierrun_memorycap_linux_test.go:204,213`)
   - `verifyCard` (`cardverify_integration_test.go`)
   - `strayRequest` and `strayRun` (`strayfiles_integration_test.go`)
   - `writeFixtureFile` (`redfirstdotnet_test.go:352`)

   The inline hub and repo seeding also stays:
   - `hubforge.CopyHub` at `budget_integration_test.go:39`, `failurereport_integration_test.go:34` and `farmroute_integration_linux_test.go:346`
   - `git init` at `green_integration_test.go:27,44` and `cardverify_integration_test.go:33`

   Card 2 should either move each one into `rig_test.go` (or the Linux farm rig file) or state why it is not a hub seeder, config writer or step runner.

2. **MEDIUM, card 6: deleting `TestRunTierEndsAVSTestSummaryWithItsInvocation` leaves `runTier`'s invocation wiring untested.**
   The test drives `runTier` end to end (`tierrun_test.go:862-884`, the `runTier(...)` call at line 876): a VSTest command whose first invocation prints `Total tests: 1` and whose second prints `Passed: 1`.
   The rows card 6 moves into `TestCounters` call `startInvocation` and `replaceInvocation` on a `vstestCounter` directly. So they cannot fail if `runTier` stops opening a new invocation per run.
   The redundancy report's "covering" list measures coverage blocks, not this assertion. Card 6 should keep one `runTier` row, for example in `TestRunTierNoTestNotice` or `TestRunTierReadsTheJUnitFile`, or say which kept test fails when that call goes.

3. **LOW, cards 11 and 14: their `**Create:**` targets already exist.**
   `.scratch/test-redundancy-test-cut-gate-report.md` and `.scratch/test-redundancy-reportengine.md` were written at plan time. Neither card says the run overwrites them.
   Their Intents also cite "the run at plan time", but nothing ties those figures to the file the card's own run writes. Each Intent should say the run rewrites the file, and that the card's judgement uses the new file.

**Checked with no defect**
- Every existing glyph the cards list resolves `found` in `lym quarry`. That covers the Move, Edit, Delete and Uses glyphs of cards 2, 3, 5, 6, 9, 10, 11 and 12 that I passed.
- The `Create` handle packages match the package clauses: `internal/gatecore_test` for the gatecore tests, `gatecli` and `reportengine` for the others.
- The callers of `landedRun` and `landedRunWith` (`timing_test.go`, `cost_test.go:79,492,497`, `weeks_test.go:155`) all sit in members card 12 lists.
- Only these deleted tests are named outside their own declarations:
  - the `//testtiming:keep` reason at `landings_test.go:576`, which card 13 covers;
  - `docs/research/finalize-webster-gate-time.md:123`, a measurement report that D8 exempts.
- `linesOf` keeps other callers after card 11 (`tierrun_spawn_test.go:176-370`).
- The `farmssh.go:148` refusal holds the substring card 10 wants for `alice`.
- No `//lym:seam` marker sits on a test that a card deletes.

**Tool calls**
1. Grepped the repository for each deleted test or helper name and for `landedRun`/`linesOf` callers: needed to find references outside the cards.
2. Grepped the `landedRun` callers in reportengine, the `linesOf` callers, the refusal text of the SSH-user check, `keyName` and gatecore's `doc.go`: needed for card 12's caller set and card 10's want.
3. Grepped the `//lym:seam` markers, the doc mentions of the moved share rules, and the body of `TestRunTierEndsAVSTestSummaryWithItsInvocation`; also ran a `lym quarry resolve` batch whose jq filter failed: needed to check seam and doc forced edits and what card 6 deletes.
4. Ran `lym quarry resolve` on a sample: needed to learn its output shape for the batch check.
5. Ran `lym quarry resolve` on every listed existing glyph, and grepped `requireFree`/`waitDir`: needed to check glyph spellings and card 2's `requireSlotsFree` claim.

```yaml
lens: row-validity
outcome: reported
```

Row-validity lens: whether each planned test row reaches the branch it claims, fails when the code is wrong, and is admitted by the test-economy rule.

**Findings**

1. **MEDIUM** — Card 7, `TestPrepare_ExpandsHomeInWritableRoots`: the new confined Prepare cannot pass with a want that only appends the cache root.
   - Setting `dirs.Board` also turns on creel delivery (`internal/shuttleengine/codexengine/codexengine.go:285-287`).
   - It also changes what `StandingPassages(c.dirs.Board, …)` returns (`:201`) and makes `LoadLaunchGuards(c.dirs)` read that Bolt's gate config (`:183`).
   - So the launch line differs in its hooks and developer instructions, not only in `writableRoots`.
   - The test builds its engine through `newEngine(anchor)` (`prepare_test.go:289`), which takes no Board. The card lists no helper change for that.
   - Fix: build the engine with a Board through a listed helper, and compare the roots alone or build the want with that board's `creelDelivery` and passages. The third Prepare (confined, directory absent) has the same problem.

2. **MEDIUM** — Card 4, untented TypeScript criterion (D5 acceptance): `SwitchOffStartsOutsideAnInstalledTenter` cannot fail if tent settings leaked into an untented start.
   - The row runs with `fastConfig`, which has no hub and no language row (`internal/shuttleengine/tenter_test.go:185`).
   - No tent setting and no TypeScript session setting is in play, so the row checks neither "no tent value" nor "`npm_config_cache=~/.npm/agent-sessions` kept".
   - The card's claim that it "already pins it" is not true for this input.

3. **MEDIUM** — Card 2, `TestForAgent` row `AnAgentCacheThatIsALinkIsRefused`: the table loop calls `ForAgentUnder` once per row (`internal/tenting/tenting_test.go:461`).
   - The row needs a first start, then a link swap, then a second start.
   - The card names no column or hook that does this.
   - Alternative: stage the link before the single call, but that needs the per-hub name, which brings back finding 4.

4. **LOW** — Card 2 (`TestForAgent` stand `"agent_cache"`, `FillsAndCreatesTheHubsAgentCache`) and card 7 (`tenting.AgentCacheDir` as the want): both expected values come from the code under test.
   - The `agent_cache` stand resolves to "the one directory the walk finds", so the row cannot fail on a wrong per-hub name.
   - Neither test pins `<home>/.cache/lym-agent/<Hash8 of hub dir>` against a value built independently of `AgentCacheDir`.
   - The two-hub check catches only "same directory for both hubs".

5. **LOW** — Card 3, `ALayerMissingSinceTheApprovalStartsNoSession`: the card gives only the line text, not `errors.Join(tenting.ErrRefused, …)` as it does for the sibling row.
   - A plain error skips `checkStart`'s `errors.Is(err, tenting.ErrRefused)` branch (`internal/shuttleengine/tenter.go:211`).
   - It then gets the "make the lym binary runnable" text, so the row's `tenter approve` and `shuttle.tenting` asserts fail.
   - The card should spell the `Join`.

6. **LOW** — Card 6, `TestConfinement_CheckProbesReads` addition: it adds little beyond the new `ANodeInstallsNpmConfigRefusesTheLaunch` row.
   - That row reaches `NodeConfigFiles` and the probe of the npmrc file through `checkStart`, and asserts the refusal names the file (the `TestCheckStart_RefusesATentThatCanReadCredentials` table, `internal/shuttleengine/tentcredentials_test.go:61`).
   - The addition's read of plainly readable files repeats the existing `openFile` assertion (`internal/tenting/probe_test.go:274`).
   - What it pins of its own is the listing done by `NodeConfigFiles`. The acceptance criterion names this test, so this is LOW.

**Rows that reach their branch and fail if the code is wrong**
- Card 1: the five `TestParse_RefusesAMalformedTable` rows and the `wantTent` column.
- Card 2: `APolicyWithoutTheAgentCacheFailsAsAnOlderPolicy`, and the `TestRunner_StartsSessionsInTenter` and `TestTentAccount` placeholder words. The fixture runner's seams come from `quietTentSockets` (`internal/shuttleengine/fixture_test.go:164`), so filling a nil home there keeps the real home out.
- Card 3: `ARequiredLayerMissingStartsNoSession` and `AnOldPolicyCopyStartsNoSession` (the error arrives before the check).
- Card 4: `DropsAnEntryATentSettingSets`, the `TestCodeRunConfinement` env want (seams are built per row at `internal/shuttleengine/tenter_test.go:471`), and the nested `TMPDIR`/`GOCACHE` assertion.
- Card 5: the `linkedPath` rows and `WritesALiteralPathInPlaceOfTheShells`.
- Card 6: `ANodeInstallsNpmConfigRefusesTheLaunch`.

**Not checked:** whether a gate config holding only `gate.scoper` loads through `gateslot.LoadConfig` with `Dirs{Board}`.

**Tool calls**
1. `internal/shuttleengine/fixture_test.go` `newFixture`/`quietTentSockets`: to learn whether the fixture runner's seams pass through `quietTentSockets`.
2. `TestCheckStart_RefusesATentThatCanReadCredentials` and `accountrelaunch_test.go:540-600`: card 6's row lands in that test, and I needed to see the account-relaunch test's staged policy.
3. `gateslot` `LoadConfig`/`ConfigFiles` and the importers of `internal/tenting`: to check card 4's gate load and import-cycle claim.
4. The internal imports of `gateslot` and `configengine`: to finish the cycle check.
5. `TestPrepare_ExpandsHomeInWritableRoots` and `TestShipped_SessionSettingsOfEachRow`: to see the Codex engine fixture and the langtable test shape that cards 7 and 1 extend.

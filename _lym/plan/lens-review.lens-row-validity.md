```yaml
lens: row-validity
outcome: reported
```

Row-validity review of the planned test rows: 2 BLOCKING, 3 MEDIUM, 5 LOW.

1. **BLOCKING — Card 5, `TestConfigOverRealHub` seed row.** The row seeds the Bolt beam.yaml with the refused override `queue-move@full: lym`, and the card never says the file is restored. `TestConfigOverRealHub` runs its later subtests on the same hub `h`. Those subtests write beam from the prime and from the task pair: "a beam window_placement set is refused in a task worktree and written in the prime" (`internal/configcli/configcli_integration_test.go:~212-240`), and card 11's two worktree-layer rows. After each write, `CheckLoad` runs card 5's new `checkAutonomyCell` over the stacked layers, so every later beam write is refused because of the seed. The prime row of that subtest expects success and would fail. Fix: the row restores the Bolt file in `t.Cleanup`, or seeds a hub copy of its own.

2. **BLOCKING — Card 6, `TestLookupAutonomyCells` helpers.** The card names `internal/dobbyengine#buildChain` under **Uses**, but `buildChain` cannot build the places the test needs:
   - `placeSpec` (`internal/dobbyengine/tasksetting_test.go:335-348`) has no field for the new `TaskSettingPlace.Beam`, and `buildChain` (`:351-365`) sets no `Beam`.
   - Neither has a `Board`, so the test cannot make a prime place that reads a Bolt file.

   Without those, the beam rows and the Bolt-file rows can never reach the lookup's branches. Fix: list `internal/dobbyengine#buildChain` and `internal/dobbyengine#placeSpec` under **Edit**, with fields for the beam marker and the prime's Board dir.

3. **MEDIUM — Card 5, the guard rows' checked file.** `guardRows` always checks `configengine.ConfigFile(boardDir, row.module)` when no layer is given (`configcli_integration_test.go:~185`). A no-layer `lym config beam --set` from the prime writes the beam module's worktree layer, while D8 says a write to the Bolt file goes through the default layer. So "the Bolt beam.yaml is unchanged" holds even if the refusal broke and the write landed in the prime's worktree file; only the exit code catches it. Fix: name the layer the row writes (`--layer default`) and check that layer's file.

4. **MEDIUM — Card 11, picking the checked file.** The card says "the test's loop picks the worktree file as the checked file for a worktree-layer row". Today the loop branches only on the machine layer (`configcli_integration_test.go:~186-190`), and the card does not describe the new branch or which pair's file it picks. Without it, the refused row checks the Bolt file, which is unchanged whether or not the guard fired. The allowed row would also fail its `wantWritten` check against the Bolt file. Fix: state the worktree-layer branch, `configengine.ConfigFile(<cwd's anchor>, "beam")`.

5. **MEDIUM — Card 12, `TestAutonomyView_CarriesTheResolvedCells` and the JSON.** The test checks the struct `autonomyViewOf` returns, never the JSON. A wrong or missing json tag on `autonomyCellView` (`row`, `level`, `verdict`, `shipped`, `source`, `unread_place`) or on `refused`/`unread_places` would pass. D11's criterion asks for "A tier0 test of `lym beam autonomy`'s JSON". Fix: `json.Marshal` the view and assert the keys and values.

6. **LOW — Card 7 contradicts itself.** It says "No test widens here", yet the same card adds a row to `TestAutonomy` (tier1) for an override in the Bolt file. Separately, `RoundHeld` now holds over an unread level, a behavior change the card states, and no row in `TestRoundHeld` (`internal/arbiterstop/heldround_test.go:21-31`) or card 8's rows reaches it.

7. **LOW — Card 3, `TestBouncer_AutoAccept` fields.** The new row wants "the record marked at the hard cap". The row struct has only `wantUnreadable`, `wantLiveRed` and `wantAwaitsOperator` (`bouncer_escalation_test.go:~494-497`), and the card names no `wantAtHardCap` field. It also does not say what the existing hard-cap row (`:524`) sets for the two new hooks and for `atHardCap`.

8. **LOW — Card 8, `TestGoDriver_HandBackClassOfAStop` new row.** The row "at full with no override hands the stop to the arbiter path" uses `awaitsOperatorArbiter()` with no override, so `acceptHeld` is false and the mark is not read. That gives the same outcome as the existing row "below full autonomy such an escalation keeps its cause's class" (`internal/sheddriver/stopidentity_test.go:363`). The card should assert that row's wanted class rather than "the arbiter path", which the row struct (`:392`) has no field for.

9. **LOW — Card 6, the `ValidateLocal` bullet repeats a rule.** `configengine.ValidateLocal(ConfigSpec(), …)` (`internal/configengine/layers.go:361`) refusing a Guard key pins `configengine`'s category rule, which that package already covers. What the plan relies on is only that the beam spec classifies the key Guard. Fix: drop the bullet, or assert `ConfigSpec().Categories[beamsetting.AutonomyCellsKey] == CategoryGuard` in card 5.

10. **LOW — Card 9, a second tree walk.** `TestActionRows_DeclareTheirEnforcement` walks the same tree as `TestAutonomyLevels_ComparedOnlyInStopclass` (`internal/stopclass/levelscan_enforcement_test.go:197`) and adds about 2.5 s. One `scankit.Walk` could collect both the level comparisons and the `stopclass.<Identifier>` selectors as subtests of one scan.

Tool calls:
- Read `internal/configcli/configcli_integration_test.go:140-240`: the `guardRows` loop and checked-file logic were not in context.
- Grepped `internal/sheddriver/stopidentity_test.go` rows, the `ValidateLocal` signature, `t.Parallel` and the reader install in `boardrefresh_integration_test.go`, and read `TestRoundHeld`: those rows and helpers were not in context.
- Read `placeSpec` and `buildChain` in `internal/dobbyengine/tasksetting_test.go`, and grepped `circling.go` for config loads: the helper's fields and the circling loads were not in context.

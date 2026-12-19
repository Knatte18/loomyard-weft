# Card 15 — codex-rig

**Edit:**
- `internal/shuttleengine/codexengine#nudgeBase`
- `internal/shuttleengine/codexengine#fixtureNested`
- `internal/shuttleengine/codexengine#fixtureCall`
- `internal/shuttleengine/codexengine#cell`
- `internal/shuttleengine/codexengine#mustLine`
- `internal/shuttleengine/codexengine#cellCallID`
- `internal/shuttleengine/codexengine#nestedItemID`
- `internal/shuttleengine/codexengine#itemLine`
- `internal/shuttleengine/codexengine#rolloutFixture`
- `internal/shuttleengine/codexengine#stampLine`
- `internal/shuttleengine/codexengine#sampleRefuseRaw`
- `internal/shuttleengine/codexengine#rowNames`
- `internal/shuttleengine/codexengine#runHook`
- `internal/shuttleengine/codexengine#writeExecutable`
- `internal/shuttleengine/codexengine#readText`
- `internal/shuttleengine/codexengine#manifestItemsOf`
- `internal/shuttleengine/codexengine#shellRowNames`
- `internal/shuttleengine/codexengine#wantInstructionsHead`
- `internal/shuttleengine/codexengine#autonomousHooks`
- `internal/shuttleengine/codexengine#readRecord`
- `internal/shuttleengine/codexengine#rolloutLine`
- `internal/shuttleengine/codexengine#tokenCountLine`
- `internal/shuttleengine/codexengine#writeRollout`
- `internal/shuttleengine/codexengine#writeSkill`
- `internal/shuttleengine/codexengine#skillBody`
- `internal/shuttleengine/codexengine#skillEngine`
- `internal/shuttleengine/codexengine#rolloutUserItem`
- `internal/shuttleengine/codexengine#rolloutUserEvent`
- `internal/shuttleengine/codexengine#rolloutToolCall`
- `internal/shuttleengine/codexengine#rolloutExecCall`
- `internal/shuttleengine/codexengine#rolloutScriptCall`
- `internal/shuttleengine/codexengine#rolloutStringOutput`
- `internal/shuttleengine/codexengine#rolloutBlocksOutput`
- `internal/shuttleengine/codexengine#totalCountLine`
- `internal/shuttleengine/codexengine#fakeUserSetupSource`

**Intent:**
Make `internal/shuttleengine/codexengine/fixture_test.go` `codexengine`'s one rig (D4): move into it the test helpers, helper types and helper vars now scattered over the package's other `_test.go` files, listed above.
`lym quarry glyphs --text internal/shuttleengine/codexengine` filtered for non-`Test` functions, types and vars in `*_test.go` files other than `fixture_test.go` and `testmain_test.go` is the search that found them.
`New` stays in `new_test.go`, whose one member it is, and the pane captures and payload constants stay beside the one test file that reads each.
A move changes no name, so no caller changes.

Bound: the rig adds no new kind of stand-in; `fakeUserSetupSource` stays the standing fake the inventory lists until its sweep.

**ImpactSummary:** Test-only: thirty-five helpers move into `fixture_test.go` within one package, names unchanged, no caller or production file changes.

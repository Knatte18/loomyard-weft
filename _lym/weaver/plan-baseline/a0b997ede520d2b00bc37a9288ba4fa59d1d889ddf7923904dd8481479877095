# Card 1 — root-rig

**Create:**
- `plan:internal/shuttleengine#bareEngine` -> `type bareEngine struct`

**Edit:**
- `internal/shuttleengine#noInputBoxStep`
- `internal/shuttleengine#inputBoxAnswer`
- `internal/shuttleengine#deathScript`
- `internal/shuttleengine#deathStep`
- `internal/shuttleengine#scriptedReplyProbe`
- `internal/shuttleengine#switchFakeEngine`
- `internal/shuttleengine#roomEngine`
- `internal/shuttleengine#switchAccountEngine`
- `internal/shuttleengine#activityEngine`
- `internal/shuttleengine#signalActivityEngine`
- `internal/shuttleengine#failingPartEngine`
- `internal/shuttleengine#forkReaderEngine`
- `internal/shuttleengine#instructionEngine`
- `internal/shuttleengine#resumingInstructionEngine`
- `internal/shuttleengine#dispatchEngine`
- `internal/shuttleengine#resumableFakeEngine`
- `internal/shuttleengine#signalingFakeEngine`
- `internal/shuttleengine#backgroundWakeEngine`
- `internal/shuttleengine#dirCreatingOpenerEngine`
- `internal/shuttleengine#remoteControlReadingEngine`
- `internal/shuttleengine#remoteControlPasteEngine`
- `internal/shuttleengine#supportingEngine`
- `internal/shuttleengine#holderFakeEngine`
- `internal/shuttleengine#scriptedIdleEngine`
- `internal/shuttleengine#inputBoxEngine`
- `internal/shuttleengine#clearableBoxEngine`
- `internal/shuttleengine#cyclerEngine`
- `internal/shuttleengine#slashPasteEngine`
- `internal/shuttleengine#parserlessPasteEngine`
- `internal/shuttleengine#clearlessPasteEngine`
- `internal/shuttleengine#readEngine`
- `internal/shuttleengine#undismissableEngine`
- `internal/shuttleengine#twoKeyEngine`
- `internal/shuttleengine#startupCheckEngine`
- `internal/shuttleengine#startSendEngine`
- `internal/shuttleengine#startPasteEngine`
- `internal/shuttleengine#styledStartSendEngine`
- `internal/shuttleengine#tentAccountsEngine`
- `internal/shuttleengine#scriptedTentAccounts`
- `internal/shuttleengine#limitWaitEngine`
- `internal/shuttleengine#limitReadingEngine`
- `internal/shuttleengine#usageEngine`
- `internal/shuttleengine#waitingEngine`
- `internal/shuttleengine#relaunchReed`
- `internal/shuttleengine#reactingReed`
- `internal/shuttleengine#echoReed`
- `internal/shuttleengine#turnStartReed`
- `internal/shuttleengine#activityReed`
- `internal/shuttleengine#framedReed`
- `internal/shuttleengine#typedPaneReed`
- `internal/shuttleengine#dialogReed`
- `internal/shuttleengine#swallowingReed`
- `internal/shuttleengine#busyPaneReed`
- `internal/shuttleengine#pasteLoadReed`
- `internal/shuttleengine#enterHookReed`
- `internal/shuttleengine#paneReed`
- `internal/shuttleengine#pasteLineReed`
- `internal/shuttleengine#flakyStatusReed`
- `internal/shuttleengine#keyTimesReed`
- `internal/shuttleengine#brokenRunRecordReed`
- `internal/shuttleengine#captureReed`
- `internal/shuttleengine#promptTurnStartReed`
- `internal/shuttleengine#pausingReed`
- `internal/shuttleengine#statusHookReed`
- `internal/shuttleengine#recordSeenReed`
- `internal/shuttleengine#stopReed`

**Uses:**
- `internal/shuttleengine#fakeReed`
- `internal/shuttleengine#fakeEngine`
- `internal/shuttleengine#newFixture`
- `internal/shuttleengine/doc.go`

**Intent:**
Make `internal/shuttleengine/fakes_test.go` and `internal/shuttleengine/fixture_test.go` the root package's one rig (D4), ahead of every flow and fold card of the package.

- Move the declaration of every fake engine, fake reed and pane wrapper type that a root test file other than those two declares into `fakes_test.go`, with its methods and constructor.
  The types listed above are that set; `lym quarry glyphs --text internal/shuttleengine` filtered for `type` lines in `*_test.go` files outside the two rig files is the search that found them, and re-running it after the card lists none of kind engine, reed or pane wrapper.
  The scripted pane and step types `noInputBoxStep`, `inputBoxAnswer`, `deathScript`, `deathStep` and `scriptedReplyProbe` script what a pane or probe answers, so they move too.
  `fakeBroker` in `brokered_test.go` stands in for the strand broker, no engine, reed or pane, and stays beside `TestRunner_Brokered`.
  A move changes no name and no behaviour, so no caller changes.
- Capabilities stay opt-in by type, since production detects each by a type assertion on the engine.
  A plain `fakeEngine` keeps `ForkAuditor`, `SetupScreenGuide` and `InterruptGuard`.
  The rig keeps one wrapper type per capability set that adds a capability, embedding `fakeEngine`.
- Add `bareEngine`, the hider: a struct that embeds only the `Engine` interface over a rig engine (the parent's recorded F1 decision).
  A test that needs the fork-audit, running-turn or setup-guide branch with the capability absent wraps its engine in it.
- `parserlessPasteEngine`, `clearlessPasteEngine` and `backgroundWakeEngine` take F1's shape too: each embeds `bareEngine`, so it hides every capability, and adds back the capabilities its set keeps, such as `TextPaster` and `InputBoxReader`, as methods that call the wrapped rig engine.
  No hider then embeds a capability interface.
- `fakeReed` and `fakeEngine` take scripted data through their fields and `newFixture`'s options; a moved wrapper that adds only scripted data folds into those fields in the package's cut card, once the deleted tests leave it few callers.

Bound: the rig adds no new kind of stand-in, no hand-written event language and no hand-drawn screen kind; the standing ones stay until the inventory's sweep.
No test is added or removed, so the tier0 run time does not change.

**ImpactSummary:** Test-only: about sixty-five type declarations move between root `_test.go` files of one package, names unchanged, so no caller or production file changes; one hider type is added and three hiders are reshaped over it.

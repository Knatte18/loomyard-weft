# Card 10 — claude-rig

**Create:**
- `internal/shuttleengine/claudeengine/lines_test.go`

**Edit:**
- `internal/shuttleengine/claudeengine#writeNudgeTranscript`
- `internal/shuttleengine/claudeengine#assistantLine`
- `internal/shuttleengine/claudeengine#idlessLine`
- `internal/shuttleengine/claudeengine#assistantBashLine`
- `internal/shuttleengine/claudeengine#titleLine`
- `internal/shuttleengine/claudeengine#nestedToolUse`
- `internal/shuttleengine/claudeengine#writeSessionTranscript`
- `internal/shuttleengine/claudeengine#writeForkTranscript`
- `internal/shuttleengine/claudeengine#writeNestedLayout`
- `internal/shuttleengine/claudeengine#writeParentTranscript`
- `internal/shuttleengine/claudeengine#writeSpawnBoundaryFixture`
- `internal/shuttleengine/claudeengine#writeTranscript`
- `internal/shuttleengine/claudeengine#writeBgTranscript`
- `internal/shuttleengine/claudeengine#signalStamp`
- `internal/shuttleengine/claudeengine#signalPayload`
- `internal/shuttleengine/claudeengine#stopLine`
- `internal/shuttleengine/claudeengine#stopEventFor`
- `internal/shuttleengine/claudeengine#paddedPayload`
- `internal/shuttleengine/claudeengine#readPaneFixture`

**Intent:**
Make one file hold `claudeengine`'s transcript, hook-payload and pane line builders (D4).

`internal/shuttleengine/claudeengine/lines_test.go` is a support file, `untagged`: it holds no test function and names no tier.
Move into it the builders listed above, found by `lym quarry glyphs --text internal/shuttleengine/claudeengine` filtered for functions in `*_test.go` files that build a transcript line, a hook payload or an events line, or read a pane fixture.
A move changes no name, so no caller changes.
`appendEventsLine` and `promptTurnStartLine` stay in `corpus_test.go`, since that file is the external package `claudeengine_test` and cannot share the internal package's helpers.
Two builders that write the same shape, such as `writeTranscript` and `writeBgTranscript`, fold into one in the package's cut card, once its deletions leave their callers.

Bound: the file adds no new kind of stand-in and no hand-written event language; the builders write the shapes the tests already write.

**ImpactSummary:** Test-only: nineteen helpers move between `claudeengine` `_test.go` files, names unchanged, no caller or production file changes.

The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/gatefixer/fixture_test.go:4: wrapped break: // The usage-limit fixture reads its fixer's events, signals and transcript through the real Claude engine,
internal/gatefixer/fixture_test.go:131: line length: // newLimitFixture returns a fixture whose engine reads events, session signals, activity and usage limits through the real Claude engine.
internal/gatefixer/fixture_test.go:135: line length: // The runner's clock stands at recordedLimitAt, before the recorded reset, so no hold reaches the reset and sends the turn again.
internal/gatefixer/fixture_test.go:155: line length: // claudeReadingEngine is the shuttlefake engine with the real Claude engine's session-signal, activity and usage-limit readings and account switch.
internal/gatefixer/fixture_test.go:178: line length: // Its events hold one Stop, one UserPromptSubmit and the StopFailure of the limited turn end, each naming the case's transcript.
internal/gatefixer/testmain_test.go:1: line length: // testmain_test.go runs the package's tests under tmuxkit.Main, with HOME at a home of its own that holds one Claude login.
internal/gatefixer/testmain_test.go:16: line length: // The real Claude engine's account switch then reads the home's account whatever accounts the machine running the tests registers.
internal/shuttleengine/claudeengine/corpus_test.go:48: line length: // corpusUsageLimit is a turn end the usage limit ended: its events line, counted from 1, the limit's text and its reset in RFC 3339.
internal/shuttleengine/claudeengine/corpus_test.go:385: wrapped break: // TurnEndUsageLimited must report the limit,
internal/shuttleengine/claudeengine/doc.go:456: wrapped break: // transcript.jsonl, events.jsonl and case.yaml, which gives the reading each turn end must get,
internal/testkit/accountkit/accountkit.go:36: wrapped break: // tmuxkit.Main points the per-user state directory at that run directory,

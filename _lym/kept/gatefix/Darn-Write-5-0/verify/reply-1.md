Fixed `TestBuildSettings_MatchesGolden`: the web lookup hook added a `PreToolUse` entry to every settings document, and `internal/shuttleengine/claudeengine/testdata/settings-golden.json` was stale.
I regenerated it with the test's own `-update` flag and committed it as `fix: regenerate the settings golden for the web lookup hook`.
`lym gate test --gate darn-write` now passes: tier1 and the tier0 guard run with no failures.
Nothing left unfixed.

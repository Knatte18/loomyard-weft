verdict: fixed

## Parent changes

## Fixes

- d581b565c fixes `internal/gateslot` `TestLoadConfig/unknown_scoper`: the unknown-scoper error now lists `typescript`, which the typescript row adds as a scoper, so the expected message reads "want go, none, dotnet, python or typescript".
- 1f9792ec5 fixes `internal/shuttleengine/claudeengine` `TestBuildSettings_MatchesGolden`: the source-extension list the settings render from the language table now holds the typescript row's `ts|tsx|mts|cts`, so the golden's 112 occurrences of the list gain them; the deny notices were unchanged. Tier 2 over both packages passed: 1685 passed, 0 failed, 1 skipped.

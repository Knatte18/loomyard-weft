Both listed failures are fixed in one `fix:` commit.

- `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot/WindowsScript`
- `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot/WindowsScriptOfNoFarm`

Cause: the check for unfilled placeholders in `lymnet/peerengine/peerengine_test.go` matched the PowerShell block `{return}` of the host scripts.
Commit `3461c36fd` added both the check and the blocks it matched.
The check now ignores the literal `{return}`, recorded as a `Loosened-Check:` trailer.
No product code changed.

`lym gate test ./lymnet/peerengine` and `lym gate test --gate darn-write` report no failure, and `lym loom lint-comments` reports no finding.

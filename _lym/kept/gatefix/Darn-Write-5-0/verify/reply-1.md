Both listed failures are fixed: `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot`, subtests `WindowsScript` and `WindowsScriptOfNoFarm`.

The PowerShell block `{continue}` in `lymnet/peerengine/windowshost.go` had the form of an unfilled placeholder.
It is now `{continue;}`, as the script's `{break;}` blocks are written. The test is unchanged.

Committed as a `fix:` commit. `lym gate test --gate darn-write` then reported no failures. Nothing is left open.

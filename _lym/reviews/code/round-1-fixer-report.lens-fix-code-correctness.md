```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the code-correctness of the fix change set (commits dd0125739 and 83778d1cf).

no findings

Traced:
- **F1:** the added `Test-Running` guard returns before `wsl.exe -d` when the distribution has stopped. The changed test was seen to fail with that line removed.
- **F2:** the message renders as `%ProgramData%\lymfarm\farm.log`, and the rename to `HostScriptLog` has no leftover user.
- **F3:** with no private address, the throw is caught and logged by both callers, the farm's `Invoke-Logged` and the feed's `Write-NewFault`.
- **F4:** `Equal` takes each new exchange once, including after a clock set back, and a zero `At` still errors in `lastExchange` first.
- **F5 and F6:** the grown script and install command break no quoting. The farm script's line-length check ran in the passing gate.

Tool calls: one grep of `lymnet/peerengine/windowssetup.go` for how the host script is split into the three batch variables, which my context did not show.

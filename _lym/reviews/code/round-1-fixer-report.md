---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed first line of FeedWayForward's comment says how the Windows host is brought to serve the distribution again, but with ownUser true the function returns ways that use no Windows host (join over SSH, or install tailscale in the distribution). The line says instead: the way forward for a WSL distribution that gets nothing from its Windows host. The doc.go line is as proposed."
  - id: F8
    disposition: fixed
---

## Changes

- **F1** `lymnet/peerengine/windowshost.go`: `Update-LocalNetwork` checks `Test-Running` again directly before the `wsl.exe -d` call.
  `checkHostStartsNoWSLUnasked` now wants that check beside the call.
  Red-checked: with the new line removed, `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot` failed in `WindowsScript` and `WindowsScriptOfNoFarm`, each naming the missing text.
- **F2** `hostScriptLog` is now `HostScriptLog`, and the stale-exchange error of `lastExchange` names `%ProgramData%\lymfarm\farm.log`.
- **F3** `Update-LocalNetwork` throws when the host has no private IPv4 address.
- **F4** `HostNetwork.Listen` skips only an exchange whose time equals the last one taken; no test, as the finding asked.
- **F5** Restored the space before `-AllowStartIfOnBatteries`.
  PowerShell's reading of the line without it was not checked and does not matter to the fix.
- **F6** Corrected the comment on `SetupRecord.Farm` and the install message.
- **F7** Widened the comments on `FeedWayForward` in `discovery.go` and `doc.go`.
- **F8** The comment on `HostNetwork` no longer names `ExchangeWithHost`.
- **Self-check** Corrected the same stale claim on `RootSteps.Farm` in `lymnet/peerengine/setup.go`.

The host scripts were not run: the fixes to them rest on reading and on the tests of the rendered text.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: LOW, the doc of `RootSteps.Farm` still said the feed script only hands over the tailnet status and points the discovery port; fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings

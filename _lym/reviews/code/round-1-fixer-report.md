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
    reason: "The repeat check lives in the feed script's own Write-NewFault and compares with the last log line of the same step. In Write-Fault against the last line of the log, as proposed, two lasting faults would alternate and each add a line every minute, and the farm's steps would stop logging a repeated failure."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

None of the PowerShell has run; the tests check the rendered text only.

- F1: `internal/peercli/join_test.go` writes a revision 3 record where the case needs a script with no feed.
  Red-checked: with `statusFeedRevision` set to 3, `TestPeerJoin` failed on both rows.
- F2: `farmOnMode` opens the farm window on `$ready`, read after the SSH port step.
  The port check is now `Update-DiscoveryPort` in `hostFunctions`, called by both feeds.
  `doc.go`, `docs/gate-farm.md`, the comment on `farmOnMode` and `_lym/landing/summary.md` say the window waits for the SSH port alone.
  The ordered steps in `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot` also hold `$ready=-not $global:failed` before the discovery step.
  Red-checked: with `if($true){` in place of `if($ready){`, the `WindowsScript` subtest failed.
  The commit carries a `Loosened-Check` trailer for the changed gate.
- F3: removed the bullet on the tailnet address read in `PATTERN-daemon-wakeups.md` and extended the status feed bullet to the farm's round.
- F4: `Send-Status` and `Stop-Feeder` end the process tree with `taskkill.exe /T /F`, with no stderr redirect.
- F5: the window check stands inside the feed loop's `try`.
  It is written `{break;}`, because the test's placeholder check reads `{break}` as an unfilled placeholder.
- F6: the prompt after a failed shutdown says the farm gets no status and to double-click again.
- F7: `Write-Fault` moved to `hostFunctions`, and `feedHostScript` logs each step's error and exits 1.
  A fault that returns after a recovery is not logged again while it is still the last line of its step.
  `farmHostLog` is renamed `hostScriptLog`, and `docs/gate-farm.md` names the log for the task.
- F9: `PATTERN-peer-join.md` says a script on the host writes the status file.
- F10: the comment on `FeedsStatus` says the script set the feed up.

## Self-check

- fix-code-correctness, MEDIUM, the script test still passed when a feed no longer called the port check: fixed.
  The test now holds `try{Update-DiscoveryPort}` in the feed script and `finally{Update-DiscoveryPort}` in the farm's.
  Red-checked: with both calls removed, the `WindowsScript` and `WindowsScriptOfNoFarm` subtests failed.
- fix-proposal, LOW, the wake-up bullet said a round spawns one listing `wsl.exe`: fixed.
- fix-code-consistency, LOW, the same clause of the wake-up bullet: fixed, merged with the line above.
- fix-code-consistency, LOW, the comment on `farmHostScript` did not say the feed mode keeps the discovery port pointed: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings

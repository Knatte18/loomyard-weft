---
round: 1
focus:
  - "Nothing starts WSL unasked: in lymnet/peerengine/windowshost.go, list every wsl.exe call reachable from the feed task, the feed mode, the desktop shortcut and the setup script, and settle for each whether it can start a stopped or just shut-down distribution (time between Test-Running and the next wsl.exe -d, Stop-Feeder before wsl --shutdown, a hung or still running feeder or task)."
  - "The record asks that `wsl.exe --list --running` be checked to start no distribution before it is relied on: find what the diff, its commit messages or the docs show about that check, and whether Test-Running reads the list correctly, including its exit code and output when no distribution runs."
  - "The farm's switch logic in windowshost.go: is 'farm window process exists' a sound test of on and off in each state (window closed with X while WSL runs, a failed start that leaves WSL running with no window, a setup run while the farm is already on, a feeder from an earlier run), and do Get-Window and Stop-Feeder match only the processes they mean?"
  - "Start order and waits: farmOnMode against what the earlier logon task did (window, SSH port, discovery port). Settle whether each failure path, including a host where tailscale is installed but not connected, leaves a state the operator can recover from, and whether what is printed tells them how."
  - "Would the PowerShell and batch text run on Windows PowerShell 5.1: quoting, the single-line function and pipeline forms, the shortcut's run-as-administrator byte, the split of the script into lymscript1 and lymscript2 against cmd's length limits, and elevation when the shortcut or script runs for a different account than the signed-in user?"
  - "Upgrade path: on a machine that ran the revision 4 script, does lym name the Windows script as lacking so the old tasks actually get removed (setuprecord.go, WindowsSetupRevision, its readers), and does a failure of the removal step surface?"
  - "Text against behaviour: compare every sentence the diff touched or should have touched in docs/gate-farm.md, pattern/PATTERN-daemon-wakeups.md, lymnet/peerengine/doc.go and FeedWayForward in lymnet/peerservice/discovery.go with the rendered scripts, including the wait bounds and cadences they state."
  - "Scope: search the whole tree, outside the diff too, for text or code that still speaks of the logon task, a logon start, logon.log or a farm that comes back after a reboot."
  - "Tests and trailers: does TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot still check what the PATTERN-gate-farm bullet and its comments claim (no unasked start, the Test-Running guard on every path, no leftover placeholder), and do the two Loosened-Check trailers and the Root-Cause lines of the commits match what each commit changed?"
---

Seed focus for round 1, drawn from the decision record and a first reading of the diff.
No entry states a verdict.

---
round: 2
focus:
  - "Check that no new literal repeats an existing named constant: the watch mode word in lymnet/peerengine/setup.go against farmwire.WatchMode, the farm user's name in the logon log path in lymnet/peerengine/windowssetup.go against netdirs.FarmUserName, and the WSL detection strings in internal/peercli/start.go, internal/desktoplauncher/locate.go and internal/termwindow/termwindow.go. Settle whether each name now has one declaration."
  - "In internal/peercli/start.go, settle whether WSL is detected on a machine whose login lacks WSL_DISTRO_NAME and whose WSLInterop file is absent because the Windows script turns interop off."
  - "In lymnet/farmserve/units.go KeepLinger, settle what happens for a user with no logind session who does not linger, and whether the recorded systemd replay in lymnet/testkit/farmkit covers it."
  - "In the Windows logon command of lymnet/peerengine/windowssetup.go, settle whether a failed tailnet read inside the retry loop reaches the deadline check and the next try under Windows PowerShell 5.1 with ErrorActionPreference Stop."
  - "Settle whether the printed way forward after `wsl --shutdown` (parkedWayForward in lymnet/peerengine/setuprecord.go and the parked-port text of docs/gate-farm.md) leads to a running farm, and whether `lym peer start` prints the Windows-host path of the Windows script even when no step lags."
  - "Settle whether an own-user WSL machine is still told by LackingRootSteps (lymnet/peerengine/start.go) to run the Windows script, and whether the setup order in docs/gate-farm.md, internal/peercli/list.go and internal/gatecli/farmpeer.go runs `lym peer start` before `lym peer offer` and `lym peer approve` on a new farm machine, including the own-user walkthrough."
---

The entries above name where the round-1 fixes land; they cap no severity and state no verdict.

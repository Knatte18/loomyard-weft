---
round: 1
focus:
  - "lymnet/peerengine/windowssetup.go, logon command and step 8: trace the quoting of the `cmd.exe /c title ... & wsl.exe ... -e sh \"<path>\"` line through PowerShell and cmd for the paths and names it can carry, and settle whether the `-match` patterns select exactly the intended processes (the new window, both earlier windows including their child processes, and nothing the operator or the setup run itself owns)."
  - "Windows script step 8 against the goal that WSL is never left without a hold: settle whether a cmd.exe process with the new title proves the new window holds WSL, for instance when the window script is missing, `sh` or `wsl.exe` fails at once, or step 6 did not run to that point."
  - "lymnet/peerengine/farmwindow.go: settle whether the shell loop holds WSL and keeps showing a true state through every way the watch can end (exit 0, failure, signal, Ctrl-C during the watch or during a sleep), and after lym is replaced by a self-update while the watch keeps running."
  - "lymnet/farmserve peerruns.go, dial.go and serve.go: settle whether `connected` and the view's lines are correct for every record state: a peer with several connections, a connection that begins and fails early, two serving-mode records, an earlier build's record without the field, an unreadable record beside a live one, and a failed write."
  - "Operator-facing sentences in WatchLines, FarmWindowWarning, the Windows script's messages and docs/gate-farm.md: check each claim against the code, among them when the farm starts if no server runs, that closing the window stops the farm, and what the window shows on a machine that also holds a hub."
  - "Scope against the Goal: settle whether a machine set up before reaches the new window through the step `lym peer start` names as lacking, with the window script written at every path that needs it, and whether any caller, document, comment or PATTERN entry still describes the two old windows, the hub check, or the removed `ReadPeerRuns`, `PeerRunLines`, `HubRecords` and `HubPathKey`."
  - "cmd/lym/farm.go: check the argument handling of the `watch` dispatch for every argument list that can reach runFarm, including an empty one."
  - "The commit's `Loosened-Check` and `Root-Cause` lines and the changed tests: settle whether each removed or replaced check is accounted for, and whether the renamed and extended tests still check what their names say, including what the shell-script test can leave running or depend on."
---

Seeded from the decision record's Goal and the diff's file list and code.
The change spans a Windows script that no gate runs on Windows, a new long-running shell loop and a new field in the farm server's status record; the entries follow those three, then scope and the commit's claims.

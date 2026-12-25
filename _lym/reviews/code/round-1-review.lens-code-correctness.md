```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's changed functions, branches and error paths, reviewed by reading. No PowerShell exists on this machine, so nothing was run.

**List (function or branch, case, verdict)**

`windowshost.go`, shared functions:
- `Test-Running`, no distribution running: `wsl.exe` prints a message line that does not equal the distribution's name, so the result is false. NULs are stripped, and a failing `wsl.exe` also gives false. Correct.
- `Get-Address`, empty `hostname -I`: throws, and `Wait-Address` retries. Correct.
- `Get-TailnetAddress`, no `tailscale`, or logged out: gives an empty value. Correct.
- `Set-DiscoveryPort`, delete of an absent row: the exit code is ignored. A failed add throws. Correct.
- `Send-Status`:
  - No `tailscale`, or distribution stopped: returns. Correct.
  - cmd's quoting (the outer quote pair is stripped) and exit code (the last command of the pipe): correct.
  - Hang past 50 s: only `cmd.exe` is killed. **Finding 2.**

`windowshost.go`, feed script:
- `Send-Status` throws: `finally` still checks the port, and the error leaves with exit 1. Correct.
- `$tail` empty, or distribution stopped: the port check is skipped. Correct.
- Port row already right: no change. Correct.

`windowshost.go`, farm script:
- `Wait-Address`, never an address: throws after the deadline. Correct.
- `Invoke-Step`, body throws: printed, logged, flagged. Correct.
- `Get-Window` and `Stop-Feeder` matching: each matches only its own command line. Correct.
- `Get-Window` itself failing: **Finding 4.**
- Feed mode:
  - Window closed: ends within a minute. Correct.
  - Repeated failure: logged once. Correct.
- Off mode:
  - Answer other than `y`: exits with nothing changed. Correct.
  - `y` while a feed round is in flight: **Finding 2.**
  - `wsl --shutdown` fails: **Finding 3.**
- On mode:
  - No WSL address: both port steps fail, no window opens, the prompt stays, and the next run retries. Correct.
  - `tailscale` absent: port skipped, window opens. Correct.
  - `tailscale` installed but not connected: **Finding 1.**
  - Window already open (`on` from the setup script): ports set anew, window kept, feeder replaced. Correct.

`windowshost.go`, install commands and Go:
- Install commands, a failure in the write or registration: exits 1 and sets `failed`. The run-as-administrator bit (byte 0x15, 0x20) is right. Correct.
- `renderHostScript`, a quote in the `lym` path: doubled for PowerShell. CRLF and the byte order mark are applied. Correct.
- `encodePowerShellCommand`: moved unchanged. Correct.

Other files:
- `taskRemovalStep`, neither task exists: empty loop, exit 0. A failed unregister sets `failed`, so no record is written. Correct.
- `hostScriptStep`, the base64 split at half: rejoined in order. Correct.
- `farmStartStep`, exit 1: sets `failed`. Correct.
- `renderWindowsSetupScript`, farm and no farm: the right template and purpose text. Correct.
- `WindowsSetupRevision` 5 against a recorded 4: `staleSetupReason` names the script as lacking. `statusFeedRevision` 4 still counts the old feed. Correct.
- `FeedWayForward` and `restartWSLStep`: both render well-formed text. Correct.

**Findings**

1. **MEDIUM, design**, `lymnet/peerengine/windowshost.go`, `farmOnMode`. With `tailscale` installed but logged out or stopped, the farm cannot be turned on at all.
   - The discovery step throws after 30 s and sets `$global:failed`. `if(-not $global:failed)` then skips the window, although the SSH port was set.
   - A farm linked over SSH needs no tailnet, so it now fails to start for a port it does not use.
   - The logon task opened the window first and set the SSH port whatever the discovery step did, and the goal asks that the start do what that task does.
   - Fix: let only a missing WSL address or a failed SSH port hold the window back. Report the discovery failure, but still open the window and start the feed.
   - Evidence: `windowshost.go`, `farmOnMode` (the "Point the discovery port at WSL" step and the `if(-not $global:failed)` after it); base `windowssetup.go`, `farmLogonCommand` and its comment "leaves the later steps running".

2. **LOW, design**, `lymnet/peerengine/windowshost.go`, `Send-Status` and `Stop-Feeder`. Ending the feed leaves its child processes alive.
   - `Stop-Feeder` kills only the feeder's `powershell.exe`. A `cmd.exe` it has just started lives on and can run `wsl.exe -d` as `wsl --shutdown` runs, which can start WSL again. The window is short, but the comment on `farmOffMode` says ending the feed first prevents this.
   - On the 50 s timeout, `$feed.Kill()` ends `cmd.exe` alone, so a hung `tailscale` or `wsl.exe` stays, and one more can pile up each minute.
   - Fix: end the whole process tree in both places, such as with `taskkill /T /F /PID`.
   - Evidence: `windowshost.go`, `Send-Status` (`$feed.Kill()`), `Stop-Feeder` (`Stop-Process`) and `farmOffMode`.

3. **LOW, design**, `lymnet/peerengine/windowshost.go`, `farmOffMode`. A failed `wsl --shutdown` leaves the farm on without its feed.
   - `Stop-Feeder` has already run, and the branch exits 1 without starting a feeder again. After three minutes the feed is stale and discovery dials no one, while the window still shows the farm as on.
   - The message says only "WSL did not stop".
   - Fix: start the feeder again on that branch, or have the message say to turn the farm off again.
   - Evidence: `windowshost.go`, `farmOffMode`; `lymnet/tailnet/feed.go`, `feedMaxAge`.

4. **LOW, design**, `lymnet/peerengine/windowshost.go`, `farmFeedMode` and `farmOffMode`. A failed process query goes unreported.
   - `Get-Window` runs outside any `try` in `while(Get-Window)` and in the `switch` check, under `$ErrorActionPreference='Stop'`.
   - In the feeder, one failed `Get-CimInstance` ends the hidden process for good with nothing in `farm.log`, while the window stays open. From the shortcut, the console closes before the operator can read the error.
   - Fix: catch and log it in the feed loop and go on, and hold the console open on the shortcut's path.
   - Evidence: `windowshost.go`, `Get-Window`, `farmFeedMode` and `farmOffMode`.

Tool calls: none. Throwaway repositories: none.

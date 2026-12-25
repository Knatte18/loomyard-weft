---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: "lens:code-affected-set"
    location: internal/peercli/join_test.go:611
    summary: "The revision bump to 5 makes this case write a revision 4 record, which does feed the status, so its premise is false and TestPeerJoin fails."
    fix: "In internal/peercli/join_test.go, replace `ranWindows(peerengine.WindowsSetupRevision - 1)` with `ranWindows(3)`, and change the comment above it to say that the scripts below revision 4 feed no tailnet status. Leave `statusFeedRevision` in lymnet/peerengine/setuprecord.go at 4: a revision 4 script does feed the status. That constant is unexported, so the test takes the literal. Then run `lym gate test ./internal/peercli`."
  - id: F2
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: lymnet/peerengine/windowshost.go:147
    summary: "With tailscale installed but logged out or stopped, the shortcut cannot turn the farm on, although WSL runs and the SSH port is set; the logon task held such a farm up."
    fix: "In `farmOnMode`, let only a missing WSL address or a failed SSH port hold the window back. Add the line `$ready=-not $global:failed` right after the step 'Point the SSH port at WSL', and replace `if(-not $global:failed){` before the step 'Open the farm window' with `if($ready){`. A discovery failure then still sets `$global:failed`, so it is shown, logged and exits 1, but the window opens and the feed starts. So that the port heals without turning the farm off, move the port check of `feedHostScript` (from `$tail=Get-TailnetAddress` to its `Set-DiscoveryPort $tail $ip`) into a function in `hostFunctions`, and call it from `feedHostScript` and, after `Send-Status`, from the loop of `farmFeedMode`. Correct the text that says the window opens only once both ports are set: the comment on `farmOnMode`, lymnet/peerengine/doc.go:119, and docs/gate-farm.md:120 and :127. In `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot`, change the ordered step `if(-not $global:failed){` to `if($ready){` and the comment above that list. Unverified: that the test still fails when the new gate is broken, and that the script runs on Windows PowerShell 5.1."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: "lens:code-affected-set"
    location: pattern/PATTERN-daemon-wakeups.md:218
    summary: "The bullet on the read of the host's tailnet address states ten minutes with a doubling wait, while the script waits 30 seconds and tries every 2 seconds."
    fix: "Delete the bullet that starts `the read of the host's tailnet address when a Windows farm is turned on` (lines 218 to 221). The list holds waits with no deadline of their own, and `Wait-Address` in lymnet/peerengine/windowshost.go ends after `addressWaitSeconds`, 30 seconds. If F2's port check joins the farm's feed loop, extend the next bullet's last clause, which names `tailscale`, `netsh` and `wsl.exe` for the task's round alone, to the farm's round."
  - id: F4
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: lymnet/peerengine/windowshost.go:84
    summary: "Ending a feed kills only its parent process: after a 50-second hang tailscale.exe and wsl.exe stay and can pile up each minute, and Stop-Feeder leaves a handover in flight that can reach wsl.exe -d during the shutdown."
    fix: "End the process tree in both places in `hostFunctions` and `farmFunctions`. In `Send-Status`, replace `$feed.Kill()` with `taskkill.exe /T /F /PID $feed.Id|Out-Null`. In `Stop-Feeder`, replace `Stop-Process -Id $_.ProcessId -Force -ea 0` with `taskkill.exe /T /F /PID $_.ProcessId|Out-Null`. Do not redirect stderr with `2>`: under `$ErrorActionPreference='Stop'` Windows PowerShell 5.1 turns redirected stderr into a terminating error. Unverified: no PowerShell is at hand to run it."
  - id: F5
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: lymnet/peerengine/windowshost.go:113
    summary: "Get-Window runs outside the try of the feed loop, so one failed process query ends the hidden feeder with nothing in farm.log while the farm window stays open."
    fix: "In `farmFeedMode`, move the window check inside the `try`: loop with `while($true){`, open the `try` with `if(-not (Get-Window)){break}`, and keep `Send-Status;$last=''`, the logging `catch` and `Start-Sleep 60` as they are. A failed query is then logged once and tried again a minute later, and `Test-Running` still keeps a stopped distribution stopped."
  - id: F6
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: lymnet/peerengine/windowshost.go:125
    summary: "When wsl --shutdown fails, the feeder is already stopped, so the farm stays on with a status feed that goes stale after three minutes, and the message does not say so."
    fix: "In `farmOffMode`, make the prompt of the failure branch say what to do, such as `Read-Host 'WSL did not stop, and the farm gets no tailnet status now. Press Enter to close, and double-click the shortcut to try again'`."
  - id: F7
    severity: LOW
    class: design
    origin: handler
    location: lymnet/peerengine/windowshost.go:53
    summary: "On a send-only machine a failure to point the discovery port is recorded nowhere and the setup prints Ready: the base's setup ran that step itself, failed on an error and logged it."
    fix: "Move `Write-Fault` from `farmFunctions` to `hostFunctions`, and have it skip a fault whose name and text equal the end of the log's last line, compared with `.EndsWith` on `Get-Content $log -Tail 1 -ea 0`, so a lasting fault does not add a line each minute. In `feedHostScript`, catch an error of `Send-Status` and one of the port check, pass each to `Write-Fault`, and exit 1 when either failed. Name the log in docs/gate-farm.md where the task `lym tailnet feed` is described. The name `farmHostLog` and its comment then cover both scripts. Unverified: no PowerShell is at hand to run it."
  - id: F8
    severity: LOW
    class: decision
    origin: "lens:code-scope"
    location: "lymnet/peerengine/windowshost.go#hostFunctions"
    summary: "The entry asks to check that wsl.exe --list --running starts no distribution before relying on it; the only evidence is an uncited mention of WSL's published source in the change description."
    fix: "Leave the code in place and defer to the run's parent, with two choices: accept the reading of WSL's source as the check, or have the operator stop WSL on the Windows host, run `wsl.exe --list --running --quiet` and see that `wsl.exe --list --verbose` still shows the distribution as stopped. No session of this run can take that check, since it needs Windows."
  - id: F9
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: pattern/PATTERN-peer-join.md:40
    summary: "The section The WSL bound still says a scheduled task writes the host's status file each minute, which is no longer true on a farm."
    fix: "In the section `The WSL bound`, change `reads its host's status from a file a scheduled task writes each minute` to say that a script on the host writes the file each minute while the distribution runs and, on a farm, while the farm window is open."
  - id: F10
    severity: NIT
    class: consistency
    origin: "lens:code-affected-set"
    location: lymnet/peerengine/setuprecord.go:52
    summary: "The doc comment of FeedsStatus says the script registered the feed, while a farm's script registers nothing."
    fix: "Change `registered the feed of the host's tailnet status` to `set up the feed of the host's tailnet status`, as doc.go already words it."
---

The scripts no longer start WSL unasked by any path I found.
The verdict is BLOCKING for F1 alone, which I confirmed by a run.
Nothing here ran on Windows: every statement about the PowerShell and batch text rests on reading it.

### [BLOCKING] The revision bump breaks the WSL join test

**Location:** `internal/peercli/join_test.go:611`

**Issue:** The case writes `WindowsSetupRevision - 1` under the comment "The script of an earlier revision feeds no tailnet status".
That is now revision 4, and `FeedsStatus` is true from revision 4 on, so `awaitsWindowsScript` returns false and the join starts the peer service.
`lym gate test ./internal/peercli ./lymnet/peerengine` failed at `join_test.go:621` for both rows, `--send` and `--farm-for all`.
A failing test is normally the verify gate's to report.
It is raised here because the cause is a dependent of the changed constant that the diff missed, and the tree is red with it.
The production code is right: a machine on revision 4 does have a feed.

### [MEDIUM] A tailscale that is not connected keeps the farm off

**Location:** `lymnet/peerengine/windowshost.go:147`

**Issue:** `Wait-Address 'tailscale'` throws after 30 seconds, which sets `$global:failed`, and the window and the feed are skipped.
WSL has then been started and the SSH port points at it, but nothing holds WSL up.
A farm linked over SSH needs no discovery port, yet it cannot be turned on until tailscale is connected.
The entry asks that the start do what the logon task does, and that task opened the window first and left later steps running after a failure.
The code-scope lens reported the same defect.

### [MEDIUM] The wake-up list states a wait the script does not have

**Location:** `pattern/PATTERN-daemon-wakeups.md:218`

**Issue:** The diff rewrote this bullet for the new script but kept the old bound and cadence.
The code waits 30 seconds with a fixed 2-second pause, as `docs/gate-farm.md` says.

### [LOW] Ending a feed leaves its child processes

**Location:** `lymnet/peerengine/windowshost.go:84`

**Issue:** `$feed.Kill()` ends `cmd.exe` alone, and `Stop-Feeder` ends `powershell.exe` alone.
The restart risk at a shutdown is a very short window, but the comment on `farmOffMode` relies on the feed having ended.

### [LOW] One failed process query ends the farm's feed silently

**Location:** `lymnet/peerengine/windowshost.go:113`

**Issue:** `while(Get-Window)` runs under `$ErrorActionPreference='Stop'` outside the `try`.
An error there ends the hidden process, and discovery stops dialling three minutes later with no cause in the log.

### [LOW] A failed shutdown leaves the farm on without its feed

**Location:** `lymnet/peerengine/windowshost.go:125`

**Issue:** `Stop-Feeder` has already run when `wsl.exe --shutdown` fails, and the prompt says only that WSL did not stop.

### [LOW] A send-only machine loses the record of a discovery port failure

**Location:** `lymnet/peerengine/windowshost.go:53`

**Issue:** At the base, the setup script ran the port step itself, so an error failed the setup, and the logon step also logged it.
Now the headless task alone runs it, so an error shows only as the task's last result, and the setup prints `Ready` either way.

### [LOW] The check the entry asks for is not shown

**Location:** `lymnet/peerengine/windowshost.go#hostFunctions`

**Issue:** `Test-Running` rests on `wsl.exe --list --running` starting nothing.
The change description says so "according to WSL's published source", with no file or version, and no commit message mentions a check.
Its reading of the output is sound: with no distribution running, the message line does not equal the distribution's name, and the exit code is not used.

### [LOW] PATTERN-peer-join still names a scheduled task

**Location:** `pattern/PATTERN-peer-join.md:40`

**Issue:** The diff corrected the same statement in `PATTERN-lym-files.md` and missed this one.

### [NIT] FeedsStatus still says "registered"

**Location:** `lymnet/peerengine/setuprecord.go:52`

**Issue:** The diff changed this wording to "sets up" in the constant's comment and in `doc.go`, but not here.

## Rejected

- The console of the shortcut closes on a failed process query before the operator can read it (code-correctness, part of its finding 4): the query fails rarely, and a second double-click tries again.
- The gap between `Test-Running` and the `wsl.exe -d` call after it: `wsl.exe` offers no call that runs only in a running distribution, and both feeds check right before the call.
- The farm's off state judged by the window alone: after the window is closed, the shortcut turns the farm on again and a further run turns it off, as `docs/gate-farm.md` says.
- `Get-Window` and `Stop-Feeder` matching other processes: each pattern matches only the command line its own script writes.
- The two `Loosened-Check` trailers: the removed assertions demanded the tasks the entry has deleted, the test now refuses them, and the `{return}` exception names the subtests that rejected it.
- The upgrade from revision 4: `staleSetupReason` names the Windows script as lacking, and a failed removal sets `failed`, so no record is written.
- Elevation as another account than the signed-in user: the base's script had the same limit, and the entry does not ask for it.

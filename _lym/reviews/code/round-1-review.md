---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    location: "lymnet/peerengine/setup.go#farmWatchMode"
    summary: "New literals repeat names that already exist, against PATTERN-code-conventions: the watch mode word, the farm user's name in the logon log path, and the two WSL detection strings"
    fix: "Delete farmWatchMode from lymnet/peerengine/setup.go and use farmwire.WatchMode in renderWindowsSetupScript (lymnet/farmwire imports no peerengine). In lymnet/peerengine/windowssetup.go build farmLogonLog from netdirs.FarmUserName followed by a backslash and logon.log. internal/peercli/start.go declares wslDistroEnv and wslInteropPath a third time, beside internal/desktoplauncher/locate.go and internal/termwindow/termwindow.go: export them once, for instance from internal/desktoplauncher, and reference them from all three (unverified: that no import cycle results)."
    origin: "lens:code-affected-set"
  - id: F2
    severity: MEDIUM
    class: design
    location: "internal/peercli/start.go#wslDistro"
    summary: "WSL is not detected from a login without WSL_DISTRO_NAME once the farm is set up, because the fallback file exists only with Windows interop and the Windows script turns interop off"
    fix: "In wslDistro, when WSL_DISTRO_NAME is empty, report WSL also when /proc/sys/kernel/osrelease contains microsoft, compared without case, keeping the WSLInterop stat. Then `lym peer start` over sshd is refused as intended instead of running as a non-WSL machine with no Windows script. Unverified: the osrelease text of a WSL kernel, and whether another distribution in the same VM keeps the WSLInterop entry registered."
    origin: handler
  - id: F3
    severity: MEDIUM
    class: design
    location: "lymnet/farmserve/units.go#UserUnits.KeepLinger"
    summary: "KeepLinger fails on a user with no logind session who does not linger, the state lingering is meant to fix, so peer start writes no unit and starts nothing"
    fix: "In KeepLinger, when `loginctl show-user` fails and its output holds `is not logged in or lingering`, go on to `loginctl enable-linger` as for Linger=no; keep returning every other failure. Record that answer in lymnet/testkit/farmkit/testdata/systemd.txt from a real run (`loginctl show-user nobody --property=Linger` printed `Failed to get user: User ID 65534 is not logged in or lingering`, exit 1, here), teach farmkit.Systemd to replay it, and assert it in TestUserUnitsReadEveryRecordedState. Unverified: whether the Windows script's `wsl.exe -e` call has a logind session."
    origin: "lens:code-correctness"
  - id: F4
    severity: MEDIUM
    class: design
    location: "lymnet/peerengine/windowssetup.go#farmLogonCommand"
    summary: "Under Windows PowerShell 5.1 with ErrorActionPreference Stop, `tailscale ip -4 2>$null` throws on any stderr line, so the ten-minute retry D10 asks for ends at the first failed read"
    fix: "Inside the while loop of the discovery step, wrap the tailnet read in try and catch that sets $tail to the empty string, so a thrown NativeCommandError leads to the deadline check and the next try. Unverified: the 5.1 behaviour was not run here."
    origin: "lens:code-correctness"
  - id: F5
    severity: MEDIUM
    class: design
    location: "lymnet/peerengine/setuprecord.go#parkedWayForward"
    summary: "The printed way forward `wsl --shutdown` leaves the farm down, since the new hold window runs sleep once and nothing restarts WSL or repoints the ports until the next Windows logon"
    fix: "In parkedWayForward, and in the parked-port text of docs/gate-farm.md, say after `wsl --shutdown` to start the logon task on the Windows host, `schtasks /run /tn \"lym farm logon\"`, which reopens the hold window and repoints the ports. The earlier keeper looped and did this by itself; restoring a loop in the hold window is the other way. Unverified: not run on Windows."
    origin: handler
  - id: F6
    severity: MEDIUM
    class: design
    location: "internal/peercli/start.go#scriptPaths"
    summary: "D9 has peer start print the Windows path of the script, but it appears only in a lacking step's line; with no step lagging only the Linux path is printed"
    fix: "Add to peerengine.RootStepScripts a field with the Windows-host path of the Windows script, set in WriteRootSteps through windowsHostPath, and print it in scriptPaths under its own key. The reruns docs/gate-farm.md, noRootRefusal and prepareRAMRoot ask for happen while the Windows record is current, so no lacking line carries the path then."
    origin: handler
  - id: F7
    severity: MEDIUM
    class: design
    location: "lymnet/peerengine/start.go#LackingRootSteps"
    summary: "An own-user WSL machine is told it lacks the Windows script, which creates the farm user, although D11 keeps such a distribution on the token flow with no farm user"
    fix: "Name the Windows step in LackingRootSteps only when distro is non-empty and record.Mode is not ModeOwnUser, and in Start pass WSL to WriteRootSteps only when the recorded mode is not ModeOwnUser. The exception, with no mode, still names it. Card 9 words the step as WSL only, so keep doc.go's sentences in step with the new condition."
    origin: handler
  - id: F8
    severity: MEDIUM
    class: design
    location: "docs/gate-farm.md:153"
    summary: "Setup text orders offer and approve before `lym peer start`, but on a new farm machine that offer is refused for want of a port, or names no destination while there is no farm user"
    fix: "For setting up a new farm machine, put `lym peer start` and the root steps it prints before `lym peer offer` and `lym peer approve`: in docs/gate-farm.md, in unlinkedWayForward (internal/peercli/list.go) and in the PeerUnapproved text of peerCause (internal/gatecli/farmpeer.go). Keep the strings TestPeerVerbs and the gatecli peer-link test look for."
    origin: "lens:code-affected-set"
  - id: F9
    severity: MEDIUM
    class: consistency
    location: "docs/gate-farm.md:343"
    summary: "The own-user linking walkthrough never runs `lym peer start`, so its `lym peer offer` on the runner is now refused for want of a recorded SSH port"
    fix: "Add `lym peer start` on the runner after `lym peer serve on --own-user` and before `lym peer offer <sender>`, both in the numbered walkthrough and in the paragraph above it on a machine that served otherwise before. In internal/peercli/verbs.go, make the offer note after `serve on` (near line 432) name `lym peer start` first when the record holds no port."
    origin: "lens:code-affected-set"
  - id: F10
    severity: MEDIUM
    class: consistency
    location: "docs/rust-hub.md:197"
    summary: "docs/rust-hub.md and docs/languages.md say the peer setup script installs the language's system packages; it installs only openssh-server, git and tmux"
    fix: "In docs/rust-hub.md:197 and the system_packages bullet of docs/languages.md, say the operator installs these packages in the farm's distribution with `sudo apt-get install --no-install-recommends <packages>`, which the farm's lacking-package line names."
    origin: handler
  - id: F11
    severity: MEDIUM
    class: consistency
    location: "lymnet/peerengine/peerengine_test.go#TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot"
    summary: "The deleted TestRenderFarmSetupScript held that the Windows script writes no SSH key or sshd setting and keeps no placeholder; no test holds either now and no Loosened-Check trailer names it"
    fix: "In the WindowsScript subtest, add authorized_keys, sshd_config and PermitRootLogin to the unwanted strings, and assert that neither the script nor the decoded logon command holds any of the replacer placeholders of renderWindowsSetupScript. Unverified: that the added assertions were seen to fail on a broken script."
    origin: handler
  - id: F12
    severity: LOW
    class: design
    location: "lymnet/farmserve/unitstarts.go#ownUserServes"
    summary: "A pid file left by a killed server whose pid was reused reads as a server outside its unit, so nothing starts and the operator is told to kill an unrelated process"
    fix: "After the liveness check in ownUserServes, confirm the process is a farm server, for instance that /proc/<pid>/cmdline holds the arguments of OwnUserServeArgs, and read any other process as no server. The ServerOutsideItsUnit row of TestUnitStartsChooseTheUnitOrTheDirectStart names the test's own pid, so it needs a seam or a child with those arguments."
    origin: "lens:code-correctness"
  - id: F13
    severity: LOW
    class: design
    location: "lymnet/farmserve/units.go#unitText"
    summary: "The units carry no state-home variables and an unquoted ExecStart, so with LYM_STATE_HOME set only in the shell the unit's peer service reads an empty record and writes an empty policy"
    fix: "Have the callers hand PeerServiceUnit and OwnUserServerUnit the state-home variables set in their environment (LYM_STATE_HOME, XDG_STATE_HOME), write them as Environment= lines, and quote the ExecStart path, escaping %. Unverified: the unit's state-directory resolution under systemd was not run."
    origin: "lens:code-correctness"
  - id: F14
    severity: LOW
    class: design
    location: "lymnet/peerengine/windowssetup.go#windowsSetupScript"
    summary: "The batch file runs from the distribution's own file share and runs `wsl --shutdown` in steps 1 and 2, after which cmd may be unable to read its next line"
    fix: "At the top of the script, when %~f0 starts with two backslashes, copy it to %TEMP% and run the copy elevated in its place. Unverified: whether cmd loses the file across the shutdown was not run."
    origin: "lens:code-correctness"
  - id: F15
    severity: LOW
    class: design
    location: "lymnet/peerengine/windowssetup.go#farmHoldTitle"
    summary: "D10 and card 4 name the keep-alive window `lymfarm SSH`; the diff titles it `lym farm hold` with no recorded reason"
    fix: "Set farmHoldTitle to the earlierKeeperTask value and change the title in docs/gate-farm.md. Step 4 kills windows of that title before step 6 opens the new one, so a rerun still leaves one window."
    origin: "lens:code-scope"
  - id: F16
    severity: LOW
    class: consistency
    location: "docs/gate-farm.md:406"
    summary: "The migration text still says the peer setup script of step 2 authorized the machine's key, which it no longer does"
    fix: "Say the two approvals authorized the key, through the policy and the keys command, and add the `lym peer offer` and `lym peer approve` step to the migration list after step 2."
    origin: "lens:code-scope"
  - id: F17
    severity: LOW
    class: consistency
    location: "docs/overview.md:413"
    summary: "The package lines still describe machine start without the peer service and peercli without the start verb"
    fix: "In the internal/machinecli line add that machine start starts the peer service, and in the internal/peercli line add `start` to the verbs."
    origin: "lens:code-affected-set"
---

The diff builds D8 to D11, and the scope lens found no decision left unbuilt.
One listed constraint is violated (F1).
The MEDIUM findings are mostly on the paths no test drives: the Windows script, the order of setup steps and WSL detection.
Nothing was built or run beyond read-only checks.

### [BLOCKING] New literals repeat existing names

**Location:** `lymnet/peerengine/setup.go`, `lymnet/peerengine/windowssetup.go`, `internal/peercli/start.go`
**Issue:** `PATTERN-code-conventions` asks for one named constant.
`farmWatchMode` copies `farmwire.WatchMode`, `farmLogonLog` spells the farm user's name, and the WSL strings are declared a third time.

### [MEDIUM] WSL goes undetected on a set-up farm

**Location:** `internal/peercli/start.go`, `wslDistro`
**Issue:** The fallback is the `WSLInterop` file, which `internal/termwindow/termwindow.go` documents as present only with interop enabled.
The Windows script writes `[interop] enabled=false`.

### [MEDIUM] Lingering check fails where lingering is needed

**Location:** `lymnet/farmserve/units.go`, `KeepLinger`
**Issue:** `loginctl show-user` exits 1 for a user neither logged in nor lingering, and `keepAndStart` returns that error before any unit or start.

### [MEDIUM] Tailnet read does not retry under PowerShell 5.1

**Location:** `lymnet/peerengine/windowssetup.go`, `farmLogonCommand`
**Issue:** A stderr line from `tailscale` becomes a terminating error under `Stop`, which leaves the loop for `Invoke-Step`'s catch.

### [MEDIUM] `wsl --shutdown` leaves the farm down

**Location:** `lymnet/peerengine/setuprecord.go`, `parkedWayForward`
**Issue:** The hold window is `cmd /c … sleep infinity` and ends with WSL.
Only the logon task reopens it.

### [MEDIUM] Windows path of the script is not printed

**Location:** `internal/peercli/start.go`, `scriptPaths`
**Issue:** `scripts.windows` is the Linux path; the `\\wsl.localhost` form appears only in a lacking step's command.

### [MEDIUM] Own-user WSL machines are sent to the Windows script

**Location:** `lymnet/peerengine/start.go`, `LackingRootSteps`
**Issue:** The Windows step is named for any WSL distribution whatever the mode, so `start`, `approve`, `keep-off`, `serve` and `list` ask an own-user machine to create a farm user.

### [MEDIUM] Setup steps are ordered so the offer fails

**Location:** `docs/gate-farm.md:153`
**Issue:** An offer before `lym peer start` is refused or carries no destination.

### [MEDIUM] Own-user walkthrough is missing `lym peer start`

**Location:** `docs/gate-farm.md:343`
**Issue:** `runOffer` now needs a recorded port, which only `start` or a farm-user `offer --ssh` records.

### [MEDIUM] Docs claim packages the script does not install

**Location:** `docs/rust-hub.md:197`, `docs/languages.md`
**Issue:** `Start` passes no `RootSteps.Packages`.

### [MEDIUM] Windows script checks were dropped

**Location:** `lymnet/peerengine/peerengine_test.go`
**Issue:** The removed test forbade SSH keys, sshd settings and leftover placeholders; the replacement checks none of these.

### [LOW] Reused pid reads as a running server

**Location:** `lymnet/farmserve/unitstarts.go`, `ownUserServes`
**Issue:** Any live process with the recorded pid counts.

### [LOW] Units lose the state-home environment

**Location:** `lymnet/farmserve/units.go`, `unitText`
**Issue:** The user manager does not inherit shell exports, and the path is unquoted.

### [LOW] Batch file may be lost across a WSL shutdown

**Location:** `lymnet/peerengine/windowssetup.go`, `windowsSetupScript`
**Issue:** The script is run from `\\wsl.localhost` and shuts WSL down while running.

### [LOW] Hold window title departs from D10

**Location:** `lymnet/peerengine/windowssetup.go`, `farmHoldTitle`
**Issue:** D10 names the window `lymfarm SSH`.

### [LOW] Migration text credits the script with authorizing the key

**Location:** `docs/gate-farm.md:406`
**Issue:** The peer setup script now empties `authorized_keys` and writes no key.

### [LOW] Overview package lines are stale

**Location:** `docs/overview.md:413`
**Issue:** The peer service and the `start` verb are missing.

## Rejected

- The offer result's new `ssh` key (scope lens, NIT): it only shows the destination already inside the token, which D12's clause sets.
- Unread aliases in `internal/lymdirs/dirs.go` (affected-set lens): `lymdirs` is the declared owner of names with `netdirs` as its counterpart, and card 8 asks for one of these aliases.

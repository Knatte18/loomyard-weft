---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmssh.go:214
    summary: The keeper's WSL hold command `-u root -e sleep infinity` is written twice, once in farmKeeperCommand and once in step 7's stop filter, a repeated literal PATTERN-code-conventions forbids; a change to one leaves a rerun stopping no old keeper and running two.
    fix: "In internal/gatecli/farmssh.go declare one constant for the hold's arguments, e.g. `const farmKeeperHoldArgs = \"-u root -e sleep infinity\"` with a doc comment saying it is how the keeper holds WSL up and how a rerun finds an earlier keeper's process. Add a `{hold}` placeholder: farmKeeperCommand reads `wsl.exe {hold}` (line 214), and step 7's filter in farmSetupScript (line 288) reads `$_.CommandLine -match '{hold}'`. In renderFarmSetupScript add `\"{hold}\", farmKeeperHoldArgs` to the `fill` replacer and apply `fill` to the keeper command too (e.g. `keeper := fill.Replace(strings.ReplaceAll(farmKeeperCommand, \"{point}\", pointPort))`), and list `{hold}` in the farmSetupScript doc comment's placeholder lines. Add `\"{hold}\"` to TestRenderFarmSetupScript's placeholder list; its existing literal assertions on the filter and the decoded keeper stay as they are."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/pair.go:307
    summary: For a farm machine last set up by the earlier script (keeper window, no task) that trusts the key and holds the packages, pair prints that the task lymfarm SSH keeps the farm reachable from every boot, which is false there, and no longer tells the operator the script needs one more run.
    fix: "In runFarmPair's default branch (internal/gatecli/pair.go:306-308), keep the opening clause `... holds this hub's packages, so this hub needs no setup step there` (pair_integration_linux_test.go:297 asserts it) and replace the closing clause with one that holds on both kinds of machine and names the script, e.g. `\"; if %s was last run there before it registered the task %s, run it once more, so the task keeps the farm reachable from every boot.\"`, passing setupScript and farmSetupTitle. Unverified: whether the pairing's probe could tell the two kinds of machine apart; the fix assumes it cannot and asks no probe change."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: docs/gate-farm.md:90
    summary: The claim that the farm comes back after a reboot with no one logged on rests on no run, and the change description says the script was never run on Windows; whether wsl.exe reaches the user's distribution under an S4U principal at boot, and the keeper's netsh and firewall calls succeed there, is unestablished.
    fix: "Defer to the run's parent, who chooses one of two: obtain a run on a Windows farm machine of the script, a reboot with no one logged on and an `ssh` to the farm port, before landing, and leave the text as it is when it passes; or accept the claim unverified, and have docs/gate-farm.md:90-93 say the task is meant to bring the farm back and that, should the farm not answer after a reboot, the principal may need a stored password. The fixer makes neither change on its own."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go:214
    summary: The keeper's `catch { Write-Host $_ }` writes to a host no one reads in a non-interactive scheduled task, and the task stays Running, so a keeper that never brings WSL up leaves no trace; the change description's claim that the task logs the error is false.
    fix: "Give the keeper a log file the operator can read: declare its path under ProgramData once as a named constant in internal/gatecli/farmssh.go, e.g. a relative path `lymfarm/keeper.log` that the keeper joins with `$env:ProgramData` through `Join-Path`, filled into farmKeeperCommand through a placeholder; in farmKeeperCommand replace `Write-Host $_` with a line that creates the directory if missing and appends `(Get-Date -Format o) + ' ' + $_` to that file. Name the log in docs/gate-farm.md's paragraph at line 90, and correct the To check by hand bullet in _lym/landing/summary.md to name that file. Unverified: that the S4U principal at the highest run level can write under ProgramData on every Windows build; it is an administrator, which ProgramData admits."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go:288
    summary: Step 7 stops every earlier keeper before Register-ScheduledTask runs, so when the registration throws, the step fails with nothing holding WSL up, even on a machine that served through its earlier window.
    fix: "In step 7's powershell line (internal/gatecli/farmssh.go:288), build $action, $trigger, $principal and $settings and run `Register-ScheduledTask ... -Force | Out-Null` first, then `Get-ScheduledTask -TaskName '{title}' | Stop-ScheduledTask`, then the Win32_Process stop, then `Start-ScheduledTask`. Update the step's rem lines at 284-287 and the farmSetupScript doc comment so they say the task is updated first and the earlier keeper then stopped. Unverified: that Register-ScheduledTask -Force on a running task leaves its running instance alone until the stop; the fixer cannot run it on Windows."
---

### [BLOCKING] The keeper's WSL hold command is a repeated literal

**Location:** internal/gatecli/farmssh.go:214
**Issue:** `farmKeeperCommand` runs `wsl.exe -u root -e sleep infinity`, and step 7's stop filter at line 288 finds an earlier keeper by matching `'-u root -e sleep infinity'`, a second copy of the same command signature.
PATTERN-code-conventions' Named constants rule forbids a repeated literal that can go stale.
This one goes stale silently: change the keeper's hold and a rerun no longer stops the old `wsl.exe`, against the goal's "so one keeper runs".

### [MEDIUM] pair tells an old farm machine its task exists

**Location:** internal/gatecli/pair.go:307
**Issue:** The default branch now prints "its task lymfarm SSH keeps the farm reachable from every boot".
On a machine whose last setup was the earlier script, no such task exists until the new script runs, and the line that used to name the setup script is gone.
docs/overview.md:1353 says to rerun only when a package is lacking, so nothing tells that operator a rerun is needed, and the machine stays down after its next reboot while lym says otherwise.

### [MEDIUM] The boot claim rests on no run under S4U

**Location:** docs/gate-farm.md:90
**Issue:** The docs, the comments in farmdoc.go and farmssh.go, the script's rem lines and its Ready line state that the farm comes back after a reboot with no one logged on.
The change description's own To check by hand section says the script was not run on Windows, and names the open question: whether `wsl.exe` starts under an S4U principal, which has no network credentials.
Nothing in the diff, its test or its commit establishes it; the render test checks text only.
Settling it takes a Windows machine, which the fixer has not got, so the parent decides.

### [MEDIUM] The keeper's errors go nowhere

**Location:** internal/gatecli/farmssh.go:214
**Issue:** In a scheduled task with no console, `Write-Host $_` is lost, and the task stays Running while it retries.
A keeper that fails every minute, as it would if `wsl.exe` refuses the S4U session, gives the operator nothing to read.
_lym/landing/summary.md says "the task logs the error and retries every minute"; it retries, but logs nowhere.

### [LOW] Step 7 stops the old keeper before the new task is registered

**Location:** internal/gatecli/farmssh.go:288
**Issue:** Under `$ErrorActionPreference='Stop'`, a throw from `Register-ScheduledTask`, for instance when the account cannot take an S4U principal, ends the step after the old keeper window or task run was stopped.
The setup then says it failed, but a farm that was up stays without a keeper until the cause is fixed and the script reruns.

## Rejected

- Scope: every change traces to a goal point or is forced by one, and every goal point is built (code-scope lens); no finding.
- Step 7's cmd.exe filter matching the running setup script: the script's own cmd.exe command line holds its path, not `lymfarm SSH`, and the step's own process is powershell.exe; not a defect.
- Quoting and length of the filled `{point}` and `{keeper}`: the point command holds no `%` or double quote and its pipes sit inside the double quotes; base64 holds no quote or `%`; step 7's line is about 4.2k characters, under cmd.exe's 8191; not a defect.
- TestRenderFarmSetupScript's coverage: a break of the proxy step fails the decoded-keeper assertions, since step 6 and the keeper share farmPointPortCommand, and the removal of earlier logon tasks stays asserted through the `lymfarm-setup.cmd` match and the Unregister call; the dropped no-task assertion reverses a requirement the goal itself reverses; not a defect.
- Merge danger two-way with blast radius gatecli: the diff changes no record another binary reads and pushes nothing; a revert and a rerun of the earlier script removes the task by its title; not a defect.

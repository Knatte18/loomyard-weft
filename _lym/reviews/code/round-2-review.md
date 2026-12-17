---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: scope
    location: docs/gate-farm.md:95
    summary: "The docs name the keeper log but lack the sentence the arbiter's ruling on F3 asks for: what the operator does when the farm does not answer after a reboot, and that the task may need the account's stored password."
    fix: "In docs/gate-farm.md, right after the line `The task appends its errors, each with its time, to `%ProgramData%\\lymfarm\\keeper.log`.` (line 95) and before the line on a disk that asks for a PIN, add, one sentence or clause per line: `Should the farm not answer after a reboot, read that log.` then `Where it shows that `wsl.exe` does not start with no one logged on, the task `lymfarm SSH` may need to run with the account's stored password, set in Task Scheduler;` then `a later run of the setup script sets that back.` Change nothing else for this finding. The arbiter's ruling arbiter-r1-f717e5 says: \"Accept the boot claim without a Windows run, and keep the sentences that say the farm comes back after a reboot, in the docs, the comments and the script's Ready line, since the board entry asks for them.\" It also says: \"Keep the \"To check by hand\" section of the change description, which says the script was not run on Windows.\" Read in the code: step 7 of farmSetupScript registers the task with `-LogonType S4U` and `-Force`, so a later run does set a stored password back. Unverified: whether `wsl.exe` starts under S4U at boot, which the ruling accepts."
prior:
  - id: F1
    status: resolved
    answer: "farmKeeperHoldArgs is the one declaration; farmKeeperCommand and step 7's stop filter both take it through {hold}, and renderFarmSetupScript fills both."
  - id: F2
    status: resolved
    answer: "The default branch of runFarmPair now says to run the script once more if its last run there came before it registered the task, which holds for both kinds of machine; docs/overview.md and docs/gate-farm.md name the same case."
  - id: F3
    status: open
    answer: "The ruling keeps the boot claim and leaves one edit in docs/gate-farm.md to build; the file at HEAD does not hold it."
  - id: F4
    status: resolved
    answer: "The keeper's catch appends the time and the error to lymfarm\\keeper.log under ProgramData, a non-zero exit of the hold is thrown into that catch, and docs/gate-farm.md and the change description name the same file."
  - id: F5
    status: resolved
    answer: "Step 7 registers with -Force before it stops the earlier keeper and starts the task last; the rem lines, the farmSetupScript doc comment, the docs and the render test state that order."
---

# Round 2 review

Four of the five prior findings are resolved in the code.
F3 stays open for the one docs edit its ruling leaves to build.
No new BLOCKING defect was found on the changed hunks.

### [MEDIUM] The ruled docs sentence on a farm that does not answer after a reboot is missing

**Location:** docs/gate-farm.md:95
**Issue:** The ruling on the prior F3 accepts the boot claim without a Windows run and asks for one edit,
right after the sentence that names `%ProgramData%\lymfarm\keeper.log`.
At HEAD that sentence is followed directly by the line on a disk that asks for a PIN.
An operator whose farm stays down after a reboot is told where errors go,
but not to read the log then, nor that the task may need the account's stored password.
The fixer report recorded no disposition for F3, and no commit of the range makes the edit.

## Focus answers

- **Hold command and rerun.**
  One constant feeds both the keeper and the stop filter.
  The filter matches the earlier setup's `cmd.exe` window by its title and the `wsl.exe` hold by its arguments, so a rerun finds either keeper.
  `TestRenderFarmSetupScript` pins the filter, the registration before the stop, the start, and the decoded keeper command against literals.
- **The pair message.**
  It is conditional on the script's last run, so it is true on a machine of either kind, and it tells the operator when one more run is needed.
- **Keeper errors.**
  They go to the log file; code, docs and change description agree.
- **A failed registration.**
  `$ErrorActionPreference='Stop'` ends step 7 at `Register-ScheduledTask`, before any stop, so the earlier keeper lives on.
  The comments describe that order.
- **The boot claim.**
  No run on Windows establishes it.
  The ruling accepts it, and the change description says the script was not run on Windows.

## Checked and not raised

- Rendered with port 2222, step 7's line is 5144 characters long, under the 8191 characters `cmd.exe` takes on a line.
- Not established: whether `Start-ScheduledTask` could arrive while the stopped run still counts as running, and so be ignored.
  It needs a Windows machine to settle, and the process scan between the two calls gives the stop time to finish.
  The change description's rerun check by hand covers it.

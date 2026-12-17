---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Round 1 fixer report

## What changed

Commits `1fd2c8f93` and `d50da6bf9`.
The findings share files, so they form one group; the second commit holds the self-check fixes.

- **F1:** `farmKeeperHoldArgs` holds the hold's arguments, filled into the keeper command and step 7's stop filter through `{hold}`.
- **F2:** pair's line for a machine that trusts the key and holds the packages now says to run the script once more if its last run predates the task.
  `docs/gate-farm.md`, `docs/overview.md`, `internal/gatecli/doc.go` and `internal/gatecli/farmdoc.go` name the same case.
  The pairing's probe was not changed.
- **F4:** the keeper appends its errors to `%ProgramData%\lymfarm\keeper.log` (`farmKeeperLog`), creating the directory, and throws on a non-zero exit of the hold.
  `docs/gate-farm.md` and the change description name the log.
- **F5:** step 7 registers the task, then stops its running instance and the earlier keeper processes, then starts it.
  The rem lines, the doc comment, `docs/gate-farm.md` and the change description say so.

## Checks

- `TestRenderFarmSetupScript` was red-checked on tier0.
  - With `{hold}` left out of the replacer, it failed on the kept placeholder and the stop filter.
  - With the catch writing to the host, it failed on the keeper's log append.
  - With the task stop removed, then with a statement between it and the process stop, it failed on the order assertion.
  - With the hold's exit-code check and the `New-Item` removed, it failed on both keeper assertions.
- `lym gate test --guards ./internal/gatecli` passed after the last code change; only comments changed after it.

## Unverified, since each needs Windows

- That `Register-ScheduledTask -Force` on a running task leaves `Stop-ScheduledTask` able to reach the instance started before it.
  If it cannot, the earlier keeper's `powershell.exe` survives, since the process filter does not match it.
- That the S4U principal can write under ProgramData on every Windows build.

## Self-check

- fix-code-consistency, MEDIUM, `docs/gate-farm.md` still named a lacking package as the one rerun case: fixed.
- fix-code-consistency, LOW, `doc.go` and `farmdoc.go` lacked the task rerun: fixed.
- fix-code-consistency, LOW, a failed hold was not logged: fixed, together with the fix-proposal finding.
- fix-code-correctness, LOW, the test did not pin the process stop after the registration: fixed.
- fix-code-correctness, LOW, the test did not cover the log directory's creation: fixed.
- fix-proposal, MEDIUM, a failed `wsl.exe` hold was never logged: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.

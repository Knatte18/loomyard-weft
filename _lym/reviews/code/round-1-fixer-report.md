---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "`farmwire.WatchMode` was not imported into `lymnet/peerengine`: the guard `TestFarmRunRoute` (PATTERN-gate-farm) refuses that import. The watch word is instead declared once as `peerengine.FarmWatchMode`, beside the other farm mode words, and `farmwire.WatchMode` is removed. The rest of the fix is as proposed."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The try and catch is in, and the read also runs with `$ErrorActionPreference='Continue'` in its own scope. With try and catch alone, a warning `tailscale` writes beside a good address would throw on every try."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed-differently
    reason: "The title is the `earlierKeeperTask` value, but step 4 no longer stops `cmd.exe` windows by that title. Stopping only the `cmd.exe` of a current hold window leaves its `wsl.exe` child, which keeps the window open, and step 6 opens a second one. Step 4 now stops `cmd.exe` and `wsl.exe` processes whose command line holds the earlier keeper's `-u root -e sleep infinity`, which the earlier keeper's window matches and the new one does not."
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

# Fixer report, code review round 1

## What changed

- F1: `farmLogonLog` is built from `netdirs.FarmUserName`; the WSL variable name, interop path and kernel release path are exported once from `internal/desktoplauncher`.
- F2: `wslDistro` also reads the kernel release for `microsoft`. Not observed here: the release text of a WSL kernel, and whether the interop entry stays registered in a second distribution.
- F3: `KeepLinger` goes on to `enable-linger` on the "is not logged in or lingering" answer. The recording is from a real run on this machine. Not observed: whether a `wsl.exe -e` call has a logind session.
- F4, F14, F15: Windows script changes. None was run on Windows or PowerShell 5.1.
- F5: the parked-port way forward and the docs name `schtasks /run /tn "lym farm logon"` after `wsl --shutdown`.
- F6: `RootStepScripts.WindowsHost`, printed as `scripts.windows_host`.
- F7: no Windows script is written or named lacking in own-user mode.
- F8, F9, F10, F16, F17: setup order, the missing `lym peer start`, the package claims (also two sentences in `docs/gate-farm.md`), the migration list and the overview.
- F11: the dropped Windows script checks are back.
- F12: a pid file's process counts only with a farm server's command line.
- F13: the units carry `LYM_STATE_HOME` and `XDG_STATE_HOME` when absolute, and quote the program path.

## Red checks

Each test below was run with its covered code broken, failed, and passed after the restore.

- `TestUserUnitsReadEveryRecordedState` (F3): `KeepLinger of a user with no session = false`.
- `TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps` (F7): `Start() lacking = ["Windows script"]; want []`.
- `TestUnitStartsChooseTheUnitOrTheDirectStart/PidFileNamingAnotherProgram` (F12): read as a server outside its unit.
- `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot/WindowsScript` (F11, F15): the forbidden string, the step 4 title match, the hold title and a left `{minutes}` each failed.
- `TestPeerStart` (F6, F13): the unquoted `Environment=` line and a `windows_host` that was the Linux path failed.
- `TestPeerStart/WSL_with_no_distribution_name_is_refused_naming_wsl.exe` (self-check): an own-user machine was refused.
- `TestPeerVerbs` (F9): the note lacked `first run `lym peer start` here`.

## Self-check

- fix-code-consistency, MEDIUM, `reapprovalSteps` lacked `lym peer start`: fixed.
- fix-code-consistency, MEDIUM, the pair and refused-key lines ordered approval ahead of `lym peer start`: fixed.
- fix-code-consistency, LOW, `farmHoldTitle` repeated the `earlierKeeperTask` literal: fixed.
- fix-code-consistency, LOW, the start probes' way forwards ended at `wsl --shutdown`: fixed.
- fix-code-consistency, LOW, the kernel release path was declared twice: fixed.
- fix-code-correctness, LOW, a `tailscale` warning still emptied the address: fixed (merged with the fix-proposal MEDIUM).
- fix-code-correctness, LOW, an own-user machine in WSL was still refused for want of a distribution name: fixed.
- fix-proposal, MEDIUM, the same `tailscale` warning case: fixed.
- fix-proposal, LOW, the migration's approval named no `--hubs`: fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

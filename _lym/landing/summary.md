# A Windows farm comes back after a reboot with no window open

A Windows farm machine used to serve only while the setup script's `lymfarm SSH` keeper window was open.
Closing that window or a reboot left the farm down until the operator ran the script again:
nothing started the WSL keeper at boot, and the port proxy still pointed at the WSL address of the last run, which changes at every WSL start.

The setup script now registers a scheduled task, `lymfarm SSH`, in place of that window.
It starts at every boot, whether or not a user is logged on.
It points the port proxy and firewall rule at WSL's current address and then holds WSL up.
Once WSL stops, it does both again a minute later, so a WSL restart's new address is followed too.
The farm server needs no step of its own: a gate call starts it over SSH once sshd answers.

## What changes

- `internal/gatecli/farmssh.go`:
  - The port-pointing PowerShell moves out of the script into `farmPointPortCommand`, which throws instead of calling `exit 1`, so it can run inside the keeper's loop.
    The script's step 6 runs it as before, so a failure still ends the setup with `Setup failed`.
  - `farmKeeperCommand` is the task's loop: point the port, run `wsl.exe -u root -e sleep infinity`, wait a minute, repeat.
  - Step 7 replaces the keeper window. It stops the running task and every earlier keeper process: a `cmd.exe` whose command line holds `lymfarm SSH`, and a `wsl.exe` running `-u root -e sleep infinity`.
    It then registers the task with `-Force`, which updates it in place, and starts it.
    The task has a startup trigger, an S4U principal at the highest run level, and no time limit.
  - The task's action runs `powershell.exe -EncodedCommand` with the keeper command, which `encodePowerShellCommand` encodes as base64 of UTF-16LE.
    The encoding carries the command's quotes and pipes through the batch line and the task's arguments unchanged.
  - Step 5, the removal of earlier logon tasks, matches only tasks whose action runs `lymfarm-setup.cmd`.
    It no longer matches by the `lymfarm SSH` title, since that title now names the task step 7 keeps.
  - The header comment and the closing `Ready` line say the task keeps the farm up from every boot.
- `internal/gatecli/pair.go`, `internal/gatecli/farmdoc.go`, `internal/lymdirs/dirs.go`: the printed instructions and doc comments no longer ask for a rerun after a reboot or a closed window.
- `docs/gate-farm.md`: describes the task, drops the text saying nothing starts the farm at boot, and says a disk that asks for a PIN at boot still needs someone at the keyboard.
- `internal/gatecli/farm_test.go`: `TestRenderFarmSetupScript` checks the task's stop, registration and start, and that no keeper window opens.
  It decodes the keeper command and checks that it points the port and holds WSL up.
  The old assertion that the script registers no task and no startup trigger is gone, since the requirement is now the opposite.

## Design decisions

- This reverses an earlier choice: the script had stopped registering a logon task because the farm was not wanted up all the time.
  The farm is now meant to come back unattended after a reboot, so the task starts at boot, not at logon.
- The task runs as the user who ran the script, under S4U, so it needs no stored password and runs with no one logged on.
  The WSL distribution belongs to that user, so the task has to run as them.
- The task loops instead of relying on Task Scheduler's restart-on-failure, which does not reliably fire on a non-zero exit code.
  The loop also follows a WSL restart, after which the address changes.
- The script still points the port itself before it starts the task, so a failure shows in the setup's own output.

## To check by hand

The script was not run on a Windows machine.

- On a machine with an open `lymfarm SSH` window, run the new script: the window closes, the task `lymfarm SSH` is registered and running, and the port answers.
- Run it again: the earlier keeper is stopped and one `wsl.exe ... sleep infinity` runs.
- Reboot without logging on and check that the farm answers over SSH.
  S4U sessions have no network credentials and no loaded user profile.
  If `wsl.exe` does not start under S4U on that Windows build, the task logs the error and retries every minute, and the principal would need a stored password instead.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli

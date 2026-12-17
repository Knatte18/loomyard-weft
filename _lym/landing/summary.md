# A Windows farm comes back after a reboot with no window open

A Windows farm machine used to serve only while the setup script's `lymfarm SSH` keeper window was open.
Closing that window or a reboot left the farm down until the operator ran the script again:
nothing started the WSL keeper at boot, and the port proxy still pointed at the WSL address of the last run,
which changes at every WSL start.

The setup script now registers a scheduled task, `lymfarm SSH`, in place of that window.
It starts at every boot, whether or not a user is logged on.
It points the port proxy and firewall rule at WSL's current address and then holds WSL up.
Once WSL stops, it does both again a minute later, so a WSL restart's new address is followed too.
The farm server needs no step of its own: a gate call starts it over SSH once sshd answers.

An existing farm machine gets the task only when the setup script is run there once more.

## What changes

- `internal/gatecli/farmssh.go`:
  - The port-pointing PowerShell moves into `farmPointPortCommand`, which throws instead of calling `exit 1`, so it can run inside the task's loop.
    The script also still runs it directly, so a failure there ends the setup with `Setup failed`.
  - `farmKeeperCommand` is the task's loop: point the port, run `wsl.exe -u root -e sleep infinity`, wait a minute, repeat.
    It appends its errors to `%ProgramData%\lymfarm\keeper.log`.
  - A new step replaces the keeper window.
    It registers the task with `-Force`, which updates it in place, so a failed registration leaves the earlier keeper running.
    It then stops the running task and earlier keeper processes, and starts the task.
    Those processes are a `cmd.exe` whose command line holds `lymfarm SSH` and a `wsl.exe` running `-u root -e sleep infinity`.
  - The removal of earlier logon tasks now matches only tasks whose action runs `lymfarm-setup.cmd`.
    It no longer matches by the title `lymfarm SSH`, which now names the task the script keeps.
  - The task runs `powershell.exe -EncodedCommand`, encoded by `encodePowerShellCommand`,
    so the command's quotes and pipes pass through the batch line and the task's arguments unchanged.
- `internal/gatecli/pair.go`: pairing no longer asks for a rerun after a reboot or a closed window.
  For a machine that already trusts this one's key, it asks for one more run if the last one registered no task.
- `docs/gate-farm.md`, `docs/overview.md` and the doc comments say the same.
  `docs/gate-farm.md` also describes the task and its log,
  and says a disk that asks for a PIN at boot still needs someone at the keyboard.
- `internal/gatecli/farm_test.go`: `TestRenderFarmSetupScript` checks the task's stop, registration and start, and that no keeper window opens.
  It decodes the keeper command and checks that it points the port and holds WSL up.
  The assertion that the script registers no startup task is gone, since the requirement is now the opposite.

## Design decisions

- The script had deliberately stopped registering a logon task, so that the farm was not up all the time.
  The farm is now meant to come back unattended after a reboot, so the task starts at boot, not at logon.
- The task runs as the user who ran the script, to whom the WSL distribution belongs.
  It uses an S4U principal at the highest run level, so it needs no stored password, and has no time limit.
- The task loops itself and does not use Task Scheduler's restart-on-failure.
  The loop also covers a WSL restart, after which the address changes.

## To check by hand

The script was not run on a Windows machine.

- The claim that the farm comes back after a reboot with no one logged on is unverified under S4U.
  It is made in `docs/gate-farm.md`, the script's header and `Ready` line, the pairing message and the comments in `internal/gatecli`.
  Reboot without logging on and check that the farm answers over SSH.
  If `wsl.exe` does not start under S4U, `%ProgramData%\lymfarm\keeper.log` should show `WSL has no address`
  or `netsh did not point port`, and the task may need the account's stored password, set in Task Scheduler.
  A later run of the setup script sets the task back to S4U.
- On a machine with an open `lymfarm SSH` window, run the new script:
  the window closes, the task is registered and running, and the port answers.
- Run it again: the earlier keeper is stopped and one `wsl.exe ... sleep infinity` runs.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli

A revert leaves an already registered task on the farm machine until the older setup script, which removes it by name, runs there.

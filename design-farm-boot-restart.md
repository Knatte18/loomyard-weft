# A Windows farm comes back after a reboot with no window open

`farm-boot-restart` · Task · enhancement, farm, deploy, docs · running · Code-Burler-Review

## Problem

A Windows farm machine serves only while the setup script's `lymfarm SSH` keeper window is open (`internal/gatecli/farmssh.go`, the Windows batch script).
Closing that window or a reboot leaves the farm down until the operator runs the script again,
since nothing starts the WSL keeper at boot and the port proxy points at WSL's address of the last run,
which changes at every WSL start.
The farm server itself needs no step: a gate call that may send tier runs to the farm starts it over SSH, at most once a minute,
and sshd starts with the distribution under systemd.

## Change

- The Windows setup script registers a Task Scheduler task that runs at startup, whether or not a user is logged on,
  and replaces the keeper window: it keeps WSL up and points the port proxy and firewall rule at WSL's current address.
- A rerun of the script updates that task in place and stops an old keeper window, so one keeper runs.
- The script's closing line and `docs/gate-farm.md` say the farm comes back after a reboot with no window,
  and drop the text saying nothing starts it at boot.
- A machine whose disk asks for a PIN at boot still needs the operator at the keyboard; the docs say so in one line.

## Tests

Extend the existing render test of the Windows setup script in `internal/gatecli` with the task's registration and the proxy step;
no new test file.

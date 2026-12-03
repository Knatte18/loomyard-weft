# One script on Septim, and lym on Neve starts the farm over SSH

`septim-ssh-shortcut` · Task · enhancement, farm, gate · running · Code-Burler-Review

## Seen (2026-12-01)

Reaching WSL2 on Septim from Neve over SSH took the operator many hand steps across a root WSL shell and an admin PowerShell.
Under NAT, WSL's address changes at each restart, so the port proxy goes stale after a reboot,
and WSL shuts its VM down soon after its last process ends.

## Done by hand (2026-12-02)

The operator's `neve-tilgang.cmd` now does the Windows side once and again at every logon:
`vmIdleTimeout=-1`, systemd, sshd on port 2222 with Neve's key for root, a minimized "Neve SSH" window that keeps WSL up,
the port proxy to WSL's current NAT address with its firewall rule, and a logon task.
Septim keeps NAT networking; mirrored is ruled out as too slow (operator).

## Operator decision (2026-12-02)

The operator runs ONE script on Septim, and lym on Neve does all the rest over SSH, starting the farm included.
When Septim's WSL answers `ssh -p 2222 root@septim.lan`, lym may use it as the farm; when it does not, the gate runs on Neve.
Sleep and wake need no handling: the operator shuts Septim down when it is not in use.

## Idea

- lym ships the Septim script, so `lym gate farm pair` prints or writes it instead of the operator keeping a copy.
- lym on Neve installs or updates `lymfarm` in the WSL distro over that SSH and starts it there, so it dials Neve's listener;
  no desktop shortcut or paste on Windows is needed.
- lym starts it when the gate wants the farm and Septim answers, and finds a farm already running.

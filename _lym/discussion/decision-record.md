## Goal

```markdown
## Operator decision (2026-12-25)

The operator turns the farm on a Windows machine on by hand.
Nothing lym registers in Windows may start the farm, or WSL, at a logon, at a start of Windows or on a timer.
A disabled logon trigger is not enough: the operator had the task `lym farm logon` deleted for it.
One script starts WSL and the farm, and the operator turns the farm on and off with it.

## In place on Septim by hand (2026-12-25)

- `C:\Users\henri\lym-farm\farm.ps1`, which the desktop shortcut `Farm on-off` runs as administrator.
  It starts WSL, points both ports at it, shows the farm window and feeds the tailnet status while the window is open.
  Run while the farm is on, it asks and then runs `wsl --shutdown`.
- Both scheduled tasks are deleted.
- The farm connected to Neve about 8 seconds after a start, and the second run stopped WSL.
  Both were run over SSH; the shortcut, the administrator prompt and closing the window with its X were not tried there.

lym's setup script should make this itself, and a run of it must not bring the tasks back.

## What is wrong

The Windows setup script in `lymnet/peerengine/windowssetup.go` registers two scheduled tasks that start WSL unasked:

- `lym farm logon` has a trigger at the operator's logon, and each run of the script registers it with that trigger again.
- `lym tailnet feed` runs at the logon and each minute, and pipes the tailnet status into `wsl.exe -d <distro>`.
  That starts a stopped distribution, and systemd there starts the peer service and with it the farm.
  So the farm comes up within a minute of a logon, and comes back within a minute after the operator stops WSL.

## Wanted

- On a machine that runs tier runs, the farm and WSL start only when the operator starts them, with one double-click and no command to type.
  The script makes that way to start, such as a desktop shortcut.
- The start does what the task `lym farm logon` does today: the window, the SSH port and the discovery port.
- The tailnet feed works while the distribution runs, and never starts it.
- Once the operator stops WSL it stays stopped until they start it.
- A run of the new script removes the triggers and tasks an earlier script registered.
- `docs/gate-farm.md` says how the farm is started and stopped, and no longer says that it comes back at a logon.

## Notes

- A machine that joined with `--send` alone gets the feed and a logon step for the discovery port from the same script:
  neither may start WSL there either.
- `wsl.exe --list --running` names the running distributions and is expected to start none; check that before relying on it.
- The held task `wsl-lan-announce` changes the same script.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class scope, severity BLOCKING, open in rounds 1)
  - F8 (class decision, severity LOW, open in rounds 1)
  - unconnected-tailscale-blocks-farm-on (class design, severity MEDIUM, open in rounds 1)
  - wakeup-list-stale-address-wait (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-a16bc9 -->
- Ruled by arbiter on 2026-12-25, on finding F8, at round 1 at Code-Bouncer of run farm-explicit-start: Keep the code: the reading of WSL's source is the check the entry asks for, confirmed at microsoft/WSL commit 0629695b, where \`wsl.exe --list --running\` only enumerates registrations and running instances and starts neither a distribution nor the VM; it was not tried on Windows.
<!-- /lym:ruling arbiter-r1-a16bc9 -->

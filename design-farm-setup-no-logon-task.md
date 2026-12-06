# The farm setup script starts nothing at logon and removes the logon tasks earlier setups made

`farm-setup-no-logon-task` · Task · bug, farm, gate, docs · running · Code-Burler-Review

## Seen (operator, 2026-12-06)

On the farm machine septim, two scheduled tasks lym's farm setup made start at every logon:
`lymfarm SSH`, which step 9 of the setup script `lym gate farm pair` writes (`farmSetupTitle` in `internal/gatecli/farmssh.go`) registers,
and `Neve SSH to WSL`, which no lym code names: an earlier setup by hand made it, and the operator removed both by hand on 2026-12-06.
The operator never agreed that the farm starts at logon, and does not want the farm up all the time.

## Decision (operator, 2026-12-06)

- The farm starts only when the operator runs the setup script by hand. Nothing lym writes starts it at boot or logon.
- There is one script, the one `lym gate farm pair` writes. It registers no scheduled task, and drops the "run again at every logon" step and its lines in the script's header.
- Each run of the script unregisters every scheduled task an earlier lym farm setup registered,
  `lymfarm SSH` and any task whose action runs a `lymfarm-setup.cmd`, and says which it removed.
- `docs/gate-farm.md` says the farm runs only while the script's keeper window is open, and that a reboot leaves it down until the script runs again.

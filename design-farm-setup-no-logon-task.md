# The farm setup script starts nothing at logon and removes the logon tasks earlier setups made

`farm-setup-no-logon-task` · Task · bug, farm, gate, docs

## Seen (operator, 2026-12-06)

On the farm machine septim, two scheduled tasks lym's farm setup made start at every logon:
`lymfarm SSH`, which step 9 of the setup script `lym gate farm pair` writes (`farmSetupTitle` in `internal/gatecli/farmssh.go`) registers,
and an earlier one named after the hub machine (`Neve SSH`), left by an earlier root-paired setup.
The operator never agreed that the farm starts at logon, and does not want the farm up all the time.

## Decision (operator, 2026-12-06)

- The farm starts only when the operator runs the setup script by hand. Nothing lym writes starts it at boot or logon.
- There is one script, the one `lym gate farm pair` writes. It registers no scheduled task, and drops the "run again at every logon" step and its lines in the script's header.
- Each run of the script unregisters every scheduled task an earlier lym farm setup registered,
  `lymfarm SSH` and the earlier hub-named `<machine> SSH` task alike, matched by the task's action running a `lymfarm-setup.cmd` or the old setup script, and says which it removed.
- `docs/gate-farm.md` says the farm runs only while the script's keeper window is open, and that a reboot leaves it down until the script runs again.

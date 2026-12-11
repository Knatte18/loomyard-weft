# Add beam.gate_host farm-first and show it in the README's Farm row

`beam.gate_host` and `lym gate test --host` take a new value, `farm-first`, beside `auto`, `local` and `farm`.
It sends a run of tier1 or above to the farm whenever the farm has free slots for it,
and keeps this machine's pool as the reserve, so its slots stay free for tier0.
`auto` can keep such a run here while a farm slot is idle, because it picks the earlier expected finish.

In the board README's hub settings table, the Farm row no longer reads on or off.
It reads `off` while `gate.farm.enabled` is false, else the root's `beam.gate_host`, each with the place that set it.

## Design decisions

- **Free slots decide, not finishes.**
  The farm's queue report must show as many free slots as the run asks for, no hold,
  and no other request of the run's priority or above queued.
  A queued request of lower priority does not block.
- **A full farm falls back to the `auto` weighing.**
  The run still waits on the farm when it is expected to finish there no later than here.
- **A run waiting here moves** at the first re-weighing that finds free farm slots.
  The tenth-of-finish margin that `auto` requires for a move does not apply to it.
- **Tier0 weighs as under `auto`.**
  A tier that cannot go to a farm is placed as before, and so are `auto`, `local` and `farm`.
- **The decision is recorded.**
  The run record's placement choice carries `farm_first`, as does the placement log line.
  `lym gate report` rows gain `farm_first_runs`.
- **The board files now depend on `beam.gate_host`**, which `BoardSettingKeys` lists.

An older binary refuses `farm-first` as an unknown `beam.gate_host` value.
Update every machine that reads the setting before setting it,
and unset it before reverting this change.

## To check by hand

- How `lym gate report` shows farm-first placements (`internal/gatecli/report.go`):
  `farm_first_runs` counts only runs placed on the farm for its free slots.
  A farm-first run that fell back to the weighing is not counted, so check that this limit is acceptable.
- No test added here drives `farm-first` against a connected farm.
  On one, check that a tier1 run goes to a free slot,
  and that a run waiting here moves over when a slot frees and prints the move line from `internal/gatecli/farmchoice.go`.

## Merge danger

**Door:** two-way
**Blast radius:** gate

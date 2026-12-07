# Farm pair warns when a Python hub prime has no venv to read the toolchain from

`farm-pair-venv-warning` · Task · enhancement, gate, farm

Depends on: [`farm-pair-per-host`](design-farm-pair-per-host.md)

## What was seen (2026-12-07)

Pairing the Python hub `pyt` with the septim farm, `lym gate farm pair` succeeded while the hub's prime had no `.venv`.
Without it the listener reads no Python toolchain, so every tier run would have stayed on the local host with no word why.
pyt:orch found it only by reading `python-hub.md` and built the venv with `gate.build`'s own command.

## Idea

`lym gate farm pair`, and a gate call that keeps a tier local for the same reason,
names the missing toolchain source for a farm language and the command that makes it.

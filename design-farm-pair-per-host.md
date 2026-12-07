# Pair the gate farm once per host machine, not per hub

`farm-pair-per-host` · Task · enhancement, farm, gate · running · Code-Burler-Review

## What was seen

`lym gate farm pair` pairs one hub with a farm:
it writes a per-hub `.lym/farm/lymfarm-setup.cmd`, which the operator runs on the farm host by hand.
A second hub on the same machine needs its own script run on the farm host again,
though what the farm host must trust is the same for both: one SSH key per machine.
The per-hub parts, the farm token, the listen address and the packages, could travel over that SSH link.

## Idea

Pair once per host machine:
the farm host trusts the machine's SSH key once, through one setup script run by hand.
A new hub on a paired machine reuses that pairing and sets up its own token, listener and packages over SSH,
with no new script on the farm host.
`docs/gate-farm.md` then describes the per-machine pairing and the per-hub step.

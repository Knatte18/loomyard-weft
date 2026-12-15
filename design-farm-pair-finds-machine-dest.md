# Let lym gate farm pair find the paired farm machine without --ssh

`farm-pair-finds-machine-dest` · Task · bug, farm · running · Code-Burler-Review

## Seen

On Neve, `lym gate farm pair` on the lyt hub, with `gate.farm.ssh` empty, refused:
"gate.farm.ssh is empty, and no farm machine this machine is paired with records its SSH destination".
Yet `~/.local/state/lym/farm-machines/100.106.191.82-2222/machine.json` records a pairing with keys and packages for two hubs.
The record holds no SSH destination field; only its directory name carries host and port.
The same call with `--ssh ssh://lymfarm@100.106.191.82:2222` paired at once, the farm already trusting the key (2026-12-15).

## Idea

Record the destination in `machine.json` at each pairing, and read it there, or from the directory name for a record that lacks it,
so a second hub on a paired machine pairs without `--ssh`, as the verb's help promises.

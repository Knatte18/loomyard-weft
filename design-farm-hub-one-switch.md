# One switch per hub for farm runs: retire four gate.farm keys, and finish the gate farm guide

`farm-hub-one-switch` · Task · enhancement, gate, farm, config, cwd, docs · starting · Worktree-Create

Decision record: [Sketch](decision-farm-hub-one-switch.md)

Depends on: [`peer-lan-and-relay`](design-peer-lan-and-relay.md)

Filed from the Sketch `peer-one-opt-in`.

Takes: From the parts before it: gate.farm.listen, gate.farm.transport and gate.farm.ssh with no reader left, and gate.farm.peers read by placement alone.
Delivers: D12: whole. The four keys leave the template with a load warning for each, placement weighs every farm that takes this machine's runs, equal candidates go by machine name, lym gate farm throttle names a farm by its machine name, and each hub with gate.farm.enabled true gets the one mail.
The docs on the split's work as a whole: docs/gate-farm.md as one guide for a tailnet machine, an SSH machine and a WSL farm, and the lines of docs/overview.md and the language guides that name a removed verb or key.
Exports: The config reinterpretation of gate.farm.enabled in internal/gateslot, registered by internal/configreg and run by the hub's reconcile.

The part changes these packages:

- internal/gateslot (about 220 changed lines)
- internal/configreg (about 30 changed lines)
- internal/gatecli (about 150 changed lines)
- internal/peercli (about 30 changed lines)
- internal/hubview (about 20 changed lines)
- internal/viewcli (about 20 changed lines)
- internal/hubgeom (about 20 changed lines)
- cmd/lym (about 30 changed lines)
- lymnet/farmcore (about 60 changed lines)
- docs (about 350 changed lines)

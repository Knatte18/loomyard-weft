# Placement across connected peers, and keep-off by language row

`peer-placement-keep-off` · Task · feature, farm, gate, process · starting · Worktree-Create

Decision record: [Sketch](decision-peer-placement-keep-off.md)

Depends on: [`peer-ssh-entry-link`](design-peer-ssh-entry-link.md)

Filed from the Sketch `lym-peer-mesh`.

Takes: The decision record's D7 whole, on peer-ssh-entry-link's listener holding one connection per peer and peer-link-core's refusal cause with the time it was first reported.
Delivers: `auto`, `farm-first` and `farm` over this machine and every connected peer the hub names, ties broken by `gate.farm.peers` order, the next connected peer tried before this machine; `lym peer keep-off <row>|all` and `--remove` writing the D1 record and the policy file, refused like `approve` and denied by the shell guard; the pairing naming the hub's `gate.scoper` row; the server refusing leases and a row-less pairing for a kept-off row, with a Provision down cause and a refusal cause; no local fallback for a kept-off row, a refusal past `RedialGrace` counting as unable to take the run, and the failure cause with its way forward; `RunBar` tiers, `beam.gate_host: local` and a switched-off hub running here; `lym peer list` naming each hub and beam keep-off does not move.
Exports: placement facts over a list of peers in `internal/farmcore`, read by `internal/gateslot`'s chooser here; `lym peer keep-off`, called by the operator from a shell; the pairing's row field, written by `internal/gatecli` and read by `internal/farmserve` here.

The part changes these packages:

- internal/farmcore (about 650 changed lines)
- internal/gateslot (about 450 changed lines)
- internal/gatecli (about 350 changed lines)
- internal/peerengine (about 120 changed lines)
- internal/peercli (about 120 changed lines)
- internal/farmserve (about 200 changed lines)
- internal/farmwire (about 30 changed lines)
- internal/shellguard (about 30 changed lines)

# Peers approved on both sides: the peer record, offer tokens, hub peer lists and the server's per-peer policy

`peer-link-core` · Task · feature, farm, gate, cwd, process · running · Plan-Burler-Review

Decision record: [Sketch](decision-peer-link-core.md)

Filed from the Sketch `lym-peer-mesh`.

Takes: The decision record's D1 to D4. D1: every clause except the forced-command line `revoke` removes on a sender and the forced command that refuses a revoked peer, which peer-ssh-entry-link builds; `revoke` on a farm-user machine still says the key stays until the peer setup script reruns. D3: every clause; the down cause names the peer setup script, which peer-ssh-entry-link builds. D4: every clause except the policy directory the peer setup script makes, which peer-ssh-entry-link builds; `lym peer serve on --own-user` records the mode here and peer-own-user-runner starts the server on it.
Delivers: The `lym peer` cobra subtree with `offer`, `approve` (with `--offer`, `--hubs`, `--slots`), `revoke`, `list` and `serve on|off` (`--own-user` recorded), refused inside a tent and under `LYM_STRAND_NAME` with the way forward, and denied to agents by the shell guard. The machine-wide peer record under the user state dir with per-hub loopback ports pinned from a `lymdirs` range, per-peer SSH keys in the credential dir, and the offer token checked against `lymrelease.Trusted`. D4's policy file, rewritten by every verb that changes it and reread by the server at every lease; per-peer hub origins and slot caps in the scheduler; a refusal cause in the queue report, apart from the slot count and `Hold`, which the listener mirrors with the time it was first reported. Pairings name the peer and the hub's origin; the server drops a pairing an earlier build stored at every start. The new `gate.farm.peers` key with a machine override; `gate.farm.ssh` matched to the D1 entry by user, host and port; the one-farm pairing rule in `internal/gatecli/farmmachine.go` removed; the farm down causes D3 names.
Exports: `lym peer` subtree, called by the operator from a shell; the peer record and policy file writers in `internal/peerengine`, called by the `lym peer` verbs here; the policy file reader, called by `internal/farmserve` at every lease here; `gate.farm.peers`, read by `internal/gatecli` farm routing here; the queue report's refusal cause field, written by `internal/farmserve` and mirrored by `internal/farmlisten` here, read by placement in peer-placement-keep-off.

The part changes these packages:

- internal/peerengine (about 1300 changed lines)
- internal/peercli (about 600 changed lines)
- internal/lymdirs (about 60 changed lines)
- cmd/lym (about 40 changed lines)
- internal/shellguard (about 60 changed lines)
- internal/gateslot (about 150 changed lines)
- internal/farmwire (about 120 changed lines)
- internal/farmserve (about 700 changed lines)
- internal/gatecli (about 550 changed lines)
- internal/farmcore (about 100 changed lines)
- internal/testkit/farmkit (about 100 changed lines)
- internal/farmlisten (about 80 changed lines)

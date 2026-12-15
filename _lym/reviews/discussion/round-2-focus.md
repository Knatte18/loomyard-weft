---
round: 2
exclude_lenses: []
focus:
  - "Peer identity in farm-user mode: the farm user's login line is `restrict,port-forwarding <key> lymfarm` with no forced command (internal/gatecli/farmssh.go), and a pairing names no machine or origin (internal/farmwire/pairing.go). Does the decision record tie each login and lease to one peer a shared farm user cannot forge, and state what a revoked peer can still do, so D1, D3 and D4 Bounds hold?"
  - "The D3 carry-over of an existing `gate.farm.ssh` farm machine: does it keep the both-sides approval the Goal and the PATTERN-gate-farm text require, and what ends it (revoke, serve off, slot cap, missing policy directory, hub matching by origin)?"
  - "Own-user mode confinement: a run under the operator's uid with only home masked. What stays readable outside home (repositories under /srv or /data, /mnt/c), and which RAM root can the operator's user create outside every mask, named through lymdirs?"
  - "Relay and forced command (D5): does it check the right approvals and `gate.farm.enabled`, serve every hub of a sender that names the runner, carry the serving mode in the token, remove its authorized_keys line on the machine that wrote it at revoke, and refuse `lym peer link` inside a tent or outside sshd?"
  - "Grant verbs on a machine without tenting: what bounds `lym peer approve`, `serve on --own-user` and `keep-off` against an agent session when the tent refusal does not apply?"
  - "D7 keep-off placement: does a run wait or fail when no listed peer is connected yet or all are at cap?"
---

Round 1 findings in every lens were gating, so no lens is excluded.

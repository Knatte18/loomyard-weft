# Arbiter circling verbs are refused: no attempt holds the stop

`arbiter-verbs-refused-no-hold` · Task · bug, arbiter, loom · running · Code-Burler-Review

## Seen (2026-12-03)

An arbiter that chose `lym loom circling accept` or `continue` was refused with
"the caller is the run's arbiter, but no arbiter attempt holds the stop at Code-Bouncer, so the run's parent holds it",
and handed the stop on.
Four runs on this hub: `gate-tier-local-only`, `account-pick-admission` (round 1), `pacing-five-hour-only`
and `septim-ssh-shortcut`, each within its attempt's 30-minute deadline.
Every verb an arbiter tried after 2026-12-02 19:38 local time in the 40 newest landed runs was refused this way.
The refusal came with `8a6906214`; `settlerRefusal` in `internal/loomcli/circling.go` reads the arbiter in-flight marker.
The cause is not traced.

Report: `docs/research/stop-classes-remeasure.md`.

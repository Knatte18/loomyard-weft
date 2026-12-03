# Gate tier 3 runs on this machine, never on the farm

`gate-tier3-runs-local` · Note · bug, gate, farm

## Seen (2026-12-03)

`lym gate test --tier 3 ./internal/kwinplace -- -run TestContract_` failed at once in both tests:
`exec: "kscreen-doctor": executable file not found in $PATH`.
Tier 3 in the hub's `gate.yaml` carries no `farm: false`, unlike tier 0 and tier 4, so the gate sent it to the farm.
A farm run builds its env from scratch (`internal/farmserve/runner.go`) and drops the session bus,
and the farm machine has no Plasma session and no `kscreen-doctor`.
With `--host local` both contract tests passed on Neve (Plasma 6.6.6 Wayland).

## Idea

Tier 3 holds tests run by hand that need this machine's desktop session, session bus or logged-in tools,
so it runs local: `farm: false` on `tiers.tier3`, set with `lym config gate` from the prime.

# Farm host runs tiers with its own -p and GOMAXPROCS

`farm-own-parallel-settings` · Note · enhancement, gate

Depends on: [`farm-provisioning`](design-farm-provisioning.md)

## Seen (2026-12-01)

Septim's gate measure (`docs/research/gate/septim-gate-measure.md`) ran with Neve's tier environment, `-p=4` and `GOMAXPROCS=4`.
Septim has 16 threads and used about 6 of them; `tier1` took 136 s against Neve's 170–237 s, and `tier2` 80 s against 82–100 s.
The tier settings are sized for the hub machine and travel unchanged to a farm host.

## Idea

A farm host carries its own parallel settings for each tier, `-p` and `GOMAXPROCS`, beside its registration,
defaulting to its thread count rather than the hub machine's tier values.
Measure `tier1` and `tier2` on Septim again with those settings, the build cache warm and `jq` installed,
and record the figures in the same report.

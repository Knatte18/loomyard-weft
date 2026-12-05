# Trial: farm run time over the guest network against the home LAN

`septim-farm-trial` · Note · research, farm

## Seen (2026-12-03)

`farm-over-private-net` built the private-network listener (`lym gate farm pair --listen`) and the per-hub tree store,
so a farm run sends a pack of missing tree objects plus the changed files.
Its measurement was dropped from the run, since it needs a caller away from the home LAN.

## Setup (operator, 2026-12-05)

Neve and septim's Windows host join one Tailscale tailnet, and the hub pairs the farm over the tailnet addresses (`docs/gate-farm.md`).
OSL46 takes no part.

## Idea

Run one tier of one package, tier1 of `./internal/reedengine`, on the farm twice from Neve:
once with Neve on the home Wi-Fi, once with Neve on the operator's phone as a mobile hotspot, both over the tailnet.
Read `TransferSec` and `WallSec` from each run record and compare.

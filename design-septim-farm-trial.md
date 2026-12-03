# Trial: farm run time over the guest network against the home LAN

`septim-farm-trial` · Note · research, farm

## Seen (2026-12-03)

`farm-over-private-net` built the private-network listener (`lym gate farm pair --listen`) and the per-hub tree store,
so a farm run sends a pack of missing tree objects plus the changed files.
Its measurement was dropped from the run, since it needs Neve away from the home LAN.

## Idea

The operator runs one tier of one package, such as tier1 of `./internal/reedengine`, on the farm twice:
once with Neve on the home LAN, once on the work guest network or mobile data over the tailnet.
Read `TransferSec` and `WallSec` from each run record and compare.

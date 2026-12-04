# Flaky: loomcli smoke status strand across driver seeds

`flake-loomcli-smoke-status` · Task · bug, loom · running · Code-Burler-Review

## Seen (2026-12-03, landing gates on main)

`internal/loomcli` `TestSmokeStatusStrandAcrossDriverSeeds` failed in tier2 of two landing gates, then passed on a rerun of the same head:
`farm-dotnet-exec-denied`'s verify at 20:01 UTC+1 and `stays-local-claim-and-test`'s at 20:47 UTC+1.
Each failure costs a landing a same-head rerun under the parent lock.

## Idea

Find the timing the test or its subtests depend on and make it deterministic.

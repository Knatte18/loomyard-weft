# The farm builds a shared_build hub once per gate call

`farm-build-once-per-call` · Task · enhancement, gate, farm

Depends on: [`farm-shared-build-tier`](design-farm-shared-build-tier.md)

## Seen (2026-12-04, farm-shared-build-tier Code-Bouncer round 1, F3)

Every farm run of a `shared_build` tier runs the whole hub build first, a budget re-run on the farm included (`internal/gatecli/farmroute.go`).
The farm keeps no build output between runs, so a gate call that sends two such tiers to the farm builds twice there.

## Idea

Keep the shared build on the farm across the runs of one gate call, so the farm builds once per call and later runs reuse it.
Show it with a call that sends two `shared_build` tiers to the farm and builds once.

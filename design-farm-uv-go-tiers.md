# Stop farm tiers rerunning in full on the local machine when uv is missing

`farm-uv-go-tiers` · Task · bug, gate

Depends on: [`farm-pair-venv-warning`](design-farm-pair-venv-warning.md)

## What was seen (2026-12-07)

On loomyard's own hub every tier1 and tier2 gate call that includes `internal/gatecli` ran twice:
first on the septim farm, then in full on Neve.
The farm run skipped `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` because `uv is not on PATH` there,
and `placeRun` (`internal/gatecli/farmroute.go`) reruns the whole tier locally when a farm run skipped tests for a missing program.
The farm sends `uv` only with a Python hub's toolchain, so a Go hub's tiers never have it.
With several runs in flight this kept Neve at a load of 40 to 76 on 12 cores while septim stood idle.

## Idea

- The farm sends every program a tier's tests need, `uv` included, whatever the hub's language,
  so a Go hub's tier finds `uv` on septim.
- A farm run that skipped tests for a missing program reruns only those tests locally, never the whole tier.

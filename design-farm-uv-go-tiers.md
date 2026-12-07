# Stop farm tiers rerunning in full locally when a test is skipped for a missing tool or capability

`farm-uv-go-tiers` · Task · bug, gate · starting · Worktree-Create

Depends on: [`farm-pair-venv-warning`](design-farm-pair-venv-warning.md)

## What was seen (2026-12-07)

On loomyard's own hub every tier1 and tier2 gate call that includes `internal/gatecli` ran twice:
first on the septim farm, then in full on Neve.
The farm run skipped `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` because `uv is not on PATH` there,
and `placeRun` (`internal/gatecli/farmroute.go`) reruns the whole tier locally when a farm run skipped tests for a missing program.
The farm sends `uv` only with a Python hub's toolchain, so a Go hub's tiers never have it.
With several runs in flight this kept Neve at a load of 40 to 76 on 12 cores while septim stood idle.

The operator installed `uv` in septim's `/usr/local/bin` by hand as a stopgap (2026-12-07).
The same happened with `node` right after:
`TestVitestJUnitContract` (internal/gatecli) and `TestNPMLockInstallsOfflineFromTheRunsOwnCache` (internal/farmserve)
skipped on the farm for `node is not on PATH`, and each sent its whole tier back to Neve.

In a second case (issue #420), `lym gate test` on a farm host answered green while `TestArea` was skipped there,
since the host has Landlock ABI 3; only `--host local` showed the test failing.
A gate on a host unable to run a test reported the same green as one that ran it.

## Idea

- The farm sends every program a tier's tests need, `uv` and `node` included, whatever the hub's language,
  so a Go hub's tier finds them on septim without a hand install.
- A farm run that skipped tests for a missing program or a missing host capability, such as a Landlock ABI,
  reruns only those tests locally, never the whole tier, and the gate's answer names the tests it moved.

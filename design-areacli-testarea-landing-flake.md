# Eleven TestArea subtests in internal/areacli failed a landing gate and passed on a second run

`areacli-testarea-landing-flake` · Task · bug, gate

Depends on: [`python-scoper`](design-python-scoper.md), [`pytest-counter`](design-pytest-counter.md), [`python-red-first`](design-python-red-first.md), [`python-farm-toolchain`](design-python-farm-toolchain.md), [`python-farm-deps`](design-python-farm-deps.md), [`python-plan-glyphs`](design-python-plan-glyphs.md), [`gate-target-list-read-cost`](design-gate-target-list-read-cost.md), [`farm-build-store-timing`](design-farm-build-store-timing.md), [`farm-rerun-void-skips-build`](design-farm-rerun-void-skips-build.md)

## Seen (board tidy 20261205T111428Z)

In the `gocache-trim-auto` landing, eleven `TestArea` subtests in `internal/areacli` (tier2) failed the landing gate and passed on a second run of the same head, so no fixer ran.

## Idea

Find what makes them fail under the landing gate's load, such as a timeout, a shared resource or a race, and make them hold on the first run.
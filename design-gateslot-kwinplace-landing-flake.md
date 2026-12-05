# TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld and TestAcquireWithin failed a landing gate and passed on a second run

`gateslot-kwinplace-landing-flake` · Task · bug, gate

Depends on: [`python-scoper`](design-python-scoper.md), [`pytest-counter`](design-pytest-counter.md), [`python-red-first`](design-python-red-first.md), [`python-farm-toolchain`](design-python-farm-toolchain.md), [`python-farm-deps`](design-python-farm-deps.md), [`python-plan-glyphs`](design-python-plan-glyphs.md), [`gate-target-list-read-cost`](design-gate-target-list-read-cost.md), [`farm-build-store-timing`](design-farm-build-store-timing.md), [`farm-rerun-void-skips-build`](design-farm-rerun-void-skips-build.md), [`areacli-testarea-landing-flake`](design-areacli-testarea-landing-flake.md)

## Seen (board tidy 20261205T111428Z)

In the `area-abi9-proof` landing, `internal/gateslot TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` and `internal/kwinplace TestAcquireWithin` (tier2) failed the landing gate and passed on a second run of the same head.

## Idea

Find the timing either test depends on under load and make it hold on the first run.
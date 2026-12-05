# Farm: the shared build store gatecli-farm-shared-toolchain left unbuilt

`farm-shared-build-store` · Task · enhancement, farm, gate · starting · Worktree-Create

Depends on: [`card-gate-tier0-only`](design-card-gate-tier0-only.md)

## Seen (board tidy, 2026-12-05)

`gatecli-farm-shared-toolchain` (`d300ca2e2`) landed a shared toolchain parent only.
The shared build store its goal asked for is not built: its Code-Review left the finding `shared-build-store-not-built` open,
and the run took no timing before and after.
`lym report landed --slug gatecli-farm-shared-toolchain --extract` prints its record and landing summary.

## Idea

Build the shared build store on the farm, so farm tier runs of different tasks reuse one another's build output,
and record the before and after time of one farm tier run beside it.

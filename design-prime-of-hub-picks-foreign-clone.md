# PrimeOfHub takes a foreign clone in the hub directory for the prime

`prime-of-hub-picks-foreign-clone` · Task · bug, fabric · running · Code-Burler-Review

## Seen

On 2026-12-20, `lym machine start` failed for hub ten: `lym beam start --all in /home/knatte/Code/tenter-LYMHUB/loomyard-frozen` ... `path does not exist or is not a directory: .../loomyard-frozen-weft`.
The ten hub holds `loomyard-frozen`, a standalone clone of the loomyard repository, beside its prime `tenter`.

## Cause

`hubgeom.PrimeOfHub` (`internal/hubgeom/primeofhub.go`) reads the hub directory in name order and returns the main worktree of the first child that resolves as a worktree.
`loomyard-frozen` sorts before `tenter` and is its own main worktree, so lym takes it for the prime.

## Wanted

- `PrimeOfHub` takes only a child of the hub's own repository, as the hub registry records it, or one that has a weft sibling, and skips any other git checkout in the hub directory.
- When two children both claim to be the prime, the error names both rather than picking one by name order.

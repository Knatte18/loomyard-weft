# fabricengine: run the slowest integration tests in parallel

`internal/fabricengine` was the slowest package of the integration suite in the 2026-11-29 bench (`docs/research/gate/septim-gate-bench.md`: 65 of 69 s),
and an earlier shard report (`docs/research/speed/fabricengine-shards-2026-11-09/report.md`, on a loaded machine) found most of its wall in serial top-level tests.
Neither figure is from the current code.
Two things kept tests out of the parallel phase or made them slow: a push recorder that replaced a process-wide seam, and a per-row cost of git processes in `TestAnchorChange`.
This change removes both, in test code only.
No production code changes.

## What changes

- The push recorder no longer swaps `spawnDetachedPushFn` for the whole process.
  `export_test.go` now points the seam at `recordOrSpawnPush` once, in `init`.
  A test registers a recorder for a directory it owns with `RegisterPushRecorderForTest(t, root)`.
  A push whose weft or warp path lies under that root is recorded, and every other push is spawned as in production.
  The root is also registered under its link-resolved spelling, and the registration is dropped on cleanup.
  `SwapPushRecorderForTest` is renamed `RegisterPushRecorderForTest`, since it no longer swaps anything.
- The commit, partial-commit, status-push and marker-reconcile tests are now `t.Parallel()` at the top level,
  and the rows of the commit and marker-reconcile tests are parallel too, including the `AddAdoptsABranchWithNoUsableMarkerAtItsContentsAnchor` rows.
  Every test or row that records pushes registers a recorder under its own fixture root, so the recorders do not see one another's pushes.
  The `AddAdopts…` rows record no pushes and register nothing.
  The rows of `TestSpawnStatusPush` share one hub and one recorder, so they still run in turn.
- `TestAnchorChange` rows that moved the pair `mover` each added it to a fresh hub copy, which cost a run of git processes per row.
  A registered template, `anchorMoverTemplate`, now holds the pair, forked after `sub/` and `other/` were committed as before,
  so each row copies it with `newMoverHub`.
- The teardown-lock tests only switch to `RegisterPushRecorderForTest`; they gain no `t.Parallel()`.

## Design decisions

- A registry keyed by directory, not a per-test seam swap, because the seam is a package-level variable and a swap serialises every test that records.
- The registry matches a request by whether its weft or warp path lies under a registered root.
  A test that records pushes must therefore keep its fixtures under the root it registers.
- Splitting the package is left out: the serial phase is cut first, as an earlier shard experiment on a loaded machine pointed at fewer git processes and fewer serial tests rather than more shards.

## To check by hand

No before and after timing of the package was taken for this change, so the speed-up is not measured.
Compare `internal/fabricengine`'s integration wall time with and without the change on a quiet machine,
and run it with `-race` and a high `-count` to look for a recorder that catches another test's push.

## Merge danger

**Door:** two-way
**Blast radius:** fabricengine

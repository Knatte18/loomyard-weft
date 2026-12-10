# Gate fixer reply 1

## Fixed

- `internal/dobbyengine.TestToldGeometryInvariant_AllowlistOnly`:
  commit e625cac77 made `pushsummary.go` import `internal/fabriccore` and `internal/fabriclayout`,
  so the board's owed line can name its way forward through `fabriccore.PushStep`.
  Both are leaf packages that do no I/O,
  and neither imports `internal/lymcwd` or a CLI package, directly or through another package (checked with `go list -deps`).
  This means the Told-Geometry Invariant holds.
  I added both to `dobbyengineAllowedImports` and left the product code alone.
  Commit a52457f72.

## Verification

- The failing test passes on its own.
- `lym gate test --gate darn-write` passes: tier1 4554 passed, 0 failed; guard tier0 202 passed, 0 failed.

## Left

None.

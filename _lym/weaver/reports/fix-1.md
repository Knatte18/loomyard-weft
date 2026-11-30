# Fix 1

## Fixed

- `internal/lymcwd.TestEnforcement_LocationLiterals/tree-scan`:
  `buildPartsPlanTables` in `internal/shuttleparity/seattables.go` now gets its stand-in `Location` from `lymcwd.NamedWorktree` instead of a composite literal.
  Committed as `a1b2af1fa`.

The `internal/lymcwd` and `internal/shuttleparity` tests pass at the default tier.
The plan-level verify was not run.

## Left

None.

# Admit boardengine.planHoldWrite to the test-only code allowlist

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` failed on `internal/boardengine/ownerplan.go:261:6: internal/boardengine.planHoldWrite is reached by no main package of the module`.

`planHoldWrite` is the store-level decision of `WriteHold`, split out so the tier0 table test in `ownerplan_test.go` can cover its cases without git.
`WriteHold` is its only production caller.
No main reaches `WriteHold` either, but it already has a `testOnlyCodeAllowed` entry:
it writes the hold record that only `boardengine` writes, for the tests of `adoptcli`, `beamcli`, `orchcli`, `pairteardown` and `tendercli`.
The guard roots its analysis at the mains and the test-support packages, not at allowlisted functions,
so the callee of an allowlisted function is flagged on its own.

The change adds an allowlist entry for `internal/boardengine.planHoldWrite` that names it as the decision half of `WriteHold`.
This follows the existing entry for `internal/proc.memoryCapCoversTreePlatform`, the per-platform half of the allowlisted `MemoryCapCoversTree`.

## Design decisions

- `planHoldWrite` and `WriteHold` stay.
  Deleting `WriteHold` would leave five packages' tests with no way to plant a hold except writing the board's hold record directly, and only `boardengine` may write that record.
  Inlining `planHoldWrite` back into `WriteHold` would take away the git-free table test of its decision.
  No production caller needs a plain hold write, so giving it a first caller would mean adding a caller just to satisfy the guard.
- The guard does not treat allowlisted functions as roots.
  That would cover this whole class of failures, but it changes the guard's semantics and makes the `memoryCapCoversTreePlatform` entry stale, so it is outside this fix.

## Merge danger

**Door:** two-way
**Blast radius:** tests

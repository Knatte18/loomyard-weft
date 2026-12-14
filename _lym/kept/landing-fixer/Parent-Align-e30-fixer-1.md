verdict: fixed

## Parent changes

- `internal/fabricengine/destroy.go`: doc comments of `unstageTree`, `readHeadIntoIndex`, `removeTentFile`, `removeStageIndex` and `removeStageDir` now name the guard each meets; comment-only, consistent with D7's destructive primitives living in `destroy.go` and with its no-follow, index-lock and stage-directory rules. No conflict.
- `internal/fabricengine/doc.go`: an executor in `destroy.go` either runs the gate or meets a guard its doc comment names; consistent with the record's `PATTERN-fabric-boundary` constraint. No conflict.
- `pattern/PATTERN-fabric-boundary.md`: binds the gate to path and branch deletions and lists the guards that primitives outside it meet (compare-and-swap from the read tip, no-follow access below a host-resolved directory, the exclusive index lock, a confined handle, a held stage-directory lock); these match D7's host execution. No conflict.
- `pattern/PATTERN-fabric-core.md`: a destructive action in `destroy.go` runs the gate or meets a listed guard; consistent with the record. No conflict.

## Fixes

- 398daefa9 — `TestTierTags_OneTierPerTestFile` failed because `TestRead` in `internal/gitshim/read_test.go` called `t.Parallel()` ahead of `tiergate.Require(t, 0)`; swapped the two calls so the test opens with its tier gate. The guard test and the `internal/gitshim` package pass at tier 0.

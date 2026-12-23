verdict: fixed

## Parent changes

## Fixes

- `5101397ca` fixes the six failing `TestSeatTables/discussion` rows in `internal/loomengine/plan_test.go`.
  The task's test-economy text names `scribe:testing`, and the test refused every scribe skill name in the discussion chair's prompt.
  The task also gives the discussion role that skill, and `PATTERN-stencil-ownership` bans only asking an agent to load a skill.
  The test now allows that one name in the chair's prompt, and still refuses any other scribe skill there and every one in an advisor's prompt.
  The commit carries a `Loosened-Check` line.
- `6b41dff1f` fixes the memory guard's kill of the `internal/planglyph` test binary, in `glyphchain_integration_test.go`.
  The task did not cause it: the parallel typed-load rows each compiled the same standard library packages when the build cache was empty.
  One load now fills the cache before the rows start, and no assertion changed.
  With an empty cache on the farm machine, the compilers' peak fell from 3565 MB to 565 MB.
  The kill itself did not recur in two cold runs before the fix, so the evidence is that peak:
  with the `go` commands and the binary from the kill's own report it comes to about 4076 MB, against a limit of 4096 MB.

Checks on `6b41dff1f`: tiers 0 and 1 with the guard tests pass over the task's diff.
In tier2 `TestGlyphChain_OverOneRealRepository` and `TestSeatTables` pass; the rest of tier2 was not run.

`TestRunAlone/MemoryCapped` in `internal/testcover` failed once in an early tier1 run, and the task does not change that package.
It then passed five repeats and both later tier1 runs, so nothing was changed for it.

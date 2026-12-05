verdict: fixed

## Parent changes

## Fixes

- `4493bb16f` — `TestStartRootFarm_SkipsUnderNoNewPrivs` called `t.Parallel()` before `tiergate.Require(t, 1)`, so the tier scan read the file as tier0: `TestTierTags_OneTierPerTestFile` failed because the test did not open with its tier, and `TestTierPurity_UntaggedTestsSpawnNothing` failed on the `lymbin.` token in a tier0 file. The test now opens with `tiergate.Require(t, 1)`. Both guards pass in tier2 on the farm, and the test still passes in tier1.

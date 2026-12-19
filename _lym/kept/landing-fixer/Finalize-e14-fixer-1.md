verdict: fixed

## Parent changes

## Fixes

No commit was needed: the landing gate ran no test.
Its log holds one error: the farm on septim refused tier2 because it ran lym build db05ed9faf4e while this hub runs build 78a670ff7418.
A rerun of `lym gate test ./internal/hubreconcile --tier 2` on the task head ran on farm:septim and passed 83 of 83 tests, with 0 failed and 0 skipped.
`--tier 4` holds no test of this package.

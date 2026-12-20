verdict: fixed

## Parent changes

## Fixes

- 97e7a9b2e — lists `WebsterDeps.MergeParent` and `WeaverDeps.MergeParent` as nil-legal in `internal/testkit/envkit`; both fields document nil as merging nothing, and the Webster and Weaver entries fill them from `Env.Landing`. This fixes `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths` in envkit, and `TestWire_EverySeamFilled` in battencli.
- 5c3a09b71 — drops loomcli's own `intentionallyNil` entries for the same two fields, which `TestWire_EverySeamFilled` in `internal/loomcli` reported as stale once the shared nil-legal paths held them; tier 2 of loomcli, battencli and envkit passes: 3337 passed, 0 failed.

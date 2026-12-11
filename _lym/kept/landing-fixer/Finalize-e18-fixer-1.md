verdict: fixed

## Parent changes

## Fixes

- `4a828c89e` adds `WebsterDeps.Geom.CodeRunConfinement` to envkit's nil-legal seams. This fixes `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths`, which failed because the field this task added to webster's `Geometry` is nil in the shared fixture. Its documented nil default runs every raw Verify line outside tenter, as standalone mode does, so it sits beside the nil-legal `GateSlots` and `GateConfig` seams. Tier 2 of `./internal/testkit/envkit` passes: 22 passed, 0 failed.

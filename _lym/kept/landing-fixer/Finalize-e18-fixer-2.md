verdict: fixed

## Parent changes

## Fixes

- `4a828c89e` adds `WebsterDeps.Geom.CodeRunConfinement` to envkit's nil-legal seams. This fixes `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths`, which failed because the field this task added to webster's `Geometry` is nil in the shared fixture. Its documented nil default runs every raw Verify line outside tenter, as standalone mode does, so it sits beside the nil-legal `GateSlots` and `GateConfig` seams. Tier 2 of `./internal/testkit/envkit` passes: 22 passed, 0 failed.
- `cb9c33b33` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`. The task's confinement changes had pushed `internal/gatecli/run.go` to 1002 lines, past the 1000-line cap, and `internal/gatecli/tierrun.go` to 1065, past its ratchet entry of 1064. `exitCodeOf` moves from `run.go` to its one caller's file, `redfirstcheckout.go`, which brings `run.go` to 985 lines. The tier command's `Inside` field joins the memory-limit line, which brings `tierrun.go` to 1064. No behaviour changes. Tier 2 of `./cmd/lym` and `./internal/gatecli` passes: 1775 passed, 0 failed, 3 skipped.

# Card 6 — shedrecipe-rig

**Move:**
- `internal/shedrecipe#assertErrContains`
- `internal/shedrecipe#lookupEntry`
- `internal/shedrecipe#callProducer`
- `internal/shedrecipe#gatesCfg`
- `internal/shedrecipe#validLandingDeps`
- `internal/shedrecipe#writeStencil`
- `internal/shedrecipe#writeMultiLLMStencils`
- `internal/shedrecipe#judgeSeamShuttle`
- `internal/shedrecipe#circlingSeamShuttle`
- `internal/shedrecipe#continueSeamShuttle`
- `internal/shedrecipe#minimalBouncerConfig`
- `internal/shedrecipe#minimalReviewConfig`
- `internal/shedrecipe#minimalFixConfig`
- `internal/shedrecipe#darnTestEnv`
- `internal/shedrecipe#newDescribeTestEnv`
- `internal/shedrecipe#partsWriteTestEnv`
- `internal/shedrecipe#partsPlanWriteTestEnv`
- `internal/shedrecipe#hardenTestEnv`
- `internal/shedrecipe#driftTestEnv`
- `internal/shedrecipe#reworkTestEnv`
- `internal/shedrecipe#newCommandTestEnv`
- `internal/shedrecipe#newRecordedCommandTestEnv`
- `internal/shedrecipe#newPRReviewTestEnv`
- `internal/shedrecipe#newImplementerTestEnv`
- `internal/shedrecipe#dependencyAwaitTestEnv`
- `internal/shedrecipe#aheadCheckTestEnv`
- `internal/shedrecipe#newTestEnvWithSeedChild`

**Intent:** Grow `internal/shedrecipe/fixture_test.go` into the package's one rig (D3).
Each listed helper, now declared in the entry test file that first needed it and called from other files too, moves into `internal/shedrecipe/fixture_test.go` unchanged, with its doc comment.
A move within package `shedrecipe` changes no caller.
The file's header comment says it holds every env builder, config builder, stencil writer and seam fake the entry tests share.

The comment at `internal/shedrecipe/entries_batten_test.go:19-20` saying `newTestEnvWithSeedChild` stays local instead of moving into `fixture_test.go` goes with the move, which makes it false.

`internal/shedrecipe/multillm_fixture_test.go` is package `shedrecipe_test` and cannot reach the internal rig without a test-only export, which the cut removes rather than adds (D5); its two helpers stay where they are.
Clones the move gathers side by side, such as `writeStencil` beside `writeStencilFile`, fold into one in the package's cut card.

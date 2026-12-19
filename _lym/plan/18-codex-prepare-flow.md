# Card 18 — codex-prepare-flow

**Edit:**
- `internal/shuttleengine/codexengine#TestPrepare_Launch`

**Uses:**
- `internal/shuttleengine/codexengine#Codex.Prepare`
- `internal/shuttleengine/codexengine#newRepoFixture`
- `internal/shuttleengine/codexengine#newEngine`
- `internal/shuttleengine/codexengine#readRecord`
- `internal/shuttleengine/codexengine#manifestItemsOf`

**After:**
- `15-codex-rig`

**Intent:**
Make `TestPrepare_Launch` `codexengine`'s `tier0` `Prepare` flow (D5).
It already builds the whole expected `shuttleengine.Launch` of one `Codex.Prepare` and checks `prompt.md` and no warnings.
It now also asserts, from the same prepare, the home the launch readies (the `auth.json` and sessions links, the trusted roots and `config.toml`'s values Go fills), the launch manifest read back through `manifestItemsOf`, and the instruction files written.
`TestPrepare_ReadiesHome`, `TestPrepare_WritesTheManifest` (`manifest_test.go`) and `TestPrepare_InstructionFiles` (`instructionfiles_test.go`) assert the same files today; card 20 deletes each whose every assertion this flow now holds, and folds what it pins beyond that into this flow.
It adds about 0.2 seconds to one `tier0` run.

**ImpactSummary:** One `tier0` test widens; no production code or other test changes.

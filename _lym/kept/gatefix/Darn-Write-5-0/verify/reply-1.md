# Gate fixer reply

Both listed failures are fixed and committed in one `fix:` commit.
The gate still fails, on failures the report does not list.

## Fixed

- `TestSeamMarkers_ReflectiveTestsAreMarked`: added the `//lym:seam internal/langtable#…` lines to every test it named.
- `TestEnforcement_BoltDirNameDeclaredOnce`: the record path in `internal/shellguard/rows_integration_test.go` and in `contracts/stencils/loom/loom-fragment-run-limits.md` now starts at `.lym/`.
  The test row's expected result is unchanged.

## Left, not listed in the report

`lym gate test --gate darn-write` now reaches tier1, which fails these tests.
My edits are comments and two path strings, so they did not cause them.

- `internal/testkit/envkit`: `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths`, `TestNilSeams_SkipsNilLegalPaths`
- `internal/loomcli`: `TestWire_EverySeamFilled`
- `internal/battencli`: `TestWire_EverySeamFilled`

Each reports `WebsterDeps.ShuttleCfg.Language.{Gate.Narrowing, Session.Settings, Farm, Machine}` as nil.
They likely come from commit `9ab7f4bfe`, which carries the language row into the shuttle config; I did not verify that against the earlier commit.

Clearing them needs a choice: list the four paths as intentionally nil with a reason (in each wiring test and the seam kit, changing expected assertions), or have the fixtures and wiring fill them.

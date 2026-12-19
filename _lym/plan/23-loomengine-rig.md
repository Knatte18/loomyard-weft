# Card 23 — loomengine-rig

**Edit:**
- `internal/loomengine#`

**Intent:** Give `internal/loomengine`'s tests one set of config, stencil and spec seeders (D3), test files only; no production file changes.

- Config: one module writer, `seedModuleConfig(t, anchor, module, body)`, writes `_lym/config/<module>.yaml`, and replaces `seedMotifConfig`, `seedTapestryConfig` and `seedLensesConfig`.
  `seedLoomConfig` stays, built on it, since its callers are many; `seedLoomAndTapestry` goes, its callers calling the two seeders.
  `writeLensesYAML` writes through `configengine.ConfigFile`, the same file `seedLensesConfig` wrote by hand, and stays the lenses writer.
- Stencils: `newTestStencilsDir` is the one seeder; `newPriorPlanStencilsDir`, which is the same `stencilkit.Seed(t)`, goes, and so do the direct `stencilkit.Seed(t)` calls of `projectdirective_test.go`; `newMinimalStencilsDir` stays.
- Specs: `newTestSpecsDir` stays the one specs seeder.
- Layouts: `discussionTableLayout` and `planTableLayout` build the same `lymcwd.Location` under a temp dir and fold into one, kept in `plan_test.go`.
The helpers move into `config_test.go` (config), `prompt_test.go` (stencils) and `plan_test.go` (specs and layouts); every caller moves to the kept helper in the same commit.
No new kind of stand-in appears, no test changes what it asserts, and none is removed.
Estimate: 0 seconds added to one `tier0` run.

**ImpactSummary:** Test-only fold of loomengine's duplicate seeders, with their callers in the package's test files retargeted; production code and other packages are untouched.

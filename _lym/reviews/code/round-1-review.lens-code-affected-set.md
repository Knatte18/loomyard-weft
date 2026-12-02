```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find every caller, test, doc, stencil and rule document that reads or describes it, and report any the diff leaves wrong.

**Per change, the affected set and whether it is covered:**

1. **`TapestryConfigSpec` turns `plan.lenses` from guard to none (`internal/loomengine/tapestry.go`).**
   - `configengine.LocalDenied`/`LocalKeys` derive from the spec, so the registry restates nothing: covered.
   - `TestModules_EveryTemplateKeyClassified`'s tapestry `wantLocalDenied` row drops `plan.lenses`: covered (`internal/configreg/configreg_test.go:254`).
   - `TestModules_LocalLayerRefusals`'s row becomes accepted with `""`: covered (`configreg_test.go:408`).
   - The `settinglookup_test.go:118` guard row uses `plan.auto_accept`, which is still guard: unaffected.
   - Readers of the value:
     - `PlanTable` (`plan.go:130-133`) uses it through `cfg.Plan.Lenses`, whatever layer supplies it: unaffected.
     - `twillLenses` refuses an unknown fan and names the key (`twill.go:52-58`): unaffected.
     - `planLensesSet` (`entries_planwrite.go:105-115`) reads it through `env.Setting`, which resolves the local layer the same way: covered.
   - Profile and `run_settings` route: no guard list in `internal/runprofile`, `battenshed` or `battencli` names `plan.lenses`. My grep for `lenses`/`LocalDenied`/`guard` there came back empty, so the loader's local-layer check was the only bar: covered.
   - Fixtures: `tapestry_test.go:64,112` move and template-value pins don't depend on the category: unaffected.
2. **`TapestryConfigSpec` doc comment (`tapestry.go:149-154`).**
   - The other comments on `tapestry.plan.lenses` stay true: `PlanConfig.Lenses` (`tapestry.go:55-57`), the `tapestry.yaml:4` template comment, the `plan.go` file doc and the `entries_planwrite.go:42,45,103,119` comments. None of them claims the key is closed: covered.
3. **`ConfigSpec` comment narrowed to Discussion-Write (`config.go:658`).**
   - `loom.discussion.lenses` is still `guard` (`config.go:720`), and its "closed" claim stands at `docs/overview.md:1601`: consistent.
4. **`docs/overview.md:1690-1691`.**
   - The surrounding key list (`overview.md:1626-1628`) names `tapestry.plan.lenses` among the plan keys and states no category. The guard statements nearby (`overview.md:1567-1569`, `1601`) concern the loom fan keys and `loom.discussion.lenses`, which stay closed: consistent.
5. **`pattern/PATTERN-config-layers.md` Guard bullet.**
   - The `PATTERN.md:16` summary line names no specific key: unaffected.
   - The background now names `tapestry.plan.lenses` as open and `loom.discussion.lenses` as closed. Both match the specs (`tapestry.go:167`, `config.go:720`): covered.
   - Declared PATTERN changes: the directive declares none, so there is nothing to check as landed.
6. **Commit message and departures.**
   - Commit `3514152f2` carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The repository needs none: the changed refusal row reflects the new category and loosens no check.
   - Its text names no tooling beyond the repository's own subjects (`lenses.yaml`, run profile, config keys).
7. **Stencils and specs.**
   - A grep of `contracts/` for `plan.lenses`/`plan_lenses` found no stencil or spec stating the key's local-layer status. Only `internal/lenses/template.yaml:407` defines the `twill-plan` fan: none to update.

**Findings:** none. Every member of the affected set I found is either updated by the diff or still true after it.

**Throwaway repositories:** I created none.

**Tool calls:**
1. A grep of `contracts/`, `runprofile`, `batten*`, `boardcli`, `lenses`, `PATTERN.md` and `docs/` for `plan.lenses`/`plan_lenses`/`twill-plan` and for local-layer guard claims. My context had not searched stencils, specs or profile code.
2. Reads of `docs/overview.md:1560-1572`, `config_test.go:1365-1380` and `settinglookup_test.go:100-140`, plus a grep of `PATTERN.md` for the config-layers line. These were the hits from call 1 that my context had not read.

```yaml
lens: code-affected-set
outcome: reported
```

My lens is code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **`readLayers` now runs `ValidateWorktree` on a hub worktree file at load.**
   - Callers are every `Load`, `LoadOrTemplate`, `StackLayers`, `TopLevelValue` and `Provenance` user whose `Dirs` sets `Board`. Most go through `fabricengine.ConfigDirs`.
   - Tracked hub worktree configs (loomyard, gitexec-hardening, tent-gate-family, worktree-config-no-exec) hold no closed key, and neither do Bolt's config files.
   - Tests and fixtures: no test outside the diff seeds a closed key into a hub worktree file.
   - Covered.
   - Side note, outside my lens: `gatecli/tenting.go:29` and `claudecli/machine.go:327` still carry on unconfined when the load fails. The summary says so; that is the handler's call.

2. **New `CategoryConfinement`, and `shuttle.tenting` reclassified to it.**
   - `LocalDenied` and `LocalKeys` are derived from `Categories`, so shuttle's `LocalDenied` gains `tenting`.
   - `TestModules_EveryTemplateKeyClassified` (`internal/configreg/configreg_test.go:257`) still pins `"shuttle": {"deny_python", "run_dir"}`. **Not covered** (finding F1).
   - `MachineKeys` and `ValidateMachine` refuse every category but machine, so the confinement key stays closed there. Covered.
   - `configengine/doc.go:71` (local layer holds only `CategoryNone`) still reads true.
   - PATTERN-config-layers' Categories list gains Confinement. Covered.

3. **Local refusal text for a confinement key now names the default-layer set.**
   - Run-settings checks reach it: `configreg/runsettings.go:480` `checkLocalDocument` and `battencli/runsettings.go:67`.
   - No run profile in Bolt and no test sets `shuttle.tenting` there. Covered.

4. **`Set` and `setEntries` now pass a `base` argument to `validateOverride`, and a worktree write takes the worktree rule.**
   - Callers: `configcli.setModule` → `setChecked` (worktree), `setHubWide` (default, `Dirs{Board}`, base, so no check), `setMachine`, `setLocal`.
   - `configcli/doc.go` is updated. Covered.

5. **`Edit` lost its early return, so every layer above the base is validated.**
   - Callers: `configcli.editOne` (worktree branch), `editMachine`, `editLocal`.
   - The worktree branch already rolls back after `refuseMovedAwayEdit`, so this composes. Covered.

6. **Docs and rule documents:**
   - `docs/overview.md:764`, the template comment, the `shuttleengine.Config.Tenting` comment, the `gatecli` comment, the study preamble and the `docs/research/README.md` index entry are all updated. The preamble and index entry satisfy `PATTERN-research-preamble`.
   - No stencil, spec or skill in `_bolt/_lym/specs`, `_bolt/_lym/stencils` or `internal` advises setting tenting or reed's closed keys in a worktree or local layer.
   - `docs/overview.md`'s config-layer section (598–606) lists no category rules, so it is not stale.
   - Covered.

7. **Commit message:** the `Root-Cause:` trailer is present and names the defect the diff removes. No `Pattern-Departure:` trailer is needed. Covered.

8. **Declared PATTERN changes:** the directive declares none, so there is nothing to check.

**Findings**

- **F1 — BLOCKING, design.** Location: `internal/configreg/configreg_test.go:257`.
  - Summary: `TestModules_EveryTemplateKeyClassified`'s `wantLocalDenied["shuttle"]` is still `{"deny_python", "run_dir"}`. The reclassification makes shuttle's derived `LocalDenied` `{"deny_python", "run_dir", "tenting"}`, so the tier-0 `slices.Equal` check at `configreg_test.go:284` fails for shuttle.
  - Evidence: `internal/shuttleengine/config.go:153` (`"tenting": configengine.CategoryConfinement`), and `configengine.LocalDenied` derived as `category != CategoryNone` at `internal/configengine/layers.go:230`.
  - Fix: add `"tenting"` to `wantLocalDenied["shuttle"]`.
  - The verify gate should catch this if it ran the configreg package. If the handler finds it did, this falls under the rubric's mechanical-gate exclusion.

No other members of the affected set are left wrong.

**Tool calls**

1. Grep of docs, pattern, internal, and Bolt specs and stencils for tenting layer advice and category lists: the context held no stencil or spec search.
2. Grep for reed key or `lym config reed`/`shuttle --layer` worktree or local advice, plus the overview's layer-rule lines: needed to rule out stale docs.
3. `docs/overview.md` lines 590–625: to check whether the config-layer section describes per-layer rules the diff changes.
4. Grep of Bolt's `_lym/config` and the test files for `tenting`: to rule out tracked hub config and tests that set the switch outside the default layer.

I created no throwaway repositories.

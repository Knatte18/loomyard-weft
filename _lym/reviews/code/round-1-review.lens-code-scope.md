```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the decision record and checked whether any change goes beyond them.

**Decisions** (decision record alone, `_lym/discussion/decision-record.md`; it has no `Added after Discussion` entries and no rulings):
- **G1 (#489):** under the `none` scoper, a nested Go module that the targets reach and that is then not run is named on stderr or in the result, with the `scoper: go` setting.
- **G2 (#488):** confirm the `internal/planparser` fix is on main, with a test for renamed extensionless files.
- **G3 (#486):** remove the race in the fake of `TestPlaceTier_FarmRequestLostWithTheFarm`, and make the test fail quickly when the fake's event is missed.

**Changes → decisions:**
- **C1** traces to G1. `nestedmodules.go` `nestedModuleDirs` now returns `(nested, unrun)`, and the new `unrunNestedLine` builds the line. `scope.go` adds the field `unrunNested`. `run.go` threads it through, and `tiers.go` `planTierRuns` collects `unrunLines` and prints them at both success exits.
- **C2** is forced by C1. `nestedmodules.go:44-46` prints the broken-go.mod note only under Go extras, because C1 now reads go.mod under rows that never read it before.
- **C3** is forced by C1. `doc.go:233-235` gains three sentences in the Scoper section.
- **C4** traces to G1 (its tests). `tiers_test.go` gets two `TestPlanTierRuns` rows: a whole run and an explicit target under `none`.
- **C5** traces to G2. `cardpackages_test.go` gets a Rename row with extensionless New sides. The fix itself, `9fbeb3d06`, is already in the review base.
- **C6** traces to G3. In `farmchoice_test.go`, the refusing fake refuses on its second read and is up on a newer connection after that. `redialSignal` drains every line, and the test runs under a 10 s context. The comment edits on the `farmAfter` field and on `choicePeriod` are forced by this change.

**Decisions → changes:**
- G1 is built by C1, with C2, C3 and C4.
- G2 is built by C5.
- G3 is built by C6.

No decision is left unbuilt.

**Findings**

1. **MEDIUM, scope.** Location: `internal/gatecli/nestedmodules.go:30-33` and `:77-78`.
   - **Summary:** G1 asks for the line "when the scoper is `none`". The change keys on `!cfg.GoExtras()` instead, so the line also prints under the `dotnet`, `python`, `typescript` and `rust` rows, and each time it tells the hub to set `gate.scoper` to `go`. That widens G1 beyond the record, and the advice is wrong for those hubs.
   - **Evidence:**
     - The `found := unrun` / `if cfg.GoExtras()` switch is at `nestedmodules.go:30-33`.
     - The line's fixed text is `set %s to go to run them` (`nestedmodules.go:77`).
     - In `scopekind.go:60-65`, only `langtable.ScopeWhole` (the `none` row) carries `guardsWayForwardSetsScoper: true`, the registry's own flag for when advice to set the scoper is valid.
     - `tiers.go:271-276` honours that flag for the guards refusal.
   - The change description's own claim at `_lym/landing/summary.md`, "Under a row without Go's extras…", confirms the widening is deliberate. No ruling or `Pattern-Departure:` trailer covers it.
   - **Fix:** gate the unrun reading and the line on the `none` scope kind through the `scopeKinds` registry, for example a new field or the existing `guardsWayForwardSetsScoper` flag, and leave other rows unchanged.

No other change lacks a decision, and every decision has a change that builds it.

Tool calls: none. Everything I needed was already in the reading manifest.

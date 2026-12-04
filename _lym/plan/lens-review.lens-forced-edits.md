```yaml
lens: forced-edits
outcome: reported
```

I reviewed the plan through the forced-edits lens. Most cards list what their changes break. I found two lists that no card updates: orchengine's import allowlist, and the board-entry triage settings, whose numbers arrive as JSON floats.

1. **BLOCKING — Cards 1 and 7: orchengine's import allowlist (`internal/orchengine/seam_enforcement_test.go:18`, `orchengineAllowedImports`).**
   - `TestSeamInvariants_AllowlistOnly` admits only stdlib and the listed paths, through `scankit.AssertImportAllowlistNoStale`. The list holds `configengine` but not `stopclass`, `loomengine`, `driftengine` or `beamsetting`.
   - Card 1 retypes `orchengine#Paths` `Autonomy` to `func() stopclass.Level` and creates `plan:internal/orchengine#autonomyLines` keyed by `stopclass.Level`, so orchengine imports `stopclass`.
   - Card 7 adds `loomengine` and `driftengine` (`autonomyTableKeys`), and `beamsetting` for the key names.
   - Neither card lists `internal/orchengine_test#orchengineAllowedImports` (or whichever glyph quarry gives) or `TestSeamInvariants_AllowlistOnly`. Card 1's tier0 gate fails on the import scan.
   - Fix: card 1 adds `stopclass`, and card 7 adds `loomengine`, `driftengine` and `beamsetting`, each with its reason.
   - Card 7 also leans on a chain no card states: loomengine imports `sheddriver`, `shedadapters` and `burlerengine`, so orchengine would take on the run engines as dependencies just to read three key names. Nothing in this package's import list shows a cycle, but nobody checked. Passing those three names in from `orchcli`, which already wires orchengine's `Paths`, would avoid the import altogether.

2. **MEDIUM — Card 6, D6: numeric keys set in a board entry's `run_settings` (`internal/boardengine/task.go:55`, `RunSettings map[string]any` with a `json` tag).**
   - Card 6's `checkTaskSetting` takes beam.triage_batch_min and beam.triage_batch_count only as "a YAML integer".
   - `entryTaskSetting` (`internal/dobbyengine/tasksetting.go:356`) passes the entry's JSON-decoded value through, and nothing in boardengine sets `UseNumber`. A number there decodes as `float64`.
   - So a task's `run_settings` `{"beam":{"triage_batch_min":30}}` would be refused through `LookupTriage`, though D6 says the keys are read over a note's board chain like beam.autonomy.
   - `TestLookupTriage` overrides only the cadence through `run_settings`, so no row catches it.
   - Fix: take a whole `float64` too, and add a numeric `run_settings` row.

3. **LOW — Card 2: the header of `internal/hubreconcile/reinterpret.go` (lines 1–4).** It says the file also renames beam.autonomy's unattended to full once per machine. Card 2 adds `carryAutonomyLevels` to that file but lists only `hubreconcile/doc.go`, so the header goes stale.
   - The same applies to `internal/dobbyengine/reinterpret.go` lines 1–11, which list the renames. Card 2 lists `dobbyengine/doc.go` but not the file header.
   - Fix: list the file paths, or say the headers change.

4. **LOW — Card 4: the stencil and spec wording on the accept bound.**
   - These say the accept bound applies when "`beam.autonomy` is `full`, or cannot be read":
     - `contracts/specs/shed-recipe-spec.md:132`
     - `contracts/stencils/bouncer/bouncer-fragment-decide-operator.md:4`
     - `contracts/stencils/bouncer/bouncer-fragment-decision.md:23`
     - `contracts/stencils/bouncer/bouncer-template-verify.md:2`
   - `contracts/stencils/loom/loom-template-arbiter.md:38` says "Under `full` you never accept…".
   - Card 4 changes the refusal to name the table's `held` verdict, and the same bound sits behind the `FullAutonomy` seam. These texts are still literally true but no longer name where the rule now lives. Only the arbiter stencil's comment (line 16) is on a card (card 1).
   - Fix: list them on card 4, or leave them and say so.

5. **LOW — Card 1: `internal/landingshed/finalize.go:1074` (`unnamedBeamKeys`).**
   - It leaves beam.autonomy out of the notice that tells the orch to re-apply parent config changes.
   - Card 6 adds four per-task keys the operator alone sets (D3: set-triage-keys is `operator` at every level). Without that list, a change to them reaches the orch as a key to re-apply.
   - Nothing in the record asks for this, so it only needs a stated choice on card 6, not necessarily a change.

6. **LOW — Card 9 against card 1: the scan of level comparisons.**
   - `TestAutonomyLevels_ComparedOnlyInStopclass` fails on any `switch` case naming a level outside stopclass.
   - Card 1 leaves `beamcli#autonomyToggleWord` ("maps each level to `reedengine`'s word") and `dobbyengine#checkTaskSetting`'s acceptance of `off`, `halts` and `full` without saying they avoid a `switch` or `==`. Today both use a switch or `==` (`internal/beamcli/autonomytoggle.go:44-51`, `internal/dobbyengine/config.go:354`).
   - Fix: card 1 states the map or `slices.Contains` form, or card 9 names these sites as allowed.

Tool calls beyond what my context held:
1. `lym quarry resolve` over the plan's member glyphs, to confirm they exist and read their signatures.
2. A grep of test files for `AutonomyOn`, `LevelOn`, the orch's int level, `.On()` and `true`/`false` level fixtures, plus every caller of `ApplyAutonomy`, `runAutonomy` and `autonomySettingLookup`, to compare against card 1's and card 4's lists.
3. An awk attempt to map those hits to test functions; it failed on mawk word boundaries.
4. The same mapping redone with grep and head, to check each hit's function is listed.
5. orchengine's seam allowlist, who imports orchengine, loomengine's and driftengine's imports, role-intake and role-beams text, run_settings JSON typing, and the users of `TaskSettingKeys`.
6. The import allowlists of the packages the cards make import `stopclass`.

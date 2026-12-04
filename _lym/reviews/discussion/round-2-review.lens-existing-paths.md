```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens review of the decision record's changes against the code that already runs.

**Paths traced, per decision**

- D1, `stopclass` level constants: read by `beamsetting.AutonomyValues`, `dobbyengine.AutonomyLevel` and `.On()`, `orchengine.AutonomyLevel` through `orchcli/paths.go` `orchAutonomy`, `orchengine/prompt.go` launch lines, `hubgeom/beammodes.go` `autonomyTexts`, and `beamcli/autonomytoggle.go` `nextAutonomy` and `stepAutonomy`. D1 names each one for the rename. **Survives.**
- D2, the hub base file rewrite via `rewriteHubFile`. It matches on `value.Value`, so a YAML `true` matches the text key `"true"` (`reinterpret.go:422`). **Survives.**
- D2, the profiles rewrite via `renameProfileValues`. It also matches on `value.Value` (`reinterpret.go:226`). **Survives.**
- D2, walked worktrees' `beam.yaml` via `RenameWorktreeValues`. It asserts `values[key].(string)` (`reinterpret.go:321-323`), so a YAML boolean `true` or `false` is never renamed. **Breaks** (F-a).
- D2, board `run_settings` via `RenameRunSettingsValues`. It reads `beam[key].(string)` (`reinterpret.go:366-367`), so a boolean reads as `""` and is not renamed. **Breaks** (F-a).
- D2, the once-per-machine local carry, following `CarryAutonomyFull`. It compares the `any` value with a string (`reinterpret.go:166-167`), so a bool never matches. The fallback flag pass `flagRetiredValues` asserts `.(string)` (`reinterpret.go:469-470`), so nothing is flagged either. **Breaks** (F-a).
- D2, notice stamps through `orchcli.WithRunAutonomy` and `StampAutonomy`. They stamp the level read at build time, so they carry new names after the change; D2's alias reader covers older stamps. **Survives.**
- D2, an older build reading a migrated value. It refuses, and `hubgeom.Autonomy` falls back to `AutonomyOff` (`autonomy.go:27-30`), which the build-skew constraint covers. **Survives.**
- D3 and D4, unread level per row, against today's readers:
  - circling accept and Finalize accept: unread reads `full` (`circling.go:390-396`), matching the held rows' unread `full`.
  - the driver's `FullAutonomy`: `!read || full` (`loomcli/wiring.go:976`).
  - the arbiter budget: `Readers.AutonomyLevel` falls back to off and `RuleBudget` closes at off (`arbiterstop.go:164`), matching the arbiter row's unread `off` → `none`.
  - severe posts and chases: an unreadable level gets no post or chase (`severe.go:276`), matching the unread `off` → `none`.
  - the intake: a level error reads off and returns (`intake.go:69-75`), matching the unread `off` → `none`.

  **Survives.**
- D3, the raddle and Discussion `setting` cells against `loomengine.ApplyAutonomy` and `AutonomyForcedSetting`. Both force `auto_approve` true and `interactive` false only while `.On()` (`loomengine/config.go:578-595`), which is the `setting` / `lym` / `lym` split. **Survives.**
- D6, the four keys joining `TaskKeys`. `configreg` `DefaultDenied: TaskSettingKeys()` (`configreg.go:159`) refuses them in the hub default file, and plain-project `run_settings` admit per-task keys. **Survives.**
- D7, the post seam. Today's `Post` uses `NotifyFromScoped`, which walks to the nearest live orch (`orchcli/notify.go:68-69`); D7 states the own-orch-only post explicitly. **Survives.**
- D7 and D8, a note's `parent_beam`. It is derived, not stored: `boardengine.ParentBeam` skips a done beam (`parentbeam.go:32`), so a beam's notes move to the prime's set when the beam lands. The prime's last tick did not read them, so D8 makes them fresh rather than held. **Survives.**
- D7 and D8, the loop gate and the tick record:
  - triage runs only under `d.deps.Intake.Level != nil && !d.adoptHolds` (`loop.go:886`), and D7 splits the seams;
  - `recordTriageTick` runs deferred after a successful step (`loop.go:889-892`), and D8's two sets ride it;
  - an adopt hold skips the tick, consistent with D8's bound for `immediate`.

  **Survives.**
- D8, the old state record. A pre-change `TriageState` carries `Stamp`, `Seen`, `Held` and `last_tick.bug_notes`, and D8 counts it as no triage yet. **Survives** (how the new code tells an old record apart is plan-level).
- D9, the triage-line stamp through `StampAutonomy` (`dobbyintake.go:62`) with one line per level. **Survives.**

**Findings**

- **F-a**
  - Severity: LOW. Class: design.
  - Location: `_lym/discussion/decision-record.md:43-45` (D2).
  - Summary: D2 says the walk and the local carry apply the rename "the way the `unattended` rename runs today", but those paths match a renamed value only as text. `true` and `false` are YAML booleans in a worktree's `beam.yaml`, its local file and a board entry's `run_settings` (`dobbyengine/config.go:351-352`, `beamsetting.go:204`). So `RenameWorktreeValues`, `RenameRunSettingsValues`, `CarryAutonomyFull` and `flagRetiredValues` would neither rewrite nor flag them. After the change such a layer is refused, and the place reads `off`. The record says nothing about the boolean case.
  - Evidence: `internal/dobbyengine/reinterpret.go:166-167`, `:321-323`, `:366-367`, `:469-470`. Only the hub file (`:422`) and profiles (`:226`) match on node text.
  - Fix: in D2, state that the rename matches the boolean values `true` and `false` as well as their text form in every store.
  - Severity note: the D1, D2 acceptance criterion already demands the outcome for each store, so its test would catch this. That keeps it LOW; it is not a new BLOCKING finding.

Tool calls:
1. `reinterpret.go:406-500`, `loomengine/config.go:560-600`, `arbiterstop.go:155-180`: the value matching in `rewriteHubFile` and `flagRetiredValues`, the forced autonomy keys, and the arbiter's unread fallback, none of which the manifest held.
2. grep for writers of `ParentBeam`: whether anything re-parents notes when a beam lands.
3. grep of `parent_beam` in boardengine, beamcli and dobbyengine `land.go`: where `parent_beam` is set and whether beam landing touches notes.
4. grep of `parent_beam` / `ParentBeam` in `boardengine/store.go` and `land.go`: whether the field is stored or derived.
5. `boardengine/parentbeam.go` `ParentBeam`: how a done beam affects a note's derived `parent_beam`.

No throwaway repositories created.

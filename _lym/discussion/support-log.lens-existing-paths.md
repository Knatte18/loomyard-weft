```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that already read or write the level values and the triage state the record changes.

**Findings**

1. MEDIUM — D1. The board files and Bolt README show the middle level as `on`, and the record does not cover this.
   - Evidence: `internal/hubgeom/beammodes.go` has an `autonomyTexts` map that turns the `AutonomyOn` level into the text "on" for the board's settings view.
   - D1 lists the toggle, the launch lines and the template comment, but not this display. After the rename, the board would still show `on` and keep the vagueness point 1 removes.
   - The fix: D1 names the board settings view, which would show `halts`.

2. MEDIUM — D1. The reed status bar's state words and the `beam autonomy-bar` output still say `autonomy-on`, and the toggle's step order is written in terms of On.
   - Evidence: `internal/beamcli/autonomytoggle.go`: `nextAutonomy` steps off→on→full; `autonomyToggleWord` returns `reedengine.AutonomyToggleOn`; the verb's Long text says "autonomy-off, autonomy-on or autonomy-full".
   - D1 renames only the label, to "auto halts". The bar word shared between the hidden verb and reed's drawing would keep `autonomy-on` unless the record says otherwise.
   - The toggle's config write must also write `halts`, not YAML `true`. Today it writes the `AutonomyOn` constant, so this holds only because of D1's "declared once" sentence. The record should say the toggle writes the new name.

3. MEDIUM — D8. The record does not say how the triage state already on disk is read under the new rules.
   - Evidence: `internal/dobbyengine/triage.go`. The prime's `TriageState` holds `Stamp`, `FullSince`, `FullLeft`, and `LastTick.Level` recorded as the prime's level (`"true"` or `"full"`). It also holds `LastTick.BugNotes`, which lists bug notes only.
   - D8 changes the held-set rules to "cadence not `off`", measured per note, but the fields stay stamped with the prime's level.
   - On the first tick after an upgrade, `chainBelow` holds every note older than the last tick that is not in `BugNotes`. That holds every covered enhancement note once triage_types widens: wanted on upgrade, but it happens silently.
   - At the same time, `FullSince` and `FullLeft` still measure the prime at full. So a hub at `halts` with Stamp set either lists every old bug note as new proposals, or holds them, depending on old timestamps.
   - The fix: D8 states that the new build re-stamps on its first tick, holding every existing covered note, or states how each old field is read.

4. MEDIUM — D7 and D8. The triage memory of beam dobbies, and of the prime after the move, is not addressed.
   - Evidence: triage is wired only through the prime's intake seam on the dobby's deps (`postTriage` calls `d.deps.Intake.Post`).
   - The prime's existing `Seen` and `DueListed` hold beam notes listed before D7. They are dropped only once the notes leave the board (`gone` filters on the notes the reading holds). If the prime's reading then holds only root notes, those beam slugs are dropped from Seen at once. That is harmless.
   - A beam dobby starts with no Stamp, so its first triage holds every covered note under its beam. Under D8 they are never listed, and stay with the full-level sweep or the operator. This is probably wanted, but the record is silent.
   - The level a line posts with also changes: today `Post` is stamped `AutonomyFull`, and D9 needs it stamped per note.

5. LOW — D6. The board's settings view shows `intake_interval_min` and `triage_wait_h` but none of the four new triage keys.
   - Evidence: `hubgeom.BoardSettingKeys` and `boardengine`'s `intakeText` show "triage wait N h".
   - The view lists keys that change what the board shows, so a beam's cadence would be invisible on the board. The record should either add the keys to the view or say the view leaves them out.

6. LOW — D4. Not all level readers are listed. The list says "at least", so the plan can complete it, but these sites read `.On()`: Slack's operator marker (`internal/slackcli/wiring.go`), the drift wiring (`internal/loomcli/driftwiring.go`) and the pawl await (`internal/loomcli/pawlwiring.go`).
   - `orchengine.AutonomyLevel` is a second, int-typed level enum, mapped in `internal/orchcli/paths.go`. Under D1, "declared once, in stopclass" fails while this parallel enum stays.
   - The record should name it: either D1 retires it, or D1 bounds the one-declaration claim to the string values.

7. LOW — D2 and D5. Old stamps in prose are not covered.
   - Evidence: `role-autonomy.md` says a notice reading `unattended` is settled as `full`.
   - D2's alias reader covers Go reads only. Halt notices the orch reads as prose may still carry `true` or `false` after the upgrade. D5 drops per-level prose, so the record should keep that alias sentence in the role text, extended to `true`→`halts` and `false`→`off`.

**Paths traced, per decision**

- D1:
  - `stopclass.LevelOn`, `beamsetting.AutonomyOn`, `dobbyengine.AutonomyOn` and `AutonomyLevel.On()`: survive with the rename.
  - Board settings view `autonomyTexts`: breaks, still shows "on".
  - `boardengine` `intakeText`, which compares to "full": survives.
  - Toggle `nextAutonomy`, its bar word and the verb text: break on wording and the stored word.
  - `orchengine` int enum and `orchcli/paths.go` mapping: survive, but contradict "declared once".
- D2:
  - `checkTaskSetting` in `dobbyengine/config.go`, which takes "a YAML boolean or text full": must change to refuse booleans; the record covers this.
  - `tasksetting.go` `AutonomyLevel(value)` cast: reads the new names correctly once the check passes.
  - Run profiles reinterpretation: covered.
  - Seed-Child local layer copied from `run_settings`: survives, since the walk renames `run_settings` first.
  - Prose notices: break, see finding 7.
- D3 and D4:
  - `arbiterstop` budget (`level != AutonomyOn`), `shedarbiter` budget ruling, `loomcli` circling and `severe.go` `.On()`: all are covered as table readers.
  - Slack, drift and pawl `.On()`: the list misses them, see finding 6.
- D6: the per-task lookup `checkTaskSetting` must accept the new keys and list values; the board settings view misses them, see finding 5.
- D7, D8 and D9:
  - `advanceTriage` and `postTriage` over the existing state: break or are ambiguous, see findings 3 and 4.
  - `recordedBugNotes` with `LevelUnread`: the record does not say how an unread chain counts for cadence and types.

**Tool calls**

1. Grepped for the On level, `.On()` and "true" sites, because the context lacked the full list of level readers.
2. Read `dobbyengine/config.go` `checkTaskSetting`, `orchengine/state.go`, `hubgeom/beammodes.go` and `beamcli/autonomytoggle.go`, because the context lacked how values are validated, displayed and toggled.
3. Grepped for `AutonomyFullText` and the stamp parse sites, to find the readers of the shown and stamped values.
4. Read `boardengine/beammodes.go` `intakeText` and grepped sheddriver for notice stamps, to check the board view's triage display and the stamp writers.

```yaml
lens: existing-paths
outcome: reported
```

**existing-paths lens: code that already reads or writes what each decision changes**

Paths traced, per decision:

- D1, `orchengine.AutonomyLevel` int enum and the prompt's "Autonomy is on" line (`internal/orchengine/state.go:48`, `prompt.go:55`): survives. D1 replaces the enum and names the launch lines.
- D1, `stopclass.Level(hubgeom.Autonomy(...))` conversions (`loomcli/drivewiring.go:385`, `battencli/drive.go:384`) into `Settle`, which panics on an unknown level (`stopclass.go:148`): survives. D1 declares the names in stopclass and D2 limits layers to the new names.
- D1, the board view's text map `off`/`on`/`full` (`hubgeom/beammodes.go:33`): survives, since D1 names it.
- D2, beam-module reinterpretation applied by the walk to the hub base file, worktree beam.yaml and board `run_settings`: survives.
- D2, run profiles' `run_settings` (profiles module): **breaks**. The precedent needed its own reinterpretation on the profiles module, which D2 omits (finding 2).
- D2, machine-local beam.yaml files: **breaks**. The precedent needed a per-machine carry that D2 omits (finding 1).
- D2, persisted stamps. `TriageTick.Level` (`triage.go:104`, json `level`) is covered by the alias reader. The halt notice's `autonomy:` text has no Go parser, and the role text covers it. Survives.
- D3/D4, severe chase `level.On()` (`severe.go:280,286`) against the chase row (none/lym/lym), and the severe post only at full (`severe.go:600`) against its row (none/none/lym): survives.
- D3/D4, `loomengine.ApplyAutonomy` through `runAutonomy` (`.On()`, `driftwiring.go:102`) against the Discussion and raddle rows (setting/lym/lym): survives.
- D3/D4, the Slack hook's `orchAutonomous` `.On()` (`slackcli/wiring.go:130`) and pawl's `Autonomous` `.On()` (`pawlwiring.go:160`) have no D3 row: survives under D4's add-a-row rule.
- D3/D4, the circling accept's unread level reads as full (`loomcli/circling.go:390-395`), against D3's accept rows whose unread level is `full`: survives.
- D3/D4, the budget accept `level != AutonomyOn` (`arbiterstop/budget.go:47`), against the "accept past its spent budget" row (operator/orch/operator): survives.
- D7, a beam dobby posting through the existing post seam, which resolves the nearest live orch (`orchcli/notify.go:69,78`): **breaks** when the beam's orch is down (finding 3).
- D8, carrying a note whose chain did not read across ticks (`recordedBugNotes`, `triage.go:61-74`; `beamcli/dobbyintake.go` `bugNotes` marks it LevelUnread): **breaks**. The covered-set rule drops the carry (finding 4).
- D6/D9, module labels on a listed note (`beamcli/dobbyintake.go`, which strips only `gateslot.BugLabel`): **breaks** for non-bug types (finding 5).
- D8, a pre-change `State.Triage` record (FullSince, FullLeft, BugNotes): survives. D8 treats it as no triage yet.

**Findings**

1. MEDIUM · design · `_lym/discussion/decision-record.md` D2 — The migration does not reach machine-local beam.yaml files. After the rename such a file's `true` is refused, so that machine's level read fails and the level reads `off`.
   - Evidence: the `unattended` precedent needed a separate per-machine carry, which `hubreconcile` runs "in this machine's local beam.yaml files, once per machine" (`internal/hubreconcile/reinterpret.go:137-147`, `dobbyengine.CarryAutonomyFull` at `internal/dobbyengine/reinterpret.go:158`).
   - A failed read reads off (`internal/hubgeom/autonomy.go:27-30`).
   - D2 lists the hub base file, worktree files, `run_settings` and profiles, but no machine-local carry. Its acceptance criterion omits the local layer.

2. MEDIUM · design · `_lym/discussion/decision-record.md` D2 — D2 puts one reinterpretation "on the beam module" and has it apply to run profiles' `run_settings`. Profiles are a separate hub-wide module, and the precedent shipped a reinterpretation on that module.
   - Evidence: `internal/configreg/configreg.go:181` registers `ProfileAutonomyFullReinterpretationID` / `ReinterpretProfileAutonomyFull` on `runprofile.ModuleName`, apart from the beam module's `AutonomyFullReinterpretationID` at line 159.
   - A beam-module reinterpretation alone leaves profiles holding `true`, which the new layers then refuse.

3. MEDIUM · design · `_lym/discussion/decision-record.md` D7 — D7 says a beam's dobby "posts its lines to its own worktree's orch". The existing post seam goes to the nearest live orch, walking up from the pair's parent.
   - Evidence: `internal/orchcli/notify.go:69,78` (`nearestOrchStrand(from, OrchLive)`) and `IntakeDeps.Post` ("Sends one line to the nearest live orch", `internal/dobbyengine/intake.go:44`).
   - While the beam's orch is down, a beam's line lands at an ancestor orch that may not write the beam's board. That is the case D7's rationale rules out.
   - The record does not say whether the post fails and retries, or falls back.

4. MEDIUM · design · `_lym/discussion/decision-record.md` D8 — D8 replaces "today's bug notes" with "the set of notes that were covered at it". Today's set deliberately keeps a note whose chain did not read, if the last tick held it.
   - Evidence: `recordedBugNotes`, `internal/dobbyengine/triage.go:61-74`, and LevelUnread in `internal/beamcli/dobbyintake.go` `bugNotes`.
   - Without that carry, one tick with a transient chain-read failure leaves the note uncovered at that tick. Held rule 3 ("created before the last recorded tick started and not covered at that tick") then holds it permanently.
   - With four keys now read over the chain, a failed read is more likely. The record is silent on unread-chain notes.

5. LOW · design · `_lym/discussion/decision-record.md` D6/D9 — The note reader strips only the `bug` label from a note's module labels. Under `triage_types: [bug, enhancement]`, an enhancement note's type label shows up as a module label.
   - Evidence: `ModuleLabels: slices.DeleteFunc(..., label == gateslot.BugLabel)` in `internal/beamcli/dobbyintake.go` `bugNotes`.
   - The orch groups notes by module label (`contracts/orchrole/role-autonomy.md:160`), so `enhancement` would form a spurious group.
   - D6 widens coverage to every listed type without saying the stripped set widens with it.

Tool calls:
1. grep for `.On()` readers, `ApplyAutonomy` callers and `StampAutonomy`: the manifest did not show which callers read autonomy as a bool.
2. `orchengine/state.go` level type and `beamcli/dobbyintake.go` `bugNotes`: the note reader's LevelUnread and label handling was not in context.
3. grep for persisted autonomy json fields, the `arbiterstop` struct, the severe.go level use and `stopclass.Level` conversions: needed to know which stamps and readers persist the level.
4. grep of `hubreconcile` and `dobbyengine` reinterpret functions: to see every store the `unattended` precedent reached.
5. grep of `orchcli` `NotifyFromScoped` routing: to learn where a dobby line lands.
6. `runAutonomy`, `loomengine.ApplyAutonomy` and the overview at line 1664: to check D3's Discussion and raddle cells against today's trigger level.

No throwaway repositories created.

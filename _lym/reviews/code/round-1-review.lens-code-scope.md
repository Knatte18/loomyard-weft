```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It maps each change in the diff to a goal point of the decision record's board entry and flags any change or goal point left without a match.

**Decisions** (record alone; it has no `Added after Discussion` entries)
- G1: the level `unattended` is renamed `full` everywhere: the config value, the code's names, the stencils, the orch role texts, the docs and the glossary.
- G2: the glossary's autonomy line drops "full auto" from its never-list, and the glossary gains a line for the `full` level.
- G3: the rename is mechanical and runs alone.
- G4: the hub's `nicknames` entry reads "auto full" as `full` once the change lands. That is after landing and outside this repository, so no change is owed.

**Per change**
- C1, the config value (`beamsetting.AutonomyFull`, dobbyengine `config.go`/`tasksetting.go`/`template.yaml`, `checkTaskSetting`): G1.
- C2, the code names (dobbyengine/stopclass/orchengine constants, the `FullAutonomy` seam in shedadapters/shedrecipe/envkit/battencli, loomcli circling/wiring/driftwiring, orchcli, hubgeom `autonomyTexts`, the orch prompt line): G1.
- C3, the texts (orch-role.md, role-autonomy.md, the bouncer/arbiter stencils, shed-recipe-spec.md, docs/overview.md, doc comments in boardengine/hubgeom/orchcli/stopclass/shedadapters/dobbyengine): G1.
- C4, the glossary (drops "full auto" from the never-list, renames the level's line to **full autonomy**, admits "full auto" and "auto full" for it): G2. The other glossary edits trace to no goal point; see F1.
- C5, the migration (`ReinterpretAutonomyFull`, `ReinterpretProfileAutonomyFull`, `renameProfileValues`, `RenameRunSettingsValues`, `flagRetiredValues`/`retiredMeaning`, configreg registration, the hubreconcile walk and doc): forced by G1. Renaming a value no layer admits any more requires a reinterpretation and a rename in run_settings (`pattern/PATTERN-config-layers.md`, "Config reinterpretation").
- C6, the renamed and reshaped tests, plus the new refusal row for `unattended` (`internal/dobbyengine/config_test.go:144`): forced by C1, C2 and C5.
- C7, commit 5a338e810 (comment rewrap in reinterpret.go, walk.go, circling.go, shedadapters/doc.go): forced, since it only rewraps comments the diff wrote.
- C8, commit 32b8b0da9 (configreg_test.go expected IDs): forced by C5.

**Per decision**
- G1: C1, C2, C3, C5. The docs part is incomplete: `docs/research/` is left unchanged (F2).
- G2: C4.
- G3: C1–C8. Nothing in the diff goes beyond the rename and what it needs to carry a hub across; the history shows no unrelated work.
- G4: no change, and none is owed.

**Findings**

F1. LOW, scope. `internal/heddleengine/glossary.md:29-30`
- Summary: the glossary edit goes past G2. It newly admits "auto" for the autonomy line ("\"auto\" is fine for it"), adds "unattended mode" to the full level's never-list, and changes the level's wording from "stricter level" to "highest level". G2 asks only that "full auto" leave the never-list and that a line exist for `full`.
- Evidence: diff piece 014, lines 29-30. The decision record's `## Goal` names only those two glossary changes.
- Fix: remove the "\"auto\" is fine for it" admission, or have the parent rule it in.
- "Never: unattended mode" can stand as part of the rename.

F2. LOW, scope. `docs/research/bolt-readme-settings-study.md:57`, `docs/research/orch-unattended-rules.md:1-32`
- Summary: G1 says the rename runs "everywhere … the docs", but the diff leaves research docs that name the level `unattended`. Examples:
  - `docs/research/bolt-readme-settings-study.md:57` lists the levels as `off`, `on`, `unattended`.
  - `docs/research/orch-unattended-rules.md` describes the rules for `beam.autonomy: unattended` and the glossary's "unattended autonomy".
- The change description treats these as dated records, but the answer key carries no exception for them.
- Evidence: the handler's grep output for `docs/research`, and summary.md's "Design decisions".
- Fix: rename the level in these research docs, or have the parent record the exception.

Tool calls:
- `git show --stat` of 5a338e810 and 32b8b0da9: my context had the range's combined diff but not which files each fix commit touched, which I needed to classify those two commits.

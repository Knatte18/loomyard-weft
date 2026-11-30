```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each name, value, message and file shape the diff changes, I checked what else reads or describes it.

**Affected set, per change**

- **Config value `unattended` → `full`** (`beamsetting.AutonomyFull`, `dobbyengine.AutonomyFull`, the `checkTaskSetting` refusal text, the template comment).
  - Readers: the dobbyengine lookup, the load check and the local values check; `hubgeom.Autonomy`/`AutonomyWithRefusal` and the board files' `autonomyTexts`; the `orchAutonomy` mapping in orchcli; the `StampAutonomy` stamp; the stopclass levels; the arbiter prompt's `{{.autonomy}}`; loomcli's circling and wiring.
  - Tests that assert the refusal text (`[false true full]` and the way forward) were updated.
  - Covered.
- **Code names**: `LevelFull`, `orchengine.AutonomyFull`, `autonomyFullLine`, `FullAutonomy` on `shedrecipe.Env` and `BouncerConfig`, `fullAutonomyAcceptHold`, `circlingWayFull*`, `RenameRunSettingsValues`.
  - A grep for `AutonomyUnattended`, `LevelUnattended`, `RenameRunSettingsModes`, `unattendedAcceptHold`, `circlingWayUnattended` and `.Unattended` finds nothing left.
  - battencli's `intentionallyNil` seam list, the envkit `FullEnv` fixture and the wiring tests were renamed too.
  - Covered.
- **Orch texts, stencils, spec, overview, glossary**: `orch-role.md`, `role-autonomy.md` (whose `## Full autonomy` section the role points at by name), `loom-template-arbiter.md`, the two bouncer stencils, `shed-recipe-spec.md`, `docs/overview.md`, `glossary.md`.
  - A grep of `contracts/`, `PATTERN.md`, `pattern/` and `docs/*.md` finds no remaining level-sense `unattended`.
  - The only remaining hits outside `docs/research/` use the plain "no operator present" sense, such as `loomengine/template.yaml:4`, or are the retired value inside the migration.
  - None of the changed stencils drops, weakens or contradicts a rule; each change only swaps the level name.
  - Covered.
- **New reinterpretations `beam-autonomy-full` and `profiles-autonomy-full`**, registered in `configreg.go:151,171`.
  - The registry tests pin their ids and order (`configreg_test.go:43,95`).
  - `hubreconcile` runs them through `reinterpretationModules = configreg.Modules`, and `walk.go:576` snapshots their markers through the same list.
  - `PATTERN-config-layers` § Config reinterpretation asks for a rewrite or a flag with a way forward, plus a rename of the board's `run_settings` on every walk. All three are present (`reinterpret.go:106-113`, `walk.go:422`).
  - No PATTERN change is declared, so none is owed.
  - Covered.
- **`flagRetiredValues` key list and skip**: its callers are `ReinterpretPerTaskSettings`, `ReinterpretPullRequestModes` and `ReinterpretAutonomyFull` (`reinterpret.go:83,111,255`). The lines each flags and the `pullRequestFiles` it returns are unchanged for the two existing callers. Covered.
- **`retiredMeaning` and `retiredFlag` for the autonomy key**: the expected lines in `reinterpret_test.go:412,426,436,533` match. Covered.
- **`RenameRunSettingsModes` → `RenameRunSettingsValues`**: the one caller is `walk.go:422`, and the hubreconcile `doc.go` and `walk.go` comments were updated. Covered.
- **Halt-notice stamp value** (`orchcli/notify.go:107`): no Go code parses it; the orch role texts read it, and they now name `full`. See F1 for a notice stamped before the upgrade.
- **Commit messages**: the range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. No assertion at the base is loosened: `config_test.go:144` adds a refusal row.
- **The hub's `nicknames` entry, which still reads `unattended`**: it lives in `CLAUDE.local.md`, which is untracked (`git ls-files` returns nothing), so it is outside the diff. The change description says so. Not a finding.

**Findings**

F1. Severity LOW, class `consistency`.
- Location: `contracts/orchrole/role-autonomy.md:5,13`.
- Summary: `role-autonomy.md` handles only notices stamped `true` or `full`. A halt notice stamped `autonomy: unattended` by the old build, and still unread or pending when the binary changes, matches no rule. The orch has no direction to read it as `full`, so it may relay the halt or settle it under the wrong level.
- Evidence: `orchcli/notify.go:107` writes `string(level)` into the mail text. The new `role-autonomy.md` lines 5 and 13 name only `true`, `full` and `false`.

No other member of the affected set is left wrong.

Tool calls:
1. Grep for old identifiers in all files, and for `unattended` in `PATTERN.md`, `pattern/`, `contracts/` and `docs/`: to confirm no stale reference outside what the earlier grep covered.
2. Grep for `unattended` in file types other than `.go` and `.md`, plus `PATTERN.md` autonomy rules and the glossary embedding: the earlier grep was limited to `.go`, `.md`, `.yaml` and `.json`.
3. Grep for parsers of the `autonomy:` stamp and for whether `CLAUDE.local.md` is tracked: needed to judge the stamp's consumers and whether the nickname file belongs to the diff.

# Card 2 — autonomy-level-migration

**Create:**
- `plan:internal/dobbyengine#AutonomyLevelsReinterpretationID` -> `const AutonomyLevelsReinterpretationID = "beam-autonomy-levels"`
- `plan:internal/dobbyengine#ReinterpretAutonomyLevels` -> `func ReinterpretAutonomyLevels(existing []byte, worktrees []configengine.HubWorktree) (rewritten []byte, rewrote, flagged []string, err error)`
- `plan:internal/dobbyengine#ProfileAutonomyLevelsReinterpretationID` -> `const ProfileAutonomyLevelsReinterpretationID = "profiles-autonomy-levels"`
- `plan:internal/dobbyengine#ReinterpretProfileAutonomyLevels` -> `func ReinterpretProfileAutonomyLevels(existing []byte, _ []configengine.HubWorktree) (rewritten []byte, rewrote, flagged []string, err error)`
- `plan:internal/dobbyengine#CarryAutonomyLevels` -> `func CarryAutonomyLevels(worktrees []configengine.HubWorktree) (carried, flagged []string)`
- `plan:internal/dobbyengine#carryAutonomyRenames` -> `func carryAutonomyRenames(worktrees []configengine.HubWorktree, renames map[string]map[string]string) (carried, flagged []string)`
- `plan:internal/dobbyengine#renamedText` -> `func renamedText(value any) (string, bool)`
- `plan:internal/hubreconcile#carryAutonomyLevels` -> `func carryAutonomyLevels(geom Geometry, worktrees []fabriclayout.CodeWorktree, label string)`

**Edit:**
- `internal/dobbyengine#renamedValues`
- `internal/dobbyengine#CarryAutonomyFull`
- `internal/dobbyengine#RenameWorktreeValues`
- `internal/dobbyengine#RenameRunSettingsValues`
- `internal/dobbyengine#flagRetiredValues`
- `internal/dobbyengine/doc.go`
- `internal/dobbyengine#TestReinterpretProfileRenamedValues`
- `internal/dobbyengine#TestRenameWorktreeValues`
- `internal/dobbyengine#TestCarryAutonomyFull`
- `internal/dobbyengine#TestReinterpretAutonomyFull`
- `internal/configreg#Modules`
- `internal/configreg/doc.go`
- `internal/hubreconcile#walkHub`
- `internal/hubreconcile/doc.go`
- `internal/hubreconcile_test#TestEnsure_StaleWalk`

**Uses:**
- `internal/dobbyengine#renamedAutonomyBooleans`
- `internal/hubreconcile#carryAutonomyFull`
- `internal/hubreconcile_test#newStaleHub`
- `internal/hubreconcile_test#orchMail`
- `internal/hubreconcile_test#unmarkReinterpretation`
- `internal/dobbyengine#carryHub`

**Intent:**
Carry every stored `false` and `true` of beam.autonomy across to `off` and `halts` (D2), as the `unattended` to `full` rename did, matching YAML and JSON booleans as well as text.

- `plan:internal/dobbyengine#ReinterpretAutonomyLevels` rewrites the hub base beam.yaml through `rewriteHubFile` with `renamedAutonomyBooleans`, and flags the worktree files that still hold an old level through `flagRetiredValues`, as `ReinterpretAutonomyFull` does.
  `rewriteHubFile` already matches a boolean, since it reads the scalar node's text.
- `plan:internal/dobbyengine#ReinterpretProfileAutonomyLevels` renames the levels in run profiles' beam blocks through `renameProfileValues`, which matches a boolean node's text the same way.
- `configreg#Modules` registers the beam one after `AutonomyFullReinterpretationID`'s, with `RunsWithoutFile: true`, and the profiles one after `ProfileAutonomyFullReinterpretationID`'s.
- `renamedValues` lists `renamedAutonomyBooleans` beside the others, so `RenameWorktreeValues` (every walk of every worktree's own file) and `RenameRunSettingsValues` (every board entry's `run_settings`) rename the levels too.
  Both read a value through `plan:internal/dobbyengine#renamedText`, which answers a text as itself and a bool as `"true"` or `"false"`, so a boolean matches as text does; `flagRetiredValues` reads through it too.
  `RenameWorktreeValues` writes the replacement as text.
- `plan:internal/dobbyengine#CarryAutonomyLevels` rewrites this machine's local beam.yaml files, untracked, with the shared `plan:internal/dobbyengine#carryAutonomyRenames`, which `CarryAutonomyFull` now calls with `renamedAutonomyLevels`.
  The helper reads the local value through `renamedText`, so a boolean is carried.
  A local file it cannot rewrite is flagged with its way forward, `lym config beam --layer local --set autonomy=<new level>` in that worktree, since the marker below stops a retry and the file refuses to load until then.
- `plan:internal/hubreconcile#carryAutonomyLevels` runs it once per machine behind its own marker, `geom.carriedMarker(dobbyengine.AutonomyLevelsReinterpretationID)`, as `carryAutonomyFull` does, and mails what it carried once through `notifyCarried`.
  `walkHub` calls it right after `carryAutonomyFull`.
- The hub-wide rewrite mails the prime orch once, in the walk's one reinterpretation notice; a second walk finds every marker written and no old level left, so it changes nothing and mails nothing.
- A machine on an older build then refuses `off` and `halts` in a hub file, as it refused `full`; `configengine.RefusalOfNewerBuild` already marks that as build skew with the current binary as the way forward, unchanged.
- The doc comments of `internal/dobbyengine`, `internal/configreg` and `internal/hubreconcile` name the new rename beside the `unattended` one,
  and so do the file header comments of `internal/dobbyengine/reinterpret.go` and `internal/hubreconcile/reinterpret.go`, which list the renames each file carries.

Tests:
- `TestEnsure_StaleWalk` (tier1) gains the D1, D2 criterion: the hub base beam.yaml holds `autonomy: true`, the pair's worktree beam.yaml `autonomy: false`, its local beam.yaml `autonomy: true`, a board entry's `run_settings` `{"beam":{"autonomy":false}}` and a profile block `autonomy: true`, with this change's board and machine markers unwritten.
  After one walk they read `halts`, `off`, `halts`, `off` and `halts`; `orchMail` holds one reinterpretation notice naming the hub file and profile rewrites and one carry notice for the local file; the second walk changes no file and mails nothing.
  The test's existing `unattended` fixtures move to other worktree files or stay as they are, since both renames run in one walk.
- `TestReinterpretProfileRenamedValues`, `TestRenameWorktreeValues` and `TestReinterpretAutonomyFull` gain rows for a boolean `true` and `false` in a block, a worktree file and the hub file, and `TestCarryAutonomyFull` a local file holding the boolean `true` carried by `CarryAutonomyLevels` (tier0, under 1 second added).
  The existing rows that keep `autonomy: true` unchanged under the `unattended` rename stay, now asserting `ReinterpretAutonomyFull` alone.

**ImpactSummary:** Two new registered reinterpretations and one machine carry, plus boolean matching in three shared rename helpers; every caller runs inside `hubreconcile`'s walk, so the change reaches nothing outside the migration.

**Commit:** 2: Carry beam.autonomy's false and true across to off and halts

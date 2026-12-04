# Card 7 — role-renders-table

**Create:**
- `plan:internal/stopclass#RenderActions` -> `func RenderActions(keys map[SettingKey]string) string`
- `plan:internal/loomengine#DiscussionInteractiveKeyName` -> `func DiscussionInteractiveKeyName() string`
- `plan:internal/loomengine#RaddleAutoApproveKeyName` -> `func RaddleAutoApproveKeyName() string`
- `plan:internal/driftengine#JudgeAskParentKeyName` -> `func JudgeAskParentKeyName() string`
- `plan:internal/orchengine#autonomyTableKeys` -> `func autonomyTableKeys() map[stopclass.SettingKey]string`
- `plan:internal/orchengine#AutonomyTable` -> `func AutonomyTable() string`
- `plan:internal/orchengine#autonomyTableMarker` -> `const autonomyTableMarker = "autonomy_table"`
- `plan:internal/orchengine#TestOverviewAutonomyTable_MatchesTheRenderer` -> `func TestOverviewAutonomyTable_MatchesTheRenderer(t *testing.T)`

**Edit:**
- `internal/stopclass/doc.go`
- `internal/orchengine#RenderRoleFile`
- `internal/orchengine/doc.go`
- `internal/orchengine#orchengineAllowedImports`
- `internal/orchengine#TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt`
- `internal/driftengine/doc.go`
- `contracts/orchrole#OnDemand`
- `contracts/stencils#TestStencils_TopLevelMarkers`
- `contracts/orchrole/role-autonomy.md`
- `contracts/orchrole/orch-role.md`
- `contracts/orchrole/role-slack.md`
- `docs/overview.md`
- `README.md`
- `internal/heddleengine/glossary.md`
- `internal/heddleengine/board-policy.md`

**Uses:**
- `internal/stopclass#Actions`
- `internal/stopclass#Decide`
- `internal/beamsetting#TriageCadenceKey`
- `internal/beamsetting#TriageTypesKey`
- `internal/beamsetting#TriageBatchMinKey`
- `internal/beamsetting#TriageBatchCountKey`

**Intent:**
Render the action table into the orch's autonomy role file and the overview, and rewrite the role text and docs around the new levels (D5, D10's `halts` and settlement table lines).

- `plan:internal/stopclass#RenderActions` renders the action rows as one markdown table, in `Actions` order: a header `| Action | off | halts | full |`, one line per row with its text, each `%s` filled from keys, and its verdict per level, a `setting` cell reading `setting: <key name>`.
  It is the one markdown renderer of the table; it imports only `fmt` and `strings`.
- `plan:internal/orchengine#autonomyTableKeys` maps each `stopclass` `Key…` id to its display name built by `configengine.KeyName` from named constants:
  `beamsetting.Module` with `beamsetting.AutonomyKey` and the four triage keys, and the three new helpers, which return `configengine.KeyName` over each engine's own unexported module and key constants:
  `plan:internal/loomengine#DiscussionInteractiveKeyName` (motif.discussion.interactive), `plan:internal/loomengine#RaddleAutoApproveKeyName` (loom.raddle.auto_approve) and `plan:internal/driftengine#JudgeAskParentKeyName` (drift.judge_ask_parent).
  `orchengine` imports `loomengine`, `driftengine` and `beamsetting` for them; neither engine imports `orchengine`, directly or through its dependencies.
  `orchengineAllowedImports` gains the three, each with its reason, so `TestSeamInvariants_AllowlistOnly` keeps passing.
- `plan:internal/orchengine#AutonomyTable` returns `stopclass.RenderActions(autonomyTableKeys())`.
  `RenderRoleFile` fills role-autonomy.md's one marker, `plan:internal/orchengine#autonomyTableMarker`, with it when it writes the on-demand files, its signature unchanged; every other on-demand file still renders with no values.
  `OnDemand`'s doc says role-autonomy.md carries that one marker, and `TestStencils_TopLevelMarkers` gains a row pinning it for `orchrole.OnDemand["role-autonomy.md"]`.
- `contracts/orchrole/role-autonomy.md` holds the table at `{{.autonomy_table}}` under a heading saying what each verdict means, as card 3's `Verdict` docs say, and that an `operator` cell at `full` is no ask but a hold or an entry left.
  It drops every per-level statement the table now makes: what `full` makes and releases, which accepts it refuses, that a scope change and a cancel leave the severe list at `full`, and the `### Triage of bug notes` section, which card 8 moves.
  It keeps the how of each action: settling a halt, the why on every call, chases, holding a run, a Sketch, a drained beam, PR-Review, Releasing every other note's steps and Reaching Slack.
  The two severe-class lists become one list, each class naming the table row that decides it per level, such as a scope change under scope-note and a cancel under cancel.
  It names the levels `off`, `halts` and `full`, reads at every level except `off`, and says a notice stamped `true` is settled as `halts`, `false` as `off` and `unattended` as `full`.
- `contracts/orchrole/orch-role.md` and `role-slack.md` name the levels `off`, `halts` and `full` where they say autonomy is on, `autonomy: full` or `false`; orch-role.md's on-demand list reads role-autonomy.md "while your autonomy is halts or full, or a halt notice carries an `autonomy:` value other than `off` or `false`".
- `docs/overview.md` gains an `### Autonomy` subsection in its orch section: the three levels, where the table lives, and the table between `<!-- lym:autonomy-table -->` and `<!-- /lym:autonomy-table -->` marker lines, equal to `AutonomyTable()`.
  Its toggle line names `auto off`, `auto halts` and `auto full` stepping off, halts, full and back, and its other level mentions (the Slack hook's "autonomy is on", the intake's "full") name the new levels.
- `README.md`'s beam.autonomy sentence names `off`, `halts` and `full`.
- `internal/heddleengine/glossary.md` gains the `halts` line and the widened `settlement table` line exactly as D10 words them, and its `autonomy` and `full autonomy` lines name `halts` and `full` as autonomy's levels.
- `internal/heddleengine/board-policy.md` says "under halts or full" where it says "under autonomy" and names no level `true` or `on`.
- `orchengine` and `driftengine` doc.go name the renderer and the new key-name helper.
- `internal/stopclass`'s package doc names `RenderActions` as the renderer of the action rows, and says `Decide` is the one reader of a row's verdict for a branch.

`plan:internal/orchengine#TestOverviewAutonomyTable_MatchesTheRenderer` (tier0, under 1 second added) reads `docs/overview.md` from the module root through `scankit.Root`,
and checks it through one helper in its test file that cuts the block between the markers out of a whole document and reports any difference from `AutonomyTable()`.
The helper reports nothing over the file as it stands, and reports a mismatch over the same document with one verdict cell inside the markers changed, so a changed cell fails through the same cut and comparison the file passes: the D5 criterion's overview half.
`TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt` asserts the written role-autonomy.md holds `AutonomyTable()` and no unfilled marker: its role-file half.

**ImpactSummary:** One new renderer in the leaf `stopclass`, one fill in `RenderRoleFile` with its signature kept, three small exported key-name helpers, and doc and role text; no verb's behaviour changes.

**Commit:** 7: Render the settlement table into the orch's autonomy role and the overview

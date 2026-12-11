# Card 10 — row-enforcement

**Create:**
- `plan:internal/stopclass#enforcement` -> `type enforcement string`
- `plan:internal/stopclass#enforcedByCode` -> `const enforcedByCode enforcement = "code"`
- `plan:internal/stopclass#enforcedByOrchRole` -> `const enforcedByOrchRole enforcement = "contracts/orchrole/orch-role.md"`
- `plan:internal/stopclass#enforcedByRoleTriage` -> `const enforcedByRoleTriage enforcement = "contracts/orchrole/role-triage.md"`
- `plan:internal/stopclass#enforcedByRoleIntake` -> `const enforcedByRoleIntake enforcement = "contracts/orchrole/role-intake.md"`
- `plan:internal/stopclass#enforcedByRoleBeams` -> `const enforcedByRoleBeams enforcement = "contracts/orchrole/role-beams.md"`
- `plan:internal/stopclass#enforcedByBoardPolicy` -> `const enforcedByBoardPolicy enforcement = "internal/heddleengine/board-policy.md"`
- `plan:internal/stopclass#RowEnforcement` -> `func RowEnforcement(action Action) string`

**Edit:**
- `internal/stopclass#actionRow`
- `internal/stopclass#actionTable`
- `internal/stopclass/doc.go`
- `internal/stopclass_test#TestAutonomyLevels_ComparedOnlyInStopclass`

**After:**
- `3-bouncer-hooks-split`
- `5-drop-slack-operator-only`

**Intent:**
Each action row declares what enforces it (D7).
`actionRow` gains `enforcedBy enforcement`: `enforcedByCode` where production Go outside `internal/stopclass` asks `Decide` for the row and acts on every one of its cells,
or the repository path of the shipped file whose rule points the orch or an agent at the table.
The empty value is no enforcement, which the test refuses.

The rows, by D7's rule:
- `code`: `budget-accept`, `blocking-escalate`, `discussion`, `chase`, `knock-off`, `intake`, `drift-judge`, `beam-drained`, `orch-wake`, `arbiter-ruling`, `hard-cap-extend`, `tackler-hand-back`, `landing-rerun`, `nudge-await`, the six `piecer-` rows, the three `triage-agent-` rows, `autonomy-route`, `held-round-hold` and `answerer-start`.
- `contracts/orchrole/role-triage.md`: `darn-from-triage`, `darn-from-note`, `motif-from-note` and `task-from-note`; the first three are mixed rows whose `lym` cell Go acts on and whose `operator` cells the role text holds.
- `internal/heddleengine/board-policy.md`: `release-draft`, `note-remove-merge` and `tidy-remove-note`, the last a mixed row.
- `contracts/orchrole/role-intake.md`: `intake-by-orch`.
- `contracts/orchrole/role-beams.md`: `end-review`.
- `contracts/orchrole/orch-role.md`: every other row, `resume`, `design-question`, `accept-held` and `raddle-proposal` among them.
D7 names `slack-operator-only` as a `text` row of `orch-role.md`; card 5 dropped that row, so no row carries it.
The paths are named constants of type `enforcement` (PATTERN-code-conventions); card 15 gives each named file its rule that names the row ids.
`doc.go` says each row declares its enforcement and where the table renders it.
`RowEnforcement`, in `export_test.go`, returns the row's `enforcedBy` as text for the external test.

Test (D7 acceptance, tier0).
`TestAutonomyLevels_ComparedOnlyInStopclass` already walks the production Go files under `cmd` and `internal` outside `internal/stopclass/` with `scankit.Walk` and `scankit.RequireFloor`; its one walk also collects every selector `stopclass.<Identifier>` of each file but `internal/beamcli/autonomytable.go`, so the tree is walked once for both scans.
After the walk it parses the const block of `internal/stopclass/actions.go` with `go/parser` to map each `Action` constant's identifier to its value, and for each of `stopclass.Actions()` it fails on an empty enforcement, on `code` with no reference to the row's constant, and on a path that does not exist under `scankit.Root`.
Its doc comment and the file's opening comment say it also holds D7's enforcement.
The reference scan holds `code` rows only; a reference is not proof the site asks `Decide`, which review holds (D7's bound).
The widened test adds about 0.1 seconds to one tier0 run, since it walks no second tree.

**ImpactSummary:** one new field set on every row of the leaf table, read by the existing scan test widened over the same walk; no verdict changes and nothing renders the field until card 13.

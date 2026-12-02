# Status line records the row name as its kind

The status line's `--kind` recorded the strand's role segment, such as `darn`, instead of the row name its docs promise, such as `Darn-Write`.
`shuttleengine.Spec` carried no row name, so `sessionKind` in `claudeengine/statusline.go` could only return the role.
Every row of one recipe therefore landed in one coarse group, and the account forecast, which reads the ledger by kind, grouped too coarsely.

## What changes

- `shuttleengine.Spec` gains `RowName`, the name of the recipe row whose producer, perch or fixer the run is.
- `sessionKind` now takes the row name, the role and the config role, and returns the first that is set, in that order.
  A launch with a row name records it; any other launch records its role, which is `orch` for an orch.
  `OpenLaunch` passes no row name, so an interactive open keeps recording its role.
- The row name is filled wherever a run spawns a session for a row:
  - `seatengine.Table` carries `RowName` and `seatSpec` copies it onto every seat, which covers the burler review and fix tables.
  - The weaver, webster, bouncer, multi-LLM, landing, friction-reflect and merge-resolve adapters pass the row's name down through their `Deps` or `Spec`.
  - `gatefixer.Spec` carries `RowName`, which `loomcli` fills from the request's row.
  - The tackler in `sheddriver` and the Sampler-Session row's interactive agent in `loomshed` set it from their row name.
- Webster persists the row name: `websterengine.State` gains `MasterRow` (`json:"masterRow,omitempty"`), written when the Master spawns.
  The recovery, plan-fixer and verify-fixer sessions read the row name from it, not from `Deps`.
  A run resumed from a state written before the field records the role for those sessions.
  The field is additive and omitted when empty, so a revert leaves old and new state files readable.
- A run that no row spawns leaves `RowName` empty and records its role as before.

## Design decisions

- The row name is a field on the shared `Spec`, not derived from the role, so the engine stays ignorant of recipes and each spawn site supplies the name it already holds.
- `samplerengine.SessionSpec` stays row-agnostic; `loomshed` sets the row name after building it.
- `OpenLaunch` is left alone: it opens a session for a person, not a row.

## Tests

- A row of `TestPrepare_ExportsTheResolvedAccount` in `claudeengine/accountenv_test.go` launches with row name `Darn-Write` and role `darn`, and asserts `--kind Darn-Write`.
  It fails if `sessionKind` stops preferring the row name.
- `TestSamplerSession` asserts the started session's spec carries `NameSamplerSession` as its row name.
- `multillm_test.go` is updated for the new field.

## To check by hand

- Spawn sites outside those listed, if any, still record their role.
  Search for `shuttleengine.Spec{` and `seatengine.Table{` literals that name a row but leave `RowName` unset.
- Run a recipe and inspect the usage ledger: its entries should carry row names such as `Darn-Write`, not `darn`.

## Merge danger

**Door:** two-way
**Blast radius:** ledger

The change touches `shuttleengine`, `seatengine`, `burlerengine`, `weaverengine`, `websterengine`, `gatefixer`, `mergeresolve`,
`frictionengine`, `landingshed`, `loomshed`, `loomcli`, `sheddriver` and `shedadapters`.
A wrong row name at any of them mislabels the usage ledger's kind and so the account forecast's groups, and breaks no run.

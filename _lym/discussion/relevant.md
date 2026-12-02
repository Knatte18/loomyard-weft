# Relevant files

- `internal/loomengine/tapestry.yaml` — the template that becomes jacquard's
- `internal/loomengine/template.yaml` — loom's template, whose discussion block becomes motif's
- `internal/loomengine/movedkeys.go` `loomMovedKeys`, `tapestryMovedKeys` — the in-module move tables the new modules inherit
- `internal/configreg/configreg.go` — registers the tapestry and loom modules
- `internal/configreg/runsettings.go` `MoveSettings`, `MoveRunSettings`, `refuseMovedKeys` — run_settings and block moves, and the old-name refusal
- `internal/configreg/settinglookup.go` — answers and checks a recipe row's setting reference
- `internal/configengine/layers.go` `Spec` — holds MovedKeys, where the cross-module table joins
- `internal/configengine/config.go` `refuseMovedKeys`, `ReinterpretedMarker` — the load's old-name refusal and the reinterpretation marker
- `internal/configsync/configsync.go` — applies the move table on every reconcile
- `internal/hubreconcile/walk.go` — the binary-change walk that carries moves to run_settings
- `internal/runprofile/reinterpret.go` `ReinterpretJacquardBlocks` — derives a profile's jacquard block from its tapestry block
- `contracts/recipes/motif-recipe.yaml` — the Discussion rows, the only recipe naming loom.discussion keys
- `pattern/PATTERN-config-layers.md` — the rules the move must follow and the entry it changes

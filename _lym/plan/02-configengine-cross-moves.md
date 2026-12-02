# Card 2 — configengine-cross-moves

**Create:**
- `plan:internal/configengine#CrossMove` -> `type CrossMove struct`
- `plan:internal/configengine#MovedAwayName` -> `func MovedAwayName(spec Spec, path string) (newName string, moved bool)`

**Edit:**
- `internal/configengine#Spec`
- `internal/configengine#Set`
- `internal/configengine#ValidateLocal`
- `internal/configengine_test#TestValidateLocal`

**Extends:**
- `internal/configengine/doc.go`

**Uses:**
- `internal/configengine#KeyName`
- `internal/configengine#movedKeyError`

**Intent:**
Give a module's spec the two tables the cross-module move needs (D2, D5), in `internal/configengine/layers.go`.

`CrossMove` is one entry of a module's cross-module move table, owned by the new module: fields `Module` (the old module), `Key` (the old dotted key in it; empty names the whole module), `Path` (the dotted path in the owning module it moves to; empty names the owning module's root) and `ScalarLeaf` (the leaf a non-mapping value at `Key` lands at under `Path`, as `model` for a scalar `loom.discussion`; empty lands it at `Path` itself).
`Spec` gains two fields, no arrow since they are struct fields:
- `CrossMoves []CrossMove`, the table the owning module ships (D2).
- `MovedAway map[string]string`, set on the old module when it stays registered: each old dotted key that another module's table moves out of it, mapped to its full new name, so `discussion` maps to `motif.discussion` and a flat `discussion_max_bounces` maps to `motif.discussion.max_bounces`.

`MovedAwayName` answers the full new name of `path` in `spec`: when `path` equals a `MovedAway` key it returns that name, and when it lies under one it returns that name with the rest of `path` appended, so `discussion.reviewer_fan` answers `motif.discussion.reviewer_fan`.
It is exported because `configreg`'s refusals (Card 6) read it too.

`Set` refuses a pair whose key `MovedAwayName` answers, before any write, with `key <old full name> was moved to <new full name>; way forward: run "lym config <new module> --layer <layer> --set <new path>=<value>"`, the names rendered through `KeyName` and `<layer>` the layer the refused set named, as `movedKeyError`'s caller renders it; this is the refusal of `lym config loom --set discussion.<key>=…` D5 names.
Card 6's broad refusal test pins it over the registered `loom` spec.
`ValidateLocal` refuses a local unit `MovedAwayName` answers, after the moved-key check, with `key <old> was moved to <new>; way forward: run "lym config reconcile --apply" in this worktree to move a value the file holds, or "lym config <new module> --layer local --set <new path>=<value>" to set a new one`, marked `ErrInvalid`; a local file reaches it only with a key the template lacks, which it refused before with no way forward, and an editor save of `lym config loom --layer local` reaches it before the file is written.
The default and worktree layers keep `warnUnknownKeys`'s warning, which already names each layer's reconcile command (D5).

Rows: `TestValidateLocal` gains one row over a hand-built spec with `MovedAway` `{"discussion": "motif.discussion"}`, a local document holding `discussion: {max_bounces: 1}`, refused naming `motif.discussion.max_bounces`, `lym config reconcile --apply` and `lym config motif --layer local`.
The row adds under 0.05 s to one tier0 run.

**ImpactSummary:** Two new Spec fields default to empty, so every existing module's Set and ValidateLocal behave as before; only a spec that sets MovedAway refuses more.

```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1, F2 and F3 fix commits against their siblings.

Findings whose set I left unchecked: none.

**LOW**: `docs/shared-libs/configengine.md`, section Moved keys, the reordered sentences.
"In every layer but the machine layer, the way forward names that layer's reconcile command" now comes straight after "and `Set` refuses to write one".
A reader takes "the way forward" to cover `Set`'s refusal too, but that one names a `--set` of the new path, not a reconcile: `internal/configengine/set.go:57` has `run "lym config %s --layer %s --set %s=%s"`.
Before the fix the reconcile clause was attached to the load refusal, ahead of the `Set` clause.
Naming the load refusal ("the load refusal's way forward names …"), or moving the `Set` clause after it, would settle it.

No other findings:

- **F1:** both branches of `machineMoveWayForward` now end with `boardDirWayForwardClause`. Other refusals elsewhere that name a board-dir write without the clause predate this change and are outside it.
- **F2:** the load refusals of the other layers (`config.go:306`, `config.go:308`, `layers.go:383`) name a reconcile, as the doc says.
- **F3:** the extended case agrees with the subtest's name.

Throwaway repositories created: none.

Tool calls:

1. Grep for `--layer machine|default` under `internal` and `cmd`: my context held only the `configengine` clause sites.
2. Grep of the docs and `pattern` for moved-key wording: my context held only some lines of those files.
3. Grep for `movedKeyError(`: I had not seen `Set`'s way forward.
4. Grep for `refuseMovedKey(spec`: I had not seen the other layers' ways forward.

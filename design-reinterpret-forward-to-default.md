# Let a config reinterpretation move a whole-entry pin forward to a new default

`reinterpret-forward-to-default` · Note · enhancement, docs, config, pattern

Depends on: [`gate-diff-own-packages`](design-gate-diff-own-packages.md)

## Seen (2026-12-01)

`gate-diff-own-packages` added the reinterpretation `gate-writer-keys-scope-own` (`MoveWriterKeysToOwnScope` in `internal/gateslot/reinterpret.go`).
It rewrites a hub's explicit `scope: diff` on the `darn-write` and `code-burler-fix` gates to `scope: own`, as that task's entry asked.
The rule "Config reinterpretation" in `pattern/PATTERN-config-layers.md`, the `configreg.Reinterpretation` type doc in `internal/configreg/configreg.go`
and the Reinterpretations section of `internal/configreg/doc.go` allow only a rewrite that keeps the hub's old meaning, or a flag with a way forward.
The run's scope had closed, so it could not change them (its Code-Review round 1, finding F1).

## Idea

Widen the rule and both docs with the case the code now holds:
a reinterpretation may move a value a hub pinned only by holding a whole per-name entry forward to a new template default,
reporting each rewrite.

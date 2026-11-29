# planglyph.NewIndex is reached only by tests: remove it or give it a caller

`remove-planglyph-newindex` · Task · enhancement, quarry, loom · running · Code-Burler-Review

## Seen

The upkeep check `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go`)
failed on main at `27d89c844`:
`internal/planglyph.NewIndex` (`internal/planglyph/index.go`) is reached by no main package of the module.
`27d89c844` (`validate-plan-slow-silent`) removed its last production caller, `NewSlottedIndex`'s call for a nil slot pool.
`NewIndex` is called by tests in `internal/planglyph` and `internal/loomshed`.
`internal/planglyph/doc.go` still names it as the real `planindex.Index`.

## Idea

Remove `NewIndex`, or give it a first production caller.
On removal, its test callers move to `NewSlottedIndex` with a nil slot pool and nil progress, or to a helper in a `_test.go` file,
and the package doc and `NewSlottedIndex`'s doc comment stop naming it (`PATTERN-test-only-code`).

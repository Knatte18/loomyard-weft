# langtable.DependencyKinds is reached by no main package

`langtable-dependencykinds-dead` · Note · enhancement, farm

## Seen (board tidy 20261205T190407Z)

The upkeep check `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go`) fails at `83bdab2c1`:
`internal/langtable.DependencyKinds` (`internal/langtable/langtable.go:148`) is reached by no main package of the module.
`language-table-farm` (`83bdab2c1`) added it.
Its callers are the registry coverage tests in `internal/farmwire/dependency_test.go`, `internal/farmserve/language_test.go`
and `internal/farmlisten/language_test.go`.

## Idea

Remove the function, or give it its first production caller.
The three farm packages' registry tests still need the list of dependency kinds to check that each has an entry (`PATTERN-test-only-code`, `PATTERN-language-table`).

# Remove the uncalled fabricengine createArchiveTag

`dead-createarchivetag` · Note · enhancement, fabric

## Seen (2026-12-03)

The upkeep run after `fabric-runners-first` (`628d65b23`) failed
`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go`):
`internal/fabricengine.createArchiveTag` (`internal/fabricengine/archive.go:111`) is reached by no main package of the module.
A search of `internal`, `cmd`, `docs` and `pattern` finds no caller, test or production.
Its helper `createTagAt` still has callers in `archive.go`, `runners.go`, `ownerarchive.go` and `handover.go`.

## Idea

Remove `createArchiveTag`, or give it its first caller.

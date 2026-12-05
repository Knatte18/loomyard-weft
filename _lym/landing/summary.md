# Remove areaengine.AreaFile, which no main reaches

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` fails on `main` since the hub-wide `area.enabled` switch landed:
`internal/areaengine.AreaFile` is reached by no main package.
That change moved `hubregistry`'s area check onto `areaengine.UserConfigDir` and `AreaOn`,
which left the tests of `internal/hubregistry` and `internal/creelcli` the only callers of `AreaFile`.

## What changes

- `AreaFile` is deleted from `internal/areaengine/area.go`.
- The `hubregistry` test `AreaFileWithTheSwitchOnIsOn` and the `creelcli` test of an area hub's listing
  build the area file's path from `areaengine.UserConfigDir` and `areaengine.AreaFilePath`, as production code does.

## Design decisions

- Deleting the function, rather than giving it a production caller or an entry in the guard's allow list:
  every production path already joins `UserConfigDir` and `AreaFilePath` itself, and the two tests need nothing more.
- No new test: the failing test is the existing guard, which fails on the base and passes with this change.
  The two changed tests pass on the base too, since they only stop calling the deleted function.

## Merge danger

**Door:** two-way
**Blast radius:** area

verdict: fixed

## Parent changes

## Fixes

- `db3b76d18` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: moves the shell guard's source file pattern and its construction from `internal/shellguard/rows.go` into the new `internal/shellguard/sourcefiles.go`, lowers the `rows.go` ratchet entry from 1044 to its new count of 1039, and folds one two-line comment of `internal/landingshed/finalize.go` into one line, which brings it back to its 1716-line entry.
- `9a070fa1f` fixes `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`, which failed when the landing failure record's packages were run in full; it is `//lym:only upkeep`, so no task gate runs it. It adds allowlist entries for `internal/langtable`'s `ScopeKinds`, `RedFirstKinds`, `ExtrasKinds`, `BuildCacheKinds` and `kindsOf`, which read the package's unexported kind names for other packages' kind registry tests, under the same rule as the existing `internal/shedrecipe.Names` entry. Tier 2 over `./cmd/lym`, `./internal/shellguard` and `./internal/landingshed` then passes: 2068 of 2068.

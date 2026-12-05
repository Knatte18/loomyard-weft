# langtable: parse kind names through the declared kind lists

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym`) failed on main
because `langtable.ToolchainKinds` and `langtable.DependencyKinds` were called only from registry coverage tests,
so no main package reached them.

`parseRow` and `parseFarm` in `internal/langtable/langtable.go` now resolve a kind name through the exported lists
(`ScopeKinds`, `RedFirstKinds`, `BuildCacheKinds`, `ExtrasKinds`, `ToolchainKinds`, `DependencyKinds`).
Production code therefore reaches every list, and the tests keep using them as their oracle of which kinds a registry must cover.
The allowlist entries in `cmd/lym/testonlycode_linux_test.go` for the four lists and for `kindsOf` that the tests alone used are removed,
since the guard no longer needs them.
No test is added: reachability from a main is observable only through that whole-module guard, which failed on main; that it passes after the change is left to the hand check below.

## Design decisions

- `kindNamed` takes the kind list instead of the name slice and matches on `String()`, so the list a row is parsed against is the list a registry is checked against.
  Its type constraint is `~int` plus `fmt.Stringer`.
- The refusal text for an unknown kind is unchanged in form: it names the key, the spelled kind and the declared names in order.
  The names now come from each kind's `String()`, which indexes the same `*KindNames` slices as before.
- The doc comments of the six list functions now state both uses: the names a row may spell, and the kinds a registry must cover.

## To check by hand

- Run the tests of `cmd/lym` and `internal/langtable` to confirm the guard passes; this description's author did not run them.

## Merge danger

**Door:** two-way
**Blast radius:** langtable

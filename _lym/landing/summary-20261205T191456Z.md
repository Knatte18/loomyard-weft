# Language table: parse kind names through the declared kind lists

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` in `cmd/lym` failed on main.
`langtable.ToolchainKinds` and `langtable.DependencyKinds` had no production caller:
only the farm registry coverage tests in `internal/farmlisten`, `internal/farmserve` and `internal/farmwire` called them,
and the guard's allowlist did not hold them.

## What changes

- `kindNamed` in `internal/langtable/langtable.go` now takes a concern's kind list instead of its name list,
  and returns the kind whose `String` matches the spelled name.
  `parseRow` and `parseFarm` pass `ScopeKinds()`, `RedFirstKinds()`, `BuildCacheKinds()`, `ExtrasKinds()`, `ToolchainKinds()` and `DependencyKinds()`.
  Parsing the shipped table now reaches all six lists from every main that loads it.
  The refusal for an unknown kind name reads the same as before.
- The guard's allowlist in `cmd/lym/testonlycode_linux_test.go` drops the entries for `ScopeKinds`, `RedFirstKinds`, `ExtrasKinds`, `BuildCacheKinds` and `kindsOf`.
  Production reaches them now, and the guard fails on a stale entry.
- The six lists' doc comments now say a list holds both the names a row may spell and the kinds a registry must cover.

## Design decisions

- The fix gives the lists a production caller rather than adding two more allowlist entries.
  The parser already resolved kind names against the same data,
  so a list now serves both the parser and the registry coverage tests.
  That keeps every declared kind's set in one place and shrinks the allowlist.
- The registry coverage tests are unchanged:
  they still check each registry against the declared kinds.
- No new test is added.
  The regression test is the existing reachability guard, which fails on the base and passes with the fix;
  reachability from a main is observable only through that whole-module guard, so a new test would duplicate it.

## Merge danger

**Door:** two-way
**Blast radius:** langtable

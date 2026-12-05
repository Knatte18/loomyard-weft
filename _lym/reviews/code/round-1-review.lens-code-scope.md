```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced each change in the diff to the decision that asks for it.

**Decisions** (the board entry's goal points under `## Goal`, plus the one `Added after Discussion` entry)
- G1: give the coverage tests their kind lists without a production function that no main reaches. The entry suggests a test helper, or a production path that does run using the lists.
- G2: `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` passes on main again.
- A1 (parent, 2026-12-05), "No test seam": no new test is added, and the test file changes only in its `testOnlyCodeAllowed` allowlist.

**Changes, each traced to a decision**
- C1: `parseRow` and `parseFarm` now pass `ScopeKinds()`, `RedFirstKinds()`, `BuildCacheKinds()`, `ExtrasKinds()`, `ToolchainKinds()` and `DependencyKinds()` to `kindNamed` (`internal/langtable/langtable.go:492-538`). Traces to G1 by the entry's second suggested route, a production path that does run uses the lists. Also builds G2.
- C2: `kindNamed` now takes a kind list instead of a name list and matches on `String` (`internal/langtable/langtable.go:572-585`). Forced by C1, since the parser can only take the lists if `kindNamed` accepts them.
- C3: the doc comments of the six kind-list functions are rewritten (`internal/langtable/langtable.go:122-150`). Forced by C1: the old text said each list existed "so a registry can check that it covers each". Once the parser reads them, that purpose statement is incomplete and becomes stale.
- C4: five allowlist entries are removed (`cmd/lym/testonlycode_linux_test.go:67-71` at the base): `ScopeKinds`, `RedFirstKinds`, `ExtrasKinds`, `BuildCacheKinds` and `kindsOf`. Forced by C1: production now reaches these, and `scankit`'s `RequireNoStale` would fail on entries that match nothing (`internal/testkit/scankit/scankit.go:269-272`). This is the allowlist-only touch A1 allows, so it builds G2 within A1.

**Each decision, with the changes that build it**
- G1: C1, with C2 and C3 forced by it.
- G2: C1 and C4.
- A1: C4 is the only edit to the test file and touches only `testOnlyCodeAllowed`. The diff stat (2 files, both shown) confirms no new test file was added.

**Findings:** none. Every change traces to a decision or is forced by a traced change, and every decision is built by a change.

**Tool calls:** none. My context already held the diff pieces, the decision record, the commit log and the `scankit` stale check. I created no throwaway repositories.

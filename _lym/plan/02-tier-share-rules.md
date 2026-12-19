# Card 2 — tier-share-rules

**Create:**
- `plan:internal/gatecore#SharedTypeFacts` -> `type SharedTypeFacts struct`
- `plan:internal/gatecore#ProjectSpread` -> `type ProjectSpread int`
- `plan:internal/gatecore#SpreadOneProject` -> `const SpreadOneProject ProjectSpread = iota`
- `plan:internal/gatecore#SpreadSharedType` -> `const SpreadSharedType ProjectSpread = 1`
- `plan:internal/gatecore#DecideSharedType` -> `func DecideSharedType(f SharedTypeFacts) ProjectSpread`
- `plan:internal/gatecore#FilteredShareFacts` -> `type FilteredShareFacts struct`
- `plan:internal/gatecore#FilteredShare` -> `type FilteredShare int`
- `plan:internal/gatecore#FilteredShareKept` -> `const FilteredShareKept FilteredShare = iota`
- `plan:internal/gatecore#FilteredShareEmpty` -> `const FilteredShareEmpty FilteredShare = 1`
- `plan:internal/gatecore#FilteredShareNoTest` -> `const FilteredShareNoTest FilteredShare = 2`
- `plan:internal/gatecore#FilteredShareNoTestEmpty` -> `const FilteredShareNoTestEmpty FilteredShare = 3`
- `plan:internal/gatecore#DecideFilteredShare` -> `func DecideFilteredShare(f FilteredShareFacts) FilteredShare`
- `plan:internal/gatecore_test#TestDecideFilteredShare` -> `func TestDecideFilteredShare(t *testing.T)`

**Edit:**
- `internal/gatecli#narrowTiersByDir`
- `internal/gatecli#shareUnderTierFilter`

**Uses:**
- `internal/gatecore/doc.go`
- `internal/gatecli/doc.go`
- `internal/gatecli#sharedTypeShare`

**Intent:** Move the two by-directory share rules that only the dotnet `diff_only` step of `TestGateTest_ScopeFlows` proves out of `internal/gatecli` into pure functions of `internal/gatecore` (D2), with no change of behaviour.
They go in a new file `internal/gatecore/tiershare.go`, standard library only.

- **Shared-type change.** `narrowTiersByDir` makes a directory's derived share whole when its scope kind counts a change reaching several test projects as a shared-type change.
  `SharedTypeFacts` holds `WholeAcrossProjects bool` (the kind's `wholeAcrossProjects`) and `Projects int` (the derived share's module count).
  `DecideSharedType` returns `SpreadSharedType` when `WholeAcrossProjects` is set and `Projects` is above one, and `SpreadOneProject` otherwise.
  `narrowTiersByDir` calls it in place of its own condition and still calls `sharedTypeShare` for the whole share and its reason.
- **A tier's share under its filter.** `shareUnderTierFilter` keeps a dotnet share only when the tier's test filter may select one of its classes,
  and `narrowTiersByDir` then empties a share that selects no test for a tier without a shared build.
  `FilteredShareFacts` holds `Whole`, `NoTests bool`; `Modules int`; `FilterHeld bool` (the tier's command holds `{filter}`); `Filters int` (the filter expressions the call or the tier gives);
  `AnySelected bool` (a module has no class terms, or one of its classes the joined filter may select); and `SharedBuild bool`.
  `DecideFilteredShare` returns, in this order:
  `FilteredShareKept` for a whole share; for a share that already selects no test, `FilteredShareKept` with a shared build and `FilteredShareEmpty` without;
  `FilteredShareKept` when there is no module, the command holds no `{filter}`, there is no filter, or `AnySelected` is set;
  otherwise `FilteredShareNoTest` with a shared build and `FilteredShareNoTestEmpty` without.
  `shareUnderTierFilter` keeps its signature, reads the facts (the filter terms through `dotnetimpact` as today, only once a filter applies) and acts on the outcome:
  it keeps the share, returns the empty `tierScope{}`, or returns `tierScope{noTests: true}` and prints its "selects none of the test classes" line on both filtered outcomes.
  The empty-share rule leaves `narrowTiersByDir`, whose loop takes the share `shareUnderTierFilter` returns.
  The run-planning rule in `tiers.go` for a `noTests` share stays as it is:
  the diff path empties the share before planning, while the computed-scope path runs the tier whole.
  `doc.go` of either package names no rule this card moves, so both stay as they are.

The facts are plain values and the outcomes `gatecore`'s own types, so `internal/gatecore` stays as `PATTERN-leaf-packages` defines it, with no farm decision.
`scope.go` and `dotnetscope.go` end at or under their line counts before the card, since the moved conditions leave them.

Test, `tier0`, in `internal/gatecore/scope_test.go`, external package `gatecore_test`.
No test of this concern exists in `internal/gatecore`, so `TestDecideFilteredShare` is one new top-level table over both rules, a row naming the function it calls:
rows of `DecideSharedType` for a kind that counts shared types over one and two projects, and a kind that does not over two;
rows of `DecideFilteredShare`, one per outcome branch above, a whole share whose filter would select nothing kept included, and both filtered outcomes.
Before the gate, run `lym gate baseline raise internal/gatecore --reason "TestDecideFilteredShare holds the dotnet share rules moved from gatecli's scope flow"`;
the change description names the test.
The table has one loop, so `internal/gatecore`'s test count rises by two.
It adds under 0.1 s to one `tier0` run.

`TestGateTest_ScopeFlows` keeps its dotnet `diff_only` step whole.
Its segment where tier1's filter `TestCategory=Slow` selects no class asserts the line `shareUnderTierFilter` prints with the tier name Go fills, and that tier1 runs nothing;
those checks reach the `dotnetimpact` read of the filter terms and the printed line, which `TestDecideFilteredShare`'s rows do not.

**ImpactSummary:** Two gatecli helpers delegate one decision each to gatecore; no caller outside these two functions changes.

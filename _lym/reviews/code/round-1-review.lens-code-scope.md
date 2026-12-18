```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points (record alone; no `Added after Discussion` entries).

**Per change → decision**

1. `internal/hubforge/template.go`: the `OneRepository` field, `oneRepositoryMark` in `Shape.name`, the one-origin branch of `buildTemplateIn`, the upstream-aware `requireBoardAtUpstreamTip`, the `boardPushRefspec` field and the `commitRelocatedBinding` refspec. Traces to D2, from Delivers "D2 whole".
2. `internal/hubforge/template_test.go`: the two-row table, `pushBoard`, `boardUpstreamRef`, `assertOneOriginUnderTheCopy`. Traces to D2's new tier1 row. The `pushBoard` rewrite of the two-origin row and the `findRootReference` check on both rows are forced by turning the test into a table.
3. `internal/hubforge/doc.go` and `pattern/PATTERN-test-isolation.md` Hub fixtures: trace to D9.
4. `docs/research/test-git-call-sources.md` preamble and the `docs/research/README.md` index entry: trace to D9 as the entry's Takes states. They keep `status: open` and the `git-lookups-in-process` item, name this slug for the three packages, and name `batten-fabric-test-restructure`.
5. `internal/fabricengine/broadrig_test.go`:
   - The registrations `syncPairHub`, `takeoverRunHub`, `prefixedPairHub` and `oneRepositoryHub`, and `newBroadPairHub`: trace to D1, D4 and D5, with D2 for `oneRepositoryHub`.
   - `copyBroadShape`, `copyBroadRegistered` and the widening of `addBroadPairWith`, `addBroadPair`, `commitFile` and `headBranch` to `testing.TB`: trace to D8. The widened `commitFile` and `headBranch` are forced by the build functions.
   - `pairLocation`, `pairLocationAndBranch` and the header comment: forced by the move to copied pairs.
6. The rewrites in `internal/fabricengine`'s `broadflows`, `broadguards`, `broadhostgit_linux`, `broadhostgitrequest_linux`, `broadlocks`, `broadmerge`, `broadrecords`, `broadrescue`, `broadsync` and `broadreconcile` tests: trace to D4 (slug renames, two-copy floor) and D5 (own copy per writing test).
7. `internal/fabricengine/broadsync_test.go`: in `TestPushPairAnchored_…` the copies now come before `RegisterBoltReplayer`. Forced by change 6 and by PATTERN-test-isolation's rule that copies come before a process-global seam.
8. `internal/fabricengine/builderbudget_test.go`: cap lowered from 66 to 65. Traces to D8.
9. `internal/pairteardown`: `plainPairShape`; the split of `wireHandOverFixture` and `startLivePair` out of their add helpers; the `pairWithLocalWork` registration and `addLocalWork`; the parallel orphan steps on their own copies; `boardkit.InstallReplay` moved after the copy; slug renames. These trace to D1, D4 and D5. The replay reorder is forced by the same PATTERN rule as change 7. `TestReadRunPulled` keeping `CloneSecond` traces to D3.
10. `internal/landingshed/finalize_integration_test.go`: `plainTrackedHub`, `commitTrackedFilesAndAddPairs`, `writeWithParents`, `trackedFile`, and the nil-`tracked` path in `setup`. These trace to D4, which allows a registration here but doesn't require one. Hoisting the closure into helpers is forced because the build needs `testing.TB`.

**Per decision → changes**

- D1: changes 5, 6, 9 and 10.
- D2: changes 1 and 2, plus `oneRepositoryHub` in change 5.
- D3: change 9 (`runread`) and `broadsquash_test.go:59`, which is left as it was.
- D4: changes 5, 6, 9 and 10.
- D5: changes 6 and 9.
- D7: the change description's measurement tables. There are no diff hunks.
- D8: changes 5 and 8. Partial: see the finding below.
- D9: changes 3 and 4.
- Exports: change 1 adds no production symbol outside `internal/hubforge`.

**Findings**

1. LOW · scope · `internal/fabricengine/broadrig_test.go:103-113`
   D8 asks for copies routed through one package helper; the diff adds two.
   - The board entry's Delivers reads "copies routed through one package helper", and D8 reads "the part routes every copy through one package helper".
   - The diff routes shape copies through `copyBroadShape` (broadrig_test.go:104) and registration copies through `copyBroadRegistered` (broadrig_test.go:110). That is two builder call sites where D8 asks for one.
   - The commit message (460e497ac) says "one package helper per copy kind".
   - The cap still falls to 65, so D8's bound holds; only the shape it names differs.
   - Fix: fold both into one helper, or have the parent accept two.

No change traces to no decision, and no goal point is left unbuilt apart from finding 1.

Tool calls: none. No throwaway repository was created.

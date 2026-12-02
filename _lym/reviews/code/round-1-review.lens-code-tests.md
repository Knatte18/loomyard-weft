```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, I looked for the test row that would fail if it broke.

**Per behaviour: the test that pins it**

1. `AheadCreates` fills `Declarations` from a Create declaration's handle body.
   - Pinned by `TestAheadCreates`, row `{scope, "internal/dep#Widget", "type Widget struct{}", true}` (`internal/planparser/ahead_test.go`, added table).
2. `AheadCreates` keeps no declaration for a glyph Create target with no head, or for a Rename New side.
   - Glyph Create target: pinned by the `internal/dep#Helper` → `"", false` row in `TestAheadCreates`.
   - Rename New side: no row. Nothing checks `Declaration("internal/dep#Renamed")`. This is a single case and no critical guard, so it is no finding by itself; it bears on finding 1.
3. `AheadCreates` skips a declaration whose handle body does not parse: no row. This is a single branch, so no finding.
4. When two dependencies give the same member, the later plan's head wins: no row. This is a single case, so no finding.
5. `AheadScope.Declaration` is safe on a nil scope.
   - Pinned by the `{none, "internal/dep#Widget", "", false}` row in `TestAheadCreates`.
6. `renameOldSymbol`'s ahead branch builds a Go type's and a Go method's new declaration from the snapshot head, under the Old side's unit.
   - Pinned by `TestCanonicalizeHandles_RenameOldAheadCreated` (`internal/planglyph/handle_test.go`, added test).
   - It asserts no findings, `rewrote` true, and the `plan:sub#Gadget` and `plan:sub#Counter.Tally` rewrites from draft unit `other`.
   - On the merge base it fails with two `rename-old-unresolved` findings.
7. The ahead branch derives a C# member, and a Go var or const, with `Kind` unset: no row.
   - These are per-language and per-kind branches of item 6, so no finding under the rubric's single-branch rule. Whether they derive correctly belongs to code-correctness.
8. A ref the scope creates with no declaration head gets the new detail, "rename it once that dependency merges".
   - Pinned by subtest `created with no declaration head`, through a hand-built `AheadScope{Refs: ...}`.
9. The quarry path is unchanged when no ahead declaration holds: not-found, ambiguous with partition, self glyph with no symbols, and found.
   - Pinned by the existing tests that call `CanonicalizeHandles` with quarry results: `TestCanonicalizeHandles_RenameOldSelfGlyphNamesTheShapeMistake`, the `old side partitioned by build constraints` subtest at `handle_test.go:368`, and the found-path rename tests.
   - The diff moves this code without changing it.
10. The status-read allowlist moves from `renameDeclSource` to `renameOldSymbol` as the fail-closed reader, and adds `renameDeclSource` as a `Unit` name-shape read.
    - Pinned by the enforcement test in `internal/planglyph/status_enforcement_test.go`, which these entries feed. Commits 5ed35b7a8 and 8eca892be were that test's fixes.

**Findings**

1. LOW, class `consistency`, `internal/planglyph/handle_test.go`, subtest `created with no declaration head` of `TestCanonicalizeHandles_RenameOldAheadCreated` (diff lines 476–493).
   - Summary: the subtest builds its ahead scope by hand (`&planparser.AheadScope{Refs: []string{"sub#Helper"}}`) instead of through `AheadCreates`. Its only new assertion is a substring of the finding's detail text; the single `rename-old-unresolved` finding was raised on the base too.
   - Effect: it does not check the claim the spec and stencil make, that a member a dependency creates as a glyph Create target or a Rename New side stays unresolved. Nothing drives that path end to end, and the Rename-New-side case is not covered at all (item 2).
   - Fix: fold the case into the parent test's one broad run instead of a narrow subtest.
     - Give the dependency fixture a plain Create target (`sub#Helper`) and a Rename pair with a handle New side.
     - Rename both in the depending plan.
     - Build the scope with `AheadCreates`.
     - Assert exactly those two `rename-old-unresolved` findings, with the type and method rewrites still made.
   - Evidence: `internal/planglyph/handle_test.go` diff lines 476–493; `internal/planparser/ahead_test.go` added table, which has no Rename-New-side row.

Tool calls: none. Throwaway repositories created: none.

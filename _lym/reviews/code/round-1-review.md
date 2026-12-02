---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/planglyph/handle_test.go#TestCanonicalizeHandles_RenameOldAheadCreated
    summary: The subtest for an Old side created with no declaration head hand-writes a planparser.AheadScope, a stand-in for planparser.AheadCreates' output that PATTERN-test-stand-ins forbids, and so never shows that a glyph Create target or a Rename New side in a real dependency plan yields no declaration head.
    fix: "In the subtest `created with no declaration head` of TestCanonicalizeHandles_RenameOldAheadCreated (internal/planglyph/handle_test.go), drop the literal `&planparser.AheadScope{Refs: []string{\"sub#Helper\"}}`. Instead build a dependency fixture with writePlanFixture whose card 1 holds a plain glyph Create target and a Rename pair with a handle New side, for example `**Create:**\\n- `sub#Helper`\\n\\n**Rename:**\\n- `sub#Old` -> `plan:sub#Fresh`\\n\\n**Intent:** create\\n\\n## Rename mechanic\\n`, and set `plan.Ahead = planparser.AheadCreates([]*planparser.Plan{dependency})`. In the depending plan, rename both, `sub#Helper` -> `plan:sub#Aid` and `sub#Fresh` -> `plan:sub#Newer`. Assert exactly two rename-old-unresolved findings, each whose Detail contains \"rename it once that dependency merges\". Either keep it as the subtest or fold it into the parent run beside the Widget and Counter.Count rows; the parent run then expects those two findings instead of none and still asserts both rewrites. Unverified: that the subtest still fails once the snapshot-head branch of renameOldSymbol or the Creates-detail branch is broken, and that writePlanFixture parses a card carrying both a Create and a Rename label without error."
  - id: F2
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/planparser/handle.go#fileUnitRuleApplies
    summary: The doc comment says renameDeclSource takes the derived declaration's Unit from the RESOLVED old side, but on the new ahead path the Unit comes from the Old glyph as written, parsed against the plan, with no resolved answer.
    fix: "In the doc comment of fileUnitRuleApplies (internal/planparser/handle.go), replace \"takes the derived declaration's Unit from the RESOLVED old side\" with \"takes the derived declaration's Unit from the old side, as resolved in the tree or as a dependency's snapshot plan declares it\". Leave the rest of the comment unchanged; its conclusion, that the handle's unit half is never read, still holds."
---

### [BLOCKING] Hand-written ahead scope stands in for planparser's output

**Location:** `internal/planglyph/handle_test.go#TestCanonicalizeHandles_RenameOldAheadCreated`, subtest `created with no declaration head` (line 481).

**Issue:** The subtest sets `plan.Ahead = &planparser.AheadScope{Refs: []string{"sub#Helper"}}`.
`AheadScope` is the `planparser` module's output, produced in production by `planparser.AheadCreates` from the snapshot plans.
`pattern/PATTERN-test-stand-ins.md` says a test never hand-writes another module's state or output, drives the real module, and that no change adds a stand-in this rule forbids.
The parent test in the same function already drives `AheadCreates` on a parsed dependency plan, so the real module is in reach.
The stand-in also hides the claim the spec and stencil now make: a member a dependency creates as a glyph `Create` target or a `Rename` `New` side gets no declaration head and stays unresolved.
No test drives that from a parsed dependency plan, and the `Rename` `New` side case is covered nowhere.
The constraint violation makes this BLOCKING; the test-economy lens raised the same site at LOW, merged here.

### [NIT] fileUnitRuleApplies doc says the Unit always comes from the resolved Old side

**Location:** `internal/planparser/handle.go#fileUnitRuleApplies` (line 179).

**Issue:** The comment says `renameDeclSource` takes the derived Unit "from the RESOLVED old side".
`renameOldSymbol` (`internal/planglyph/handle.go:151-153`) now builds the symbol from `planparser.ParseRef(plan, oldRef)` when the ahead scope holds a declaration, with no resolve answer.
The comment's conclusion still holds; only the "RESOLVED" wording is now partly untrue.

## Focus answers

- `renameDeclSource` and `renameOldSymbol`: when the ahead scope holds a `Create` declaration for the Old ref, the symbol is built from that head under the Old glyph's unit and owner, and every downstream path runs unchanged. Without one, the quarry path is byte-for-byte the old code. Not a defect. The code keys on `Ahead.Declaration` rather than the goal's `Ahead.Creates`. Each declaration handle is also a Create group ref (`parseCreateField`), so the two agree wherever a head exists.
- `AheadScope`: a nil scope, a nil `Declarations` map and a missing key all return `"", false`. A member two dependencies create takes the later plan's head, in the sorted snapshot order. Not a defect.
- `rename-old-unresolved`: an ahead-created Old side with a head no longer raises it, as `TestCanonicalizeHandles_RenameOldAheadCreated` shows with nil results. One with no head still raises it, with the new detail. One that resolves nowhere and is not ahead-created keeps the old detail.
- Spec and stencil: both state what the code now does. Neither claims that a rename of a member created through a `Create` declaration must wait for the merge.
- Tests: the main case catches a break of the derivation. The no-head subtest breaks the stand-in rule (F1).
- Allowlist: it re-keys the fail-closed reader to `renameOldSymbol` and lists `renameDeclSource` for its `Glyph.Unit` read only, the same reason the `donecheck.go` entries carry. It widens nothing.

## Rejected

- The code-correctness lens's aside that a bound dependency handle loses its `plan:` prefix and drops out of the scope: it predates this diff, applies equally to the existing `Refs`, and the lens itself raised no finding.

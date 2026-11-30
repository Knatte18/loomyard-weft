---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: design
    location: internal/planglyph/handle.go#renameDeclSource
    summary: "A symbol Rename whose Old side names a member a snapshot plan creates still fails the glyph resolve pass with blocking rename-old-unresolved. resolvePass runs CanonicalizeHandles, whose renameDeclSource needs a found quarry answer for the Old side, before the ahead exclusion, so D4's 'such a ref passes the glyph resolve pass' does not hold for it. contracts/specs/loom-plan-checks-spec.md says a glyph a snapshot plan creates is not resolved, and contracts/stencils/loom/loom-fragment-plan-ahead.md says the gate reads each such symbol as present, so both disagree with the code."
    fix: "Build the exemption, since the parent ruled it in scope. (1) internal/planparser/ahead.go: give AheadScope a field `Declarations map[string]string`, keyed by the glyph a snapshot Create handle names (planparser.HandleBody of CardDeclaration.Handle) and holding that CardDeclaration's Decl head; fill it in AheadCreates from each snapshot card's c.Declarations, and add a method `DeclarationOf(ref string) (string, bool)` that is nil-safe like Creates. (2) internal/planglyph/handle.go, renameDeclSource: when the Old side did not resolve found (the first branch) and plan.Ahead.DeclarationOf(oldRef) holds a head, parse oldRef with planparser.ParseRef(plan, oldRef); for a Go glyph take the identifier from planparser.HandleIdentifier(newHandle), derive the declaration with renameSignature(head, g.Name, identifier), and return declSource{handle: newHandle, decl: quarry.Declaration{Lang: g.Lang, Unit: g.Unit, Decl: decl}}. For a C# glyph keep the rename-old-unresolved finding but give it a detail saying a C# member a dependency's snapshot plan creates is renamed only after the dependency merges; renameCSharpDecl takes a quarry.Symbol, and whether a head alone can feed it is unverified. A Rename New side the snapshot plan creates carries no declaration head in that plan, so it keeps the finding too. (3) internal/loomshed/aheadscope_test.go, TestValidatePlan_AheadMemberGlyph: add rows whose current plan holds a Rename group pairing `sub#Gadget` with `plan:sub#Gizmo`, over the same snapshot plan; assert no rename-old-unresolved while the record is unmerged, and rename-old-unresolved once it is marked merged and the tree lacks Gadget. (4) contracts/specs/loom-plan-checks-spec.md under the glyph-not-found entry, and contracts/stencils/loom/loom-fragment-plan-ahead.md: state that a Go symbol Rename whose Old side a snapshot plan creates derives its new declaration from that plan's declaration head, and that a C# one, or one whose Old side is a snapshot Rename's New side, is renamed only after the merge. Unverified: that quarry.Name accepts a declaration whose Unit the tree does not hold yet, which a Rename of a member in a unit the dependency creates needs."
prior:
  - id: F1
    status: resolved
    answer: "Each of the three errors in internal/loomshed/aheadscope.go now ends in a way-forward clause, and TestValidatePlan_AheadSnapshotRead reaches each one and asserts its text: an undecodable record, a file in place of the snapshots directory, and a file in place of a snapshot plan directory. The record's way forward uses git checkout of a path, which PATTERN-refusal-way-forward lists as a valid step."
  - id: F2
    status: resolved
    answer: "checkPartPlan takes anchorPath and calls setAheadScope before ValidateFormat, so ValidatePart and NewPartPlanGate share the exemption; TestValidatePart_AheadSnapshots covers the unmerged, merged and skip cases, and the change description no longer claims the part gate is exempt from it."
  - id: F3
    status: resolved
    answer: "TestValidatePlan_AheadMemberGlyph drives ValidatePlan over a Go plan editing sub#Gadget against a Go snapshot plan creating plan:sub#Gadget, through the real slotted index, before and after the merged mark. It runs in tier0, not the Tier1 the criterion names: it spawns nothing, and PATTERN-test-speed requires the lowest tier that fits, so the constraint wins."
  - id: F4
    status: open
    answer: The code, spec and stencil are unchanged since round 1; carried as F1 with class design, since the parent ruled it in scope.
  - id: F5
    status: resolved
    answer: setAheadScope sets plan.Ahead to nil before honouring the skip, and TestValidatePlan_AheadSkipDropsScope validates one plan without and then with the skip.
  - id: F6
    status: resolved
    answer: TestValidatePlan_AheadSnapshotRead has the row "a snapshot with no plan directory admits nothing".
  - id: F7
    status: resolved
    answer: TestWire_PlanTableNamesTheAheadSnapshots wires the CLI, writes an unmerged record and a snapshot directory, builds the Plan-Write table and asserts the lead prompt holds the directory's bullet.
  - id: F8
    status: resolved
    answer: The two prose phrases are gone from the TestPlanTable subtest, and commit 9a3bbaf3a carries a Loosened-Check trailer naming the removal.
---

### [MEDIUM] A Rename of a member a snapshot plan creates still fails the resolve pass

**Location:** `internal/planglyph/handle.go#renameDeclSource`

**Issue:** Carried from round 1's F4, which the parent ruled in scope.
`resolvePass` in `internal/planglyph/planglyph.go` calls `CanonicalizeHandles` before it filters results through `plan.Ahead.Creates`.
For each Rename pair whose New side is a `plan:` handle, `CanonicalizeHandles` calls `renameDeclSource`, which returns blocking `rename-old-unresolved` whenever the Old side's quarry answer is not `found`.
A member that only a dependency's snapshot plan creates resolves `not_found` against the tree, so a card renaming it fails the gate, though D4 says a ref a snapshot plan creates passes the glyph resolve pass.
The ahead exclusion later in `resolvePass` only suppresses that ref's `glyph-not-found`.
`contracts/specs/loom-plan-checks-spec.md` says a glyph a snapshot plan creates is not resolved, and `contracts/stencils/loom/loom-fragment-plan-ahead.md` tells the writer the gate reads each such symbol as present.
Neither mentions the Rename exception, so a writer following the stencil writes a plan the gate refuses.

## Focus answers

- Unreadable-snapshot stops: `AheadSnapshotDirs` and `aheadScope` end each error with a way forward, and `TestValidatePlan_AheadSnapshotRead` reaches all four, asserting the way-forward text.
  The record error's steps work from a plan row: the restore makes the record parse, and `aheadCheck.startOver` clears a verdict record and `RemoveAll`s the snapshots directory, so a file left where a directory belongs is cleared too.
  Plan gates run only on the plan rows (Parts-Plan-Write, Plan-Write, Plan-Burler-Fix and the lens-review form), where the code branch holds no commit of its own, so `aheadCheckGotoGuard` admits the goto.
- Gates that validate a plan: `ValidatePlan` (plan gate, lens-review gate, `lym loom validate-plan`) and `checkPartPlan` (through `ValidatePart` and `NewPartPlanGate`) both call `setAheadScope`.
  The scope is set while the record is unmerged and dropped once it is marked merged; `TestValidatePlan_AheadSnapshots` and `TestValidatePart_AheadSnapshots` pin both states.
  A wait verdict's record is marked merged by Ahead-Await before Plan-Write runs, so stale snapshots never license refs after a wait.
- Rename pairs: see the finding above.
- Member glyphs end to end: driven by `TestValidatePlan_AheadMemberGlyph` in tier0; see the prior F3 answer on the tier.
- Mixed alphabets: reasoned from the code, not driven, since this role writes no test.
  Paths agree in both directions: `diskPathForRef` reads a C# self glyph through `ParseRef`'s Go fallback, and `Creates` reads every self glyph through `PathEntryPath` in the Go alphabet.
  A C# member adds no unit path, since quarry's `UnitPath` returns false for C#.
  Member refs are kept in their own plan's spelling and compared verbatim, so a Go plan never matches a C# member and the reverse.
  That is no defect, because one plan cannot name a symbol of the other language.

## Rejected

- The unreadable-record way forward always ends with `lym loom goto --to Ahead-Check`, even when the restored record is marked merged and a bare `lym loom resume` would do.
  Not raised: the steps still reach a working state from every row that runs a plan gate, and this incremental round raises only BLOCKING findings.
- The D4 acceptance criterion names Tier1 for the gate test, and the test runs in tier0.
  Not raised: PATTERN-test-speed requires the lowest tier that fits, and the test spawns nothing; the constraint wins over the criterion.
- The change description's `two-way` door: the diff changes no record format, config meaning or outward push.
  It only reads the plan-ahead record and snapshots that the earlier part wrote, so the call holds.

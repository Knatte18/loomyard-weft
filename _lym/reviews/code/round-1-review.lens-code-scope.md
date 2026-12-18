```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the decision record.

**Decisions.** The record is a decision record alone, with no `Added after Discussion` entries and no `## Rulings`.
- **G1:** let a proposal's `depends_on` take `<hub shortname>:<slug>` for an entry of a hub `lym creel hubs` lists.
- **G2:** check that value against that hub's board.
- **G3:** have Raddle-File write it through unchanged.

**Changes, and the decision each traces to:**
- **C1** traces to G1 and G2. `raddleparser/check.go` adds the `BoardContext.ForeignDependency` field, the `foreignDependency` helper and the foreign branch in `dependencies()`.
  - The `isPart` switch case moves to an early `continue`, a restructure the new branch forces.
  - `doc.go`, `check_test.go` (two rows) and `fixture_test.go` (stub, `foreignEntry`) are forced by C1.
- **C2** traces to G2. `hubboard/foreignhub.go` adds `CheckForeignDependency`, which checks the form, the hub listing, the board read and the slug's presence.
- **C3** traces to G2. `loomcli/raddlecontext.go` wires `hubboard.CheckForeignDependency` into the raddle board context, plus its doc line.
- **C4** traces to G3. `boardengine/raddlefile.go` `fileRaddleEntry` keeps a foreign dependency instead of dropping it, with its doc and field comments.
  - The `raddlefile_test.go` row change and the `ForeignHub` seam in `newRaddleTestBoard` are forced by C4.
- **C5** is forced by C4. Without the seams, the filing write would refuse the new wait (`boardengine/foreign.go` `checkForeignWaits`: nil `listed` refuses every new foreign dependency).
  - `loomcli/raddlewiring.go` `openHubBoard` now calls `hubboard.SetForeignHubSeams`.
  - The function is exported as `SetForeignHubSeams` and renamed at its call site in `hubboard/layoutseams.go`.
- **C6** is forced by C1 and C4, as the rule document they make stale. `contracts/specs/raddle-proposal-spec.md` gains the new `depends_on` form and its `depends-unknown` refusal text.

**Decisions, and the changes that build each:**
- **G1:** C1 and C6.
- **G2:** C1, C2 and C3.
- **G3:** C4 and C5.

**Findings:** none. Every change traces to a Goal point or is forced by one that does, and every Goal point is built. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none. Everything I needed was already in the inherited context. I created no throwaway repositories.

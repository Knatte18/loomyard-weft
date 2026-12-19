```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that the F13 edit to card 15 covers every assertion its deleted tests hold beyond a check's finding count.

**Findings left unchecked:** none. F13 is the only finding.

**LOW.** Changed text: card 15, the block added after "Row values come from literals" (the `Ref`, `Detail`, reparse and `ValidateFormat` assertions).

- **Summary:** one non-count assertion of a deleted test still has no destination: the parsed targets `LICENSE#` and `Makefile#` in `TestValidate_RootFilenameCanonicalizesEndToEnd`, which card 15 deletes.
- **Evidence:** `validate_test.go:2538-2543` asserts `plan.Cards[0].Targets[0]` and `plan.Cards[1].Targets[0]` after `ParsePlan`, and `:2554` asserts the whole run returns no findings.
- **Why it matters:** its keep marker (`:2505`) says it "pins the end-to-end canonicalization of repository-root filenames (R9-1), which its covering tests do not assert". That is a case that broke before.
- **What the card keeps:** a zero `prosa-symbol-target` row parsed from disk would catch the `LICENSE` half, if the implementer writes it. Nothing on that route asserts the Create-side `Makefile#`. `normalize_test.go:242-243` asserts canonicalization of one card, not through `ParsePlan`.

Every other non-count assertion I found in the deleted tests is covered by the changed text: `Ref`, `Detail`, card attribution, finding order, `ValidateFormat` not reporting approval, and the reparsed scope.

Outside this lens, since these are counts that F13 did not raise: the zero counts of other checks on the doubled-hash glyph (`validate_test.go:2427-2432`) and the four checks firing on a Custom card (`:2228-2242`) have no row the card's rule requires.

**Tool calls:**
- Read `14-planparser-rig.md`: my context lacked whether `goodPlanVariant` rows go through `ParsePlan`.
- Grep of `normalize_test.go`: my context held only the matching lines for the filenames, not which tests they belong to or whether they parse a plan.

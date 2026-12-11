```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a Goal point of the decision record.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds three points, and the record has no `Added after Discussion` entries.
- **G1.** A declared-dependency field in the plan format.
- **G2.** A plan check that rejects a card whose undeclared dependency it can detect.
- **G3.** The dag batcher honours declared edges.

**Per change:**
1. **G1.** The `**After:**` label is parsed into `Card.After` and `Card.HasAfter` (`internal/planparser/parse.go`, `plan.go`, `doc.go`). `DeclaresDependency` is added in `cardorder.go`.
2. **G1, the field's own validation.** `checkAfterEntries` adds `after-card-unknown` and `after-card-not-earlier` (`cardorder.go`), and `card-field-empty` now covers an empty `After:` (`validate.go`). Tests: `TestValidate_AfterEntries`, the CardFieldEmpty subtest, and the `TestParsePlan_CardFields` row.
3. **G2.** `planparser.UndeclaredDependencies` and `mentionedCardSpans` (`cardorder.go`), plus `undeclaredDependencyFindings` and `dependencyUndeclaredCheck` wired into `planContextFindings` (`internal/loomshed/plancontext.go:270`). Tests: `TestUndeclaredDependencies` and the `TestValidatePlan_CardChecks` rows.
4. **G3.** `buildCardGraph` adds the `DeclaresDependency` edge (`internal/batcher/dag.go:218`), which `UnmetDependency` inherits. The doc lines in `dag.go` and `doc.go` and the `dag_test.go` row go with it.
5. **Forced by G3.** `websterengine.deriveEdges` and `backwardEdgeFinding` derive the After edge (`sequence.go`), with a new `sequence_test.go` row. `CheckBatchOrder` asserts the batcher's order over the same edges, so leaving After out would make that assertion miss a dependency the batcher keeps.
6. **Forced by G1 and G2, through `PATTERN-file-length`.** `checkUsesLaterTarget` moves from `validate.go` to `cardorder.go`, and the ratchet entry drops 1457 → 1425 (`cmd/lym/filelength_test.go`). At the base, `validate.go` held exactly 1457 lines, its ratchet value, so the new checks could not land in it unless something moved out.
7. **Forced by G1.** The retired `**Depends-on:**` message now points at `**After:**` (`validate.go:374`). The old text said dependency edges were derived, not authored, which the change made false.
8. **Forced by G1–G3, the docs.** The `**After:**` section and card-field order in `contracts/specs/loom-plan-spec.md`; the check entries in `loom-plan-checks-spec.md`; the `After:` paragraph in `loom-block-plan-cards.md`; the "missing Produces" bullet and the Card-order sentence in `loom-rubric-plan-review.md`.
9. **Forced by G1.** In `loom-rubric-code-review.md` and `loom-rubric-code-review-brief.md`, "incomplete `DependsOn`/`Produces` list" becomes "incomplete `After` list". The bullet is about the plan's dependency list, and that list now has a real field. Dropping the `Produces` mention in the same line is an incidental trim of a field the format never had; it changes no rule.
10. **Forced by tests.** `plankit.Card.After` and its rendering (`internal/testkit/plankit/plankit.go`).
11. **Forced, wording only.** Commit 70ce55b rewrites the doc comments of `undeclaredDependencyFindings` and `UndeclaredDependencies`, both introduced in this range. The parse.go comment edits (label count, `cardLabels`) follow from adding the label.

**Per decision:**
- G1: changes 1, 2, 7, 8, 9, 10.
- G2: change 3, with 8.
- G3: change 4, with 5 and 8.

No decision lacks a change.

**Findings:** none. Every change traces to a Goal point or is an edit a traced change forces. No commit in the range carries a `Pattern-Departure:` trailer, and none needs one.

Tool calls:
1. `git show` of commit 70ce55b, and `validate.go`'s line count at the merge base. My context lacked that commit's contents (needed to classify it) and the base length (needed to judge whether the `checkUsesLaterTarget` move was forced by the file-length ratchet).

I created no throwaway repositories.

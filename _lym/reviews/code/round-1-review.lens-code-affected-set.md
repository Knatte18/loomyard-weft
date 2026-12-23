```yaml
lens: code-affected-set
outcome: reported
```

Task: review what the diff forces outside the lines it touches (lens `code-affected-set`).

**Affected set, per change**

1. **Wider reference pattern (`numberListPattern`, `cardMentionRe`, `mentionNumberRe`)**
   - `rewriteCardMentions`, `mapsFaithfully`: covered. Both treat any non-number token as a range mark.
   - `mentionedCardSpans` → `UndeclaredDependencies` → `loomshed` `undeclaredDependencyFindings`: covered. The new behaviour is stated in the change description and in `loom-plan-checks-spec.md:74`, and has a test row.
   - `loomshed/gates_test.go:1054-1059`: these use only `card 1`, so they are unaffected.
   - `loom-block-plan-cards.md:66`, `loom-plan-spec.md:141` and `planparser/doc.go:49` say "by its id or as `card N`". This is the generic form and still true.
2. **`renumberReferences`: wrapped references, table cells, new local flow**
   - Its three callers in `applyRenumber`: covered. The signature is unchanged and line counts are kept.
   - `keepFrozenLines`: covered. It reads line numbers only, and a mention on a frozen line moves to `frozen_mentions`.
   - `JoinParts` (`join.go:90`): unaffected. It calls `rewriteCardIDs` only.
3. **Meaning of `ProseMentions`, `RewrittenRefs` and the envelope keys**
   - `RewrittenRef`, `RenumberResult`, `renumberEnvelope`, both help texts, `loomcli/doc.go` and `loom-plan-spec.md`: covered.
   - `ProseMention`'s own doc comment: not covered (finding 1).
   - `loomcli/renumber_test.go`: covered. The envelope shape is unchanged, and its fixtures hold no table or word range.
4. **Stencils and rubrics that name the verbs** (`loom-template-plan.md:85`, `loom-template-parts-chair.md:58-63`, `loom-rubric-plan-review.md:34,173`, `loom-template-part-writer.md:54`) and `arras-recipe.yaml:278-282`: covered. The lines I saw point at `--help` or name the verbs, and none restates the rewrite rules.
5. **PATTERN entries**
   - `PATTERN-sole-parsers`: kept, since the table reading sits in `planparser`.
   - `PATTERN-file-length`: kept. `renumber.go` stays under 1000 lines.
   - No PATTERN change is declared, and none is needed.
6. **Commit message**: the `Root-Cause:` trailer is present and names the defect the diff removes. There is no `Pattern-Departure:` trailer, and I found none missing.

**Findings**

1. **NIT, `consistency`**, `internal/planparser/renumber.go:68`
   - **Summary:** the `ProseMention` doc comment is stale. It still says the line holds "a card reference it did not rewrite", but the type now also carries table rows whose number may not name a card.
   - **Evidence:** `renumber.go:68` against `renumber.go:89-90`, and `tablecells.go:86-88`, where `unclear` marks such a row.
   - **Fix:** word it as "holding a reference, or a possible one, that it did not rewrite", as `renumberEnvelope`'s comment already does.

**Tool calls (4)**

1. Searched the repository for `remove-card`, `insert-card` and `renumber`. My context lacked the stencils, recipes and other packages that name the verbs.
2. Read the `After:` passages of the plan stencil and plan spec, and searched the tests for `dependency-undeclared`. My context had only single matching lines.
3. Filtered the saved output of call 1, which had been cut off.
4. Searched for callers of the changed helpers and for `card N` wording. My context lacked `JoinParts`' use of them.

I created no throwaway repository.

```yaml
lens: code-affected-set
outcome: reported
```

Task: trace everything the diff's changes affect outside the edited lines.

**Affected set, per change**

1. **`planparser.InsertCard`/`RemoveCard` gain a `frozen` parameter.**
   - Callers are `internal/loomcli/renumber.go:115,123` and the calls in `internal/planparser/renumber_test.go`. All are updated, and no other callers exist.
   - `pattern/PATTERN-sole-parsers.md:54` still describes the verbs correctly.
   - Covered.
2. **`RenumberResult.FrozenMentions` and the `frozen_mentions` envelope key.**
   - Writers and documents: `renumberEnvelope`, both help texts, `internal/loomcli/doc.go`, `loom-plan-spec.md`.
   - No Go code outside the tests reads the envelope.
   - Covered for the first call. The wording is false for a later call (finding 1).
3. **`rewritten_refs` and `prose_mentions` no longer hold frozen lines.**
   - The tests, doc comments, help texts and spec agree.
   - Covered.
4. **References in done cards stay unrewritten.**
   - `After:` ids (`loom-plan-spec.md:147`, `checkAfterEntries`): a valid entry in a done card names an earlier card, which the begun bound keeps from moving. The sentence and the check still hold.
   - `dependency-undeclared` covers pending cards only.
   - Covered.
5. **The overview outside its Card Index stays unrewritten.**
   - Validator, rebaseline and the `## PATTERN changes` comparison: covered.
   - `loom-rubric-plan-review.md:31`: agrees with the new behaviour.
   - `loom-template-parts-chair.md:63`: covers writing the overview before implementation, so it is unaffected.
   - `arras-recipe.yaml` already says to match cards by slug.
   - Implementer-side readers of `## Shared Decisions`: not covered (finding 2).
6. **`runplan.FrozenPlanFiles` and the extracted `doneCardIDs`.**
   - The `DoneCards` callers in `gates.go` see the same behaviour. `runplan/doc.go` needs no change.
   - The word "frozen" now has two meanings in the verb (finding 3).
7. **Rule documents and commit message.**
   - No PATTERN changes are declared, and none are needed.
   - The `Root-Cause:` trailer names the defect the diff removes. There is no `Pattern-Departure:` trailer, and none is needed.
   - Covered.

**Findings**

1. **MEDIUM, design: `contracts/specs/loom-plan-spec.md:321`.** The contract for frozen references is false from the second renumber on.
   - **What the docs say:** a frozen reference "reads by the numbering before the call", and the verbs list "each line holding such a reference". `loomcli/doc.go`, both help texts and the `FrozenMentions` doc comment say the same.
   - **What happens:** the first mid-plan insert leaves a frozen `4-delta` while delta becomes card 5. On a second insert, `cardIDTokens` looks up 4 in the current numbering, finds gamma and skips the token. The line is then missing from `frozen_mentions`, though its reference is stale.
   - **Bare references:** a frozen `card 4` is judged against the second call's numbering, but it was written against the original one.
   - **Evidence:** `internal/planparser/renumber.go:282-284` (slugs from the current plan) and `:499-502` (token skipped on a slug mismatch). I read this from the code and did not run it.
   - **Fix direction:** say that frozen text keeps the numbering it was written with, and that a call lists only the lines whose references that call would have changed or reported.

2. **LOW, scope: `contracts/stencils/webster/webster-template-master.md:41`.** Implementer prompts read the frozen sections with no note that their card numbers may be stale.
   - **Who reads them:** the master stencil and `webster-prefix-recovery.md:27` read the Card Index and `## Shared Decisions` together. `internal/weaverengine/render.go:150` puts Shared Decisions in Weaver's prompt.
   - **Effect:** after a mid-plan insert, `**Applies to:** cards 3, 4` points at the wrong cards in the new Card Index. Only `loom-plan-spec.md` explains this, and it gives no way to resolve a bare number.
   - **Mitigation:** restoring the references by hand left the same stale text before this change, so this is an undocumented consequence and not a new regression.

3. **NIT, consistency: `internal/loomcli/renumber.go:216`.** The refusal says "a begun card is frozen", and the `LastBegunCard` comment (`internal/runplan/begun.go:77`) says the begun set's "cards are frozen". The diff defines frozen card files as done cards only, and the verbs still rewrite references in an in-flight or failed card's file.

**Tool calls**
- Searched for `Applies to`: my context lacked the readers of card references in the overview.
- Read `internal/runplan/doc.go` and searched `pattern/`, specs, stencils and docs for the renumber verbs: the earlier search did not show `PATTERN-sole-parsers.md`'s entry or the package doc.
- Searched for `Shared Decisions` and `00-overview.md`: my context lacked the implementer-side readers of the frozen sections.

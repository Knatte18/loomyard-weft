```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Functions and branches run**

- `parseCardBody` After branch (`parse.go:561-563`):
  - an `**After:**` line followed by "- `1-first`" gives `After=["1-first"]` and `HasAfter=true`.
  - An inline value goes to `parseRefField`'s error.
  - Intent prose stops at the After label because `afterLabel` is in `cardLabels`.
  - `canonicalizeCard` does not normalise After entries, so ids stay verbatim.
  - Correct.
- `checkCardFieldEmpty` After branch: an `**After:**` label with no bullets gives an empty non-nil slice and one finding. Correct.
- `checkAfterEntries`:
  - "1-first" on card 2 passes; " 1-first " is trimmed and passes; "1-frist" gives unknown.
  - "1" gives unknown; "02-second" gives unknown, which the spec's "as the Card Index gives it" allows.
  - The card's own id or a later id gives not-earlier.
  - An empty payload ("- ``") gives unknown with entry `""`.
  - A duplicate entry gives no finding.
  - Correct.
- `DeclaresDependency`: matches after trimming against `earlier.ID()`, which is `%d-%s`. Correct.
- `UndeclaredDependencies` and `mentionedCardSpans`:
  - An id "2-second" is masked so it is not read as a bare number, then counted. Correct.
  - "card 3's" gives 3; "cards 1 and 3" gives 1 and 3. Correct.
  - "Cards 1–3" splits into the tokens 1, –, 3, giving the spans {1,1} and {2,3}. Correct.
  - Card 4 naming itself or card 5 is filtered by `c.Number &lt; card.Number`. Correct.
  - "insert-card 2" is skipped by the hyphen test on the masked line. Correct.
  - "card 3-measure-baseline" counts the id; the masked bare "card" has no digit, so it adds nothing. Correct.
  - A mention wrapped across lines is missed (F1).
  - A pending card naming a done card is reported (F2).
- `undeclaredDependencyFindings` and its `planContextFindings` call: one blocking finding per card pair, card id set, way forward named. Correct for a single plan; the joined plan is F3.
- `buildCardGraph` declared edge:
  - In the test row (cards 1, 2 "measure", 3 with After "2-measure"), card 3 gets a dependency on index 1.
  - `bestCandidate` admits card 3 only once card 2 is placed, so card 3 never lands in a batch before card 2.
  - No apart flag is set, so both may share a batch, sorted in plan order.
  - Correct.
- `UnmetDependency`: a begun batch holding card 3 with card 2 pending reports (3, 2). Correct.
- `deriveEdges` After edge: the `i == j` case is skipped and `from == to` is guarded. A backward edge reaches `CheckBatchOrder`. Correct.
- `backwardEdgeFinding` After message: the test row gives "batch 2 (card 2) lists card 1 under After, which batch 1 holds, but batch 2 runs first". Correct.
- `plankit.renderCard` After block: rendered after Uses and before Intent, the order the parser accepts. Correct.
- Renumber over After bullets:
  - `rewriteCardIDs` covers every line of moved and stayed card files, so "`3-x`" becomes "`4-x`" on insert. Correct.
  - An entry naming the removed card is left as it was. It then gets `after-card-unknown`, whose way forward covers it. No wrong state.

**Findings**

- **F1 — LOW, design.** Location: `internal/planparser/cardorder.go:133`. `mentionedCardSpans` scans the Intent one line at a time, so a reference wrapped across lines is missed.
  - Example: with "cards 1 and" on one line and "3" on the next, `cardMentionRe` matches only "cards 1", and card 3 gets no `dependency-undeclared` finding.
  - "card" with the number on the next line is missed the same way.
  - Scanning the whole Intent would catch both: `\s+` in `cardMentionRe` (`renumber.go:636`) matches a newline, and `cardIDTokens`/`maskCardIDs` (`renumber.go:425`, `:774`) treat a newline as a boundary.
- **F2 — LOW, design.** Location: `internal/planparser/cardorder.go:116-121` with `internal/loomshed/gates.go:308-315`.
  - `ValidatePlan` passes only pending cards, but `UndeclaredDependencies` checks every earlier card in `plan.Cards`, done ones included.
  - So a pending card whose Intent names a done card is refused at the plan gate of a partly run plan.
  - The finding's text says "a batch could run card N ahead of card M". That is false here: the batchers get only the remaining cards (`runplan/pending.go:22-27`), so a done card can never run after it.
- **F3 — LOW, design.** Location: `internal/planparser/join.go:90` with `internal/loomshed/plancontext.go:115`.
  - `JoinParts` rewrites only card ids (`rewriteCardIDs`), never bare references.
  - So a part card whose Intent says "card 1", meaning its own part's card 1 (which it lists under After as `1-x`, rewritten to the joined id), still says "card 1" after the join.
  - In the joined plan that names part 1's card. The joined plan's gate then raises a blocking `dependency-undeclared` for a dependency that does not exist.
  - Its way forward asks to add a wrong After entry, or to reword.

Tool calls:
1. `sequence.go` lines 25-75 and 118-160, and `dag.go`'s `bestCandidate`/`openingCard`: the manifest did not hold the `deriveEdges` loop guards or the rule for placing candidates into a batch.
2. `partcheck.go` lines 195-237 (loomshed `JoinParts`): to see how part plans reach the join and the joined plan's gate.

No throwaway repository was created.

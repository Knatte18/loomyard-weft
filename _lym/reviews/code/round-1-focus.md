---
round: 1
focus:
  - "internal/planparser/cardorder.go, UndeclaredDependencies and mentionedCardSpans: which Intent spellings yield an earlier card (ids, `card N`, lists, ranges, mentions wrapped across lines, mentions that state no reliance), and does the behaviour agree with the wording in the two specs, the stencil block and the doc comments?"
  - "dependency-undeclared as a new blocking plan-gate finding (internal/loomshed/plancontext.go): which cards and which gate call sites reach it, does that match 'pending card' and 'Not run at dispatch', and what happens to a plan already written or partly run when it applies?"
  - "Consumers of card ordering: beyond internal/batcher/dag.go and internal/websterengine/sequence.go, does any other batcher, scheduler, re-batch or resume path order or group cards by refs and need to honour After?"
  - "The claim in contracts/specs/loom-plan-spec.md that `lym loom insert-card` and `remove-card` rewrite the ids under After: is it true of the code for every shape an entry can take, including an entry naming the removed card, and does a test check it?"
  - "After entry handling from parse to use (parse.go, checkAfterEntries, DeclaresDependency): do all readers of a card's fields, including any renderer, formatter or plan rewrite outside this diff, treat the new field consistently?"
  - "Answer-key coverage: the Goal asks for a declared-dependency field, a plan check that rejects a detectable undeclared dependency, and the dag batcher honouring declared edges. Settle whether each is delivered, and whether every remaining mention of the dropped DependsOn field or of derived-only dependencies in specs, stencils and docs still holds."
---

Seed focus for round 1, drawn from the Goal of the decision record and the committed diff.

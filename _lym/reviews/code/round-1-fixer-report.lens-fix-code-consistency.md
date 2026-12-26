```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings and covers each finding's set.

Unchecked sets: none.

Findings:

1. **LOW** — `internal/shedadapters/bouncerdecision.go`, the `routeDecisions` docstring: it was not updated for the new hold.
   - It still says "A round with no decision yet escalates with cause decision after writing the snapshot … The exception is a round that BlockingEscalates hands to the parent with cause budget."
   - With `OperatorSettles` set, `holdBeforeOperator` is now a second exception: the round is re-judged or gets another round, with no escalation and no snapshot.

2. **LOW** — `contracts/recipes/motif-recipe.yaml:49`, a twin of the updated spec and doc text for F1.
   - The comment still reads "operator_settles_setting makes a goal interview's round pass where it would await the run's parent".
   - A round with a `decision` or handed finding may now be re-judged or run on at the point where another run would await the parent.

3. **LOW** — `internal/shedrecipe/recipe.go:301-302`, a twin of F8 that was left unchanged.
   - The comment says `ApproveDiscussion` "copies the run's decision record onto its board entry", invoked "on approval".
   - In a goal interview the wired closure (`approveReviewedDiscussion`) stores nothing. The fix changed only the matching comment in `wiring.go`.

4. **LOW** — `contracts/specs/shed-recipe-spec.md`, the sentence added for F1: "A round whose review holds a `decision`-class finding, or a `design` finding handed to the parent, is not escalated at once: it is first re-judged …".
   - This reads as if every such round is delayed.
   - `holdBeforeOperator` returns handled false, so the round escalates and passes immediately, when the accept is not refused and no other open BLOCKING entry stands.
   - The `doc.go` paragraph ("is not escalated at once. It is first re-judged over a refused accept …") has the same wording.

Tool calls (6):
1. grep for "awaits no parent" / "accepted at once" wording: my context had no tree-wide view of the twins for F1 and F7.
2. grep for "Discussion rows" and record-copy wording: needed the sets for F8 and F9.
3. grep for goal-interview and Goal-Approval mentions, plus a grep for decision-accept wording: needed the docs for F1 and F2 outside the edited files.
4. grep for carry-over and "leaves open" wording, plus `loom-discussion-spec.md:164-168`: I had not seen that spec.
5. grep for `pastApproval` and `decision store` refusal wording: needed the F3 siblings.
6. grep of the `ApproveDiscussion` comment in `internal/shedrecipe/recipe.go`: I had not seen that file.

No throwaway repository was created.

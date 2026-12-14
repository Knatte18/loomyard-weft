## Goal

```markdown
Imported from [issue #453](https://github.com/Knatte18/loomyard/issues/453).

**What happened.** A circling decision marked a review finding in scope, and a ruling recorded half a minute later said to leave that part unbuilt.
The next review round cited only the first, so its `fix` asked for a build the later ruling rejects.
From the fixer's note: "The round-1 circling decision marks F3 in scope, and a ruling recorded half a minute later says to keep the origin read unbuilt."
"Finding the ruling took a search of the decision record, and the ruling's premise turned out to be false as well."

**Why it is abnormal.** The review and fix agents of a round should see the decisions and rulings in force.
A fixer that does not search the record would build what was rejected.

**What to do.** Give the review and fix rounds the later rulings that bear on a finding, or mark the earlier circling decision as narrowed when `lym loom decision rule` records one.
A ruling's premise was also not checked when it was recorded.

Provenance: cross-hub-depends-on/burler-code-r2.md
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - false-premise-ruling-resolved-unchecked (class design, severity MEDIUM, open in rounds 1)
  - review-stencil-in-scope-rule-contradicts-narrowing-mark (class consistency, severity MEDIUM, open in rounds 1)
  - ruling-wins-line-covers-held-not-in-scope (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

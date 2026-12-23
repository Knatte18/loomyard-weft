## Goal

```markdown
## Seen

On 2026-12-22 the run of test-cut-landing-fabric stood at Weave with all 24 cards done.
The hub orch recorded a decision with `lym loom decision add --amends-plan`, then ran `lym loom goto --to Plan-Burler-Review` and `lym loom resume`, as the orch role's text on fixing a run says.
The plan review added five cards, and the plan was approved.
Weave then halted: `runplan: recorded partition does not match the plan: plan cards 25-… are in no recorded batch`.
Its only ways forward were to take the cards out again or `lym weaver reset`, which discards every finished commit.

## Cause

`runplan.MapPartition` (`internal/runplan/partition.go`) refuses a plan card in no recorded batch.
Webster has `lym webster rebaseline`, which keeps the recorded batches and batches the cards added after them.
Weaver has no such verb and does not do it at re-entry.

## Expected

Weaver's re-entry accepts cards added after the recorded batches, keeps every done batch and batches the new cards.
It still refuses a change to a card of a done batch.
Use webster's rule in `internal/websterengine/rebaseline.go` through one shared function, not a second copy.
Until that holds, the plan amendment should be refused before a plan review is spent on it.

## Workaround

A second decision that withdraws the added cards, and a board task of its own for their work.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - resume-adopts-edited-done-card (class design, severity MEDIUM, open in rounds 1)
  - summary-loses-earlier-fixer-commits (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

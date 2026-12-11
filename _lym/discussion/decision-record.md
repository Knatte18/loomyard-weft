## Goal

````markdown
Two dag batcher bugs that stop a run at its first Weave step, both seen in task `temperature-radial-columns`.

## A card is batched with cards it depends on outside the batch

From [issue #440](https://github.com/Knatte18/loomyard/issues/440).

The Weave row halted `blocked` (anomaly `escalation-to-human`) on the first batch.
The dag batcher put card 1 and the last card, card 7, in one batch, `01-casing-configuration`.
Card 7 builds on the committed results of cards 2 to 6, so the batch's worktree, which held only card 1, could not run it.
The stop text:

```
batch 01-casing-configuration (cards 01-casing-configuration, 07-frosk-repin-and-doc) stopped: Card 7 re-pins C5 and C6 on a head that holds cards 2 to 6's physics and card 6's measured figures; this worktree holds only card 1, so card 7 needs a batch that starts after cards 2 to 6 are committed.
```

The run had passed Plan-Bouncer twice before the batch was formed, so no earlier gate caught the grouping.

Expected: the batcher never places a card in a batch that precedes the cards it depends on.
Either it infers such a dependency, or the plan check rejects a card whose dependencies are not declared before batching.

## Estimating a card that names a code symbol fails the whole batching

From [issue #439](https://github.com/Knatte18/loomyard/issues/439).

The Weave row halted `blocked` when the batch begin stopped while estimating a card.
The stop text, with paths shortened:

```
the batch begin stopped: runplan: batch the remaining cards of plan <repo>/_lym/plan: dag batcher "dag": estimate card 3: open <repo>/<project dir>#<Type>.<Member>(<parameter list>): f...
```

The path the estimator opens is a code-symbol reference of the form `<directory>#<symbol signature>`, not a file.
The estimator opens it as a file, so the whole plan cannot be batched.
The message is also truncated at `f...`, so the underlying OS error is not visible.

Expected: a card that names a code symbol does not stop the estimate.
The estimator resolves the symbol, skips it, or reports it as a card defect that names the card, instead of failing in `open`;
and the stop text keeps the OS error whole.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-963d71 -->
- Ruled by arbiter on 2026-12-11, on finding F1, at round 1 at Code-Bouncer of run dag-batcher-run-stops: Accept the gap. The dag batcher orders cards by the dependencies their refs signal, including the new edge around a card that names an unparsed glyph ref. A dependency no ref expresses stays invisible to the batcher, as the landing summary states. This run adds no plan check for undeclared dependencies.
  Follow-up work outside the run, filed as the board note dag-batcher-run-followup-963d71 (Declared card dependencies in the plan format).
<!-- /lym:ruling arbiter-r1-963d71 -->

<!-- lym:ruling parent-edadbf -->
- Ruled by parent on 2026-12-11, on finding F1: accept the gap as arbiter-r1-963d71 ruled: the edge covers dependencies an unparsed ref signals; a declared-dependency check is new work
  Follow-up work outside the run, filed as the board note dag-batcher-run-followup-963d71: declared card dependencies.
<!-- /lym:ruling parent-edadbf -->

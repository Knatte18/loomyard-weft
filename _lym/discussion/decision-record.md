## Goal

```markdown
Imported from [issue #500](https://github.com/Knatte18/loomyard/issues/500).

What happened: a run at Finalize halted four times in a row while waiting for the parent lock on `main` held by another run.
Every halt note carries the same way forward, and following it produced the next identical halt:
`halted while waiting for the parent lock on "main" held by scoper-none-silent-nested-module, as "lym loom pause --after Finalize" asked; way forward: run "lym loom goto --to Finalize", then "lym loom resume"`
History shows the loop: `Finalize / stuck` (repeats 1), then `Finalize / goto`, `Finalize / stuck`, `Finalize / goto`, `Finalize / stuck`, `Finalize / goto`, `Finalize / stuck`; each goto-resume pair ended 7 to 30 seconds later in the same halt.

Why abnormal: the halt is attributed to "lym loom pause --after Finalize", and the prescribed goto + resume does not clear that pause or wait for the lock, so the way forward cannot succeed while the lock is held. The halt is also anomaly `escalation-to-human` for a transient wait on another run.

What to do:
- Make the pause-after-Finalize wait on the parent lock block until the lock frees, or clear the pause when goto re-enters the row.
- Make the halt note name the lock holder's expected release, or a verb that waits on it, instead of a goto that re-halts at once.

Provenance: hubforge-batten-beam-board-fab/loom-halt-2.md, hubforge-batten-beam-board-fab/loom-halt-3.md, hubforge-batten-beam-board-fab/loom-halt-4.md, hubforge-batten-beam-board-fab/loom-halt-5.md
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - pause-cleared-before-halt-recorded (class design, severity MEDIUM, open in rounds 1)
  - status-field-ownership-comment-stale (class consistency, severity MEDIUM, open in rounds 1)
  - status-spec-pause-after-misdescribed (class consistency, severity MEDIUM, open in rounds 1)
  - summary-omits-unrun-filelength-test (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

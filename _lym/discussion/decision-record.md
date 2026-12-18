## Goal

```markdown
## Seen

On 2026-12-18 at 10:41:34Z the operator ran `lym beam stop` and `lym beam start` on the prime to move the dobby out of the orch's pane scope.
The stop ended every run loop the old dobby drove, each marked `loop-ended-by-lym` by process `lym beam stop`.
The new dobby left all of them halted, `failing 1× in a row`, from Worktree-Create through Land,
the landed runs' own cleanup rows included.
Each stop report's way forward is a hand-run `lym shed step <slug> --until-stop`.
A run the orch restarts that way runs inside the orch's pane scope, the trap the stop was for.

## Idea

A run whose loop `lym beam stop` ended is resumed by the next dobby of its beam, as if the stop had been a pause.
Only a cancel or a hand-over to another machine leaves a run halted for its parent.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class consistency, severity BLOCKING, open in rounds 1)
  - F5 (class decision, severity LOW, open in rounds 1)
  - no-test-pins-beamdown-suspend (class design, severity MEDIUM, open in rounds 1)
  - resume-stop-shares-restep-cap (class design, severity MEDIUM, open in rounds 1)
  - status-spec-missing-resume-stop-key (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-637556 -->
- Ruled by arbiter on 2026-12-18, on finding F5, at round 1 at Code-Bouncer of run beam-stop-strands-runs: Accept the gap and keep the code. A run whose beam-stopped loop was reported failed, by a caller outside a Go driver, before the next dobby's pass stays halted, and the summary's Design decisions bullet records it.
  Follow-up work outside the run, filed as the board note beam-stop-strand-followup-637556 (Dobby resumes a run already failed by a beam stop's resumable end).
<!-- /lym:ruling arbiter-r1-637556 -->

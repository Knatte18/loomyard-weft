## Goal

```markdown
The dobby skips a probe-tick pass only for a running child under a held Go driver lock. Two other unchanged states still start a three-process pass every probe interval. The first is a running child under an llm driver, which holds no Go driver lock. The second is a halted child whose revival this episode is already spent and whose binary re-step is not due. Skipping these needs two process-free readings in the dobby's run listing, one for a live llm driver and one for a spent revival with no due re-step. Neither reading exists today. The ruling on F4 accepted the narrowing and left this work out of the run.

The arbiter of run dobby-pass-wave-cpu left this work outside the run when it ruled finding F4 of round 1 at Code-Bouncer: Accept the narrowing. The skip covers the running child under a held Go driver lock, the template default driver. The other unchanged states keep their probe passes in this run.
```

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

<!-- lym:ruling arbiter-r1-0ae4d0 -->
- Ruled by arbiter on 2026-12-18, on finding F2, at round 1 at Code-Bouncer of run dobby-pass-wave-followup-5af1cb: Accept the narrowing. Only a child whose run lock is held inside an llm driver's step reads as driving, and between steps a live llm driver keeps its probe passes, as the change description already says. No fixer work is left.
  Follow-up work outside the run, filed as the board note dobby-pass-wave-followup-0ae4d0 (Process-free liveness reading of an llm driver strand between steps).
<!-- /lym:ruling arbiter-r1-0ae4d0 -->

<!-- lym:ruling arbiter-r1-ea1338 -->
- Ruled by arbiter on 2026-12-18, on finding F4, at round 1 at Code-Bouncer of run dobby-pass-wave-followup-5af1cb: Accept the delay. The next round's fixer narrows the change description's design bullet that begins \`A halted child whose driver strand is live has an unspent revive\` so it holds only for a strand present when the pass first saw the halt, and says that a strand appearing after a \`none\` revived marker is revived only at the next status write or due re-step, which never comes for a hand-back halt. No code change.
  Follow-up work outside the run, filed as the board note dobby-pass-wave-followup-ea1338 (Revive a driver strand that appears after a none revived marker in a quiet halt).
<!-- /lym:ruling arbiter-r1-ea1338 -->

<!-- lym:ruling arbiter-r2-0b39e4 -->
- Ruled by arbiter on 2026-12-18, on finding F1, at round 2 at Code-Bouncer of run dobby-pass-wave-followup-5af1cb: Accept the narrowing, as ruling arbiter-r1-0ae4d0 already does. Only a child whose run lock is held inside an llm driver's step reads as driving, and between steps a live llm driver keeps its probe passes. No fixer work is left, and the follow-up is already note dobby-pass-wave-followup-0ae4d0.
<!-- /lym:ruling arbiter-r2-0b39e4 -->

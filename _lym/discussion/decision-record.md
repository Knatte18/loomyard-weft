## Goal

```markdown
## Seen

Run git-lookups-in-process, Finalize, 2026-12-18, holding the parent lock on `main` from 09:57:
the head stayed at d135580de from 09:57:40 on.

- 09:57–10:10: `lym gate test --wait --gate finalize` failed in its test runs.
- 10:10–10:11: the failed tests ran once more on the same head and passed.
- 10:11–10:16: the whole finalize gate ran again and passed; the trace logs "post-merge landing gate passed".
- 10:16: `TestCLIForm_EveryCommand` ran alone, then the whole finalize gate started a third time on the same head.

Five other runs waited at Finalize for the same parent lock meanwhile,
so each landing gate run under the lock adds its wall time to every queued landing.

## Idea

Once a landing gate passed on a head, Finalize runs no other whole gate on that head while it holds the parent lock.
A rerun of failed tests that passes settles those tests; the gate goes on from there rather than starting over.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F2 (class consistency, severity BLOCKING, open in rounds 1)
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - prefix-tree-not-gated-whole-after-probe-pass (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-a66bf7 -->
- Ruled by arbiter on 2026-12-18, on finding F3, at round 1 at Code-Bouncer of run finalize-gate-reruns-same-head: Accept the gap: a bisection prefix whose probe holds every failure of the chain gate and passes lands without its own whole gate. The other choice, a whole gate on every prefix shorter than the chain, covers every bisected prefix and would undo the board entry's saving.
<!-- /lym:ruling arbiter-r1-a66bf7 -->

<!-- lym:ruling parent-68b15d -->
- Ruled by parent on 2026-12-18, on finding F3: Keep the whole gate on every prefix shorter than the chain, even after its probe passes: the entry's Idea skips a whole gate only on a head where one already passed, so take the narrower reading and give up that part of the saving
<!-- /lym:ruling parent-68b15d -->

<!-- lym:ruling parent-e0ae63 -->
- Ruled by parent on 2026-12-18, on finding F3: Withdraws ruling parent-68b15d: the arbiter's accept of 11:23:05 stands; a prefix whose passing probe holds every chain-gate failure lands without its own whole gate, as the F1 fix guards it
<!-- /lym:ruling parent-e0ae63 -->

## Goal

```markdown
## Operator decision (2026-12-11)

Raddle files its tasks released, never as drafts.
Raddle's splits are tuned well enough that its tasks go straight into the parent's queue once its proposal is approved.

## What happens now

`internal/loomshed/raddlefile.go` files every task as a draft, "so a release stays the operator's",
and its closing line tells the reader that every filed task is draft until the operator releases it with `lym board set-status`.
`internal/loomshed/doc.go` says the same.
The autonomy module then forwards a draft offer for each filed task, and the orch or the operator releases each one by hand.

## The change

- Raddle files each task released, in the order of its proposal, with the `depends_on` the proposal gives it,
  so the parent's dobby starts each task once the tasks it depends on have landed.
- The proposal's approval stays as it is: nothing is filed before it.
- The closing line names the filed tasks as released.
- No draft offer is forwarded for a task raddle filed.
- The raddle stencil, `docs/` and the board skill drop every statement that raddle's tasks wait as drafts.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 2)
  - parked-part-filed-draft (class decision, severity MEDIUM, open in rounds 1, 2)
  - steps-warning-arrives-after-release (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-34b548 -->
- Ruled by arbiter on 2026-12-11, on finding F2, at round 1 at Code-Bouncer of run raddle-files-released: Option (b). Keep releasing filed tasks in the filing write, per the operator decision that raddle never files drafts. The fixer rewrites the comment at internal/loomcli/raddlewiring.go:249-250 so it says a filed task may already have started when the parent reads the steps warning, and no longer says the parent is told before the runs start.
<!-- /lym:ruling arbiter-r1-34b548 -->

<!-- lym:ruling arbiter-r1-772b50 -->
- Ruled by arbiter on 2026-12-11, on finding F3, at round 1 at Code-Bouncer of run raddle-files-released: Option (a). Accept the gap: a part under a park is filed draft, because the board refuses to release a parked task. After the park lifts it stays draft until someone releases it by hand, and the autonomy module never offers it. The code and the docs that already state this stay as they are.
  Follow-up work outside the run, filed as the board note raddle-files-rel-followup-772b50 (Release raddle-filed parts once their park lifts).
<!-- /lym:ruling arbiter-r1-772b50 -->

<!-- lym:ruling arbiter-r2-e370a8 -->
- Ruled by arbiter on 2026-12-11, on finding F2, at round 2 at Code-Bouncer of run raddle-files-released: Option (a), as ruling arbiter-r1-772b50 already holds. A part under a park is filed draft, because the board refuses to release a parked task. It stays draft until someone releases it by hand, and the autonomy module never offers it. There is no fixer work, and the release after the park lifts stays with board note raddle-files-rel-followup-772b50.
<!-- /lym:ruling arbiter-r2-e370a8 -->

## Goal

```markdown
Raddle files its tasks released, but a part that stands under a park is filed draft, since the board refuses to release a parked task.
When the park is lifted, that part stays draft until someone releases it by hand, and the autonomy module never offers a draft the raddle store lists as filed.
Release such parts automatically when their park lifts, so that every raddle-filed task reaches the queue as the operator decision of 2026-12-11 intends.
Task raddle-files-released left this out because its entry does not ask for it.

The arbiter of run raddle-files-released left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Option (a). Accept the gap: a part under a park is filed draft, because the board refuses to release a parked task. After the park lifts it stays draft until someone releases it by hand, and the autonomy module never offers it. The code and the docs that already state this stay as they are.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - cross-machine-replay-lift-and-filing-leave-part-draft (class scope, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-51b9b4 -->
- Ruled by arbiter on 2026-12-11, on finding F3, at round 1 at Code-Bouncer of run raddle-files-rel-followup-772b50: Option (a): accept the gap. A park lift and a raddle filing that meet only in a cross-machine replay leave the part draft, because the replay runs no park release, just as it runs no other park or raddle store rule (internal/boardengine/doc.go:587). The fixer adds this to the park-release paragraph of internal/boardengine/doc.go (lines 315-319): the replay merges the park as a field and releases nothing, so such a part stays draft until someone releases it by hand. No code change.
  Follow-up work outside the run, filed as the board note raddle-files-rel-followup-51b9b4 (Release raddle-filed drafts when a park lift meets their filing in the board replay).
<!-- /lym:ruling arbiter-r1-51b9b4 -->

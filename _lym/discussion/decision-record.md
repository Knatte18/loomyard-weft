## Goal

```markdown
Three rulings of run `area-session-folders` (round 1, findings F5, F6 and F7), each a documentation change to the area paragraph of `docs/overview.md` and to a doc comment.

## F5: strands stored before the area was on

Accept the gap, with no revival-time wrapping.
State in `docs/overview.md`'s area paragraph that a strand stored before its hub's area was turned on, or before this change landed,
resumes unnarrowed until it is launched afresh.

Follow-up, not part of this task: a later task may build revival-time wrapping
by storing the provider line apart from the session-end tail and wrapping only the provider part in the revival filter.

## F6: prime sessions stay hub-wide

Keep every prime session hub-wide.
Name the reason in `NarrowsToPair`'s doc comment and in `docs/overview.md`:
a prime session's verbs create, start, land and remove the hub's task worktrees and act across them, so they need the hub's domain.

Follow-up, not part of this task: a later task may narrow prime roles that start no strand and touch no other worktree, such as intake and triage.

## F7: the Bolt checkout grant

Keep the whole-Bolt-checkout grant with write.
State in `SessionPlaces.Bolt`'s doc comment and in `docs/overview.md`
that a narrowed session can still rewrite the config, stencils, specs and board that hub-wide sessions read from the Bolt checkout.

Follow-up, not part of this task: a later task may grant the Bolt checkout read and execute only,
with write on just the subpaths task sessions write, each found through `fabriclayout` and `lymdirs`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - bolt-doc-comment-lacks-stencils (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

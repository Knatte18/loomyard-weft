## Goal

```markdown
## Operator decisions (2026-12-02)

- Lanes such as `fast` become a board feature, so the fast lane is no longer a rule the orch must remember.
- The fast lane never starts a run past `max_runs`, which keeps the gates from overload; it only takes the first free slot.
- A fast-lane project whose released tasks all wait on other entries counts as dry, and the orch gets the notice.
- When several fast-lane projects lack a run at once, they take free slots among themselves in plain queue order.
- When this lands, the fast-lane rule in heddle is removed or rewritten to point at the lane field.

## Seen (2026-12-02)

The operator keeps a fast lane: P1 `gate-time-down`, P4 `fabric-core` and P8 `gate-farm` each always have one run going or a task first in the queue.
It lives only as an orch rule in heddle: the orch checks it by hand after each landing,
and the dobby starts the release queue in queue order with no regard to it.
Which projects are in the lane changes over time, but the rule itself does not.

## Design

- A project carries a `lane` field, set with a board write; `fast` is the first lane.
- When a slot under `max_runs` frees, a startable released task of a fast-lane project with no run going starts before the rest of the queue.
- When a fast-lane project has no startable released task left, the dobby posts the orch a notice naming it,
  so the orch proposes its next task to the operator.
- `lym board list --text` and the README show each project's lane.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - board-skill-stale-queue-order-and-lane (class consistency, severity MEDIUM, open in rounds 1)
  - dry-notice-waits-for-last-run (class design, severity MEDIUM, open in rounds 1)
  - fast-lane-spawn-retried-same-tick (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

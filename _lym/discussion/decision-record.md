## Goal

```markdown
## What was seen (2026-12-08)

`lym beam status` on loomyard's hub showed:

- A [1]: 5h `absent`, 7d 79%, resets in 1d 5h.
- B [2]: 5h 1%, 7d 87%, resets in 1d 8h.
- `next auto: B [2]`, total 83.36: `weekly_spend 0.41 × 1`, `window_room 82.95 × 1`.

B has spent more of its week than A, yet every auto pick goes to B, so the gap keeps growing.
The operator expects the pick to move sessions toward the account with more weekly room by itself.

Two causes in `internal/shuttleengine/claudeengine`:

1. `forecastAccount` (`forecast.go`) sets `window.lacking` for a window the account's usage record holds no reading for,
   as long as the record holds some other window.
   A five-hour window that expired and has not started again has no reading,
   so A's five-hour window reads as one its plan lacks.
   `windowRoomScore` (`pickorder.go`) then scores it 0, and `lym beam status` prints `absent`,
   when it is a window with its full room left.
2. `weeklySpendScore` scores reachable headroom per hour to the weekly reset, a value near 0.4,
   while `windowRoomScore` scores in the tens.
   With both weights at 1 the weekly factor never changes the order.

## Idea

- Tell a window the plan lacks from one that has no running window now.
  Only a window the account has never reported is one the plan lacks;
  a window it reported before, now expired or unread, counts as unused, with its full room and its full length to the reset.
  `lym beam status` then shows such a window as unused, not `absent`.
- Scale the two factors so the default weights give the weekly spend a real share of the pick:
  of two accounts both with room in their five-hour windows, the one with more weekly headroom per hour to its reset wins.
  Change the default weights in `claude.pacing.weights` too if the scaling needs it, and document it in `docs/overview.md`'s account pick part.
- One test over the case above: A with an expired five-hour window and less weekly use than B is picked ahead of B.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - pacing-weights-meaning-change-unflagged (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-656315 -->
- Ruled by arbiter on 2026-12-08, on finding F1, at round 1 at Code-Bouncer of run account-pick-absent-window: In scope, flag only: add to the claude module's config row in internal/shuttleengines/shuttleengines.go a Reinterpretation (with a new ID, flag only, no rewrite, no RunsWithoutFile) that, when the hub base claude.yaml sets pacing.weights, flags it with a way forward. The way forward says each factor now scores about 1 at its own even reference instead of in points an hour, and asks the operator to re-tune or unset the weights (lym config claude --unset pacing.weights). Add a unit test of the flag set and unset. Add no machine-file load warning, since PATTERN-config-layers touches no machine file. Keep the landing description's one-way door and name the flag under Design decisions.
<!-- /lym:ruling arbiter-r1-656315 -->

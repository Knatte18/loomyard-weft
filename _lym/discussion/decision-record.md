## Goal

```markdown
## Why

A farm machine can also be the operator's desktop.
While one game runs there, the farm's full load makes it lag, so the gate config was edited by hand to hold the farm at one slot and `-p=2`,
and the edit stayed in force for two days after the game had ended, doubling every whole-tree tier2 call.
The operator wants a switch that is quick to flip and cannot be forgotten, and wants the farm's state visible and switchable from reed.

## Change

- `lym gate farm throttle on [--for <duration>] [<farm machine>]` holds a farm machine at one slot and `-p=2` for every tier sent to it,
  for every hub on this machine that sends runs there, until `--for` runs out (default 4h) or `lym gate farm throttle off` ends it.
  With one farm machine paired the machine name may be left out.
  The throttle is kept as machine state, never as a config edit, so ending it leaves no config behind;
  the gate config's own `farm.slots` and `farm.tier_parallel` still apply while no throttle is on.
- `lym gate farm throttle` with no argument prints, per paired farm machine, whether a throttle is on and when it ends.
- A gate call placed while a throttle is on says so in its placement record and in its report line.
- reed's status bar shows the farm's state for the hub: whether a farm is connected, the `beam.gate_host` mode (such as farm-first or auto),
  and an active throttle with its end time.
  A click on that field toggles the throttle (on for the default duration, or off);
  the other fields stay read-only, and the click runs the same verb as the terminal.
- `docs/gate-farm.md` describes the throttle, and the status bar's doc describes the field.

## Out of scope

Detecting a game on the farm machine: the farm user may not start Windows programs, so the switch stays manual.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - throttle-slot-lock-ignores-priority-and-weighing (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-0c9b07 -->
- Ruled by arbiter on 2026-12-14, on finding F3, at round 1 at Code-Bouncer of run farm-throttle-switch: Option (a): while a throttle holds, this machine's runs reach the throttled farm in slot-lock order, not by priority, and the farm weighing does not count lock waiters; the fixer states this in the holdThrottleSlot doc comment and the throttle section of docs/gate-farm.md.
<!-- /lym:ruling arbiter-r1-0c9b07 -->

<!-- lym:ruling parent-dbc97f -->
- Ruled by parent on 2026-12-14, on finding F3: Option (a): under a throttle this machine's runs reach the farm in lock order, not by priority, and the weighing does not see lock waiters; a throttle is a short, rare state. State it in the holdThrottleSlot doc comment and the throttle section of docs/gate-farm.md.
<!-- /lym:ruling parent-dbc97f -->

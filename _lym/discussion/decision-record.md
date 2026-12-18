## Goal

```markdown
## Seen

On 2026-12-18 the operator ran `lym beam stop` and `lym beam start` on the prime at about 11:41 local.
The new dobby logged `triage agent started at full: 2 notes, 2 new, 0 due` at 10:41:41Z.
The triage pane's Claude session answered its skill-load turn at 10:41:41.439Z, then sat idle:
its line directory `.lym/beam/triage-agent/20261218T104100Z/` stayed empty, and the sweep prompt never reached it.
The dobby counted the line as running.
Removing the `ly:triage` strand by hand let the dobby start `ly:triage-2`, which took the two notes at once.

## Idea

When the dobby starts a triage line on a triage strand that is already live, it checks that the agent took the line,
and starts the strand again when the agent stays idle with the line undelivered.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-e8d336 -->
- Ruled by arbiter on 2026-12-18, on finding F2, at round 1 at Code-Bouncer of run triage-line-undelivered: Keep the change. The Idea's "already live" clause describes the Seen case and does not guard the check. Every start opens a fresh strand, so the literal condition never holds. The check and restart run on every triage agent before its deadline.
<!-- /lym:ruling arbiter-r1-e8d336 -->

## Goal

```markdown
## Seen

lym refuses a run session writing hub-wide config or creating tasks on another hub.
loomyard owns its sandbox hubs `lyt`, `cs` and `sbone`, and its runs should change their config, `_tenter/` policy and board themselves (operator, 2026-12-13);
today only the orch can.

## Idea

A hub names the sandbox hubs it owns in its config, and lym lets that hub's run sessions make those writes on them,
still refusing them on every other hub.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-5fdd82 -->
- Ruled by arbiter on 2026-12-13, on finding F3, at round 1 at Code-Bouncer of run sandbox-hub-writes-from-runs: Option (a): \`_tenter/\` policy and tent grants stay operator-side, as docs/overview.md already says the policy is operator-edited and operator-approved and no lym program writes it; the change lifts no guard there and adds no text.
  Follow-up work outside the run, filed as the board note sandbox-hub-writ-followup-5fdd82 (Grant the owning hub's tented runs its sandbox hubs' paths).
<!-- /lym:ruling arbiter-r1-5fdd82 -->

<!-- lym:ruling arbiter-r1-f53f3c -->
- Ruled by arbiter on 2026-12-13, on finding F4, at round 1 at Code-Bouncer of run sandbox-hub-writes-from-runs: Option (a): accept that an owner run can list its own hub in a sandbox's creel.sandbox_hubs and so reach its own hub through the sandbox's runs; the permit guards a mistaken write, not a determined agent, as the sandboxhub package doc states.
  Follow-up work outside the run, filed as the board note sandbox-hub-writ-followup-f53f3c (Refuse sandbox-permitted writes to a hub's creel module).
<!-- /lym:ruling arbiter-r1-f53f3c -->

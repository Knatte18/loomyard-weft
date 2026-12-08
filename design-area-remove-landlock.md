# Remove lym Landlock code before taking tenter in

`area-remove-landlock` · Task · enhancement, reed, config, cleanup · draft

## What was decided (operator, 2026-12-08)

lym's Landlock code is removed from lym before lym takes tenter in, so the two never live side by side.
tenter (`Knatte18/tenter`) now owns the confinement kernel; a later task (E3 `area-to-tenter`) makes lym call it.

## Idea

- Remove every part of lym that builds or applies a Landlock or seccomp restriction, with its tests:
  in `internal/areaengine` the kernel check and ABI probe, the ruleset and its rights, `Restrict` and its seccomp filter,
  `OpenBeneath` and `OpenRegularBeneath`, the session narrowing (`SessionRuleset` and the hidden session verb), the contract,
  and in `internal/areacli` the callers of these and the probe and survey tests that need a Landlock domain.
- Keep what is lym's and that E3 will hand to tenter: the area file, the grant list `area.grants` and its config,
  the hub geometry, the supervisor and its scopes and host exits, the deploy record, the Slack relay, reed's view of the area,
  and Claude's per-hub state home.
  Where a kept part only fed the removed ruleset, it stays as data with no consumer, and E3 wires it to tenter.
- No hub runs in an area today (`area.enabled` is off everywhere).
  Until E3 lands, `lym area start` and a hub start with `area.enabled` on refuse,
  naming that the area's confinement waits on tenter, so no hub ever starts in an area with no fence.
- `lym area show` and `docs/area-contract.md` say the same; the docs drop the Landlock specifics that move to tenter.

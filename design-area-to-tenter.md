# Remove lym Landlock code before taking tenter in

`area-to-tenter` · Task · enhancement, reed, config, cleanup · running · Code-Burler-Review

## What was decided (operator, 2026-12-07 and 2026-12-08)

The confinement kernel of lym's closed area (Landlock, seccomp, the ruleset, the contract) moves out of lym
into its own Go module, tenter (`Knatte18/tenter`), built and tested apart from lym.
lym's Landlock code is removed from lym first, before lym takes tenter in, so the two never live side by side.
This task is that removal; a later task makes lym call tenter.

## Idea

- Remove every part of lym that builds or applies a Landlock or seccomp restriction, with its tests:
  in `internal/areaengine` the kernel check and ABI probe, the ruleset and its rights, `Restrict` and its seccomp filter,
  `OpenBeneath` and `OpenRegularBeneath`, the session narrowing (`SessionRuleset` and the hidden session verb), the contract,
  and in `internal/areacli` the callers of these and the probe and survey tests that need a Landlock domain.
- Keep what is lym's and what the later task hands to tenter: the area file, the grant list `area.grants` and its config,
  the hub geometry, the supervisor and its scopes and host exits, the deploy record, the Slack relay, reed's view of the area,
  and Claude's per-hub state home.
  Where a kept part only fed the removed ruleset, it stays as data with no consumer.
- No hub runs in an area today (`area.enabled` is off everywhere).
  Until lym calls tenter, `lym area start` and a hub start with `area.enabled` on refuse,
  naming that the area's confinement waits on tenter, so no hub ever starts in an area with no fence.
- `lym area show` and `docs/area-contract.md` say the same; the docs drop the Landlock specifics that move to tenter.

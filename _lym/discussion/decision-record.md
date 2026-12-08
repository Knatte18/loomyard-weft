## Goal

```markdown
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
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-08): Keep the symlink-free open family; remove only Landlock and seccomp

Decision:

Keep the symlink-free open family in lym as it is (`OpenBeneath`, `OpenRegularBeneath`, `DialBeneath`, `ChdirBeneath`, `OpenWorktree`, `ChdirWorktree`) with its callers.
These are openat2 opens that apply no Landlock or seccomp restriction, and the parts this task keeps depend on them;
the removal covers only code that builds or applies a Landlock or seccomp restriction.
Whether lym later switches them to tenter's copy is the later task's call.
The writer's plan for the rest stands: remove the machinecost `-landlock` probe and its ABI field,
the attach client's and the launcher's self-restriction, and the rules verb;
keep the inside test, CapAdmission and the attach-scope check (they only read `Seccomp_filters` from /proc) and `CheckLegacyTIOCSTI`;
turn PathGrant's Landlock access mask into the grant's access names, so no Landlock right is left in lym.

Rationale: Narrower reading: the record's removal list is introduced as parts that build or apply a Landlock or seccomp restriction, which these opens do not; dropping them would weaken parts the record keeps (Slack relay, creel dial, reed attach, supervisor).

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F10 (class consistency, severity BLOCKING, open in rounds 2)
  - F9 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-373cde -->
- Ruled by arbiter on 2026-12-08, on finding F5, at round 1 at Code-Bouncer of run area-to-tenter: Accept the gap: TestArea's removal stands, since the board entry removes the tests that need a Landlock domain and makes every area start refuse until lym calls tenter, so no started area can host these tests in this task; no fixer work.
  Follow-up work outside the run, filed as the board note area-to-tenter-followup-373cde (Restore area integration tests once lym calls tenter).
<!-- /lym:ruling arbiter-r1-373cde -->

<!-- lym:ruling arbiter-r2-5739f6 -->
- Ruled by arbiter on 2026-12-08, on finding F9, at round 2 at Code-Bouncer of run area-to-tenter: Accept the gap, as ruling arbiter-r1-373cde does: TestArea's removal stands, since the board entry removes the tests that need a Landlock domain and makes every area start refuse until lym calls tenter; no fixer work, and the follow-up note area-to-tenter-followup-373cde already carries the tests' return.
<!-- /lym:ruling arbiter-r2-5739f6 -->

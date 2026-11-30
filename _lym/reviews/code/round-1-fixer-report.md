---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The TierEnv condition, the doc updates and the pool_test row are as proposed. The proposed `run.tier.TestCache = false` in runTierCopies was not kept: a guard step never goes through runTierCopies (internal/gatecli/run.go, `copying` excludes guardStep), and guardStepRun (internal/gatecli/tierrun.go) takes a fresh cfg.Tier that never gets --no-carry. One check in runTierCommands, which every run passes through, replaces it."
  - id: F4
    disposition: fixed
---

# Round 1 fixer report

## Changes

Commit `fc9c65524` (F1, F2, F4, grouped because their files overlap):

- F1: the three comments F1 named write `gate.tiers.<tier>.test_cache` in full.
- F2: `gateslot.TierEnv` gives the cache key flag only when the tier has TestCache and not NoCarry; docs, template and field comment updated; `TestLeaseEnv` row added.
- F4: new `TestGateTest_Scenario` subtest asserts the GOFLAGS a `test_cache` tier's command receives.
  The proposal's unverified expected string is confirmed as `-skip=^tier6$ -trimpath` for a tier whose own env sets `GOFLAGS: -trimpath`.
  It also covers F2's --no-carry and --copies rows.

Commit `060a8cac8` (self-check findings, under F2):

- `testRequest.runsLive` is set for a --no-carry call, a --copies call and a gate key with `gate.gates.<key>.reuse` false.
- `runTierCommands` clears TestCache for such a call, a manual tier and the billed tier; this covers guard steps.
- The new `gate.tiers.<tier>.carry` mentions are written in full, and the docs and template list every live case.
- The subtest gained rows for reuse false, a manual tier, the billed tier and a guard step under --no-carry.

Commit `3e316ec6e` (gate finding, under F2):

- The wrapped comment lines in `internal/gatecli/doc.go` and `internal/gateslot/doc.go` are rewritten as one sentence per line.
  The change is comments only.

Red checks, each through `lym gate test`, code restored afterwards:

- `TestLeaseEnv` (tier0), with `!tier.NoCarry` removed: the carries-nothing row failed with `-skip=^tier0$` for `-count=1`.
- The `TestGateTest_Scenario` subtest (tier1), with `!tier.NoCarry` and the copies clearing removed and `TierEnv` passed tier 0: the plain, --no-carry and --copies rows failed.
- The same subtest (tier1), with the `runTierCommands` check replaced by `if false`: the copies, reuse false, manual, billed and guard step rows failed.

Runs of `./internal/gateslot ./internal/gatecli` passed in tier0 and tier1 at `060a8cac8`.
After the comment repair, tier0 passed again on the same packages.

## Self-check

- fix-code-correctness, BLOCKING (guard steps under --copies replay): fixed differently, by the check in `runTierCommands` rather than a clear at each call site.
- fix-code-correctness, BLOCKING (guard steps under --no-carry replay): fixed differently, same change.
- fix-consistency, MEDIUM (bare `carry` key in new comments): fixed as proposed.
- fix-consistency, LOW (reuse false, manual and billed runs still cache): fixed with the code change, not only a doc statement.
- fix-proposal, MEDIUM (same three cases): fixed as proposed.
- fix-proposal, MEDIUM (bare `carry` key): fixed as proposed.
- fix-affected-set, MEDIUM (guard runs under --no-carry): fixed, merged with the correctness finding.
- fix-affected-set, MEDIUM (guard steps under --copies): fixed, merged with the correctness finding.
- fix-affected-set, LOW (bare `carry` key): fixed.

All four forks returned a report.

## Observed outside this change set, not changed

- Read from the code, not tested: a --no-carry call can still carry a guard step on a green record, since `guardStepRun` never applies `request.noCarry` to the tier it loads.
  The `--no-carry` doc in `internal/gatecli/doc.go` says every tier of the call is treated as `carry: false`.
  This predates the reviewed change.
- Unverified, from the fix-code-correctness fork: the `-skip` that watched or held tests add on the command line may override the per-tier `-skip` in GOFLAGS, so those runs would share a cache entry across tiers.

## Disputed

None.

## Deferred

None.

## Rulings

None.

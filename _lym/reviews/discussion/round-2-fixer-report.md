---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed evidence, `latest.measured` equal to the call's start time, cannot hold: `latest.measured` is the tier record's own `Start` (internal/gatecli/report.go:331), while a call's start is the earliest record start, printed in whole seconds (report.go:399). D3 and the fifth criterion instead match it, to the second, against the `start` of the call's tier0 row in `tier_runs`, found by `call_id` (report.go:420-440). The `--no-carry` part is as proposed."
  - id: F5
    disposition: fixed
---

# Round 2 fixer-report — discussion

F2 is `decision`-class and stays with the parent, so this report leaves it out.

## Changes

- F1 (fixed): `_lym/discussion/decision-record.md`:
  - D10 becomes "A `webstercore` leaf section, no PATTERN entry". It adds only the leaf-packages section, with its closed import set, and cites the added entry.
  - `## PATTERN changes` is deleted.
  - Scope's bullet now reads "A `webstercore` section in the leaf-packages background".
  - The PATTERN `Review:` criterion is replaced as proposed.
  - Open risk 2 is dropped, and the auto-mode assumption names D1 and D3.
  - In `_lym/discussion/support-log.md`, Q5's auto-pick is changed as proposed.
- F3 (fixed): D3 names `shuttlefake.Reed` and `shuttlefake.Engine` and the CLI's stand-ins as stand-ins that no new test uses. D6 takes fix-plan and fix-verify out of the bracket flow and keeps their tests as standing fakes under D7. The fifth criterion's no-new-use clause covers the added stand-ins.
- F4 (fixed differently; see the frontmatter): D3's tier0 call and its criterion use `lym gate test --no-carry --tier 0 <package>`. D3 states why a carried call shows an older figure, and names the start-time match against `tier_runs`. D9's tier1 calls and its criterion take `--no-carry`.
- F5 (fixed): D4's enumerated list is replaced by the rule over every other tier1 test in `package websterengine`, outside `gitwrap_test.go` and `gitwrap_unix_test.go`.
- `_lym/discussion/support-log.md` gains a `### Round 2` entry under Review rounds.

## Self-check

- fix-claims, fix-proposal 1 and fix-way-forward (merged), MEDIUM: the `latest.measured`-equals-call-start evidence cannot hold. Fixed: matched to the second against the call's tier0 `tier_runs` row `start`.
- fix-consistency 1 and fix-proposal 2 (merged), MEDIUM: D3's ban on hand-written gate and fabric config text contradicts D6's `verify` and wiring flows. No gate writer sets a tier command. Deferred, see below.
- fix-consistency 2, LOW: D5's run-level flow runs over `shuttlefake`, which D3 now bars from new tests. Deferred: this is review F2's premise, held by the parent.

## Disputed

None.

## Deferred

- Self-check finding (D3 against D6, gate and fabric config text).
  - The ban comes from review F3's fix, following `docs/research/no-fake-other-modules/webster-shed.md`'s webstercli rows.
  - D6's `verify` flow and its wiring flows need a gate config that names a tier's shell command. Today they get it only from hand-written text: `verifyGateConfig` in `internal/webstercli/verify_integration_test.go` and `seedHubGateConfig` in `refusedverb_helper_test.go`.
  - `gateslot` offers only `ConfigTemplate()`, whose `tiers` are empty, and no writer that sets a tier.
  - Closing it needs a call by the parent. Option (a): D3 exempts the gate and fabric config text for D6's flows until each config has a writer that sets those values. Option (b): the `verify` verb test and the wiring tests that need such config stay as standing fakes on their own fixtures, and D4's one-rig criterion exempts them.
- Self-check finding (D5 against D3, `shuttlefake`): closes with the parent's ruling on review F2.

## Handed to the parent

None.

## Rulings

None reached this round.

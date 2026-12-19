---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed hider, embedding only the `Engine` interface over a `fakeEngine`, cannot keep some capabilities while hiding one. `parserlessPasteEngine` and `clearlessPasteEngine` (internal/shuttleengine/session_test.go:603-619) embed `Engine` plus the kept capability interfaces and wrap a `slashPasteEngine` (session_test.go:663-665), not a plain `fakeEngine`. So D4's hider embeds the `Engine` interface and the capability interfaces the set keeps, over a rig engine. The rest of the proposal was applied as written."
  - id: F2
    disposition: fixed-differently
    reason: "Applied as proposed, with three changes from the self-check. The pass condition reads 'passed', since a pass already means no package failed, and adds that a failed call is run again. The `latest` entry is paired with the run by matching `measured` to `start` to the second, since `tier_runs.start` is formatted RFC3339 (internal/gatecli/report.go:432) while `latest.measured` marshals a full `time.Time` (report.go:504). The unverified farm-rerun fact no longer matters, because `--host local` keeps the call off the farm."
---

# Round 2 fixer-report — Discussion

## Changes

- F1, fixed differently (`_lym/discussion/decision-record.md`, D4 root-package bullet):
  - The plain `fakeEngine` holds `ForkAuditor`, `SetupScreenGuide` and `InterruptGuard`.
  - The rig holds a wrapper type per capability set that adds a capability, embedding `fakeEngine`.
  - The rig also holds a hider type per capability set a test needs absent. A hider embeds the `Engine` interface and the capability interfaces the set keeps, over a rig engine.
  - With these, the absent-capability branches stay reachable.
- F2, fixed differently (`_lym/discussion/decision-record.md`):
  - D7 gives the before and after calls as `lym gate test --tier 1 --no-carry --host local` over the four packages. A call counts only once it passed, and a failed call is run again.
  - D7's evidence that the tier ran is the call's `tier_runs` entries, paired with each package's `latest` entry whose `measured` falls in the same second as the run's `start`.
  - The Review: D7 criterion names the `tier_runs` entries in place of the counts from `calls`.
  - The plan-writer note adds `--host local`.
- `_lym/discussion/support-log.md`: a Round 2 entry records the F1 and F2 changes. It replaces round 1's self-check claim that `ForkAuditor` is the plain fake's only capability.

No test was added or changed, so nothing needed a red check.

## Self-check

- fix-consistency, LOW: the support log did not record round 2, and it kept round 1's one-capability claim. Fixed: a Round 2 entry was added.
- fix-claims, LOW: `latest.measured` and `tier_runs.start` are printed in different time formats. Fixed: D7 pairs the two times to the second.
- fix-proposal, MEDIUM: an `Engine`-only hider cannot keep some capabilities while hiding one (the paste-path hiders). Fixed: the hider embeds the capability interfaces it keeps, over a rig engine.
- fix-proposal, LOW: the pass condition gave no way forward when a call fails. Fixed: a failed call is run again, and the redundant clause was dropped.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

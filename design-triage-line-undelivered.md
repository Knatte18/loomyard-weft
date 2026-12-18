# A triage line the dobby starts on a live triage strand can go undelivered

`triage-line-undelivered` · Task · bug, dobby · draft

Depends on: [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md), [`board-triage-start-verb`](design-board-triage-start-verb.md), [`run-relay-split`](design-run-relay-split.md), [`autonomy-board-module`](design-autonomy-board-module.md), [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md), [`account-cap-after-quota-reset`](design-account-cap-after-quota-reset.md), [`landing-cpu-baseline-noise-stops`](design-landing-cpu-baseline-noise-stops.md)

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

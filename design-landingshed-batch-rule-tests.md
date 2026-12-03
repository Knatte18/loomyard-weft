# Tier0 table tests for the landing batch rules

`landingshed-batch-rule-tests` · Note · enhancement, landing

## Seen (2026-12-03, broad-tests-loomcli's timing and its Code-Bouncer round 1, finding F3)

The landing batch's take, judge and bisect rules in `internal/landingshed` have no tier0 table tests.
Only loomcli's tier1 flows reach them, so a change to those rules is checked only through slow end-to-end runs.
broad-tests-loomcli deferred moving them out; the orch accepted the deferral and points here.

## Idea

Move `judgeMember`'s ordered checks into a pure function over a snapshot of their reads in `internal/landingshed`:
fixer change, reconcile entry states and fast-forward branch, parent owner, land blockers, owned elsewhere,
GitHub on disk and the pull-request decision.
Test it at tier0 with table rows per cause, the leave-out causes included, and do the same for the take and bisect rules.
Keep loomcli's batch as the one flow test.
